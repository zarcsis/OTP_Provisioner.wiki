# Architecture

The station has four moving parts: a **web page** that talks to the board over USB, a **server** that owns
every secret and every decision, **Docker** in which every file for the board is built, and a **Google
spreadsheet** that stores settings and the board registry.

```mermaid
flowchart LR
    subgraph OM["Operator machine"]
        P["Web page<br/>index.html + js/<br/>(Chrome / Edge)"]
        S["Server<br/>otp_server (FastAPI)<br/>127.0.0.1:8765"]
        D["Docker engine<br/>tools, gadget, image,<br/>app builders"]
        W[("Work directory<br/>artifacts, jobs, per-board files")]
    end
    G[("Google Sheets<br/>settings + modules")]
    B["Raspberry Pi 5 or CM4<br/>boot ROM / second stage /<br/>fastboot gadget"]

    P -- "JSON + files (same origin)" --> S
    S -- "OAuth, Sheets API" --> G
    S -- "docker build / run" --> D
    D --> W
    S --> W
    P -- "WebUSB: rpiboot, fastboot" --> B
```

The page never talks to Google or Docker, and the server never talks to the board. Everything the board receives
passes through the page, which is why the page is treated as untrusted (see [Security model](Security-Model)).

## The server

`create_app()` ([`otp_server/app.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/app.py))
builds every service eagerly. Until the operator has signed in to Google and the settings sheet has been read,
the module, stage and build endpoints answer **401** with what is missing.

| Part | Role |
| --- | --- |
| `ModuleService` ([`modules.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/modules.py)) | The only writer of board records and the only place that decides stage verdicts. Generates per-board secrets on first contact, tracks the scenario, the OTP lock state and the device key. |
| `Artifacts` ([`artifacts/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/otp_server/artifacts)) | Turns a board record into a **stage manifest** (`/api/modules/{serial}/stage/{n}`): the list of files the page must give the board, with sizes and SHA-256. It **pins** those files: `/files/{name}` serves exactly the bytes the manifest named, or 409 if they changed since. |
| Board families ([`boards.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/boards.py)) | The one place that knows what differs between a BCM2712 board (`pi5`) and a BCM2711 Compute Module 4 (`cm4`). See below. |
| Builders | `tools` (the signing/packing image), `gadget` (the fastboot ramdisk), `image` (the OS image, two variants per board family), stage 1 and stage 2 files, the per-board LUKS container, custom images, apps. |
| `Jobs` ([`jobs.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/jobs.py)) | Background jobs with logs streamed to the page over Server-Sent Events. Heavy builds (gadget, image, apps) are serialised by `<work>/tmp/heavy.lock`, across processes. Quick builds (signing, the LUKS container) run inline in the manifest request with the same machinery. |
| Docker runner ([`docker.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/docker.py)) | Runs the docker CLI, names every container, kills one that prints nothing for `docker.idle_timeout`, registers the arm64 binfmt handler, masks secrets in logged command lines. |
| Storage ([`storage/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/otp_server/storage)) | The `modules` worksheet: one row per board, an append-only field list, cached in memory, quota-aware. |
| Settings ([`settings.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/settings.py)) | The `settings` worksheet, re-read at most every 15 s and validated as a whole. |

### Builds are content-addressed

Every artifact directory is written as `*.partial` and committed with a `.complete` marker. Its name contains a
**key or fingerprint over every input**: the submodule commit, a hash of the scripts and Dockerfiles, the
settings that go into it, the uploaded packages by SHA-256. Editing any input therefore makes the artifact
"not built" rather than silently stale, and the server (with `builds.auto`) rebuilds it. A forced rebuild never
replaces a served build in place; it goes to `-r2`, `-r3`, … next to it.

Why: a board must get exactly the bytes the manifest promised, a manifest must never mix files from two builds,
and an operator must be able to tell from a name what went into it. The same discipline is what made the
2026-10-28 "board without its apps" case diagnosable in minutes (see [Lessons learned](Lessons-Learned)).

### Board families

