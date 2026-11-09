# Compute Module 4

Since 2026-11-09 the station provisions the **Compute Module 4** (BCM2711) next to the Raspberry Pi 5, in both
scenarios and through the same three stages. The board's family comes from the boot ROM it reports, and
[`otp_server/boards.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/boards.py) is the one
place that knows what differs between the two; everything on this page follows from it.

> **No real CM4 has been provisioned yet.** The support is written and checked without a module: the test suites,
> the page self-test, real builds of every artifact and the end-to-end runner on them with a mock CM4. What a first
> run on a module must confirm is listed under [What is verified, and what is not](#what-is-verified-and-what-is-not).

The secure scenario on a CM4 is **weaker than on a Pi 5**. The differences and what a product would need are under
[Security: the same chain, three weaker links](#security-the-same-chain-three-weaker-links).

## Which boards

| Family | SoC | Boards | Told apart by |
| --- | --- | --- | --- |
| `pi5` | BCM2712 | Raspberry Pi 5, Compute Module 5, Raspberry Pi 500 | the boot ROM (`0a5c:2712`) |
| `cm4` | BCM2711 | **Compute Module 4 only** | the boot ROM (`0a5c:2711`) and the stage-1 report (`USER_BOARDREV` type `0x14`) |

**Why only the CM4 of the BCM2711 boards.** The Pi 4 Model B, the Pi 400 and the CM4S have the same boot ROM, but no
RPIBOOT jumper or no USB device port the gadget can use (a Pi 4 Model B powers itself through the USB-C port the
gadget would need). The ROM reports only the SoC, so the station cannot tell them apart at connect time. Stage 1's
report can: the recovery program reports `USER_BOARDREV`, whose board type is `0x14` for a CM4 (`0x11` Pi 4 Model B,
`0x13` Pi 400, `0x15` CM4S). Anything but a CM4 fails stage 1, and every stage is refused for it from then on (the
board card says why). A record without a chip (seen first as a gadget, or written before families existed) is a Pi 5.
Any other SoC is refused at connect, before the server hears of it.

## Pi 5 and CM4 side by side

| | Raspberry Pi 5 (`pi5`) | Compute Module 4 (`cm4`) |
| --- | --- | --- |
| SoC, CPU | BCM2712, 4 × Cortex-A76 | BCM2711, 4 × Cortex-A72 |
| AES instructions | yes | **no** |
| Boot ROM on USB | `0a5c:2712`, *BCM2712 Boot* | `0a5c:2711`, *BCM2711 Boot* |
| Into RPIBOOT | hold the power button, plug USB-C | fit the nRPIBOOT jumper (**J2** on the CM4 IO Board), connect the USB device port, power on |
| Back into RPIBOOT after stage 1 | `set_reboot_order=0x3` in stage 1's `config.txt` | the jumper stays fitted (`set_reboot_order` is BCM2712-only) |
| Second stage | `bootcode5.bin`: plain or counter-signed, by the OTP state | `bootcode4.bin`: always the plain `recovery.bin` |
| EEPROM image | 2 MiB, rpi-eeprom `firmware-2712` | 512 KiB, rpi-eeprom `firmware-2711` |
| VPU firmware that runs `rpi-fw-crypto` and applies `lock_device_private_key` | in the EEPROM | `start4.elf`, in the boot partition, i.e. inside the signed `boot.img` |
| Kernel | `kernel_2712.img` (`linux-image-rpi-2712`), 16 KiB pages | `kernel8.img` (`linux-image-rpi-v8`), 4 KiB pages |
| ext4 block size of the station image | 16 KiB | 4 KiB |
| rpi-image-gen device layer, device class | `rpi5`, `pi5` | `rpi-cm4`, `cm4` |
| Storage | SD card | eMMC (a CM4 Lite: SD card); `mmcblk0` either way |
| End of stage 3 (`shutdown`) | powers off | halts (a CM4 has no power-off circuit of its own) |
| Station images | `clear`, `crypt` | `cm4-clear`, `cm4-crypt` |
| Gadget target (`builds.gadget.targets`) | `pi5-family` (or `pi5`, `cm5`, `500`) | `cm4` (or `pi4-family`) |

## Stage by stage

### Stage 1 · EEPROM & OTP

* The firmware comes from `firmware-2711` (512 KiB EEPROM images), and `recovery.bin` is served as `bootcode4.bin`,
  **unsigned, whatever the board's OTP holds**: the BCM2711 boot ROM checks only Raspberry Pi's signature of the
  second stage (usbboot `docs/secure-boot.md`, "Pi 4 vs Pi 5 secure-boot differences").
* So nothing is counter-signed, the stage-1 manifest names no recovery variant, and the page does **not** watch for a
  refused second stage. A BCM2711 ROM that did not run the second stage says nothing about OTP: the server assumes
  nothing from it and tells the operator to check the cable and the jumper.
* Stage 1's `config.txt` is `uart_2ndstage=1`, `recovery_reboot=1`, no `set_reboot_order`; in the secure scenario
  `program_pubkey=1` (and `program_jtag_lock=1` with `provisioning.jtag_lock`), as on a Pi 5.
* Secure: [`stage1.sh`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/scripts/stage1.sh) with
  `CHIP=2711` runs `update-pieeprom.sh -k … -p …`: the config signed with the board's key, the public key embedded.
  Its self-checks are the Pi 5's minus the counter-signatures: `bootconf.sig` verifies, the embedded `pubkey.bin`
  hashes to the expected key hash, `bootcode4.bin` is byte-equal to the plain `recovery.bin`.
* The verdict additionally fails a BCM2711 board whose `USER_BOARDREV` names another board type than a CM4's.
* **An assumed lock.** A secure stage 1 that broke off after `program_pubkey=1` and the whole EEPROM image still makes
  the station assume the lock: the next run sends a signed EEPROM without `program_pubkey=1` (the second stage is the
  same either way) and expects the board to report our key hash. If the board then reports an empty OTP, that run
  fails and the one after it burns the key hash.

### Stage 2 · Fastboot gadget

* **The same gadget** as for a Pi 5: built for `pi5-family,cm4`, it carries the CM4's firmware (`start4cd.elf`,
  `fixup4cd.dat`: pi-gen-micro's cut-down firmware for `gpu_mem=16`) and device trees; the kernel (`rpi-v8`) is the
  same.
* `bootfiles.bin` gives the ROM `2711/bootcode4.bin` as it is; for a locked module it gets `2711/pubkey.bin` next to
  `2712/pubkey.bin`, and `boot.sig` is made with the board's key, as on a Pi 5.
* Stage 2 refuses a board whose family no gadget target covers, naming the setting to change.

### Stage 3 · Image

* The CM4 image (`cm4-clear` / `cm4-crypt`): rpi-image-gen's `rpi-cm4` device layer with the v8 kernel and the
  station's `otp-rpios-kernel-v8` layer (see [OS image](OS-Image)).
* The storage is `mmcblk0` (the eMMC, or a CM4 Lite's SD card); the root key is derived from that device's CID either
  way.
* `rpi-fastbootd`'s `oem idpinit` checks the image's `IGconf_device_class` against the board's model
  (`/proc/device-tree/model`): `pi4` / `cm4` accept a CM4, `pi5` / `cm5` only BCM2712 boards. So a CM4 always gets an
  `image.json` that says `cm4`: the CM4 image's own, or a copy of a custom set's.
* The board's boot slot is made by `boot-slot.sh` with `BOARD=cm4`: the partition must hold `kernel8.img`,
  `start4.elf` and `fixup4.dat`, a signed `boot.img` is made with `rpi-make-boot-image -b cm4`, and its `start4*.elf`
  must know `lock_device_private_key` (below).
* `erase` is a secure discard of the eMMC; how long it takes there is not known yet.
* `shutdown` halts the module.

## The operator's part

1. **CM4 IO Board:** fit jumper **J2** ("Fit jumper to disable eMMC Boot": nRPIBOOT), connect the board's USB device
   port (micro-USB "USB slave") to the station, and power the board from its own supply. On another carrier: whatever
   pulls nRPIBOOT low and brings the CM4's USB 2.0 OTG port out. The **EEPROM must not be write-protected**
   (`EEPROM_nWP` not pulled low).
2. **Connect board**, pick *BCM2711 Boot*. Windows needs the WinUSB package for `0a5c:2711` (`rpiboot_setup.exe`
   installs it; the page header's driver status says whether it is there); Linux a udev rule:

   ```
   SUBSYSTEM=="usb", ATTR{idVendor}=="0a5c", ATTR{idProduct}=="2711", MODE="0660", TAG+="uaccess"
   ```

3. **Provision.** Keep the jumper fitted for **all three stages**: after stage 1 the module comes back in RPIBOOT
   because of it. When the gadget has booted, **Connect fastboot gadget** as on a Pi 5.
4. After stage 3 the module halts. **Remove the jumper** and power-cycle it: it boots its new OS from eMMC (from the SD
   card on a CM4 Lite) and sets itself up from the first-boot files. With the jumper still fitted it would come up in
   RPIBOOT again.

## Settings

| Setting | Default | For the CM4 |
| --- | --- | --- |
| `builds.image.families` | `pi5`, `cm4` (one per line) | the families the station builds its OS image for, a clear and a crypt image each: four images by default, about 12 minutes each. Stage 3 of a board whose family is not listed waits with a note naming this setting. A station that never sees a CM4 can drop `cm4` and save two builds. |
| `builds.gadget.targets` | `pi5-family,cm4` | pi-gen-micro targets, **comma-separated** (the station reads spaces as commas: pi-gen-micro splits at commas only, and a space would make it skip the target with a warning). Stage 2 needs one target of the board's family. A sheet that still says `pi5-family` (the old default) is read as the new default. |

The Pi 5 keeps the names it had before families: the `clear` / `crypt` labels, `current-clear.json`, the
`pi5-family` gadget. The CM4's sets are `current-cm4-clear.json` / `current-cm4-crypt.json` in
`<work>/artifacts/image/`, and a custom set's `image.json` with the CM4's device class goes to
`<work>/artifacts/image-json/`.

## Custom images on a CM4

A prepared custom image serves every family: it carries its own kernels and firmware (Raspberry Pi OS images carry
both families'). For a CM4:

* the board gets a copy of the set's `image.json` with `IGconf_device_class: cm4` (content-keyed under
  `<work>/artifacts/image-json/`), because `oem idpinit` refuses a device class that does not name the board;
* its boot partition must have `kernel8.img`, `start4.elf` and `fixup4.dat`. `boot-slot.sh` checks it for **every**
  CM4 slot, also an unsigned one (a Pi 5's unsigned slot without first-boot files is served untouched);
* on a locked module it is signed in place with `PRUNE=cm4`: `rpi-make-boot-image -b cm4` drops the older boards'
  firmware and kernels, the script drops the BCM2712 device trees and `kernel_2712.img` / `initramfs_2712` (unless
  `config.txt` names a kernel);
* its `start4*.elf` must know `lock_device_private_key`: an image with firmware older than 2025-08 is refused with a
  request to update its `raspi-firmware`.

Details of the preparation are on [Custom images and the Imager file](Custom-Images-and-Imager-File).

## The Imager file on a CM4

* **A CM4 Lite** takes the file on the SD card it had at stage 3, in a card reader, as a Pi 5 does.
* **A CM4 with eMMC locked to its key cannot take it.** The eMMC is reachable from outside only through rpiboot's
  mass-storage gadget, whose `boot.img` is not signed with the board's key, and a locked module boots only signed ones.
  usbboot's `secure-boot-msd` shows how a mass-storage gadget could be signed per board; the station does not do it.
  Run stage 3 again instead. The page says so when it prepares the file for a CM4.

## Security: the same chain, three weaker links

### What is the same on both

* A signed EEPROM configuration (`SIGNED_BOOT=1`, `ENABLE_SELF_UPDATE=0`) with the board's public key embedded, and
  the key hash burnt into OTP by `program_pubkey=1`.
* Once OTP is locked, signed boot is enforced: the bootloader boots only a `boot.img` with a `boot.sig` made with the
  board's key. That holds over rpiboot too: an attacker cannot boot an OS of his own on a locked module, from its
  storage or over USB.
* The OTP device key, the HMAC unlock of the root and the station-built LUKS2 container (see
  [Disk encryption](Disk-Encryption)); the device key passes through the page once (the accepted demo weakness, see
  [Security model](Security-Model)).
* `provisioning.jtag_lock` is off by default on both. **For a product, turn it on**: VideoCore JTAG is a way to OTP.

### Weaker on a CM4

**(a) The boot ROM runs any second stage Raspberry Pi signed.** The BCM2711 ROM checks only Raspberry Pi's signature
of the second stage, so nothing is counter-signed and any Raspberry Pi-signed `recovery.bin` or bootloader runs over
rpiboot. On a Pi 5 only a bootloader counter-signed by the station runs. With physical access and RPIBOOT, an
attacker can therefore **reflash a locked module's EEPROM**:

* with an unusable configuration: the module no longer boots. A denial of service, until the station provisions it
  again (it still holds the key);
* with a **downgrade**: the board's signed configuration and public key are not secret (they can be read from the SPI
  flash) and can be repackaged with an older Raspberry Pi-signed, secure-boot-capable bootloader. A signed-boot bug
  fixed later would come back; such fixes exist in the bootloader's history (for example HTTP boot under signed boot,
  2025-05). The rpi-eeprom release notes add that since 2025-05-16 `program_pubkey=1` on a BCM2711 also revokes
  Raspberry Pi's development key, which shuts out the oldest bootloaders that know nothing of secure boot; the older
  secure-boot-capable releases remain.

Bootloader anti-rollback (`program_arb=1`, `recovery.bin` 2026-10-23 and later) exists for the BCM2711, but per the
release notes it is implemented in software in the bootloader, not in the ROM. The station does not set it, and how
well it holds against very old releases is unclear.

What a product would need:

* **hardware EEPROM write protection**: `EEPROM_nWP` pulled low on the carrier and `eeprom_write_protect=1` in stage
  1's `config.txt`. Not implemented in the station yet; a possible option. A protected EEPROM is out of the station's
  reach too: provisioning such a module again needs the pin released first;
* **nRPIBOOT not routed to an accessible jumper or test point**;
* `program_arb=1` considered after testing it on hardware.

**(b) The key lock lives in the OS firmware.** On a BCM2711, `lock_device_private_key=1` is applied by `start4.elf`
inside the signed `boot.img`, not by the EEPROM. Firmware older than 2025-08 ignores the line silently, and the OS
could then read the OTP key. So `boot-slot.sh` refuses a CM4 slot whose `start4*.elf` lacks the option string
(`check_firmware_lock`, which also covers a prebuilt `boot.img`); every `start4*.elf` of `raspi-firmware` 1.20260915
has it. A consequence: **a firmware security update on a locked CM4 needs stage 3 again**, because the firmware is
part of the signed `boot.img`.

**(c) No AES instructions.** rpi-image-gen would choose Adiantum (`xchacha12,aes-adiantum-plain64`) for a SoC without
`hw:crypto`, while the station builds every container in `aes-xts-plain64`; every rendered image config now sets
`device.luks2_cipher: aes-xts-plain64`. dm-crypt on a CM4 runs the bit-sliced NEON AES. That implementation is
constant-time, so cache timing is not the concern; speed is: it is noticeably slower than a Pi 5 and costs CPU on
every disk read and write. Measure it for the drone workload.

Two smaller points:

* **(d)** A Pi 4 Model B that somehow reached RPIBOOT in the secure scenario would get its key hash burnt before the
  station refuses it: only stage 1's report tells it from a CM4. Unlikely: a Pi 4 Model B has no RPIBOOT jumper.
* **(e)** The `start4*.elf` of the gadget and of the OS come unpinned from Raspberry Pi's apt repository at build time,
  and on a CM4 they decide whether `rpi-fw-crypto` and the key lock work (on a Pi 5 the EEPROM decides). The gadget's
  `raspi-firmware` version is not part of the gadget key: a firmware regression would not rebuild anything.

| Risk on a CM4 | Today | For a product |
| --- | --- | --- |
| EEPROM reflashed over rpiboot (denial of service) | possible with physical access and RPIBOOT; the station can reprovision | EEPROM write protection; nRPIBOOT not reachable |
| Bootloader downgrade with the board's own signed config | possible; `program_arb` not set | EEPROM write protection; `program_arb=1` after hardware tests |
| Old firmware ignoring `lock_device_private_key` | refused by `check_firmware_lock` | keep the check; pin and record the firmware version |
| Firmware fixes | need stage 3 again | plan re-provisioning for firmware updates |
| Software AES | slower dm-crypt, CPU cost | measure for the workload |
| VideoCore JTAG | open unless `provisioning.jtag_lock` | `program_jtag_lock=1` |

## Sandboxed apps on a CM4

The mechanism is the same as on a Pi 5 (see [Sandboxed apps](Sandboxed-Apps)): rootful podman, an own UID range,
`Network=none`, AppArmor, cgroup limits in `vnapps.slice`, a filtering D-Bus proxy per app, the sealed memfd of the
demo. An app's root file system is prepared once and goes into both families' images.

**The kernels.** The defconfigs of raspberrypi/linux `rpi-6.18.y` for the BCM2711 and the BCM2712 were compared on
2026-11-09. Every sandbox-relevant option is the same: `SECURITY_APPARMOR=y` with `LSM=""` (so the station's kernel
command line fragment turns it on), `MEMCG`, `USER_NS`, `CGROUP_PIDS`, `CGROUP_BPF`, `CPUSETS`, `BPF_SYSCALL`,
`OVERLAY_FS=m`, `RANDOMIZE_BASE`; seccomp, KPTI and the Spectre hardening are at the arm64 defaults. The only
differences in non-driver options are `ARM64_16K_PAGES` (BCM2712) and `VA_BITS` 39 (BCM2711) vs 47 (BCM2712).

Differences that matter:

* **CPU side channels.** The Cortex-A72 and the A76 are both affected by Spectre-class issues; what is mitigated
  depends on the kernel and on the firmware's ARM stub. Check `/sys/devices/system/cpu/vulnerabilities/*` on a CM4
  and compare with a Pi 5.
* **Resources.** A CM4 has a CPU roughly 2-3 times slower, 1-8 GB of RAM, and software AES on every disk read. The
  limits and the demo's timings were tuned on a Pi 5. On a 1-2 GB module the sum of the apps' `memory=` limits must
  stay below the RAM minus what the system needs; otherwise the host's OOM killer may hit a system service.
* **Page size.** An app checked only on a CM4 (4 KiB pages) may fail on a Pi 5 (16 KiB pages; some jemalloc builds,
  for example). Check an app on both.
* **The camera stack differs** (Unicam and the VideoCore ISP on the BCM2711, RP1 and the PiSP on the BCM2712): a real
  frame provider must be checked on a CM4.
* **The apps demo has not run on a CM4.**

## What is verified, and what is not

**Verified without a module (2026-11-09):**

* pytest: 1252 passed, 3 skipped; `tests/test_cm4.py` holds the CM4 cases (the families and board types, refusals of
  other chips and of a Pi 4 Model B after its report, stage 1 unsigned / secure / locked / with a wrong assumption,
  stage 2's gadget targets, the image of each family, a custom image on a CM4, `boot-slot.sh`'s board and firmware
  checks under real bash, the WinUSB check).
* The page self-test, 642 checks, including a mock CM4 (`MockBoard({chip: 'BCM2711'})`) through all three stages,
  and a second stage that starts slowly and must not be taken for a refusal.
* The real `stage1.sh` in Docker through the station's code, six runs (CM4 and Pi 5; unsigned, secure with
  `program_pubkey`, locked to our key) with the script's self-checks: `bootconf.sig` verifies, the embedded
  `pubkey.bin` hashes to the expected key hash; for the CM4 a 512 KiB EEPROM from `firmware-2711` and a
  `bootcode4.bin` equal to the plain `recovery.bin`.
* The gadget built with the targets `pi5-family,cm4` (13 minutes) and all four images with rpi-image-gen v2.9.0
  (57 minutes). What the CM4 pair holds, inspected in the built sets: `IGconf_device_class` `cm4`, storage `emmc`; an
  ext4 with 4 KiB blocks; only the v8 kernel (`6.18.60+rpt-rpi-v8`), whose `/boot/config` has AppArmor, the memory
  cgroup, user namespaces, seccomp, KPTI and the Spectre-BHB mitigation on; the crypt set's LUKS2 cipher
  `aes-xts-plain64` (not Adiantum); its `initramfs8` with `dm-crypt`, `aes-neon-bs`, the `hwkey` keyscript,
  `rpi-fw-crypto` and `block-device-id` (the same set as the Pi 5's); `cmdline.txt` with `apparmor=1 security=apparmor
  cgroup_enable=memory`; every `start4*.elf` knows `lock_device_private_key`.
* The real `boot-slot.sh` on those sets through the station's code, for a CM4 and a Pi 5, open and secure: the CM4's
  signed `boot.img` (35 MB) holds `kernel8.img`, `initramfs8`, `start4.elf` and `fixup4.dat`, no `kernel_2712.img`,
  and ends its `config.txt` with `[all]` + `lock_device_private_key=1`.
* The end-to-end runner on the real artifacts, **514 checks, 0 failed**, in scenarios A and B (a mock Pi 5) and **C and
  D** (a mock CM4, open and secure): `bootcode4.bin` and a 512 KiB EEPROM from `firmware-2711`, no recovery variant, no
  `set_reboot_order`, `2711/bootcode4.bin` from `bootfiles.bin` unchanged and `2711/pubkey.bin` hashing to the key hash,
  the `cm4-clear` / `cm4-crypt` set, an `image.json` with the device class `cm4`, the key export and `oem cryptcheck`
  (keyslot 0) against the mock gadget, the registry row `BCM2711` / `cm4` / `c03141`, and the page's last step telling
  the operator the module halted and the jumper must go.

**Not confirmed on hardware:**

* that the BCM2711 ROM reports the 8-hex USB serial the station keys boards by;
* the WebUSB timings (set against a Pi 5);
* that the gadget's cut-down `start4cd.elf` (`gpu_mem=16`) serves `rpi-fw-crypto`: `getvar:public-key`, the key
  export, `oem fwcrypto init`, `oem cryptcheck`. If it does not, the gadget needs the full firmware;
* that the CM4 crypt image unlocks its root at boot (the initramfs carries what it needs; the firmware HMAC through
  `start4.elf` is what is unproven);
* how long `erase` takes on eMMC;
* the sandbox probe on a CM4.

## How to check a CM4 on hardware

The whole procedure for the first run, phase by phase with pass criteria, measurements and triage, is the
[Compute Module 4 test plan](Compute-Module-4-Test-Plan); the tables below are its core checks.

Use a sacrificial module for the first secure run: `program_pubkey`, the device key and `program_jtag_lock` are
forever.

**During provisioning:**

| Check | Expected |
| --- | --- |
| Chrome's chooser, the board card | *BCM2711 Boot*; an 8-hex serial; chip `BCM2711` in the registry row |
| Stage 1 log and report | `bootcode4.bin` sent; `USER_BOARDREV` with board type `0x14`; secure: `CUSTOMER_KEY_HASH` = the station's hash |
| After stage 1 | the module re-enumerates as *BCM2711 Boot* by itself (jumper fitted) |
| Stage 2 | the gadget appears as `18d1:4e40` with a 16-hex serial ending in the same 8 hex |
| Stage 3, secure | `getvar:public-key` answers, the key export succeeds, `oem cryptcheck mmcblk0p2` → `keyslot 0` (if these fail, suspect the cut-down firmware) |
| Stage 3, `erase` | note how long it takes on the eMMC |
| End of stage 3 | the module halts; with the jumper removed and power cycled it boots its OS |

**On the module** (SSH, as root):

| Check | Expected |
| --- | --- |
| `tr -d '\0' < /proc/device-tree/model`, `getconf PAGESIZE` | `Raspberry Pi Compute Module 4 …`, `4096` |
| `vcgencmd bootloader_config` | secure: `SIGNED_BOOT=1` and `ENABLE_SELF_UPDATE=0` |
| `mount -o loop,ro /boot/firmware/boot.img /mnt; tail -n 2 /mnt/config.txt; grep -ac lock_device_private_key /mnt/start4.elf; umount /mnt` | `[all]`, `lock_device_private_key=1`, a count above 0 |
| `rpi-fw-crypto privkey --key-id 1 --out /tmp/k` | secure: fails (`start4.elf` keeps the key from Linux) |
| `rpi-fw-crypto pubkey --key-id 1 --out /tmp/pub` | secure: succeeds |
| `cryptsetup luksDump /dev/mmcblk0p2` | secure: LUKS2, `aes-xts-plain64`, sector 4096 |
| `grep -A4 'name *: xts(aes)' /proc/crypto` | a NEON driver (expected: `xts-aes-neonbs`), not `xts-aes-ce` as on a Pi 5 |
| `cryptsetup benchmark -c aes-xts-plain64 -s 512` | compare with a Pi 5, for the workload's disk throughput |
| `grep . /sys/devices/system/cpu/vulnerabilities/*` | compare with a Pi 5 |
| the sandbox checks of [Sandboxed apps → How to check it](Sandboxed-Apps#how-to-check-it) | as on a Pi 5; the probe's summary `23 PASS, 2 INFO, 0 FAIL` |

The repository README's section "Compute Module 4" is the operator's reference; CLAUDE.md lists the CM4 invariants
and porting pitfalls.
