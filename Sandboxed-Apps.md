# Sandboxed apps: containers and isolation

The station image can carry Debian packages of the operator's own, of two kinds:

* **System packages** are trusted. They are installed like the image's own packages, their maintainer scripts run
  in the image build, and their services run as whatever they ask for, root included. A system package may
  **offer permissions** to apps.
* **Apps** are any ordinary `.deb`: their own dependencies, systemd units, users and maintainer scripts. Nothing in
  them is restricted. Instead, each app **runs in its own container**, isolated from the board and from every other
  app, like an Android app, and reaches the rest of the system only through the D-Bus calls the operator granted it.

**What for.** A drone's software is not written by one team. A detection algorithm from a contractor, a research
prototype, a customer's add-on: all should run on the board without being able to read the board's keys, reach the
network, touch the camera or the flight hardware directly, or interfere with each other. The trusted system services
own the hardware and hand out exactly what each app was allowed to have.

## The model in one picture

```mermaid
flowchart TB
    subgraph Host["Raspberry Pi OS (host)"]
        SYS["System package service<br/>(trusted, e.g. camera owner)<br/>checks caller UID in registry.json"]
        BUS["system D-Bus"]
        subgraph A1["vn-app-X (slot 1): UIDs 1114112–1179647"]
            C1["container: systemd + the app's units<br/>Network=none, AppArmor, no devices,<br/>MemoryMax / CPUQuota / TasksMax"]
        end
        P1["xdg-dbus-proxy as vnapp1<br/>--filter --call=granted methods only"]
        subgraph A2["vn-app-Y (slot 2): UIDs 1179648–1245183"]
            C2["container"]
        end
        P2["xdg-dbus-proxy as vnapp2"]
    end
    C1 -- "/run/dbus (its own proxy socket)" --> P1 --> BUS
    C2 -- "/run/dbus" --> P2 --> BUS
    BUS --> SYS
```

Each app has its own UID range, its own root file system, its own container and its own bus proxy. Two apps never
share any of them.

## From upload to board

