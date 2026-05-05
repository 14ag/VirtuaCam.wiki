# Development Guide

## Repository structure

- `scripts\build-all.ps1`: root build and staging script
- `scripts\install-all.ps1`: root install and startup configuration script
- `software-project/src/`: CMake project for user-mode binaries
- `driver-project/`: Visual Studio solution, driver source, and INF
- `implementation/`: retained WDK and AVStream audit references

## Toolchain expectations

Software build expects:

- CMake
- Visual Studio 2022 generator
- x64 MSVC toolchain
- `vcpkg` toolchain file

Driver build expects:

- MSBuild
- Windows Kits root in registry
- WDK headers and tools
- `Inf2Cat.exe`
- `signtool.exe`

## Build paths

Full build:

```powershell
.\scripts\build-all.ps1
```

Software-only iteration on the same script:

```powershell
.\scripts\build-all.ps1 -SkipDriver
```

Driver-only iteration on the same script:

```powershell
.\scripts\build-all.ps1 -SkipSoftware
```

Canonical install path:

```powershell
.\scripts\install-all.ps1
```

## What build scripts do

Root build script:

1. verifies MSBuild and WDK
2. resolves or clones `vcpkg`
3. configures software with CMake
4. builds user-mode binaries
5. builds driver with MSBuild
6. generates catalog with `Inf2Cat`
7. signs catalog with local test certificate
8. stages final artifacts into `output/`

There is one staged package root: `output/`. `scripts\install-all.ps1` is the unified installer and verifies the complete staged bundle there before touching driver state or registry state.

The staged artifact list lives in `scripts/tools/artifact-manifest.ps1`. Update that file first when packaging changes.

Current default software build stages:

- `VirtuaCam.exe`
- `VirtuaCamProcess.exe`
- `DirectPortBroker.dll`
- `DirectPortClient.dll`
- `DirectPortConsumer.dll`
- VC runtime DLLs

Default build does not stage `DirectPortMFCamera.dll` or `DirectPortMFGraphicsCapture.dll`. Camera and window capture producers are built into `VirtuaCamProcess.exe`.

## Runtime logging

Current code supports optional debug logging:

- `VirtuaCam.exe -debug`
- `VirtuaCam.exe /startup -debug`
- `VirtuaCamProcess.exe -debug`

Current log file names in source:

- `virtuacam-runtime.log`
- `virtuacam-process.log`

Installer logs are written under `test-reports\install\`.

Expected driver warm-up retries are rate-limited in runtime logs: first wait is logged, then periodic waits. Treat repeated non-warm-up `DriverBridge::SendFrame failed` entries as real errors.

## Validation path

Use the testing workflow for build, VM, capture, service, menu, and HLK gates:

- [Testing](Testing)

Fast manual validation still helps during UI work:

1. build from clean tree if changing packaging or driver flow
2. install with elevated PowerShell
3. launch `VirtuaCam.exe`
4. select source from tray
5. open camera consumer app
6. verify preview frames, source switching, and reconnect behavior

Hyper-V proof path:

```powershell
.\scripts\hyperv-proof-chrome.ps1 -GuestPasswordPlaintext <password>
```

Three-method window capture gate:

```powershell
.\scripts\hyperv-three-capture-proof.ps1 -GuestPasswordPlaintext <password>
```

Fast host proof helpers:

```powershell
.\scripts\host-preview-menu-proof.ps1
.\scripts\host-windows-camera-proof.ps1
.\scripts\host-media-capture-auto-proof.ps1
```

## Useful implementation references

`implementation/` includes:

- `WDK_Driver_Development_Report.md`
- `virtuacam_wdk_audit_workflow.md`

Use those files for driver research and audit context. Treat source files, scripts, manifests, and current test artifacts as final authority for project behavior.

For driver-side changes, check local PDF references before editing driver code or driver docs. At minimum, use the PDF table of contents to find the relevant section, then record the section used in the work notes or PR summary.
