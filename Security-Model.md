# Security model

This page collects who is trusted with what, what each party can see, and the weak points that are accepted
because this is a demo station. The mechanisms themselves are on [Secure boot](Secure-Boot),
[Disk encryption](Disk-Encryption), [Fastboot gadget](Fastboot-Gadget) and [Sandboxed apps](Sandboxed-Apps); what is
weaker on a Compute Module 4 is on [Compute Module 4](Compute-Module-4).

## Parties and trust

| Party | Trusted? | Holds | Why |
| --- | --- | --- | --- |
| **Server** (station) | yes | every board's RSA key, device secret, exported OTP device key; builds everything | it is the only place secrets are generated and used |
| **Google spreadsheet** | yes, unprotected | the same secrets, in the clear | demo decision; production must encrypt at rest and control access |
| **Page / client machine** | **no** | nothing secret, except the OTP device key once in transit | in the future the client is someone else's machine |
| **Operator** | partly | drives the page, confirms irreversible steps | an operator mistake must not burn the wrong board |
| **The board's OS** | no, for the device key | can ask the firmware for HMACs, cannot read the key | `lock_device_private_key=1` (on a CM4 applied by the signed `start4.elf`) |
| **System packages** | yes | run as root on the board | the operator vouches for them |
| **Apps** | no | their own sandbox | containers, AppArmor, filtered D-Bus |
| **Whoever holds the SD card** | no | ciphertext root, plain boot partition | secure scenario |

## What the page may see

The page receives only what the board must have:

* in the secure scenario: **ciphertext** (the root container), **signed boot files** (EEPROM, gadget, boot partition)
  and the **first-boot files**;
* in the open scenario: the plain image (the open scenario will not exist in the future);
* never a passphrase, a private key, or a plain secure root;
* **once**: the board's own OTP device key, on its way from the gadget to the server during the first secure stage 3.
  That is the **accepted weak point** of the demo.

The same rule binds the Raspberry Pi Imager file: it carries what stage 3 carries and nothing more.

Logs never contain key material, passphrases or tokens: the Docker runner masks environment variables whose names
match `KEY`, `PASS`, `SECRET`, `TOKEN`, `PRIVATE`, and the page redacts passphrases in command echoes. Private keys are
written to a temporary directory only for the duration of one signing container and deleted afterwards (leftovers are
swept at start).

## The server's own perimeter

* It listens on `127.0.0.1` by default. WebUSB needs a secure context, and `http://127.0.0.1` is one. Anyone who can
  reach the port can fetch per-board signed files, so the server warns when bound elsewhere. There is no authentication
  besides the station's Google login.
* **Host and Origin checks** against DNS rebinding and cross-site requests: a `Host` other than loopback (or the listen
  address) gets 403; a non-GET request whose `Origin` (or `Referer`) names another host is refused.
* Google OAuth with the scope `drive.file`: the station sees only the files it created.

Moving the server to another machine means TLS and real authentication (see [Porting notes](Porting-Notes)).

## Irreversible operations and the operator

`program_pubkey`, `program_jtag_lock` and the device key generation are one-way; `erase` destroys the card's data.
Before each, the page lists what will happen and asks the operator to **type the board's serial**
(`provisioning.confirm_irreversible`). The server checks the key hash before anything is burnt, and refuses a board
locked to a key it does not hold. Verdicts are the server's: the page reports, the server decides whether a board
advances, and a secure stage 3 is accepted only with the exported key and `cryptcheck` → keyslot 0.

## Accepted weak points (demo)

| Weak point | Consequence | What production needs |
| --- | --- | --- |
| Secrets in the spreadsheet in the clear | whoever opens the sheet can sign for and decrypt every board | encryption at rest, access control, an audit of `events`, a backup of `rsa_private_pem` before stage 1 |
| The OTP device key passes through the page once | whoever controls that page and later sees the CID can derive the LUKS key | an export path without a client in between |
| First-boot files on the plain boot partition | the account's password hash and the Wi-Fi PMK are readable from the card | per-board credentials, or none on the card |
| Gadgets signed with the stock `rpi-fastbootd` before the restricted build | still valid for those boards (signatures cannot be withdrawn) | rebuild before boards go out; keep per-board stage-2 files on the station |
| The open scenario | no secure boot, no encryption | it will be dropped |
| No authentication besides Google on the station | anyone who can reach the port can fetch signed files | TLS, authentication, the server elsewhere |
| CM4: the boot ROM runs any Raspberry Pi-signed second stage | with physical access and RPIBOOT a locked module's EEPROM can be reflashed: a denial of service, or a downgrade to an older Raspberry Pi-signed bootloader with the board's own signed config | EEPROM write protection (`EEPROM_nWP` low + `eeprom_write_protect=1`), nRPIBOOT not reachable, `provisioning.arb` (`program_arb=1`) after hardware tests ([Compute Module 4](Compute-Module-4)) |
| CM4: the key lock and `rpi-fw-crypto` live in `start4*.elf`, taken unpinned from Raspberry Pi's apt repository at build time | old firmware would ignore the lock (the station refuses it); a firmware regression rebuilds nothing; firmware fixes need stage 3 again | pin and record the firmware version |
| CM4: no AES instructions | left to itself the kernel uses the table-based `aes-arm64` (not constant-time); the station's initramfs loads the bit-sliced `aes_neon_bs`, so dm-crypt runs constant-time `xts-aes-neonbs`: slower than a Pi 5, costs CPU | measure for the workload |
| CM4: no EL3 firmware in the Raspberry Pi armstub | without Arm Trusted Firmware the kernel reports Spectre v2 and speculative store bypass Vulnerable: a weaker boundary for untrusted apps | Arm Trusted Firmware as the armstub (`builds.image.cm4_tfa`), on by default since it booted the secure image on a module |
| A device key that was in OTP before the station exported it | whoever generated it may hold a copy, and the root encrypted with it is only as secret as that copy | the record says so (`device_key_origin: existing`, a warning on the page); do not ship such a board |

## What a board resists (secure scenario)

| Attack | Stopped by |
| --- | --- |
| Booting other code (a different card, a modified `boot.img`, an unsigned EEPROM) | secure boot: OTP key hash, counter-signed second stage (Pi 5), signed EEPROM, `boot.sig` |
| Reflashing the EEPROM over rpiboot | Pi 5: only a recovery counter-signed by the station runs. **CM4: not stopped** (any Raspberry Pi-signed recovery runs): the module can be made unbootable, or downgraded to an older bootloader with its own signed config; see [Compute Module 4](Compute-Module-4) |
| Reading the root from the card | LUKS2, key only from the board's firmware HMAC |
| Cloning the card to another card | the key includes the card's CID |
| Moving the card to another board | the key includes the board's OTP key; the other board refuses the boot files |
| Extracting the OTP key from the running OS | `lock_device_private_key=1` in the signed `config.txt` (a CM4's `start4*.elf` must know it: checked when the slot is signed) |
| Using the provisioning gadget to read the board back | the restricted `rpi-fastbootd`: no `cryptopen`, `mount`, arbitrary `upload-file`, `getvar:private-key`, TCP |
| Re-exporting the key with a later gadget | the board's own gadget carries `otp_keyexport=off` inside its signature |
| An app reaching the network, the hardware, the firmware, the host or another app | the sandbox (see [Sandboxed apps](Sandboxed-Apps)) |
| VideoCore JTAG | `program_jtag_lock=1`, if enabled (off by default; recommended for a product on both families) |

Root on a running secure board can still ask the firmware for HMACs while it runs (that is how the root is unlocked),
and the root file system is open on a running board anyway. What it cannot do is take the device key away.
