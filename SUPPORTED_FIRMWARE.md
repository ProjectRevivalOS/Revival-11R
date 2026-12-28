# Supported Firmware

Target hardware is **OnePlus 11R India (`CPH2487` / `OP5961L1`)** with an unlocked bootloader and `>= 40%` battery.

## User-Supplied Input (Single File)

| Input | Version | Verified Filename | Bytes | SHA-256 |
|---|---|---|---:|---|
| OnePlus 15 India / `OP611FL1` | `CPH2745_17.0.2.301(EX01)`, ColorOS 17 | `5b652eea17454632a4106adf44a7aabc.zip` | 9,184,703,408 | `e38d7939b414e2835f76987f81ea64dfa757d2beb5fb13552b892a9f53200bd9` |

## Automatic Hardware Base (One-Time Download)

RevCore automatically fetches and caches only the required verified byte ranges (`~1.89 GB`) from official OnePlus 11R OxygenOS 16 `CPH2487_16.0.5.1302(EX01)` (`4d26269758bb6d97c02d962510158c0298f24f3909a7e8d4877ef84a6826c38c`) along with pinned `apktool.jar` and OpenJDK 21 JRE.

- `.201`, incremental OTAs, and non-India packages are unsupported in RevCore Desktop 1.1.1.
- `adb.exe`, `fastboot.exe`, `make_f2fs.exe`, and `mke2fs.exe` are bundled inside RevCore Desktop 1.1.1.
- **Dirty Update Policy:** Data-preserving dirty updates are enabled only for explicitly qualified source-to-target revisions (currently `.301` `CPH2487_REVCORE_17.0.2.301_STD` → `.301-r5` on Slot B, `system_ext_b` & `my_product_b`, shrinking `my_product_b`). Future ROM upgrade paths must be individually qualified before being enabled.
