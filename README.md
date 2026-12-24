<p align="center">
  <img src="assets/banner.png" alt="Vigil — Zero-Injection Windows Desktop Shell: Glass, Classic and Tiling layouts" width="100%">
</p>

<p align="center"><b>English</b> | <a href="README.tr.md">Türkçe</a></p>

# Vigil — Zero-Injection Windows Desktop Shell

**Rebuild your Windows desktop without touching `explorer.exe`.**

Vigil is a portable desktop shell written in Rust. It draws its own panels, dock, app drawer, tiling and widgets as a
normal user process, with no DLL injection and no telemetry. The Windows taskbar is hidden, not killed: **Ctrl+Q**
brings it back in ~365 ms; if Vigil crashes, a separate **watchdog** restores it, and `Explorer_Kurtar.bat` is
in the ZIP as a last resort.

<p align="center">
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HanTayden/Vigil?include_prereleases&label=Release"></a>
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/HanTayden/Vigil/total?label=Downloads"></a>
  <a href="https://github.com/HanTayden/Vigil/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/HanTayden/Vigil?label=Stars"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-Zero%20Injection-2ea44f">
  <img alt="Software Mode" src="https://img.shields.io/badge/Software%20Mode-0%25%20GPU-8250df">
  <img alt="Tests" src="https://img.shields.io/badge/Tests-584%20Passing-brightgreen">
</p>