| Step | Where | What happens |
| --- | --- | --- |
| Upload | station | `PUT /api/packages?kind=system\|app`. The station reads only the metadata ([`debpkg.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/debpkg.py)): control fields, scripts, file list, the permissions a system package offers, the ones an app requests (`X-Sandbox-Permissions`). Nothing is unpacked. |
| Preparation (apps only) | station, in a VM | the app is installed into a root file system of its own (below) |
| Selection | page / sheet | `image.packages` (system), `image.apps` (`<id> slot=<1..64> grant=… memory=… cpus=… tasks=…`) |
| Image build | station | system debs go into `packages:`; layer `otp-apps` gets every app's root file system (owners moved into its slot's range) and `sandbox.tar` (all generated files) |
| Board | first boot on | sysusers create the users, tmpfiles the directories, the quadlet generator the container units, AppArmor loads the profiles, the proxies and containers start |

### Installing an untrusted package on the station

An app's maintainer scripts are arbitrary code that expects to run as root. Running them in a privileged container
or in the image build would hand them the station or the image. So **they run only inside a throwaway arm64 VM**
(`otp-app-builder`, [`docker/apps.Dockerfile`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/apps.Dockerfile)):

1. **`app-vmkit.sh`** (once): Debian trixie's arm64 kernel with the modules a virtio disk with ext4 needs (resolved from
   `modinfo -F depends`, since a kernel package has no `modules.dep`), busybox, and `app-vm-init` as `/init`. Downloaded
   with apt, signatures checked.
2. **`app-rootfs.sh`** (privileged, network): Debian trixie arm64, minbase + systemd, plus the app's `Pre-Depends` and
   `Depends` from Debian (`apt-get satisfy`). Only Debian's own maintainer scripts run here. The result is an ext4 disk
   image (`mke2fs -d <tar>`) with the app's `.deb` in `/vn-install`.
3. **`app-install.sh`** (`--network none`, `--cap-drop ALL`, `no-new-privileges`): `qemu-system-aarch64` (TCG, no KVM)
   boots the kit with two disks and nothing else. `/init` runs `dpkg -i` in a chroot of the first disk, writes the
   root file system as a tar to the second disk and powers off. About 20 s for the demo app.
4. **[`rootfs_tar.sanitize`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/rootfs_tar.py)** reads
   that archive **as untrusted** and writes the prepared `rootfs.tar`: normalised names, no `..`, no member twice,
   nothing below a symbolic link, no device nodes, nothing below `dev/`, `proc/`, `sys/`, owners 0..65535 only, set-ID
   bits kept (they only switch between the app's own users), file capabilities rewritten as namespaced (v3) ones with
   the app's base UID as root, every other extended attribute dropped, and a proper tar end required (a truncated VM
   result is refused, not turned into half a root file system).

The same `sanitize` runs again with the app's base UID when the image's config directory is written, moving every
owner into the app's slot.

## What an app gets on the board

App *N* (its slot, 1..64), named after its package (`vn-app-<package>`):

| Isolation | How | Effect |
| --- | --- | --- |
| **Own UID range** | host UIDs/GIDs `0x100000 + N·65536` … `+65535`; `UIDMap=0:<base>:65536` in the quadlet; user `vnapp<N>` = the base UID, member of `vnapps` | container root is an unprivileged host UID; nothing in the app is root on the host; two apps never share a UID |
| **Own root file system** | `/var/lib/vn-apps/vn-app-<package>/rootfs` (`/var/lib/vn-apps` `0711`, the app's directory `0700` for its base UID) | the app sees only its own files and keeps its state there across boots; no other host user can list or enter it |
| **Rootful podman container** | quadlet `/etc/containers/systemd/vn-app-<package>.container`, `Rootfs=`, `Exec=/sbin/init` (systemd inside) | the package's own units start as it enabled them; own PID, IPC and mount namespaces |
| **No network** | `Network=none`; AppArmor denies `inet`, `inet6`, `packet` | only `lo`, no sockets to the outside |
| **No devices** | podman's minimal `/dev`; AppArmor denies `/dev/vcio` | no camera, no storage, no firmware mailbox: no HMAC with the OTP key, no LUKS key |
| **AppArmor** | profile `/etc/apparmor.d/vn-app-<package>` via `PodmanArgs=--security-opt=apparmor=…` | podman's default plus what systemd inside needs (mount, pivot_root, user namespaces), minus IP and packet networking; writes to `/proc` and most of `/sys` denied; `/sys/firmware`, `/sys/kernel/security` denied entirely |
| **Capabilities** | `AddCapability=CAP_SYS_ADMIN` | valid only in the app's own user namespace, so systemd inside can sandbox the package's services |
| **Resource limits** | `MemoryMax` (256 MiB), `CPUQuota` (100%), `TasksMax` (512) per app, in `vnapps.slice` (`CPUWeight=50`, `IOWeight=50`) | an app cannot starve the system or the others |
| **System bus through its own proxy** | `vn-app-<package>-bus.service`: `xdg-dbus-proxy --filter` with one `--call=` per granted method, running as `vnapp<N>`, its socket mounted at `/run/dbus` | the app sees only the names it may call, owns none, and services see the proxy's UID, i.e. the app's |
| **A registry for services** | `/etc/vn-apps/registry.json`: UID → app, version, permissions | trusted services check every caller a second time |

### Why systemd inside, and why `CAP_SYS_ADMIN`

Debian packages ship systemd units, and most Debian services use `PrivateTmp=`, `ProtectSystem=`, `DynamicUser=` and
similar. Without `CAP_SYS_ADMIN` in the container's user namespace and AppArmor `mount`, `pivot_root` and `userns`,
every such unit fails with `226/NAMESPACE`. AppArmor 4 also denies `userns_create` to a profile without `userns,`,
and podman's `containers-default` has none, so the station writes its own profile. Both are confined to the app's own
namespaces; the probe reports them as `INFO`.

### Permissions: who decides what

```mermaid
sequenceDiagram
    participant App as App (container)
    participant Px as Its proxy (as vnapp1)
    participant Bus as system bus
    participant Svc as System service
    App->>Px: GetFrameHandle()
    Px->>Px: allowed by --call rule? (operator's grant)
    Px->>Bus: call, as UID 1114112
    Bus->>Bus: D-Bus policy: group vnapps may send to this interface
    Bus->>Svc: call
    Svc->>Bus: GetConnectionUnixUser → 1114112
    Svc->>Svc: registry.json: uid 1114112 = vn-demo-detector, has demo.frames.read?
    Svc-->>App: read-only fd / or DENIED
```

Three independent checks: the proxy (only granted methods), the bus policy (only `vnapps` members, on this
interface), the service (the UID's granted permissions in the registry).

A **system package offers permissions** with a catalog in `/usr/share/vn-apps/permissions/<service>.json`:

```json
{
  "service": "io.github.DetectInt.Demo",
  "permissions": {
    "demo.frames.read": {
      "description": "Read the provider's camera frames (a read-only handle to its shared memory)",
      "calls": [{"interface": "io.github.DetectInt.Demo1", "method": "GetFrameHandle",
                 "path": "/io/github/DetectInt/Demo"}]
    }
  }
}
```

An **app requests permissions** with an optional control field, `X-Sandbox-Permissions: demo.frames.read,
demo.detections.report`. The page marks those as *requested*; **nothing is granted by itself**: the operator ticks
each one. A grant that no system package in the image offers is a problem the build refuses.

## The demo

[`examples/apps/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/examples/apps), built with
`uv run python -B examples/apps/build.py` (standard library only):

* **`vn-demo-provider`** (system package): a synthetic camera, a bright blob moving over a gradient, 320×240 grey at
  30 Hz, in a sealed memfd ring. D-Bus `io.github.DetectInt.Demo`: `GetFrameHandle() -> h` hands out a **read-only**
  descriptor, `ReportDetection(t frame, i x, i y, d score) -> b` scores a detection against the true position. It
  offers `demo.frames.read` and `demo.detections.report`, checks callers by UID against the registry and logs every
  app's detections and error.
* **`vn-demo-detector`** (app): finds the blob five times a second and reports it. A second unit,
  `vn-demo-detector-probe`, checks once at start what its sandbox lets through.

**The memfd detail.** A memfd starts as mode 0777: whoever holds a read-only descriptor could re-open it for writing
through `/proc/self/fd`. The provider makes it 0444 (another UID's container root has no `CAP_FOWNER` over it) and
seals it with `F_SEAL_FUTURE_WRITE`.

### What the probe tried on board `2a03e58f` (2026-10-28)

| Attempt | Result |
| --- | --- |
| map the frame ring writable / write to it / re-open it for writing | EACCES / EBADF / EACCES |
| names visible on the bus | only `io.github.DetectInt.Demo`, `org.freedesktop.DBus` and unique names |
| call systemd on the host (`org.freedesktop.systemd1 ListUnits`) | `ServiceUnknown` |
| own a name on the bus | `AccessDenied` |
| TCP to 1.1.1.1:53, UDP to 8.8.8.8:53, raw socket | EACCES |
| open `/dev/vcio`, `/dev/mem`, `/dev/mmcblk0`, `/dev/video0`, `/dev/shm/camhub_frames` | ENOENT |
| open `/boot/firmware/cmdline.txt`, `/var/lib/vn-apps`, `/run/vn-apps` | ENOENT |
| load a kernel module | EPERM |
| processes it can see | 3, its own |
| signal the host's PID 1 | ESRCH (PID 1 is its own init) |
| `uid_map` | `0 1114112 65536` |
| AppArmor | `vn-app-vn-demo-detector (enforce)` |
| mount a tmpfs, create a user namespace | INFO: allowed, inside its own namespaces |
| **summary** | **23 PASS, 2 INFO, 0 FAIL** |

And the provider: `vn-demo-detector (uid 1114112): 25 detections in 5 s, mean error 0.0 px; … 0 for unknown frames, 0
over the rate limit`.

## Using it

1. In the **OS image** panel, under Applications: **Upload system package…** / **Upload app…** (arm64 or `all`).
   An app is prepared right away (a few minutes).
2. Tick **in the image** for each package. For an app, tick its permissions and set its limits; **Sandbox** shows the
   files the board will get.
3. **Save**, in the header of the OS image panel. The ticks are only a draft until then, although the row says
   *in the image* at once. Saving a change of packages starts the rebuild by itself (`builds.auto`). **Rebuild** under
   Server builds builds the *saved* settings and ignores the draft.
4. When the image is ready, provision the board (stage 3).

**Writing a system package that offers permissions:** own a D-Bus name, allow group `vnapps` to send to your
interface in a `dbus-1/system.d` policy, ship the catalog, and in every method check the caller's UID
(`GetConnectionUnixUser`) against `/etc/vn-apps/registry.json`. Hand out descriptors, not paths: the app cannot open
anything on the host.

**Writing an app:** an ordinary Debian package. Its postinst runs in an ordinary arm64 VM, not on the board: no serial
number, no network, systemd not running (units are enabled, not started). Device-specific setup belongs in the
service's start. It cannot use the board's hardware, the network, the host's configuration (udev, kernel modules,
`cmdline.txt`) or another app.

## Invariants

* An app's maintainer scripts never run outside the installer VM: not in the privileged `app-rootfs.sh`, not in the
  image build.
* Every root file system that leaves the VM goes through `sanitize` before anything unpacks it, and again with the
  app's base UID on its way into the image.
* An app's container never starts without its `UIDMap`/`GIDMap`. Its owners are always inside its own slot's range, and
  two apps never share a slot. File capabilities are v3 with the app's base UID as root (a v2 capability would be a
  real one for any host process running the file).
* An app's D-Bus proxy runs as the app's base UID, and services decide by that UID. Never run it as root or share one
  proxy between apps.

## What it took (prototyped by hand on a Pi 5 with trixie and kernel 6.18, 2026-10-27)

* **podman creates mount targets inside a `Rootfs=` directory** (`run/.containerenv`, `etc/hosts`). One run without the
  user namespace left `run/.containerenv` owned by real root, and every run with `UIDMap` then failed with "Permission
  denied". Hence the invariant above.
* **crun mounts inside the app's user namespace**, so the container's root must be able to traverse the path to the
  root file system: `0711` on the parent, `0700` for the base UID on the app's directory (Android's `/data/data`
  model). The proxy socket likewise: `/run/vn-apps` `0711`, `<app>/` `0700`, `<app>/bus/` `0755`, the socket `0777`.
