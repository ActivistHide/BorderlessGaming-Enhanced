# Changelog

All notable changes to **Borderless Gaming — Enhanced** are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).
Fork history starts at 9.6.0; versions before that are upstream 9.5.x releases.

## [Unreleased]

### Added

### Changed

### Fixed

## [9.6.2] — 2026-12-04

### Added
- Code-signed installer (self-signed cert, timestamped) — SmartScreen no longer blocks repeat launches.
- `--diagnostics` bundle: engine log, window enumeration, DPI/monitor map, auto-redacted paths.

### Fixed
- Restore-on-exit could leave a monitor at the game resolution when the process was killed during a display-mode change.
- Tray icon vanished after an Explorer restart.

### Changed
- Hook latency reporting moved to the Diagnostics panel; the toast no longer prints timing.

## [Unreleased]

### Added

### Changed

### Fixed

## [9.6.1] — 2026-11-22

### Added
- Export / import of rule bundles (`.bgr`) for portable use and bug reports.
- Warning banner when a rule targets an exe that no longer exists.

### Fixed
- DPI scaling was applied after resize on 150 % desktops, producing a 1-frame blur.
- `--toggle --pid` ignored the profile's monitor pin.

## [Unreleased]

### Added

### Changed

### Fixed

## [9.6.0] — 2026-11-09

First Enhanced release. Upstream engine baseline: 9.5.9.

### Added
- Rule engine: automatic match on process start by path, hash or launch arguments.
- Profile editor: resolution, window mode, monitor pin, HDR, DPI, frame cap, hotkey.
- Multi-monitor pinning by device ID (survives replug and driver reinstall).
- HDR10 passthrough for HDR-capable titles.
- Anti-cheat safe mode (EAC / BattlEye): automatic apply disabled, manual hotkey kept.
- Full command line (`--profile`, `--toggle`, `--export`, `--import`, `--autostart`).
- First-run import of `Favorites.txt` from upstream, entries flagged as manual.
- Restore-desktop watchdog with 3 s crash recovery.
- Dark UI, tray quick-switch, per-game hotkeys.
- Portable mode: profiles stored next to the executable, nothing in the registry.

### Changed
- Engine now waits for the first swapchain before resizing (1 800 ms default, configurable).
- `F4` global toggle kept for muscle memory, new default is `Ctrl + Alt + B`.

### Removed
- Obsolete “steam overlay” workaround from 2019.
- 32-bit build (x64 only from this version).

## Upstream baseline (inherited)

* 9.5.9 — 2023-08-14 — crash fix on multi-GPU laptops.
* 9.5.8 — 2023-03-02 — Windows 11 22H2 compatibility.
* 9.5.7 — 2022-10-19 — DWM API refresh.
