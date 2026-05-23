# Testing

[[_TOC_]]

This page documents current test workflow for VirtuaCam. Driver and capture work must be tested in Hyper-V, not on the host machine. A run passes only when `software-project\webcam.html` shows a live webcam feed from the selected source window. A live camera track by itself is not enough; black output fails the capture test.

## Test roles

| Role | Default name | Purpose |
| --- | --- | --- |
| Host | developer workstation | Builds package into `output\`, drives PowerShell automation, and stores test artifacts under `test-reports\`. |
| DUT VM | `driver-test` | Installs `avshws.sys`, runs `VirtuaCam.exe`, opens real source windows, and runs Windows Camera proof. |
| HLK controller VM | `vhlk` | Runs HLK Controller and HLK Studio for driver certification smoke and full HLK batches. |

Do not write real passwords into scripts, wiki pages, or committed logs. Use `-GuestPasswordPlaintext "<guest-password>"` only at run time.

## Agent run tests entry point

When the user says `run tests`, use `skills/run-tests/SKILL.md` and `scripts/RUN-TESTS.md`. Root `TEST.md` is the agent-facing summary of the same run order and stop rules.

The run order is:

1. Local gate: parse changed PowerShell, run `test-vhlk-runner-flow.ps1`, `test-setup-registry-debug-mic.ps1`, `test-code-review-20260511.ps1`, `test-frame-ex-abi.ps1`, `test-camera-profile-contract.ps1`, `test-driver-pnp-contract.ps1`, `test-ai-window-cli.ps1`, `test-capture-source-menu-contract.ps1`, then `build-all.ps1 -Clean`.
2. Driver-test gate: run `test-driver-dshow-probe.ps1 -Modes list,yuy2,nv12,rgb32,video2` and `hyperv-proof-windows-camera.ps1`. Windows Camera proof also checks the virtual microphone endpoint inside `driver-test`; with the user-mode feed bridge disabled, `audio-ioctl-fuzz.txt` records endpoint OK status.
3. vHLK prep: export controller failed names with `export-vhlk-failed-tests.ps1`.
4. Failed-only vHLK: run `run-vhlk-failed-only.ps1` with `-ResearchGateFailureCount 2`, `-StopOnFailureCount 10`, and `-MaxControllerReconnectFailures 5`.
5. Final vHLK sanity: after all gates pass, run full `run-vhlk-tests.ps1`.
6. Post-vHLK assertion: read current docs and assert feature status only when all prior gates pass.

Chrome or browser proof is not part of the default local or driver-test gate. Run it only when explicitly requested.

`run-vhlk-failed-only.ps1` fresh-starts `vhlk`, restores `driver-test` from checkpoint `clean`, exports failed names, filters `docs\vhlk-blocked-test-names.txt`, installs staged `output\` into the DUT, queues the selected failed list, and writes status artifacts.

`run-vhlk-tests.ps1` fresh-starts `vhlk`, restores `driver-test` from checkpoint `clean`, installs staged `output\` into the DUT, queues tests, monitors selected or project totals, and exits when `Completed >= Total`.

After fixing a 2-failure research stop, rerun the local gate and `driver-test` gate, then resume the current failed or remaining playlist. `scripts\export-vhlk-remaining-tests.ps1` writes `remaining-test-names.txt` for tests where live HLK status is not `Passed`; pass that file to `run-vhlk-tests.ps1 -TestNameListPath`. Do not restart completed playlist tests. Queue the full project only for final vHLK sanity.

The vHLK iteration loop is:

1. Run local regression tests in `driver-test`.
2. Run vHLK only after local and `driver-test` gates pass.
3. When two vHLK tests fail in one iteration, stop the run, export failed names/status, collect artifacts, research the failed tests, and patch.
4. Rerun local and `driver-test` gates.
5. Retest the failed vHLK set.
6. If the failed set still fails, repeat the failure loop.
7. If the failed set passes, resume vHLK with tests after the failed set plus current non-passed tests.
8. After the last queued vHLK test passes, run final full vHLK sanity from the start and rerun all local and `driver-test` gates.
9. Update documentation after final verification passes.

The vHLK runner stops after `5` consecutive controller reconnect failures and writes `controller-reconnect-limit.json`. Failed-name export writes `export-incomplete.json` on failure. DUT install writes `error.txt` on failure. Wrapper scripts check child process status through `$LASTEXITCODE`.

If wiki pages do not document a required command, artifact, pass criterion, blocker rule, or stop rule, update the wiki before relying on repo scanning.

## Pass gates

Every meaningful change should pass the smallest relevant gate first, then move outward.

1. Whitebox gate: targeted source checks pass for the changed surface.
2. Build gate: `.\scripts\build-all.ps1` succeeds and stages complete package under `output\`.
3. Clean VM gate: restored `driver-test` checkpoint has no `avshws` driver package, no `ROOT\AVSHWS` device, and no stale VirtuaCam temp folders.
4. Windows Camera gate: Camera app opens `Virtual Camera Driver` and screenshot shows the held proof/source window.
5. Three-method capture gate: PrintWindow, Windows Graphics Capture, and BitBlt each pass against separate real windows.
6. Service gate: `VirtuaCamWatcher` is installed, running, and it launches `VirtuaCam.exe /startup` when a camera client opens the virtual camera.
7. Menu gate: native tray menu hover keeps arrow cursor; wait cursor or app-starting cursor counts as failure.
8. HLK gate: DUT is `Ready` in HLK pool, `Virtual Camera Driver` target is selected as a device target, and a small smoke test such as `ApiValidator` passes before longer batches.

`test-camera-profile-contract.ps1` also checks that preview, capture, and still/image pins can hold different selected video formats while streaming. Image-pin photo tests use the per-pin selected `KS_VIDEOINFOHEADER` when the shared simulated source uses another format.

H264 record coverage uses 1280x720 `VIDEOINFO2` capture ranges. DirectShow legacy `VIDEOINFO` enumeration stays on the reduced probe set while Media Foundation and HLK can select the 720p record format.

## Safety rules for driver work

- Keep kernel changes out of host testing. Use `driver-test` for install, verifier, crash repro, and capture proof.
- Restore `clean` checkpoint before each driver test unless intentionally testing upgrade behavior.
- Treat BSOD, guest reboot, `CleanCheckpointDirty`, and stale `ROOT\AVSHWS` state as hard failures.
- Before changing driver-side code, record the Microsoft guideline, WDK sample behavior, or PDF section that backs the change.
- Do not count an install-only run as success. A driver change needs a camera-client proof or HLK result.

## Artifacts and logs

The harness writes timestamped outputs. Keep the JSON summary, host log, guest log, browser console log, and screenshot for each run.

| Test | Primary output |
| --- | --- |
| Clean checkpoint refresh | `test-reports\hyperv-clean\<timestamp>\hyperv-clean-checkpoint.log` |
| Clean validation | `test-reports\hyperv-clean-validate\<timestamp>\guest-clean-validation.json` |
| Single browser proof | `test-reports\playwright\<timestamp>\vm-webcam-proof.json` |
| Three-method proof | `test-reports\playwright\three-capture-proof\<timestamp>\three-capture-proof-summary.json` |
| Windows Camera proof | `test-reports\windows-camera\<timestamp>\windows-camera-proof.json` |
| Virtual microphone IOCTL fuzz | `test-reports\windows-camera\<timestamp>\audio-ioctl-fuzz.txt` |
| Service/menu regression | `test-reports\hyperv-service-menu-regression\<timestamp>\service-menu-summary.json` |
| HLK preflight | `test-reports\hyperv-hlk-preflight\<timestamp>\guest-hlk-preflight.json` |
| HLK target creation | `test-reports\hyperv-hlk-target-create\<timestamp>\device-target-create-*.json` |
| HLK smoke run | `test-reports\hyperv-hlk-run\<timestamp>\*.json` |
| Host preview menu proof | `test-reports\host-preview-menu\<timestamp>\host-preview-menu-proof.json` |
| Host Windows Camera proof | `test-reports\host-windows-camera\<timestamp>\host-camera-proof.json` |
| Host Windows Camera display-capture proof | `test-reports\host-windows-camera-display-capture\<timestamp>\summary.json` |
| Host Windows Camera aspect hot-change proof | `test-reports\host-windows-camera-aspect-hot-change\<timestamp>\summary.json` |
| Host MediaCapture proof | `test-reports\host-media-capture-auto\<timestamp>\host-media-capture-auto-proof.json` |
| Host camera passthrough audio proof | `test-reports\host-camera-passthrough\<timestamp>\host-camera-passthrough.json` |
| KS invalid-buffer fuzz | `test-reports\ks-invalid-buffer-fuzz\<timestamp>\ks-invalid-buffer-fuzz.log` |
| vHLK one-click runner | `test-reports\vhlk-oneclick-<timestamp>\queue-result.json` |

## 0. Run targeted whitebox checks

Run checks that match the changed surface before VM proof:

```powershell
.\scripts\test-code-review-20260511.ps1
.\scripts\test-setup-registry-debug-mic.ps1
.\scripts\test-frame-ex-abi.ps1
.\scripts\test-camera-profile-contract.ps1
.\scripts\test-driver-pnp-contract.ps1
.\scripts\test-capture-source-menu-contract.ps1
.\scripts\test-performance-audit.ps1 -SkipBuild -SkipRuntime
```

`test-driver-pnp-contract.ps1` confirms PnP query-remove handling, close callbacks, device capabilities, INF hardware removal-policy override, and vHLK blocker filtering.

The vHLK task menu is available from the repository root:

```batch
batch-scripts\vhlk-tasklist.bat
```

Use the batch menu to run local gates, driver-test gates, failed-name export, and failed-only vHLK with the 2-failure research gate.

Before failed-only vHLK, `scripts\run-vhlk-failed-only.ps1` fresh-starts VMs, installs the staged driver package into `driver-test`, and leaves it installed. Use `-SkipDutInstall` only when the DUT is already verified to have the staged package.

`scripts\export-vhlk-failed-tests.ps1` writes `latest-status.json`, `failed-test-names.txt`, and `export-incomplete.json` when export does not finish.

`scripts\test-ai-window-cli.ps1` verifies the headless AI helper path. `VirtuaCam.exe --windows` writes JSON to stdout for windows that can be captured and exits without starting the tray app.

Use the full performance audit script when you also want software build and no-debug runtime dump validation:

```powershell
.\scripts\test-performance-audit.ps1
```

Driver property/security changes also need VM fuzz in `driver-test`:

```powershell
.\scripts\test-ks-invalid-buffer-fuzz.ps1 -VmName driver-test
```

## 1. Preflight the host

Run from repository root in elevated PowerShell.

```powershell
git status --short
Get-Command powershell.exe -ErrorAction SilentlyContinue
Get-Command cmake.exe -ErrorAction SilentlyContinue
Get-Command node.exe -ErrorAction SilentlyContinue
Get-Command npm.cmd -ErrorAction SilentlyContinue
Get-Command pnputil.exe -ErrorAction SilentlyContinue

