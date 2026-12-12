# Installation

**Firmware downloads are pending.** This page documents the existing installer design for review. Clean installation remains pending end-to-end hardware qualification.

## Requirements

- OnePlus 11R India, CPH2487 / udon. The project records also identify the device as OP5961L1. A ColorOS software build string alone is insufficient to identify hardware.
- Official OnePlus 11R OxygenOS 16 .1302 modem and hardware firmware already installed. The package assumes this foundation.
- Unlocked bootloader, a reliable USB connection and current [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools).
- A current, independently readable backup. Include photos and files, authenticator recovery codes, access to accounts and app-specific exports. Unlocking or wiping can remove local data.
- Confirmed idle snapshot state and verified release archive and image hashes. Stop if model, slot, snapshot status, allocation, or a checksum differs or cannot be checked.

## Clean installation

The reviewed package contains `install_clean.ps1` and `install_clean.sh`. The clean flow verifies the image inventory, writes the boot-side images to one target slot in bootloader fastboot, writes the 17 logical images to the same slot in fastbootd, selects that slot, and **wipes userdata** before restarting. The scripts are withheld with the firmware pending release clearance and full hardware qualification. Historical copies differ in their preflight behavior. Missing or unknown snapshot evidence must be treated as a stop condition.

## Compatible update

The Windows package also has `update_compatible.ps1`. Its actual write set is `system_ext`, `product`, `my_product` and `my_manifest` on the active slot. Its intended source is the matching unrooted Revival Phase 4 RC1, RC2 or RC3 build on .201/.1302. The package documentation limits this route to those sources. Verify the source build independently and use the official reviewed workflow once available.

Dirty updates from stock OxygenOS, an original donor OTA, older ports, rooted builds, another model or another hardware baseline are unsupported. There is no automatic fallback to clean installation.

## Post-install verification

Confirm the expected slot and build, complete an existing credential unlock on a compatible update, open backed-up test files and apps, and confirm SELinux reports Enforcing. Verify the updater identifies the edition and leaves native OTA installation disabled. If a command fails, capture its sanitized error and consult [recovery](RECOVERY.md). **Never relock the bootloader while modified firmware is installed.**
