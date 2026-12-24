# Getting Started with Vigil

## Requirements
- Windows 11 x64. Vigil has only been tested on a trimmed Windows 11 26H1 so far; other builds and
  Windows 10 are untested. Please report your results.
- No installer, admin rights or Visual C++ runtime needed.

## 1. Download and verify
1. Download `Vigil_Portable.zip` and `SHA256SUMS.txt` from the [releases page](https://github.com/HanTayden/Vigil/releases).
2. In PowerShell, in the download folder:
   ```powershell
   (Get-FileHash .\Vigil_Portable.zip -Algorithm SHA256).Hash.ToLower()
   Get-Content .\SHA256SUMS.txt
   ```
   The two hashes must match.

## 2. First launch
1. Extract the zip to a folder you own (e.g. `C:\Tools\Vigil`).
2. Double-click `shell_ui.exe`. SmartScreen warns because the binary is unsigned: *More info → Run anyway*.
3. Settings are created in `%APPDATA%\Vigil\`. Bundled themes, layouts, widgets and sample scripts are copied to
   `Documents\Vigil\` if missing.

Trial mode that keeps the Windows taskbar visible:
```powershell
.\shell_ui.exe --keep-taskbar
```

## 3. Command-line flags

| Flag | What it does |
|---|---|
| `--keep-taskbar` | Don't hide the Windows taskbar for this session |
| `--restore` | Restore the taskbar and display gamma, then exit |
| `--self-test` | Run built-in diagnostics and print `[ OK ]` / failures |

## 4. Pick a language
*Settings → General → Dil / Language*: System Default, Türkçe or English. Most text changes instantly; a few
items update after restart.

## 5. Pick a layout
*Settings → Desktop layout*: **Tiling** is free; Glass, Classic / Modern, Centered, Floating Panel, Side Dock and Minimal are Pro.

## 6. Essential shortcuts

| Keys | Action |
|---|---|
| Ctrl+Q | Quit the shell cleanly (taskbar comes back) |
| Alt+Space / Alt+F2 | Runner |
| Win / Alt+F1 | Start menu |
| Win+= / Win+- / Win+0 | Magnifier in / out / off |
| Win+Q | Next activity |
| Right-click desktop | Add widget, Edit Mode, theme, wallpaper |

All shortcuts can be changed in *Settings → Shortcuts*.

## 7. Choose a renderer
*Settings → Efficiency → Renderer* (applies on next start):
- **Software (tiny-skia):** 0% GPU, lowest memory, no transparency/acrylic.
- **GPU (wgpu):** transparency and effects, uses some GPU.

## 8. Recovery
If anything goes wrong: double-click `Explorer_Kurtar.bat` or run `shell_ui.exe --restore`.
Logs: `%APPDATA%\Vigil\watchdog.log`.

## 9. Uninstall
Quit Vigil (Ctrl+Q), delete its folder, optionally delete `%APPDATA%\Vigil` and `Documents\Vigil`.