$vswhere = Join-Path ${env:ProgramFiles(x86)} "Microsoft Visual Studio\Installer\vswhere.exe"
Test-Path -LiteralPath $vswhere
if (Test-Path -LiteralPath $vswhere) {
    & $vswhere -latest -products * -requires Microsoft.Component.MSBuild -property installationPath
}
```

Expected result:

- PowerShell runs as Administrator for Hyper-V and install scripts.
- `node` and `npm` exist for Playwright browser proof.
- Visual Studio path resolves through `vswhere`; `msbuild.exe` does not need to be on `PATH`.
- Uncommitted source changes are understood before starting VM tests.

## 2. Build package

Use root script. It builds user-mode software, builds the driver, runs `Inf2Cat`, signs the catalog, and stages install artifacts into `output\`.

```powershell
.\scripts\build-all.ps1
```

The build is clean by default and always stages the complete package.

Verify staged package:

```powershell
. .\scripts\tools\artifact-manifest.ps1
$missing = Get-VirtuaCamInstallArtifacts | Where-Object {
    -not (Test-Path -LiteralPath (Join-Path $PWD "output\$_"))
}
if ($missing) { throw "Missing staged artifacts: $($missing -join ', ')" }
```

Expected result:

- Script ends with `BUILD-ALL SUCCEEDED`.
- `output\VirtuaCam.exe`, `output\VirtuaCamProcess.exe`, `output\avshws.inf`, `output\avshws.sys`, `output\avshws.cat`, `output\virtuacam-mic.inf`, `output\virtuacam_mic.sys`, `output\virtuacam-mic.cat`, and `output\VirtualCameraDriver-TestSign.cer` exist.

## 3. Refresh clean DUT checkpoint

Use this after driver installs, failed tests, BSODs, or HLK client churn.

```powershell
.\scripts\hyperv-clean-checkpoint.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>" `
  -ForceRefresh `
  -EnableSsh
```

