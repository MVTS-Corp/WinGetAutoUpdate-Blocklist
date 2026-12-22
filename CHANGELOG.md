# Changelog

All notable changes to this repo are documented here. Newest first.

## [2.4.0] - 2026-12-22

### Removed
- `Mozilla.Thunderbird` and `Mozilla.VPN` from `excluded_apps.txt`, as a trial because no original reason was recorded.

### Changed
- Updated `README.md` (`v1.4.0`) to record the trial removals and confirm the `Mozilla.MaintenanceService` failure from `2026-04-15` WAU logs.

## [2.3.0] - 2026-12-22

### Added
- `AgileBits.1Password` to `excluded_apps.txt` (built-in auto-updater conflicts with WAU; exact ID used to avoid blocking `AgileBits.1Password.CLI`).

## [2.2.0] - 2026-12-20

### Added
- `EclipseAdoptium.Temurin.*` to `excluded_apps.txt` (side-by-side installs and version string mismatch between installed build and WinGet manifest cause WAU `Confirm-Installation` to falsely fail and retry 3 times).

## [2.1.0] - 2026-12-20

### Added
- `RaspberryPiFoundation.RaspberryPiImager` to `excluded_apps.txt` (leading `v` in installed version string causes WAU `Confirm-Installation` to falsely fail and retry 3 times).
- `Synology.*` to `excluded_apps.txt` (Synology applications use their own updater and conflict with WinGet, including MSI error 1603 on `Synology.DriveClient`).

## [2.0.0] - 2026-10-18

### Changed
- Renamed `blocklist.txt` to `excluded_apps.txt`, contents unchanged (8 entries). WAU treats `WAU_ListPath` as a folder and always requests `<WAU_ListPath>/excluded_apps.txt`, so the old name could not be used directly. Clients that use this list directly must set `WAU_ListPath` to `https://raw.githubusercontent.com/MVTS-Corp/WinGetAutoUpdate-Blocklist/main`.
- Added a trailing newline to the list file.

### Added
- README.md (including the reasons for each entry), CLAUDE.md, CHANGELOG.md.

### Removed
- Stale branch `claude/adoring-volta-c2mvzk`, an earlier unmerged attempt at the same rename.

## [1.0.0] - 2026-04-27

### Added
- Initial master list `blocklist.txt`.
