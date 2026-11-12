# Custom images and the Imager file

Two features around stage 3:

* **Custom OS images**: stage 3 writes the operator's own `.img` instead of the station image, in both scenarios.
  For the secure scenario the image is changed so that it unlocks an encrypted root with the board's OTP key.
* **The image file for Raspberry Pi Imager**: a board already locked to its key can be re-flashed without the
  station. The station assembles a `.img` for that board and its card (signed boot partition, encrypted root), and
  anyone can write it with Raspberry Pi Imager.

## Custom OS images

**What for.** Customers already have images: a Raspberry Pi OS with their services, configured the way they need
it. The station should provision those as they are, and still give them the secure chain.

### What the station takes

An uncompressed `.img` with an MBR and exactly two primary partitions: a FAT boot partition and an ext4 root, with a
Raspberry Pi 5 kernel, `config.txt` and `cmdline.txt` in the boot partition. That is what Raspberry Pi OS and
pi-gen produce (bookworm or later). The upload (`PUT /api/custom-images`) is streamed to disk and checked as it
arrives by [`otp_server/diskimage.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/diskimage.py)
(compressed files, GPT, partition count and types, file systems, a truncated upload), and filed under the first 16
hex digits of its SHA-256. The same prepared image also serves a Compute Module 4 when its boot partition has
`kernel8.img`, `start4.elf` and `fixup4.dat` (Raspberry Pi OS images do; see
[On a Compute Module 4](#on-a-compute-module-4)).

### Preparation, one set per scenario

[`docker/scripts/custom-image.sh`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/scripts/custom-image.sh)
runs in the tools image (privileged: it needs loop devices).

**`clear` (open):** the image as it is. The boot partition is copied whole. The root becomes a sparse image in which
**only the blocks the ext4 allocation bitmaps mark free** are left out (`ext4_sparse.py`): a block in use is always
written, even when it is all zeros. The image's disk identifier, partition sizes and first-partition offset are kept,
so `PARTUUID=` entries in its `fstab` and `cmdline.txt` keep working. About a minute for a 6 GB image.

**`crypt` (secure):** a copy of the image that **unlocks a LUKS2 root with the board's OTP key at every boot**,
installed into the image itself. The station loop-mounts it, enters an arm64 chroot under QEMU and:

1. `apt-get install cryptsetup-initramfs rpifwcrypto` **from the image's own apt sources** (so the station needs
   internet access and the image's sources must offer both);
2. adds the files from
   [`docker/scripts/custom-crypt/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/docker/scripts/custom-crypt):
   the keyscript `otp-hwkey`, an initramfs hook (adds `rpi-fw-crypto` and the dm-crypt/crypto modules), the
   initramfs scripts `otp-aes` (the constant-time AES on a CPU without AES instructions), `otp-growpart` (grows the
   root partition before the container is opened; its hook adds `sfdisk`, `blkid`, `partx`) and `otp-hwlock`
   (locks the firmware HMAC after the unlock), `otp-growroot` and its unit;
3. writes `/etc/crypttab` (`cryptroot UUID=<the set's LUKS UUID> none luks,initramfs,keyscript=…`), the root in
   `fstab` and `cmdline.txt` on `/dev/mapper/cryptroot` (`init=…/firstboot` removed), `auto_initramfs=1` when
   `config.txt` loads no initramfs, masks `rpi-eeprom-update.service` and `rpi-resize.service`;
4. runs `update-initramfs -u -k all` with `MODULES=most` for that run only;
5. checks the result (every initramfs on the boot partition has the keyscript, `rpi-fw-crypto`, the crypttab with
   that UUID and the modules) and requires the root to pass `e2fsck`.

