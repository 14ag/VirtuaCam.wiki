# vHLK Fix Workflow

This page is the current checklist for `audio-feature-vhlk`. Run stages in order. Fix batches use local and `driver-test` gates only; vHLK is run only as selected or failed-only after those gates pass.

## Baseline

- Latest failed-set retest: `test-reports/vhlk-oneclick-20260520-011523`.
- Latest failed-name export: `test-reports/vhlk-failed-export-20260520-004706`.
- Latest remaining export: `test-reports/vhlk-remaining-export-20260520-012807`, `112/113` passed and `1` failed/manual.
- Current failed-set retest status: H264 record retest selected `1`, passed `1`, failed `0`.
- Manual lab item:
  - `Camera Driver Usage Indicator Manual Test`
- Retested driver failed set:
  - `Camera Driver Test - Video Capture (Record) - Record 30 seconds of 720p Video from Capture pin to H264 file (Video Only)`
- Resume rule: export live non-passed tests with `scripts\export-vhlk-remaining-tests.ps1`, then pass its `remaining-test-names.txt` to `run-vhlk-tests.ps1 -TestNameListPath`.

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
- [x] Run `.\scripts\test-setup-registry-debug-mic.ps1`.
- [x] Run `.\scripts\test-code-review-20260511.ps1`.
- [x] Run `.\scripts\test-frame-ex-abi.ps1`.
- [x] Run `.\scripts\test-camera-profile-contract.ps1`.
- [x] Run `.\scripts\test-driver-pnp-contract.ps1`.
- [x] Run `.\scripts\test-ai-window-cli.ps1`.
- [x] Run `.\scripts\build-all.ps1 -Clean`.

### Stage 2 - Driver-Test Gate

- [x] Run `.\scripts\test-driver-dshow-probe.ps1 -Modes list,yuy2,nv12,rgb32,video2`.
- [x] Run `.\scripts\hyperv-proof-windows-camera.ps1 -VmName driver-test -CheckpointName clean -CaptureBackend wgc`.
- [x] Windows Camera proof runs the virtual microphone IOCTL fuzz check inside `driver-test`.
- [x] Do not run Chrome or browser proof unless explicitly requested.

Current pass artifacts:

- DirectShow: `test-reports/driver-test-dshow-20260520-010949/summary.json`
- Windows Camera: `test-reports/windows-camera/20260520-011206/windows-camera-proof.json`

### Stage 3 - Failed-Only vHLK Prep

- [x] `.\scripts\run-vhlk-failed-only.ps1` exports current failed names from controller when no list is provided.
- [x] Use fallback `test-reports/vhlk-oneclick-20260512-202918/failed-test-names.txt` only if controller export is unavailable.
- [x] Document impossible lab/tool blockers under `docs/` before skipping them.
- [x] `.\scripts\run-vhlk-failed-only.ps1` filters documented lab/tool blockers from `docs\vhlk-blocked-test-names.txt`.

### Stage 4 - Failed-Only vHLK

- [x] Run `.\scripts\run-vhlk-failed-only.ps1`.
- [x] Stop at 2 failures for research.
- [ ] Stop at 10 failures if the 2-failure research gate is disabled or bypassed.
- [x] Patch current failed set, then rerun Stage 1 and Stage 2 before retesting the failed set.
- [x] Retest the failed vHLK set before resuming the rest of the playlist.
- [x] Do not restart completed playlist tests after fixing the 2-failure research set.
- [x] After the failed set passes, run `scripts\export-vhlk-remaining-tests.ps1` and resume vHLK with `remaining-test-names.txt`.
- [x] Failed-only monitor counts the selected test list as the run total. Whole-project size is kept separately as `ProjectTotal`.
- [x] Failed-only clean/cancel touches only selected tests, so unrelated project results stay intact.

Current result:

- `test-reports/vhlk-oneclick-20260520-011523`
- Selected H264 record retest passed `1/1`.
- Usage Indicator remains a manual lab item. Resume uses live non-passed export. Do not run the full project until remaining selected tests pass.

