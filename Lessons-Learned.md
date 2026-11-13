# Lessons learned

What went wrong while building the station, and how it was fixed. Each fix is still guarded by a test or a comment at
the spot. Most of these were found on a real board, not in a test.

## WebUSB and USB timing

* **Opening the ROM too early.** Opened 2 ms after the `connect` event, the Pi 5 second stage stopped reading
  `pieeprom.bin` at a random offset. `rpiboot` sleeps 1 s before `libusb_open`; the page now waits 1 s
  (`settleMs`). Queuing more bulk transfers did not help and was reverted.
* **Chrome/WinUSB ends a control transfer after about 5 s**, while `rpiboot` waits up to 20 s. A request cut off while
  the board was busy (recovery writing a signed EEPROM, about 4 s; the second stage checking a signed `boot.img`,
  9–13 s) knocked it out of step: one more answer, then minutes of silence; after `boot.img` a garbled last message.
  `rpiboot.exe` went through on the same board and files, which proved it was the page. Fix: 12 s without requests
  after `pieeprom.bin` and after any file ≥ 1 MiB (`busySettleMs`), and, like `rpiboot`, a failed reply to the final
  `Done` is ignored.
* **Only one program may claim the interface**: `rpiboot.exe`, a second tab, or a dangling `ssh.exe` with an inherited
  handle all break the page.
* **The gadget reads the fastboot data phase in 64 KiB io_uring reads**: every `transferOut` but the last must be a
  multiple of 64 KiB.

## Secure boot state

* **OTP burnt, report lost** (2026-10-06, `ebbdf4fd`). The first secure stage 1 broke off after the EEPROM was written.
  The station still thought the board clean and sent the plain `recovery.bin`, which the locked ROM silently kept. Now
  the station keeps an assumption about the lock, detects a refused second stage, retries with the other variant, and
  settles it by the board's own report. See [Secure boot](Secure-Boot).
* **`rpi-fastbootd` caches the OTP key status at start.** `otp-keyexport` generated the key later in the same boot, so
  `oem fwcrypto init` tried to generate it again ("Failed to provision key: Unrecognized error code"). The patch
  refreshes the status.
* **Stock `rpi-fastbootd` was a master key to the board** (`cryptopen` + `mount` + `upload-file` of anything,
  `fwcrypto sign-hash`, a TCP data plane). Hence the allowlist build.
* **`rpi-fastbootd` cannot be a submodule**: a file name Windows refuses. It is cloned in the container.

## Custom images (2026-10-12, a bookworm drone image)

* **`MODULES=dep` in a chroot guesses the container's modules**: 15 in the initramfs where the image had 264.
  `MODULES=most` for that run only.
* **The image had no `/tmp`**: apt failed. A tmpfs for the chroot.
* **`block-device-id` is trixie-only**: the keyscript reads the CID from sysfs.
* **Bookworm's `rpi-fw-crypto` cannot read a pipe.** The first board flashed from a custom crypt image stopped at the
  `(initramfs)` prompt; the keyscript printed nothing because `rpi-fw-crypto` failed without a message and `set -e`
  ended the script. It now passes a regular file and reports failures; a test runs it against a fake that refuses
  pipes. Prepared again, the same Imager file booted the board.
* **Sparse images must not skip zero blocks in use.** `img2simg -s` or `e2image -ra` would leave zero-filled metadata
  as "don't care", i.e. garbage on the card and always garbage under LUKS. `ext4_sparse.py` follows the allocation
  bitmaps.
* **A new FAT boot partition would drop the image's own files**: custom images are signed in place.

## Sandboxed apps (2026-10-27/28)

* **podman creates mount targets inside a `Rootfs=` directory.** One run without the user namespace left
  `run/.containerenv` owned by real root, and every run with `UIDMap` then failed. Never start an app's container
  without its `UIDMap`.
* **crun mounts inside the app's user namespace**, so the container's root must traverse the path to the root file
  system: `0711` / `0700` permissions, like Android's `/data/data`.
