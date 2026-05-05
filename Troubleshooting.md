# Troubleshooting

## `scripts\install-all.ps1` says `TESTSIGNING is OFF`

Cause:

- driver install path expects local test-signed package

Fix:

```powershell
bcdedit /set testsigning on
```

Reboot, then run installer again from elevated PowerShell.

## Driver installs but app cannot connect

Symptoms:

- `VirtuaCam.exe` shows driver connection failure
- `DriverBridge` reports device not found

Checks:

1. confirm `.\scripts\install-all.ps1` finished successfully
2. confirm `output\avshws.inf`, `output\avshws.sys`, and `output\avshws.cat` exist
3. confirm `ROOT\AVSHWS` device was created and status is OK
4. confirm test certificate import was not skipped unless already trusted

Project-specific detail:

- `DriverBridge` looks for video input device that supports custom property set `{CB043957-7B35-456E-9B61-5513930F4D8E}`.

## `VirtuaCam.exe` launches but no frames appear

Checks:

1. choose source in tray menu
2. verify corresponding `VirtuaCamProcess.exe` child process launched for camera or capture modes
3. verify target app selected virtual camera device
4. try another source mode to narrow whether issue is producer-side or driver-side

Relevant source behavior:

- window capture uses Windows Graphics Capture
- camera passthrough uses Media Foundation source reader
- driver input expects `1280x720` packed `BGR24`
- the driver can show a default blue fallback until a live user-mode frame arrives
- a proof only passes when screenshot content shows the selected source, not merely a live camera track
- aspect-ratio settings fit content inside the fixed `1280x720` frame; black padding is expected for portrait or non-16:9 ratios

## Window capture does not start

Checks:

1. confirm selected window still exists
2. reselect window from tray menu
3. avoid stale handles from windows that already closed

Current app behavior:

- `App.cpp` explicitly rejects null or stale `HWND` values before launch.

## Camera selection wrong or unstable

Current design:

- UI caches DirectShow camera device paths
- producer prefers `--device-path` over camera index fallback

If selection looks wrong:

1. reopen tray menu so device list refreshes
2. select by current camera name again
3. test whether device path changed because hardware was unplugged or re-enumerated

## Tray settings do not persist

Current settings path:

```text
%LOCALAPPDATA%\VirtuaCam\settings.ini
```

Settings stored there include:

- PIP top-left, top-right, and bottom-left toggles
- selected aspect ratio

If settings reset:

1. confirm `settings.ini` exists after launching `VirtuaCam.exe`
2. confirm the current Windows user can write under `%LOCALAPPDATA%\VirtuaCam`
3. change one tray setting and check whether the file timestamp updates

## Watcher service missing

Installer should write:

- `HKLM\SOFTWARE\VirtuaCam`
- service `VirtuaCamWatcher`
- service binary path ending in `VirtuaCamProcess.exe --service`

If startup behavior is missing, rerun installer as Administrator.

Checks:

```powershell
sc.exe query VirtuaCamWatcher
sc.exe qc VirtuaCamWatcher
Get-ItemProperty HKLM:\SOFTWARE\VirtuaCam
```

The current installer removes HKCU startup values for `VirtuaCam` and `VirtuaCamProcess`. Do not use those Run keys as the expected startup mechanism.

## Disabled producer DLLs appear in `output/`

Current default package should not include:

- `DirectPortMFCamera.dll`
- `DirectPortMFGraphicsCapture.dll`

Fix:

1. run `.\scripts\build-all.ps1 -Clean`
2. check `scripts\tools\artifact-manifest.ps1`
3. confirm the output directory contains only manifest-listed artifacts plus optional PDBs

## Need deeper driver context

See implementation docs:

- `implementation/WDK_Driver_Development_Report.md`
- `implementation/virtuacam_wdk_audit_workflow.md`