Expected result:

- Guest cleanup removes `avshws` packages and `ROOT\AVSHWS`.
- Guest temp roots `C:\Temp\VirtuaCamHyperV`, `C:\Temp\VirtuaCamChat`, and `C:\Temp\VirtuaCamServiceMenu` are removed.
- Checkpoint named `clean` is recreated.

## 4. Validate clean checkpoint

Run validation immediately after refreshing `clean`.

```powershell
.\scripts\hyperv-clean-validate.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>"
```

For HLK-ready clean state:

```powershell
.\scripts\hyperv-clean-validate.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>" `
  -RequireHlkClient
```

Expected result:

- `guest-clean-validation.json` reports no driver residue.
- SSH validation passes when `-EnableSsh` was used.
- With `-RequireHlkClient`, HLK client packages exist and `HLKSvc` is running.

## 5. Run optional browser proof

Browser proof is optional and is not part of the default `run tests` gate.

`hyperv-proof-chrome.ps1` restores `clean`, copies `output\`, `scripts\install-all.ps1`, `scripts\tools\artifact-manifest.ps1`, and `software-project\webcam.html` into the guest, installs the package, starts a held webcam session, then uses Playwright to attach to the browser and inspect `webcam.html`.

PrintWindow / Notepad proof:

```powershell
.\scripts\hyperv-proof-chrome.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>" `
  -SourceWindowMode Notepad `
  -CaptureBackend printwindow
```

