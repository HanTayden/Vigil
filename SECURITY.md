# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 0.8.0-beta | ✅ |
| 0.7.0-beta | ❌ |
| older previews | ❌ |

## Reporting a vulnerability

**Please do not open a public issue for security problems.**

Use GitHub's private reporting: *Security → Report a vulnerability* on this repository
(`https://github.com/HanTayden/Vigil/security/advisories/new`).

Please include:
- Vigil version and Windows version/build
- what you found and its impact
- steps to reproduce (a proof of concept if possible)

You can expect an acknowledgement within 7 days. Please allow a reasonable time for a fix before public
disclosure.

## What Vigil does on your system (for reviewers)

- **No code injection.** No DLLs are injected into `explorer.exe` or other processes; no system files are patched.
- **Low-level hooks** (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`) are installed in Vigil's own process for global
  shortcuts and desktop right-click. Input is not logged or transmitted.
- **Taskbar** is hidden, never terminated; restored on exit, crash (watchdog) or via `Explorer_Kurtar.bat` /
  `--restore`.
- **Network:** no telemetry. Network access happens only for opt-in features (widgets with the `net` permission
  limited to their declared HTTPS hosts, the Network Speed widget's ping, and the picture-of-the-day wallpaper,
  which is off by default).
- **Lua sandbox:** widgets and window scripts run with memory limits and declared permissions.
- **Unsigned binary:** verify `SHA256SUMS.txt` before running.
