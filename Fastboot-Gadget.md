# Fastboot gadget

Stage 2 boots a small Linux on the board from USB: the **fastboot gadget**. Stage 3 drives it with fastboot
commands to export the device key, partition the card, write the image, check the encrypted root and power off.
The gadget is built by the station from Raspberry Pi's [pi-gen-micro](https://github.com/raspberrypi/pi-gen-micro)
with two changes of its own: **a restricted `rpi-fastbootd`** and **the `otp-keyexport` helper**.

## Why the gadget had to be restricted

On a secure board the gadget is signed with the board's key, so the board trusts it completely. And whoever runs
the page drives it. Stock `rpi-fastbootd` was, from that point of view, **a master key to the board**:

* `oem cryptopen` opens the encrypted root with the key the gadget derives from OTP, `oem mount` mounts it, and
  `oem upload-file` uploads any file or block device;
* `oem fwcrypto sign-hash` signs anything with the device key;
* `getvar:private-key`;
* `oem mac set` / `oem otp set` program OTP rows;
* a TCP data plane that flashes and erases for anyone on the board's network.

The station's rule is that a client only ever handles ciphertext. A gadget that decrypts on request would undo it.

## The station's rpi-fastbootd

[`docker/gadget.Dockerfile`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/gadget.Dockerfile)
clones `raspberrypi/rpi-fastbootd` at `FASTBOOTD_COMMIT` (`adf29cb`, the revision pi-gen-micro vendors), applies
[`docker/fastbootd/otp-station.patch`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/fastbootd/otp-station.patch)
and builds `rpi-fastbootd_<upstream version>+otp1_arm64.deb`. The gadget build puts it in place of the vendored deb,
pins it (priority 1001) and fails unless exactly that version ended up in the gadget (`fastbootd_version` in
`build-info.json`).

The patch:

| Change | Detail |
| --- | --- |
| Command allowlist | `download`, `upload`, `getvar`, `shutdown`, `reboot`, `erase`, `flash`, `oem`. No `set_active`, `fetch`. |
| OEM allowlist | `idpinit`, `idpwrite`, `idpgetblk`, `idpdone`, `fwcrypto init`, `cryptcheck`; `upload-file` of `/run/otp-keyexport/key.der` and `/run/otp-keyexport/status` only; `download-file` of `/run/otp-keyexport/request` only. Everything else (`cryptopen`, `mount`, `cryptsetpassword`, `fwcrypto sign-hash`, `eeprom-*`, `mac`, `otp`, …) is refused. |
| `oem cryptcheck <partition>` (new) | checks the LUKS key the board derives from OTP against the container (`crypt_activate_by_passphrase` without a device name) and answers `keyslot N`. Nothing is activated, nothing decrypted. |
| `shutdown` | really powers the board off (`systemctl poweroff`); upstream answered OKAY and paused the daemon. Stage 3 ends with it. A CM4, which has no power-off circuit of its own, halts. |
| `getvar:private-key` | dropped |
| Transport | USB only; `-i usb+tcp` from the package's launcher is ignored |
| Key status | `fwcrypto init` and `cryptcheck` refresh the OTP key status instead of using the one cached at start |

The last row is a bug fix: `rpi-fastbootd` caches the OTP key status when it starts, but `otp-keyexport` may generate
the key later in the same boot. `oem fwcrypto init` then tried to generate it again and failed with "Failed to
provision key: Unrecognized error code".

**What a client can still do with the gadget:** erase or overwrite the card (it could do that with the board in hand
anyway), and generate the OTP key of a blank slot (`fwcrypto init`, which stage 3 does in any case).

## The build-time self-test

The builder image does not keep a deb that has not passed
[`docker/fastbootd/station-test.sh`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/fastbootd/station-test.sh).
It links [`station_test.cpp`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/fastbootd/station_test.cpp)
with the daemon's own objects (all but `main.cpp`) and drives the **compiled dispatcher** over a scripted transport,
54 checks for `adf29cb`:

* every upstream OEM command outside the list, the allowed ones with other arguments, other file paths
  (`/etc/passwd`, `/dev/mmcblk0`, `..`), `getvar:private-key` and the dropped top-level commands must be refused;
* the helper file exchange, IDP and `cryptcheck` must reach their handlers;
* `CryptCheckNative` must name keyslot 0 for the board key and keyslot 1 for the recovery key of a LUKS2 header made
  there.

Testing the compiled code, not the patch text, is the point: an upstream refactoring that moves a command out of the
dispatcher the patch edits would otherwise pass unnoticed.

## The otp-keyexport helper