Windows Graphics Capture / Settings UWP proof:

```powershell
.\scripts\hyperv-proof-chrome.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>" `
  -SourceWindowMode Settings `
  -CaptureBackend wgc
```

BitBlt / Explorer proof:

```powershell
.\scripts\hyperv-proof-chrome.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>" `
  -SourceWindowMode Explorer `
  -CaptureBackend bitblt
```

Expected result in `vm-webcam-proof.json`:

```text
success = true
state.phase = live
state.videoWidth > 0
state.videoHeight > 0
SourceWindowMode is Notepad, Settings, or Explorer
```

Open `vm-webcam-proof.png` after each run. The screenshot must show the captured source window in the page video area. A black rectangle fails even if JSON reports a live track.

## 6. Run three-method capture proof

Use wrapper script for the standard window-capture gate.

```powershell
.\scripts\hyperv-three-capture-proof.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>"
```

The wrapper runs these cases:

| Case | Source window | Forced backend | Purpose |
| --- | --- | --- | --- |
| `01-printwindow-notepad` | Notepad | `printwindow` | Classic Win32 capture path. |
| `02-wgc-settings` | Windows Settings | `wgc` | UWP and GPU/compositor capture path. |
| `03-bitblt-explorer` | Explorer | `bitblt` | Last-resort GDI copy path. |

Inspect summary:

```powershell
$summary = Get-ChildItem test-reports\playwright\three-capture-proof -Directory |
  Sort-Object Name -Descending |
  Select-Object -First 1 |
  ForEach-Object { Join-Path $_.FullName "three-capture-proof-summary.json" }

Get-Content -LiteralPath $summary -Raw | ConvertFrom-Json |
  Select-Object Success, RunDir
```

Pass criteria:

- `Success` is `true`.
- Every case has `Success=true`.
- Every case reports non-zero video dimensions.
- Every case screenshot shows the selected source window.

## 7. Run Windows Camera proof

Use this to prove the Windows inbox Camera app can consume the virtual camera, not only browser clients.

```powershell
.\scripts\hyperv-proof-windows-camera.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<guest-password>"
```

Pass criteria:

