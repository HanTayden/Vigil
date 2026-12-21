# Theming & Widgets

## What ships in the package

| Content | Count | Location |
|---|---|---|
| Theme packs | 13 | `themes\*.theme.toml` |
| Lua widgets | 14 | `widgets\vg_*\manifest.toml` + `widget.lua` |
| Window scripts | 7 | `scripts\*.lua` (disabled by default) |
| Preset layouts | 3 | `layouts\*.layout.toml`: Classic / Modern, Glass, Tiling |
| Built-in panel widgets | 20 | Start, Open Windows, System Tray, Clock, Media, Workspaces, … |

Bundled Lua widgets: Weather, Media Player, Pomodoro, Quick Notes, World Clock, Network Speed, Disk Health,
Heat & Load Summary, Currency & Crypto, Headline Reader (RSS), Quote of the Day, Daylight & Night Light,
Habit Tracker, Stopwatch & Counters.

## Themes
- Quick tweaks: *Settings → Appearance & Theme* (accent color, panel style, material, opacity, corners, borders).
- Theme packs: folders under `%APPDATA%\Vigil\themes\<name>\theme.toml`, optionally with textures (9-slice).
  Saved changes apply live within about a second.
- Share: *Export as Package (.vgtheme)*. A package can contain a manifest + preview, layout (+ Lua hook),
  theme + textures, cursor scheme and the plugins it uses.
- Install: *Load .vgtheme Package*. Legacy `.yytheme` files are read-only imports.

## Layouts
Layouts are TOML files in `%APPDATA%\Vigil\layouts\`. Export/import them from the Studio section. Panels have
an edge, monitor, height, width mode (full / fit / custom), alignment, visibility and zones (start / center /
end) with widgets.

## Lua widgets
A widget is a folder with `manifest.toml` and `widget.lua`:

```toml
id = "user.hello"
name = "Hello"
name_en = "Hello"            # optional English name
version = "1.0.0"
author = "you"
description = "My first widget"
description_en = "My first widget"   # optional English description
entry = "widget.lua"
min_shell = "0.1.0"
permissions = ["storage"]    # e.g. "net", "storage"
# hosts = ["api.example.com"]   # required for "net": HTTPS hosts only
```

- `config` entries in the manifest generate a settings form automatically (*Edit Mode → Settings*), read in
  Lua with `config.get(key)`.
- Memory is capped per widget; scripts larger than 256 KiB are rejected.
- Package as `.vgwidget` from the Widget Explorer (*⇪ Export as .vgwidget*); install with
  *Install .vgwidget from File…*. The permissions and hosts are shown before installing.

The full Lua widget API and window-script API are documented in the `README.md` inside the release zip.

## Window scripts
Lua scripts that react to window events (e.g. `on_window_created`) and can tile/move windows (`wm.tile`, …).
Enable them in *Settings → Window Scripts*. The 7 samples are disabled by default.

## Sharing
Post your theme or widget with the [Plugin Showcase form](https://github.com/HanTayden/Vigil/issues/new?template=plugin_showcase.yml).
Your content stays yours; state its license.