### Stage 5 - Final Verification

- [ ] After the last queued vHLK test passes, run final full vHLK sanity from the start.
- [ ] After final full vHLK sanity passes, rerun local and `driver-test` gates.
- [ ] Update documentation after final verification passes.

## Current Automation Notes

- Windows Camera proof defaults `-HeldSessionTimeoutSeconds 300`.
- Windows Camera proof writes `audio-ioctl-fuzz.txt` after `install-all.ps1` installs `virtuacam_mic.sys`.
- `scripts\export-vhlk-failed-tests.ps1` fresh-starts `vhlk`, exports controller failed names into `test-reports\vhlk-failed-export-*`, and writes `export-incomplete.json` on incomplete export.
- `scripts\install-driver-for-vhlk.ps1` restores `driver-test` from checkpoint `clean`, installs staged `output\` artifacts, and leaves them installed for HLK.
- `scripts\export-vhlk-failed-tests.ps1` reads credentials inside its protected block and writes `export-incomplete.json` when credential setup fails.
- `scripts\install-driver-for-vhlk.ps1` reads credentials inside its protected block and writes `error.txt` when credential setup fails.
- Child-script calls use `$LASTEXITCODE` checks for export, install, and vHLK run exit status.
- `scripts\run-vhlk-failed-only.ps1` fresh-starts `vhlk`, restores `driver-test` from checkpoint `clean`, exports failed names, filters `docs\vhlk-blocked-test-names.txt`, installs the staged driver in the DUT, then runs `run-vhlk-tests.ps1` with `-ResearchGateFailureCount 2`, `-StopOnFailureCount 10`, and `-MaxControllerReconnectFailures 5`.
- `scripts\run-vhlk-tests.ps1` fresh-starts VMs and installs the staged driver by default. Use `-SkipFreshStart` and `-SkipDutInstall` only from wrappers that already performed those steps.
- `scripts\run-vhlk-tests.ps1 -TestNameListPath <failed-list>` monitors only selected tests for `Total`, `Completed`, pass/fail, queue, and groups so the run exits when the failed-only list finishes.
- `scripts\export-vhlk-remaining-tests.ps1` reads live HLK project status and writes `remaining-test-names.txt` for tests where `Status` is not `Passed`.
- Preview sample-grabber image-pin tests use mixed preview/image formats. Driver frame copy uses the requesting pin's selected `KS_VIDEOINFOHEADER` and falls back to per-pin synthesized frames when the shared source format differs.
- H264 record uses 1280x720 `VIDEOINFO2` capture ranges. DirectShow legacy `VIDEOINFO` enumeration remains on the reduced set used by the local probe gate.
- In selected mode, `run-vhlk-tests.ps1` also scopes result cleanup and queued/running cancellation to the selected tests.
- `scripts\run-vhlk-tests.ps1` stops after 5 consecutive controller reconnect failures and writes `controller-reconnect-limit.json`.
- `scripts\run-vhlk-tests.ps1` preserves selected-test array semantics when only one failed test is selected.
- `scripts\filter-vhlk-test-list.ps1` removes documented lab/tool blockers from a failed-name list and writes a filtered failed-only list.
- `docs\vhlk-blocked-test-names.txt` is the default machine-readable blocked-test list.
- `batch-scripts\vhlk-tasklist.bat` provides a menu using `[selector](../batch-scripts/binaries/selector.bat)`.
- The batch local gate uses `$ErrorActionPreference='Stop'` so the menu fails on the first failed gate.
- If controller export has no failed tests, `scripts\run-vhlk-failed-only.ps1` exits successfully without reinstalling or queuing vHLK.
- Local gates include `scripts\test-ai-window-cli.ps1`, which checks the headless `VirtuaCam.exe --windows` capturable-window JSON path. The flag enumerates windows that can be captured.
