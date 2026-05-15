# vHLK Fix Workflow

This page is the current checklist for `vhlk-fixes`. Run stages in order. Fix batches use local and `driver-test` gates only; vHLK is run only as failed-only after those gates pass.

## Baseline

- Latest saved vHLK run: `test-reports/vhlk-oneclick-20260513-021033`.
- Saved result: `113` total, `26` passed, `77` failed, `7` not run, `2` queued, and `1` running when the controller/session broke.
- Complete fallback failed-name list: `test-reports/vhlk-oneclick-20260512-202918/failed-test-names.txt`.

## Workflow Checklist

### Stage 0 - Rules

- [x] Stay on `vhlk-fixes`.
- [x] Preserve existing user changes.
- [x] Do not run full vHLK during fix batches.
- [x] Use PowerShell automation and `.env` VM credentials.
- [x] Read PDF TOC/first pages before citing PDFs for driver changes.

### Stage 1 - Local Gate

- [x] Parse changed/key PowerShell scripts.
- [x] Run `.\scripts\test-vhlk-runner-flow.ps1`.
- [x] Run `.\scripts\test-code-review-20260511.ps1`.
- [x] Run `.\scripts\test-frame-ex-abi.ps1`.
- [x] Run `.\scripts\test-camera-profile-contract.ps1`.
- [x] Run `.\scripts\test-driver-pnp-contract.ps1`.
- [x] Run `.\scripts\test-ai-window-cli.ps1`.
- [x] Run `.\scripts\build-all.ps1 -Clean`.

### Stage 2 - Driver-Test Gate

- [x] Run `.\scripts\test-driver-dshow-probe.ps1 -Modes list,yuy2,nv12,rgb32,video2`.
- [x] Run `.\scripts\hyperv-proof-windows-camera.ps1 -VmName driver-test -CheckpointName clean -CaptureBackend wgc`.
- [x] Run `.\scripts\hyperv-proof-chrome.ps1 -VmName driver-test -CheckpointName clean -SourceWindowMode Notepad -CaptureBackend printwindow`.
- [x] Confirm browser proof reports `1920x1080`.

Current pass artifacts:

- DirectShow: `test-reports/driver-test-dshow-20260513-064330/summary.json`
- Windows Camera: `test-reports/windows-camera/20260513-064935/windows-camera-proof.json`
- Browser: `test-reports/playwright/browser-proof-20260513-074810/vm-webcam-proof.json`

### Stage 3 - Failed-Only vHLK Prep

- [x] Export current failed names from controller if possible.
- [x] Use fallback `test-reports/vhlk-oneclick-20260512-202918/failed-test-names.txt` only if controller export is unavailable.
- [x] Document impossible lab/tool blockers under `docs/` before skipping them.
- [x] Filter documented lab/tool blockers with `.\scripts\filter-vhlk-test-list.ps1`.

### Stage 4 - Failed-Only vHLK

- [x] Run `.\scripts\run-vhlk-tests.ps1 -TestNameListPath <failed-list>`.
- [x] Stop at 2 failures for research.
- [ ] Stop at 10 failures if the 2-failure research gate is disabled or bypassed.
- [ ] Patch, then rerun Stage 1 and Stage 2 before more vHLK.
- [x] Failed-only monitor counts the selected test list as the run total. Whole-project size is kept separately as `ProjectTotal`.
- [x] Failed-only clean/cancel touches only selected tests, so unrelated project results stay intact.

Current failed-only result:

- `test-reports/vhlk-oneclick-20260515-111336`
- Failed tests: `DF - PNP Remove Device Test (Reliability)`, `DF - Reinstall with IO Before and After (Reliability)`
- Current fix target: PnP removal policy and outstanding-open handling for root virtual camera reinstall/remove cycles.

## Current Automation Notes

- `hyperv-proof-chrome.ps1` now reads `DRIVER_TEST_VM_USERNAME` and `DRIVER_TEST_VM_PASSWORD` from `.env` for noninteractive runs.
- Chrome proof waits for settled interactive readiness after driver-install reboot before opening the browser proof.
- Browser proof and held-session readiness windows are `240` seconds so the scheduled task start delay does not consume the whole proof window.
- `scripts\export-vhlk-failed-tests.ps1` exports controller failed names into `test-reports\vhlk-failed-export-*`.
- `scripts\install-driver-for-vhlk.ps1` installs staged `output\` artifacts into `driver-test` and leaves them installed for HLK.
- `scripts\run-vhlk-failed-only.ps1` exports failed names, installs the staged driver in the DUT, then runs `run-vhlk-tests.ps1` with `-ResearchGateFailureCount 2`, `-StopOnFailureCount 10`, and `-MaxControllerReconnectFailures 5`.
- `scripts\run-vhlk-tests.ps1 -TestNameListPath <failed-list>` monitors only selected tests for `Total`, `Completed`, pass/fail, queue, and groups so the run exits when the failed-only list finishes.
- In selected mode, `run-vhlk-tests.ps1` also scopes result cleanup and queued/running cancellation to the selected tests.
- `scripts\run-vhlk-tests.ps1` stops after 5 consecutive controller reconnect failures and writes `controller-reconnect-limit.json`.
- `scripts\run-vhlk-tests.ps1` preserves selected-test array semantics when only one failed test is selected.
- `scripts\filter-vhlk-test-list.ps1` removes documented lab/tool blockers from a failed-name list and writes a filtered failed-only list.
- `batch-scripts\vhlk-tasklist.bat` provides a menu using `[selector](../batch-scripts/binaries/selector.bat)`.
- The batch local gate uses `$ErrorActionPreference='Stop'` so the menu fails on the first failed gate.
- If controller export has no failed tests, `scripts\run-vhlk-failed-only.ps1` exits successfully without reinstalling or queuing vHLK.
- Local gates include `scripts\test-ai-window-cli.ps1`, which checks the headless `VirtuaCam.exe --windows` capturable-window JSON path.
