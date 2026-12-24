# Changelog

## 0.8.0-beta

### Changed
- **Free and Pro.** Tiling layout, panels, dock, app drawer, tray, Vigil Files, 5 themes, 2 color schemes and 22 Lua widgets are
  free. Pro (license key, checked offline): 6 more layouts, column/grid tiling, 16 more themes, 3 more color schemes, 5 widgets,
  hardware sensors, day/night themes, accent color from the wallpaper, your own pictures on surfaces, experimental motion.
  A locked layout or theme from 0.7 falls back to the free default; your files are kept.
- Themes, layouts, widgets and scripts now live in `Documents\Vigil`. Old content is copied once; the old folder is not deleted.
- Settings reorganized: four groups with search, small previews for layouts and themes, plainer wording.
- The English UI is complete, including errors, notifications and bundled widgets.

### Added
- **Layouts:** Centered, Floating Panel, Side Dock, Minimal. **Themes:** 8 more, 21 in total.
- **15 widgets:** analog clock, month calendar, countdown, moon phase, year progress, water tracker, Time Rings, To-Do, Breathe,
  Word Clock; Pro: Network Graph, System Rings, Focus Map, Sky, Exchange Rate Chart.
- **Lua widgets in panels:** a one-line summary; click it to open the full card.
- **Transparent widget backgrounds:** only the background, texture and border fade; text and drawings stay.
- Widget API: `ui.ring`, `ui.chart`, `ui.heat`, `ui.meter`, `panel_view()`, `ui.tr`.
- Undo for layout, theme, color and picture changes; recovery of overwritten layouts.
- Vigil Files: drag and drop, undo, address bar, preview, thumbnails, the Windows right-click menu.
- Vertical panels stack icons, workspaces, tray and clock. Tray icons can be reordered and hidden.
- Video and dynamic wallpapers pause while windows cover the desktop.

### Fixed
- Panels no longer stay on top of full-screen video, presentations or games.
- The Network Speed widget no longer turns itself off when ping gets no reply.
- The Windows Start menu no longer pops up when you press Win.
- Desktop widgets no longer come to the front when you select a window.
- The Windows taskbar no longer reappears by itself after short stalls.
- Crowded panels no longer cut off icons, clock or tray; Store apps show their own icons.
- The app drawer, search, clipboard history and Overview accept typing right away.
- Multi-monitor changes rebuild the layout; hooks disabled by Windows are reinstalled.

## 0.7.0-beta — First public beta

### Added
- **English / Turkish UI.** *Settings → General → Dil / Language* (System Default / Türkçe / English).
  System Default follows the Windows display language (Turkish → Turkish, anything else → English).
  Translated: context menus, Start menu / App Drawer, Runner, Overview, Clipboard History, Screen Capture + OCR,
  on-screen displays, Vigil Files, Settings tabs and main controls, startup/recovery messages.
  Some secondary screens are still partly Turkish.
- Optional English names/descriptions for bundled widgets (`name_en` / `description_en` in the manifest).
- Bilingual `BENI_OKU.txt` (readme) and `Explorer_Kurtar.bat` (recovery script).

### Changed
- Version scheme moved to `0.7.0-beta` (previously "0.1 Public Preview").
- Product renamed to **Vigil** (formerly YineYeniden). On first run, `%APPDATA%\YineYeniden` is **copied** to
  `%APPDATA%\Vigil`; the old folder is never deleted. Old `.yytheme` / `.yywidget` files can still be imported.
- Community `.vgwidget` / `.vgtheme` packages work in the free tier.

### Fixed
- Single-instance lock: a second launch exits cleanly without touching anything.
- No false recovery before the first heartbeat.
- Sign-out / `taskkill` (WM_QUERYENDSESSION, WM_ENDSESSION, WM_CLOSE) performs a clean shutdown; closing a child
  window (Settings, Files, flyouts) no longer quits the shell.
- Idle rendering: the UI no longer redraws while idle (0 frames when nothing changes).
