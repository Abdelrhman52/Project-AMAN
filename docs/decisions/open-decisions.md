# Open Decisions and Source-Conflict Register

| Control | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task | W1-AE-01 / P0.3 / D-02 |
| Document ID | AMAN-OD-W1-AE-01 |
| Version | 0.2-draft |
| Status | Complete source-derived register; decisions remain OPEN until evidence and project approval exist |
| Owner | AE — Abdelrahman El-Tayeb (D-02 / interface coordination) |
| Source | AMAN-MRS-001 §18; AMAN-RCR-001 §4–5; RTM; 12-Week Execution Plan |

## 1. Governing rule

The MRS/RCR identify eight conflicts (C-01…C-08) and 24 open engineering decisions (OD-01…OD-24). **None is closed by this architecture draft.** The team plan assigns work-package accountability and evidence handoffs; it does not override the MRS statement that formal requirement/decision owners are not specified. The “evidence-preparation workstream” column below is a project-plan coordination mapping only, not a formal decision-authority assignment.

## 2. Source conflicts (C-01…C-08)

| ID | Topic | Source alternatives / conflict | Affected requirement / artefact | Evidence / closure route |
|---|---|---|---|---|
| C-01 | Lens focus variant/state | Blueprint §4.1 and Stereo Guide §2.3 describe adjustable-focus lenses and recommend a repeatable secured focus; Technical Report §5.2 identifies the supplied project units as fixed-focus and requires physical verification. | AMAN-HW-004 / camera inventory / calibration identity | Physically inspect both lenses; confirm exact variant and focus mechanism; record repeatability and sharpness near/mid/far before calibration. |
| C-02 | Head-frame axes | Technical Report §6.3 proposes X forward, Y left, Z up; Blueprint §7.6 illustrates +Z forward, +X right with θ = atan2(X,Z). | AMAN-SPA-011 / `coordinate-frames.md` / bearing and transform fields | Approve one mechanical drawing datum and axis/sign convention; test known left/right/up/forward targets and calibrated transforms. |
| C-03 | Spatial-audio development stages | Blueprint §7.5 sequence A–D differs from Technical Report §12.3 sequence for sectors, speech, proximity, HRTF and head orientation. | AMAN-AUD-016 / audio plan and milestone sequencing | Project team approves one phased audio roadmap; use the current 12-week plan only as schedule context, not as an inferred technical resolution. |
| C-04 | Wireless audio timing | Technical Report §5.4 says wired first and wireless only after latency/reliability tests; Blueprint allows Bluetooth convenience for early trials while requiring measurement and wired bench. | AMAN-HW-007 / AudioCommand playback path / headset configuration | Select the bench and supervised-trial connection separately; compare latency, dropout, intelligibility, ambient hearing and comfort. |
| C-05 | Data-contract field sets | Blueprint §8.3, Technical Report Appendix B.1 and Stereo Guide Appendix B use different message sets and names (e.g. timestamps, range, bearing, geometry/semantic fields). | AMAN-SW-003, AMAN-SPA-003, AMAN-ARB-012 / seven canonical draft contracts | Approve one canonical schema, source-field mapping, null/validity semantics and version policy through interface review; current contracts remain proposed only. |
| C-06 | Requirement/test ID collisions and roadmap phase numbering | Blueprint SYS/V IDs and P0–P7 differ from Technical Report SYS/V IDs and P0–P8; the same short IDs are reused with different meanings. | AMAN-VAL-003 / AMAN-INT-001 / schedule citations | Use explicit MRS IDs for requirements and Technical Report V-01…V-18 for the current plan references; retain historic collisions and approve the project-wide convention. |
| C-07 | Illustrative focal length in uncertainty figures | Blueprint Fig. 4.6 uses f = 700 px and Technical Report Fig. 8 uses f = 2700 px; both are illustrative and neither is a measured prototype value. | AMAN-STE-018 / calibration and uncertainty examples | Do not use either figure as device calibration; calculate f from the actual calibrated runtime image mode and record the calibration identity. |
| C-08 | Technical Report document version labelling | Cover/title says ver2.1, while footers/closing line/metadata contain ver2 / Version 2.0. | Source citation/document control only; no architecture interface should infer revision from footer text. | Cite the authoritative title/document-control version as ver2.1 and preserve the inconsistency in the document register until document control issues a corrected source. |

## 3. Open engineering decisions (OD-01…OD-24)

All decisions below remain `OPEN`. The source MRS records the decision owner as “TBD — not specified in the sources”. Suggested evidence-preparation workstreams are grounded in the 12-Week Execution Plan team roles and package ownership (pp.3–4, 9–10); they do not constitute formal closure or approval.

