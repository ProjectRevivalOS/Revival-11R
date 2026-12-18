## RevCore Desktop 1.0.3 Developer Preview

**Windows x64 · unsigned · build only**

RevCore Desktop builds Project Revival Standard 1.0 locally from the two supported official India ZIPs you supply. No complete proprietary ROM is hosted. Desktop is the primary distribution tool. Installation, dirty updates, repair, bootloader changes and native OTA are disabled.

The .201 pack binds both firmware identities, the recipes, project APKs and all 24 output hashes. An isolated run of the same engine reproduced 24/24 images. This preview adds disconnected builds, firmware references and stricter startup checks. Use a fresh folder. Avoid older experimental installation builds.

- Package `RevCore-Desktop-1.0.3-Preview-win64.zip` (41,351,463 bytes)
- SHA-256 `15e7691bd563cd894d32d31d669e17f756fd617209fe754a4eec18d193809a62`
- [Downloads and checksums](https://github.com/ProjectRevivalOS/Revival-11R/releases) · [Setup and limitations](https://github.com/ProjectRevivalOS/Revival-11R/blob/main/DESKTOP.md)

Requires Windows x64, the Microsoft x64 Visual C++ runtime, WSL 2 with compatible x86-64 Linux, Python 3 and dpkg-deb in Linux. The first run fetches missing pinned tools. Platform Tools are needed for phone checks. A fresh Windows installation remains untested.

Staged phone testing covered two individual replacements and a limited same-version repair. Initial app crashes cleared after reboot on the test device. The cause is open. Two display-related overlay APKs have identical contents but different SELinux labels from the development reference. The reconstructed feature XML also omits a smart-refresh declaration. A 60 → 120 → 60 Hz transition was observed. Overlay access still needs focused runtime verification. Clean installation, complete recovery, cellular operation, protected TV playback and .301 upgrades remain unqualified.

RevCore for Windows x64 checks your OnePlus 11R India (CPH2487 / OP5961L1), helps copy personal files and builds Project Revival Standard 1.0 locally. The desktop preview is unsigned. Public installation, bootloader changes, automatic recovery and OTA installation are disabled.

## Build on your PC

Extract the complete ZIP to an empty local folder and run RevCore.exe beside _internal. You can leave the phone disconnected. Choose Build & Install, then drop one full firmware file at a time. Check the recognized versions and select Verify and build locally. Keep both ZIPs until the build finishes.

Build & Install checks the official GitHub release list. No prepared ROM is currently available. A missing list differs from a network failure. You can turn off automatic checks or clear saved metadata in Settings. No ROM downloads are offered. Never import unofficial packages.

Local building requires both original India full ZIPs for OxygenOS .1302 (11R) and ColorOS .201 (15), Windows NTFS with 22.4 GB free plus 10 GB Linux scratch, and approximately 17.52 GB for the inputs. Install WSL 2 with an x86-64 Debian-compatible distribution, Python 3 and dpkg-deb. See _internal/engine/standard-v1.json for exact identities and _internal/engine/DEPENDENCIES.md for source credits. Set a dedicated workspace. Open Build & Install, select each ZIP separately and start only after both have been recognized. Missing pinned tools download when requested. Keep the PC awake. Reopen the same folder after interruption and recheck the inputs. A verified local build leaves the phone unchanged.

Check the [exact supported inputs](SUPPORTED_FIRMWARE.md). Forget firmware references in Settings to remove saved paths without touching the originals.

## Optional device checks

1. Windows Python is included. Windows 10 or 11 x64 and Microsoft's current x64 Visual C++ Redistributable are required. If a runtime DLL is missing, install the official package from https://aka.ms/vs/17/release/vc_redist.x64.exe and reopen RevCore.
2. Install Google's Android SDK Platform Tools from https://developer.android.com/tools/releases/platform-tools and add its folder to PATH. Restart RevCore after changing PATH.
3. With a data cable, connect one phone. Open Device → Connection guide. Accept the debugging prompt only on your own computer. You can revoke authorization on the phone later.
4. Check the model and software details. Tools shows the active slot, encryption and snapshot reading. An unknown reading never authorizes installation.

## Protect your data

In Backup & Restore select personal folders, choose a private drive with free space and review the copy. Each run uses a new folder. Copies are ordinary, unencrypted PC files. Compare the verified count and failed items, then check verified-files.json and open samples. Missing, inaccessible or unverified files may remain in the destination. Only files in the manifest passed verification.

Sync contacts, messages and chat backups independently. Test your authenticator on a second device and follow each app’s recovery instructions. Never share login or recovery secrets. To restore files use USB File Transfer, copy into a new folder and skip duplicates. This preview cannot export private Android app storage.

## Offline use

The embedded pack works without the registry if all dependencies are available. Signed registry sequence and pending withdrawal flags are local. Offline operation cannot discover new withdrawals. Deleting application data loses those records. Use the current release and review [known issues](KNOWN_ISSUES.md).
