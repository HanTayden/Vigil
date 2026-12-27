<p align="center">
  <img src="assets/banner.png" alt="Vigil — Lightweight Windows 11 & 10 Desktop Shell Replacement: Glass, Classic and Tiling Window Manager Layouts" width="100%">
</p>

<p align="center"><b>English</b> | <a href="README.tr.md">Türkçe</a></p>

# Vigil — Zero-Injection Windows Desktop Shell & Tiling Window Manager

**Customize and replace your Windows 11 or Windows 10 desktop environment without modifying `explorer.exe`.**

Vigil is a fast, portable **Windows desktop shell replacement** and **tiling window manager** written in Rust. It replaces the default desktop experience with custom panels, a macOS-style dock, an app launcher, BSP tiling, and desktop widgets—running as a standard user process with **no DLL injection** and **no telemetry**. Unlike invasive customization tools, the Windows taskbar is only hidden, never killed: **Ctrl+Q** restores it in ~365 ms; if Vigil crashes, a separate **watchdog** brings it back automatically, and `Explorer_Kurtar.bat` is included in the ZIP as a one-click failsafe.

<p align="center">
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HanTayden/Vigil?include_prereleases&label=Release"></a>
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/HanTayden/Vigil/total?label=Downloads"></a>
  <a href="https://github.com/HanTayden/Vigil/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/HanTayden/Vigil?label=Stars"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-Zero%20Injection-2ea44f">
  <img alt="Software Mode" src="https://img.shields.io/badge/Software%20Mode-0%25%20GPU-8250df">
  <img alt="Tests" src="https://img.shields.io/badge/Tests-584%20Passing-brightgreen">
</p>

- **Ultra-lightweight 0% GPU software renderer** (tiny-skia): ~55.6 MB RAM working set, 16.3 MB private. Optional GPU-accelerated wgpu mode enables acrylic transparency and blur.
- **7 desktop layouts**, **21 custom themes**, **49 desktop & panel widgets** (22 built-in + 27 sandboxed Lua), **7 window automation scripts**. See [Free and Pro](#free-and-pro)
- **12.7 MB portable Windows app**: no installer, no admin privileges required, **zero telemetry**. English & Turkish UI.
- **584 unit tests passing**, 53/53 built-in diagnostic self-checks (`shell_ui.exe --self-test`)
- **Free Windows desktop customization** for personal or commercial use (closed-source core). Optional Pro extras available via offline license key.

<!-- DROP REAL SCREENSHOTS HERE: assets/screenshots/hero.png (full desktop: panel + dock + widgets) -->

> **Status: 0.8.0-beta.** Tested primarily on a trimmed Windows 11 26H1 build so far, and the binary is
> **not code-signed**, so Windows SmartScreen will display a warning on first launch. **If you run stock Windows 10 or Windows 11, your
> [test report](https://github.com/HanTayden/Vigil/issues/new?template=bug_report.yml) is the most valuable contribution you
> can give this project.** Test safely with `shell_ui.exe --keep-taskbar`. See [Security & Transparency](#security--transparency).

---

## Download & Quick Start

1. Download **`Vigil_Portable.zip`** from the [latest GitHub release](https://github.com/HanTayden/Vigil/releases).
2. *(Recommended)* Verify the SHA-256 checksum against `SHA256SUMS.txt` (see [below](#verify-the-download)).
3. Extract the portable archive anywhere and launch **`shell_ui.exe`**. No installer, no administrator rights, and no Visual C++ redistributable needed.
4. Want to test this Windows shell replacement without hiding your native Windows taskbar? Run:

   ```powershell
   .\shell_ui.exe --keep-taskbar
