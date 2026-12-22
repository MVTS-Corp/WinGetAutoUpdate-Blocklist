README.md v1.4.0 (Last Rev: 2026-12-22)

# WinGetAutoUpdate-Blocklist (MVTS-Corp Master List)

## Overview

The master WinGet-AutoUpdate (WAU) excluded apps list for MVTS clients. Apps on this list are never auto-updated by WAU.

Clients use it in one of two ways:

- **Directly.** WAU on the PC downloads this list. Set `WAU_ListPath` to the folder URL below.
- **Merged downstream.** A client repo merges this list with its own entries and publishes the result. Example: `HiddenMeadowFarm/WinGetAutoUpdate-Blocklist` (HMF), which rebuilds daily at 06:00 UTC.

**Edits here are production changes.** They reach downstream clients within a day, and direct clients within about 5 minutes, with no review step.

## Files

| File | Purpose |
|------|---------|
| `excluded_apps.txt` | The master list. One WinGet ID per line; `*` wildcards allowed. The name is fixed by WAU and must not change. **No `#` comments or blank lines**, because WAU reads this file directly and does not strip them. Record reasons in the table below instead. |

### Why Each App Is Blocked

Every entry is here because WAU auto-updating it caused a problem. Do not remove an entry without recording why.

| Entry | Reason |
|-------|--------|
| `Microsoft.Edge*` | Updated by other means (Active Directory, Microsoft 365, RMM). |
| `Mozilla.Firefox*` | Updated by other means (Active Directory, RMM). |
| `Google.Chrome*` | Updated by other means (Active Directory, RMM). |
| `Mozilla.MaintenanceService` | WAU failed trying to update it (`143.0.4` to `149.0.2rc1` confirmed in `2026-04-15` `updates.log`), creating log noise. It has no package in the winget source today. |
| `Microsoft.AdministrativeTemplates` | Same as Maintenance Service: repeated failed updates and log noise. |
| `Mobatek.MobaXterm` | Licensing. WAU installed the Home edition over Professional, downgrading the license. Updated manually a few times a year. |
| `RaspberryPiFoundation.RaspberryPiImager` | WinGet reports the installed version with a leading `v` (for example `v2.1.0`) while the manifest uses `2.1.0`. WAU's `Confirm-Installation` check fails on the prefix mismatch, causing repeated install retries and false update-failure alerts. |
| `Synology.*` | Synology applications have their own built-in updater and conflict with WinGet updates (for example MSI error 1603 on `Synology.DriveClient` when upgrading over an exe-installed build). |
| `EclipseAdoptium.Temurin.*` | Patch releases install side-by-side and report a different installed version format than the WinGet manifest (for example `11.0.33.10001` versus `11.0.33.101`). WAU's `Confirm-Installation` check fails on the mismatch, causing repeated install retries and false update-failure alerts. |
| `AgileBits.1Password` | Built-in auto-updater conflicts with WAU updates. Exact ID used so `AgileBits.1Password.CLI` is not blocked. |

Removed on 2026-12-22: `Mozilla.Thunderbird` and `Mozilla.VPN`, as a trial because no original reason was recorded. If auto-updating either causes an issue, add it back with the reason.

Known wildcard side effects, under review:

- `Microsoft.Edge*` also blocks `Microsoft.EdgeWebView2Runtime` (a shared runtime many apps depend on) and `Microsoft.EdgeDriver`.
- `Google.Chrome*` also blocks `Google.Chrome.EXE`, the Beta/Dev/Canary channels, and `Google.ChromeRemoteDesktopHost` (a security concern wherever it is deployed).

## Quick Start

### Block An App For All MVTS Clients

1. Find the exact ID: `winget search --id <Publisher.App>`.
2. Add it on its own line in `excluded_apps.txt`. No comments, no blank lines.
3. Add a row to the "Why Each App Is Blocked" table above.
4. Commit to `main`, and add a CHANGELOG.md entry.

Downstream repos refuse to publish if this list is empty or contains an invalid WinGet ID, so a typo stops their updates until fixed.

### Block An App For One Client Only

Add it to that client's own repo (for HMF, `custom_blocklist.txt` in `HiddenMeadowFarm/WinGetAutoUpdate-Blocklist`), not here.

## After Install Configuration

WAU policy (GPO or registry) for a client that uses this list directly:

| Setting | Value |
|---------|-------|
| `WAU_ListPath` | `https://raw.githubusercontent.com/MVTS-Corp/WinGetAutoUpdate-Blocklist/main` |
| `WAU_UseWhiteList` | `0` (blacklist mode) |

`WAU_ListPath` must be the **folder**, with no file name on the end. WAU always appends `/excluded_apps.txt` itself. A file URL such as `.../main/blocklist.txt` makes WAU request `.../main/blocklist.txt/excluded_apps.txt`, which 404s.

Check the value a PC actually reads:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Romanitho\Winget-AutoUpdate" | Select-Object WAU_ListPath, WAU_UseWhiteList
```

## Troubleshooting

### Logs

- `C:\Program Files\Winget-AutoUpdate\logs\updates.log` - main WAU log.
- `C:\Program Files\Winget-AutoUpdate\logs\error.txt` - present only when the last run failed. This is the real failure signal: the `Winget-AutoUpdate` scheduled task reports `LastTaskResult 0` even when WAU fails.

### Health Check (PowerShell As Admin)

```powershell
Start-ScheduledTask -TaskName "Winget-AutoUpdate-Policies"
Start-ScheduledTask -TaskName "Winget-AutoUpdate"
Test-Path "C:\Program Files\Winget-AutoUpdate\logs\error.txt"
Select-String "Black List config|Critical" "C:\Program Files\Winget-AutoUpdate\logs\updates.log" | Select-Object -Last 3
```

Healthy: `error.txt` is `False`, and the most recent line is `WAU uses Black List config`.

### Common Errors

| Log message | Cause |
|-------------|-------|
| `Couldn't reach/find/compare/copy from ...` followed by `Critical: White/Black List doesn't exist, exiting...` | `<WAU_ListPath>/excluded_apps.txt` returned an error and the PC has no local copy. Check that `WAU_ListPath` is the folder URL, not a file URL. |
| `PATH must end with a Directory, not a File...` | `WAU_ListPath` ends in a `*_apps.txt` file name. Remove it. |