A pi-gen-micro package
([`docker/gadget-helpers/otp-keyexport/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/docker/gadget-helpers/otp-keyexport))
that brings the OTP device key to the station once:

* `otp-keyexport-boot.service` runs **before `rpi-fastbootd`** (which READ-locks a provisioned key at start, until the
  next boot) and exports an existing key with `rpi-fw-crypto privkey --key-id 1` to `/run/otp-keyexport/key.der`.
  On a blank slot it does nothing.
* A systemd path unit watches `/run/otp-keyexport/request`. When the page writes it (stage 3, blank slot, after the
  operator's confirmation), the helper runs `rpi-fw-crypto genkey --key-id 1 --alg ec` and exports the new key.
* After an export the helper READ-locks the key for the rest of the boot. `status` tells the page what happened.
* With `otp_keyexport=off` on the kernel command line (the board's own signed gadget, once the station holds its key)
  the helper never exports (`status` = `disabled`).

The gadget's `boot.img` must **not** carry `lock_device_private_key=1`: on the first run the helper must read the key.

## One gadget for both board families

The gadget boots every family its pi-gen-micro targets name: `builds.gadget.targets`, default `pi5-family,cm4`.

* **Comma-separated.** pi-gen-micro splits the targets at commas only; a space would make it skip the target with a
  warning. The station reads spaces in the setting as commas. A sheet that still says `pi5-family` (the old default)
  is read as the new default.
* **What a CM4 target adds:** the CM4's firmware (`start4cd.elf`, `fixup4cd.dat`: pi-gen-micro's cut-down firmware for
  `gpu_mem=16`) and device trees. The kernel (`rpi-v8`) is the same for both families.
* **Stage 2 refuses a board whose family no target covers** (`pi5-family`, `pi5`, `cm5` or `500` for a Pi 5; `cm4` or
  `pi4-family` for a CM4) and names the setting to change.
* **`oem idpinit` checks the device class.** rpiidp compares the `image.json`'s `IGconf_device_class` with the board's
  model (`/proc/device-tree/model`): `pi4` / `cm4` accept a CM4, `pi5` / `cm5` only BCM2712 boards. The station gives
  every board an `image.json` with its family's class (see [Compute Module 4](Compute-Module-4)).
* **Not confirmed on hardware:** that the cut-down `start4cd.elf` serves `rpi-fw-crypto` (`getvar:public-key`, the key
  export, `oem fwcrypto init`, `oem cryptcheck`). On a CM4 it is the gadget's firmware, not the EEPROM, that answers
  those calls; if it does not, the gadget needs the full firmware.

## Building it

The gadget key is `<pi-gen-micro commit>-<hash of gadget.Dockerfile, gadget-entrypoint.sh and every file under
docker/gadget-helpers and docker/fastbootd>-<targets>`: changing any of them makes the gadget "not built". The first
build compiles `rpi-fastbootd` (about 7 minutes), later builds take about 3. The `raspi-firmware` the gadget gets from
Raspberry Pi's apt repository is **not** part of the key: a firmware change upstream rebuilds nothing, which matters on
a CM4, where that firmware runs the crypto calls.

Things that bit, and stay handled:

* **`rpi-fastbootd` cannot be a submodule**: its tree has `dev-usb\x2dffs-fastboot.mount`, a file name Windows refuses.
  The builder clones it inside the container.
* `dpkg-buildpackage` reads `debian/changelog` before `rules` regenerates it: `debian/gen-version.sh` runs first (the
  `+otp1` suffix goes through it).
* pi-gen-micro's local apt repo has a `Release` without hashes, so cached apt lists never notice a new helper deb: the
  entrypoint deletes them and the previous `rpi-fastbootd` deb before each build.
* pi-gen-micro keeps two dpkg databases (`dpkg_admin` for its first phase, `build/var/lib/dpkg` for the rootfs);
  check the rootfs one.

## Design decisions

* **Patch upstream, do not write a new daemon.** IDP, sparse flashing and the firmware crypto calls are upstream's
  code; the patch only takes away and adds `cryptcheck`.
* **Widening the allowlist is a security decision**, not a convenience. The allowlist and what `js/fastboot.js` sends
  are checked against each other by a test.
* **A signature cannot be withdrawn.** Gadgets signed for a board with the stock daemon stay valid for that board.
  Rebuild before boards go out, and keep the per-board stage-2 files on the station.
* **One gadget for both families** (2026-11-09): the daemon, the helper and the kernel are the same, only firmware
  and device trees differ, so one build and one signature flow serve the Pi 5 and the CM4.

## How to check it

* **Build time:** the gadget build log shows `station-test.sh` passing all its checks; `build-info.json` names the
  `+otp1` version.
* **Tests:** `test_fastbootd_patch_allows_what_the_page_sends` in `tests/test_artifacts.py`; the page tests run against
  a gadget simulator (`tests/web/mocks.js`) that refuses everything outside the allowlist.
* **On a board in the gadget** (after stage 2, with the page closed, using Android's `fastboot` tool on Linux with
  the udev rule from the README): `fastboot getvar private-key`, `fastboot oem cryptopen mmcblk0p2` and
  `fastboot oem upload-file /etc/shadow` must all be refused; `fastboot getvar serialno` must answer.
