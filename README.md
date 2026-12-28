<picture>
  <img src="assets/banners/readme-hero.svg" alt="Project Revival · ColorOS 17 for OnePlus 11R · The 11R isn't done yet." width="1280">
</picture>

# Project Revival for OnePlus 11R

Project Revival brings **ColorOS 17 India** to the OnePlus 11R on its official OxygenOS hardware firmware. The free **Standard v1.0** initial public beta is powered by **RevCore**.

The project keeps the ColorOS interface familiar and concentrates its engineering on adapting the 11R hardware. Standard ships unrooted. The release build booted on the development handset with SELinux enforcing and retained access to existing userdata after a non-destructive update.

| | Standard v1.0 |
| --- | --- |
| Supported device | OnePlus 11R India · CPH2487 / udon · OP5961L1 |
| ColorOS foundation | 17.0.2.301 India |
| Hardware firmware | OnePlus 11R OxygenOS 16 .1302 (automatic 1.89 GB blocks) |
| Release channel | Public Release |
| Distribution | [RevCore Desktop 1.1.1](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.1.1) · Native Windows x64 (No WSL 2) |
| Native OTA | Disabled |

## Experience on the 11R

Native ColorOS light and dark appearance, a project-developed audio controller, and Revival Updater with native OTA disabled. Phase 4 testing also recorded concurrent Wi‑Fi and hotspot operation. Earlier compatibility work verified Circle to Search and photo pickup from supported surfaces on the development handset. See [known issues](KNOWN_ISSUES.md) for feature limits and outstanding tests.

<p>
  <img src="screenshots/about-light.png" alt="ColorOS About Device on the OnePlus 11R in light mode" width="230">
  <img src="screenshots/about-dark.png" alt="ColorOS About Device on the OnePlus 11R in dark mode" width="230">
</p>

These sanitized on-device development captures show the ColorOS experience and an earlier displayed build string. [Screenshot inventory](screenshots/README.md).

## RevCore Desktop

RevCore Desktop 1.1.1 builds and installs Project Revival Standard (`.301-r5`, with osense/swap thrashing fixes, `SM8850`/wireless/eSIM cleanup, and obsolete built-in `UcueUpdater` removed) natively on Windows from the single official OnePlus 15 India `.301` ZIP you supply (no WSL 2, Python, or manual Java required; `.1302` hardware blocks are fetched once and cached). No complete proprietary ROM is hosted. Data-preserving dirty updates to `.301-r5` (`system_ext_b` & `my_product_b`, Slot B) are two-boot verified on hardware, same-release `.301` Slot B repair is verified, and `.301-r5` clean installation is available (fresh `-w` install on `.301-r5` has not yet been separately re-tested). See [supported firmware](SUPPORTED_FIRMWARE.md), [latest release](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.1.1), [historical v1.1.0](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.1.0), and [historical v1.0.0](https://github.com/ProjectRevivalOS/Revival-11R/releases/tag/revcore-desktop-v1.0.0).

## Release and support

- [Project website](https://projectrevivalos.github.io/Revival-11R/)
- [Release notes and verification](RELEASE_NOTES.md)
- [Installation requirements](INSTALLATION.md) and [recovery notes](RECOVERY.md)
- [Known issues](KNOWN_ISSUES.md), [FAQ](FAQ.md) and [support](SUPPORT.md)
- [Credits](CREDITS.md) and [license and provenance](LICENSE_AND_PROVENANCE.md)

Physical SIM / cellular operation (no SIM inserted during qualification), protected CAS playback, and full recovery from an unbootable slot remain hardware-untested. **`.301` is 64-bit-only (`arm64-v8a`; no 32-bit APKs).** A tester-reported multi-app crash investigation is currently open (logs needed) — see [KNOWN_ISSUES.md](KNOWN_ISSUES.md) and the sanitized ADB crash-capture guide in [SUPPORT.md](SUPPORT.md). Banking and payment compatibility varies by app and device integrity requirements. Never relock the bootloader on modified firmware.

Project Revival and RevCore are independent of OnePlus, OPPO, Qualcomm and Google.