### OD-01 — Camera lens focus variant and state

- **Current source position:** AMAN-HW-004
- **MRS dependencies:** BP/SG adjustable-focus vs TR supplied pair described as fixed-focus (C-01).
- **Affected risk:** Miscalibration if focus drifts or variants differ.
- **Evidence required:** Physical inspection of both modules; sharpness near/mid/far.
- **Required tests / evidence gate:** V-03 focus repeatability.
- **Evidence-preparation workstream:** ZH — Stereo/Calibration with SM — physical carrier inspection.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-02 — Stereo baseline

- **Current source position:** AMAN-STE-002; AMAN-MEC-002
- **MRS dependencies:** 45–50 mm remains a provisional test point.
- **Affected risk:** Near-field blind region vs depth sensitivity/error.
- **Evidence required:** Near-field common overlap, occlusion and depth uncertainty.
- **Required tests / evidence gate:** Near/far depth accuracy and overlap tests.
- **Evidence-preparation workstream:** SM — mechanical measurement; ZH — stereo metrology.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-03 — Image mode / resolution

- **Current source position:** AMAN-STE-025
- **MRS dependencies:** TBD after benchmarking; compare 640×480 and higher modes.
- **Affected risk:** CPU load vs depth detail/FOV.
- **Evidence required:** FOV, resolution, frame rate, CPU and depth quality.
- **Required tests / evidence gate:** Full-pipeline benchmark.
- **Evidence-preparation workstream:** MK acquisition + ZH stereo + MT YOLO; KO measures.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-04 — Maximum acceptable frame skew

- **Current source position:** AMAN-ACQ-006
- **MRS dependencies:** Must be derived experimentally; no numeric limit is supplied.
- **Affected risk:** Too loose biases depth; too tight rejects too many pairs.
- **Evidence required:** Skew distribution under head motion and representative workload.
- **Required tests / evidence gate:** V-02/V-03 timing tests.
- **Evidence-preparation workstream:** MK camera synchronisation; KO instrumentation/test.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-05 — Depth operating range and error limits

- **Current source position:** AMAN-STE-020; AMAN-PERF-003
- **MRS dependencies:** TBD.
- **Affected risk:** Unsupported range/accuracy claims.
- **Evidence required:** Accuracy and valid-depth ratio across target ranges and scenes.
- **Required tests / evidence gate:** V-05/V-08/V-09 depth tests.
- **Evidence-preparation workstream:** ZH stereo; KO validation.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-06 — YOLO model, runtime, input size, cadence, class list and thresholds

- **Current source position:** AMAN-SEM-003…005
- **MRS dependencies:** Compact model / NCNN or another CPU runtime are candidates only.
- **Affected risk:** CPU contention may delay geometric processing.
- **Evidence required:** Per-class precision/recall, latency, CPU and thermal measurements under concurrent stereo.
- **Required tests / evidence gate:** V-06 / V-10.
- **Evidence-preparation workstream:** MT — AI/Object Recognition; KO measures.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-07 — Head coordinate frame convention

- **Current source position:** AMAN-SPA-011
- **MRS dependencies:** Sources differ under C-02; no canonical head axis convention is approved.
- **Affected risk:** Direction/sector sign errors and incorrect transform.
- **Evidence required:** Approved mechanical drawing and transform/sign checks.
- **Required tests / evidence gate:** Known-target physical sign test.
- **Evidence-preparation workstream:** SM mechanical drawing + ZH transform evidence + AE interface control; approval authority TBD.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-08 — Audio transducer and wireless use

- **Current source position:** AMAN-HW-007
- **MRS dependencies:** Wired bench, open-ear/bone-conduction for trials; Bluetooth timing conflict C-04.
- **Affected risk:** Late/missing cue, masking ambient hearing, poor comfort.
- **Evidence required:** Latency, intelligibility, ambient awareness and comfort.
- **Required tests / evidence gate:** Per-candidate headset/audio tests.
- **Evidence-preparation workstream:** MK audio/DSP; KO trial measurement.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-09 — USB audio adapter model

- **Current source position:** AMAN-HW-006
- **MRS dependencies:** Generic adapter for bench; UGREEN CM383 is only an upgrade candidate.
- **Affected risk:** Driver, noise, channel-map and latency incompatibility.
- **Evidence required:** ALSA support, noise floor, channel map and latency.
- **Required tests / evidence gate:** Audio path verification.
- **Evidence-preparation workstream:** MK — Audio/DSP.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-10 — IMU need and model

