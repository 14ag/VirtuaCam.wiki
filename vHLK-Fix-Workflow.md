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

- [ ] Export current failed names from controller if possible.
- [ ] Use fallback `test-reports/vhlk-oneclick-20260512-202918/failed-test-names.txt` only if controller export is unavailable.
- [ ] Document impossible lab/tool blockers under `docs/` before skipping them.

### Stage 4 - Failed-Only vHLK

- [ ] Run `.\scripts\run-vhlk-tests.ps1 -TestNameListPath <failed-list>`.
- [ ] Stop at 10 failures.
- [ ] Patch, then rerun Stage 1 and Stage 2 before more vHLK.

## Current Automation Notes

- `hyperv-proof-chrome.ps1` now reads `DRIVER_TEST_VM_USERNAME` and `DRIVER_TEST_VM_PASSWORD` from `.env` for noninteractive runs.
- Chrome proof waits for settled interactive readiness after driver-install reboot before opening the browser proof.
- Browser proof and held-session readiness windows are `240` seconds so the scheduled task start delay does not consume the whole proof window.
