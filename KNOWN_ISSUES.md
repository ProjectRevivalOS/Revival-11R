# Known Issues & Limitations

- **Physical SIM / Cellular Untested:** No physical SIM card was present during final qualification (`gsm.sim.state=ABSENT,ABSENT`). Calls, SMS, mobile data, 5G, and VoLTE/VoWiFi require community validation.
- **Protected CAS Playback Untested:** Protected DRM/CAS media streams were not hardware-tested.
- **Full Unbootable-Slot Recovery Untested:** Recovery from a completely unbootable slot has not been physically simulated. Follow [RECOVERY.md](RECOVERY.md) if a flash is interrupted.
- **Unsigned Windows Executable:** `RevCore.exe` is unsigned (Microsoft Defender scanned `0` threats on both ZIP and EXE; Windows SmartScreen may prompt on first launch).
- **Bootloader & Integrity:** Bootloader must remain unlocked (`Never` relock on modified firmware). Banking/payment app compatibility depends on individual app checks and Play Integrity.
- **Inherited SELinux Policy:** `417` strict SELinux policy conflicts remain an inherited upstream limitation; runtime runs `Enforcing`.
