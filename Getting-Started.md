# Getting Started

## Prerequisites

Build machine:

1. Windows 10 or Windows 11
2. Visual Studio 2022 with MSBuild and C++ workloads
3. Windows SDK and WDK
4. CMake 3.20 or newer
5. Git

Runtime install:

1. Elevated PowerShell
2. Test-signing enabled

Enable test-signing if needed:

```powershell
bcdedit /set testsigning on
```

Reboot after changing setting.

## Build everything

From repository root:

```powershell
.\build-all.ps1
```

Artifacts stage into `output/` by default. This staged package is the canonical install input.

Useful variants:

```powershell
.\build-all.ps1 -Clean
.\build-all.ps1 -SkipDriver
.\build-all.ps1 -SkipSoftware
.\build-all.ps1 -OutputRoot C:\temp\virtuacam-output
```

## Install everything

From elevated PowerShell:

```powershell
.\install-all.ps1
```

Installer will:

1. verify full staged software and driver bundle
2. check test-signing
3. import test certificate unless skipped
4. add and bind `avshws.inf`
5. create `ROOT\AVSHWS` if needed
6. register `DirectPortClient.dll`
7. configure registry and startup entries

## Run

1. Start `output\VirtuaCam.exe`.
2. Use tray menu to choose source.
3. Open target app and select `VirtuaCam` or `Virtual Camera Driver`.

Source choices exposed by current code:

- camera passthrough
- window capture
- auto-discovery grid
- discovered producer streams
- optional PIP slots

## Component-only builds

Software only:

```powershell
.\software-project\build.ps1
```

Driver only:

```powershell
.\driver-project\build-driver.ps1
```

Component-only scripts also stage into `output/` by default. Before running `.\install-all.ps1`, make sure both components have populated the same output root, or pass a shared `-OutputRoot`.

## Output inventory

Typical root build stages these files into `output/`:

- `VirtuaCam.exe`
- `VirtuaCamProcess.exe`
- `DirectPortBroker.dll`
- `DirectPortClient.dll`
- `DirectPortConsumer.dll`
- `avshws.sys`
- `avshws.inf`
- `avshws.cat`
- `VirtualCameraDriver-TestSign.cer`
- `msvcp140.dll`
- `vcruntime140.dll`
- `vcruntime140_1.dll`

## Cleanup

To remove generated artifacts and rebuild from a clean staged package:

```powershell
.\clean-output.ps1
```
