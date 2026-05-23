# VirtuaCam Code Review Guide

Use this guide when reviewing VirtuaCam for bugs, quality, security, performance, efficiency, and end-to-end behavior. A good review proves that the pieces still work together:

```text
Producer -> DirectPortBroker.dll -> DriverBridge -> avshws.sys -> Windows camera client
```

This is not a lint checklist. Report only concrete issues with a real failure mode, clear evidence, and a validation path.

## Reviewer Output

Every review should produce:

1. Scope summary: changed areas, reviewer assumptions, and files reviewed.
2. Functional summary: whether producer, broker, driver bridge, driver, install, and camera-client behavior still line up.
3. Findings table: severity, confidence, file/line, category, failure scenario, fix, and smallest test that would catch it.
4. Security notes: only high-confidence issues with a concrete exploit or privilege-boundary scenario. Use confidence >= 80% for reported security findings.
5. Validation log: commands run, VM used, artifacts inspected, and tests skipped with reason.

Do not report style-only issues unless they violate a repo rule or hide a real bug.

## Evidence Sources

Read repo evidence first:

- `AGENTS.md`: repo automation, driver-test VM, and wiki rules.
- `README.md`, `CONTRIBUTING.md`, `SECURITY.md`: build, install, validation, and reporting expectations.
- `wiki/Architecture.md`, `wiki/Testing.md`, `wiki/Development-Guide.md`: current architecture and proof gates.
- `shared/VirtuaCamDriverAbi.h`: driver/user-mode ABI constants, status prefix, and FrameEx header.
- `scripts/tools/artifact-manifest.ps1`: build/install artifact contract.

External standards to validate against:

- Microsoft Driver Security Checklist: <https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-checklist>
- Microsoft kernel-driver privileged behavior guidance: <https://learn.microsoft.com/en-us/windows-hardware/drivers/driversecurity/driver-security-dev-best-practices>
- C++ Core Guidelines: <https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines>
- SEI CERT C++ Coding Standard: <https://wiki.sei.cmu.edu/confluence/spaces/cplusplus/overview>

## Review Workflow

1. Establish scope.
   - Run `git status --short`.
   - Identify whether review is full-project, branch diff, staged diff, or a named subsystem.
   - Preserve unrelated dirty work. Current known unrelated state may include deleted `next task2.txt`; do not restore it unless asked.

2. Read applicable rules and docs.
   - Read root `AGENTS.md`.
   - If any driver file under `driver-project/` is in scope, validate the change against current repo rules, Microsoft driver guidance, and the relevant driver test gate.
   - If docs are in scope, check root docs and matching wiki pages.

3. Map data flow.
   - Confirm producer source selection reaches `VirtuaCamProcess.exe`.
   - Confirm producer shared texture/fence manifest reaches `DirectPortBroker.dll`.
   - Confirm broker frame value, D3D flush, and texture handoff reach `DriverBridge`.
   - Confirm `DriverBridge` selects the AVStream camera and sends FrameEx or legacy BGR24 correctly.
   - Confirm `avshws.sys` exposes formats, accepts properties, fills stream buffers, and serves Windows camera clients.

4. Run focused passes.
   - Bug hunt: nulls, stale state, bad dimensions, bad HRESULT/NTSTATUS handling, wrong fallback, off-by-one sizes.
   - Quality: ownership, cleanup, clear failure paths, duplicate state, API misuse, testability.
   - Security: trust boundaries, access control, buffer validation, untrusted handles/names, code loading, signing, secrets.
   - Performance/efficiency: per-frame allocations, polling, D3D readback, redundant discovery, logging volume, blocking waits.
   - Integration: build/install artifacts, ABI compatibility, tray UI, source modes, audio mode, VM proofs, HLK impact.

5. Validate findings.
   - Drop findings without concrete repro, failure scenario, or exploit path.
   - For security findings, require attacker/control/entry point/impact.
   - For driver findings, include the repo rule, Microsoft driver guidance, or test gate used.
   - For test gaps, name the smallest script or new test that should catch the issue.

