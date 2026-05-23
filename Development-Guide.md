# Development Guide

## Repository structure

- `scripts\build-all.ps1`: root build and staging script
- `wizard-project\`: setup UI and native install/uninstall logic
- `software-project/src/`: CMake project for user-mode binaries
- `driver-project/`: Visual Studio solution, driver source, and INF
- `shared/`: driver/user-mode ABI constants and structures
- `implementation/`: retained WDK and AVStream audit references
- `test-reports/`: generated proof, audit, and validation artifacts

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

The build is clean by default and always stages the complete software and driver package.

Canonical install path after build:

```powershell
.\output\VirtuaCamSetup.exe --install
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

There is one staged package root: `output/`. `VirtuaCamSetup.exe` is the installer and verifies the complete staged bundle in its own directory before touching driver state or registry state. The setup does not depend on repository scripts at runtime.

The staged artifact list lives in `scripts/tools/artifact-manifest.ps1`. Update that file first when packaging changes.

Current default software build stages:

- `VirtuaCam.exe`
- `VirtuaCamProcess.exe`
- `VirtuaCamSetup.exe`
- `DirectPortBroker.dll`
- `DirectPortClient.dll`
- VC runtime DLLs

Default build does not stage `DirectPortMFCamera.dll`, `DirectPortMFGraphicsCapture.dll`, or `DirectPortConsumer.dll`. Camera, window, display, image, and video producers are built into `VirtuaCamProcess.exe`.

Driver/user-mode ABI changes must keep `shared/VirtuaCamDriverAbi.h` aligned with both `driver-project` and `software-project`. Run the FrameEx ABI whitebox check when property IDs, status layout, or upload formats change:

```powershell
.\scripts\test-frame-ex-abi.ps1
```

## Runtime logging

Current code supports optional debug logging:

- `VirtuaCam.exe -debug`
- `VirtuaCam.exe /startup -debug`
- `VirtuaCamProcess.exe -debug`

Current log file names in source:

- `virtuacam-runtime.log`
- `virtuacam-process.log`

Runtime logs are written under the executable-local `logs\` directory when debug logging is enabled. Setup writes install/uninstall logs under executable-local `logs\`, including wizard JSON under `logs\wizard\`.

Expected driver warm-up retries are rate-limited in runtime logs: first wait is logged, then periodic waits. Treat repeated non-warm-up `DriverBridge::SendFrame failed` entries as real errors.

## Validation path

Repository whitebox checks:

```powershell
.\scripts\test-code-review-20260511.ps1
.\scripts\test-frame-ex-abi.ps1
.\scripts\test-performance-audit.ps1 -SkipBuild -SkipRuntime
```

Run `test-performance-audit.ps1` without skip switches when you need the software build and no-debug runtime PPM dump check.

Use the testing workflow for build, VM, capture, service, menu, and HLK gates:

- [Testing](Testing)

Fast manual validation still helps during UI work:

1. build from clean tree if changing packaging or driver flow
2. install with elevated `output\VirtuaCamSetup.exe --install`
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
.\scripts\test-host-camera-passthrough-audio-config.ps1
```

## Useful implementation references

`implementation/` includes:

- `WDK_Driver_Development_Report.md`
- `virtuacam_wdk_audit_workflow.md`

Use those files for driver research and audit context. Treat source files, scripts, manifests, and current test artifacts as final authority for project behavior.

For driver-side changes, check local PDF references before editing driver code or driver docs. At minimum, use the PDF table of contents to find the relevant section, then record the section used in the work notes or PR summary.

For driver property/security changes, add VM proof with the invalid-buffer fuzz script:

```powershell
.\scripts\test-ks-invalid-buffer-fuzz.ps1 -VmName driver-test
```
