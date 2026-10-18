# CLAUDE.md

Agent notes for MVTS-Corp/WinGetAutoUpdate-Blocklist, the master WAU excluded apps list. Read README.md for the human overview.

## Layout

- `excluded_apps.txt` is the master list and is hand-maintained. WAU may read it directly, so it must contain only WinGet IDs: no `#` comments, no blank lines. Reasons live in the README table.
- Downstream: `HiddenMeadowFarm/WinGetAutoUpdate-Blocklist` merges this list daily (06:00 UTC) with no review. It fetches `excluded_apps.txt`, falling back to `blocklist.txt`. Treat every edit here as a production change.
- Every entry exists because WAU auto-updating it caused a real problem. Do not add, remove, or narrow entries (including wildcards) without the user's approval.
- A repo with the same name exists under HiddenMeadowFarm. Confirm the org before pushing. The `hiddenmeadowfarm` gh account is read-only here; use one with write access to MVTS-Corp.
- The local checkout lives on a NAS share, so git reports "dubious ownership". Use `git -c safe.directory=* ...` per command rather than changing global config.

## Gotchas (verified against WAU v2.12.0 source)

- WAU treats `WAU_ListPath` as a folder and requests `<WAU_ListPath>/excluded_apps.txt` (`Sources/Winget-AutoUpdate/functions/Test-ListPath.ps1`). The file name is not negotiable. A file URL in `WAU_ListPath` makes every run exit with `White/Black List doesn't exist` on PCs with no local copy. This caused the 2026-09/10 HMF outage; this repo used to publish `blocklist.txt`.
- raw.githubusercontent.com sends no `Last-Modified` header. Under Windows PowerShell 5.1, `[DateTime]$null` throws, so WAU falls into its catch path and re-downloads the list on every run. Edits reach PCs within about 5 minutes (raw cache).
- WAU's `Get-ExcludedApps` only trims lines; it does not strip `#` comments. Comments become bogus app IDs.
- The `Winget-AutoUpdate` scheduled task reports `LastTaskResult 0` even when WAU fails. Use `logs\error.txt` on the PC.
- If a scheduled workflow is ever added here, GitHub disables it after 60 days of repo inactivity. Add a keep-alive step that calls `PUT /repos/{repo}/actions/workflows/{file}/enable` with `permissions: actions: write` (HMF does this).
- WAU v3.x: before any client upgrades, re-verify that `Test-ListPath.ps1` still appends `/excluded_apps.txt`.
