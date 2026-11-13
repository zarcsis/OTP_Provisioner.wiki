# Testing and verification

Three automated suites cover the station without hardware. Real boards have been the final arbiter every time:
several bugs on [Lessons learned](Lessons-Learned) were invisible to every mock. This page lists what each level
checks, how to run it, and what has been verified on hardware.

## Step by step

From cheap to expensive. Steps 1–2 need no Docker, no Google and no board.

**0. Once:**

```powershell
git submodule update --init --recursive
uv sync
$env:PATH = "C:\Program Files\Git\usr\bin;$env:PATH"   # Windows: Git's sh/bash, not WSL's
```

On Windows, some tests run shell code with the `sh` and `bash` found on `PATH`. Without Git's `usr\bin` first, the
`sh` tests are skipped and `bash` is WSL's launcher (`C:\Windows\System32\bash.exe`), which gets neither the
environment nor the `C:/` paths and fails the kernel command line test. `C:\Program Files\Git\bin` is not the same:
its `sh.exe` puts Git's tools before the tests' stubs.

**1. Server tests** (about 1.5 minutes, about 1255 tests):

```
uv run --group dev python -B -m pytest -q
```

Expected on Windows: `1252 passed, 3 skipped` (2026-11-09; two POSIX-permission cases and the Docker smoke test).
`$env:OTP_DOCKER_TESTS = "1"` adds the smoke test against the real Docker engine.

**2. Page self-test** (about 640 checks): the page in headless Chrome against a fake API and the mock board (a Pi 5
and a CM4).

```
uv run python -B tests/web/run_selftest.py        # -v prints every check
```

**3. Builds** (needed for step 4; Docker and the Google login needed):

```
uv run python -B -m otp_server build tools
uv run python -B -m otp_server build gadget       # first time ~7 min more (compiles rpi-fastbootd)
uv run python -B -m otp_server build image        # both variants per family in builds.image.families, 12–17 min each
```

**4. End to end** (about 240 checks): a real server on the real artifacts, the page in headless Chrome, a mock
Pi 5, both scenarios; scenarios C and D do the same on a mock CM4.

```
uv run python -B tests/web/run_e2e.py             # --scenario A (open) | B (secure) | C, D (CM4) | both | cm4 | all,
                                                  # --recovery-passphrase, --keep
```

