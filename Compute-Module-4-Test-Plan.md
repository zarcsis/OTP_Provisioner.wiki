# Compute Module 4 test plan

The procedure for the first run of the station on a real Compute Module 4, written on 2026-11-09. What differs on a
CM4 and why is on [Compute Module 4](Compute-Module-4); this page is the checklist to work through with a module on
the bench.

## Purpose and scope

This plan takes the station's Compute Module 4 support from "checked without a module" to "confirmed on hardware":
five phases on one sacrificial eMMC CM4, open scenario first, the irreversible secure scenario only after it passes.

**Station under test:** `master` at `c528057` (2026-11-09), gadget built for `pi5-family,cm4`, images `cm4-clear`
and `cm4-crypt` (rpi-image-gen v2.9.0, kernel `6.18.60+rpt-rpi-v8`).

**In scope:** stages 1-3 in both scenarios on a CM4 with eMMC; its first boot; the secure chain on the module
(signed boot, OTP lock, key lock, encrypted root); sandboxed apps; failure paths and re-provisioning; the
measurements below.

**Out of scope:** product hardening (EEPROM write protection, `program_arb`, `program_jtag_lock`); the Pi 4 Model B,
Pi 400 and CM4S beyond their refusal; the station on another machine. A Pi 5 regression run closes the plan; the
Pi 5 is otherwise covered by its earlier hardware runs and the e2e runner.

## Already verified without a module

Everything the station builds and serves for a CM4 has been checked against real artifacts or a mock board on
2026-11-09, so the phases below target only what a module can show.

| Check | Result |
| --- | --- |
| pytest (CM4 cases in `tests/test_cm4.py`) | 1252 passed, 3 skipped |
| Page self-test (a mock CM4 through stages 1-3, a slow second stage not taken for a refusal) | 642 checks passed |
| Real `stage1.sh` in Docker, CM4 and Pi 5, unsigned / secure / locked | 6 runs passed; CM4: 512 KiB EEPROM from `firmware-2711`, `bootcode4.bin` = plain `recovery.bin`, `bootconf.sig` verifies, embedded `pubkey.bin` = key hash |
| Gadget build for `pi5-family,cm4`; all four images | built (13 min; 57 min) |
| CM4 image sets inspected | device class `cm4`, ext4 4 KiB blocks, v8 kernel only (AppArmor, memcg, userns, seccomp, KPTI on), LUKS2 `aes-xts-plain64`, initramfs with `dm-crypt`, `aes-neon-bs`, `hwkey`, `rpi-fw-crypto`, `block-device-id`; every `start4*.elf` knows `lock_device_private_key` |
| Real `boot-slot.sh`, CM4 and Pi 5, open and secure | CM4 signed `boot.img` (35 MB): `kernel8.img`, `initramfs8`, `start4.elf`, `fixup4.dat`, lock line in `[all]` |
| e2e runner on the real artifacts, scenarios A-D (C, D = mock CM4) | 514 checks passed |

