# OTP_Provisioner

**OTP_Provisioner is a provisioning station for Raspberry Pi 5 boards** and, since 2026-11-09, Compute Module 4
modules. A board plugged into the station over USB leaves it with its bootloader updated, secure boot locked to a
key of its own, a device-unique key in its one-time-programmable memory (OTP), and an operating system on its SD
card (or a CM4's eMMC) whose root file system only that board can decrypt. The station can also build the
operator's own applications into that system, each one running in its own sandbox.

The station is one Python server and one web page:

* **The server** ([`otp_server/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/otp_server), FastAPI)
  keeps every board's secrets, builds every file a board needs inside Docker, and decides whether a board has
  passed a stage.
* **The page** ([`index.html`](https://github.com/zarcsis/OTP_Provisioner/blob/master/index.html),
  [`js/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/js)) runs in Chrome or Edge and drives the board
  over **WebUSB**. It speaks the `rpiboot` protocol to the boot ROM (the BCM2712's, or the BCM2711's on a Compute
  Module 4) and the `fastboot` protocol to a provisioning gadget running on the board. No native tool (`rpiboot`,
  `fastboot`) is involved at run time.

Everything the station knows lives in a Google spreadsheet of the signed-in operator. There is no configuration
file and no local database.

> This is a **demo station**. Private keys sit in the spreadsheet in the clear, and the server is meant to run on
> the operator's own machine. The production system (a separate admin panel, with the server on another machine)
> is out of scope here. See [Security model](Security-Model) for what that means.

## Why it exists

A Raspberry Pi 5 is easy to copy: take out the SD card, read it, put it into another board. For devices that
carry a customer's software and data into the field (the use case behind this project is drones), that is not
acceptable. The BCM2712 has what it takes to stop it (and so, with weaker links, does the BCM2711 of a Compute
Module 4; see [Compute Module 4](Compute-Module-4)):

* **Secure boot.** Once the SHA-256 of an RSA public key is burnt into OTP, the boot ROM and the bootloader run
  only code signed with the matching private key.
* **An OTP device key.** The firmware can generate an ECDSA P-256 key that never leaves the chip, and compute an
  HMAC with it. An HMAC over the SD card's ID gives a disk key bound to *this board and this card*.

Using these by hand takes a dozen tools, irreversible OTP writes, and exact byte formats. The station turns it
into three clicks per board, keeps the keys, and makes sure that the machine running the page (which in the
future will be a customer's or a contractor's machine) only ever receives **ciphertext and signed files**.

## Scenarios

Each board is provisioned in one of two scenarios, picked per board on the page.

| | **Open** | **Secure** |
| --- | --- | --- |
| Purpose | development boards, quick tests | the product |
| Stage 1 · EEPROM & OTP | unsigned EEPROM, OTP untouched | EEPROM signed with the board's own RSA-2048 key; `program_pubkey=1` burns the key hash into OTP (**irreversible**) |
| Stage 2 · Fastboot gadget | the station-built gadget | the same gadget with a `boot.sig`; later the board's own signed gadget that never exports the key again |
| Stage 3 · Image | Raspberry Pi OS Lite (or a custom image) in the clear | the OTP device key is generated and exported to the station once; the station encrypts the root for this board and card; the board writes ciphertext, proves its key opens it, powers off |

The open scenario is a convenience and will be dropped in the future; the secure scenario is the real product.

## Features

| Feature | What it gives you | Page |
| --- | --- | --- |
| Three-stage provisioning over WebUSB | EEPROM, gadget and OS image written from a browser, with server-side verdicts | [Provisioning flow](Provisioning-Flow) |
| Secure boot ("closing the boot") | a board that runs only code signed with its own key | [Secure boot](Secure-Boot) |
| Disk encryption bound to the board | a root file system only this board can open, built on the station | [Disk encryption](Disk-Encryption) |
| Restricted fastboot gadget | the provisioning tool on the board cannot be turned against the board | [Fastboot gadget](Fastboot-Gadget) |
| OS image and first boot | Raspberry Pi OS Lite, configured per board at first boot (account, SSH, Wi-Fi) | [OS image](OS-Image) |
| Custom OS images | the operator's own `.img`, prepared for both scenarios | [Custom images and the Imager file](Custom-Images-and-Imager-File) |
| Image file for Raspberry Pi Imager | re-flash a locked board's own card without the station | [Custom images and the Imager file](Custom-Images-and-Imager-File) |
| System packages and sandboxed apps | your `.deb`s in the image; untrusted ones run in containers, isolated from the board and each other | [Sandboxed apps](Sandboxed-Apps) |
| Compute Module 4 | the same three stages and both scenarios on a CM4 (BCM2711), with a weaker boot chain than a Pi 5's | [Compute Module 4](Compute-Module-4) |
| Google Sheets storage | settings and the board registry in the operator's own spreadsheet | [Architecture](Architecture) |

## Status

* **2026-10-06:** both scenarios provisioned a real Pi 5 (board `ebbdf4fd`) end to end, including the first
  boot (Wi-Fi, SSH, account) and the whole secure chain: signed EEPROM, locked OTP, exported device key,
  station-built encrypted root, `oem cryptcheck` (keyslot 0), power-off.
* **2026-10-12:** the Raspberry Pi Imager file of a custom secure image (a Raspberry Pi OS bookworm image with
  drone services) booted on `ebbdf4fd`, unlocking its root through the firmware HMAC.
* **2026-10-28:** sandboxed apps ran from the station image on a second Pi 5 (board `2a03e58f`, open scenario):
  the demo detector in its container, the provider receiving its detections, the sandbox probe
  23 PASS / 2 INFO / 0 FAIL.
* **2026-11-09:** Compute Module 4 support written: one gadget for both families, an image pair per family, stage 1
  from `firmware-2711`. Checked without a module: the test suites, the page self-test, real builds of the gadget and
  all four images, the real `stage1.sh` and `boot-slot.sh`, and the end-to-end runner on the real artifacts with a mock
  CM4 (514 checks over four scenarios).
* **2026-11-11:** the first real Compute Module 4 (`8726622b`) passed the open scenario and the sandboxed apps
  (phases 1-2 of the [test plan](Compute-Module-4-Test-Plan)); its findings are fixed or answered there: the
  constant-time AES loaded in the initramfs, optional Arm Trusted Firmware for the CM4, the origin of a device key that
  was already in OTP, macOS (Apple Silicon) as a station host.
* **2026-11-12:** the same CM4 passed the secure scenario and the failure paths: locked to its key, its root unlocked
  by its OTP key at every boot, re-provisioned without a second key export; a new Pi 5 passed the regression run. Arm
  Trusted Firmware broke the secure image (fixed, to be re-tested), and the first-boot growth of the encrypted root
  now happens in the initramfs.

What has not been on hardware yet is listed in [Testing and verification](Testing-and-Verification).

## Where to go next

* New to the project: [Architecture](Architecture), then [Provisioning flow](Provisioning-Flow).
* Provisioning a Compute Module 4, and how its security differs: [Compute Module 4](Compute-Module-4).
* Security review: [Security model](Security-Model), [Secure boot](Secure-Boot),
  [Disk encryption](Disk-Encryption), [Fastboot gadget](Fastboot-Gadget), [Sandboxed apps](Sandboxed-Apps).
* Why things are the way they are: [Design decisions](Design-Decisions) and [Lessons learned](Lessons-Learned).
* Checking that it works: [Testing and verification](Testing-and-Verification).
* Moving parts of it elsewhere: [Porting notes](Porting-Notes).
* Terms: [Glossary](Glossary).

The operator's manual, every setting, endpoint and file, is the repository's
[README](https://github.com/zarcsis/OTP_Provisioner/blob/master/README.md). Notes for whoever changes the code
are in [CLAUDE.md](https://github.com/zarcsis/OTP_Provisioner/blob/master/CLAUDE.md). This wiki explains the
design: what each part is for, how it works, why it was built that way, and how to check it.
