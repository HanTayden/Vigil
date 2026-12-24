# Theming & Widgets

## What ships in the package

| Content | Count | Location |
|---|---|---|
| Theme packs | 21 (5 free, 16 Pro) | `themes\*.theme.toml` |
| Lua widgets | 27 (22 free, 5 Pro) | `widgets\vg_*\manifest.toml` + `widget.lua` |
| Window scripts | 7 | `scripts\*.lua` (disabled by default) |
| Preset layouts | 7 | `layouts\*.layout.toml`: Tiling (free); Glass, Classic / Modern, Centered, Floating Panel, Side Dock, Minimal (Pro) |
| Built-in widgets | 22 | Start, Open Windows, System Tray, Clock, Media, Workspaces, … |

Bundled Lua widgets: Weather, Media Player, Pomodoro, Quick Notes, World Clock, Network Speed, Disk Health,
Heat & Load Summary, Currency & Crypto, Headline Reader (RSS), Quote of the Day, Daylight & Night Light,
Habit Tracker, Stopwatch & Counters, Countdown, Moon Phase, Year Progress, Water Tracker, Time Rings, To-Do, Breathe,
Word Clock. Pro: Network Graph, System Rings, Focus Map, Sky, Exchange Rate Chart.

Themes, layouts and widgets that you make or install yourself are never locked.

## Themes
- Quick tweaks: *Settings → Appearance & Theme* (accent color, panel style, material, opacity, corners, borders).
- Theme packs: folders under `Documents\Vigil\themes\<name>\theme.toml`, optionally with textures (9-slice).
  Saved changes apply live within about a second.
- Share: *Export as Package (.vgtheme)*. A package can contain a manifest + preview, layout (+ Lua hook),
  theme + textures, cursor scheme and the plugins it uses.
- Install: *Load .vgtheme Package*. Legacy `.yytheme` files are read-only imports.

## Layouts
Layouts are TOML files in `Documents\Vigil\layouts\`. Export/import them from the Studio section. Panels have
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

- `view()` returns the full card. The optional `panel_view()` returns a one-line version for panels; clicking it opens the card.
- Drawing helpers: `ui.ring`, `ui.chart` (line, area, bars), `ui.heat` (heat map) and `ui.meter` (range bar).
- Desktop cards: right-click → *Hide / Show Background*, or set *Background visibility* in the widget's settings.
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