* **systemd in the container needs `CAP_SYS_ADMIN` and AppArmor `mount`, `pivot_root`, `userns`**, or most Debian
  services fail with `226/NAMESPACE`. AppArmor 4 denies `userns_create` to a profile without `userns,`.
* **A memfd starts as mode 0777**: a read-only descriptor could be re-opened for writing through `/proc/self/fd`. The
  provider makes it 0444 and seals it with `F_SEAL_FUTURE_WRITE`.
* **The Raspberry Pi kernel disables the memory cgroup** by default: `cgroup_enable=memory`.
* **A dash in a slice name means a parent slice**: `vnapps.slice`, not `vn-apps.slice`.
* **Debian's arm64 kernel builds virtio_blk and ext4 as modules**, and a kernel package has no `modules.dep`.
* **`mke2fs -d <tarball>` loads libarchive at run time.** **A raw disk does not stay sparse on a Windows host.**
* **tarfile stops quietly at a damaged header**: `sanitize` requires a proper tar end.
* **The first board flashed "with the demo" had no apps at all** (2026-10-28, `2a03e58f`). The operator had ticked
  *in the image* and pressed **Rebuild** without **Save**. The ticks are a page draft, the row's badge shows the draft,
  and Rebuild force-builds the saved settings: the same digest, a `-r2` set without the packages. The build log's
  `otp-image.yaml` (no `otp-apps`, no `packages:`) and the empty `image.packages` / `image.apps` in the sheet showed
  it within minutes. Saved, the next build had a new digest and the demo ran. The page was left as it is (owner's
  call); the README says Save first.
* **`podman ps` on a just-flashed board said "Up About an hour".** A Pi 5 without an RTC battery boots at 1970 after a
  power cut; systemd moved the clock to the image's build time, the container started at 26 s, NTP jumped the clock
  about an hour forward at 35 s. podman keeps the start time it read. Not fixed on purpose (see [OS image](OS-Image)).

## Compute Module 4 (2026-11-09, found while adding it, not on hardware)

These came out of upstream's code and documentation and the station's own builds; no CM4 has been provisioned yet.

* **rpi-image-gen picks Adiantum for a SoC without hardware AES.** Its CM4 crypt image would have used
  `xchacha12,aes-adiantum-plain64`, while the station builds every container in `aes-xts-plain64`. Every rendered
  config now sets `device.luks2_cipher: aes-xts-plain64`.
* **rpiidp's `oem idpinit` checks `IGconf_device_class`** against the board's model (`/proc/device-tree/model`):
  `pi4` / `cm4` accept a CM4, `pi5` / `cm5` only BCM2712 boards. A custom set's `image.json` says `pi5`, so a CM4 gets
  a copy with its own class.
* **pi-gen-micro takes its targets comma-separated only.** `pi5-family cm4` makes it skip a target with a warning,
  not fail; the station turns spaces into commas.
* **On a BCM2711 the key lock lives in the OS firmware.** `lock_device_private_key` is applied by `start4.elf` inside
  `boot.img`, not by the EEPROM, and firmware that predates it ignores the line silently. `boot-slot.sh` checks every
  `start4*.elf` of a CM4 slot for the option string.
* **The BCM2711 ROM has one second stage.** It runs the plain `recovery.bin` whatever its OTP holds, so the Pi 5's
  refused-second-stage detection has nothing to detect on a CM4, and a slow start there must not count as a refusal:
  the page arms it only when the manifest names a recovery variant.

## Compute Module 4 on hardware (2026-11-11, `8726622b`, phases 1-2)

* **The kernel picks the table-based AES on a CPU without AES instructions.** `aes-neon-bs` was in the initramfs, but
  nothing loaded it, and `xts(aes)` came out as `xts(ecb(aes-arm64))`: not constant-time, with untrusted apps on the
  same CPU. Every station image now loads `aes_neon_bs` in its initramfs (`otp-aes`) before cryptroot, and dm-crypt
  takes the higher-priority `xts-aes-neonbs`. Being in the initramfs is not being loaded: check `lsmod`.
