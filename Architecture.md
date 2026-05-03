# Architecture

## High-level flow

```text
Producer
  -> shared texture + fence
  -> DirectPortBroker.dll
  -> VirtuaCam.exe
  -> DriverBridge
  -> avshws.sys
  -> Windows camera client
```

## Main components

### `VirtuaCam.exe`

Responsibilities:

- initializes COM and runtime logging
- loads `DirectPortBroker.dll`
- creates tray UI
- enumerates sources
- launches `VirtuaCamProcess.exe` for built-in producers
- connects to driver through `DriverBridge`
- sends rendered broker frames into driver

Notable behavior from current source:

- supports `/startup` or `-startup` silent tray launch
- stores PIP toggles under `HKCU\Software\VirtuaCam`
- updates telemetry from broker state plus driver connection state

### `VirtuaCamProcess.exe`

Runs in two modes:

1. watcher mode when no `--type` is provided
2. producer host mode when launched with `--type`

Built-in producer modes:

- `--type capture --hwnd <window-handle>`: Windows Graphics Capture path
- `--type camera --device-path "<symbolic-link>"`: Media Foundation camera reader path
- `--type consumer`: loads `DirectPortConsumer.dll`

Watcher mode opens named event `VirtuaCamClientRequest` and can relaunch `VirtuaCam.exe /startup`.

### `DirectPortBroker.dll`

Responsibilities:

- initializes D3D11 device
- discovers shared producer streams
- composites them with `Multiplexer`
- exposes broker state and output texture
- publishes broker-owned shared texture and fence

Broker manifest name in current code:

- `Global\DirectPort_Producer_Manifest_VirtuaCast_Broker`

### `DriverBridge`

Responsibilities:

- enumerates video input devices
- finds filter that supports project custom property set
- rescales broker output to driver format
- converts BGRA8 to packed BGR24
- calls `IKsPropertySet::Set` for frame upload
- retries after some recoverable driver failures

Current custom property set GUID:

- `{CB043957-7B35-456E-9B61-5513930F4D8E}`

Current property IDs:

- `0`: frame upload
- `1`: connect
- `2`: disconnect

Current driver frame contract in `DriverBridge.cpp`:

- resolution: `1280x720`
- format: packed `BGR24`

### `avshws.sys`

Driver side is AVStream camera minidriver built from Microsoft sample lineage and adapted for this project.

Current driver package facts from `avshws.inf`:

- class: `Camera`
- hardware ID: `AVSHWS`
- service name: `avshws`
- friendly device text: `Virtual Camera Driver`

## Composition model

`VirtuaCam.exe` chooses between two broad modes:

- grid mode from discovery results
- prioritized manual source list with main source plus PIP slots

`DirectPortBroker.dll` composites streams, then `VirtuaCam.exe` copies broker output into driver.

## Startup model

Installer writes:

- `HKLM\SOFTWARE\VirtuaCam`
- service `VirtuaCamWatcher` with `VirtuaCamProcess.exe --service`

That gives repo two long-running pieces after install:

- tray app
- watcher service that launches `VirtuaCam.exe /startup` when a camera client opens the virtual camera
