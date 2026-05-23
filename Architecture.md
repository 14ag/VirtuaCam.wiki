# Architecture

## High-level flow

```text
Selected producer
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
- stores PIP toggles, aspect ratio, selected audio capture device, and next-session debug mode in `HKCU\Software\VirtuaCam\Settings`
- keeps normal tray launch focused on Show Preview, Video Source, Audio Source, Aspect Ratio, About, and Exit
- exposes PIP, aspect-ratio masks, diagnostics, logs, and proof launchers only when launched with `-debug`
- enumerates active WASAPI capture devices for the `Audio Source` tray menu
- attempts to select a matching USB camera microphone for camera passthrough
- updates telemetry from broker state plus driver connection state
- paces driver uploads and skips unchanged broker frame values

### `VirtuaCamProcess.exe`

Runs in two modes:

1. watcher mode when no `--type` is provided
2. producer host mode when launched with `--type`

Built-in producer modes:

- `--type capture --hwnd <window-handle>`: window capture path; uses Windows Graphics Capture first, then `PrintWindow`, then `BitBlt`
- `--type capture --monitor <index>`: display capture path; uses Windows Graphics Capture monitor capture
- `--type camera --device-path "<symbolic-link>"`: Media Foundation video capture device reader path
- `--type media --media-kind image --file "<path>"`: Media Foundation file source path for still image input
- `--type media --media-kind video --file "<path>"`: Media Foundation file source path for video input

Watcher mode opens named event `VirtuaCamClientRequest` and can relaunch `VirtuaCam.exe /startup`.
Service mode is selected with `--service` and runs the same watcher responsibility under `VirtuaCamWatcher`.

### `DirectPortBroker.dll`

Responsibilities:

- initializes D3D11 device
- discovers shared producer streams on a throttled cadence
- composites them with `Multiplexer`
- exposes broker state and output texture
- publishes broker-owned shared texture and fence
- validates expected producer nonce values before muxing streams
- flushes shared D3D updates before publishing frame values

Broker manifest name in current code:

- `Global\DirectPort_Producer_Manifest_VirtuaCast_Broker`

Producer manifests include magic, version, size, owner PID, adapter LUID, broker nonce, bounded texture/fence names, and shared fence handle value. The broker validates these fields before accepting a producer.

### `DriverBridge`

Responsibilities:

- enumerates video input devices
- finds filter that supports project custom property set
- rescales broker output to driver format
- uploads through FrameEx as BGRA32 or NV12 when the driver reports support
- falls back to packed BGR24 upload when needed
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
- `5`: preferred aspect
- `6`: allowed aspect mask
- `7`: FrameEx upload

Current shared ABI file:

- `shared/VirtuaCamDriverAbi.h`

The v1 status prefix remains fixed. Status v2 adds output format, stride, upload-format mask, and last upload format. `DriverBridge` treats not-running status as recoverable, reconnects when needed, and keeps reusable upload buffers.

Warm-up retry logging reports the first wait for the driver stream and then periodic waits. This keeps expected startup retries visible without flooding runtime logs.

Current performance boundary: `DriverBridge` still uses D3D11 staging readback before upload. FrameEx reduces conversion pressure, but a zero-readback driver/user-mode ABI path remains future work.

### `avshws.sys`

Driver side is AVStream camera minidriver built from Microsoft sample lineage and adapted for this project.

Current driver package facts from `avshws.inf`:

- class: `Camera`
- hardware ID: `AVSHWS`
- service name: `avshws`
- friendly device text: `Virtual Camera Driver`
- reader friendly name: `Virtual Camera Source`
- service start type: demand-start kernel driver
- package isolation: `PnpLockdown=1`, DIRID `13`, and `ServiceBinary=%13%\avshws.sys`

## Composition model

`VirtuaCam.exe` chooses between two broad modes:

- `Off`, which sends the generated placeholder/default feed
- prioritized manual source list with main source plus PIP slots
- discovered direct streams when valid producer manifests are present

`DirectPortBroker.dll` composites streams, then `VirtuaCam.exe` copies broker output into driver.

Video Source is grouped as `Off`, windows/games, displays, video capture devices, image files, video files, and discovered direct streams. Window capture uses Windows Graphics Capture first, then `PrintWindow`, then `BitBlt`. Display capture uses monitor capture. Video capture device uses Media Foundation source-reader input. Image and video file sources use the media producer path.

The driver defaults to `1920x1080`. The selected tray aspect ratio (`16:9`, `9:16`, `4:3`, or `3:4`) is sent to the driver as the preferred capture format for the next stream open. Current preferred output sizes are `1920x1080`, `1080x1920`, `1440x1080`, and `1080x1440`. The driver keeps `640x480` and `480x640` compatibility ranges. Camera passthrough can restrict the allowed aspect mask to formats supported by the physical camera.

Sources are scaled as large as possible while preserving original proportions. Unused canvas space is `#212121` padding.

## Startup model

`VirtuaCamSetup.exe` installs from its own package directory and writes:

- `HKLM\SOFTWARE\VirtuaCam`
- service `VirtuaCamWatcher` with binary path `VirtuaCamProcess.exe --service`
- canonical install paths and SHA-256 values for trusted service launch

Setup also removes HKCU `Run` entries for `VirtuaCam` and `VirtuaCamProcess`. Its logs are executable-local under `logs\`, including wizard JSON under `logs\wizard\`.

That gives the installed runtime one service-side watcher plus the tray app when launched:

- tray app
- watcher service that launches `VirtuaCam.exe /startup` when a camera client opens the virtual camera

Service mode validates the canonical install directory and stored `VirtuaCamExeSha256` before starting `VirtuaCam.exe`. Service launch ignores ad hoc environment startup arguments.

## Driver fallback behavior

The driver keeps a default blue BGR24 frame. When a camera client starts capture before a user-mode producer is connected, the driver can serve the default frame and signal `VirtuaCamClientRequest`. When the user-mode side connects and sends fresh frames, the driver uses those frames. If the client disconnects or frames become stale, the driver returns to fallback behavior instead of relying on an old user buffer.

For captured frame timestamps, the driver uses the stream clock when available. If no stream clock is available, it queries `KeQueryPerformanceCounter` and preserves monotonic presentation time across frames.