The files the image keeps in `/boot/firmware` stay there. About ten minutes. Python then writes the set's
`image.json` (the image's disk id, sizes and alignment; crypt: an `encrypted` block with a fresh UUID), so stage 3
encrypts the root for each board exactly as it does for the station image.

**Why "installed into the image itself".** The owner chose this over a station-built initramfs. It means the
initramfs is made by the image's own `initramfs-tools`, for the image's own kernels, from packages of the image's own
distribution.

### At stage 3

* An image **without cloud-init** gets its boot partition untouched (the station cannot write the account, SSH and
  Wi-Fi into it; the board boots with the configuration it was made with, and the page says so). An image with
  cloud-init gets the first-boot files like the station image.
* On a **locked board** the image's own boot partition is **signed in place** (`boot-slot.sh` with `INPLACE=1`):
  `boot.img` (its files, without what the board never loads, plus `lock_device_private_key=1`), `boot.sig` and the
  `config.txt` that loads it are added, everything else stays. Replacing the partition with a new FAT (the station
  image's way) would drop files the image needs (the drone image this was built for keeps its own configuration
files there: `auth.ini`, `auth.json`, `custom.toml`, `userconf`).
* `boot.img` must stay under the bootloader's ramdisk limit (128 MiB).
* Software in the image that reads the raw OTP key (`rpi-fw-crypto privkey`, `rpi-otp-private-key`) gets an error on
  a secure board; `hmac` and `sign` work.

### On a Compute Module 4

A prepared set serves every board family; nothing is prepared twice. For a CM4 (see
[Compute Module 4](Compute-Module-4)):

* **`image.json` with the CM4's device class.** A custom set's `image.json` says `pi5`, and `rpi-fastbootd`'s
  `oem idpinit` refuses an image whose `IGconf_device_class` does not name the board's model. A CM4 gets a copy with
  `IGconf_device_class: cm4`, content-keyed under `<work>/artifacts/image-json/`.
* **The boot partition is checked for every CM4 slot**, also an unsigned one: `kernel8.img`, `start4.elf` and
  `fixup4.dat` must be there (a BCM2711 loads its firmware from the boot partition).
* **Signed in place with `PRUNE=cm4`**: `rpi-make-boot-image -b cm4`, without the BCM2712 device trees and
  `kernel_2712.img` / `initramfs_2712` (unless `config.txt` names a kernel).
* **The firmware must know the key lock.** On a BCM2711 `start4.elf` applies `lock_device_private_key=1`, so the slot
  is refused when a `start4*.elf` lacks the option string (firmware older than 2025-08): update the image's
  `raspi-firmware`. Firmware fixes on a locked CM4 need stage 3 again.

### What it took (found on a real bookworm drone image, 2026-10-12)

| Problem | Fix |
| --- | --- |
| `MODULES=dep` in a chroot guesses the *container's* modules: 15 modules in the initramfs where the image's own had 264 | `MODULES=most` for that run only |
| The image had no `/tmp` (systemd-tmpfiles makes it at boot): apt failed | a tmpfs mounted there for the chroot, the directory removed again |
| `block-device-id` is trixie-only | the keyscript reads the CID from sysfs, which is what `block-device-id` prints |
| **Bookworm's `rpi-fw-crypto` (20251002) cannot read a pipe**: `cmd_hmac` sizes `--in` with `fseek`/`ftell`, which fail on a pipe, and returns -1 without a message. The first board flashed from a custom crypt image stopped at `(initramfs)`. | the keyscript writes CID + `\n` to `/run/otp-hwkey.$$`, passes that file, and says when `rpi-fw-crypto` fails; a test runs it against a fake that refuses pipes |
| The initramfs keyboard layout is the image's (`cryptsetup-initramfs` forces `KEYMAP=y`) | left as it is (owner's call); `loadkeys` is in the initramfs |
| `cryptsetup: ERROR: Couldn't resolve device UUID=…` during `update-initramfs` | expected in a chroot (the container does not exist yet); verified with `lsinitramfs` / `unmkinitramfs` |
| An image without cloud-init gave an empty seed and `boot-slot.sh` died on a missing directory | the directory may be absent |

Limits: MBR images only; a 16 KiB-block ext4 (what rpi-image-gen makes) cannot be loop-mounted by an x86 kernel, so
such an image works only as `clear`.

## The image file for Raspberry Pi Imager

**What for.** A board in the field needs a fresh card, and the station is far away. If the station holds the board's
keys, it can produce a file that is only useful for that board and that card, and send it.

**Who can get one:** a board whose OTP holds its key, whose OTP device key the station holds, and whose SD card the
station knows. All three come from one secure stage 1–3 run.

**What it is:** the board's signed boot partition (with the key lock, as at stage 3) and its root encrypted for
**that card** (keyslot 0 = `HMAC(OTP key, CID + "\n")`), with the partition table of the image set (its disk id, the
first partition at the set's alignment), laid out the way `rpi-fastbootd` lays out an IDP image
(`diskimage.DiskPlan`). The station image or a custom one can be the source.

**How it is made:** `ImageBuilder.imager_image` builds the same per-board pieces stage 3 serves (the signed slot, the
container); `GET …/imager-image/<name>` streams the disk assembled from the sparse pieces on the fly (sparse expansion
while streaming, gaps read as zeros, nothing written to disk). The root partition is only as large as the
container; at the first boot the initramfs grows it to the whole card before it opens the container (`otp-growpart`),
and `otp-growroot` grows the file system.

**The rule:** the file carries exactly what stage 3 carries (ciphertext, signed boot files, first-boot files) and
nothing the page may not see. Write it with Raspberry Pi Imager (*Use custom*, no OS customisation: the boot files
are signed).

**On a Compute Module 4.** A CM4 Lite takes the file on the SD card it had at stage 3, in a card reader. A CM4 with
eMMC locked to its key cannot take it: the eMMC is reachable from outside only through rpiboot's mass-storage gadget,
whose `boot.img` is not signed with the board's key, and a locked module boots only signed ones. usbboot's
`secure-boot-msd` shows how one could be signed per board; the station does not do it. Run stage 3 again instead (the
page says so when it prepares the file for a CM4).

## How to check it

* **Automated:** `tests/test_custom_images.py` (upload checks, preparation calls, the keyscript's bytes against
  `luks_key()`, the pipe-refusing fake, `otp-growroot` byte-equal in both places), `tests/test_sparse.py`,
  `tests/test_imagejson.py`, `tests/test_cm4.py` (a custom image written to a CM4, `boot-slot.sh`'s board and firmware
  checks under real bash).
* **After a crypt preparation:** the job log ends with the checks of every initramfs; `lsinitramfs` of the prepared
  boot partition lists `otp-hwkey`, `rpi-fw-crypto` and `cryptroot/crypttab`.
* **On hardware:** the Imager file of a custom secure set booted on board `ebbdf4fd` on 2026-10-12 (signed in-place
  boot partition with `lock_device_private_key=1`, the keyscript unlocking the root through the firmware HMAC). Stage
  3 (fastboot) from a custom image and the open custom set are verified with Docker and the test suites only. No
  custom image has been written to a CM4 yet.
* **If a board stops at `(initramfs)`:** unlock by hand in that shell to tell a missing key from a wrong card:

  ```sh
  cat /sys/block/mmcblk0/device/cid > /run/cid
  rpi-fw-crypto hmac --in /run/cid --key-id 1 --outform hex > /run/key
  cryptsetup open --key-file /run/key --keyfile-size 64 /dev/mmcblk0p2 cryptroot
  exit
  ```

  An error from `rpi-fw-crypto` means the OTP key is missing or refused; "No key available" from `cryptsetup` means
  the card or the board is not the one the set was made for.
