# Design decisions

Why the station is built the way it is. Decisions marked **owner** were the project owner's and are not open for
re-litigation in this codebase; the others follow from them or from what the hardware forced.

## Product and scope

| Decision | Why |
| --- | --- |
| **The secure scenario is the product; the open one is a convenience and will be dropped** (owner) | Development boards need a quick path; field devices need the secure chain. Nothing in the design may depend on the open scenario. |
| **The server will run on another machine; a client must only ever receive ciphertext** (owner) | The page will run on machines nobody controls. Every feature is checked against "what does the page see". |
| **Demo station: no protection of secrets at rest** (owner) | The production system (a separate admin panel) owns that problem. The demo keeps keys where an operator can see them. |
| **No manual mode** (owner, 2026-10-12) | The page works only with the server, which holds the board secrets and builds every file. The earlier serverless rpiboot/fastboot tools with local boot directories were removed and are not to come back. |

## Storage and configuration

| Decision | Why |
| --- | --- |
| **Google Sheets is the only storage; OAuth is mandatory; no config file; the Windows registry is never touched** (owner) | Local JSON and Drive backends existed and were deleted. One store, visible and editable by the operator, the same on every station that signs in. |
| **The record schema is append-only** | An older sheet header must stay a prefix of the new one, so rows written by an older station keep their meaning. |
| **Settings are validated as a whole; an invalid value keeps the previous tree** | A typo in the sheet must not take a running station down. |
| **No `.gitignore`** (owner) | The tree stays clean by discipline: Python runs with `-B`, no caches or scratch files are left. |
| **uv manages the Python and the dependencies; only uv's own Python** | A system Python (installed, updated or removed) changes nothing, and the packages are the ones in `uv.lock`. A system Python once hid that the tests import PyYAML, which no dependency list named. `.python-version` names a minor version (3.15): an exact patch pin broke `.venv` when uv removed that patch release. |

## Boot chain and keys

| Decision | Why |
| --- | --- |
| **One RSA key per board** | A leaked key opens one board. The station must keep every key, and back it up before stage 1. |
| **Check the key hash twice before burning** | The server and `stage1.sh` both verify `customer_key_hash` against the key; a wrong hash in OTP is forever. |
| **Track the OTP lock state, including an assumed one** | The ROM silently keeps the wrong second stage; neither "always signed" nor "always plain" works. Stages 2 and 3 never run on an assumption. |
| **`lock_device_private_key=1` inside the signed `config.txt` of every OS `boot.img`, never in the gadget's** | The OS must not read the OTP key, and must not be able to undo the lock; the gadget must read it once to export it. |
| **JTAG lock is opt-in** | Irreversible, and it rules out hardware debugging of a returned board. |
| **Signed boot partitions of custom images are made in place** | Custom images keep files in `/boot/firmware` that their software needs. |

## Encryption

| Decision | Why |
| --- | --- |
| **The station encrypts the root itself** | Only ciphertext crosses the client; the gadget needs no command that opens the container. |
| **The OTP key is exported to the station once** | Needed to encrypt on the station and to build Imager files. Once held, the board's own signed gadget turns the export off. |
| **`oem cryptcheck` instead of `cryptopen`** | Proves the board's key opens keyslot 0 without creating a decrypted device on the board. |
| **Encrypt exactly as dm-crypt does, and keep every used block** | Byte-identical containers open with standard tooling; a skipped block in use would decrypt to garbage. |
| **A custom image is changed in place for the secure scenario** (owner) | The unlocker is installed from the image's own apt sources into the image itself, not supplied as a station-built initramfs. |
| **The keyscript hands the message to `rpi-fw-crypto` in a file, never a pipe** | Bookworm's `rpi-fw-crypto` cannot read a pipe and fails silently. |

## The gadget

| Decision | Why |
| --- | --- |
| **Patch upstream `rpi-fastbootd` into an allowlist build** | Stock `rpi-fastbootd` could decrypt, mount and upload anything; the patch takes away and adds only `cryptcheck`. |
| **Test the compiled daemon at build time** | A deb that has not passed `station-test.sh` is never kept. |
| **`rpi-fastbootd` is cloned in the container, not a submodule** | Its tree has a file name Windows cannot check out. |
| **Stage 3 ends with power-off** | The first boot must run on the board's own supply, not on the station's USB port. |

## The OS image

| Decision | Why |
| --- | --- |
| **One image for every board; per-board settings as first-boot files (the Imager model)** | No rebuild per setting or per board; boards behave like a Raspberry Pi Imager-customised Raspberry Pi OS. |
| **The exact Raspberry Pi OS Lite package set** | An earlier `iwd`-based image failed Wi-Fi on the board; matching the official image makes its behaviour and documentation apply. |
| **First-boot work in one `bootcmd` block with its own marker** | A first boot cut short must be redone; cloud-init's own markers survived a power cut with their work lost. |
| **AppArmor on in the station image** | The sandboxed apps depend on it; the Raspberry Pi kernel has it built in but selects no LSM. |
| **No waiting for network time** | A drone may have no network; nothing in the station depends on wall-clock time. |

## Board families (2026-11-09)

Choices made when the Compute Module 4 was added (see [Compute Module 4](Compute-Module-4)).

| Decision | Why |
| --- | --- |
| **The CM4 only, of the BCM2711 boards** | The Pi 4 Model B, Pi 400 and CM4S have the same boot ROM but no RPIBOOT jumper or no USB device port the gadget can use. They are refused once stage 1's `USER_BOARDREV` report says what they are. |
| **One place knows what differs** (`otp_server/boards.py`) | Every part reads the board's `Family`; no chip name or `2712` is written into the code elsewhere. A board is served only its family's files. |
| **One gadget for both families** (`pi5-family,cm4`) | The daemon, the helper and the kernel are the same; only firmware and device trees differ. |
| **CM4 images built by default; can be turned off** | `builds.image.families` defaults to `pi5`, `cm4`; a station that never sees a CM4 drops `cm4` and saves two builds. |
| **`aes-xts-plain64` for every family** | The station builds every container itself in one format; rpi-image-gen's Adiantum choice for a SoC without AES instructions is overridden in every image config. |
| **The Pi 5 keeps its old names** | `clear` / `crypt`, `current-<variant>.json` and the `pi5-family` gadget stay as they were: existing work directories and sheets rely on them. The CM4's are `cm4-clear` / `cm4-crypt`. |

## Sandboxed apps

| Decision | Why |
| --- | --- |
| **Two kinds of packages: trusted system packages, untrusted apps** | Hardware belongs to trusted services; untrusted code gets only what they hand out. |
| **An app's maintainer scripts run only in a throwaway arm64 VM** | They are arbitrary root code; in a privileged container or the image build they would own the station or the image. |
| **The VM's output is untrusted and sanitised twice** | Before anything unpacks it, and again with the app's base UID. |
| **One UID range, one root file system, one container, one bus proxy per app** | Two apps never share an identity; services tell apps apart by UID. |
| **Rootful podman with a private user namespace, systemd inside** | The host's systemd manages each app as a service (quadlet); the container's root is an unprivileged host UID; Debian packages' units work. |
| **Permissions are granted by the operator, never by the package** | A package may only *request*; the page shows what it asks for. |
| **The page's "in the image" ticks stay a draft until Save** (owner, 2026-10-28) | Left as it is after the incident on [Lessons learned](Lessons-Learned); the README tells the operator to save first. |