- **Current source position:** AMAN-HW-005; AMAN-IMU-*
- **MRS dependencies:** Optional/deferred experiment; MPU-6050 is a candidate, not an approved selection.
- **Affected risk:** Drift and uncalibrated frame alignment.
- **Evidence required:** Drift, noise, mounting alignment and measurable cue-stability benefit.
- **Required tests / evidence gate:** Head-orientation tests.
- **Evidence-preparation workstream:** MK electronics + SM mount + AE frame/interface review; implementation remains deferred.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-11 — Battery and regulator

- **Current source position:** AMAN-ELE-003; AMAN-ELE-005
- **MRS dependencies:** Do not select until load profile is measured.
- **Affected risk:** Undervoltage, unsafe thermal/load profile, unrealistic runtime.
- **Evidence required:** 5 V/5 A compatibility, runtime, thermal and protection evidence.
- **Required tests / evidence gate:** V-11 / V-17.
- **Evidence-preparation workstream:** SM power/wearable with MK board-load input.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-12 — Wearable layout and enclosure

- **Current source position:** AMAN-MEC-005; AMAN-MEC-009
- **MRS dependencies:** Compute/battery are proposed off the front of the head; final layout TBD.
- **Affected risk:** Comfort, heat, mass, torque and cable-routing problems.
- **Evidence required:** Mass, torque, cable routing, thermal and wearer comfort.
- **Required tests / evidence gate:** Supervised wear evaluation.
- **Evidence-preparation workstream:** SM — Mechanical/Wearable.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-13 — Cue parameters: frequencies, durations, patterns, range-band and sector thresholds

- **Current source position:** AMAN-AUD-002…005; AMAN-SPA-006
- **MRS dependencies:** Not frozen.
- **Affected risk:** User confusion or misleading proximity/direction.
- **Evidence required:** Bench and user evaluation data.
- **Required tests / evidence gate:** V-10 cue comprehension.
- **Evidence-preparation workstream:** MK audio grammar + AE arbitration policy + KO evaluation.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-14 — Camera sync tolerance and exposure policy

- **Current source position:** AMAN-ACQ-004; AMAN-ACQ-007
- **MRS dependencies:** Software sync plus timestamp validation; exposure policy TBD.
- **Affected risk:** Radiometric mismatch or biased matching.
- **Evidence required:** Skew and matching quality across exposure/gain conditions.
- **Required tests / evidence gate:** Exposure comparison and synchronization tests.
- **Evidence-preparation workstream:** MK acquisition; ZH stereo; KO measurement.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-15 — TTS engine and voice

- **Current source position:** AMAN-AUD-007
- **MRS dependencies:** Piper or eSpeak NG to be benchmarked.
- **Affected risk:** Latency, pronunciation quality, voice licence and CPU usage.
- **Evidence required:** Pronunciation/intelligibility, delay, CPU and licensing.
- **Required tests / evidence gate:** TTS benchmark.
- **Evidence-preparation workstream:** MK — Audio/DSP.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-16 — Speech ducking level

- **Current source position:** AMAN-ARB-006
- **MRS dependencies:** −18 dB is an initial tuning point only, not validated.
- **Affected risk:** Speech unintelligibility or masking ambient sound.
- **Evidence required:** Intelligibility and ambient-awareness data.
- **Required tests / evidence gate:** User tests.
- **Evidence-preparation workstream:** MK renderer + AE priority/interrupt policy + KO evaluation.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-17 — StereoSGBM parameters and mode

- **Current source position:** AMAN-STE-012
- **MRS dependencies:** Experimental baseline; candidate default, 3-way and HH modes.
- **Affected risk:** Accuracy vs memory/CPU/thermal load.
- **Evidence required:** Error, valid-depth ratio, CPU, memory and thermals.
- **Required tests / evidence gate:** Parameter study.
- **Evidence-preparation workstream:** ZH — Stereo.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-18 — Latency, frame-rate, CPU/RAM, thermal and power targets

- **Current source position:** AMAN-PERF-*
- **MRS dependencies:** All numeric targets TBD.
- **Affected risk:** Unsubstantiated performance claims and missed real-time deadlines.
- **Evidence required:** Stage measurements under the complete concurrent workload.
- **Required tests / evidence gate:** Full-load tests.
- **Evidence-preparation workstream:** KO instrumentation; each subsystem lead supplies component evidence.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-19 — Consolidated data-contract schema