- `windows-camera-proof.json` reports `Success=true`.
- `windows-camera-proof.png` shows the Windows Camera app open.
- The Camera app preview displays the held proof/source window content.
- `audio-ioctl-fuzz.txt` reports `PASS VirtuaCam microphone endpoint OK; user-mode feed bridge unavailable` when `VIRTUACAM_MIC_ENABLE_USERMODE_FEED` is `0`.
- Artifacts land under `test-reports\windows-camera\<timestamp>\`.

## 7a. Run host-side proof helpers

Use host-side helpers for faster local checks when the change does not require fresh driver install validation. Driver changes still require `driver-test`.

```powershell
.\scripts\host-preview-menu-proof.ps1
.\scripts\host-windows-camera-proof.ps1
.\scripts\host-windows-camera-display-capture-proof.ps1 -AspectRatio '4:3'
.\scripts\host-windows-camera-aspect-hot-change-proof.ps1 -InitialAspectRatio '9:16' -TargetAspectRatio '4:3'
.\scripts\host-media-capture-auto-proof.ps1
.\scripts\host-media-capture-auto-proof.ps1 -IncludeAutoSurfaceProbe
.\scripts\test-host-camera-passthrough-audio-config.ps1
```

`host-media-capture-auto-proof.ps1` uses the CPU-backed frame-reader path by default. Add `-IncludeAutoSurfaceProbe` when you also need to probe the WinRT `Auto` memory preference path.

`test-host-camera-passthrough-audio-config.ps1` checks that camera passthrough selects a matching camera microphone, starts WASAPI capture, persists `AudioCaptureDeviceName`, and still produces a nonblack virtual camera frame.

`host-windows-camera-display-capture-proof.ps1` opens Windows Camera against display capture and compares the Camera Roll capture with a full-screen screenshot. It checks the captured dimensions, color output, and letterbox padding. For `4:3`, the expected capture size is `1440x1080`; for `3:4`, the expected capture size is `1080x1440`.

`host-windows-camera-aspect-hot-change-proof.ps1` changes aspect ratio while Windows Camera is open, restarts Camera, then verifies the reopened capture uses the selected canvas dimensions.

## 8. Verify service-trigger startup

The installer configures `VirtuaCamWatcher` from `scripts\install-all.ps1`. The service binary path must be `VirtuaCamProcess.exe --service`. The service should be the component that launches `VirtuaCam.exe /startup` after a camera client opens the virtual camera.

Inside `driver-test`, after installing from staged package:

```powershell
sc.exe query VirtuaCamWatcher
sc.exe qc VirtuaCamWatcher
Get-CimInstance Win32_Service -Filter "Name='VirtuaCamWatcher'" |
  Select-Object Name, State, ProcessId, PathName
```

Verify old login startup keys are absent:

```powershell
$runKey = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
Get-ItemProperty -Path $runKey -Name VirtuaCam,VirtuaCamProcess -ErrorAction SilentlyContinue
```

Trigger the service with any camera client. If you separately build the in-tree DirectShow probe from `tools\dshow-probe\dshow_probe.cpp`, this is the direct probe shape:

```powershell
Stop-Process -Name VirtuaCam -Force -ErrorAction SilentlyContinue
Restart-Service VirtuaCamWatcher
Start-Sleep -Seconds 2
$installDir = (Get-ItemProperty HKLM:\SOFTWARE\VirtuaCam).InstallDir
& C:\Path\To\dshow_probe.exe "Virtual Camera Source" rgb24
Get-CimInstance Win32_Process -Filter "Name='VirtuaCam.exe'" |
  Select-Object ProcessId, ParentProcessId, CommandLine
```

Pass criteria:

- `VirtuaCamWatcher` is `Running`.
- Service `PathName` points to `VirtuaCamProcess.exe --service`.
- DirectShow probe or another camera client opens `Virtual Camera Source` and runs an RGB24 graph.
- `VirtuaCam.exe` command line contains `/startup`.
- `VirtuaCam.exe` parent process ID matches the service process ID.
- HKCU `Run` entries for `VirtuaCam` and `VirtuaCamProcess` are absent.

## 9. Verify tray menu cursor regression

This check prevents the tray menu from showing wait or app-starting cursor while source settings are changed.

Manual smoke in `driver-test`:

1. Start `output\VirtuaCam.exe`.
2. Open tray menu.
3. Hover source menu and settings menu entries.
4. Confirm pointer stays as normal arrow.
5. Repeat while changing source mode.

Automated pass criteria used by the current regression artifact:

```text
Menu.Ok = true
Menu.BadSpinnerCount = 0
Menu.ArrowCount > 0
```

## 10. Prepare HLK client

Use the HLK helper when the `clean` checkpoint does not already contain HLK client components.

```powershell
.\scripts\hyperv-hlk-client.ps1 `
  -Action Install `
  -VmName driver-test `
  -CheckpointName clean `
  -RestoreCleanFirst `
  -RefreshCleanCheckpoint `
  -RefreshCleanEnableSsh `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<dut-password>" `
  -ControllerName vhlk `
  -ControllerUser Administrator `
  -ControllerPasswordPlaintext "<controller-password>"
