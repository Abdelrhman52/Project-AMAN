# Open Decisions and Engineering Issues Register

| Control item | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task ID | W1-AE-01 |
| Document ID | AMAN-OD-W1-AE-01 |
| Version | 0.1-draft |
| Status | Open register — source audit documents unavailable |
| Owner | Abdelrahman El-Tayeb |
| Creation date | 2026-12-01 |
| Revision history | 0.1-draft — records source-visible conflicts and prompt-referenced decisions |

## 1. Register limitations

MRS-001, RTM-001 and RCR-001 were not present in the uploaded source package. Consequently, C-01/C-02/C-05/C-06 and OD-03/OD-04/OD-07/OD-19/OD-23/OD-24 labels and their short topics are taken from the W1-AE-01 task instructions. Only conflicts that can be independently corroborated in the supplied engineering PDFs are described as source-observed below. Where the missing RCR is required to establish exact alternatives or decision history, the register says so explicitly.

No decision is closed by this draft.

## 2. C-series conflicts

### C-01 — Lens focus variant / state

| Field | Draft record |
|---|---|
| Topic | Physical focus mechanism and final lens focus state for the two IMX219 modules |
| Source conflict | Technical Report ver2.1 describes the project-supplied units as fixed-focus (PDF p.7 and §22, p.23). Blueprint ver1.3 and Stereo Guide Rev 2.0 describe the units as adjustable-focus and recommend setting/securing a repeatable focus before calibration. The Engineering Document Guide explicitly flags this discrepancy (ver1.0 §8, PDF p.4). |
| Affected interfaces/configuration | CameraFrame focus metadata; calibration package; camera inventory; stereo calibration identity; image quality and depth stability. |
| Current status | OPEN / TBD |
| Required evidence | Physically inspect both lenses and modules; record exact part/variant, focus mechanism, focus setting and repeatability; check both modules are matched; capture focus evidence. |
| Responsible role | Hardware / Camera Integration role — human assignee TBD. |
| Closure condition | Both camera identities and focus states are recorded, the mechanical focus state is secured, and calibration is performed for that exact optical configuration; the document set is reconciled. |

### C-02 — Head Frame axes

| Field | Draft record |
|---|---|
| Topic | Approved head-centred axis convention, origin and angular signs |
| Source conflict | Technical Report §6.3 defines a practical head/body convention X forward, Y left, Z up (PDF p.9). Blueprint §7.6/Figure 7.1 uses +Z forward, +X right and `θ = atan2(X,Z)` with negative left, zero ahead and positive right (PDF p.16). |
| Affected interfaces/configuration | `coordinate_frame`, `position_xyz_m`, `bearing_rad`, `elevation_rad`, sector mapping, camera-to-head transform, AudioCommand direction. |
| Current status | OPEN / TBD; prompt identifies AMAN-SPA-011 as open. |
| Required evidence | Team decision; mechanical datum/origin drawing; handedness and all axis definitions; azimuth/elevation sign convention; verification target set. |
| Responsible role | Systems / Mechanical Integration — human assignee TBD. |
| Closure condition | One convention is formally approved, drawing and interface definitions agree, camera-to-head transform is calibrated, and sign/axis/scale tests pass. |

### C-05 — Data contract message sets and field names

| Field | Draft record |
|---|---|
| Topic | Canonical minimum messages and field-name/unit harmonisation |
| Source conflict | Blueprint §8.3 (PDF p.21), Technical Report Appendix B (PDF p.24) and Stereo Guide Appendix B (PDF pp.18–19) use related but non-identical message sets and names. Examples include `monotonic_timestamp_ns` vs `timestamp_monotonic_ns` vs `SensorTimestamp_ns`; `range_band` vs `range_m` / `nearest_range_m`; and `azimuth_rad` vs `bearing_rad`. |
| Affected interfaces/configuration | CameraFrame, StereoPair, DepthResult, Detection, Track, SpatialEvent, AudioCommand; array/buffer transfer; schema versioning; tests. |
| Current status | OPEN / PROPOSED DRAFT ONLY; task prompt associates AMAN-SW-003 with C-05. |
| Required evidence | MRS/RTM/RCR review; interface owner review; confirm timestamp semantics and type/unit for each field; agree serialization and backward compatibility. |
| Responsible role | Systems / Software Interface authority — human assignee TBD. |
| Closure condition | Canonical schema is approved, all three source structures are mapped, validators/tests exist, and the controlled schema version is recorded. |

### C-06 — Requirement/test ID collisions and roadmap phase numbering

| Field | Draft record |
|---|---|
| Topic | Identifier collision audit and inconsistent roadmap phase numbering |
| Source conflict | The task instructions identify requirement/test ID collisions as C-06 but the RCR is unavailable, so the exact collision pairs cannot be confirmed. A roadmap-phase discrepancy is directly visible: Blueprint §13 (PDF p.26) labels P3 as CPU semantic and P4 as fusion/tracking, while Technical Report §21 (PDF p.23) labels P3 as spatial representation and P4 as semantic, then continues P5 arbitration and P6 audio. |
| Affected interfaces/configuration | Requirements traceability, test evidence, task planning, implementation roadmap and phase references in engineering documents. |
| Current status | OPEN / details incomplete |
| Required evidence | RCR collision list; MRS/RTM identifiers; approved roadmap / 12-Week Execution Plan; document-owner reconciliation. |
| Responsible role | Project Lead / Systems Engineer — human assignee TBD except W1-AE-01 task owner. |
| Closure condition | All duplicated identifiers and incompatible phase labels are resolved in controlled source documents with a documented crosswalk; no artifact relies on ambiguous `SYS-xx`/`V-xx` IDs alone. |