## Areas To Check

### Driver and KS Boundary

| Area | Check | Validate Against |
| --- | --- | --- |
| KS property access | Every private property handler uses dynamic access checks and correct read/write permissions. | `driver-project/filter.cpp`; Microsoft driver security checklist |
| User buffers | User-mode property data is probed and copied before driver use; no direct trust in METHOD_NEITHER pointers. | `ProbeForRead`, `ProbeForWrite`, `CopyPropertyDataFromCaller`, `CopyPropertyDataToCaller`; Microsoft kernel-driver privileged behavior guidance |
| Buffer sizes | Scalar properties require exact sizes; FrameEx rejects short, oversized, mismatched, or overflowed lengths. | `VIRTUACAM_FRAME_EX_HEADER`; SEI CERT C++ integer and memory safety rules |
| FrameEx gate | Driver only accepts BGRA/RGB32/NV12 uploads for negotiated output formats and preserves legacy BGR24 fallback. | `shared/VirtuaCamDriverAbi.h`, `driver-project/hwsim.cpp`, `software-project/src/VirtuaCam/DriverBridge.cpp`; `scripts/test-frame-ex-abi.ps1` |
| Status ABI | V1 status prefix stays 112 bytes; v2 fields append without breaking older callers. | `VIRTUACAM_DRIVER_STATUS_V1_SIZE`; `scripts/test-frame-ex-abi.ps1` |
| IRQL and paging | Pageable code is not called at elevated IRQL; spin-lock blocks do not allocate, block, or touch pageable memory. | Microsoft driver guidance; Driver Verifier results |
| Synchronization | Frame buffers, scatter/gather lists, events, counters, DPC/timer state, and stop/pause paths have safe lock ordering. | `driver-project/hwsim.cpp`; Driver Verifier and VM proof gates |
| Pool lifetime | NonPagedPool allocations have one owner and all failure paths free prior allocations. | Microsoft driver security checklist; Driver Verifier results |
| Event handles | Client request events use `ObReferenceObjectByHandle`, correct access masks, requestor mode, clear/deref discipline. | Microsoft driver security checklist |
| PnP and power | start/stop/pause/remove/power transitions cancel timers/DPCs, stop streaming, free buffers, and leave no stale device state. | Hyper-V clean validation and camera proof gates |
| INF and signing | Package keeps `PnpLockdown=1`, DIRID 13, correct `ServiceBinary`, catalog signing, and test-signing boundaries. | `scripts/test-code-review-20260511.ps1`; Microsoft driver package guidance |

### User-Mode Runtime

| Area | Check | Validate Against |
| --- | --- | --- |
| Driver discovery | `DriverBridge` selects the intended AVStream camera, scores device paths correctly, and retries recoverable send failures. | `software-project/src/VirtuaCam/DriverBridge.cpp`; VM camera proof gates |
| Property API | `DriverBridge` uses `IOCTL_KS_PROPERTY`, `IKsControl`, and `IKsPropertySet` consistently, with correct support checks and HRESULT handling. | `scripts/test-code-review-20260511.ps1` |
| Geometry sync | Active width, height, format, stride, aspect masks, and upload masks stay consistent across status query, staging textures, FrameEx, and legacy fallback. | `shared/VirtuaCamDriverAbi.h`; `driver-project/README.md`; `software-project/README.md` |
| D3D handoff | Broker, producer hosts, and multiplexer signal fences and flush before publishing frame values. | `Broker.cpp`, `Process.cpp`, `Multiplexer.cpp`; `scripts/test-code-review-20260511.ps1` |
| Manifest trust | Shared manifests validate magic, version, owner PID, nonce, bounded names, adapter LUID, and expected producer list before use. | `Tools.cpp`, `Discovery.cpp`, `Broker.cpp`; SEI CERT C++ string and object lifetime rules |
| Handle safety | User-mode does not trust raw shared handle values from producer manifests as owned handles. | `Multiplexer.cpp`; Microsoft privileged-behavior guidance |
| DLL loading | Dynamic loads use expected names and search behavior; missing exports fail closed with useful logs. | `App.cpp`, `CMakeLists.txt`; C++ Core Guidelines resource/error sections |
| Service startup | Watcher service verifies installed executable hash and does not let untrusted environment variables control service launch. | `Process.cpp`; `scripts/test-code-review-20260511.ps1` |
| Registry settings | HKCU settings for aspect, source, PIP, and audio are bounded, typed, and have safe defaults. | `Config.cpp`, `App.cpp`, `UI.cpp`; Microsoft Windows app security guidance |
| WASAPI/audio | Device enumeration, default fallback, camera-passthrough mic match, stop/start, and thread cleanup handle device disappearance. | `WASAPI.cpp`, `App.cpp`; `scripts/test-host-camera-passthrough-audio-config.ps1` |

