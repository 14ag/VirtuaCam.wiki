# Virtual Webcam v2 Wiki

Virtual Webcam v2 is Windows virtual camera stack built from user-mode compositor and AVStream kernel driver.

Use this wiki as project-level docs:

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)

## Quick summary

- `VirtuaCam.exe` is tray controller.
- `VirtuaCamProcess.exe` hosts built-in producers and watcher mode.
- `DirectPortBroker.dll` composites discovered producer streams on GPU.
- `DriverBridge` pushes frames into `avshws.sys` with custom `IKsPropertySet`.
- `avshws.sys` exposes virtual camera to Windows camera clients.

## Repository map

```text
driver-project/      Driver source and INF
software-project/    User-mode source
implementation/      Plans, audits, notes, and execution logs
build-all.ps1        Single build entrypoint
install-all.ps1      Single install entrypoint
clean-output.ps1     Reset staged package under output/
```

## Typical workflow

1. Build all with `.\build-all.ps1`.
2. Install from elevated PowerShell with `.\install-all.ps1`.
3. Validate in `driver-test` with the Hyper-V proof scripts.
4. Launch `VirtuaCam.exe`.
5. Select camera source from tray menu.
6. Open target app and choose virtual camera device.

## Current limits

- Driver install currently assumes test-signing mode.
- Hyper-V browser proof is the primary integration test path.
- Root repo has orchestration and integration docs, while component details still live in subproject READMEs and implementation notes.