- **0% GPU software mode** (tiny-skia): ~55.6 MB working set, 16.3 MB private. A wgpu mode adds transparency.
- **7 layouts**, **21 themes**, **49 widgets** (22 built-in + 27 sandboxed Lua), **7 window scripts**. See [Free and Pro](#free-and-pro)
- **12.7 MB portable ZIP**: no installer, no admin rights, **no telemetry**. English & Turkish UI.
- **584 unit tests passing**, 53/53 built-in self-checks (`shell_ui.exe --self-test`)
- **Closed-source core, free to use**, personal or commercial. Optional Pro extras with a license key.

<!-- DROP REAL SCREENSHOTS HERE: assets/screenshots/hero.png (full desktop: panel + dock + widgets) -->

> **Status: 0.8.0-beta.** Tested only on a trimmed Windows 11 26H1 build so far, and the binary is
> **not code-signed**, so SmartScreen will warn on first launch. **If you run stock Windows 10 or 11, your
> [test report](https://github.com/HanTayden/Vigil/issues/new?template=bug_report.yml) is the most useful thing you
> can give this project.** Start with `shell_ui.exe --keep-taskbar`. See [Security & Transparency](#security--transparency).

---

## Download & Quick Start

1. Download **`Vigil_Portable.zip`** from the [latest release](https://github.com/HanTayden/Vigil/releases).
2. *(Recommended)* Verify the checksum against `SHA256SUMS.txt` (see [below](#verify-the-download)).
3. Extract it anywhere and double-click **`shell_ui.exe`**. No installer, no admin rights, no Visual C++ runtime.
4. Want to try it without hiding the Windows taskbar? Run:

   ```powershell
   .\shell_ui.exe --keep-taskbar
   ```

5. Something wrong? Double-click **`Explorer_Kurtar.bat`** ("Explorer recovery") or run `shell_ui.exe --restore`.
   The taskbar and display gamma come back. `explorer.exe` is never killed.

**Language:** the UI ships in **English and Turkish**. Change it in *Settings → General → Dil / Language*
(System Default / Türkçe / English). System Default picks Turkish on Turkish Windows, English everywhere else.

Uninstall: delete the folder (and optionally `%APPDATA%\Vigil` and `Documents\Vigil`).

## Free and Pro

Vigil is free to use, personal or commercial. Some extras need a Pro license key (*Settings → License*, checked offline on
your PC; no account).

| | Free | Pro |
|---|---|---|
| Layouts | Tiling (BSP tiling) | Glass, Classic / Modern, Centered, Floating Panel, Side Dock, Minimal; column and grid tiling |
| Themes | 5 packs, plus any theme you make or install | 16 more packs |
| Color schemes | 2 | 3 more |
| Lua widgets | 22 | Network Graph, System Rings, Focus Map, Sky, Exchange Rate Chart |
| Everything else | Panels, dock, app drawer, runner, tray, Overview, Vigil Files, screen capture + OCR, window scripts, wallpapers | Hardware sensors (CPU/GPU load, temperature), day/night themes, accent color from the wallpaper, your own pictures on surfaces, experimental motion |

> **Coming from 0.7?** The Glass and Classic layouts and 16 of the theme packs are now Pro. If you use one of them without a
> key, Vigil starts with the free default and keeps your files.

## Why Vigil?

- **Zero injection.** Vigil does not inject DLLs into `explorer.exe` or any other process and does not patch
  system files. The Windows taskbar is only *hidden* while Vigil runs and is restored on exit, crash, or via the
  recovery script.
- **Portable.** One folder, one exe (static CRT). Settings live in `%APPDATA%\Vigil`, your themes, layouts,
  widgets and scripts in `Documents\Vigil`.
- **Light when you want it.** A software renderer (tiny-skia) mode uses **0% GPU**; the GPU mode (wgpu) is there
  when you want transparency and effects.
- **Hackable.** Layouts and themes are plain TOML; widgets and window scripts are sandboxed Lua.
- **Safety net built in.** A watchdog process restores the taskbar if the UI freezes or crashes, and a Safe Mode
  kicks in after repeated abnormal exits.

## Verified Metrics

Measured with 0.7.0-beta on the developer's machine (trimmed Windows 11 26H1, Intel HD 530); not re-measured for 0.8.0.
Your numbers will differ.

| Scenario | CPU | GPU | Memory |
|---|---|---|---|
| Software renderer (tiny-skia), idle | — | **0%** | ~55.6 MB working set (16.3 MB private) |
| GPU renderer (wgpu), Intel HD 530 | — | ~2.2% | ~195.6 MB working set |
| HD/4K MP4 video wallpaper | 20–37% | 10–25% avg (27–67% peak) | — |

Notes:
- The software renderer has **no transparency / acrylic** effects. That is the trade-off for 0% GPU.
- wgpu idle at 0 FPS needs a calmer, PID-filtered re-measurement; treat the wgpu number as preliminary.
- Video wallpapers are the expensive feature; static or scene wallpapers are much cheaper.

## Core Features

<!-- DROP REAL SCREENSHOTS HERE: assets/screenshots/panels-dock.png, assets/screenshots/launcher.png -->

- **Panels & Dock:** any number of panels on any edge; full width, fit-to-content (dock) or custom; auto-hide,
  floating and "dodge windows" visibility; per-panel styles. Panels step aside for full-screen video and games.
- **Start menu / App Drawer** with categories, favorites, recent documents, places and power actions.
- **Runner** (Alt+Space / Alt+F2): launch apps, find windows, calculator, web search prefixes, plugin providers.
- **Overview** of windows and virtual desktops, live-preview Alt+Tab switcher.
- **Tiling window management** with rules (per exe / window class / title regex), workspaces and floating exceptions.
- **Widgets on the desktop and in panels:** Lua widgets show a one-line summary in a panel and open the full card on click.
  Desktop widget backgrounds can be made fully transparent. **Edit Mode** places everything; 22 built-in widgets.
- **Clipboard History**, **Screen Capture + OCR**, on-screen displays for volume / brightness.
- **Vigil Files:** a dual-pane file manager (optional Win+E) with drag and drop, undo, preview and the Windows right-click menu.
- **Wallpapers:** static, scenes, video (MP4) and optional picture of the day.
- **Accessibility:** magnifier (Win+= / Win+-), night light, cursor schemes.
- **Fully remappable shortcuts** (Settings → Shortcuts).

## Community Themes & Widgets

<!-- DROP REAL SCREENSHOTS HERE: assets/screenshots/themes.png -->

The release package contains:

| Content | Count | Format |
|---|---|---|
| Theme packs | 21 (5 free) | `themes\*.theme.toml` (installable/exportable as `.vgtheme`) |
| Bundled Lua widgets | 27 (22 free) | `widgets\vg_*\` (installable/exportable as `.vgwidget`) |
| Sample window scripts | 7 | `scripts\*.lua` (off by default) |
| Preset layouts | 7 (Tiling is free) | `layouts\*.layout.toml` |

Plus 5 built-in color presets in *Settings → Appearance & Theme*.

Widgets run in a sandboxed Lua runtime with a memory cap and declared permissions (`net`, `storage`, …).
A widget that wants network access must list the exact HTTPS hosts it talks to, and you see that list before
installing. Share your creations in the [Plugin Showcase](https://github.com/HanTayden/Vigil/issues/new?template=plugin_showcase.yml).
`.vgwidget` / `.vgtheme` packages belong to their authors.

See [guide/theming-and-widgets.md](guide/theming-and-widgets.md).

## Common Questions

| Question | Answer |
|---|---|
| **Is an unsigned exe safe?** | v0.8.0-beta isn't code-signed yet, so the SmartScreen warning is expected. Verify the ZIP with `SHA256SUMS.txt` and run `shell_ui.exe --self-test` to see the 53 diagnostic checks on your own machine. |
| **Is it a keylogger?** | It uses two low-level hooks: the keyboard hook only matches your shortcuts, the mouse hook only detects a right-click on the empty desktop. Keystrokes are never stored, logged or sent. See [guide/safety-and-hooks.md](guide/safety-and-hooks.md). |
| **Will I lose my taskbar?** | No. The Windows taskbar is only hidden: Ctrl+Q brings it back in ~365 ms, and the watchdog restores it if Vigil crashes. `Explorer_Kurtar.bat` in the ZIP does the same in one click. |
| **Why use it if it isn't open source?** | The core is closed source but free for personal and commercial use (some extras are Pro), with documented hooks and network behaviour. The themes and widgets you make are open files that belong to you. |

## Security & Transparency

### SmartScreen
The binary is **unsigned** (no code-signing certificate yet). Windows SmartScreen will show
"Windows protected your PC". Click *More info → Run anyway* only if the checksum matches.

### Verify the download
```powershell
(Get-FileHash .\Vigil_Portable.zip -Algorithm SHA256).Hash.ToLower()
```
Compare the output with the line in `SHA256SUMS.txt` from the same release.

### Keyboard & mouse hooks
Vigil installs two **low-level hooks** on its own thread, inside its own process (no DLL injection):
- `WH_KEYBOARD_LL`: global shortcuts (Win key, Alt+Space, Win+=, …). Key events are not logged or sent anywhere.
- `WH_MOUSE_LL`: detects a right-click on the empty desktop to open Vigil's desktop menu.

Details: [guide/safety-and-hooks.md](guide/safety-and-hooks.md).

### Network & telemetry
**No telemetry, no analytics, no auto-update, no account.** The shell itself makes no network requests unless
you enable a feature that needs one:
- Lua widgets with the `net` permission, limited to the HTTPS hosts in their manifest. Bundled ones:
  Weather and Sky (`api.open-meteo.com`), Exchange Rate Chart (`api.frankfurter.dev`), Currency & Crypto (`api.frankfurter.app`, `api.frankfurter.dev`,
  `api.coingecko.com`), Headline Reader RSS (`feeds.bbci.co.uk`, `aa.com.tr`, `hnrss.org`).
- Network Speed widget: an ICMP ping to `1.1.1.1` while the widget is shown.
- Picture of the day wallpaper (**off by default**): Bing, NASA APOD or Wikimedia.
- Runner web-search prefixes (`gg:`, `wp:`, `yt:`, `ddg:`) only open your browser.

### VirusTotal
<!-- VIRUSTOTAL LINK: add the real scan URL for this release's Vigil_Portable.zip here. -->
A VirusTotal scan link will be added here for each release.

## Known Limitations

- Beta software. Tested only on a trimmed Windows 11 26H1; **Windows 10 and other Windows 11 builds are untested**.
- Unsigned binary → SmartScreen warning.
- Software renderer: no transparency, acrylic or blur.
- Video wallpapers cost noticeable CPU/GPU.
- Fan speed can't be read on Windows without a vendor driver.
- Elevated (admin) windows are not styled or managed.
- Closed-source core: issues and ideas are welcome, code PRs to the core are not possible.

## Roadmap

| Version | Focus |
|---|---|
| **0.7.0-beta** | First public beta, EN/TR UI, portable package |
| **0.8.0-beta** (now) | New layouts, themes and widgets, Pro extras, full English UI, many fixes |
| **0.9.0-rc** | Stability, performance re-measurements, widget/theme API freeze |
| **1.0.0** | Stable release, code signing (if feasible) |

## Community

- 🐞 [Report a bug](https://github.com/HanTayden/Vigil/issues/new?template=bug_report.yml)
- 💡 [Request a feature](https://github.com/HanTayden/Vigil/issues/new?template=feature_request.yml)
- 🎨 [Show off a theme/widget](https://github.com/HanTayden/Vigil/issues/new?template=plugin_showcase.yml)
- 💬 [Discussions](https://github.com/HanTayden/Vigil/discussions)

Read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [SECURITY.md](SECURITY.md)
and [SUPPORT.md](SUPPORT.md). Guides: [Getting started](guide/getting-started.md) ·
[FAQ](guide/faq.md) · [Comparison](guide/comparison.md).

## License

Vigil is **closed-source freeware**: free to download and use, personal or commercial. Pro extras need a license key. Redistribution of
modified binaries and reverse engineering are not permitted. See [LICENSE.md](LICENSE.md).