### Functional Integration

| Requirement | Check |
| --- | --- |
| Source modes | `Off`, camera passthrough, window capture, display capture, image files, video files, and discovered DirectPort producer paths produce expected frames or default feed. |
| Camera clients | Browser `webcam.html`, Windows Camera, and DirectShow probe see usable camera formats and non-black output. |
| Aspect/formats | 1280x720, 640x480, 720x1280, and 480x640 stay advertised and selected according to preferred/allowed aspect policy. |
| FrameEx fallback | BGRA32/NV12 FrameEx path works when driver advertises support and legacy BGR24 path still works when unsupported or failed. |
| Build/install | `build-all.ps1` stages exactly the artifacts expected by `VirtuaCamSetup.exe` and `artifact-manifest.ps1`. |
| Logs/artifacts | Runtime logs are useful under `-debug`; no high-volume logs or PPM dumps occur in normal startup. |
| VM discipline | Driver install, fuzz, crash repro, verifier, and camera proof run in `driver-test`, not on the host. |

### Security Review Passes

| Pass | What To Check | Report Only If |
| --- | --- | --- |
| Input validation | KS properties, shared manifests, registry values, script parameters, file paths, command args. | Controlled input reaches sensitive operation with missing or wrong validation. |
| Access control | Device access, property access, file mappings, named objects, service/install operations. | Unauthorized user/process can cross a privilege or trust boundary. |
| Crypto/secrets/signing | Test certificates, `.env`, service hash verification, driver catalog, package trust. | Secret exposure, signing bypass, or trust check bypass is concrete. |
| Code execution | DLL loading, service startup, process launch, PowerShell scripts, producer module loading. | Attacker controls code path, binary path, script text, or loaded module. |
| Data exposure | Logs, screenshots, dumps, artifacts, browser proof output, registry export. | Sensitive data or credentials leave trusted boundary. |
| Concurrency/state | Race in producer trust, shared manifests, client connect/disconnect, driver event objects, DPC/stop paths. | Interleaving is reachable and causes privilege, memory, or functional break. |
| Trust boundaries | Producer process to broker, broker to app, app to driver, host to guest VM, HLK controller to DUT. | Boundary is crossed without validating identity, nonce, access, or ownership. |

Exclude low-confidence security noise. Do not report DoS-only, rate-limit-only, generic hardening, or outdated dependency findings unless there is direct exploit impact for this project.

### Quality and Performance Passes

| Area | Check |
| --- | --- |
| Resource ownership | Prefer RAII in user mode; in driver mode, every allocation, reference, timer, DPC, handle, COM object, and mapping has one cleanup path. |
| Error handling | `HRESULT`, `NTSTATUS`, Win32 errors, and PowerShell failures are checked at the layer that can recover or log useful state. |
| Edge cases | No devices, missing broker DLL, missing driver, disconnected producer, zero dimensions, odd NV12 height, unsupported format, VM reboot, stale checkpoint. |
| Per-frame work | Avoid per-frame process snapshots, file mapping opens, allocations, shader compile, logging, or blocking waits unless explicitly bounded. |
| Throttling | Discovery, default frame refresh, producer idle backoff, app send cadence, and retry behavior match documented frame goals. |
| Copy paths | Understand D3D staging readback as current boundary; avoid new unnecessary CPU copies or color conversions. |
| Debug behavior | Heavy logs, PPM dumps, proof launchers, and diagnostics stay behind debug or explicit script switches. |
| Script efficiency | PowerShell scripts use repo helpers, explicit paths, strict errors, hidden background processes where appropriate, and predictable artifact paths. |