**Left for hardware** (see [Compute Module 4](Compute-Module-4#what-is-verified-and-what-is-not)): the BCM2711
ROM's USB serial, the WebUSB timings, the gadget's cut-down `start4cd.elf` serving `rpi-fw-crypto`, the initramfs
unlocking the root through the firmware HMAC, the eMMC erase time, the sandbox on a CM4, CPU mitigations and
disk-crypto speed.

## Equipment and preparation

One CM4 with eMMC and a CM4 IO Board are enough for every required phase; a UART adapter is what makes a failure
diagnosable.

| Item | Purpose |
| --- | --- |
| CM4 with eMMC, wireless, 2 GB RAM or more (**sacrificial**: locked to the station's key in phase 3) | the module under test |
| CM4 Lite with an SD card (optional) | the SD path and the Imager file (phase 5) |
| CM4 IO Board, its 12 V supply, a jumper for **J2** (nRPIBOOT) | RPIBOOT mode, power |
| Micro-USB data cable from the IO Board's USB slave port to the station | rpiboot and the fastboot gadget |
| USB-to-UART adapter on GPIO 14/15 (115200 baud) | bootloader and recovery logs (`uart_2ndstage=1`), the initramfs console |
| Ethernet cable or the test Wi-Fi; HDMI monitor + keyboard (optional) | SSH after first boot; the console if the root does not unlock |
| A Raspberry Pi 5 that went through the station before | the closing regression run |

**Station before phase 1:**

1. `git pull` to `c528057` or later; `uv run server.py`; signed in to Google.
2. Server builds: tools, gadget (`pi5-family,cm4`), image with `cm4-clear` and `cm4-crypt` all ready;
   `builds.image.families` includes `cm4`.
3. Windows: the page header's USB driver status shows the WinUSB package for `0a5c:2711` (install
   `rpiboot_setup.exe` if not).
4. OS image settings: an account with an SSH key, SSH on, the test Wi-Fi (or Ethernet), so the module is reachable
   after first boot.
5. `provisioning.jtag_lock` = false (keep VideoCore JTAG for failure analysis), `provisioning.confirm_irreversible` =
   true, `provisioning.recovery_passphrase` = true (a way into the encrypted root if unlocking fails).
6. Close `rpiboot.exe`, other tabs of the page and anything else that may claim the USB device.

## Safety rules

Two steps in this plan are forever, so the order of the phases is a gate: nothing secure runs before the open run
passed.

- **Irreversible:** `program_pubkey=1` (secure stage 1: the key hash burnt into OTP) and the OTP device key
  generation (secure stage 3). `program_jtag_lock` stays off. After phase 3 the module boots only code signed with
  its key, and only this station's registry holds that key.
- **Back up the registry row** of the module (its `rsa_private_pem`) before phase 3: copy the `modules` sheet row
  somewhere safe. Losing it bricks the module for any station.
- **Order:** phase 1 → 2 → 3 → 4 → 5. Start phase 3 only when phases 1 and 2 passed without an open triage item.
- **The EEPROM must not be write-protected** (`EEPROM_nWP` not pulled low on the carrier).
- **Record everything:** the UART log of every stage, the page log (Copy log), the job logs of the stage's quick
  builds, and the values under [Measurements](#measurements-and-reporting).
- **One module, one tab:** never two modules on the station or two tabs of the page at once; never `rpiboot.exe`
  beside the page.
- A Pi 4 Model B, Pi 400 or CM4S only ever in the **open** scenario: the station recognises it after stage 1, too
  late to undo a `program_pubkey`.

## Phase 1: open scenario

The open run proves the USB side and the three stages on a CM4 without writing OTP; pass = the module boots its new
OS with the jumper removed.

| Step | Action | Expected | Record |
| --- | --- | --- | --- |
| 1.1 | Fit J2, connect the USB slave port, power on; **Connect board** | Chrome lists *BCM2711 Boot*; the board card shows an 8-hex serial and `BCM2711 · Pi 4 / CM4` | the serial; whether Chrome's list showed it (chrome://usb-internals: the ROM's serial string) |
| 1.2 | Scenario **Open**, **Provision** | no confirmation for stage 1; log "Sending bootcode4.bin … from server stage 1"; UART: recovery flashes the EEPROM | stage-1 duration; count of "still attached" retries |
| 1.3 | Stage 1 report | metadata `EEPROM_UPDATE=success`, `USER_BOARDREV` with board type `0x14` (for example `c03141`); verdict ok | `USER_BOARDREV`, `MAC_ADDR`, `CUSTOMER_KEY_HASH` (all zeros) |
| 1.4 | The module reboots by itself | it re-enumerates as *BCM2711 Boot* within 90 s (the jumper is fitted); Select device if Chrome asks | time to re-enumerate |
| 1.5 | Stage 2 | log "Sending bootcode4.bin … from bootfiles.bin:2711/bootcode4.bin", then `config.txt`, `boot.img`; the gadget appears as `18d1:4e40` | time from `boot.img` to the gadget on USB |
| 1.6 | **Connect fastboot gadget** | `getvar:product` = "Raspberry Pi Compute Module 4 Rev …", `serialno` = 16 hex ending in the 8-hex serial | `version-bootloader`, `mmc-cid`, `block-devices` |
| 1.7 | Stage 3 (confirm the erase) | `erase:mmcblk0`, `oem idpinit` accepted (device class `cm4`), pieces flashed to `mmcblk0p1` / `p2`, `oem idpdone`, `shutdown`: the gadget leaves USB, the module halts | erase time; stage-3 total time |
| 1.8 | Remove J2, power-cycle the module | it boots Raspberry Pi OS from eMMC, cloud-init applies the host name, account, SSH and Wi-Fi; SSH works | time from power-on to SSH |

**Pass:** every step as expected; the registry row ends `flashed`, scenario `open`, `boardrev` recorded, OTP not
locked.

## Phase 2: the open module after first boot

The open module must run the CM4 image as built and the sandboxed apps exactly as a Pi 5 does; pass = every row
below as expected and the sandbox probe at 0 FAIL.

Over SSH, as root unless noted:

| Check | Expected |
| --- | --- |
| `tr -d '\0' < /proc/device-tree/model; getconf PAGESIZE; uname -r` | `Raspberry Pi Compute Module 4 …`, `4096`, `6.18.…-rpi-v8` |
| `cat /proc/cmdline` | contains `apparmor=1 security=apparmor cgroup_enable=memory` |
| `findmnt /; tune2fs -l /dev/mmcblk0p2 \| grep 'Block size'` | `/dev/mmcblk0p2` ext4 (or its by-slot link), `4096`; the file system grown to the eMMC |
| `vcgencmd bootloader_version; vcgencmd bootloader_config` | the `latest` channel's release (2026-10-23 or later); the station's `boot.conf`; no `SIGNED_BOOT=1` |
| host name, account, SSH key login, Wi-Fi | as set in the OS image panel |
| `aa-status` | AppArmor enabled, the apps' profiles in enforce mode |
| `cat /sys/fs/cgroup/cgroup.controllers` | includes `memory` |
| [Sandboxed apps → How to check it](Sandboxed-Apps#how-to-check-it) (units, `vnapps.slice`, provider journal, `ps -eo user,label`, `podman inspect`) | as on a Pi 5; the apps' UIDs in their slot range |
| the sandbox probe's summary inside the app's container | `23 PASS, 2 INFO, 0 FAIL` |
| the provider's journal | detections arriving; record the rate (25 per 5 s on a Pi 5) |
| `free -m` with the apps running | the sum of the apps' `memory=` limits below the free RAM |
| `grep . /sys/devices/system/cpu/vulnerabilities/*` | record every line (compare with a Pi 5) |
| `grep -A4 'name *: xts(aes)' /proc/crypto` (after `modprobe dm-crypt` if empty) | record the driver; expected `xts-aes-neonbs` |

**Pass:** every check as expected; any difference from the Pi 5 in the sandbox is a finding, not a pass.

## Phase 3: secure scenario (irreversible)

The secure run locks the module to its key and writes a root only it can open; pass = it boots unattended with the
root unlocked by its own OTP key.

Before: phases 1-2 passed, the registry row backed up, J2 fitted, the module in RPIBOOT, **Connect board**.

| Step | Action | Expected | Record |
| --- | --- | --- | --- |
| 3.1 | Scenario **Secure**, **Provision** | the page notes that every stage is redone (the module ran open); one confirmation: `stage 1: program_pubkey=1`; type the serial | - |
| 3.2 | Stage 1 | signed EEPROM, plain `bootcode4.bin`; UART: `secure_boot_provision program_pubkey 1`, `OTP updated for key …`, `Revoke development key`; metadata `SECURE_BOOT_PROVISION=success`, `CUSTOMER_KEY_HASH` = the station's hash; the board card says "locked to this board's key" | stage-1 duration; the UART lines |
| 3.3 | Stage 2 | `bootfiles.bin` (with `2711/pubkey.bin`), signed `boot.img` + `boot.sig`; UART: the bootloader checks `boot.sig` and starts the gadget | time from `boot.img` to the gadget on USB |
| 3.4 | Stage 3 start | log: the OTP key slot is empty, the gadget generates the device key; "OTP device key stored on the server"; `getvar:public-key` answers | **stop here if the export fails** (triage: the gadget's firmware); nothing irreversible happened in stage 3 yet |
| 3.5 | Confirm `oem fwcrypto init` + erase | the station builds the module's LUKS2 container (about 1.5 min), the ciphertext is flashed to `mmcblk0p2`, `oem cryptcheck mmcblk0p2` answers keyslot 0, `shutdown`, the module halts | LUKS build time; stage-3 total |
| 3.6 | Remove J2, power-cycle | UART/HDMI: the initramfs unlocks the root with no prompt, `otp-growroot` grows partition, mapping and ext4 to the eMMC, cloud-init runs, SSH works | time from power-on to SSH |

**Pass:** the registry row ends `flashed`, scenario `secure`, OTP locked to our key, device key exported,
`verified = [{dev: mmcblk0p2, keyslot: 0}]`; the module boots to SSH without anyone typing a passphrase.

## Phase 4: the locked module

The locked module must enforce what the station configured: signed boot, a key Linux cannot read, an aes-xts root;
pass = every row as expected, phase 2's checks repeated on top.

| Check | Expected |
| --- | --- |
| `vcgencmd bootloader_config` | `SIGNED_BOOT=1`, `ENABLE_SELF_UPDATE=0` |
| `ls /boot/firmware` | `boot.img`, `boot.sig`, `config.txt` and the first-boot files |
| `mount -o loop,ro /boot/firmware/boot.img /mnt; tail -n 2 /mnt/config.txt; grep -ac lock_device_private_key /mnt/start4.elf; ls /mnt; umount /mnt` | the last line `lock_device_private_key=1` under `[all]`; a count above 0; `kernel8.img`, `initramfs8`, no `kernel_2712.img` |
| `rpi-fw-crypto privkey --key-id 1 --out /tmp/k` | **fails** (the firmware keeps the key from Linux) |
| `rpi-fw-crypto pubkey --key-id 1 --out /tmp/pub.der` | succeeds; its SPKI sha256 = the device key fingerprint on the board card |
| `cryptsetup luksDump /dev/mmcblk0p2` | LUKS2, `aes-xts-plain64`, 512-bit key, sector 4096, keyslots 0 and 1 (1 = the recovery passphrase) |
| `lsblk` | `mmcblk0p2` → a crypt mapping → `/`, grown to the eMMC |
| `grep -A4 'name *: xts(aes)' /proc/crypto` | the driver in use; expected `xts-aes-neonbs` |
| `cryptsetup benchmark -c aes-xts-plain64 -s 512` | record (compare with a Pi 5) |
| `dd if=/dev/mapper/<root mapping> of=/dev/null bs=4M count=256 iflag=direct` with `top` beside it | record MB/s and CPU load |
| phase 2's checks (AppArmor, cgroup, sandbox probe, vulnerabilities) | the same results as the open module |

**Optional negative check** (needs stages 2-3 again afterwards): replace `/boot/firmware/boot.sig` with the
signature of another board, power-cycle without J2. Expected: the bootloader refuses `boot.img` (UART), the module
does not start Linux. Restore by provisioning stages 2-3 again.

## Phase 5: failure paths and re-provisioning

The station must recover from the usual operator mistakes and re-provision a locked module without exporting its key
again; pass = each required case ends with a module that boots.

| Case | How | Expected |
| --- | --- | --- |
| **Stage 3 again on the locked module** (required) | J2 fitted, **Provision** stages 2-3 | the gadget's signed `boot.img` carries `otp_keyexport=off`; no key export (the station holds the key, the page checks `getvar:public-key` against it); `cryptcheck` keyslot 0; the module boots |
| **Cable pulled during stage 3 flashing** (required) | pull the micro-USB while pieces are flashed; replug, power-cycle with J2 | the page reports the disconnect; **Provision** runs stages 2-3 again and finishes |
| **Jumper removed too early** (required) | remove J2 after stage 1, before stage 2 | the module boots from eMMC instead of RPIBOOT; the page waits; refitting J2 and power-cycling lets stage 2 continue |
| Cable pulled during an **open** stage 1 | pull it while `pieeprom.bin` is sent | the page reports the disconnect; a power-cycle with J2 and **Provision** repeat stage 1 cleanly. Never on purpose in the secure scenario except on a second sacrificial module (the assumed-lock path) |
| CM4 Lite (optional) | phases 1 and 3 on a CM4 Lite with an SD card | as on the eMMC module, storage `mmcblk0` = the SD card; then the Imager file for the locked Lite written to its card in a reader boots |
| Imager file on the locked eMMC module | ask for the image file on its board card | the station prepares it, but its note says an eMMC module cannot take it (run stage 3 again) |
| Pi 4 Model B (optional, open only, only if one already reaches RPIBOOT) | **Connect board**, **Provision** open | stage 1 fails: "a Raspberry Pi 4 Model B … the Compute Module 4 only"; every stage refused afterwards |
| **Pi 5 regression** (required) | an open run of a Pi 5 on the same station build | stages 1-3 pass as before (`bootcode5.bin`, `set_reboot_order=0x3`, the `clear` set) |

## Measurements and reporting

Fill the CM4 column during the run and the Pi 5 column from the regression run; the numbers decide whether the Pi 5
timings and limits fit a CM4.

| Measurement | Where | CM4 | Pi 5 |
| --- | --- | --- | --- |
| Board serial, `USER_BOARDREV` | board card, stage-1 report | | |
| ROM serial visible to Chrome (yes/no) | chrome://usb-internals | | yes |
| Stage 1 duration, "still attached" retries | page log | | |
| Re-enumeration after stage 1 (s) | page log timestamps | | |
| `boot.img` to gadget on USB (s), open / secure | page log | | |
| `erase:mmcblk0` (s) | page log | | |
| Stage 3 total (s), open / secure | page log | | |
| Power-on to SSH (s), open / secure | stopwatch | | |
| `xts(aes)` driver | `/proc/crypto` | | |
| `cryptsetup benchmark` aes-xts 512b, encrypt / decrypt (MiB/s) | phase 4 | | |
| Root read throughput (MB/s), CPU load | phase 4 `dd` | | |
| CPU vulnerabilities (lines that are not "Not affected") | `/sys/devices/system/cpu/vulnerabilities` | | |
| Sandbox probe summary | phase 2 / 4 | | 23 PASS, 2 INFO, 0 FAIL |
| Detections per 5 s | provider journal | | 25 |
| Free RAM with apps running (MiB) | `free -m` | | |

**Report:** one note per phase (pass / fail, the step that failed) in an issue of the repository, with the UART log,
the page log (Copy log) and the job logs attached. After the run, update the status lines of the README ("Compute
Module 4"), CLAUDE.md (Status) and the wiki pages [Compute Module 4](Compute-Module-4) and
[Testing and verification](Testing-and-Verification) with the board serial and the date.

## Triage

Most CM4-specific failures point at one of four unconfirmed assumptions; this table maps a symptom to the assumption
and the next action.

| Symptom | Likely cause | Action |
| --- | --- | --- |
| Chrome lists no *BCM2711 Boot* | J2 not fitted, wrong USB port, no WinUSB package for `0a5c:2711` | check the jumper and the USB slave port; the header's driver status; `rpiboot_setup.exe` |
| "the board reported no usable USB serial" at Connect | the BCM2711 ROM has no serial string (unconfirmed assumption) | record chrome://usb-internals for the ROM and the second stage; stop: the station must key such boards by the second stage's serial (a code change) |
| Stage 1 stalls after `pieeprom.bin`, then fails | the WebUSB timings do not fit the 2711 recovery | UART log; run official `rpiboot -v -d <stage-1 dir> -j <dir>` on the same files (close the page) to tell the module from the page; report the timings |
| `EEPROM_UPDATE` not `success` | the EEPROM is write-protected (`EEPROM_nWP`) | release the write protection, power-cycle, run stage 1 again |
| Stage 1 verdict "… the Compute Module 4 only" | not a CM4 (`USER_BOARDREV` type) | stop; the station refuses it by design |
| No re-enumeration after stage 1 | J2 removed, or the recovery did not reboot | refit J2, power-cycle, **Provision** |
| Gadget never appears after `boot.img` | the bootloader rejected `boot.img` (secure: `boot.sig` / `2711/pubkey.bin`), or the gadget kernel does not start | UART log of the bootloader; compare the key hash in OTP with the station's |
| Secure stage 3: `getvar:public-key` empty, key export or `oem fwcrypto init` fails | the gadget's cut-down `start4cd.elf` lacks the `rpi-fw-crypto` service (unconfirmed) | stop before `fwcrypto init`; report; the gadget then needs the full firmware for the CM4 (a code change) |
| `oem idpinit`: device class mismatch | the board got an `image.json` for another family | report with the stage-3 manifest (`image.device_class` must be `cm4`) |
| Locked module stops at the `(initramfs)` prompt | the firmware HMAC through `start4.elf`, `block-device-id` or the keyscript fails on the CM4 | at the prompt: `/usr/lib/cryptsetup/keyscripts/hwkey`, `rpi-fw-crypto` and `block-device-id` by hand, note errors; unlock with the recovery passphrase (keyslot 1, derived on the station from the board's `device_secret`) to inspect; report |
| Apps fail on the CM4 only | memory limits above RAM, page size, AppArmor | `aa-status`, `journalctl -u 'vn-app-*'`, `free -m`; compare with phase 2 of a Pi 5 |
| Disk I/O slow, CPU busy | software AES (no AES instructions) | record phase 4's numbers; a product decision, not a defect |

## Exit criteria

CM4 support counts as confirmed on hardware when every required item below is ticked; a failed one becomes a code
change and a repeat of its phase.

- [ ] Phase 1 and phase 2 passed on an eMMC CM4 (open scenario), the sandbox probe at 0 FAIL
- [ ] Phase 3 passed: the module locked to its key, its device key exported, `cryptcheck` keyslot 0
- [ ] Phase 4 passed: unattended boot with the root unlocked, `privkey` refused, `pubkey` matching the registry
- [ ] Phase 5 required cases passed: stage 3 again on the locked module, the cable pulled in stage 3, the jumper
  removed too early, the Pi 5 regression run
- [ ] Measurements filled in, CM4 and Pi 5
- [ ] README, CLAUDE.md and the wiki status updated with the board serial and the date

Afterwards, a separate decision: product hardening for CM4 deployments (hardware EEPROM write protection with
`eeprom_write_protect=1`, `program_arb=1`, `program_jtag_lock=1`).
