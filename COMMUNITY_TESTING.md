# Project Revival Standard v1.0 — Community Clean-Install Qualification Guide

**Clean installation in RevCore Desktop 1.0.2 Beta is EXPERIMENTAL and physically unqualified.**
Willing OnePlus 11R India (`CPH2487` / `OP5961L1`) testers can download `1.0.2 Beta`, reconstruct all 24 images locally, and run the guided clean-install workflow directly inside the app — no separate tester build or manual maintainer authorization is required.

## 1. Download
- **RevCore Desktop 1.0.2 Beta (Windows x64, Unsigned):**
  https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.0.2-beta
- Always verify the `.sha256` checksum before extracting and running `RevCore.exe`.

## 2. Exact Device & Firmware Prerequisites
- **Device:** OnePlus 11R India (`CPH2487` / `udon` / `OP5961L1`). Generic Snapdragon identifiers (`taro` / `ossi`) alone are never sufficient.
- **Starting Firmware:** Official OnePlus 11R **OxygenOS 16 `.1302`** (`CPH2487_16.0.0.1302` / `16.0.5.1302(EX01)`), unlocked bootloader, idle Virtual A/B snapshots (`snapshot-update-status: none`), battery >= 60%, reliable USB cable.
- **User-Supplied Official Firmware Inputs (not bundled):**
  - Official OnePlus 11R **OxygenOS 16 `.1302`** full ZIP
  - Official donor **ColorOS 17 `.201`** full ZIP
  - Windows **WSL 2** for local 24-partition EROFS reconstruction.

## 3. Data-Loss Warnings & Backup Requirements
- **Clean installation erases all internal storage, apps, credentials, and personal data.**
- Before any destructive step, back up photos, videos, documents, downloads, contacts, SMS/call history, WhatsApp/messaging backups, Google account sync, and **2FA authenticator recovery codes** to another device or cloud.
- **Never** share passwords or recovery codes.

## 4. Reviewed Clean-Install Sequence (For Maintainer-Authorized Sessions)
1. **Bootloader mode (`is-userspace: no`):** Flash 7 physical partitions in exact order:
   `boot`, `dtbo`, `recovery`, `vendor_boot`, `vbmeta`, `vbmeta_system`, `vbmeta_vendor`
2. **Transition to `fastbootd` (`is-userspace: yes`):** Re-verify device identity, active slot, and `snapshot-update-status: none`.
3. **Logical partitions (`fastbootd`):** Flash 17 logical partitions in exact order:
   `odm`, `odm_dlkm`, `vendor`, `vendor_dlkm`, `system`, `system_ext`, `product`, `my_product`, `my_stock`, `my_region`, `my_carrier`, `my_bigball`, `my_heytap`, `my_engineering`, `my_manifest`, `my_company`, `my_preload`
4. **Finalize:** `--set-active=<slot>`, explicit consent-gated userdata wipe (`-w`), and `reboot`.

*(RevCore Desktop `1.0.2 Beta` executes this exact mode-separated sequence automatically once all device, backup, recovery, and explicit data-wipe consent checks pass.)*

## 5. Google SetupWizard & First-Boot Checks
- **Track A (if offered):** Defer optional Google sign-in during SetupWizard -> complete initial setup -> add Google account in Settings -> verify Play Store launches and installs/updates a free app.
- **Track B (separate fresh test):** Sign in to Google normally during SetupWizard -> verify ownership check, setup completion, Play Services, and sync.
- **First-boot stability:** Record any initial app crashes (earlier development handset saw first-boot crashes that cleared after a restart; root cause remains unresolved) and verify subsequent normal reboot.

## 6. Recovery & Diagnostics
- Do not switch slots blindly, cancel snapshots, relock the bootloader on modified firmware, or format `persist`/`modem`/`efs`.
- Export a sanitized support ZIP from **Diagnostics -> Export Sanitized Support ZIP** in RevCore Desktop.

## 7. Structured Tester Feedback Checklist
- [ ] Device model (`CPH2487` / `OP5961L1`) & starting OxygenOS `.1302` build confirmed
- [ ] RevCore Desktop `1.0.1 Preview` built 24/24 images matching `BUILD-REPORT.json`
- [ ] Backups verified independently on another device
- [ ] SetupWizard Track A / Track B outcome & any first-boot crashes recorded
- [ ] Core checks: encrypted unlock, SELinux Enforcing, Wi-Fi, Bluetooth, Dolby/audio, camera photo/video, 120 Hz display, charging, normal second reboot
- [ ] Cellular (SIM) & protected CAS playback status noted separately
