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
- stores PIP toggles and aspect ratio in `%LOCALAPPDATA%\VirtuaCam\settings.ini`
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
Service mode is selected with `--service` and runs the same watcher responsibility under `VirtuaCamWatcher`.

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
- `3`: status
- `4`: register event

Current driver frame contract in `DriverBridge.cpp`:

- resolution: `1280x720`
- format: packed `BGR24`

`DriverBridge` treats not-running status as recoverable, reconnects when needed, and keeps a reusable frame conversion buffer. Broker textures are BGRA8; the bridge converts them to packed BGR24 before upload.

Warm-up retry logging reports the first wait for the driver stream and then periodic waits. This keeps expected startup retries visible without flooding runtime logs.

### `avshws.sys`

Driver side is AVStream camera minidriver built from Microsoft sample lineage and adapted for this project.

Current driver package facts from `avshws.inf`:

- class: `Camera`
- hardware ID: `AVSHWS`
- service name: `avshws`
- friendly device text: `Virtual Camera Driver`
- reader friendly name: `Virtual Camera Source`
- service start type: demand-start kernel driver

## Composition model

`VirtuaCam.exe` chooses between two broad modes:

- grid mode from discovery results
- prioritized manual source list with main source plus PIP slots

`DirectPortBroker.dll` composites streams, then `VirtuaCam.exe` copies broker output into driver.

Producer fitting keeps the driver frame fixed at `1280x720`. The selected tray aspect ratio (`16:9`, `9:16`, `4:3`, or `3:4`) defines the fitted content area inside that frame; unused space is black padding.

## Startup model

Installer writes:

- `HKLM\SOFTWARE\VirtuaCam`
- service `VirtuaCamWatcher` with binary path `VirtuaCamProcess.exe --service`

Installer also removes HKCU `Run` entries for `VirtuaCam` and `VirtuaCamProcess`.

That gives the installed runtime one service-side watcher plus the tray app when launched:

- tray app
- watcher service that launches `VirtuaCam.exe /startup` when a camera client opens the virtual camera

## Driver fallback behavior

The driver keeps a default blue BGR24 frame. When a camera client starts capture before a user-mode producer is connected, the driver can serve the default frame and signal `VirtuaCamClientRequest`. When the user-mode side connects and sends fresh frames, the driver uses those frames. If the client disconnects or frames become stale, the driver returns to fallback behavior instead of relying on an old user buffer.

For captured frame timestamps, the driver uses the stream clock when available. If no stream clock is available, it queries `KeQueryPerformanceCounter` and preserves monotonic presentation time across frames.
