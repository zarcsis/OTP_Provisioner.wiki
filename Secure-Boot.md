# Secure boot ("closing the boot")

In the secure scenario the station **closes the boot** of a board: from then on the board runs only code signed
with a key that belongs to that board alone, and the operating system it runs cannot read the board's secret
device key. This page explains each link of that chain, why it is built the way it is, and how to check it.

What "closed" means, concretely:

1. The **boot ROM** runs only a second stage counter-signed with the board's key (the SHA-256 of its public key
   is in OTP).
2. The **EEPROM bootloader** has a signed configuration (`SIGNED_BOOT=1`, no self-update) and carries the
   board's public key.
3. The bootloader boots only a **`boot.img` with a valid `boot.sig`**. The kernel, the initramfs, `config.txt` and
   `cmdline.txt` all live inside `boot.img`.
4. Inside that signed `config.txt`, **`lock_device_private_key=1`** keeps the raw OTP device key away from Linux.
5. Optionally, **JTAG is disabled** for good (`provisioning.jtag_lock`).

The disk encryption that builds on this is on [Disk encryption](Disk-Encryption).

This page describes the Raspberry Pi 5 (BCM2712). A Compute Module 4 (BCM2711) gets the same chain with three weaker
links: its boot ROM runs any second stage Raspberry Pi signed (point 1 does not hold), its key lock is applied by
`start4.elf` inside `boot.img` instead of the EEPROM, and it has no AES instructions. See
[On a Compute Module 4](#on-a-compute-module-4) below and [Compute Module 4](Compute-Module-4).

## The chain of trust

```mermaid
flowchart TB
    OTP["OTP: customer key hash<br/>sha256 of the board's RSA public key"]
    ROM["Boot ROM"]
    BC["bootcode5.bin<br/>(counter-signed with the board key)"]
    EE["EEPROM bootloader<br/>signed boot.conf, embedded public key,<br/>SIGNED_BOOT=1, ENABLE_SELF_UPDATE=0"]
    BI["boot.img + boot.sig<br/>kernel, initramfs, config.txt, cmdline.txt"]
    LK["config.txt: lock_device_private_key=1<br/>(Linux cannot read the raw OTP key)"]
    OS["Linux; the initramfs unlocks the root<br/>with the firmware HMAC of the OTP key"]
    OTP --> ROM --> BC --> EE --> BI --> LK --> OS
```

Each arrow is a signature check by the stage before. Nothing in the chain is protected by secrecy of the code;
it is all protected by the board's RSA private key, which only the station holds.

## Per-board keys

At first contact (`hello`) the server generates, once and for good
([`secrets_gen.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/secrets_gen.py)):

| Secret | Content |
| --- | --- |
| `rsa_private_pem` / `rsa_public_pem` | RSA-2048 boot-signing key (the BCM2712 and the BCM2711 support RSA-2048 only) |
| `customer_key_hash` | `sha256(n as 256 little-endian bytes ‖ e as 8 little-endian bytes)`: the hash of the 264-byte bootloader key blob, **not** of the PEM or DER |
| `device_secret` | 32 random bytes, the root of the optional LUKS recovery passphrase |

**Why one key per board.** A key that leaks opens one board, not a fleet, and a board can be handed over (with
its key) without affecting any other. The cost is that the station must keep one key per board forever.

**Losing a board's RSA key bricks it for the station.** A locked board runs only code signed with that key; there
is no reset. Whatever replaces the spreadsheet in production must back up `rsa_private_pem` before stage 1 runs.

**The hash and the key belong together.** The server recomputes `customer_key_hash` from the record's RSA key and
refuses stage 1 (409) if they differ, or if the record has a hash but lost its PEMs. `stage1.sh` gets the expected
hash as `EXPECT_CKH` and dies if `public.pem` or the key embedded in `pieeprom.bin` hashes to anything else. Two
independent checks, because a wrong hash burnt into OTP is forever.

## Stage 1: the signed EEPROM and the OTP write

[`docker/scripts/stage1.sh`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/scripts/stage1.sh)
runs the official `update-pieeprom.sh` in the tools image:

* `boot.conf` (`provisioning.boot_conf`) gets `SIGNED_BOOT=1` and `ENABLE_SELF_UPDATE=0`. Both count as present
  only when every assignment of the key is in `[all]` (or before the first section) with exactly that value;
  otherwise every assignment is removed and the value is appended under a trailing `[all]`. A `SIGNED_BOOT` in an
  unsigned `boot.conf` is removed.
* The config is signed with the board's key and the public key is embedded in `pieeprom.bin`.
* The recovery's `config.txt` gets `program_pubkey=1` while the board is not locked yet (and `program_jtag_lock=1`
  with `provisioning.jtag_lock`).

The board reports `SECURE_BOOT_PROVISION` and its `CUSTOMER_KEY_HASH`. The verdict requires `success` and the
hash the station computed. Only then does the registry record the board as locked to its key.

**JTAG lock.** `program_jtag_lock=1` only takes on a board whose OTP holds a key hash, so it can also be added by a
later secure stage 1 of a locked board, but never taken back. When it was sent, the verdict also requires the board
to report `JTAG_LOCKED=1`; a missing or `0` report fails the stage. A board that has reported it keeps it in the
registry (`facts.jtag_locked`, the **JTAG** line of the board card) and is not sent `program_jtag_lock=1` again.

**Why `ENABLE_SELF_UPDATE=0`, and `rpi-eeprom-update` off in the secure image.** The bootloader is signed for
this board and only the station may change it. A bootloader that updates itself from the boot partition, or an OS
service that schedules an update, would at best fail and at worst leave the board on a configuration nobody
signed.

## Two second stages, and a ROM that does not say which it wants

The BCM2712 boot ROM runs the **plain** `recovery.bin` only while OTP holds no key hash, and the one
**counter-signed with our key** only once it holds ours. The wrong one it accepts with status 0 and then silently
keeps (usbboot `secure-boot-recovery5/README.md`). So "always send the signed one" does not work, and "always send
the plain one" does not either: the station has to know the lock state.

Normally it knows: the stage-1 report carries `CUSTOMER_KEY_HASH`. On 2026-10-06 the first secure stage 1 broke
off after the EEPROM was written. OTP was burnt, the report was lost, the station still thought the board clean
and sent the plain `recovery.bin`, which the locked ROM silently kept, in both scenarios. The station now works it
out:

1. A secure stage 1 that broke off after the board got `program_pubkey=1` and the whole `pieeprom.bin`, with no
   `CUSTOMER_KEY_HASH` in its report, sets `facts.otp_lock = suspected`. The next stage 1 assumes the lock
   (counter-signed second stage, no second `program_pubkey`); the open scenario is refused meanwhile.
2. The page detects a **refused second stage**: the ROM is still on USB 15 s after taking it (`secondStageRejectMs`;
   a second stage that runs makes it leave within a second or two). It reports which variant was refused.
3. The server flips the assumption, the page asks for a replug with the power button held, and stage 1 runs once
   more with the other variant.
4. The board's own `CUSTOMER_KEY_HASH` replaces the assumption. **Stages 2 and 3 never run on an assumption.**
5. A board that refuses both variants stops with the reason (locked to another key, or not really in RPIBOOT).

Manual overrides remain for the case where everything else fails: `uv run -m otp_server modules mark-locked
<serial>` and `mark-unlocked <serial>`. Any port of the station must keep the assumption logic or an operator
override, because the report can be lost after OTP is burnt.

**A CM4 has one second stage.** Its BCM2711 ROM runs the plain `recovery.bin` (as `bootcode4.bin`) in both states,
so a refusal says nothing about its OTP and the page does not watch for one. The assumption only decides whether the
next stage 1 sends `program_pubkey=1` again (it does not); the board's report settles it.

## Stage 2: the signed gadget

[`docker/scripts/stage2-sign.sh`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/scripts/stage2-sign.sh)
makes, for a locked board:

* `boot.sig` over the gadget's `boot.img`, with the board's key;
* a `bootfiles.bin` whose `2712/bootcode5.bin` is counter-signed (`rpi-sign-bootcode -c 2712 -n 16 -v 0`) and which
  carries the board's public key as `2712/pubkey.bin`, in the bootloader's binary form. Since usbboot 2026-10-23
  the bootloader reads the key that verifies `boot.img` from there when it boots over rpiboot, instead of from SPI
  flash (usbboot's own `sign.sh` does the same). For a CM4, `2711/bootcode4.bin` stays as it is and the key is added
  as `2711/pubkey.bin`;
* once the station holds the board's device key: **the board's own gadget**, with `otp_keyexport=off` in the
  `cmdline.txt` inside `boot.img`, before `boot.sig` is made. The flag is covered by the signature, so a client
  cannot take it out, and the gadget never exports the key again.

**A signature cannot be withdrawn.** Gadget files signed for a board stay valid for it. Gadgets signed with the
stock `rpi-fastbootd` before the station's restricted build existed are still bootable on those boards; rebuild
before boards go out, and keep the per-board stage-2 files on the station. See [Fastboot gadget](Fastboot-Gadget).

## Stage 3: the OS boot partition

The boot partition is re-signed for every secure board by
[`docker/scripts/boot-slot.sh`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/scripts/boot-slot.sh):

* the board's first-boot kernel parameters go into `cmdline.txt` inside `boot.img` (the cloud-init files go next to
  it, where the OS reads them);
* `config.txt` inside `boot.img` ends with `[all]` + **`lock_device_private_key=1`**; the script checks the line
  after signing and reports `key_locked` in `slot.json`; the server refuses a signed slot without it;
* `boot.sig` is made with the board's key.

With `lock_device_private_key=1` the firmware (EEPROM 2025-08-20 and later) refuses the raw key to Linux:
`rpi-fw-crypto privkey`, the private-key mailbox call and the user-OTP mailbox calls fail, while `hmac`, `sign`
and `pubkey` keep working. That is exactly what the initramfs needs to unlock the root, and nothing more. On a CM4
the firmware that applies the line is `start4.elf` inside the same `boot.img`, so `boot-slot.sh` also refuses a CM4
slot whose `start4*.elf` does not know the option (firmware older than 2025-08 would ignore it silently).

**Why this matters.** Without the line, any root process on a secure board could read the OTP key, and with the
card's CID compute the LUKS key of any card used in that board. With it, a compromised OS can still ask the
firmware for an HMAC while it runs, but it cannot take the key away. The line is inside `boot.img`, covered by
`boot.sig`: removing it needs the board's RSA key.

**Why the gadget does not get it.** On the first secure run the `otp-keyexport` helper must read the key with
`privkey` to export it. The gadget READ-locks the key at run time instead (the helper after the export,
`rpi-fastbootd` at its start), for the rest of that boot.

**Custom images are signed in place.** A custom image may keep files in `/boot/firmware` that its software needs.
`boot-slot.sh` with `INPLACE=1` adds `boot.img` (the image's boot files without what the board never loads, plus the
lock), `boot.sig` and the `config.txt` that makes the bootloader load it, and leaves everything else there.

**A consequence worth knowing.** A secure board boots the signed `boot.img`, so anything the running system changes
in `/boot/firmware` (a kernel update, `cmdline.txt`, `config.txt`, an overlay switch) has no effect until the board
is provisioned again.

## On a Compute Module 4

The same chain, with these differences (the detail, the risks and what a product would need are on
[Compute Module 4](Compute-Module-4#security-the-same-chain-three-weaker-links)):

* **No customer counter-signature.** The BCM2711 ROM checks only Raspberry Pi's signature of the second stage (usbboot
  `docs/secure-boot.md`, "Pi 4 vs Pi 5"), so any Raspberry Pi-signed recovery or bootloader runs over rpiboot. What
  stays enforced is the signed EEPROM configuration and `boot.img` against the key hash in OTP. With physical access
  and RPIBOOT, an attacker can reflash a locked module's EEPROM: a denial of service, or a downgrade to an older
  Raspberry Pi-signed bootloader with the board's own (public) signed configuration. The station does not set the
  bootloader's anti-rollback (`program_arb`); hardware EEPROM write protection is not implemented yet.
* **The key lock lives in the OS firmware**, `start4.elf` inside the signed `boot.img`: `boot-slot.sh` checks it
  (`check_firmware_lock`), and a firmware security update on a locked CM4 needs stage 3 again.
* **No AES instructions**: the station keeps `aes-xts-plain64` (see [Disk encryption](Disk-Encryption)); dm-crypt
  runs in software on the CM4, on the constant-time `xts-aes-neonbs` that the initramfs loads (`otp-aes`).

## Irreversible operations

| Operation | When | What it does, forever |
| --- | --- | --- |
| `program_pubkey=1` (stage 1) | secure, board not yet locked | burns the SHA-256 of the board's RSA public key into OTP; from then on the SoC only runs EEPROM and boot images signed with that key |
| `program_jtag_lock=1` (stage 1) | secure and `provisioning.jtag_lock`, board not reported locked yet | permanently disables VideoCore JTAG; the board must report `JTAG_LOCKED=1` |
| device key generation (stage 3) | secure, blank key slot | the firmware generates the device-unique ECDSA P-256 key in OTP; it cannot be changed or erased. A key already in OTP is exported as it is, nothing is generated, and the record marks it `existing` (origin unknown) |
| `erase` (stage 3) | `provisioning.erase_storage` | wipes the card before the partition table is written |

The page lists each one before it happens and asks the operator to type the board's serial. The open scenario
writes nothing to OTP. A board locked to a key the registry does not hold is refused ("board OTP is locked to a
different key"). Keep a sacrificial board for experiments.

## Design decisions

* **The station holds every board's key; the page never sees it.** Signing happens in a short-lived container with
  the key in a temporary directory that is deleted afterwards; the page receives signed files only.
* **Check the hash twice before burning it**, in the server and in `stage1.sh`, because a wrong one is forever.
* **Track the lock state, including an assumed one**, rather than guess a second stage. See above.
* **Lock the device key in the signed config**, not by a script in the OS, so that the OS cannot undo it.
* **JTAG lock is opt-in**: it is irreversible and makes hardware debugging of a returned board impossible. For a
  product it is recommended on both families: VideoCore JTAG is a way to OTP.

## How to check it

**Automated** (no hardware):

* `uv run --group dev python -B -m pytest -q`: the stage-1 plans and `boot.conf` rules (`tests/test_stage1.py`), the
  key hash (`tests/test_secrets.py`), the signing scripts' calls (`tests/test_artifacts.py`), the verdicts and the
  OTP lock assumption (`tests/test_modules.py`).
* `uv run python -B tests/web/run_e2e.py --scenario B`: the secure scenario through the real server and the real
  signed artifacts against the mock board. The mock boot ROM (`tests/web/mocks.js`) can refuse a second stage the
  way a real BCM2712 does (status 0, then silence), which the page tests use for the lock-state logic.

**On the station**, for a board: `uv run -m otp_server modules` shows the stage and the lock state; the board's
row in the `modules` worksheet has `otp_key_hash` (what the board reported) equal to `customer_key_hash`, and its
`events` the stage-1 report.

**On a secure board** (over SSH, as root):

| Check | Expected |
| --- | --- |
| `vcgencmd bootloader_config` | `SIGNED_BOOT=1` and `ENABLE_SELF_UPDATE=0` among the lines |
| `mount -o loop,ro /boot/firmware/boot.img /mnt; tail -n 2 /mnt/config.txt; umount /mnt` | `[all]` and `lock_device_private_key=1` |
| `rpi-fw-crypto privkey --key-id 1 --out /tmp/k` | fails (the key is locked away from Linux) |
| `rpi-fw-crypto pubkey --key-id 1 --out /tmp/pub` | succeeds (the key is there and usable) |
| the board booted at all | the encrypted root was unlocked with the firmware HMAC (see [Disk encryption](Disk-Encryption)) |

**Tamper test** (on a sacrificial locked board; it is recovered by provisioning it again): change one byte of
`boot.img` on its card; the bootloader must refuse to boot it. This test is not part of the recorded runs.

The hardware record: board `ebbdf4fd` went through the whole secure chain on 2026-10-06 (signed EEPROM, locked
OTP, signed gadget, re-signed boot partition), and a custom secure image with `lock_device_private_key=1` booted
on it on 2026-10-12. No Compute Module 4 has been through it yet; its checks are on
[Compute Module 4](Compute-Module-4#how-to-check-a-cm4-on-hardware).
