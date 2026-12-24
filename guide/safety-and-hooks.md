# Safety, Hooks & Network

This page explains exactly what Vigil does to your system, so you can decide whether to trust it.

## No injection
- Vigil runs as a normal user process (`shell_ui.exe`). It does **not** inject DLLs into `explorer.exe` or any
  other process and does not patch system files or the registry for shell replacement.
- The Windows taskbar is **hidden**, never killed. `explorer.exe` keeps running (File Explorer, tray icons,
  notifications all keep working).
- Elevated (administrator) windows are never touched.

## Restore paths
The taskbar comes back when:
1. you quit Vigil (Ctrl+Q, or sign-out / shutdown);
2. Vigil panics: a panic hook restores it;
3. the UI freezes or the process dies: a separate **watchdog** process notices missing heartbeats and restores it;
4. you run `Explorer_Kurtar.bat` or `shell_ui.exe --restore`.

After repeated abnormal exits Vigil starts in **Safe Mode** (minimal features) so you can fix settings.

## Low-level hooks

| Hook | Where | Purpose |
|---|---|---|
| `WH_KEYBOARD_LL` | Vigil's own hotkey thread (`win32_bridge::hotkeys`) | Global shortcuts: Win key / Start, Alt+Space, magnifier, Alt+Tab switcher, user-defined shortcuts |
| `WH_MOUSE_LL` | Same thread (`win32_bridge::desktop_menu`) | Detects a right-click on the **empty desktop** to show Vigil's desktop menu |

- Hooks run inside Vigil's process (low-level hooks don't load into other processes).
- Keystrokes are only compared against your shortcut table. They are **never stored, logged or transmitted**.
- Callbacks are kept short so system input isn't slowed down.

## Network
Vigil has **no telemetry, analytics, crash upload, account or auto-update**. It only uses the network for
features you explicitly use:

| Feature | Default | Destination |
|---|---|---|
| Weather and Sky widgets | off until added | `api.open-meteo.com` |
| Currency & Crypto widget | off until added | `api.frankfurter.app`, `api.frankfurter.dev`, `api.coingecko.com` |
| Exchange Rate Chart widget | off until added | `api.frankfurter.dev` |
| Headline Reader (RSS) widget | off until added | `feeds.bbci.co.uk`, `aa.com.tr`, `hnrss.org` |
| Network Speed widget | off until added | ICMP ping to `1.1.1.1` |
| Picture-of-the-day wallpaper | **off** | Bing, NASA APOD or Wikimedia (your choice) |
| Runner web prefixes (`gg:`, `wp:`, `yt:`, `ddg:`) | on demand | opens your default browser |

HTTP requests go through WinHTTP, **HTTPS only**, with size limits and a ~15 s timeout.
Lua widgets can only reach hosts listed in their manifest (`hosts = [...]`) and only with the `net`
permission, which is shown to you before installing a `.vgwidget`.

## Lua sandbox
Widgets and window scripts run in a restricted Lua runtime: no arbitrary file or process access, a memory cap
per plugin, and only the host APIs granted by their declared permissions.

## Files Vigil writes
- `%APPDATA%\Vigil\`: settings (`prefs.json`, `layout.json`, `theme.json`, …), logs.
- `Documents\Vigil\`: your themes, layouts, widgets and scripts.
- Folder icon changes in Vigil Files back up `desktop.ini` as `desktop.ini.vigil-bak`.
