# Development Guide

## Repository structure

- `build-all.ps1`: root build and staging script
- `install-all.ps1`: root install and startup configuration script
- `software-project/build.ps1`: software-only build
- `driver-project/build-driver.ps1`: driver-only build
- `software-project/src/`: CMake project for user-mode binaries
- `driver-project/Driver/avshws/`: Visual Studio solution, driver source, INF
- `implementation/`: design notes, plans, audits, and execution logs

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
.\build-all.ps1
```

Software only:

```powershell
.\software-project\build.ps1
```

Driver only:

```powershell
.\driver-project\build-driver.ps1
```

Canonical install path:

```powershell
.\install-all.ps1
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

Component scripts stage into the same `output/` root by default. `install-all.ps1` is the unified installer and now verifies the complete staged bundle before touching driver state or registry state.

The staged artifact list lives in `tools/artifact-manifest.ps1`. Update that file first when packaging changes.

## Runtime logging

Current code supports optional debug logging:

- `VirtuaCam.exe -debug`
- `VirtuaCam.exe /startup -debug`
- `VirtuaCamProcess.exe -debug`

Current log file names in source:

- `virtuacam-runtime.log`
- `virtuacam-process.log`

Installer also creates `output\logs\`.

## Manual validation path

No automated tests are checked in. Use manual validation:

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

## Useful implementation notes

`implementation/` includes:

- phase plans
- driver audits
- coupling workflow notes
- execution logs

Use those files when changing startup behavior, producer flow, or AVStream details. They contain design rationale not captured in code comments.