## 3. OD-series decisions

### OD-03 — Runtime image mode / resolution

- **Current status:** OPEN / TBD.
- **Evidence:** Technical Report §5.2 says image mode is to be chosen after benchmarking and calibration must match the exact stream size/crop/scaling/controls (PDF p.7). Blueprint §14 recommends comparing 640×480 and higher modes (PDF p.26), as a candidate comparison, not an approved mode.
- **Affected:** CameraFrame dimensions/format, calibration maps, rectification ROIs, matcher configuration, frame rate and CPU load.
- **Required evidence:** Controlled capture/benchmark and depth-quality comparison across candidate modes; freeze one mode and recalibrate at that exact setting.
- **Responsible role:** Embedded / Computer Vision; human owner TBD.
- **Closure:** Approved mode and its image dimensions, crop, pixel format, frame rate and camera-control settings are stored in the manifest and calibration package.

### OD-04 — Maximum acceptable frame skew

- **Current status:** OPEN / TBD; no numeric AMAN threshold is supplied.
- **Evidence:** Stereo Guide §4.2–4.3 (PDF p.7) requires timestamp pairing, measurement and rejection above an experimentally validated limit. Technical Report §5.3 (PDF p.8) states software synchronisation is not a common hardware trigger.
- **Affected:** CameraFrame, StereoPair, depth validity, motion interpretation and event timing.
- **Required evidence:** Measure left/right timestamp skew distribution and dropped frames under static and moving scenes, head movement, exposure variation and the complete concurrent workload.
- **Responsible role:** Camera / Stereo Integration; human owner TBD.
- **Closure:** Approved skew threshold and rejection rule are justified by measured evidence and regression tests.

### OD-07 — Head coordinate frame convention

- **Current status:** OPEN / TBD; linked to C-02 and AMAN-SPA-011 per task instructions.
- **Evidence / impact:** See C-02. It controls bearing signs, position axes, sectors, transform chain and audio direction.
- **Required evidence:** Approved mechanical frame drawing, axis/sign convention and calibrated transform verification.
- **Responsible role:** Systems / Mechanical Integration; human owner TBD.
- **Closure:** Same condition as C-02; do not close independently with a duplicate inconsistent definition.

### OD-19 — Consolidated data-contract schema

- **Current status:** OPEN / PROPOSED DRAFT ONLY; linked to C-05.
- **Evidence / impact:** Three engineering documents use differing field/message sets; see interface-contracts.md mapping table.
- **Required evidence:** Review the actual MRS/RTM/RCR and approve canonical names, units, null/validity semantics, transport, schema version and compatibility policy.
- **Responsible role:** Systems / Software Interface authority; human owner TBD.
- **Closure:** One controlled schema and implementation/test mapping are approved. This draft alone does not close OD-19.

### OD-23 — Event age, expiry and confidence thresholds

- **Current status:** OPEN / TBD.
- **Evidence:** Technical Report §10–11 (PDF pp.15–16) requires event age, validity, confidence, expiry and arbitration checks; Blueprint §7.11–7.12 (PDF pp.20–21) asks for measurable event-age/playback and arbitration limits but leaves acceptance thresholds open; Stereo Guide §10.3–10.4 (PDF pp.13–14) requires explicit track deletion and event expiry.
- **Affected:** Track, SpatialEvent, AudioCommand, queue policy and arbitration.
- **Required evidence:** End-to-end timing measurements, scene/event replay tests, false/repeated cue evaluation, confidence calibration/quality study and user-centred cue testing.
- **Responsible role:** Spatial Representation / Arbitration / Audio; human owners TBD.
- **Closure:** Numeric limits, confidence interpretation, staleness transitions, event TTL, track-retention and command expiry are approved and tested; no value is selected by this document.

### OD-24 — Calibration acceptance limits

- **Current status:** OPEN / TBD.
- **Evidence:** Stereo Guide §5.3 (PDF p.8) explicitly says not to set a universal numerical threshold before target, lens and operating range are characterised; define project limits from repeatability and range-error tests. Technical Report §7–8 (PDF pp.11–14) requires calibration/rectification and depth-validity evidence.
- **Affected:** calibration package, DepthResult validity, metric range publication, confidence and safe degraded state.
- **Required evidence:** Per-camera reprojection errors, stereo epipolar residuals, baseline comparison, rectified overlap, repeatability after reassembly, reference-target depth error and valid-depth coverage across representative conditions.
- **Responsible role:** Stereo / Calibration; human owner TBD.
- **Closure:** Project-approved metrics and limits are recorded against a calibration revision and demonstrated on held-out targets/ranges.

## 4. Additional source-visible decisions not assigned a new ID here

These topics are present in Technical Report §22 (PDF p.23) and Blueprint §14 (PDF pp.26–27), but no unique decision IDs are invented in this draft:

- Final stereo baseline: 45–50 mm remains provisional pending near/far overlap, occlusion and depth-error tests.
- Detector/model/runtime: compact CPU model is a candidate; exact model/hash/runtime/input size/cadence and performance remain TBD.
- Audio transducer and DAC: wired/open-ear/bone-conduction path is recommended; exact DAC/device/headset and measured latency/intelligibility remain TBD.
- Battery and regulator: select after measured load profile; peak load, runtime, protection and wearable thermal evidence remain TBD.
- IMU: optional/deferred; confirm need, mounting and drift/timing benefit before creating transform requirements.

## 5. Review rule

Decision state may move from OPEN only when the specified evidence and an authorised project decision exist. A draft field name, plausible engineering preference, diagram or illustrative payload is not approval evidence.
