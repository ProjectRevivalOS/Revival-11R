# Changelog

## 2026-12-28 · Deep Stability Audit & Crash-Reporting Update (Docs Only)

- Documented an open tester report of multiple automatic app crashes in [KNOWN_ISSUES.md](KNOWN_ISSUES.md) — root cause remains unconfirmed pending tester crash logs.
- Added sanitized ADB crash-capture instructions in [SUPPORT.md](SUPPORT.md) (`logcat -b crash`, `exit-info`, `dropbox`, memory/swap metrics).
- Documented the 64-bit-only (`arm64-v8a`, no `app_process32`) app limitation and confirmed `.301-r2` donor/hardware-flag defects found by static audit (`sys_custom_osense_feature_common_config.xml`, `google_aicore_SM8850.xml` + `~197.5 MB` `SM8850` `aisubsystem` assets, wireless-charging/eSIM/Dolby Vision/shoulder-key/`wcn7861`/LRA haptic leaks, `refresh_rate_config.xml` core UI entries, `camera.private.log.enable`, `disable_backpressure`, `material_blur_switch`, `disable_client_composition_cache`).
- Prepared and boot-verified local `.301-r3` (`77.6 hr`, `0` app crashes/ANRs) and `.301-r4` (`-188.35 MiB`, 2 boots, `0` app crashes/ANRs/AVCs) `my_product` candidates on the development handset without altering the published `RevCore Desktop 1.1.0` (`.301-r2`) release assets.

## RevCore Desktop 1.1.0 (`.301-r2` · 2026-12-18)

- Promoted `.301-r2` (`system_ext.img` with obsolete built-in `UcueUpdater` removed, preserving `update_engine`, `recovery`, and `org.ucue.audio`) as default clean-install target and qualified `.301 → .301-r2` data-preserving dirty updates (Slot B, `system_ext_b` only).
- Retained ColorOS 17 Camera deadlock fix and 13 Gallery feature flags from `.301`.
- Passed `83/83` automated tests and Defender `0` threats.

## RevCore Desktop 1.0 (`.301` · 2026-12-18)

- Switched to single-input native Windows reconstruction (no WSL 2, Python, or manual Java required) from OnePlus 15 India `.301` plus automatic one-time `~1.89 GB` `.1302` hardware blocks.
- Bundled `adb.exe`, `fastboot.exe`, `make_f2fs.exe`, and `mke2fs.exe`, added 5-step progress indicator and live `%` progress bar, and passed end-to-end physical clean-install qualification on the development handset (Slot B).

## Desktop 1.0.3 Developer Preview (Historical)

Signed build-only .201 pack, offline firmware references and standalone PC generation. Removed experimental physical operations. Existing Android installations are unchanged.

## Standard v1.0 · Initial Public Beta

- Preserved the ColorOS 17.0.1.201 India system experience on the OnePlus 11R OxygenOS 16 .1302 hardware foundation.
- Added restrained Project Revival and RevCore identity and the Revival Updater interface.
- Disabled native OTA installation and removed the laboratory activation entry point.
- Updated the independent audio controller to 0.8, addressing the Dolby callback loop and adapting Gaming mode endpoint selection to 11R observations.
- Removed unsupported donor Wi‑Fi declarations. Phase 4 observed concurrent Wi‑Fi and hotspot operation after the change.
- Aligned Bluetooth feature declarations with the official 11R foundation. LE Audio broadcast sharing remains unsupported.
- Packaged 24 verified partition images for the development release. The RevCore preview rebuilds Standard locally from user-supplied firmware. Public flashing remains disabled.