```

If NetBIOS name resolution is unreliable, pass the controller share directly:

```powershell
.\scripts\hyperv-hlk-client.ps1 `
  -Action Install `
  -VmName driver-test `
  -CheckpointName clean `
  -RestoreCleanFirst `
  -RefreshCleanCheckpoint `
  -RefreshCleanEnableSsh `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<dut-password>" `
  -ControllerSharePath "\\<controller-ip>\HLKInstall\Client\Setup.cmd" `
  -ControllerUser Administrator `
  -ControllerPasswordPlaintext "<controller-password>"
```

Expected result:

- HLK client setup exits successfully.
- `HLKSvc` is installed and running in `driver-test`.
- `clean` checkpoint is refreshed after client install if `-RefreshCleanCheckpoint` is used.

## 11. Run HLK preflight

Run this before opening HLK Studio or using the HLK object model.

```powershell
.\scripts\hyperv-hlk-preflight.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<dut-password>" `
  -ControllerName vhlk `
  -ControllerUser Administrator `
  -ControllerPasswordPlaintext "<controller-password>"
```

Direct share variant:

```powershell
.\scripts\hyperv-hlk-preflight.ps1 `
  -VmName driver-test `
  -CheckpointName clean `
  -GuestUser Administrator `
  -GuestPasswordPlaintext "<dut-password>" `
  -ControllerSharePath "\\<controller-ip>\HLKInstall\Client\Setup.cmd" `
  -ControllerUser Administrator `
  -ControllerPasswordPlaintext "<controller-password>"
```

Expected result:

- Restored `clean` checkpoint has no `avshws` residue.
- HLK client exists.
- `HLKSvc` is running.
- Controller client setup share is reachable.

> Source: https://learn.microsoft.com/en-us/windows-hardware/test/hlk/

## 12. Install current package into HLK DUT

When preparing for HLK, install the same staged `output\` package that passed Windows Camera proof.

```powershell
$guestPassword = ConvertTo-SecureString "<dut-password>" -AsPlainText -Force
$cred = [pscredential]::new("Administrator", $guestPassword)
$session = New-PSSession -VMName driver-test -Credential $cred

Invoke-Command -Session $session -ScriptBlock {
    Remove-Item -LiteralPath C:\Temp\VirtuaCamHLK -Recurse -Force -ErrorAction SilentlyContinue
    New-Item -ItemType Directory -Force -Path C:\Temp\VirtuaCamHLK,C:\Temp\VirtuaCamHLK\tools | Out-Null
}

Copy-Item -ToSession $session -Path .\output -Destination C:\Temp\VirtuaCamHLK -Recurse
Copy-Item -ToSession $session -Path .\scripts\install-all.ps1 -Destination C:\Temp\VirtuaCamHLK
Copy-Item -ToSession $session -Path .\scripts\tools\artifact-manifest.ps1 -Destination C:\Temp\VirtuaCamHLK\tools

Invoke-Command -Session $session -ScriptBlock {
    powershell.exe -ExecutionPolicy Bypass -File C:\Temp\VirtuaCamHLK\install-all.ps1
    pnputil /enum-devices /instanceid ROOT\AVSHWS\0000
    sc.exe query VirtuaCamWatcher
    sc.exe query HLKSvc
}