* **A BCM2711 halts through a reset.** After stage 3's `shutdown` the module came back as *BCM2711 Boot* while
  nRPIBOOT was low: the boot ROM takes the USB path before the bootloader's halt runs. `POWER_OFF_ON_HALT` is not the
  cause (on a BCM2711 it acts only with `WAKE_ON_GPIO=0`). The page now says what happens.
* **Spectre v2 and speculative store bypass are unmitigated** without EL3 firmware: the Raspberry Pi armstub of a
  BCM2711 has none, a Pi 5 boots through Arm Trusted Firmware. Debian's `arm-trusted-firmware` has an rpi4 build; the
  station puts it in (`builds.image.cm4_tfa`), on by default since it booted the secure image too (once the device
  tree was pinned, see below).
* **A module can come with a device key in OTP.** The gadget exported one in the open run that nobody had generated
  on this station. The flow exports an existing key as it is; the record now keeps the key's origin, and the page
  warns: whoever generated it may hold a copy.
* **Raspberry Pi's archive moves between image releases.** On 2026-11-04 libcamera went to 0.8, and the 2026-10-06
  release's `libcamera0.7` (which needs `libcamera-ipa` of its own version) could no longer be installed: the station
  image stopped building. The package layer leaves libcamera's soname package to its dependencies now. An `apt-get
  install -s` of the whole set in an arm64 container with Raspberry Pi's archive shows such a break in minutes.

## The CM4's secure run (2026-11-12, `8726622b`, phases 2b-5)

* **Arm Trusted Firmware overwrote the initramfs.** TF-A's rpi4 platform expands the device tree in place to 1 MiB
  (`fdt_open_into(dtb, dtb, 0x100000)` in `rpi4_prepare_dtb()`), and the firmware had put the tree 0x61 bytes below
  the initramfs: "invalid magic at start of compressed archive", no initramfs, no unlocked root. The open image had
  booted by luck of the layout. The layer pins the tree at 64 MiB (`device_tree_address`); not `device_tree_end`,
  which could leave TF-A no room at all.
* **A LUKS2 mapping cannot be resized without the passphrase** when its key is in the kernel keyring, even when the
  size does not change, and after the unlock the station image locks the firmware HMAC the keyscript needs.
  `rpi-resize` logged `crypt_resize() … Operation not permitted`, and a station crypt image could never grow its
  mapping after the first unlock. The partition now grows in the initramfs before the container is
  opened, so the mapping is full-size from the start and nothing needs the key afterwards. And Raspberry Pi OS Lite
  has no `resizepart` (Debian puts it in `util-linux-extra`), which the growth used to tell the kernel the new size:
  `partx -u -n N` (util-linux) does it now.
* **`otp-growroot` had never done anything on the station image.** It looked for a root named `/dev/mapper/*`; the
  station image mounts it as `/dev/disk/by-slot/system`, a link to `/dev/dm-N`, so it logged "nothing to do".
  `rpi-resize` had grown the file system all along, which nobody noticed until it was masked: a locked Pi 5 then
  kept a 5.9G file system on a 14.3G mapping. Resolve device links before deciding what a device is.
* **An open tab kept the old page** through a station update and drove a whole secure stage 3 with it. The page now
  compares the station's page version with the one it loaded and asks for a reload.
* **After a cable pull in stage 3 the gadget is gone**: it runs from RAM. The page's advice ("Provision") could not
  work; it now says to run stage 2 again.

## The TF-A re-test and anti-rollback (2026-11-12/13)

* **A LUKS2 mapping is a whole number of its sectors.** With 4096-byte sectors, a partition whose size past the data
  offset is not a multiple of 8 leaves the full-size mapping 1-7 sectors short. `otp-growroot` compared sector for
  sector and would have tried a resize that needs the key at every boot (a tester's review note, F11). Compare in the
  container's sectors.
* **A release note is not the binary.** rpi-eeprom 2026-10-23 announces `program_arb=1` for both chips, but the
  BCM2712 `recovery.bin` of that release names it only in a message; the option itself is missing, and recovery
  ignores an unknown `config.txt` key without a word. The station looks for the NUL-terminated key in the binary
  before it sends an irreversible option, and refuses to write an anti-rollback version that a later bootloader of its
  own (stage 2's `bootfiles.bin`) does not meet.

## macOS as a station host (2026-11-11)

* **A native arm64 engine needs no qemu.** The station required a `qemu-aarch64` binfmt entry and would have
  registered qemu for the engine's own architecture on Apple Silicon; it now accepts an arm64 engine as it is.
* **A host bind mount may refuse to punch holes.** `cp --sparse=always` into `/out` failed on macOS with OrbStack
  ("error deallocating"); `build.sh` falls back to `--sparse=auto`.
* **Tests that run the station's shell code need GNU tools and bash 4** (Debian's dialect); on macOS they skip with a
  hint, and the e2e runner takes the server's default work dir.

## First boot and the image

* **A first boot cut short lost Wi-Fi and SSH for good** (2026-10-06). The board was unplugged during cloud-init; its
  per-instance markers survived as empty files. The first-boot work is now one `bootcmd` block with its own marker
  written after `sync`, SSH also via the `ssh` flag file, and stage 3 ends with power-off.
* **Raspberry Pi OS Lite keeps Wi-Fi off**, and nothing in Imager's cloud-init files turns it on:
  `raspi-config nonint do_wifi_country`. YAML 1.1 reads a bare `on` as `true`.
* **`iwd` failed on the real board**; the image went to NetworkManager, then to the exact Raspberry Pi OS Lite package
  set.
* **"Password doesn't fit"** was not the keyboard after all (cloud-init in a chroot proved the hash applied), but
  `image.keyboard` stayed.
* **mmdebstrap leaves the build host's `/etc/resolv.conf`** when systemd-resolved is absent; `machine-id` must end as
  `uninitialized`.
* **Since rpi-image-gen v2.9.0 `cmdline.txt` does not exist at customize time**: kernel parameters are linux-base
  fragments.
* **The Pi 5 image's ext4 uses 16 KiB blocks**: an x86 kernel cannot mount it (the CM4 image's uses 4 KiB).

## Builds on Windows

* **Docker Desktop registers its own `aarch64` binfmt handler**, but rpi-image-gen checks
  `/proc/sys/fs/binfmt_misc/qemu-aarch64` by name: the station runs `tonistiigi/binfmt --install arm64` (lost on every
  Docker Desktop restart, re-checked before each arm64 build).
* **A Windows checkout has CRLF, no executable bits, and git symlinks become text files**: every script is staged
  CR-stripped with `chmod` restored in the container; nothing relies on symlinks; new files are committed LF.
* **pi-gen-micro's local apt repo has a `Release` without hashes**, and it keeps two dpkg databases.
* **Builds sometimes hang**: a no-output watchdog kills the named container; one heavy build at a time across
  processes; forced rebuilds go to `-r2`, `-r3`.
* **An exact Python patch pin broke `.venv`** when uv removed that patch release ("did not find executable at
  …cpython-3.15.1…"): `.python-version` is now `3.15`.
* **`bash` on `PATH` may be WSL's launcher**, which fails shell tests; put Git's `usr\bin` first.

## Google Sheets

* **60 requests per minute per user**: records are cached, writes re-read the row's serial first, every request has
  timeouts, failures retry every 10 s, and the server starts without Google.
* **An OAuth app left in *Testing* expires logins after 7 days**: publish it (the `drive.file` scope needs no
  verification).
* **A hanging Sheets kept the page at "Checking the server…"** (2026-11-12). Google answered the spreadsheet's
  metadata at once but hung on every cell read (from the station and from another network alike), while the
  spreadsheet opened in the browser. Each read took 60 s to time out, and every status request queued behind it started
  one of its own. Requests now wait at most 2 s for Google and the read goes on in the background. A value typed into
  an empty cell in the browser and removed again brought the API back within minutes; download a copy first, the
  spreadsheet is the only copy of the boards' keys.
