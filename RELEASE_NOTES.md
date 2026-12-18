# Release Notes — Project Revival & RevCore Desktop

## RevCore Desktop 1.0 (`.301` Public Release · 2026-12-18)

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
