# Getting Started

## Prerequisites

Build machine:

1. Windows 10 or Windows 11
2. Visual Studio 2022 with MSBuild and C++ workloads
3. Windows SDK and WDK
4. CMake 3.20 or newer
5. Git

Runtime install:

1. Elevated command prompt or PowerShell
2. Test-signing enabled

Enable test-signing if needed:

```powershell
bcdedit /set testsigning on
```

Reboot after changing setting.

## Build everything

From repository root:

```powershell
.\scripts\build-all.ps1
```

Artifacts stage into `output/` by default. This staged package is the canonical install input.
The build is clean by default and always includes software and driver artifacts.
During driver signing the build creates `.driver-package-work` as a temporary INF/catalog workspace. The final installable files are staged in `output/`.

There is one staged package path: `output/`.

## Install everything

From elevated PowerShell:

```powershell
.\output\VirtuaCamSetup.exe --install
```

Installer will:

1. verify full staged software and driver bundle
2. check test-signing
3. import test certificate unless skipped
4. add and bind `avshws.inf`
5. create `ROOT\AVSHWS` if needed
6. install the virtual microphone driver package
7. register `DirectPortClient.dll`
8. configure `HKLM\SOFTWARE\VirtuaCam` with canonical install paths and SHA-256 values
9. install/start `VirtuaCamWatcher`

Headless setup uses the same native install path as the UI:

```powershell
.\output\VirtuaCamSetup.exe --install --quiet --json .\output\logs\wizard\install.json
.\output\VirtuaCamSetup.exe --uninstall --quiet --json .\output\logs\wizard\uninstall.json
```

Logs are written under `output\logs\` when setup runs from `output\`.

## Run

1. Start `output\VirtuaCam.exe`.
2. Use tray menu to choose source.
3. Open target app and select `VirtuaCam` or `Virtual Camera Driver`.

Source choices exposed by normal launch:

- off
- camera passthrough
- window capture
- display capture
- image files
- video files
- discovered producer streams
- audio capture devices under `Audio Source`

Launch with `-debug` to expose PIP slots, aspect-ratio masks, diagnostics, logs, and proof tool launchers under `Advanced`.

Two source modes can look similar when no producers are active:

- `Source > Off`: deliberately sends the generated off/default feed and ignores discovered producer streams.
- A discovered direct stream only appears when a valid producer is active.

Aspect ratio is available from:

```text
Advanced > Aspect Ratio > 16:9 | 9:16 | 4:3 | 3:4
```

This menu is visible only when `VirtuaCam.exe` runs with `-debug`. The driver defaults to `1280x720` and also advertises `640x480`, `720x1280`, and `480x640`. The selected ratio is sent to the driver as the preferred capture format for the next stream open, and camera passthrough can restrict the allowed driver aspect mask to formats supported by the physical camera. The producer preserves source shape and uses black padding instead of stretching.

Audio capture device selection is available from:

```text
Audio Source > None | <active WASAPI capture device>
```

Startup falls back to `Stereo Mix` when present. Camera passthrough attempts to select a matching USB camera microphone before saving the selection.

PIP toggles, aspect ratio, selected audio capture device, and next-session debug mode persist in:

```text
HKCU\Software\VirtuaCam\Settings
```

## Output inventory

Typical root build stages these files into `output/`:

- `VirtuaCam.exe`
- `VirtuaCamProcess.exe`
- `VirtuaCamSetup.exe`
- `DirectPortBroker.dll`
- `DirectPortClient.dll`
- `avshws.sys`
- `avshws.inf`
- `avshws.cat`
- `virtuacam_mic.sys`
- `virtuacam-mic.inf`
- `virtuacam-mic.cat`
- `VirtualCameraDriver-TestSign.cer`
- `msvcp140.dll`
- `vcruntime140.dll`
- `vcruntime140_1.dll`

## Cleanup

To remove generated artifacts and rebuild from a clean staged package:

```powershell
.\scripts\clean-output.ps1
```
