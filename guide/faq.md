# FAQ

**Is Vigil free?**
Yes. Free for personal and commercial use. It is closed-source freeware; see [LICENSE.md](../LICENSE.md).
Some extra layouts, themes and widgets need a Pro license key: [what is free and what is Pro](../README.md#free-and-pro).

**I used a Glass/Classic layout or a theme from 0.7 that is now Pro. What happens?**
Without a key Vigil starts with the free default. Your files stay in place and work again once Pro is active.

**Is it open source?**
No. The core is closed source. This repository hosts releases, docs, the website and community templates.

**Does it replace or modify `explorer.exe`?**
No. Vigil never terminates or injects into `explorer.exe`. It hides the Windows taskbar while it runs and
restores it on exit. File Explorer keeps working normally.

**My taskbar disappeared and Vigil isn't running!**
Run `Explorer_Kurtar.bat` or `shell_ui.exe --restore`, or sign out and back in. See [SUPPORT.md](../SUPPORT.md).

**Why does SmartScreen / my antivirus warn me?**
The binary isn't code-signed yet, and shell tools use global keyboard/mouse hooks, which some heuristics flag.
Verify the SHA-256 checksum. A VirusTotal link is published with each release.

**Does it phone home?**
No telemetry, analytics or auto-update. Network is only used by features you turn on. See
[safety-and-hooks.md](safety-and-hooks.md#network).

**Does it work on Windows 10?**
Untested. It may work; please report results in Discussions.

**How much GPU/RAM does it use?**
Software renderer: 0% GPU, ~55.6 MB working set on the developer's machine. GPU renderer: ~2.2% GPU and
~195.6 MB on an Intel HD 530. Video wallpapers cost much more.

**Can I use my old YineYeniden settings?**
Yes. On first run `%APPDATA%\YineYeniden` is copied to `%APPDATA%\Vigil`; the old folder is left untouched.
`.yytheme` / `.yywidget` files can be imported.

**Can I write my own widgets?**
Yes, in Lua. See [theming-and-widgets.md](theming-and-widgets.md).

**Is the UI in English?**
English and Turkish are supported (*Settings → General → Dil / Language*).

**Does it support multiple monitors?**
Panels can be assigned per monitor in *Settings → Panels*.
