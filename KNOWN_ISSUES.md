# Known issues and testing limits

| Area | Status |
| --- | --- |
| First boot | The tester reported widespread app crashes immediately after the system update. Apps worked after a normal reboot. The cause remains under investigation. |
| Protected TV playback | Conditional Access System (CAS) playback remains untested. |
| Native OTA | Installation is disabled in Revival Updater. |
| SIM, calls, mobile data, IMS, VoLTE and VoWiFi | Physical SIM and cellular qualification pending. |
| Clean installation and complete recovery | Host-reviewed artifacts exist. End-to-end execution on hardware pending. |
| Verified Boot and app integrity | Unlocked bootloader required. Modified partitions lack OEM AVB attestation. Banking, payment and protected media behavior depends on the app. |
| Per-app refresh controls | ColorOS binary override remains. The OxygenOS per-app discrete picker uses a different signing identity. |
| Sustained performance and battery | No public benchmark or matched long-duration claim is made. |
