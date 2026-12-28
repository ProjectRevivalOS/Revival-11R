# Installation Guide — RevCore Desktop 1.1.1 (`.301-r5`)

> **Notes (2026-12-28):** `.301-r5` resolves the osense/swap thrashing bug and strips leftover `SM8850`/wireless/eSIM flags. One tester previously reported multi-app crashes on `.301-r2` (investigation remains open pending tester logs / 8 GB RAM testing). Review [KNOWN_ISSUES.md](KNOWN_ISSUES.md) before installing, especially the **64-bit-only app** limitation, and use [SUPPORT.md](SUPPORT.md) to capture crash logs if you encounter issues.

Use **[RevCore Desktop 1.1.1](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.1.1)** on 64-bit Windows 10/11 (no WSL 2, Python, or manual Java required). Check [supported firmware](SUPPORTED_FIRMWARE.md) for the single required OnePlus 15 India `.301` ZIP; RevCore automatically downloads and caches the required `~1.89 GB` of verified OnePlus 11R `.1302` hardware blocks once.

- **Clean install:** Erases userdata and metadata (`fastboot -w`). Back up all personal data first. Fresh `-w` clean install on `.301-r5` has not yet been separately re-tested (clean install was physically verified on `.301`).
- **Dirty update:** Enabled **only** for qualified `.301` (`CPH2487_REVCORE_17.0.2.301_STD`) → `.301-r5` on Slot B (`system_ext_b` & `my_product_b`, shrinking `my_product_b`, userdata preserved).
- **After first boot:** Complete SetupWizard, update Google Play Services & Android System WebView, reboot once, and avoid restoring **32-bit-only APKs** (unsupported on `.301`).
- **Safety:** Never relock the bootloader, never switch slots blindly, and keep independent backups. See [RECOVERY.md](RECOVERY.md).

---

## Legacy Archive: RevCore Installer Developer Preview 0.2 (`.201`, Build-Only)

**Legacy build-only preview (superseded by RevCore Desktop 1.1.0).** Public flashing is disabled in 0.2. There is no firmware archive to download from Project Revival.

Start with [RevCore Desktop 1.1.0](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.1.0) and check [supported firmware](SUPPORTED_FIRMWARE.md). The following legacy 0.2 instructions use a separate Windows + WSL 2 setup.

## Before you start

Use 64-bit Windows 10 or 11, [Python 3.12 or later](https://www.python.org/downloads/windows/) with Tcl/Tk and Python on PATH, and an existing [WSL 2 installation](https://learn.microsoft.com/windows/wsl/install) with a compatible Debian-based x86-64 distribution. Leave 22 GB free on a local NTFS volume plus 10 GB for Linux scratch and 17.52 GB for the two input ZIPs. If WSL shares the volume, add its scratch allowance to the Windows requirement.

## Required official firmware

Both inputs are source-independent OnePlus India OTA archives with product, build, payload metadata, full ZIP length and SHA-256 pinned in `standard-v1.json`. They carry the OEM partial-update manifest flag. None of the selected partitions requires a source-build image.

| Input | Version | Verified local acquisition filename | Bytes | SHA-256 |
|---|---|---|---:|---|
| OnePlus 11R India / OP5961L1 | CPH2487_16.0.5.1302(EX01), OxygenOS 16 | `74a3520791264cfdbca076f40fc1ff48.zip` | 8,211,164,090 | `4d26269758bb6d97c02d962510158c0298f24f3909a7e8d4877ef84a6826c38c` |
| OnePlus 15 India / OP611FL1 | CPH2745_17.0.1.201(EX01), ColorOS 17 | `69a6c985451e47f78054a256ac54218d.zip` | 9,301,191,889 | `c7ebbcf62c64895ec9c49fe0988b6f0b40a682d95b5c8a310457afb67de5d9db` |

Use a copy of the original packages obtained through OnePlus's official software update channel or through [OnePlus India support](https://www.oneplus.in/support/softwareupgrade). A working, permanent official download URL for either exact archived build has not been verified. The preview does not download or rehost firmware. A filename can differ, but the bytes and OTA identity must match. An incremental update, another region, or a newer build cannot substitute.

## Download

- **Installer archive:** [`RevCore-Installer-Developer-Preview-0.2.zip`](downloads/RevCore-Installer-Developer-Preview-0.2.zip) (`173,256` bytes)
- **SHA-256:** `00170c994e33eca2659ca2a1120ed98fc0976d489320abb31172a3cd94067dbd` ([`.sha256`](downloads/RevCore-Installer-Developer-Preview-0.2.zip.sha256))
- Includes the signed `RevivalUpdater.apk` and `UcueAudioControl.apk` under `dependencies/` (author-authorized for the free build-only preview; zero private signing keys).

## Build and verify

1. Download `RevCore-Installer-Developer-Preview-0.2.zip` and verify its SHA-256 (`00170c994e33eca2659ca2a1120ed98fc0976d489320abb31172a3cd94067dbd`).
2. Extract the ZIP into a separate writable folder. Run **Launch RevCore.cmd**, select both OTAs, the included `dependencies` folder and an output parent.
3. To obtain missing pinned tools, select **Fetch missing build tools from GitHub and Debian**. WSL must already be installed. RevCore uses root inside WSL for Linux ownership and SELinux attributes. It does not root the phone.
4. Click **Verify and build**. Allow the current filesystem operation to finish if you pause. Select the same paths to resume. Validated outputs are reused.
5. Review **BUILD-REPORT.json**. Every image must match. A failed verification stops the build. Use a new output folder for a conflicting or damaged job.
6. Optional **Check phone** uses authorized USB debugging and Android SDK Platform-Tools. It checks CPH2487 and OP5961L1, unlock state, slot, snapshots and battery. This is a read-only diagnostic.

## Hardware qualification

Staged testing updated two logical partitions individually on an already running Standard device. A user reported app crashes on first boot after the system update. Apps worked after reboot. Clean installation, user migration from other firmware, and complete recovery remain unqualified. Keep independent backups. Never relock a modified device, switch slots blindly, or cancel a snapshot. See [recovery](RECOVERY.md) and [known issues](KNOWN_ISSUES.md).
