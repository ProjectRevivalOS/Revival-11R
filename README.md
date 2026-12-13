<picture>
  <img src="assets/banners/readme-hero.svg" alt="Project Revival · ColorOS 17 for OnePlus 11R · The 11R isn't done yet." width="1280">
</picture>

# Project Revival for OnePlus 11R

Project Revival brings **ColorOS 17 India** to the OnePlus 11R on its official OxygenOS hardware firmware. The free **Standard v1.0** initial public beta is powered by **RevCore**.

The project keeps the ColorOS interface familiar and concentrates its engineering on adapting the 11R hardware. Standard ships unrooted. The release build booted on the development handset with SELinux enforcing and retained access to existing userdata after a non-destructive update.

| | Standard v1.0 |
| --- | --- |
| Supported device | OnePlus 11R India · CPH2487 / udon · OP5961L1 |
| ColorOS foundation | 17.0.1.201 India |
| Hardware firmware | OnePlus 11R OxygenOS 16 .1302 |
| Release channel | Initial Public Beta |
| Distribution | [RevCore Desktop 1.0.2 Beta](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.0.2-beta) · [CLI Developer Preview 0.2](INSTALLATION.md) |
| Native OTA | Disabled |

## Experience on the 11R

Native ColorOS light and dark appearance, a project-developed audio controller, and Revival Updater with native OTA disabled. Phase 4 testing also recorded concurrent Wi‑Fi and hotspot operation. Earlier compatibility work verified Circle to Search and photo pickup from supported surfaces on the development handset. See [known issues](KNOWN_ISSUES.md) for feature limits and outstanding tests.

<p>
  <img src="screenshots/about-light.png" alt="ColorOS About Device on the OnePlus 11R in light mode" width="230">
  <img src="screenshots/about-dark.png" alt="ColorOS About Device on the OnePlus 11R in dark mode" width="230">
</p>

These sanitized on-device development captures show the ColorOS experience and an earlier displayed build string. [Screenshot inventory](screenshots/README.md).

## RevCore Desktop

[RevCore Desktop 1.0.2 Beta](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.0.2-beta) ([guide](DESKTOP.md) · [community testing](COMMUNITY_TESTING.md)) checks device health, assists with personal file backups, reconstructs all 24 Standard v1.0 images from your official `.1302` and `.201` firmware ZIPs, and enables the **qualified 4-partition same-version repair** as well as the **experimental clean-install workflow** (physically unqualified — erases userdata). Bootloader unlocking, full-ROM dirty updates, full recovery, and native OTA remain disabled/unqualified.

## Release and support

- [Project website](https://projectrevivalos.github.io/Revival-11R/)
- [Release notes and verification](RELEASE_NOTES.md)
- [Installation requirements](INSTALLATION.md) and [recovery notes](RECOVERY.md)
- [Known issues](KNOWN_ISSUES.md), [FAQ](FAQ.md) and [support](SUPPORT.md)
- [Credits](CREDITS.md) and [license and provenance](LICENSE_AND_PROVENANCE.md)

Physical SIM and cellular operation, destructive clean installation and full recovery remain hardware-untested. Banking and payment compatibility varies by app and device integrity requirements. An unlocked bootloader is required.

Project Revival and RevCore are independent of OnePlus, OPPO, Qualcomm and Google.