A board's family comes from the boot ROM it reports (`chip` in its record; a record without one is a Pi 5): `pi5`
for the BCM2712 (Raspberry Pi 5, CM5, Pi 500), `cm4` for the BCM2711 of a Compute Module 4.
[`otp_server/boards.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/boards.py) holds
everything that depends on it: the second stage's name, the EEPROM size, whether the second stage is counter-signed,
`set_reboot_order`, the image's device layer, kernel layer and device class, the `boot.img` board, the gadget
targets that boot it, the accepted board types, the operator's texts. Every other part reads these from its
`Family`, never from a chip name written into the code. A board is served only its family's files, and a board of no
supported family or model is refused at every stage. Details on [Compute Module 4](Compute-Module-4).

## The page

Plain ES2020 modules on `window.OTP`, no bundler, no dependencies.

| File | Role |
| --- | --- |
| [`js/flow.js`](https://github.com/zarcsis/OTP_Provisioner/blob/master/js/flow.js) | `Flow`, the state machine of a run: scenario → stage manifests → confirmation of irreversible steps (the operator types the serial) → stage runs → result POST → the server's verdict decides whether the board advances. |
| [`js/rpiboot.js`](https://github.com/zarcsis/OTP_Provisioner/blob/master/js/rpiboot.js) | The rpiboot protocol (a port of usbboot's `main.c`): send the second stage to the ROM, wait for the re-enumeration, serve files to the second stage until `Done`. |
| [`js/fastboot.js`](https://github.com/zarcsis/OTP_Provisioner/blob/master/js/fastboot.js) | A WebUSB fastboot host: device key export, IDP flashing, `oem cryptcheck`, `shutdown`. |
| `js/bootdir.js`, `tar.js`, `duid.js` | usbboot's `check_file()` over a stage manifest, file lookup inside `bootfiles.bin`, the C40 decoder of the board's `FACTORY_UUID`. |
| `js/server.js`, `js/app.js` | The API client and the UI. |

The page holds no secrets and makes no decisions: it reports what the board said, and the server answers with a
verdict. That split is what lets the page run on a machine nobody trusts.

## Storage: one spreadsheet per operator

Each Google account works in its own spreadsheet "OTP_Provisioner" in its own Drive (OAuth scope `drive.file`:
the station sees only files it created).

* **`settings`** — `key | value | description`. Re-read at most every 15 s, so changes need no restart. A value
  that does not validate keeps the previous settings and is shown on the page.
* **`modules`** — the board registry. Row 1 is the header (the record fields in order), one row per board;
  structured fields are JSON. The field list
  ([`storage/base.py`](https://github.com/zarcsis/OTP_Provisioner/blob/master/otp_server/storage/base.py) `FIELDS`)
  is append-only, so an older sheet's header is always a prefix of the new one.

The Sheets quota (60 requests per minute per user) shapes the store: records are cached, a write re-reads the
row's serial before overwriting it (rows may be sorted or deleted by hand), every request has 10 s / 60 s
timeouts, failures retry every 10 s, and the server starts without Google (503 on module endpoints).

Google Sheets as the only storage is the owner's decision (see [Design decisions](Design-Decisions)). For a demo
station it means no database to run, an operator who can see and fix any record by hand, and stations that pick
up the same registry when the same account signs in. It is also the first thing to replace in production (see
[Porting notes](Porting-Notes)).

## Docker builds

| Image | From | Builds |
| --- | --- | --- |
| `otp-tools` | [`docker/tools.Dockerfile`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/tools.Dockerfile) | everything that signs or packs: stage 1 EEPROM, stage 2 signatures, the per-board boot partition, the LUKS container, custom image preparation |
| `otp-gadget-builder` | [`docker/gadget.Dockerfile`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/gadget.Dockerfile) (arm64) | the pi-gen-micro fastboot ramdisk with the station's `rpi-fastbootd` and the `otp-keyexport` helper, one for both families |
| `otp-image-builder` | [`image/docker/`](https://github.com/zarcsis/OTP_Provisioner/tree/master/image/docker) | the OS image with rpi-image-gen, in two variants (`clear`, `crypt`) per board family (`cm4-clear`, `cm4-crypt` for the CM4) |
| `otp-app-builder` | [`docker/apps.Dockerfile`](https://github.com/zarcsis/OTP_Provisioner/blob/master/docker/apps.Dockerfile) | an app's root file system, installed in a throwaway arm64 VM |

Why Docker: rpi-image-gen and pi-gen-micro need Linux (mount and user namespaces, arm64 emulation); the station
runs on Windows too. Docker also pins the toolchain, so the same inputs give the same files on any station.

Builds take time: the first gadget build compiles `rpi-fastbootd` (about 7 minutes), each image variant takes
about 12–17 minutes, an app's preparation a few minutes, a board's LUKS container about 1.5 minutes.

## The work directory

Artifacts never live in the repository: `%LOCALAPPDATA%\OTP_Provisioner` on Windows,
`$XDG_DATA_HOME/otp-provisioner` elsewhere (`--work`, `OTP_WORK_DIR`).

```
google/                 the OAuth token, which spreadsheet belongs to which account
artifacts/stage1/       shared unsigned stage-1 files
artifacts/gadget/       the gadget, <key>[-r<N>]
artifacts/image/        the OS image sets (<name>-<label>-<version>-<digest>), current-<label>.json, cfg/ per build job
                        (label: clear, crypt for the Pi 5; cm4-clear, cm4-crypt for the CM4)
artifacts/image-json/   a custom set's image.json with another family's device class (a CM4's)
artifacts/custom/       uploaded custom images and their prepared sets
artifacts/packages/     uploaded .debs, prepared app root file systems, the installer VM kit
modules/<serial>/       per-board files: signed stage 1/2 (secure), the boot partition, the LUKS container
jobs/<id>.log           every build log
tmp/                    short-lived key directories (deleted after use, swept at start), heavy.lock
```

## One stage, end to end

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Pg as Page
    participant Sv as Server
    participant Bd as Board
    Op->>Pg: Provision
    Pg->>Sv: GET /api/modules/{serial}/stage/n
    Sv-->>Pg: manifest (files, sizes, sha256), or 409 while it is being built
    Pg->>Op: irreversible step? type the serial
    loop every file the board asks for
        Bd->>Pg: rpiboot file request / fastboot step
        Pg->>Sv: GET …/stage/n/files/{name}
        Sv-->>Pg: the pinned bytes
        Pg->>Bd: bulk transfer
    end
    Bd-->>Pg: metadata / responses
    Pg->>Sv: POST …/stage/n/result
    Sv-->>Pg: verdict (advance or not, and why)
```

## Trust boundaries in one paragraph

The server is trusted; the page is not (in the future it will be someone else's machine). The page receives only
what the board must have, and in the secure scenario only ciphertext plus signed boot files; it never receives a
passphrase or a private key. The one exception is the board's own OTP device key, which passes through the page
once on its way to the server during the first secure stage 3. That is the accepted weak point of the demo. The
details are on [Security model](Security-Model).
