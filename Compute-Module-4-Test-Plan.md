# Compute Module 4 test plan

The procedure for the first run of the station on a real Compute Module 4, written on 2026-11-09 and revised on
2026-11-11 (after phases 1-2), 2026-11-12 (after phases 2b-5) and 2026-11-13 (after the TF-A re-test). What differs on a CM4 and why is on
[Compute Module 4](Compute-Module-4); this page is the checklist to work through with a module on the bench.

## Status: every phase passed

The first module, `8726622b` (CM4 Rev 1.1, 1 GB RAM, 8 GB eMMC, wireless, on a Waveshare CM4-NANO-B carrier), went
through the plan with the station on macOS (Apple Silicon, OrbStack). Reports: `REPORT.md` (phases 1-2, `66c3966`,
2026-11-10/11), `REPORT-2-phases-2b-5.md` (phases 2b-5, `04e4fba`, 2026-11-11/12) and `REPORT-3-tfa-retest.md` (the
re-test of the 2026-11-12 fixes, `4a967ba`, 2026-11-12).

* **Phases 1 and 2 (open)** passed: stages 1-3, the first boot, the sandboxed apps (probe `23 PASS, 2 INFO, 0 FAIL`,
  24-25 detections per 5 s).
* **Phase 3 (secure)** passed: signed EEPROM, `program_pubkey`, the signed gadget, the key export through the
  cut-down `start4cd.elf` (the module already held a key: origin `existing`), the station-built LUKS2 root with
  `cryptcheck` keyslot 0, an unattended boot unlocking the root through the firmware HMAC.
* **Phase 4 (locked module)** passed: `SIGNED_BOOT=1`, `privkey` refused, `pubkey` = the registry's, LUKS2
  `aes-xts-plain64` on `xts-aes-neonbs` (80.8 MB/s through dm-crypt, 87.1 MB/s raw), `poweroff` holding.
* **Phase 5** passed every required case: stage 3 again on the locked module (no second key export), the cable
  pulled during stage 3, nRPIBOOT released too early (the page's side), and the Pi 5 regression run (`d49c6c2e`).
* **Phase 2b (Arm Trusted Firmware)** passed: the open image on `04e4fba`; the secure image broke there (F10: TF-A
  wrote over the initramfs) and booted on `4a967ba` with the device tree pinned (Spectre v2 mitigated, speculative
  store bypass not affected). On by default since 2026-11-13.
* **The 2026-11-12 fixes on the module** (`4a967ba`): `otp-growroot` done, the file system filling the mapping and the
  mapping the partition, no `crypt_resize` warning, `HMAC_LOCKED` after the unlock.

## Answers to the report of 2026-11-12, part 3 (the TF-A re-test)

**Update the station** to `master` at `dc5cb9e` or later, reload the page's tabs (Ctrl+F5) and rebuild all four images
(**Server builds → Rebuild**): `otp-growroot` changed in the station layer (F11 below). Custom crypt images you prepared
need preparing again (they carry the same script). The tools image and the gadget are unchanged.

**Phase 2b: confirmed, also without UART.** We agree with your reasoning. A root unlocked without a prompt needs an
intact initramfs (part 2's damaged one ended at "Waiting for root device"), and the `psci` node and enable method in
the live tree are TF-A's own edit, which `fdt_open_into` could only make with room after the tree. With the two
mitigation lines and `vcgencmd get_config` showing the pinned address, that is the re-test's pass. The exit criterion is
ticked, and **`builds.image.cm4_tfa` is now on by default**: a sheet that still holds the `false` earlier versions
wrote is read as `true` (yours says `true` already); an operator who wants it off writes `false`.

**Run A.** No action: the TF-A and initramfs files are the same in `48a4cb9` and `4a967ba`, and you found the module in
RPIBOOT right after run B. If the Pi 5 bridge is at hand on a later TF-A boot, a UART log would close it formally; it
is not required.

**F11: confirmed and fixed** (`d8485f8`). It is less theoretical than it looks. A board the station flashes has its
root partition up to the card's end (IDP's `expand-to-fit`), and `otp-growpart` leaves such a partition alone. On a
card whose sector count past the data offset is not a multiple of 8, the full-size mapping then ends 1-7 sectors short,
and `otp-growroot` would have failed at every boot after a plain stage 3. The cards at hand have MiB-multiple sizes,
which is why nobody saw it. `otp-growroot` now rounds the size the mapping could have down to the container's sector
size (`sector size:` of `cryptsetup status`, 512 when it prints none); the tests cover 1, 7 and 8 extra sectors and a
cryptsetup without the line.

**Two `[cm4]` sections in `config.txt`:** harmless, as you say, and left as they are. The TF-A block is the fragment of
its own layer, so an image without the layer has none of it.

**New, optional: bootloader anti-rollback (`provisioning.arb`, off by default).** With it on, a secure stage 1 of a CM4
adds `program_arb=1`. The anti-rollback version of the station's `recovery.bin` (2: its `MFG_VER`, rpi-eeprom
2026-10-23) goes to OTP, and EEPROM bootloaders of an older version stop booting: the downgrade risk (a) on
[Compute Module 4](Compute-Module-4#weaker-on-a-cm4). The station refuses the stage if the EEPROM image or stage 2's
`bootcode4.bin` / `bootmain` (usbboot `firmware/bootfiles.bin`) are older than that, since stage 2 would never boot
again. The board does not report the version back; the record keeps what was sent. A Pi 5 is not sent it: its
`recovery.bin` of the same release has no such option, only a message naming it. `stage1.sh` with `program_arb=1` was
run in the tools image against the real firmware: the CM4 passes with version 2, the Pi 5 and an unsigned run are
refused.

It is not part of this plan's required items. If you want to try it on `8726622b` (irreversible, but it only raises the
floor to the current release):

1. `provisioning.arb` = true; BOOT on; UART connected; **Run** stage 1 (the locked path).
2. The confirmation lists `stage 1: program_arb=1`. UART: `Programming bootmain watermark 2` (or `bootmain watermark
   already above 2`).
3. The board card shows **Anti-rollback** "bootloader version 2 sent to OTP (program_arb)", with an `otp` event. Then
   stages 2-3 and a boot as in phase 4: stage 2's bootloader and the EEPROM's must still boot.

## Answers to the report of 2026-11-12

**Update the station** to `master` at `101be1f` (not `48a4cb9`, see below), then **reload every open tab of the page** (Ctrl+F5) and rebuild
all four images (**Server builds → Rebuild**): the station layers changed (F10, the growth of the encrypted root).
The tools image and the gadget are unchanged. Custom images you prepared need preparing again (new initramfs scripts).
From this version on, a tab that was open during an update shows *"The station was updated after this page was
loaded"* and keeps Connect board and Provision disabled until it is reloaded (see Q10).

