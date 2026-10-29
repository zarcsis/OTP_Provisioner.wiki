# Porting notes

What to keep in mind when moving parts of the station elsewhere. The planned split: the server on another machine,
Google Sheets replaced by a production store, the open scenario dropped, the page on machines nobody controls.

## WebUSB and the protocols

* Chromium only; a secure context (`https://`, or `127.0.0.1`). On Windows the devices must be bound to WinUSB
  (`rpiboot_setup.exe`'s inf covers `0a5c:2712` and `18d1:4e40`); the 5 s control-transfer limit is Chrome's, not the
  board's. Linux needs udev `uaccess` rules. Permissions are per device.
* A re-enumeration is a new `USBDevice` object; code that keeps the old one hangs.
* Keep the timings (1 s settle, 12 s busy pauses, 10 s bulk-stall watchdog, 15 s refusal detection), the 16 KiB bulk
  pieces, the 64 KiB-aligned fastboot data phases and the 256-byte command frames. The upstream references are
  usbboot's `main.c` and `rpi-fastbootd/fastboot/device/*.cpp`.

## Secure boot

* `program_pubkey`, the device key and `program_jtag_lock` are one-way. RSA-2048 only; the hash is over the 264-byte
  bootloader blob.
* **Losing a board's RSA key bricks it for the station**: back up `rsa_private_pem` before stage 1 runs.
* Two `bootcode5.bin` variants; the ROM never says which it wanted. Keep the assumption logic or an operator override:
  the report can be lost after OTP is burnt. "Always send the signed one" does not work either.
* `rpi-fastbootd` READ-locks the key at start; a helper that must read it runs before it, and anything that creates the
  key later must refresh the daemon's cached status.

## The encrypted root

* Three byte-exact contracts: `block-device-id` output (CID + newline) → firmware HMAC with the raw OTP scalar → 64-hex
  passphrase in keyslot 0; and the dm-crypt XTS geometry (512-byte tweak units, 4096-byte sectors, 16 MiB data offset).
* The boot-time unlocker's `by-slot` udev rules need the FAT label `BOOT`, the LUKS label `OSROOT_CRYPT` and the ext4
  label `ROOT`. Change a name and the board does not boot.
* About 2.4 GB and 1.5 minutes per board for the container. Budget disk and time.
* `oem cryptcheck` is a station addition; a stock gadget only has `cryptopen`, which decrypts on the board.

## The server on another machine

* The page assumes same-origin JSON and files; the server's Host/Origin checks assume loopback. Moving it means TLS
  and real authentication (there is none beyond the Google login), and streaming 256 MiB pieces to a browser that then
  pushes them over USB (the page keeps one piece in memory at a time).
* Manifests pin file bytes (`/files/{name}` is 409 after a rebuild): a client must restart a stage, not resume it. The
  secure stage-3 manifest is served twice (pending until the key export, then with the container); an intermediary must
  not cache it.
* `heavy.lock` and the `*.partial` / `.complete` discipline are per work directory; several servers sharing one work
  directory are not supported.
* Builds need Docker with arm64 emulation and internet (deb.debian.org, archive.raspberrypi.com, github.com for
  `rpi-fastbootd`).
* The OTP device key export passes through the client: a production design needs another path, or none.

## Storage and settings

* The registry rows hold private keys in the clear by decision; a production store needs encryption at rest, access
  control and an audit of `events`.
* Keep the record fields' order and meaning when migrating (`otp_key_hash` vs `customer_key_hash`,
  `secure_boot_provisioned`, `mode`, `facts.otp_lock`); `normalize_record()` tolerates JSON in cells and old headers.
* Settings are validated as a whole. The `image.*` settings are written to boards at stage 3, not baked into the image;
  only `image.name`, `image.packages` and `image.apps` rebuild it. Keep that split.

## Custom images

* The crypt preparation needs privileged Docker (loop devices), the arm64 binfmt handler, network, and an image whose
  apt sources offer `cryptsetup-initramfs` and `rpifwcrypto`. MBR images only.
* A secure board boots `boot.img`: whatever the OS changes in `/boot/firmware` does nothing until it is provisioned
  again.

## The image

* rpi-image-gen runs on Linux only (namespaces, `qemu-aarch64` by name); on Windows that means Docker Desktop with the
  binfmt handler registered after every restart.
* An image without cloud-init gets no first-boot files at all: the station cannot set up its account or network.
* The first-boot files' `instance-id` must change when the files change (it is a hash of them), or cloud-init ignores
  the new seed.
* AppArmor is on only through the kernel command line; anything that rewrites `cmdline.txt` instead of editing it drops
  it. Since rpi-image-gen v2.9.0 kernel parameters are linux-base fragments.
* The package set is pinned to one Raspberry Pi OS Lite release; regenerate it when the base release moves and
  re-verify the first boot on hardware.

## Sandboxed apps

* The apps need AppArmor on, the memory cgroup enabled, podman with quadlet, crun and xdg-dbus-proxy on the board, and
  on the station Docker with privileged containers (for `app-rootfs.sh`) and `qemu-system-aarch64`.
* The UID layout (`0x100000 + N·65536`, 64 slots) is baked into every app's root file system at image build time.
  Changing it means rebuilding every image with apps.
* The services decide by the caller's UID and `/etc/vn-apps/registry.json`; a port must keep one proxy per app,
  running as the app's base UID.
