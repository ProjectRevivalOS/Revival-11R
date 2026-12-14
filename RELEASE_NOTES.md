# Project Revival Standard v1.0 · Initial Public Beta

ColorOS 17.0.1.201 India for OnePlus 11R (CPH2487 / udon), on the official OxygenOS 16 .1302 hardware foundation. Standard Edition is free and unrooted. The development unit booted with SELinux enforcing and retained existing userdata through the non-destructive update check. The package inventory contains 24 verified partition images.

See the [changelog](CHANGELOG.md), [installation prerequisites](INSTALLATION.md), [recovery scope](RECOVERY.md) and [known issues](KNOWN_ISSUES.md). The native updater cannot install an OTA in this build. Physical SIM/cellular service, clean-wipe installation and complete recovery remain hardware-untested. An unlocked bootloader is required. Banking and device integrity limitations apply.

## RevCore Desktop 1.0.2 Beta · Withdrawn

RevCore Desktop 1.0.2 Beta is withdrawn from installation use. Do not install, update or repair a phone with this build. Experimental flashing has not completed hardware and recovery qualification. Clean installation can erase personal data. Existing Android installations need no action.

## RevCore Installer · Build-only preview 0.2

RevCore verifies two official India OTA packages and builds 24 images locally. Two replacements were tested separately on the development phone. Apps crashed on the first system boot and worked after reboot. See the [local build guide](INSTALLATION.md). The installer ZIP has its own checksum.

## Historical development archive checksum

The archived build is 9,074,061,462 bytes. Its SHA-256 is:

```text
1d5f56ff5eb3af6689e83f93df2b7c208abec9317b7692550e18c66ef7a21b85  Project-Revival-Standard-v1.0.tar.zst
```

This checksum identifies the locally verified development archive. Firmware availability is pending OEM/GMS redistribution review and exact corresponding-source verification. [Provenance](LICENSE_AND_PROVENANCE.md).