### Your questions

**Q6. F10, TF-A and the initramfs.** Your analysis is right, and TF-A's source confirms it:
`rpi4_prepare_dtb()` (`plat/rpi/rpi4/rpi4_setup.c`, v2.12) runs `fdt_open_into(dtb, dtb, 0x100000)` on the device
tree in place. libfdt then lays the tree out again right after its old end, and TF-A adds the PSCI node, the CPUs'
enable methods and its reserved memory, so up to 1 MiB after the tree's start is written. With the tree 0x61 bytes
below the initramfs, the initramfs lost its first bytes. The open image booting was luck of the layout.

* The fix, in layer `otp-tfa-rpi4`: `device_tree_address=0x4000000` in the `[cm4]` block. The firmware then loads the
  tree at 64 MiB. Your UART log shows the kernel at `0x200000` with about 26 MiB of code and data, and the initramfs
  at the top of RAM (`0x2dc92000` on 1 GB), so the megabyte after the tree is free.
* Not `device_tree_end`: if the firmware padded the tree up to it, `fdt_open_into` would have no room left
  (`-FDT_ERR_NOSPACE`), TF-A would skip the PSCI patch, and the kernel would boot without TF-A's reserved memory.
* Not `initramfs … followkernel`: the tree could then sit at the top of RAM, and the megabyte after it would be
  VideoCore memory.
* `builds.image.cm4_tfa` stays off by default until the re-test below passes.

**Re-test (stages 2-3 on the locked module, UART on):**

1. `builds.image.cm4_tfa` = true; **Rebuild** the image. The CM4 image's `config.txt` ends with the `[cm4]` block
   including `device_tree_address=0x4000000`.
2. BOOT on; **Run** stage 2, **Connect fastboot gadget**, **Run** stage 3.
3. BOOT off, power-cycle. UART: `Device tree loaded to 0x4000000`, the `BL31:` banner, then the kernel; **no**
   "invalid magic at start of compressed archive", **no** "CRC check failed"; `Freeing initrd memory`, the root
   unlocked with no prompt, SSH.
4. `dmesg | grep -i psci`, the two vulnerability lines, `nproc`, the sandbox probe, `poweroff` with BOOT off: as in
   phase 2b on the open image.
5. If it fails: the UART log, `cm4_tfa` = false, rebuild, stages 2-3 again.

**Q7. Phase 5 on the locked module.** Right as you did it: the cable pull and the early nRPIBOOT release matter most
on a locked module, and the station's recovery (stage 2 with the board's own gadget, no second key export) is only
exercised there. No need to repeat them on an open module. The open stage-1 cable pull stays optional, on a second
module only.

**Q8. `HMAC_LOCKED` after the boot.** Intended. rpi-image-gen's cryptroot initramfs locks it after it has unlocked
the root: `scripts/local-premount/20-rpi-hwlock` runs `rpi-fw-crypto set-key-status 1 HMAC_LOCKED`
(`KEY_LOCKS="1:HMAC_LOCKED"` in `/etc/rpi/cryptroot.conf`), until the next boot. The running system then cannot
derive the root's LUKS key through the firmware either (the raw key it never could: `lock_device_private_key=1`).
Custom crypt images now do the same (`otp-hwlock`).

It also explains Q9, and a bug the station had (see "Found on our side" below).

**Q9. `crypt_resize() … Operation not permitted`.** `rpi-resize` (which the station image enabled, as pi-gen does)
runs systemd-growfs, which first tries to resize the dm-crypt mapping. `cryptsetup resize` of a LUKS2 mapping whose
key is in the kernel keyring asks for the passphrase even when there is nothing to do (checked in a container), and
the running system has neither the passphrase nor, after the lock, the HMAC. It then grew the file system anyway.
The station now masks `rpi-resize` on crypt images; `otp-growroot` grows the file system.

**Q10. No warning about the existing key in the page log.** The page you used was the previous release: its log ends
stage 3 with "the board is halted: remove the nRPIBOOT jumper (it would boot into RPIBOOT again)", the text before
`04e4fba`. The tab had been opened before the station was updated and was not reloaded, so it neither sent the new
`generated` flag nor logged the warning. The server still recorded the origin as `existing`, because the board had
reported its public key in phase 1; the board card, drawn after a reload, showed it. Reload the page after every
update; the station now enforces it (above).

**Q11. `busySettleMs` and the 12.0 s check.** No change needed. After `boot.img` the page sends nothing for 12 s, then
its next request waits for the board for up to Chrome's ~5 s. So the board has about 17 s, and it answered after
12.2-12.3 s, with about 5 s to spare (a Pi 5 took 9-13 s). If a gadget or a module ever comes close to 17 s, the pause
grows; shorter it must not get.

### Your other notes

| Note | Answer | Change |
| --- | --- | --- |
| §7 the page waits 90 s for a board whose nRPIBOOT was released | By design; the error says what happened | the plan says so (phase 5) |
| §7 a pulled cable shows a raw WebUSB message | Agreed; and "Provision" was the wrong advice for stage 3 (the gadget runs from RAM) | the page says: back to RPIBOOT, **Run** stage 2, then stage 3; the server records the same text |
| §8.1 `crypt_resize` warning | Q9 | `rpi-resize` masked on crypt images |
| §8.2 `HMAC_LOCKED` | Q8 | custom crypt images lock it too |
| §8.3 one host name template for both families | Agreed | `{family}` in `image.hostname`; the default is now `{family}-{serial}` (a sheet with the old default `pi5-{serial}` is read as the new one) |
| §8.5 `dtoverlay=dwc2,dr_mode=host` is under `[cm5]` | Noted, thank you; nothing in the station or this wiki depends on it | - |
| §8.7 the key warning | Q10 | reload banner |
| §8.8 the signed gadget's check time | Q11 | - |

### Found on our side while answering

