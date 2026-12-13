**Latest release:** [RevCore Desktop 1.0.2 Beta (Windows x64 · Unsigned)](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.0.2-beta) (`71,289,232` B, SHA-256 `48d8305fdb71667667f06c617b8a097d64e726e863d692c12d77e83723d3c19e`). The CLI build-only Developer Preview 0.2 remains available separately in the [local build guide](INSTALLATION.md).

# RevCore Desktop 1.0.2 Beta

RevCore for Windows x64 checks your OnePlus 11R India (`CPH2487` / `OP5961L1`), copies personal files with SHA-256 verification, reconstructs Project Revival Standard 1.0 locally from official `.1302` + `.201` ZIPs, and executes either the **qualified 4-partition same-version repair** or the **experimental clean-install workflow** (physically unqualified — back up everything first). Bootloader unlocking, automatic recovery writes, full-ROM dirty updates, and native OTA remain disabled/unqualified.

## Connect

1. Extract the entire ZIP to a local folder. Keep RevCore.exe beside _internal. Windows Python is included.
2. Install Google's Android SDK Platform Tools from https://developer.android.com/tools/releases/platform-tools and add its folder to PATH. Restart RevCore after changing PATH.
3. With a data cable, connect one phone. Open Device → Connection guide. Accept the debugging prompt only on your own computer. You can revoke authorization on the phone later.
4. Check the model and software details. Tools shows the active slot, encryption and snapshot reading. An unknown reading never authorizes installation.

## Protect your data

In Backup & Restore select personal folders, choose a private drive with free space and review the copy. Each run uses a new folder. Copies are ordinary, unencrypted PC files. Compare the verified count and failed items, then check verified-files.json and open samples. Missing, inaccessible or unverified files may remain in the destination. Only files in the manifest passed verification.

Sync contacts, messages and chat backups independently. Test your authenticator on a second device and follow each app’s recovery instructions. Never share login or recovery secrets. To restore files use USB File Transfer, copy into a new folder and skip duplicates. This preview cannot export private Android app storage.

## Software

Install & Update checks the official GitHub release list. No signed ROM feed or prepared release is currently available. A missing list differs from a network failure. You can turn off automatic checks or clear saved metadata in Settings. Downloads require confirmation. Never import unofficial packages.

Local building requires both original India full ZIPs for OxygenOS .1302 (11R) and ColorOS .201 (15), Windows NTFS with 22.4 GB free plus 10 GB Linux scratch, and approximately 17.52 GB for the inputs. Install WSL 2 with an x86-64 Debian-compatible distribution, Python 3 and dpkg-deb. See _internal/engine/standard-v1.json for exact identities and _internal/engine/DEPENDENCIES.md for source credits. Set a dedicated workspace. Choose Build from official firmware, select each ZIP separately and start only after both have been recognized. Missing pinned tools download when requested. Keep the PC awake. Reopen the same folder after interruption and recheck the inputs. A verified local build leaves the phone unchanged.

## Limitations and support

The staged phone test reported widespread first-boot app crashes that cleared after restart. The cause remains unresolved. Clean install, recovery, cellular service, protected TV playback and a complete data-preserving upgrade have not been qualified. Do not relock a modified phone. Backups cannot guarantee recovery of encrypted data.

Under Tools, review events and export a support ZIP. Check the contents before sharing. No support log is submitted automatically. Project information and issue tracker at https://github.com/ProjectRevivalOS/Revival-11R. Runtime notices are in Settings → Licenses and _internal/THIRD_PARTY_NOTICES.txt.


## Inside the Windows preview

These captures come from the extracted Windows application. Device details are from a connected development handset. The connection guide shows the app running without Android tools on PATH.

![RevCore device page](screenshots/desktop-device.png)

[Light theme](screenshots/desktop-alternate.png) · [Connection guide](screenshots/desktop-guide.png) · [Software](screenshots/desktop-install.png) · [Backup](screenshots/desktop-backup.png) · [Tools](screenshots/desktop-tools.png)
