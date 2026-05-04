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
.\scripts\build-all.ps1
```

Artifacts stage into `output/` by default. This staged package is the canonical install input.

Useful variants:

```powershell
.\scripts\build-all.ps1 -Clean
.\scripts\build-all.ps1 -SkipDriver
.\scripts\build-all.ps1 -SkipSoftware
```

There is one staged package path: `output/`.

## Install everything

From elevated PowerShell:

```powershell
.\scripts\install-all.ps1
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
.\scripts\clean-output.ps1
```