* **The first-boot growth of the encrypted root never worked on the station image.** `otp-growroot` looked for a
  root named `/dev/mapper/*`; the station image mounts it as `/dev/disk/by-slot/system`, so it said "not on a
  dm-crypt mapping: nothing to do" and stopped (your module's `systemctl status otp-growroot` shows that line).
  `rpi-resize` grew the file system instead. Had `otp-growroot` reached its second step, it would have failed too:
  `cryptsetup resize` needs the passphrase (Q9) and the keyscript the locked HMAC (Q8). For a board the station
  flashed this cost nothing, but the Imager file of a station crypt image could never grow its mapping to a larger
  card. **Do not use `48a4cb9` for stage 3:** it masked `rpi-resize` while `otp-growroot` still missed the root, and a
  locked Pi 5 flashed with it kept a 5.9G file system on a 14.3G mapping. Use `101be1f` or later. Now:
  * `otp-growroot` resolves the root with `readlink -f` (`/dev/dm-N`) and names its mapping from sysfs;
  * the initramfs grows the root's partition **before** cryptroot opens the container (`otp-growpart`, init-premount),
    so the LUKS2 mapping opens at the partition's full size and no key is ever needed afterwards;
  * `otp-growroot` leaves a mapping that fills its partition alone and only grows the file system;
  * custom crypt images get the same, plus the HMAC lock;
  * the kernel learns the new partition size through `partx -u` (util-linux): the station image has no
    `resizepart`, which the old `otp-growroot` called (it is in Debian's `util-linux-extra`). Checked on a loop disk
    with the real tools: the partition grown before `cryptsetup open`, the mapping opened at the partition's size.
* To check after the update, on `8726622b` (stages 2-3 again, or the TF-A re-test): `systemctl --failed` empty;
  `systemctl status otp-growroot` "active (exited)" with "otp-growroot: done: 7.1G root file system" in its log;
  `df -h /` about the size of the mapping (`lsblk`); `/var/lib/otp-station/root-grown` present; no `crypt_resize`
  line in `journalctl -b`. (`otp-growpart` says nothing
  on a board the station flashed: there is nothing to grow. It acts on a card written from the Imager file, which
  an eMMC module cannot take.)


## Answers to the report of 2026-11-11

**Update the station before phase 3.** `master` at `04e4fba` has every change below. Then rebuild all four images
(**Server builds → Rebuild** next to the image): the station image changed (F1), and the old package set no longer
builds. Raspberry Pi's archive moved libcamera to 0.8 on 2026-11-04, and `libcamera0.7`, which the 2026-10-06 release
lists, needs a `libcamera-ipa` of its own version that the archive no longer has ("libcamera0.7 : Depends:
libcamera-ipa (= 0.7.2+rpt20261009-1) but 0.8.0+rpt20261104-1 is to be installed"). The package layer now leaves
libcamera's soname package to the packages that pull it. Custom images you prepared need preparing again: their
scripts changed. The tools image and the gadget are unchanged.

### Your questions

**Q1. A device key the station did not generate (F3).** Go ahead with phase 3; the flow is built for this case.

* At gadget boot `otp-keyexport` exports the existing key. It never generates one: `genkey` refuses a slot that holds
  a key.
* The server stores the key only when its public half matches `getvar:public-key` and the public key recorded in phase
  1 (`9015b5f0…`). A key of zeros is refused.
* `oem fwcrypto init` then answers "Key already provisioned" and writes nothing.
* New since your run: the record keeps where the key came from. On `8726622b` the page logs a warning that the key was
  in OTP before the station exported it, and the board card shows **Key origin**.
* **Stop at step 3.4** if the fingerprint differs from phase 1's, or if the page warns that OTP words of the key are
  zero (`zero_words`: a key write cut short).
* For a test module an unknown origin is acceptable. A product module with such a key must not ship: whoever generated
  it may hold a copy, and the root encrypted with it is only as secret as that copy.

**Q2. The AES driver (F1).** Fixed before phase 3, so that phase 4 checks the fix.

* Every station image (clear and crypt, both families) and every prepared custom crypt image now runs
  `scripts/init-top/otp-aes` in its initramfs. On a CPU without the AES instructions it loads `aes_neon_bs` before
  cryptroot opens the root, so dm-crypt allocates `xts-aes-neonbs`.
* On a Pi 5 the script does nothing: there `aes-ce` is in hardware.
* Checks: phase 2 (again, with the new image) and phase 4 below.

**Q3. Halt on a CM4 (F2).** Keep `POWER_OFF_ON_HALT=1`; it is not the cause.

* On a BCM2711 the setting acts only together with `WAKE_ON_GPIO=0`, and the default is 1.
* A BCM2711 halts through a reset into its EEPROM bootloader, which then waits in its low-power state. While nRPIBOOT
  is low, the boot ROM takes the USB boot path before the bootloader ever runs: hence *BCM2711 Boot* again.
* The page now says that after stage 3. Phase 4 has a new check: `poweroff` with BOOT off must leave the module off.

**Q4. macOS.** Both patches are upstream, together with:

* the e2e runner taking the server's default work dir (`$XDG_DATA_HOME/otp-provisioner` or
  `~/.local/share/otp-provisioner`), so `OTP_WORK_DIR` is no longer needed;
* the e2e runner failing (exit 2) instead of printing "0 passed, 0 failed" when no scenario can run;
* the five host-tool tests skipping with a hint when the host has BSD `stat`/`sed` or bash 3.2. With
  `brew install coreutils gnu-sed bash` and the gnubin directories first on `PATH` they run.

**Q5. What else to capture in phase 3.** Connect the UART for phase 3; it is now required (GPIO 14/15, 115200 baud;
`BOOT_UART=1` is already in the station's `boot.conf`). On a locked module the bootloader prints the customer key hash,
the JTAG state and the result of the `boot.sig` check: without that log a module that does not boot cannot be
diagnosed. Capture:

* the UART log of every stage and of the first boot;
* the page log (Copy log) and the stage-1 metadata (board card, Metadata);
* the server's job logs of the stage-1 signing and of the LUKS container build;
* the key export line, the **Key origin** line of the board card, and the `oem cryptcheck` answer.

### The findings

| Finding | Answer | Change |
| --- | --- | --- |
| F1 · AES picks `xts(ecb(aes-arm64))` | Correct, and the station's fault: `aes-neon-bs` was in the initramfs but nothing loaded it | `otp-aes` in every image's initramfs (above); phase 2 and 4 checks |
| F2 · back in RPIBOOT after `shutdown` | Expected on a BCM2711 (above) | page text after stage 3; phase 4 `poweroff` check |
| F3 · a device key before any secure run | The flow exports it (above); its origin is unknown | `facts.device_key_origin`, a warning, **Key origin** on the board card |
| F4 · **Provision** disabled on a `flashed` board | By design: Provision runs what the plan still needs. The plan was wrong | phase 5 says **Run** on stages 2 and 3 |
| F5 · `spectre_v2`, `spec_store_bypass` Vulnerable | A BCM2711 starts the kernel through the Raspberry Pi armstub, which has no EL3 firmware and so no SMCCC workarounds; a Pi 5 boots through Arm Trusted Firmware. It matters for untrusted apps | optional TF-A for the CM4 images (`builds.image.cm4_tfa`), new [phase 2b](#phase-2b-optional-arm-trusted-firmware-on-the-cm4) |
| F6 · Wi-Fi rejects country `UA` | Most likely the Wi-Fi firmware's regulatory data has no `UA` entry, so it keeps its default domain. Not the station's | - |
| F7 · cloud-init `degraded done` | The warning comes from Raspberry Pi OS's cloud-init configuration (`cc_netplan_nm_patch`), not from the station's first-boot files; every setting applied | - |
| F8 · no memory cgroup without apps | Right, by design | phase 2 says "with the demo apps in the image" |
| F9 · carrier with a BOOT switch | Fine | the page and the plan name the BOOT switch next to J2 |

### Before phase 3, in this order

1. `git pull` to `04e4fba`; restart the server.
2. **Server builds → Rebuild** the image: all four sets rebuild.
3. Optional: [phase 2b](#phase-2b-optional-arm-trusted-firmware-on-the-cm4) (Arm Trusted Firmware). Decide whether
   phase 3 runs with it.
4. On `8726622b`, still open: BOOT on, **Run** on stage 2, **Connect fastboot gadget**, **Run** on stage 3. Then BOOT
   off and phase 2's rows for AES, cgroup and the sandbox again.
5. UART connected; the registry row backed up; `provisioning.recovery_passphrase` = true; `provisioning.jtag_lock` =
   false.
6. Phase 3.

## Purpose and scope

This plan takes the station's Compute Module 4 support from "checked without a module" to "confirmed on hardware":
five phases on one sacrificial eMMC CM4, open scenario first, the irreversible secure scenario only after it passes.

**Station under test:** `master` at `101be1f` (2026-11-12), gadget built for `pi5-family,cm4`, images
`cm4-clear` and `cm4-crypt` (rpi-image-gen v2.9.0, kernel `6.18.60+rpt-rpi-v8`). Phases 1 and 2 ran on `66c3966`,
phases 2b-5 on `04e4fba`.

**In scope:** stages 1-3 in both scenarios on a CM4 with eMMC; its first boot; the secure chain on the module
(signed boot, OTP lock, key lock, encrypted root); sandboxed apps; Arm Trusted Firmware (optional); failure paths and
re-provisioning; the measurements below.

**Out of scope:** product hardening (EEPROM write protection, `program_arb`, `program_jtag_lock`); the Pi 4 Model B,
Pi 400 and CM4S beyond their refusal; the station on another machine. A Pi 5 regression run closes the plan; the
Pi 5 is otherwise covered by its earlier hardware runs and the e2e runner.

## Already verified without a module

Everything the station builds and serves for a CM4 has been checked against real artifacts or a mock board, so the
phases below target only what a module can show.

| Check | Result |
| --- | --- |
| pytest (CM4 cases in `tests/test_cm4.py`) | 1282 passed, 3 skipped (2026-11-11) |
| Page self-test (a mock CM4 through stages 1-3, a slow second stage not taken for a refusal) | 657 checks passed |
| Real `stage1.sh` in Docker, CM4 and Pi 5, unsigned / secure / locked | 6 runs passed; CM4: 512 KiB EEPROM from `firmware-2711`, `bootcode4.bin` = plain `recovery.bin`, `bootconf.sig` verifies, embedded `pubkey.bin` = key hash |
| Gadget build for `pi5-family,cm4`; all four images | built; the images again on 2026-11-11 with `otp-aes` and the libcamera fix |
| CM4 image sets inspected | device class `cm4`, ext4 4 KiB blocks, v8 kernel only (AppArmor, memcg, userns, seccomp, KPTI on), LUKS2 `aes-xts-plain64`, initramfs with `dm-crypt`, `aes-neon-bs`, `scripts/init-top/otp-aes`, `hwkey`, `rpi-fw-crypto`, `block-device-id`; every `start4*.elf` knows `lock_device_private_key` |
| Real `boot-slot.sh`, CM4 and Pi 5, open and secure | CM4 signed `boot.img`: `kernel8.img`, `initramfs8`, `start4.elf`, `fixup4.dat`, lock line in `[all]` |
| e2e runner on the real artifacts, scenarios A-D (C, D = mock CM4) | 514 checks passed |

**Left for hardware** (see [Compute Module 4](Compute-Module-4#what-is-verified-and-what-is-not)): the gadget's
`start4cd.elf` serving the key export, `oem fwcrypto init` and `oem cryptcheck`; the initramfs unlocking the root
through the firmware HMAC; `xts-aes-neonbs` in use on the locked module; `poweroff` with BOOT off; Arm Trusted
Firmware (phase 2b); disk-crypto speed on the root.

## Equipment and preparation

One CM4 with eMMC and a carrier that brings out nRPIBOOT and the USB device port are enough for every required
phase; a UART adapter is what makes a failure diagnosable, and phase 3 requires it.

| Item | Purpose |
| --- | --- |
| CM4 with eMMC, wireless, 2 GB RAM or more (**sacrificial**: locked to the station's key in phase 3); 1 GB works (`8726622b`) | the module under test |
| CM4 Lite with an SD card (optional) | the SD path and the Imager file (phase 5) |
| A carrier: the CM4 IO Board with its 12 V supply and a jumper for **J2** (nRPIBOOT), or a carrier with a **BOOT switch** such as the Waveshare CM4-NANO-B (BOOT on = nRPIBOOT low and the CM4's USB on the USB-C port, which also powers the board; BOOT off = USB on the Type-A port, normal boot) | RPIBOOT mode, power |
| USB data cable from the carrier's USB device port to the station (IO Board: micro-USB "USB slave"; CM4-NANO-B: USB-C) | rpiboot and the fastboot gadget |
| USB-to-UART adapter on GPIO 14/15 (115200 baud); **required for phase 3** | bootloader and recovery logs (`uart_2ndstage=1`, `BOOT_UART=1`), TF-A, the initramfs console |
| Ethernet cable or the test Wi-Fi; HDMI monitor + keyboard (optional) | SSH after first boot; the console if the root does not unlock |
| A Raspberry Pi 5 that went through the station before | the closing regression run |

**Station before phase 1:**

1. `git pull` to `101be1f` or later; `uv run server.py`; signed in to Google.
2. Server builds: tools, gadget (`pi5-family,cm4`), image with `cm4-clear` and `cm4-crypt` all ready;
   `builds.image.families` includes `cm4`.
3. Windows: the page header's USB driver status shows the WinUSB package for `0a5c:2711` (install
   `rpiboot_setup.exe` if not). macOS needs no driver; the station host there is Apple Silicon with OrbStack or
   Docker Desktop.
4. OS image settings: an account with an SSH key, SSH on, the test Wi-Fi (or Ethernet), so the module is reachable
   after first boot. For phase 2, the demo apps in the image (`image.packages`, `image.apps`).
5. `provisioning.jtag_lock` = false (keep VideoCore JTAG for failure analysis), `provisioning.confirm_irreversible` =
   true, `provisioning.recovery_passphrase` = true (a way into the encrypted root if unlocking fails).
6. Close `rpiboot.exe`, other tabs of the page and anything else that may claim the USB device.

## Safety rules

Two steps in this plan are forever, so the order of the phases is a gate: nothing secure runs before the open run
passed.

- **Irreversible:** `program_pubkey=1` (secure stage 1: the key hash burnt into OTP) and the OTP device key
  generation (secure stage 3; on a module that already holds a key nothing is generated). `program_jtag_lock` stays
  off. After phase 3 the module boots only code signed with its key, and only this station's registry holds that key.
- **Back up the registry row** of the module (its `rsa_private_pem`) before phase 3: copy the `modules` sheet row
  somewhere safe. Losing it bricks the module for any station.
- **Order:** phase 1 → 2 → (2b) → 3 → 4 → 5. Start phase 3 only when phases 1 and 2 passed without an open triage
  item.
- **The EEPROM must not be write-protected** (`EEPROM_nWP` not pulled low on the carrier).
- **Record everything:** the UART log of every stage, the page log (Copy log), the job logs of the stage's quick
  builds, and the values under [Measurements](#measurements-and-reporting).
- **One module, one tab:** never two modules on the station or two tabs of the page at once; never `rpiboot.exe`
  beside the page.
- A Pi 4 Model B, Pi 400 or CM4S only ever in the **open** scenario: the station recognises it after stage 1, too
  late to undo a `program_pubkey`.

## Phase 1: open scenario

The open run proves the USB side and the three stages on a CM4 without writing OTP; pass = the module boots its new
OS with nRPIBOOT released. **Passed on `8726622b`.**

| Step | Action | Expected | Record |
| --- | --- | --- | --- |
| 1.1 | Fit J2 (or BOOT switch on), connect the USB device port, power on; **Connect board** | Chrome lists *BCM2711 Boot*; the board card shows an 8-hex serial and `BCM2711 · Pi 4 / CM4` | the serial; whether Chrome's list showed it (chrome://usb-internals: the ROM's serial string) |
| 1.2 | Scenario **Open**, **Provision** | no confirmation for stage 1; log "Sending bootcode4.bin … from server stage 1"; UART: recovery flashes the EEPROM | stage-1 duration; count of "still attached" retries |
| 1.3 | Stage 1 report | metadata `EEPROM_UPDATE=success`, `USER_BOARDREV` with board type `0x14` (for example `c03141`, `a03141`), `JTAG_LOCKED=0`; verdict ok | `USER_BOARDREV`, `MAC_ADDR`, `CUSTOMER_KEY_HASH` (all zeros) |
| 1.4 | The module reboots by itself | it re-enumerates as *BCM2711 Boot* within 90 s (nRPIBOOT is low); Select device if Chrome asks | time to re-enumerate |
| 1.5 | Stage 2 | log "Sending bootcode4.bin … from bootfiles.bin:2711/bootcode4.bin", then `config.txt`, `boot.img`; the gadget appears as `18d1:4e40` | time from `boot.img` to the gadget on USB |
| 1.6 | **Connect fastboot gadget** | `getvar:product` = "Raspberry Pi Compute Module 4 Rev …", `serialno` = 16 hex ending in the 8-hex serial | `version-bootloader`, `mmc-cid`, `block-devices` |
| 1.7 | Stage 3 (confirm the erase) | `erase:mmcblk0`, `oem idpinit` accepted (device class `cm4`), pieces flashed to `mmcblk0p1` / `p2`, `oem idpdone`, `shutdown`: the gadget leaves USB and the module shuts down. While nRPIBOOT is low it comes straight back as *BCM2711 Boot*: expected on a BCM2711 | erase time; stage-3 total time |
| 1.8 | Remove J2 (BOOT switch off), power-cycle the module | it boots Raspberry Pi OS from eMMC, cloud-init applies the host name, account, SSH and Wi-Fi; SSH works | time from power-on to SSH |

**Pass:** every step as expected; the registry row ends `flashed`, scenario `open`, `boardrev` recorded, OTP not
locked.

## Phase 2: the open module after first boot

The open module must run the CM4 image as built and the sandboxed apps exactly as a Pi 5 does; pass = every row
below as expected and the sandbox probe at 0 FAIL. **Passed on `8726622b`** (with the AES finding F1, fixed since:
run the AES row again on the rebuilt image).

Over SSH, as root unless noted:

| Check | Expected |
| --- | --- |
| `tr -d '\0' < /proc/device-tree/model; getconf PAGESIZE; uname -r` | `Raspberry Pi Compute Module 4 …`, `4096`, `6.18.…-rpi-v8` |
| `cat /proc/cmdline` | contains `apparmor=1 security=apparmor`; with the demo apps in the image also `cgroup_enable=memory` (layer `otp-apps` adds it) |
| `findmnt /; tune2fs -l /dev/mmcblk0p2 \| grep 'Block size'` | `/dev/mmcblk0p2` ext4 (or its by-slot link), `4096`; the file system grown to the eMMC |
| `vcgencmd bootloader_version; vcgencmd bootloader_config` | the `latest` channel's release (2026-10-23 or later); the station's `boot.conf`; no `SIGNED_BOOT=1` |
| host name, account, SSH key login, Wi-Fi | as set in the OS image panel |
| `aa-status` | AppArmor enabled, the apps' profiles in enforce mode |
| `cat /sys/fs/cgroup/cgroup.controllers` | with the demo apps in the image: includes `memory` |
| [Sandboxed apps → How to check it](Sandboxed-Apps#how-to-check-it) (units, `vnapps.slice`, provider journal, `ps -eo user,label`, `podman inspect`) | as on a Pi 5; the apps' UIDs in their slot range |
| the sandbox probe's summary inside the app's container | `23 PASS, 2 INFO, 0 FAIL` |
| the provider's journal | detections arriving; record the rate (25 per 5 s on a Pi 5) |
| `free -m` with the apps running | the sum of the apps' `memory=` limits below the free RAM |
| `grep . /sys/devices/system/cpu/vulnerabilities/*` | record every line; without TF-A `spectre_v2` and `spec_store_bypass` say Vulnerable (F5, phase 2b) |
| `lsmod \| grep aes_neon_bs`; `cryptsetup benchmark -c aes-xts-plain64 -s 512`; then `grep -A4 'name *: xts(aes)' /proc/crypto` | `aes_neon_bs` loaded at boot (the initramfs' `otp-aes`); driver `xts-aes-neonbs`. `xts(ecb(aes-arm64))` is the table-based AES: a finding |

**Pass:** every check as expected; any difference from the Pi 5 in the sandbox is a finding, not a pass.

## Phase 2b (optional): Arm Trusted Firmware on the CM4

On a BCM2711 the Raspberry Pi firmware starts the kernel through its own armstub, which has no EL3 firmware: the
kernel then reports the Cortex-A72 vulnerable to Spectre v2 and to speculative store bypass (F5), which matters for
untrusted apps. A Pi 5 boots through Arm Trusted Firmware. `builds.image.cm4_tfa` = true puts Debian's Arm Trusted
Firmware (`arm-trusted-firmware` 2.12, platform rpi4, `bl31.bin`) into both CM4 images as the armstub: `armstub=bl31.bin`,
`enable_gic=1`, `enable_uart=1` and `device_tree_address=0x4000000` under `[cm4]` in `config.txt` (the last one since
2026-11-12: TF-A uses the megabyte after the device tree, see F10 in the answers above). It is on by default since a
module booted the secure image with it (2026-11-12, `4a967ba`). Nothing here touches OTP: an image that does not boot is replaced by
running stages 2-3 again without it.

**Status:** on `04e4fba` the open image booted with TF-A (2b.3-2b.6 passed: `PSCIv1.1`, `spectre_v2` "Mitigation:
Branch predictor hardening, BHB", `spec_store_bypass` "Not affected", probe 23/2/0, `poweroff` holding); the secure
image did not (F10). On `4a967ba`, with `device_tree_address`, the secure image booted too (the answers to part 3
above; no UART that round).

| Step | Action | Expected |
| --- | --- | --- |
| 2b.1 | `builds.image.cm4_tfa` = true in the settings sheet; **Server builds → Rebuild** the image | the cm4 pair rebuilds; build log: `otp-tfa-rpi4: bl31.bin … bytes, arm-trusted-firmware 2.12…`; the CM4 image's `config.txt` ends with the `[cm4]` block above |
| 2b.2 | BOOT on; **Run** on stage 2, **Connect fastboot gadget**, **Run** on stage 3 (open) | as in phase 1 (the gadget does not use TF-A) |
| 2b.3 | BOOT off, UART connected, power-cycle | UART: a `BL31:` banner from TF-A, then the kernel; SSH works |
| 2b.4 | `dmesg \| grep -i psci; nproc; grep . /sys/devices/system/cpu/vulnerabilities/spectre_v2 /sys/devices/system/cpu/vulnerabilities/spec_store_bypass` | `PSCIv1.1 detected in firmware`; 4 CPUs; `spectre_v2` and `spec_store_bypass` a `Mitigation: …` line (or `Not affected`) instead of Vulnerable |
| 2b.5 | phase 2's checks | the same results as without TF-A (sandbox probe, detections, AES, memory) |
| 2b.6 | `sudo poweroff` (BOOT off) | the module stays off until it is power-cycled |

**If it does not boot** (no TF-A banner, or nothing after it): keep the UART log, set `builds.image.cm4_tfa` back to
false, rebuild, BOOT on, stages 2-3 again; report.

**Pass:** the module boots through TF-A, the two lines report a mitigation, phase 2's results are unchanged. Then keep
`cm4_tfa` on for phase 3: the locked module gets TF-A inside its signed `boot.img`. Otherwise run phase 3 with it off.

## Phase 3: secure scenario (irreversible)

The secure run locks the module to its key and writes a root only it can open; pass = it boots unattended with the
root unlocked by its own OTP key.

Before: phases 1-2 passed, the station updated and its images rebuilt, the registry row backed up, the UART connected,
nRPIBOOT low (J2 or BOOT on), the module in RPIBOOT, **Connect board**.

| Step | Action | Expected | Record |
| --- | --- | --- | --- |
| 3.1 | Scenario **Secure**, **Provision** | the page notes that every stage is redone (the module ran open); one confirmation: `stage 1: program_pubkey=1`; type the serial | - |
| 3.2 | Stage 1 | signed EEPROM, plain `bootcode4.bin`; UART: `secure_boot_provision program_pubkey 1`, `OTP updated for key …`, `Revoke development key`; metadata `SECURE_BOOT_PROVISION=success`, `CUSTOMER_KEY_HASH` = the station's hash; the board card says "locked to this board's key" | stage-1 duration; the UART lines |
| 3.3 | Stage 2 | `bootfiles.bin` (with `2711/pubkey.bin`), signed `boot.img` + `boot.sig`; UART: the bootloader checks `boot.sig` and starts the gadget | time from `boot.img` to the gadget on USB |
| 3.4 | Stage 3 start | a module with an empty key slot: the gadget generates the device key. **`8726622b` holds one**: it is exported as it is, the page warns that it was in OTP before, the board card shows **Key origin**. Then "OTP device key stored on the server"; `getvar:public-key` answers | the fingerprint (`8726622b`: `9015b5f0…`). **Stop here** if the export fails, the fingerprint differs from phase 1's, or the page warns that OTP words of the key are zero; nothing irreversible happened in stage 3 yet |
| 3.5 | Confirm `oem fwcrypto init` + erase | the station builds the module's LUKS2 container (about 1.5 min), the ciphertext is flashed to `mmcblk0p2`, `oem cryptcheck mmcblk0p2` answers keyslot 0, `shutdown`: the module shuts down (and comes back in RPIBOOT while nRPIBOOT is low) | LUKS build time; stage-3 total; the `cryptcheck` answer |
| 3.6 | Remove J2 (BOOT off), power-cycle | UART/HDMI: (with TF-A its banner,) the initramfs unlocks the root with no prompt, `otp-growroot` grows partition, mapping and ext4 to the eMMC, cloud-init runs, SSH works | time from power-on to SSH |

**Pass:** the registry row ends `flashed`, scenario `secure`, OTP locked to our key, device key exported (origin
`existing` on `8726622b`), `verified = [{dev: mmcblk0p2, keyslot: 0}]`; the module boots to SSH without anyone typing a
passphrase.

## Phase 4: the locked module

The locked module must enforce what the station configured: signed boot, a key Linux cannot read, an aes-xts root on
the constant-time AES; pass = every row as expected, phase 2's checks repeated on top.

| Check | Expected |
| --- | --- |
| `vcgencmd bootloader_config` | `SIGNED_BOOT=1`, `ENABLE_SELF_UPDATE=0` |
| `ls /boot/firmware` | `boot.img`, `boot.sig`, `config.txt` and the first-boot files |
| `mount -o loop,ro /boot/firmware/boot.img /mnt; tail -n 2 /mnt/config.txt; grep -ac lock_device_private_key /mnt/start4.elf; ls /mnt; umount /mnt` | the last line `lock_device_private_key=1` under `[all]`; a count above 0; `kernel8.img`, `initramfs8`, no `kernel_2712.img` (with TF-A also `bl31.bin`) |
| `rpi-fw-crypto privkey --key-id 1 --out /tmp/k` | **fails** (the firmware keeps the key from Linux) |
| `rpi-fw-crypto pubkey --key-id 1 --out /tmp/pub.der` | succeeds; its SPKI sha256 = the device key fingerprint on the board card |
| `cryptsetup luksDump /dev/mmcblk0p2` | LUKS2, `aes-xts-plain64`, 512-bit key, sector 4096, keyslots 0 and 1 (1 = the recovery passphrase) |
| `lsblk` | `mmcblk0p2` → a crypt mapping → `/`, grown to the eMMC |
| `grep -A4 'name *: xts(aes)' /proc/crypto; lsmod \| grep aes_neon_bs` | driver `xts-aes-neonbs`; `aes_neon_bs` used by at least 1 (the root's mapping) |
| `cryptsetup benchmark -c aes-xts-plain64 -s 512` | record (compare with a Pi 5) |
| `dd if=/dev/mapper/<root mapping> of=/dev/null bs=4M count=256 iflag=direct` with `top` beside it | record MB/s and CPU load |
| phase 2's checks (AppArmor, cgroup, sandbox probe, vulnerabilities) | the same results as the open module |
| `sudo poweroff` with BOOT off | the module stays off until it is power-cycled (it does not reboot) |

**Optional negative check** (needs stages 2-3 again afterwards): replace `/boot/firmware/boot.sig` with the
signature of another board, power-cycle with nRPIBOOT released. Expected: the bootloader refuses `boot.img` (UART), the
module does not start Linux. Restore by running stages 2-3 again.

## Phase 5: failure paths and re-provisioning

The station must recover from the usual operator mistakes and re-provision a locked module without exporting its key
again; pass = each required case ends with a module that boots.

**Provision** runs only what a board still needs; for a board that is `flashed` it is disabled ("fully provisioned").
To repeat stages, use the **Run** button of each stage: **Run** on stage 2, then **Connect fastboot gadget** and
**Run** on stage 3.

| Case | How | Expected |
| --- | --- | --- |
| **Stage 3 again on the locked module** (required) | nRPIBOOT low; **Run** on stage 2, **Connect fastboot gadget**, **Run** on stage 3 | the gadget's signed `boot.img` carries `otp_keyexport=off`; no key export (the station holds the key, the page checks `getvar:public-key` against it); `cryptcheck` keyslot 0; the module boots |
| **Cable pulled during stage 3 flashing** (required) | pull the USB cable while pieces are flashed; replug, power-cycle with nRPIBOOT low | the page says the board was disconnected during stage 3 and that the gadget (it runs from RAM) is gone: **Run** stage 2, then stage 3 again; that finishes |
| **nRPIBOOT released too early** (required) | remove J2 / switch BOOT off right after stage 1 (within about 1 s of "Stage 1 done", before the recovery's reset), before stage 2 | the module boots from eMMC instead of RPIBOOT; the page waits **90 s** for it in RPIBOOT, then stops with "timed out after 90 s waiting for board … to re-enumerate (RPIBOOT)"; nRPIBOOT low again, a power-cycle and **Run** on stage 2 continue |
| Cable pulled during an **open** stage 1 | pull it while `pieeprom.bin` is sent | the page reports the disconnect; a power-cycle with nRPIBOOT low and **Run** on stage 1 repeat it cleanly. Never on purpose in the secure scenario except on a second sacrificial module (the assumed-lock path) |
| CM4 Lite (optional) | phases 1 and 3 on a CM4 Lite with an SD card | as on the eMMC module, storage `mmcblk0` = the SD card; then the Imager file for the locked Lite written to its card in a reader boots |
| Imager file on the locked eMMC module | ask for the image file on its board card | the station prepares it, but its note says an eMMC module cannot take it (run stage 3 again) |
| Pi 4 Model B (optional, open only, only if one already reaches RPIBOOT) | **Connect board**, **Provision** open | stage 1 fails: "a Raspberry Pi 4 Model B … the Compute Module 4 only"; every stage refused afterwards |
| **Pi 5 regression** (required) | an open run of a Pi 5 on the same station build | stages 1-3 pass as before (`bootcode5.bin`, `set_reboot_order=0x3`, the `clear` set); `otp-aes` does nothing there (`lsmod` shows no `aes_neon_bs`, `/proc/crypto` `xts-aes-ce`) |

## Measurements and reporting

Fill the CM4 column during the run and the Pi 5 column from the regression run; the numbers decide whether the Pi 5
timings and limits fit a CM4. The CM4 values so far are `8726622b`'s from phases 1 and 2.

| Measurement | Where | CM4 | Pi 5 |
| --- | --- | --- | --- |
| Board serial, `USER_BOARDREV` | board card, stage-1 report | `8726622b`, `a03141` | |
| ROM serial visible to Chrome (yes/no) | chrome://usb-internals | yes (`iSerialNumber=3`) | yes |
| Stage 1 duration, "still attached" retries | page log | about 21 s, 0 | |
| Re-enumeration after stage 1 (s) | page log timestamps | about 4 | |
| `boot.img` to gadget on USB (s), open / secure | page log | not measured / | |
| `erase:mmcblk0` (s) | page log | about 3 | |
| Stage 3 total (s), open / secure | page log | about 95 (1.6 GB set), 113 with the apps (1.9 GB) / | |
| Power-on to SSH (s), open / secure | stopwatch | not measured (`systemd-analyze` 47.5) / | |
| `xts(aes)` driver | `/proc/crypto` | `xts(ecb(aes-arm64))` before the fix; after: | |
| `cryptsetup benchmark` aes-xts 512b, encrypt / decrypt (MiB/s) | phase 2 / 4 | 63.8 / 70.2 (table-based), 65.0 / 58.5 (`xts-aes-neonbs`) | |
| Root read throughput (MB/s), CPU load | phase 4 `dd` | | |
| CPU vulnerabilities (lines that are not "Not affected") | `/sys/devices/system/cpu/vulnerabilities` | `spectre_v1` mitigated; `spectre_v2`, `spec_store_bypass` Vulnerable; with TF-A: | |
| Sandbox probe summary | phase 2 / 4 | 23 PASS, 2 INFO, 0 FAIL / | 23 PASS, 2 INFO, 0 FAIL |
| Detections per 5 s | provider journal | 24-25 | 25 |
| Free RAM with apps running (MiB) | `free -m` | 689 available of 905 | |

**Report:** one note per phase (pass / fail, the step that failed) with the UART log, the page log (Copy log) and the
job logs attached. After the run, update the status lines of the README ("Compute Module 4"), CLAUDE.md (Status) and
the wiki pages [Compute Module 4](Compute-Module-4) and [Testing and verification](Testing-and-Verification) with the
board serial and the date.

## Triage

Most CM4-specific failures point at one of the unconfirmed assumptions; this table maps a symptom to the assumption
and the next action.

| Symptom | Likely cause | Action |
| --- | --- | --- |
| Chrome lists no *BCM2711 Boot* | nRPIBOOT not low (J2, BOOT switch), wrong USB port, no WinUSB package for `0a5c:2711` | check the jumper or switch and the USB device port; the header's driver status; `rpiboot_setup.exe` |
| "the board reported no usable USB serial" at Connect | the BCM2711 ROM has no serial string (not seen on `8726622b`) | record chrome://usb-internals for the ROM and the second stage; stop: the station must key such boards by the second stage's serial (a code change) |
| Stage 1 stalls after `pieeprom.bin`, then fails | the WebUSB timings do not fit the 2711 recovery | UART log; run official `rpiboot -v -d <stage-1 dir> -j <dir>` on the same files (close the page) to tell the module from the page; report the timings |
| `EEPROM_UPDATE` not `success` | the EEPROM is write-protected (`EEPROM_nWP`) | release the write protection, power-cycle, run stage 1 again |
| Stage 1 verdict "… the Compute Module 4 only" | not a CM4 (`USER_BOARDREV` type) | stop; the station refuses it by design |
| No re-enumeration after stage 1 | nRPIBOOT released, or the recovery did not reboot | nRPIBOOT low, power-cycle, **Run** on stage 2 |
| Gadget never appears after `boot.img` | the bootloader rejected `boot.img` (secure: `boot.sig` / `2711/pubkey.bin`), or the gadget kernel does not start | UART log of the bootloader; compare the key hash in OTP with the station's |
| Secure stage 3: key export or `oem fwcrypto init` fails | the gadget's cut-down `start4cd.elf` lacks the `rpi-fw-crypto` key export (`getvar:public-key` worked on `8726622b`) | stop before `fwcrypto init`; report; the gadget then needs the full firmware for the CM4 (a code change) |
| The page warns that the device key was in OTP before | the module had a key before this station (`8726622b` did) | compare the fingerprint with phase 1's; acceptable on a test module; never ship such a module |
| `oem idpinit`: device class mismatch | the board got an `image.json` for another family | report with the stage-3 manifest (`image.device_class` must be `cm4`) |
| Locked module stops at the `(initramfs)` prompt | the firmware HMAC through `start4.elf`, `block-device-id` or the keyscript fails on the CM4 | at the prompt: `/usr/lib/cryptsetup/keyscripts/hwkey`, `rpi-fw-crypto` and `block-device-id` by hand, note errors; unlock with the recovery passphrase (keyslot 1, derived on the station from the board's `device_secret`) to inspect; report |
| `xts(aes)` driver `xts(ecb(aes-arm64))` on the new image | `otp-aes` did not load `aes_neon_bs` | `dmesg \| grep otp-aes`; `lsinitramfs /boot/firmware/initramfs8 \| grep -e otp-aes -e aes-neon-bs`; report |
| No kernel after TF-A (phase 2b) | `bl31.bin`, the armstub settings or the device tree TF-A patches | UART log; `cm4_tfa` back to false, rebuild, stages 2-3 again |
| With TF-A: "invalid magic at start of compressed archive", "Waiting for root device" | TF-A wrote over the initramfs (F10): the device tree sits right below it | `config.txt` (in `boot.img` on a locked module) must have `device_tree_address=0x4000000` under `[cm4]`; UART "Device tree loaded to 0x4000000" |
| `otp-growroot.service` failed | an old station image: `cryptsetup resize` needs the key, the HMAC is locked | update the station (`otp-growpart`), rebuild, stages 2-3 again |
| Module reboots on `poweroff` with BOOT off | the halt path through the bootloader does not hold on this carrier | record the UART log of the halt; report |
| Apps fail on the CM4 only | memory limits above RAM, page size, AppArmor | `aa-status`, `journalctl -u 'vn-app-*'`, `free -m`; compare with phase 2 of a Pi 5 |
| Disk I/O slow, CPU busy | software AES (no AES instructions) | record phase 4's numbers; a product decision, not a defect |

## Exit criteria

CM4 support counts as confirmed on hardware when every required item below is ticked; a failed one becomes a code
change and a repeat of its phase.

- [x] Phase 1 and phase 2 passed on an eMMC CM4 (open scenario), the sandbox probe at 0 FAIL (`8726622b`,
  2026-11-11)
- [x] Phase 2 AES row on the rebuilt image: `xts-aes-neonbs` (2026-11-11, `04e4fba`)
- [x] Phase 2b decided: TF-A boots the **secure** image with `device_tree_address` (2026-11-12, `4a967ba`, without
  UART); `cm4_tfa` on by default since 2026-11-13. The open image booted (2026-11-11); the secure one broke before
  the fix (F10)
- [x] Phase 3 passed: the module locked to its key, its device key exported, `cryptcheck` keyslot 0 (2026-11-12)
- [x] Phase 4 passed: unattended boot with the root unlocked, `privkey` refused, `pubkey` matching the registry,
  `xts-aes-neonbs` in use, `poweroff` holds (2026-11-12)
- [x] Phase 5 required cases passed: stage 3 again on the locked module, the cable pulled in stage 3, nRPIBOOT
  released too early (the page's side), the Pi 5 regression run (`d49c6c2e`) (2026-11-12)
- [x] Measurements filled in, CM4 and Pi 5 (report 2, §9)
- [x] README, CLAUDE.md and the wiki status updated with the board serial and the date (2026-11-12)
- [x] After the update: `otp-growroot` active, no `crypt_resize` warning (2026-11-12, `4a967ba`)

Afterwards, a separate decision: product hardening for CM4 deployments (hardware EEPROM write protection with
`eeprom_write_protect=1`, `program_arb=1` (now `provisioning.arb`), `program_jtag_lock=1`), and whether a module with
a device key of unknown
origin is refused.
