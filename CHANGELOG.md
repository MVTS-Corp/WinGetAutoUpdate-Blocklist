# Changelog

All notable changes to this repo are documented here. Newest first.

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