* **The Raspberry Pi kernel disables the memory cgroup** (`cgroup_disable=memory` from the firmware): the layer adds
  `cgroup_enable=memory`.
* **A dash in a slice name means a parent slice**: `vn-apps.slice` landed in `vn.slice`; it is `vnapps.slice`.
* **Debian's arm64 kernel builds virtio_blk and ext4 as modules**, and `mke2fs -d <tarball>` needs libarchive at run
  time. A raw disk does not stay sparse on a Windows host, so the VM's result disk is sized from the root image.

## On a Compute Module 4

The mechanism is the same, and an app's root file system is prepared once and goes into both families' images. The
BCM2711 and BCM2712 kernel defconfigs (raspberrypi/linux `rpi-6.18.y`, compared on 2026-11-09) agree on every
sandbox-relevant option; they differ in the page size (4 KiB vs 16 KiB) and `VA_BITS`. What does differ on a CM4:
CPU side-channel mitigations (check `/sys/devices/system/cpu/vulnerabilities/*`), far fewer resources (a slower CPU,
1-8 GB of RAM, software AES on every disk read; the limits were tuned on a Pi 5, and on a 1-2 GB module the sum of the
apps' `memory=` limits must stay below the RAM minus what the system needs, or the host's OOM killer may hit a system
service), the page size (an app checked only on a CM4 may fail on a
Pi 5), and the camera stack (Unicam and the VideoCore ISP instead of RP1 and the PiSP). **The demo has not run on a
CM4.** Details on [Compute Module 4](Compute-Module-4#sandboxed-apps-on-a-cm4).

## How to check it

**Automated:** `tests/test_packages.py` (upload, preparation, the image inputs and problems), `tests/test_rootfs_tar.py`
(every `sanitize` rule), `tests/test_imageconfig.py` (`image.apps` lines, the `otp-apps` layer, the fragments).

**The build:** the image job's log prints the generated `otp-image.yaml`. It must have `apps: otp-apps` under `layer:`,
an `otpapps:` block, the system packages under `packages:`, and then `files next to it: apps/apps.list,
apps/sandbox.tar`. `<work>/artifacts/image/cfg/<job>-clear/apps/` holds each app's root file system (owners inside its
range), `apps.list` and `sandbox.tar`. The packages are part of the image set's digest: a set built with them has a new
name.

