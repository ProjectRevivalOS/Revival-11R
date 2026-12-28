# Changelog

## RevCore Desktop 1.1.1 (`.301-r5` · 2026-12-28)

- Promoted **`.301-r5`** `my_product` (`2,866,565,120` B, SHA-256 `1daa13914e74bafcd06ce37c2678674882cf7eeef3f7e43e263e8f8074793b09`) via signed `udon-in-301-std-r5` and native Windows pack `301-r5-my_product.pack` (`1,783,933` B, SHA-256 `fedfbb0330fd55c234e4de2203670cd139fa9d52cc5e868857f1e95849c6fd27`, exact zero-WSL match), retaining `r1` and `r2` packs.
- Enabled qualified `.301` → `.301-r5` data-preserving dirty updates (Slot B, `system_ext_b` & `my_product_b`, shrinking `my_product_b`). Fresh `-w` clean install on `.301-r5` remains pending separate re-test.
- Added missing dirty-update confirmation prompt text, bumped app/version strings to `1.1.1`, and set `cwd`/`PATH` to bundled `platform-tools` in `device.py` so `fastboot -w` always locates `make_f2fs.exe` / `mke2fs.exe` on clean Windows PCs.
- Passed `87/87` automated tests (`6.690s`, `OK`), clean temp extraction (`GUI_ALIVE=True`, `LISTEN_PORTS=0`), and Microsoft Defender (`0` threats on ZIP and EXE).

## 2026-12-28 · Deep Stability Audit & Crash-Reporting Update (Docs Only)

- Documented an open tester report of multiple automatic app crashes in [KNOWN_ISSUES.md](KNOWN_ISSUES.md) — root cause remains unconfirmed pending tester logs / 8 GB RAM / fresh-install reproduction.
- Completed a 61-app cold-start sweep on `.301-r4` (`24/24` 3rd-party + `37/37` system/Google/OEM + Dolby Atmos `Movie` ↔ `Smart` toggle): `0` crashes, `0` ANRs, `0` AVCs on the 16 GB development handset.
- Identified and verified the `.301` swap-thrashing root cause in `oplus-services.jar`: `BaseParser.getParseContent()` replaces `sys_osense_feature_common_config.xml` with `sys_custom_osense_feature_common_config.xml` (no merge), while `SwapConfigHelper` merges `sys_custom_mm_swap_config.xml` over `.301`'s UFS 4.1 `sys_mm_swap_config.xml` (`activeSwap=true` `bgDurThd=1000` ms, `aggrSwap=true`).
- Built and two-boot verified local `.301-r5` `my_product` (`-4,096` B vs `.301-r4`, `0` readback mismatches) restoring merged `AppMng`/`Memory`/`CPU`/`IO` + `.1302` `dynamicSwappinessConfig` + `AllowCompressOnBigCore=false` and adding `sys_custom_mm_swap_config.xml` disabling `activeSwap`/`aggrSwap`/`workStation`/`mmMiniPSwap`/`nandSwap`: `pswpout` dropped `-52%` at matched uptime (`1.08 GiB` vs `2.25 GiB`), active-app shrink ratio dropped `90` → `20`, Camera cold launch `587/451/473 ms`, Gallery `424 ms`, `0` AVCs/ANRs/app crashes across both boots.
- Added sanitized ADB crash-capture instructions in [SUPPORT.md](SUPPORT.md) (`logcat -b crash`, `exit-info`, `dropbox`, memory/swap metrics).
- Documented the 64-bit-only (`arm64-v8a`, no `app_process32`, no `tango`/`otranslator` binary) app limitation, factory `MSPService.apk` `2.4.2` `libmmkv.so` pointer-tag crash (`tombstone_00` on initial clean install), `keystore2`/`rkpd` HTTP `403`, and confirmed `.301-r2` donor/hardware-flag defects found by static audit without altering published `RevCore Desktop 1.1.0` (`.301-r2`) release assets.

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
