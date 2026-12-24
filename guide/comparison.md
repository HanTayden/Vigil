# How Vigil Compares

An honest, high-level comparison with common ways to customize the Windows desktop. Other tools change over
time; check their own docs. Corrections are welcome.

| | Vigil | Taskbar tweakers (patch/hook explorer) | Classic shell replacements | Widget/skin engines |
|---|---|---|---|---|
| Replaces taskbar/panels | ✅ own panels & dock | modifies existing taskbar | ✅ | ❌ (overlays only) |
| Injects into `explorer.exe` | ❌ never | often | varies | usually not |
| Windows taskbar on exit/crash | restored (watchdog) | n/a | varies | n/a |
| Start menu / launcher | ✅ App Drawer + Runner | varies | ✅ | ❌ |
| Tiling window manager | ✅ built in | ❌ | rarely | ❌ |
| Widgets | ✅ sandboxed Lua | ❌ | varies | ✅ (their own language) |
| 0% GPU mode | ✅ software renderer | n/a | varies | varies |
| Portable | ✅ single folder | varies | varies | varies |
| Telemetry | ❌ none | varies | varies | varies |
| Source | closed, free (optional Pro) | varies | varies | varies |

## When Vigil is a good fit
- You want a fully custom desktop (panels, dock, launcher, widgets) **without** patching Explorer.
- You like plain-text config (TOML) and scripting (Lua).
- You run low-power hardware and want a 0% GPU option.

## When it isn't (yet)
- You need a signed, enterprise-tested product.
- You only want small tweaks to the stock taskbar.
- You need tested Windows 10 support. Vigil is so far only tested on a trimmed Windows 11 26H1.