Remove-PSSession $session
```

Expected result:

- `ROOT\AVSHWS\0000` exists.
- Device description is `Virtual Camera Driver`.
- Device class is `Camera`.
- Device status is started or OK.
- `VirtuaCamWatcher` is running.
- `HLKSvc` is running.

## 13. Run vHLK smoke

Use HLK Studio or the HLK object model from `vhlk`.

1. Confirm `driver-test` appears in HLK machine pool.
2. Move `driver-test` into project pool, for example `VirtuaCam`.
3. Set machine state to `Ready`.
4. Create or open project `VirtuaCam`.
5. Create a product instance for the DUT.
6. Select only the device target `Virtual Camera Driver` with key `ROOT\AVSHWS\0000`.
7. Do not mix system target and camera device target in the same product instance for this project run.
8. Confirm target type is `Device`.
9. Confirm target has tests associated with it.
10. Queue `ApiValidator` first.
11. Wait for final status.

Pass criteria:

- Machine status is `Ready`.
- Target name is `Virtual Camera Driver`.
- Target key is `ROOT\AVSHWS\0000`.
- `ApiValidator` queues without error.
- Final test status is `Passed`.

The repository also includes a queue/monitor helper that reads controller credentials from `.env`:

```powershell
.\scripts\run-vhlk-tests.ps1
```

The failed-only entry point reads `.env` credentials and runs the current failed list:

```powershell
.\scripts\run-vhlk-failed-only.ps1
```

The failed-only runner writes `test-reports\vhlk-failed-only-<timestamp>` and delegates monitored vHLK execution to `test-reports\vhlk-oneclick-<timestamp>`.

> Source: https://learn.microsoft.com/en-us/windows-hardware/test/hlk/getstarted/step-6-select-and-run-tests
> Source: https://learn.microsoft.com/en-us/windows-hardware/test/hlk/user/hlk-studio---tests-tab

## 14. Expand HLK batches

After `ApiValidator` passes, schedule small batches before long reliability tests.

Suggested order:

1. Bring-up tests for the camera target.
2. Development and integration tests.
3. Camera preview and media capture tests.
4. Reinstall and PNP tests.
5. Sleep/reboot reliability tests.
6. Long-running camera preview or capture tests.

Record for each batch:

- project name
- product instance name
- target key
- selected tests
- start and end time
- final status
- generated HLK result package path

## Failure triage

### Build failure

1. Read first failing tool in console output.
2. Check missing dependency with `Get-Command <tool> -ErrorAction SilentlyContinue`.
3. Fix missing toolchain or code issue.
4. Re-run `.\scripts\build-all.ps1`.

### `driver.CleanCheckpointDirty`

1. Run `hyperv-clean-checkpoint.ps1 -ForceRefresh -EnableSsh`.
2. Run `hyperv-clean-validate.ps1`.
3. Re-run proof.

### Browser proof has live track but black image

1. Treat as failure.
2. Open `vm-webcam-proof.png`.
3. Read `vm-webcam-console.log`.
4. Check requested `SourceWindowMode` and `CaptureBackend` in `vm-session-status.json`.
5. Re-run the specific backend proof before re-running the wrapper.

### Settings UWP capture fails

1. Run the Settings/WGC case directly.
2. Confirm `SourceWindowTitle` is `Settings`.
3. Confirm `CaptureBackend` is `wgc`.
4. Collect screenshot and JSON artifacts.
5. Do not switch to host testing.

### Watcher service does not launch UI

1. Check `sc.exe qc VirtuaCamWatcher`.
2. Confirm service path ends in `VirtuaCamProcess.exe --service`.
3. Confirm `HKLM\SOFTWARE\VirtuaCam` has `VirtuaCamExe` and `ProcessExe`.
4. Stop `VirtuaCam.exe`.
5. Open the virtual camera with a DirectShow probe or another camera client.
6. Re-check process parent ID and command line.

### Menu hover shows blue spinner

1. Keep tray app open.
2. Hover the same menu path repeatedly.
3. Capture cursor samples if using automation.
4. Fail if wait cursor or app-starting cursor appears.
5. Re-test after any menu source enumeration change.

### HLK machine is not ready

1. Confirm `HLKSvc` is running on `driver-test`.
2. Confirm controller share is reachable from DUT.
3. Confirm machine name and IP resolution between `driver-test` and `vhlk`.
4. Remove stale HLK machine entry only if it points to old client registration.
5. Restart HLK client service and wait for heartbeat.

## Final release checklist

- `git status --short` reviewed.
- Targeted whitebox scripts passed.
- `.\scripts\build-all.ps1` passed.
- Clean checkpoint refreshed or validated.
- Three-method proof passed with screenshots.
- Service-trigger proof passed.
- Menu cursor regression passed.
- vHLK `ApiValidator` passed.
- All artifact paths copied into PR notes or test report.
- No credentials included in artifacts or docs.

