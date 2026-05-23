# Troubleshooting

## Setup says `TESTSIGNING is OFF`

Cause:

- driver install path expects local test-signed package

Fix:

```powershell
bcdedit /set testsigning on
```

Reboot, then run `output\VirtuaCamSetup.exe --install` again from an elevated shell.

## Driver installs but app cannot connect

Symptoms:

- `VirtuaCam.exe` shows driver connection failure
- `DriverBridge` reports device not found

Checks:

1. confirm `.\output\VirtuaCamSetup.exe --install` finished successfully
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
- display capture uses monitor capture
- camera passthrough uses Media Foundation source reader
- image and video file sources use the built-in media producer
- driver input prefers FrameEx BGRA32/NV12 when supported and falls back to packed BGR24
- the driver can show a default blue fallback until a live user-mode frame arrives
- a proof only passes when screenshot content shows the selected source, not merely a live camera track
- aspect-ratio settings reorder the next driver stream-open preference across `1920x1080`, `1080x1920`, `1440x1080`, and `1080x1440`; `640x480` and `480x640` remain compatibility ranges
- source frames preserve original proportions and use `#212121` padding when source shape does not match selected output

## Windows Camera photo or video has wrong color or size

Checks:

1. run `.\scripts\host-windows-camera-display-capture-proof.ps1 -AspectRatio '4:3'`
2. inspect the latest `test-reports\host-windows-camera-display-capture\<timestamp>\summary.json`
3. confirm `ActualSize` matches the selected aspect ratio output
4. confirm the report does not flag yellow output

Current expected outputs:

| Aspect ratio | Expected size |
| --- | --- |
| `16:9` | `1920x1080` |
| `9:16` | `1080x1920` |
| `4:3` | `1440x1080` |
| `3:4` | `1080x1440` |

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
HKCU\Software\VirtuaCam\Settings
```

Settings stored there include:

- PIP top-left, top-right, and bottom-left toggles
- selected aspect ratio
- selected audio capture device name
- next-session debug mode from the setup options checkbox

If settings reset:

1. confirm the registry key exists after launching `VirtuaCam.exe`
2. confirm the current Windows user can write under `HKCU\Software\VirtuaCam\Settings`
3. change one tray setting and check whether the matching registry value updates

## Camera passthrough does not select expected microphone

Current behavior:

- startup falls back to `Stereo Mix` when present
- `Audio Source` lists active WASAPI capture devices
- camera passthrough tries to select a matching USB camera microphone
- selected audio capture device persists as `AudioCaptureDeviceName`

Checks:

1. open `Audio Source` and confirm the microphone appears
2. unplug/replug the camera and reopen the tray menu
3. check `HKCU\Software\VirtuaCam\Settings`
4. run host proof:

```powershell
.\scripts\test-host-camera-passthrough-audio-config.ps1
```

## Watcher service missing

Installer should write:

- `HKLM\SOFTWARE\VirtuaCam`
- service `VirtuaCamWatcher`
- service binary path ending in `VirtuaCamProcess.exe --service`

If startup behavior is missing, rerun `output\VirtuaCamSetup.exe --install` as Administrator.

Checks:

```powershell
sc.exe query VirtuaCamWatcher
sc.exe qc VirtuaCamWatcher
Get-ItemProperty HKLM:\SOFTWARE\VirtuaCam
```

The current installer removes HKCU startup values for `VirtuaCam` and `VirtuaCamProcess`. Do not use those Run keys as the expected startup mechanism.

Current service mode expects trusted registry values under `HKLM\SOFTWARE\VirtuaCam`, including canonical install paths and `VirtuaCamExeSha256`. If the service logs a trust-check failure, reinstall from the staged `output\` package so setup rewrites those values.

## Disabled producer DLLs appear in `output/`

Current default package should not include:

- `DirectPortConsumer.dll`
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
- `test-reports/vhlk-final-report-20260511.md`
