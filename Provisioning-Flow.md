# Provisioning flow

A board goes through three stages. Each stage is a manifest from the server, a run of the page against the
board, and a verdict from the server. The page skips the stages that are already done, and a failed stage resumes
from where it stopped.

```mermaid
flowchart LR
    R["RPIBOOT<br/>boot ROM 0a5c:2712 (CM4: 0a5c:2711)"] -->|"stage 1: rpiboot<br/>recovery + pieeprom.bin"| R2["RPIBOOT again<br/>(Pi 5: reboot order; CM4: jumper)"]
    R2 -->|"stage 2: rpiboot<br/>bootfiles.bin + boot.img"| F["fastboot gadget<br/>18d1:4e40"]
    F -->|"stage 3: fastboot<br/>key export, IDP, cryptcheck"| O["powered off<br/>with the OS on its card"]
    O -->|"own power supply"| FB["first boot:<br/>account, SSH, Wi-Fi"]
```

| Stage | Protocol | What the board does | Registry stage after success |
| --- | --- | --- | --- |
| 1 · EEPROM & OTP | rpiboot | Boots `bootcode5.bin` (the recovery program; `bootcode4.bin` on a CM4) from USB, flashes `pieeprom.bin` + `.sig`, (secure) burns the key hash into OTP, reports its metadata, reboots straight back into RPIBOOT. | `eeprom` |
| 2 · Fastboot gadget | rpiboot | Boots `bootfiles.bin` + `boot.img`: a small Linux (pi-gen-micro) with the station's `rpi-fastbootd`. Re-enumerates as a fastboot device with a 16-hex serial. | `gadget` |
| 3 · Image | fastboot | Exports its OTP device key (secure, once), partitions the card, writes the OS as sparse pieces, (secure) proves its key opens the encrypted root, powers off. | `flashed` |

## Stage 1 · EEPROM & OTP

1. The operator holds the power button, plugs in USB-C and releases the button. The boot ROM enumerates as
   *BCM2712 Boot* (`0a5c:2712`). A Compute Module 4 enters RPIBOOT through its nRPIBOOT jumper instead and
   enumerates as *BCM2711 Boot* (`0a5c:2711`); see [Compute Module 4](Compute-Module-4).
2. The page sends the second stage, `bootcode5.bin` from `recovery.bin`. **Which one** matters in the secure
   scenario: a board without a key hash in OTP runs only the plain one; a locked board runs only the one
   counter-signed with its key (see [Secure boot](Secure-Boot)). A CM4's ROM asks for `bootcode4.bin` and runs the
   plain `recovery.bin` whatever its OTP holds: there is nothing to choose.
3. The recovery program re-enumerates and asks for files: `config.txt`, `pieeprom.bin`, `pieeprom.sig`. The
   page serves them from the manifest. Stage 1's `config.txt` holds `set_reboot_order=0x3` and
   `recovery_reboot=1`, so the board reboots straight back into RPIBOOT, and in the secure scenario
   `program_pubkey=1` (and `program_jtag_lock=1` with `provisioning.jtag_lock`). A CM4's has no
   `set_reboot_order` (a BCM2712 feature): it comes back in RPIBOOT because its jumper stays fitted.
4. The board reports its metadata as file requests of the form `*KEY*VALUE*`: MAC address, `FACTORY_UUID`
   (C40-encoded, decoded by a line-by-line port of usbboot's `decode_duid.c`), board revision (`USER_BOARDREV`, which
   tells a CM4 from a Pi 4 Model B), `CUSTOMER_KEY_HASH`, `SECURE_BOOT_PROVISION`, … The page posts them with the
   result.
5. Verdict (server): the EEPROM was served completely; in the secure scenario `SECURE_BOOT_PROVISION=success`
   and `CUSTOMER_KEY_HASH` equal to the hash the station computed from the board's RSA key; a BCM2711 board must
   report a CM4.