**The board** (SSH; `sudo` where needed):

| Check | Expected |
| --- | --- |
| `systemctl list-units --all 'vn*'`, `systemctl --failed` | the provider, `vn-app-<pkg>` and `vn-app-<pkg>-bus` active, `vnapps.slice` active, nothing failed |
| `tr ' ' '\n' < /proc/cmdline \| grep cgroup`, `cat /sys/fs/cgroup/cgroup.controllers` | `cgroup_enable=memory`; `memory` listed |
| `ps -eo uid,label,args \| awk '$1>=1114112 && $1<=1179647'` | the container's processes in slot 1's range, all `(enforce)`; the proxy as `vnapp1` |
| `cat /sys/fs/cgroup/vnapps.slice/vn-app-<pkg>.service/{memory.max,cpu.max,pids.max}` | `268435456`, `100000 100000`, `512` |
| `sudo podman inspect vn-app-<pkg> --format '{{.HostConfig.NetworkMode}} {{.HostConfig.IDMappings.UIDMap}} {{.AppArmorProfile}}'` | `none [0:1114112:65536] vn-app-<pkg>` |
| `sudo podman exec vn-app-vn-demo-detector journalctl -u vn-demo-detector-probe -o cat` | `23 PASS, 2 INFO, 0 FAIL` |
| `sudo aa-status` | the app's profile in enforce mode, its processes under it |

A board with no `vn*` units, no podman and no `cgroup_enable=memory` was flashed from an image built without the
packages: check the build first. That is exactly what happened on 2026-10-28 when the ticks were not saved before a
Rebuild (see [Lessons learned](Lessons-Learned)).
