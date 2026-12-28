# Release Notes — Project Revival & RevCore Desktop

## RevCore Desktop 1.1.1 (`.301-r5` Stable Release · 2026-12-28)

- **Package:** `RevCore-Desktop-1.1.1-win64.zip` (`83,119,168` bytes, SHA-256 `92f3f933099ef74ee7fa7b3a014d454f21f6ad73f0fbf98fba385f8b966be025`, unsigned; `RevCore.exe` SHA-256 `b7083218812052f44a1696cc79397dcea43edac1bc36e7498383c3fbc6d9f4b1`).
- **Release Highlights (`.301-r5` `my_product` promoted):**
  - **Swap & osense thrashing fix:** Merged full `.301` `AppMng`/`Memory`/`CPU`/`IO` config with `.1302` `dynamicSwappinessConfig` (`AllowCompressOnBigCore=false`, `RegisterAbortHandler=true`, resolving the `BaseParser` full-replace bug) in `etc/extension/sys_custom_osense_feature_common_config.xml`, and added `etc/extension/sys_custom_mm_swap_config.xml` disabling `activeSwap`, `aggrSwap`, `workStation`, `mmMiniPSwap`, and `nandSwap`.
  - **Hardware & UI parity cleanup (carried from `.301-r3`/`.301-r4`):** Removed `SM8850` AICore/AISubsystem assets (`-188.35 MiB`), cleaned leftover wireless-charging/eSIM/Dolby Vision flags, restored `rateId="3-1-2-3"` for Launcher/Settings/SystemUI, aligned `debug.sf.disable_client_composition_cache=1`, and quieted debug camera logging.
  - **Native Windows pack verified (zero WSL):** `301-r5-my_product.pack` (`1,783,933` bytes, SHA-256 `fedfbb0330fd55c234e4de2203670cd139fa9d52cc5e868857f1e95849c6fd27`) reproduces `my_product.img` (`2,866,565,120` bytes, SHA-256 `1daa13914e74bafcd06ce37c2678674882cf7eeef3f7e43e263e8f8074793b09`) byte-for-byte on Windows.
  - **Desktop fixes:** Added missing dirty-update confirmation text in the UI, updated version metadata to `1.1.1`, and set `cwd`/`PATH` to bundled `platform-tools` when invoking `adb`/`fastboot` so `fastboot -w` reliably locates `make_f2fs.exe` and `mke2fs.exe` on clean Windows PCs.
  - **Upgrade Path & Qualification Disclosure:** Dirty updates are enabled for qualified `.301` revisions → `.301-r5` (Slot B, `system_ext_b` & `my_product_b`, resizes/shrinks `my_product_b`, userdata preserved). On the 16 GB development handset, `.301-r5` passed dirty flash + two normal boots (`pswpout` `-52%` at matched uptime, active-app shrink ratio `90 → 20`, Camera `587/451/473 ms`, Gallery `424 ms`, `0` AVCs/ANRs/app crashes). Fresh `-w` clean install on `.301-r5`, 8 GB RAM hardware, cellular/SIM, protected CAS playback, and unbootable-slot recovery remain untested.
- **Security & Tests:** Microsoft Defender scanned `0` threats for both ZIP and EXE; `87/87` automated tests passed (`6.690s`, `OK`); clean temp extraction verified (`GUI_ALIVE=True`, `LISTEN_PORTS=0`, zero private keys/session logs).

## RevCore Desktop 1.1.0 (`.301-r2` Historical Release · 2026-12-18)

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