## Validation Matrix

Run the smallest gate that proves the reviewed surface. Driver tests must run in `driver-test`; credentials come from `.env` or runtime parameters and must not be committed.

| Surface | Minimum Validation |
| --- | --- |
| Documentation only | Path/link check for referenced files and scripts; no VM test required. |
| Baseline static review | `.\scripts\test-code-review-20260511.ps1`; `.\scripts\test-frame-ex-abi.ps1`; `.\scripts\test-performance-audit.ps1 -SkipBuild -SkipRuntime` |
| User-mode runtime | `.\scripts\build-all.ps1`; targeted host proof if no driver behavior changed. |
| Full package/build/install | `.\scripts\build-all.ps1`; verify `output\` against `scripts\tools\artifact-manifest.ps1`; elevated `.\output\VirtuaCamSetup.exe --install` only when install validation is in scope. |
| Driver/KS property security | `.\scripts\test-ks-invalid-buffer-fuzz.ps1 -VmName driver-test` |
| Driver/runtime integration | `.\scripts\hyperv-clean-validate.ps1 -VmName driver-test`; `.\scripts\hyperv-proof-chrome.ps1 -VmName driver-test`; collect `test-reports\`. |
| Windows Camera behavior | `.\scripts\hyperv-proof-windows-camera.ps1 -VmName driver-test` or `.\scripts\host-windows-camera-proof.ps1` when host validation is appropriate. |
| Browser capture behavior | `.\scripts\host-media-capture-auto-proof.ps1`; for VM proof use `.\scripts\playwright-vm-webcam-proof.ps1` through Hyper-V harness. |
| Audio passthrough | `.\scripts\test-host-camera-passthrough-audio-config.ps1` |
| HLK/vHLK | `.\scripts\hyperv-hlk-preflight.ps1`; `.\scripts\run-vhlk-tests.ps1`; record controller, pool, target, pass/fail counts, and queued tests. |

Passing criteria for camera proof:

- Browser proof reaches `phase=live`.
- `videoWidth` and `videoHeight` are non-zero.
- Screenshot shows selected source content, not black output.
- Windows Camera opens `Virtual Camera Driver` and shows expected frame.
- BSOD, guest reboot, stale `ROOT\AVSHWS`, failed install, or dirty clean checkpoint is a hard failure for driver work.

## Finding Template

```markdown
## Finding: <short title>

- Severity: Critical | Important | Medium | Low
- Confidence: <0-100>
- Category: bug | security | quality | performance | integration | test-gap
- Location: `<path>:<line>`
- Evidence: <specific code path, state, or validation result>
- Failure scenario: <concrete input/action/interleaving and observed break>
- Security exploit scenario: <attacker, controlled input, entry point, impact; omit for non-security>
- Validate against: <repo rule, external standard, Microsoft guidance, or script>
- Fix direction: <smallest safe code or test change>
- Test: <smallest command or new test that would catch it>
```

## Completion Checklist

- Scope and changed surfaces are named.
- Applicable repo rules, Microsoft guidance, and driver test gates were consulted for driver-facing review.
- Producer -> broker -> bridge -> driver -> camera-client flow was checked when behavior changed.
- ABI compatibility was checked when touching `shared/`, FrameEx, status, aspect, formats, or KS properties.
- Security categories were covered and low-confidence noise was filtered out.
- Performance review checked per-frame work, throttling, copies, and debug-only output.
- Build/install artifact alignment was checked when staging, setup, scripts, or binaries changed.
- VM-only driver validation used `driver-test`.
- Review notes include tests run, tests skipped, and artifact paths.
- Any documentation change has matching wiki update when `wiki/` exists locally.