C and D run when the station builds the `cm4` family (`builds.image.families`); `all` (the default) skips them
otherwise, with a note. The runner's server has only the default settings plus the station's `image.name`: when the
station image carries packages or apps, pass the sheet's values with `--set` (`--set 'image.packages=["<id>"]'
--set 'image.apps=["<line>"]'`), or every image set is "rebuild needed" for it and the run waits in vain.
On 2026-11-09 all four ran on the real artifacts: 514 checks, 0 failed (A 118, B 140, C 118, D 138).

It starts its own server (no Google, in-memory registry) but **reuses the default work directory**, so it needs the
builds from step 3 (it waits up to 40 minutes for a live server to finish them, and never builds itself). Sharing the
work directory with a running station makes one check ("Google login files untouched") fail when the live server
rewrites `google/spreadsheet.json` meanwhile; stop the station during e2e.

**5. Hardware**, below.

## What the suites contain

| Suite | Covers |
| --- | --- |
| `tests/test_*.py` (pytest) | config and settings, the Google account (against a fake), secrets and `luks_key`, storage, modules and verdicts, jobs, the Docker runner, every artifact builder against a fake Docker runner that writes plausible outputs, stage 1 plans, the image config and the kernel command line fragments (through rpi-image-gen's own assembler), first-boot files, image.json and sparse images, custom images, packages and `sanitize`, the LUKS encryption (dm-crypt test vector), the key export script, the API, the CLI; the Compute Module 4 cases in `tests/test_cm4.py` |
| `tests/web/run_selftest.py` | the page's modules (`rpiboot.js`, `fastboot.js`, `flow.js`, `bootdir.js`, `tar.js`, `duid.js`, the UI) against a fake API and `tests/web/mocks.js` |
| `tests/web/run_e2e.py` | the whole flow, both scenarios, through the real server and real artifacts (C and D: on a mock CM4) |
| `docker/fastbootd/station-test.sh` | at gadget build time: the compiled `rpi-fastbootd` dispatcher, 54 checks (see [Fastboot gadget](Fastboot-Gadget)) |

**The mock Pi 5** (`tests/web/mocks.js`) has a boot ROM (that can refuse a second stage the way a real BCM2712 does),
a second-stage file server, and the station's fastbootd with its allowlist and the key export helper.
`MockBoard({chip: 'BCM2711'})` makes it a CM4 (`0a5c:2711`, `bootcode4.bin`, a CM4's `USER_BOARDREV`).
`tests/conftest.py` builds the Pi 5 image pair only unless a test asks for more. **When a new behaviour is added, the
mock gets it too**, together with the pytest fake (`tests/test_artifacts.py` handlers `h_*`), the README section and
the e2e expectations.

Cross-checks that keep two sides honest:

* the gadget's allowlist (`otp-station.patch`) against what `js/fastboot.js` sends
  (`test_fastbootd_patch_allows_what_the_page_sends`);
* `otp-growroot` byte-equal in `docker/scripts/custom-crypt/` and inlined in `image/layer/otp-rpios-setup.yaml`;
  `otp-aes` and `otp-growpart` (script and hook) byte-equal in `custom-crypt/` and the layer's initramfs-tools files
  (which git must keep executable);
* the keyscript `otp-hwkey` gives the same bytes as `hwkey` + `luks_key()`;
* `luks_encrypt.py` against a dm-crypt test vector;
* `image/example.yaml` and `image/example-cm4.yaml` against the configs the server generates for the default
  settings;
* every device and kernel layer a family names exists in `image/layer` or rpi-image-gen.

## Verified on hardware

| What | Board | Date |
| --- | --- | --- |
| Open scenario end to end, first boot with Wi-Fi, SSH and account | `ebbdf4fd` | 2026-10-06 |
| Secure scenario end to end: signed EEPROM, locked OTP, exported device key, station-built encrypted root, `oem cryptcheck` → keyslot 0, power-off | `ebbdf4fd` | 2026-10-06 |
| The OTP-lock assumption logic (stage 1 report lost after OTP was burnt) | `ebbdf4fd` | 2026-10-06 |
| Imager file of a custom secure image (bookworm), `lock_device_private_key=1`, keyscript unlock | `ebbdf4fd` | 2026-10-12 |
| Open scenario on the updated stack (usbboot 2026-10-23, pi-gen-micro main + `rpi-fastbootd` `adf29cb`, rpi-image-gen v2.9.0) | `2a03e58f` | 2026-10-28 |
| Sandboxed apps: the demo detector in its container, provider at 25 detections / 5 s with 0.0 px error, probe 23 PASS / 2 INFO / 0 FAIL, AppArmor enforce, cgroup limits | `2a03e58f` | 2026-10-28 |

**Not yet on hardware:** the secure scenario on the updated stack (covered by the suites and the e2e runner); stage 3
(fastboot) from a custom image and the open custom set (verified with Docker and the suites); the negative tests
suggested on [Secure boot](Secure-Boot) and [Disk encryption](Disk-Encryption) (a modified `boot.img`, a cloned card);
**the secure scenario on a Compute Module 4** (below).

### Compute Module 4 (2026-11-09)

Written and checked without a module:

* pytest `1252 passed, 3 skipped`, with the CM4 cases in `tests/test_cm4.py`;
* the page self-test, 642 checks, including a mock CM4 through all three stages and a second stage that starts slowly
  and must not be taken for a refusal;
* the real `stage1.sh` in Docker through the station's code, six runs (CM4 and Pi 5; unsigned, secure with
  `program_pubkey`, locked to our key), with the script's self-checks: `bootconf.sig` verifies, the embedded
  `pubkey.bin` hashes to the expected key hash; for the CM4 a 512 KiB EEPROM from `firmware-2711` and a `bootcode4.bin`
  equal to the plain `recovery.bin`;
* the gadget built with the targets `pi5-family,cm4` and all four images built with rpi-image-gen v2.9.0; the CM4
  sets inspected (device class `cm4`, 4 KiB-block ext4, the v8 kernel only, its config with AppArmor, memcg and user
  namespaces, `aes-xts-plain64`, an initramfs with `dm-crypt`, `aes-neon-bs` and the `hwkey` keyscript);
* the real `boot-slot.sh` on them for a CM4 and a Pi 5, open and secure (a CM4's signed `boot.img` with
  `kernel8.img`, `initramfs8`, `start4.elf` and the key lock);
* the e2e runner, scenarios A-D on the real artifacts: 514 checks, 0 failed.

**On hardware, 2026-11-10/11:** phases 1 and 2 of the [Compute Module 4 test plan](Compute-Module-4-Test-Plan)
passed on `8726622b` (CM4 Rev 1.1, 1 GB, 8 GB eMMC), with the station on macOS: the open scenario, the first boot, the
sandboxed apps (probe `23 PASS, 2 INFO, 0 FAIL`, 24-25 detections per 5 s). Confirmed: the BCM2711 ROM's 8-hex USB
serial, the WebUSB timings, `getvar:public-key` from the gadget's cut-down `start4cd.elf`, `erase` in about 3 s. The
run's findings are answered on the test plan page; the fixes (the constant-time AES in the initramfs, the device key's
origin, optional Arm Trusted Firmware, macOS as a host, the libcamera package fix) are on `master` at `04e4fba`:
pytest 1282 passed, 3 skipped, the page self-test 657 checks, the e2e runner 514 checks.

**On hardware, 2026-11-11/12:** phases 2b-5 on the same module at `04e4fba`: the secure scenario (signed EEPROM,
`program_pubkey`, the key export and `cryptcheck` through the cut-down `start4cd.elf`, an unattended boot unlocking
the root through the firmware HMAC, `privkey` refused, the root on `xts-aes-neonbs`), every required failure path,
and a new Pi 5 (`d49c6c2e`) as the open regression run. The fixes of that run (Arm Trusted Firmware's device tree,
the encrypted root's growth in the initramfs, the reload banner, the stage-3 disconnect text, `{family}` in the host
name) are on `master` at `101be1f` (with the `otp-growroot` fix found on a locked Pi 5): pytest 1292 passed, 3 skipped, the page self-test 665 checks, the e2e runner
514 checks.

**On hardware, 2026-11-12, the locked Pi 5 `ebbdf4fd` at `101be1f`:** stages 2-3 (the locked path), then the board's
Imager file written to the same SD card. Stages 2-3: `otp-growroot` grew the file system to the 14.3G mapping
("done: 14G root file system"). Imager file: `otp-growpart` grew partition 2 from 12730368 to 30007296 sectors in the
initramfs before cryptroot, the LUKS2 mapping opened at the partition's size, `otp-growroot` grew the file system,
the HMAC locked after the unlock (`0x901`), cloud-init done, no failed units, no `crypt_resize` warning.

**On hardware, 2026-11-12, the locked CM4 `8726622b` at `4a967ba` (the tester's third report):** stages 2-3 with and
without Arm Trusted Firmware. Through TF-A: an unattended boot (`PSCIv1.1`, `spectre_v2` "Mitigation: … BHB",
`spec_store_bypass` "Not affected", `device_tree_address=0x4000000` in effect), two reboots, `poweroff` holding. Both
ways: `otp-growroot` done (the file system filling the mapping, the mapping the partition), `HMAC_LOCKED`, the sandbox
probe 23/2/0. Off the board: a loop-disk test of `otp-growpart` (38/38, MBR and GPT, the real `sfdisk`, `partx`,
`cryptsetup`) and an inspection of the six image sets (33/33). Its review note F11 is fixed; with Arm Trusted Firmware
on by default and `provisioning.arb`, `master` at `dc5cb9e`: pytest 1305 passed, 3 skipped, the page self-test 670
checks.

Not confirmed on hardware: `program_arb=1` (`provisioning.arb`, a CM4 only).

Keep a **sacrificial board** for hardware tests: `program_pubkey`, the device key and `program_jtag_lock` are forever.

## Checks per feature

* Boot chain: [Secure boot → How to check it](Secure-Boot#how-to-check-it)
* Encrypted root: [Disk encryption → How to check it](Disk-Encryption#how-to-check-it)
* Gadget restrictions: [Fastboot gadget → How to check it](Fastboot-Gadget#how-to-check-it)
* First boot and the image: [OS image → How to check it](OS-Image#how-to-check-it)
* Custom images, Imager file: [Custom images and the Imager file → How to check it](Custom-Images-and-Imager-File#how-to-check-it)
* Containers and isolation: [Sandboxed apps → How to check it](Sandboxed-Apps#how-to-check-it)
* A Compute Module 4: [Compute Module 4 → How to check a CM4 on hardware](Compute-Module-4#how-to-check-a-cm4-on-hardware)

## Diagnosing

* **A USB transfer misbehaves:** close the page and run the official `rpiboot.exe -v -d <stage dir> -j <dir>` against
  the same files. It tells the board from the client.
* **A build failed:** the job log in `<work>/jobs/<id>.log` (linked on the page); `uv run -m otp_server build <target>
  --force` streams the whole log to the terminal.
* **A board does not have what the image should have:** compare the generated `otp-image.yaml` in the build log, the
  set name (`<work>/artifacts/image/current-<label>.json`: `clear` / `crypt`, or `cm4-clear` / `cm4-crypt`), and the
  settings in the sheet.
* **A first boot did not configure the board:** dump the board's `boot.vfat.sparse` from
  `<work>/modules/<serial>/stage3/` and run cloud-init in an overlay chroot of the built root file system.
* **A secure board stops at `(initramfs)`:** unlock by hand in that shell (see
  [Custom images and the Imager file](Custom-Images-and-Imager-File#how-to-check-it)).
* **Times look wrong right after boot:** a Pi 5 without an RTC battery (see [OS image](OS-Image)).
