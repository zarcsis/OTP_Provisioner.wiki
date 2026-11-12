# OS image

Stage 3 writes an operating system to the board's card. By default it is the **station image**: Raspberry Pi OS
Lite (trixie, arm64), one for the Raspberry Pi 5 and one for the Compute Module 4, built by the station with
[rpi-image-gen](https://github.com/raspberrypi/rpi-image-gen) (v2.9.0). It can also be an operator's own image
(see [Custom images and the Imager file](Custom-Images-and-Imager-File)).

## One image, configured per board at first boot

The station image is **the same for every board of a family**. Like the official image it comes up with the first
user `pi` locked, SSH off and Wi-Fi off. What makes a board yours is written at stage 3 into **its own boot
partition** as cloud-init files, the way Raspberry Pi Imager customises Raspberry Pi OS.

**Why the Imager model.** An image build takes 12–17 minutes per variant. Baking the account, Wi-Fi and host name
into the image would mean a rebuild for every change and an image per board. With the first-boot files, a changed
setting applies to the next board flashed, with no rebuild; boards provisioned earlier keep what they got. Only
`image.name`, `image.packages` and `image.apps` rebuild the image.

| Setting (`image.*`) | On the board |
| --- | --- |
| `hostname` (`{family}-{serial}`) | host name, `/etc/hosts`; `{serial}` = the board's 8-hex serial, `{family}` = `pi5` or `cm4`; avahi announces `<name>.local` |
| `timezone`, `keyboard` | `/etc/localtime`, `/etc/default/keyboard` (the console layout the password is typed with; Raspberry Pi OS defaults to `gb`) |
| `user`, `password_hash` | Raspberry Pi OS renames its first user `pi` to this name and sets the password (stored only as a SHA-512 crypt hash) |
| `ssh`, `ssh_password_login`, `ssh_authorized_keys` | SSH on at first boot, keys in `~/.ssh/authorized_keys`, password login on or off |
| `wifi_ssid`, `wifi_password`, `wifi_country`, `wifi_hidden` | a netplan network that NetworkManager runs (the passphrase as a PMK), the regulatory domain, the radio switched on |

Time zone, Wi-Fi country and keyboard come from lists taken from the Debian packages the image installs (`tzdata`,
`wireless-regdb`, `xkb-data`); the server accepts only values from those lists.

### The first-boot files

[`otp_server/firstboot.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/firstboot.py) writes
Imager's `cloudinit-rpi` files: `user-data` (`#cloud-config`), `network-config` (netplan v2, only with Wi-Fi),
`meta-data` (`instance-id: otp-<serial>-<hash>`), an empty `ssh` file when SSH is on, and Imager's kernel parameters
in `cmdline.txt` (`cfg80211.ieee80211_regdom=<country>`, `ds=nocloud;i=<instance>`). On a secure board the
parameters go into the `cmdline.txt` inside the signed `boot.img`, and the files next to it.

The `instance-id` is a hash of the files: cloud-init ignores a new seed with an old id.

**A first boot cut short does no harm.** What Imager puts in `runcmd` (SSH on, password-less `sudo` for a key-only
account, the Wi-Fi radio on) is one `bootcmd` block instead. `bootcmd` runs at the start of every boot; the block
does its work, `sync`s and only then writes its own marker (`/var/lib/cloud/instance/otp-firstboot.done`), so it
runs until it has completed once.

Why: on 2026-10-06 a board was unplugged from the station's USB while cloud-init ran. Its per-instance markers
survived as empty files with their work lost, the next boot crashed on an empty `network-config.json`, then marked
`scripts_user` done on a boot with no user-data, and `runcmd` never ran: no Wi-Fi, no SSH, for good. cloud-init's own
markers are not enough. The second half of the fix is that stage 3 ends with power-off, so the first boot runs on
the board's own supply.

**Wi-Fi is off in Raspberry Pi OS Lite** (`WirelessEnabled=false`, rfkill files) and nothing in Imager's cloud-init
files turns it on; `raspi-config nonint do_wifi_country XX` does (`nmcli radio wifi on` for country `00`). YAML 1.1
reads a bare `on` as `true`, so the value is quoted.

**Secrets on the boot partition.** The first-boot files are plain files on a FAT partition: the account's password
hash and the Wi-Fi PMK can be read by whoever holds the card, on every board (the root of a secure board is
encrypted; its boot partition is not). This is by design and listed on [Security model](Security-Model).

## What the image is

[`image/layer/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/image/layer) holds the station layers:

| Layer | Content |
| --- | --- |
| `otp-rpios-packages` | the exact package set of an official Raspberry Pi OS Lite release, generated from the release's `.info` file by `image/rpios_packages.py`, without the kernels and without libcamera's soname package (`libcamera0.7` …), which `libcamera-ipa` and `rpicam-apps` pull: Raspberry Pi's archive moves libcamera between releases (0.8 on 2026-11-04), and the release's soname package then cannot be installed |
| `otp-rpios-kernel-2712`, `otp-rpios-kernel-v8` | the kernel metapackages of each flavour (`linux-image-rpi-2712` / `linux-headers-rpi-2712` for the Pi 5, `linux-image-rpi-v8` / `linux-headers-rpi-v8` for the CM4), generated by the same script; an image gets its family's. The official image carries both kernels; a station image one |
| `otp-rpios-lite` | puts that set on rpi-image-gen's Debian and Raspberry Pi base, keeps the manuals and docs the official image has |
| `otp-rpios-setup` | what pi-gen configures beyond packages: `pi` locked, SSH off with host keys made at first boot, Wi-Fi off until a country is set, classic interface names, avahi, `machine-id` = `uninitialized`, the NoCloud templates, no build leftovers; **AppArmor on**; the initramfs script `otp-aes` (a CPU without AES instructions, the CM4, gets the constant-time bit-sliced AES before cryptroot); in the crypt variant `otp-growroot` and `rpi-eeprom-update` off |
| `otp-tfa-rpi4` | only for the CM4 and only with `builds.image.cm4_tfa`: Debian's Arm Trusted Firmware (`arm-trusted-firmware`, platform rpi4) as the armstub, for the Spectre v2 / v4 workarounds (see [Compute Module 4](Compute-Module-4)) |
| `otp-apps` | only when `image.apps` is set: podman, crun, xdg-dbus-proxy, the sandboxes, `cgroup_enable=memory` (see [Sandboxed apps](Sandboxed-Apps)) |

**Why the exact official package set.** An earlier image used `iwd` for Wi-Fi. On the real board `iwd` had a
correct profile and never associated, and `raspi-config` did not know it. The image
went to NetworkManager, then to the exact Raspberry Pi OS Lite package set, so that the board behaves like the
official image and its documentation applies. When the base release moves, regenerate the set and re-verify the
first boot on hardware: cloud-init, NetworkManager and `raspi-config` behaviour all changed between releases during
this project.

**AppArmor.** The Raspberry Pi kernel has AppArmor built in but selects no LSM by default (`CONFIG_LSM=""`), so
Raspberry Pi OS ships the package with it off. The station image turns it on with `apparmor=1 security=apparmor`
on the kernel command line and enables `apparmor.service`. The sandboxed apps depend on it.

**Kernel command line fragments.** Since rpi-image-gen v2.9.0 a layer never edits `/boot/firmware/cmdline.txt` in a
customize hook (the file does not exist yet): linux-base assembles `/etc/kernel/cmdline` from every layer's
`<layer>.d/for/linux-base/cmdline.d/` fragments in a late hook. AppArmor (`60-apparmor`) and the memory cgroup
(`60-memcg`) are such fragments; `tests/test_imageconfig.py` runs them through upstream's own assembler.

### Two variants

| Variant | Scenario | Difference |
| --- | --- | --- |
| `clear` | open | the root as ext4 |
| `crypt` | secure | rpi-image-gen's encrypted layout (`IGconf_image_pmap=crypt`), `cryptsetup`, the `hwkey` keyscript in the initramfs (which locks the firmware HMAC after the unlock), `otp-growpart` in the initramfs and `otp-growroot`, `rpi-eeprom-update.service` off, `rpi-resize.service` masked; stage 3 replaces the root with the board's own container (see [Disk encryption](Disk-Encryption)) |

Each build is collected into an **IDP set**: rpi-image-gen's `image.json` plus Android sparse pieces of at most
`provisioning.max_piece_size` (256 MiB, the gadget's `max-download-size`), each with its SHA-256. The set's name
includes the image name, the variant's label, the rpi-image-gen version and a digest of every input (the station
layers, the build scripts, the overrides, the packages): `trixie-arm64-clear-v2.9.0-98769f76`.

### One image pair per board family

`builds.image.families` (default `pi5` and `cm4`) names the families the station builds for: a clear and a crypt
image each, so four images by default, about 12 minutes each. A station that never sees a CM4 can drop `cm4` and save
two builds; stage 3 of a board whose family is not listed waits with a note naming the setting.

| Family | Device layer, device class | Kernel layer | ext4 blocks | Labels |
| --- | --- | --- | --- | --- |
| `pi5` (Raspberry Pi 5, CM5, Pi 500) | `rpi5`, `pi5` | `otp-rpios-kernel-2712` (16 KiB pages) | 16 KiB | `clear`, `crypt` (the names the station always had) |
| `cm4` (Compute Module 4) | `rpi-cm4`, `cm4` | `otp-rpios-kernel-v8` (4 KiB pages) | 4 KiB | `cm4-clear`, `cm4-crypt` |

The other layers are the same for both. Every rendered config sets `device.luks2_cipher: aes-xts-plain64`
(rpi-image-gen would pick Adiantum for the CM4, which has no AES instructions; see
[Disk encryption](Disk-Encryption)).
[`image/example.yaml`](https://github.com/zarcsis/OTP_Provisioner/blob/master/image/example.yaml) and
[`image/example-cm4.yaml`](https://github.com/zarcsis/OTP_Provisioner/blob/master/image/example-cm4.yaml) are the
configs of the default settings, kept equal to what the server renders by a test. A set's manifest names its family;
a board is served only a set of its own family, with its family's device class in `image.json` (`oem idpinit` refuses
another; see [Compute Module 4](Compute-Module-4)).

## Time on a board without an RTC battery

A Pi 5 without an RTC battery starts at 1970 after a power cut. systemd-timesyncd moves the clock up to the timestamp
of `/var/lib/systemd/timesync/clock` (on the first boot that is the image's build time, later the last time it was
saved, at most a minute before the power went), and NTP corrects it once the network is up. Logs of the first
seconds, and the start time podman records for a container started before the sync, are therefore off by the jump
(on 2026-10-28 `podman ps` said "Up About an hour" on a board booted two minutes earlier). Nothing in the station
depends on wall-clock time. Making services wait for `time-sync.target` would stall them on a board without
network; an onboard time source (GPS with gpsd and chrony) is the real fix for a device in the field.

## How to check it

**Automated:** `tests/test_firstboot.py` (the seed, the `bootcmd` block under `sh`), `tests/test_imageconfig.py`
(the generated rpi-image-gen config of each family, the fragments through upstream's assembler),
`tests/test_rpios_packages.py` (the package layer and the kernel layers), `tests/test_imagejson.py`, `tests/test_cm4.py`
(the image of each family), the e2e runner (both variants of each family; scenarios A-D).

**On a board after its first boot:**

| Check | Expected |
| --- | --- |
| `hostname`, `timedatectl` | the configured host name and time zone |
| `cloud-init status --long` | `done`, no errors |
| `ls /var/lib/cloud/instance/otp-firstboot.done` | present |
| `nmcli -t -f NAME,DEVICE connection show --active` | the Wi-Fi network on `wlan0` |
| `systemctl is-enabled ssh` | `enabled` (with `image.ssh`) |
| `tr ' ' '\n' < /proc/cmdline \| grep -E 'apparmor\|security'`, `sudo aa-status` | `apparmor=1`, `security=apparmor`; profiles loaded |
| `cat /etc/rpi-issue` | `Generated using rpi-image-gen … Artefact version: v2.9.0` |

**Diagnosing a first boot that did not configure the board** (for example "the password doesn't fit"): take the
board's boot partition from `<work>/modules/<serial>/stage3/<fp>/boot.vfat.sparse`, look at the files, and run
cloud-init in an overlay chroot of the built root file system. That is how a report of a wrong password was settled:
cloud-init in the chroot showed the hash applied, so the image was right (the suspected console keyboard layout was
not the cause, but `image.keyboard`, default `us`, stayed). The Pi 5 image's ext4 uses 16 KiB blocks, which an x86
kernel cannot mount: inspect it with `debugfs`. The CM4 image's uses 4 KiB blocks.
