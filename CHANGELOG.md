# Changelog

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
