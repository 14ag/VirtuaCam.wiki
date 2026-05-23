# VirtuaCam Wiki

VirtuaCam is Windows virtual camera stack built from user-mode compositor and AVStream kernel driver.

Use this wiki as long-form project documentation for the separate GitHub wiki repository:

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [Testing](Testing)
- [Run Tests Agent Entry Point](Testing#agent-run-tests-entry-point)
- [Troubleshooting](Troubleshooting)

## Quick summary

- `VirtuaCam.exe` is tray controller.
- `VirtuaCamProcess.exe` hosts built-in producers and watcher mode.
- `DirectPortBroker.dll` composites selected producer streams on GPU.
- `DriverBridge` pushes frames into `avshws.sys` with custom `IKsPropertySet`.
- `avshws.sys` exposes virtual camera to Windows camera clients.
- `virtuacam_mic.sys` exposes `VirtuaCam Microphone`, a capture-only 48 kHz 16-bit stereo PortCls endpoint. The user-mode feed bridge is compiled off with `VIRTUACAM_MIC_ENABLE_USERMODE_FEED=0`; capture buffers return queued audio when the bridge is enabled and silence on underrun.
- Current shipping path is the AVStream kernel-driver path. The Media Foundation virtual-camera path is not the default runtime path.
- Default packaging keeps camera, window, display, image, and video producers built into `VirtuaCamProcess.exe`.
- Normal tray settings include Show Preview, Video Source, Audio Source, Aspect Ratio, About, and Exit. PIP, aspect-ratio masks, diagnostics, logs, and proof launchers are available only with `VirtuaCam.exe -debug`.
- Video Source includes `Off`, then grouped windows/games, displays, video capture devices, image files, video files, and any discovered direct streams.
- Aspect Ratio supports `16:9` at `1920x1080`, `9:16` at `1080x1920`, `4:3` at `1440x1080`, and `3:4` at `1080x1440`.
- PIP toggles, aspect ratio, selected audio capture device, and next-session debug mode persist in `HKCU\Software\VirtuaCam\Settings`.
- `DriverBridge` prefers the shared FrameEx ABI for BGRA32/NV12 uploads when the driver reports support, with legacy BGR24 fallback.

## Repository map

```text
driver-project/      Camera driver source and INF
audio-driver-project/ Virtual microphone driver source and INF
software-project/    User-mode source
implementation/      Retained WDK and AVStream audit references
test-reports/        Generated validation artifacts
shared/              Shared driver/user-mode ABI
scripts/build-all.ps1
scripts/clean-output.ps1
scripts/test-code-review-20260511.ps1
scripts/test-frame-ex-abi.ps1
scripts/test-performance-audit.ps1
scripts/RUN-TESTS.md
scripts/run-vhlk-tests.ps1
scripts/run-vhlk-failed-only.ps1
scripts/tools/artifact-manifest.ps1
```

## Typical workflow

1. Build all with `.\scripts\build-all.ps1`.
2. Install the staged package with elevated `.\output\VirtuaCamSetup.exe --install`.
3. Validate in `driver-test` with the Hyper-V proof scripts.
4. Launch `VirtuaCam.exe`.
5. Select camera source from tray menu.
6. Open target app and choose virtual camera device.

## Current limits

- Driver install currently assumes test-signing mode.
- Runtime logs from staged executables are written under the executable-local `logs\` directory.
- DirectShow probe, Windows Camera proof, virtual microphone endpoint check, service proof, and HLK smoke are the main integration gates. Browser proof is optional unless explicitly requested.
- Driver and HLK testing belongs in Hyper-V VM `driver-test`; HLK controller work uses `vhlk`.
- Failed-only vHLK uses `scripts\run-vhlk-failed-only.ps1`. It fresh-starts VMs, exports failed names, filters documented blockers, installs the DUT driver, runs the selected failed list, stops at the configured failure gates, and writes status artifacts.
- Full vHLK sanity uses `scripts\run-vhlk-tests.ps1`. It fresh-starts VMs and installs the DUT driver by default.
- Current failed-only vHLK state: `test-reports/vhlk-oneclick-20260516-014142` has `2` selected tests, `1` pass, and `1` profile-interface failure.
- `VirtuaCam.exe --windows` is the headless AI window-enumeration mode. It returns capturable windows as JSON.
- Current performance debt: `DriverBridge` still uses D3D11 staging readback before upload.
- Root repo docs are the current project docs. Use retained `implementation/` references for driver research, then verify against source, scripts, and latest test artifacts before documenting behavior.
