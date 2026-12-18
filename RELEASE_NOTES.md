# Release Notes — Project Revival & RevCore Desktop

## RevCore Desktop 1.1.0 (`.301-r2` Stable Release · 2026-12-18)

- **Package:** `RevCore-Desktop-1.1.0-win64.zip` (`81,341,789` bytes, SHA-256 `46a269ba385b5a64dfd0407753380b4375489bca62db2abd8e6763970c8cd097`, unsigned; `RevCore.exe` SHA-256 `241b8746e41157929e85c64c4e9434bfe3f7d808f2beafaaaad50077e998e3fe`).
- **Release Highlights:**
  - **Data-preserving dirty update support** for explicitly qualified source-to-target revisions (`.301` → `.301-r2`, Slot B, `system_ext_b` only, with `fastboot -w`/`erase`/`format`/slot switching explicitly blocked).
  - **Removed obsolete built-in `UcueUpdater` application** (`com.ucue.updater` and `privapp-permissions-ucue.xml`) at the ROM reconstruction level (`system_ext.img` `996,700,160` bytes, SHA-256 `aa5f716c1b4a5269e5abaf008194fd391d2296b4aae1245b5c612751439abbef`), preserving `update_engine`, `recovery`, and `org.ucue.audio`.
  - **`.301-r2` as default clean-install target** alongside incremental native partition reconstruction (`301-r2-system_ext.pack`).
  - **Retained clean-install & repair support** and improved dirty-update safety checks (ColorOS 17 `sys.user.0.ce_available` unlock verification, preflight gates, and partition integrity checks).
  - **Upgrade Path Policy:** Future ROM upgrade paths must be individually qualified before being enabled.
- **Security & Tests:** Microsoft Defender scanned `0` threats for both ZIP and EXE; `83/83` automated tests passed (`9.062s`, `OK`); clean temp extraction verified (`--headless-check` `rc=0`, `LISTEN_PORTS=0`).
- **Physical Hardware Qualification (`9be5768f`, Slot B):**
  - Executed `.301 → .301-r2` dirty update (`fastbootd` -> `resize-logical-partition system_ext_b 996700160` -> `flash system_ext_b` `rc=0` -> `reboot`).
  - Verified first boot and subsequent normal reboot (`sys.boot_completed=1`, `sys.user.0.ce_available=true`, `_b`, `Enforcing`, `encrypted`, `com.ucue.updater` absent, `update_engine` running, `487` packages with all `21` third-party apps intact, canary files and settings preserved, `0` crashes/ANRs, and all `7` checked system services found).

## RevCore Desktop 1.0 (`.301` Historical Release · 2026-12-18)

- **Package:** `RevCore-Desktop-1.0-win64.zip` (`80,575,880` bytes, SHA-256 `aa166cd405a7dd73eb7c5aeda8d277a34b0e4460edbc5dfde46f12dab0834aff`, unsigned; `RevCore.exe` SHA-256 `65c05a731cd9ab429ae23caf686b87ff0dcb8b6e2afbeb133174ceed092d12da`).
- **Security & Tests:** Microsoft Defender scanned `0` threats for both ZIP and EXE; `77/77` unit and integration tests passed; clean temp extraction verified (`HYGIENE_BAD=0`, `LISTEN_PORTS=0`).
- **Native Windows Reconstruction (No WSL 2):** Builds all `24/24` `.301` partitions natively on Windows from a single OnePlus 15 India `.301` ZIP (`5b652eea17454632a4106adf44a7aabc.zip`) and one-time cached `~1.89 GB` `.1302` hardware blocks, preserving `.301` Camera and Gallery fixes.
- **UI & Bundled Tools:** 5-step progress indicator, live `%` progress bar during both build and installation, and bundled `adb.exe`, `fastboot.exe`, `make_f2fs.exe`, `mke2fs.exe`.
- **Physical Hardware Qualification (`9be5768f`, Slot B):**
  - Executed complete `.301` clean install end-to-end through `RevCore.exe` (`24/24` partition flashes, `--set-active=b`, `fastboot -w` in bootloader, `INSTALLATION_COMPLETE`, `0` errors).
  - Verified first boot and subsequent normal reboot (`sys.boot_completed=1`, `_b`, `Enforcing`, `encrypted`, `su=none`, `Camera` `1275 ms`, `Gallery` `489 ms`, `SurfaceFlinger`, `media.camera`, `media.audio_flinger`, `wifi`, `bluetooth_manager`, `fingerprint`, `sensorservice`, `0` app crashes/ANRs).
  - Physical SIM/cellular (`ABSENT,ABSENT`), protected CAS playback, and unbootable-slot recovery remain untested.

## RevCore Desktop 1.0.3 Developer Preview (Historical)
- Package `RevCore-Desktop-1.0.3-Preview-win64.zip` (`41,351,463` bytes), build-only `.201` preview preserved for reference.