- **Current source position:** AMAN-SW-003; AMAN-SPA-003
- **MRS dependencies:** Three source schemas differ (C-05); this repository proposes a canonical draft only.
- **Affected risk:** Interface mismatch and incompatible payload semantics.
- **Evidence required:** Cross-source interface review and field-level agreement.
- **Required tests / evidence gate:** Contract/interface inspection.
- **Evidence-preparation workstream:** AE — D-02 architecture/contracts, with MK/ZH/MT/KO review inputs; formal decision owner remains TBD.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-20 — Audio development staging (A–D)

- **Current source position:** AMAN-AUD-016
- **MRS dependencies:** Blueprint and Technical Report stage sequences differ (C-03).
- **Affected risk:** Plan ambiguity and premature HRTF/head-orientation scope.
- **Evidence required:** Explicit team decision on baseline stages and exit evidence.
- **Required tests / evidence gate:** No test until sequence is approved; later stages require relevant tests.
- **Evidence-preparation workstream:** AE project-plan interface + MK audio/DSP; formal approver TBD.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-21 — Rectification alpha

- **Current source position:** AMAN-STE-007
- **MRS dependencies:** Not specified; OpenCV supports alpha 0…1.
- **Affected risk:** Cropped FOV vs invalid border regions.
- **Evidence required:** Useful common overlap and valid ROI.
- **Required tests / evidence gate:** Rectification / held-out target tests.
- **Evidence-preparation workstream:** ZH — Stereo/Calibration.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-22 — Phase numbering and test IDs

- **Current source position:** AMAN-INT-001; AMAN-VAL-003
- **MRS dependencies:** Blueprint P0–P7 vs Technical Report P0–P8; test-ID collisions under C-06.
- **Affected risk:** Traceability confusion and wrong test/result attribution.
- **Evidence required:** Authoritative project-wide identifier policy.
- **Required tests / evidence gate:** Team decision; check all document cross-references.
- **Evidence-preparation workstream:** AE — systems/document control + KO — verification mapping.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-23 — Event age, expiry and confidence thresholds

- **Current source position:** AMAN-ARB-002; AMAN-ARB-007; AMAN-SAF-002
- **MRS dependencies:** Numeric values TBD.
- **Affected risk:** Stale or low-quality candidate can become an unsafe/misleading cue.
- **Evidence required:** Pipeline latency data, confidence interpretation and event replay evidence.
- **Required tests / evidence gate:** Replay tests.
- **Evidence-preparation workstream:** AE — fusion/arbitration; KO — replay/latency testing; MT/ZH supply evidence.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

### OD-24 — Calibration acceptance limits

- **Current source position:** AMAN-STE-004; AMAN-STE-008
- **MRS dependencies:** Must be set after characterisation; no threshold is approved.
- **Affected risk:** Unstable calibration or unsupported metric depth.
- **Evidence required:** Repeatability, epipolar/rectification residuals and range-error tests.
- **Required tests / evidence gate:** V-04…V-07.
- **Evidence-preparation workstream:** ZH — calibration; KO — independent validation.
- **Formal decision owner:** TBD in MRS-001; project approval required.
- **Status:** OPEN — do not convert to a frozen architecture value in this draft.

## 4. W1-AE-01 contract and configuration implications

- `C-05 / OD-19`: all seven contracts are `0.2-draft` proposals. Transport, serialization, compatibility/version rules, exact schema and numeric TTL policy remain unapproved.
- `C-02 / OD-07`: `C_L_rect` is kept explicit; `H` remains undefined. No head-relative azimuth is published as a frozen convention.
- `C-01 / OD-01`: focus status is a physical-inspection item; calibration identity cannot be created until the actual focus state is verified.
- `OD-03 / OD-04 / OD-14 / OD-17 / OD-21 / OD-24`: image mode, skew, exposure, StereoSGBM parameters, rectification alpha and calibration thresholds remain null/TBD in the manifest.
- `OD-23`: track retention, event age, confidence and AudioCommand expiry are fields in the contracts; their numeric values remain null/TBD.
- `C-06 / OD-22`: the repository uses plan identifiers for scheduling references and unique MRS IDs for requirements; historical source-ID collisions are retained as a documented conflict.
- `C-07`: neither illustrative focal-length value is used in configuration or test evidence.
- `C-08`: technical-source version is cited as ver2.1 from the title/document-control page; inconsistent footer metadata is recorded without altering the original source.

## 5. Review and closure rule

A decision may move from OPEN only when (1) the evidence listed above exists, (2) the affected requirement/contract/configuration is updated, (3) the verification or physical test record is linked, and (4) the authorised project decision is recorded. No draft field name, plausible engineering preference, simulated payload or diagram alone closes a decision.
