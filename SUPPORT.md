# Support

Check the [known issues](KNOWN_ISSUES.md) and [FAQ](FAQ.md), then choose a [GitHub issue form](https://github.com/ProjectRevivalOS/Revival-11R/issues/new/choose).

## Reporting App Crashes (Sanitized ADB Capture)

If apps are crashing or closing automatically, please run the following read-only commands with USB debugging connected and attach the sanitized output (it excludes IMEIs, serial numbers, phone numbers, MAC addresses, and accounts):

```powershell
adb shell "getprop ro.build.display.id.show; getprop ro.build.version.ota; getprop ro.product.device; getprop ro.boot.slot_suffix; getenforce" > revival_crash_report.txt
adb shell "free -h; grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo; grep -E 'pswpin|pswpout' /proc/vmstat" >> revival_crash_report.txt
adb shell "echo '=== CRASH BUFFER ==='; logcat -b crash -d -t 200" >> revival_crash_report.txt
adb shell "echo '=== EXIT INFO ==='; dumpsys activity exit-info | head -n 200" >> revival_crash_report.txt
adb shell "echo '=== DROPBOX CRASH/ANR ==='; dumpsys dropbox --print data_app_crash system_app_crash data_app_native_crash system_app_anr data_app_anr | head -n 300" >> revival_crash_report.txt
```

Please also mention:
- Your RAM variant (`8 GB` or `16 GB`).
- Whether you did a clean install or dirty update, and which firmware you came from.
- Exact app name(s) crashing and whether they are Play Store installs or restored backups / sideloaded APKs (32-bit-only APKs are unsupported on `.301`).
- Whether crashes persist after updating Google Play Services / Android System WebView and rebooting once.

## General Safety

For an installation failure, stop after the first unexpected result and include only the relevant sanitized command and output. Never include an IMEI, serial number, phone number, IMSI, account identifier, MAC address or token. For a vulnerability, use [security reporting](SECURITY.md).