The EEPROM image is built by the official `update-pieeprom.sh` from the rpi-eeprom firmware of the `latest`
channel (`provisioning.firmware_channel`; `firmware-2712`, or `firmware-2711` for a CM4), with the station's
`boot.conf` (`provisioning.boot_conf`, default `BOOT_UART=1`, `POWER_OFF_ON_HALT=1`, `BOOT_ORDER=0xf2461`).

## Stage 2 · Fastboot gadget

The board is in RPIBOOT again. The page serves `bootfiles.bin` (a tar with the second stages for the 2712 and the
2711 and their config) and `boot.img` (a FAT image with the kernel and the gadget's initramfs). In the secure
scenario the bootloader insists on `boot.sig`, and `bootfiles.bin` carries a counter-signed `bootcode5.bin` and the
board's public key as `2712/pubkey.bin` (the usbboot 2026-10-23 bootloader reads the key that verifies `boot.img`
from there when booting over rpiboot). For a CM4, `2711/bootcode4.bin` stays as it is and `2711/pubkey.bin` is
added.

One gadget boots both families (`builds.gadget.targets`, default `pi5-family,cm4`); stage 2 refuses a board whose
family no target covers (see [Fastboot gadget](Fastboot-Gadget)).

The gadget boots Linux, starts `otp-keyexport` (before `rpi-fastbootd`) and then `rpi-fastbootd`, and appears
on USB as `18d1:4e40`. The page asks the operator to connect it (Chrome needs a permission for every new
device).

## Stage 3 · Image

Before anything else the page compares the gadget's `getvar:serialno` with the board being provisioned; a gadget
of another board is refused. Then:

