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
- `DirectPortBroker.dll` composites discovered producer streams on GPU.
- `DriverBridge` pushes frames into `avshws.sys` with custom `IKsPropertySet`.
- `avshws.sys` exposes virtual camera to Windows camera clients.
- Current shipping path is the AVStream kernel-driver path. The Media Foundation virtual-camera path is not the default runtime path.
- Default packaging keeps camera and window producers built into `VirtuaCamProcess.exe`; `DirectPortConsumer.dll` remains the dynamic producer module.
- Normal tray settings include source mode, preview, audio source, About, and Exit. PIP, aspect-ratio masks, diagnostics, logs, and proof launchers are available only with `VirtuaCam.exe -debug`.
- PIP toggles, aspect ratio, and selected audio capture device persist in `HKCU\Software\VirtuaCam\Settings`.
- `DriverBridge` prefers the shared FrameEx ABI for BGRA32/NV12 uploads when the driver reports support, with legacy BGR24 fallback.

## Repository map

```text
driver-project/      Driver source and INF
software-project/    User-mode source
implementation/      Retained WDK and AVStream audit references
test-reports/        Generated validation artifacts
shared/              Shared driver/user-mode ABI
scripts/build-all.ps1
scripts/install-all.ps1
scripts/clean-output.ps1
scripts/test-code-review-20260511.ps1
scripts/test-frame-ex-abi.ps1
scripts/test-performance-audit.ps1
scripts/RUN-TESTS.md
scripts/run-vhlk-tests.ps1
scripts/tools/artifact-manifest.ps1
```

## Typical workflow

1. Build all with `.\scripts\build-all.ps1`.
2. Install from elevated PowerShell with `.\scripts\install-all.ps1`.
3. Validate in `driver-test` with the Hyper-V proof scripts.
4. Launch `VirtuaCam.exe`.
5. Select camera source from tray menu.
6. Open target app and choose virtual camera device.

## Current limits

- Driver install currently assumes test-signing mode.
- Hyper-V browser proof, Windows Camera proof, service proof, and HLK smoke are the main integration gates.
- Driver and HLK testing belongs in Hyper-V VM `driver-test`; HLK controller work uses `vhlk`.
- Latest retained vHLK report did not record a clean playlist pass. It captured one executed run with 10 passed tests, one 480p record failure, one running test, and 101 queued tests, plus a later queue attempt where no tests started during the monitor window.
- Current code advertises 480p and portrait modes, but rerun targeted vHLK before treating the playlist as clean.
- Current performance debt: `DriverBridge` still uses D3D11 staging readback before upload, and producer canvases remain fixed at 1920x1080.
- Root repo docs are the current project docs. Use retained `implementation/` references for driver research, then verify against source, scripts, and latest test artifacts before documenting behavior.