| Step | Open | Secure |
| --- | --- | --- |
| 1 | — | **Key export** (only while the station does not hold the key): `oem upload-file` + `upload` of `key.der`; a blank slot is first asked to generate one (irreversible). The page posts it to `/device-key`; the server checks it against `getvar:public-key`. |
| 2 | — | **Manifest again**: now the server builds the board's LUKS2 container (about 1.5 min) and lists its pieces. |
| 3 | — (the open scenario writes nothing to OTP) | `oem fwcrypto init` (idempotent: the key exists by now), `getvar:public-key` |
| 4 | `erase` of the card (`provisioning.erase_storage`), then 3 s for udev to settle | the same |
| 5 | `oem idpinit` (which checks the `image.json`'s device class against the board's model), `oem idpwrite` (partition table from the board's `image.json`) | the same; the encrypted root is a plain partition there, the ciphertext goes raw |
| 6 | for every `oem idpgetblk`: `download` + `flash` of the sparse piece | the same, with the boot partition re-signed for the board and the ciphertext pieces |
| 7 | — | **`oem cryptcheck mmcblk0p2`**: the board derives its LUKS key from OTP and tests it against the container without opening it; the answer must be `keyslot 0` |
| 8 | `oem idpdone`, `shutdown` (the board powers off; a CM4 halts) | the same |

Verdict (server): every piece was flashed; in the secure scenario the station holds the exported key and the
result carries `verified = [{dev, keyslot: 0}]`. Nothing else is accepted.

**Why stage 3 ends with power-off.** The first boot of a freshly flashed board configures it (account, SSH,
Wi-Fi). A board unplugged from the station during that first boot on 2026-10-06 lost its Wi-Fi and SSH for good.
Powering off makes the operator move it to its own supply first. See [OS image](OS-Image) for the other half of
that fix.

## The operator's part

1. Pick **Open** or **Secure** for the board (a board locked to its key is always secure).
2. Insert the SD card, hold the power button, plug USB-C, release. (A CM4: fit the nRPIBOOT jumper, connect its
   USB device port, power it on; no card for a CM4 with eMMC.)
3. **Connect board**, pick *BCM2712 Boot* (*BCM2711 Boot* for a CM4). The page registers the board (`hello`); its
   secrets are generated on first contact and reused afterwards.
4. **Provision**. Before any irreversible step (OTP writes, device key generation, erase) the page lists what
   will happen and asks the operator to **type the serial** (`provisioning.confirm_irreversible`).
5. Stages 1 and 2 run; **Connect fastboot gadget**; stage 3 runs and powers the board off (halts a CM4).
6. Unplug, power the board from its own supply (a CM4: remove the jumper first, or it comes up in RPIBOOT again).

## USB and WebUSB: the rules that were paid for

Every number below was set against a real board (a Pi 5) after something broke. Shortening them re-opens closed
bugs. Whether they fit a CM4 is not confirmed on hardware yet.

| Rule | Value | Why |
| --- | --- | --- |
| Wait before opening a new enumeration (`settleMs`) | 1 s | Opened 2 ms after `connect`, the Pi 5 second stage stopped reading `pieeprom.bin` at a random offset. `rpiboot` sleeps 1 s before `libusb_open`. |
| Ask for nothing after `pieeprom.bin` and after any file ≥ 1 MiB (`busySettleMs`) | 12 s | Chrome/WinUSB ends a control transfer after about 5 s; rpiboot waits up to 20 s in one read. The board is busy that long (recovery writing a signed EEPROM ~4 s, the second stage checking a signed `boot.img` 9–13 s). A request cut off while it is busy knocks it out of step: one more answer, then minutes of silence. `rpiboot.exe` went through on the same board and files, which is how the page was proven to be the cause. |
| Ignore a failed reply to the final `Done` | — | rpiboot does the same; the gadget may already be starting. |
| Refused second stage detection (`secondStageRejectMs`) | 15 s | A second stage that runs makes the ROM leave USB within a second or two. Still there after 15 s means the ROM refused it (wrong variant for the OTP state). Armed only when the stage-1 manifest names a recovery variant (a BCM2712): a CM4's ROM runs the one second stage there is, so a slow start there is no refusal. |
| File server retry / idle limit | every 1 s / 180 s | The board may ask again; an attached board that asks for nothing for 3 minutes is given up. |
| Bulk-stall watchdog | 10 s | A board that stops reading mid-file is reported, not waited for forever. |
| rpiboot bulk pieces | 16 KiB | as usbboot |
| Fastboot data phase | every `transferOut` but the last a multiple of 64 KiB; 1 MiB chunks | The gadget reads the data phase with 64 KiB io_uring reads. |
| Fastboot command / response | ≤ 256 bytes | protocol frame |
| Sparse piece size | ≤ 256 MiB (`max-download-size`) | The server splits images with `simg2simg`. |

Other things to know:

* **A re-enumeration is a new `USBDevice`.** Code that keeps the old object hangs. `runSession()` and
  `Flow._waitForDevice()` encode the rules (same-board filter by serial, "not the enumeration we already had").
* **Permissions are per device.** The ROM, the second stage and the gadget are three devices for Chrome.
* **Only one program may claim the interface.** `rpiboot.exe`, a second tab, or a dangling `ssh.exe` with an
  inherited handle break the page.
* **Windows needs WinUSB** bound to `0a5c:2712` and `18d1:4e40`, and to `0a5c:2711` for a CM4 (`rpiboot_setup.exe`
  from usbboot does it; the page header's driver status says whether the CM4 package is there); Linux needs udev
  `uaccess` rules for the same ids.
* **Manifests pin bytes.** If a file changed on the server since the manifest was issued (a rebuild), its download
  answers 409 and the stage must be restarted, not resumed.

## How to check it

* `uv run python -B tests/web/run_e2e.py` drives both scenarios through the real server and the real artifacts
  against a mock Pi 5 (boot ROM, second-stage file server, the station's fastbootd with its allowlist; scenarios A
  and B) and a mock CM4 (C and D).
* `uv run python -B tests/web/run_selftest.py` runs the page against a fake API and the mock board (a Pi 5 and a
  CM4).
* When a transfer misbehaves on hardware, run the official `rpiboot.exe -v -d <stage dir> -j <dir>` against the
  same files with the page closed. It is the quickest way to tell the board from the client.
* On the board after stage 3: the first boot (account, SSH, Wi-Fi) is the end-to-end check of the open scenario;
  the secure one is covered on [Secure boot](Secure-Boot) and [Disk encryption](Disk-Encryption).
