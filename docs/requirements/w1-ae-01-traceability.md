# W1-AE-01 Requirements Traceability

| Control | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task | W1-AE-01 / P0.3 / D-02 |
| Document ID | AMAN-RT-W1-AE-01 |
| Version | 0.2-draft |
| Status | Source-backed traceability index; draft for engineering review |
| Task owner | Abdelrahman El-Tayeb (AE), as D-02 / P0.3 owner in the 12-Week Execution Plan |
| Formal MRS/RTM requirement owner | TBD — the RTM explicitly states no owner is named in the source documents |
| Date | 2026-12-01 |

## 1. Source package and authority

The source package now includes the four engineering references, AMAN-MRS-001, AMAN-RTM-001, AMAN-RCR-001 and the 12-Week Execution Plan. The Engineering Document Guide establishes the hierarchy: Technical Report ver2.1 (system definition), Blueprint ver1.3 (implementation/integration), and Stereo Guide Rev 2.0 (stereo specialist detail). MRS/RTM/RCR provide consolidated requirement metadata and audit findings; the execution plan provides project-work-package ownership and schedule.

The MRS contains **173 unique requirement IDs**. The accompanying CSV, [`w1-ae-01-mrs-traceability.csv`](w1-ae-01-mrs-traceability.csv), includes all 173 IDs, exact MRS index names, classification, source-document codes, architecture-artifact mapping, planned team workstream lead, and the preserved formal owner/priority/verification limitations.

## 2. Task-critical requirements

The following requirements directly constrain the architecture and its seven message contracts. The CSV appendix maps every other MRS ID to the relevant architecture area as well.

| Requirement ID | MRS name | Class | Architecture consequence / artifact | RTM verification status |
|---|---|---|---|---|
| AMAN-SYS-001 | Local, offline core operation | CB | Entire capture-to-audio pipeline remains local; `system-architecture.md` | Not Verified |
| AMAN-SYS-002 | Supplementary awareness aid, not a certified mobility aid | CB | Safety boundary in README and architecture | Not Verified |
| AMAN-SYS-003 | Controlled output vocabulary; no free-form narration | CB | Arbitration selects only configured cue vocabulary | Not Verified |
| AMAN-SYS-004 | Geometric obstacle channel independent of semantic recognition | CB | Geometric channel cannot wait for YOLO; unknown object still forms geometric evidence | Not Verified |
| AMAN-HW-001 / 002 / 008 / 010 | Pi 5 8 GB; 2 × IMX219; no extra camera/AI accelerator; CPU-only | CB | Hardware system boundary and CPU scheduling | Not Verified |
| AMAN-ACQ-001…010 | Dual camera identity, metadata, monotonic timestamps, software sync, timestamp pairing, skew rejection, bounded queues and image conditioning | CB/ER/TBD | `CameraFrame` and `StereoPair`; numeric skew remains OD-04 | Not Verified |
| AMAN-STE-004…019, 026…028 | Calibration, rectification, disparity, Q reprojection, validity, unknown depth, confidence, configuration freeze | CB/ER/TBD | `DepthResult` and `coordinate-frames.md`; invalid is never free space | Not Verified |
| AMAN-STE-020…025 | Operating range, clustering, obstacle regions, temporal evidence, geometry-first tracking and full-load benchmark | TBD/EX/ER/CB | Geometry remains primary; measured range/error are TBD | Not Verified |
| AMAN-SEM-001…008 | CPU YOLO, asynchronous cadence, model/class evaluation, stale-result rejection and detection ≠ localisation | CB/TBD/EX | `Detection` carries source frame ID/model identity; never substitutes for metric depth | Not Verified |
| AMAN-SPA-001…016 | Robust object-depth association, tracks, separate confidence, sectors, azimuth, frame labels, transforms, events and camera-to-event data flow | CB/ER/TBD/OD | `Track` and `SpatialEvent`; head frame and sector boundaries remain open/TBD | Not Verified |
| AMAN-ARB-001…012 | Arbitration is sole cue authority; event validation, P0–P4, duplicate suppression, expiry, degraded mode and command content | CB/EX | `SpatialEvent` → `AudioCommand`; only AE authorises user-facing cue | Not Verified |
| AMAN-AUD-001…016 | Audio architecture, directional/proximity cue, cue grammar, panning vs HRTF, offline TTS, status, mute, ambient hearing and verification | CB/EX/ER/TBD/OD | `AudioCommand` is executed by the sole audio worker; stages and thresholds remain open where noted | Not Verified |
| AMAN-SW-002…011 | Worker boundaries, contracts, ownership, scheduling, health, logging, configuration, fault states and bounded queues | CB/OD | System architecture, interface contracts, health supervisor and manifest | Not Verified |
| AMAN-PERF-001…010 | End-to-end latency, cadence, depth accuracy, precision/recall, CPU/RAM, thermal, power, audio response and skew evidence | TBD/CB | Manifest has null metrics; no performance claims | Not Verified |
| AMAN-SAF-001…008 | Invalid-depth suppression, stale-event handling, sensor/fault handling, non-collision-avoidance claim, privacy and supervised use | CB/ER | Safety/privacy constraints and degraded-state boundaries | Not Verified |
| AMAN-VAL-001 / 003; AMAN-INT-001; AMAN-DOC-001 | Evidence status vocabulary, V-01…V-18, phased roadmap and required deliverables | CB | Acceptance checklist and D-02 plan alignment | Not Verified |

Class abbreviations follow MRS-001: CB = Confirmed Project Baseline; ER = Engineering Recommendation; EX = Experimental Requirement; TBD = To Be Determined; OD = Open Engineering Decision.

### Task-mandated software and coordinate-frame requirements (explicit IDs)

| Requirement ID | Exact MRS requirement name | MRS / RTM classification or issue | W1-AE-01 control / consequence | RTM status |
|---|---|---|---|---|
| AMAN-SYS-004 | Geometric obstacle channel independent of semantic recognition | Confirmed Project Baseline | Independent high-priority geometry path; YOLO stall/unknown class cannot suppress obstacle evidence. | Not Verified |
| AMAN-SW-002 | Process / thread design with module boundaries | Confirmed Project Baseline | Worker responsibilities, producers/consumers, bounded queues and fault boundaries in system architecture. | Not Verified |
| AMAN-SW-003 | Minimum data contracts | Open Engineering Decision; C-05 | Seven proposed messages plus source-field mapping; canonical schema remains OPEN under OD-19. | Not Verified |
| AMAN-SW-004 | Interface and data-ownership rules | Confirmed Project Baseline | Spatial layer owns fused records; Arbitration alone promotes cues; Audio Worker alone owns playback device. | Not Verified |
| AMAN-SW-005 | Scheduling priority | Confirmed Project Baseline | Geometry/camera path is high priority; YOLO is asynchronous/medium; logging/diagnostics low. | Not Verified |
| AMAN-SW-006 | Health supervisor | Confirmed Project Baseline | Supervisor monitors camera/process/CPU/thermal/power/audio state and reports degraded operation; thresholds TBD. | Not Verified |
| AMAN-SPA-008 | Coordinate-frame labelling, units and sign validation | Confirmed Project Baseline | Every point/bearing names its frame and units; sign validation required before cue direction is frozen. | Not Verified |
| AMAN-SPA-009 | Camera optical frame (OpenCV convention) | Confirmed Project Baseline | OpenCV optical frame X right, Y down, Z forward is explicit in coordinate note. | Not Verified |
| AMAN-SPA-010 | Rectified-left-camera to head transform chain | Confirmed Project Baseline | Transform path and calibration identity are documented; numeric transform is TBD pending Head Frame approval/calibration. | Not Verified |
| AMAN-SPA-011 | Head frame definition | Open Engineering Decision; C-02 / OD-07 | Technical Report and Blueprint conventions conflict; no axes/sign convention is frozen. | Not Verified |
| AMAN-SPA-016 | Data flow from camera frames to Spatial Event | Confirmed Project Baseline | End-to-end CameraFrame → StereoPair/DepthResult and Detection → Track → SpatialEvent flow is shown. | Not Verified |

### RTM verification methods for the architecture-critical requirements

The methods below are copied from the corresponding RTM records. They are **planned verification methods, not completed tests**. RTM-001 leaves acceptance thresholds `TBD` for these records (SW-003 has a pending consolidated schema), and all statuses remain `Not Verified`.

| Requirement ID | RTM detailed verification method | RTM PDF page | Acceptance / closure state |
|---|---|---:|---|
| AMAN-SYS-004 | Unknown-object test and YOLO-stall fault injection; confirm geometric cues continue. | 13 | Threshold TBD. |
| AMAN-ACQ-006 | Moving-target timing test; measure and reject frame pairs exceeding the experimentally established skew limit. | 24 | Maximum skew TBD under OD-04. |
| AMAN-STE-017 | Fault-injection and negative test; invalid depth remains UNKNOWN and never free space. | 33 | Threshold TBD. |
| AMAN-SW-002 | Architecture review / inspection of process-thread and module boundaries. | 69 | Threshold TBD. |
| AMAN-SW-003 | Interface specification review; inspect data structures and logs against the consolidated contract. | 69 | Consolidated schema TBD under C-05 / OD-19. |
| AMAN-SW-004 | Code review of subsystem data-ownership and interface rules. | 70 | Threshold TBD. |
| AMAN-SW-005 | Latency-under-load test of the scheduling priority policy. | 70 | Threshold TBD. |
| AMAN-SW-006 | Fault-injection test of health supervision / degraded-state triggers. | 70 | Thresholds TBD. |
| AMAN-SPA-008 | Physical sign test; related known-azimuth target test also checks the azimuth convention. | 48 | Threshold TBD. |
| AMAN-SPA-009 | Inspection of the OpenCV camera optical-frame convention. | 49 | Threshold TBD. |
| AMAN-SPA-010 | Known-target physical test of the rectified-left-camera-to-head transform chain. | 49 | Threshold TBD; transform depends on C-02 / OD-07 closure. |
| AMAN-SPA-011 | Design review plus transform test for the Head Frame definition. | 50 | Decision pending under C-02 / OD-07. |
| AMAN-SPA-016 | End-to-end replay of the camera-frame-to-SpatialEvent flow. | 52 | Threshold TBD. |

## 3. Explicit requirement-to-module allocation

| Architecture module / interface | Primary requirement families | Project-plan workstream lead | Formal RTM requirement owner |
|---|---|---|---|
| Camera acquisition / `CameraFrame` | SYS; HW; ACQ; SW | MK — Mohamed | TBD in RTM |
| Pair synchronisation / `StereoPair` | ACQ; STE; PERF; SW | MK — Mohamed; KO — instrumentation | TBD in RTM |
| Rectification / stereo geometry / `DepthResult` | STE; SPA; PERF | ZH — Zeyad | TBD in RTM |
| CPU semantic worker / `Detection` | SEM; HW; PERF | MT — Mariam | TBD in RTM |
| Fusion, spatial representation / `Track`, `SpatialEvent` | STE; SEM; SPA; ARB | AE — Abdelrahman; ZH/MT supply inputs | TBD in RTM |
| Aman Arbitration Engine / `AudioCommand` | ARB; AUD; SAF | AE — Abdelrahman | TBD in RTM |
| Audio renderer / audio worker | AUD; HW; PERF | MK — Mohamed | TBD in RTM |
| Health supervisor / safety | SYS; SW; SAF; ELE | MK — runtime health; subsystem leads for their fault domains; AE system-level | TBD in RTM |
| Mechanical / power configuration | HW; ELE; MEC | SM — Shahd; MK embedded interface | TBD in RTM |
| Integration / validation | VAL; INT; PERF | KO — Kholoud | TBD in RTM |

The workstream assignments above are transcribed from the 12-Week Execution Plan pp.3–4, 9–10. They do **not** replace the RTM formal `Owner` field. The RTM states that no requirement owner is named by the source documents.

## 4. Traceability and verification rules

- The source CSV preserves the MRS unique ID, exact MRS index name, class and source-document codes for all 173 requirements.
- The exact detailed requirement, dependencies, verification method and acceptance criteria remain in the corresponding RTM record. The matrix should be consulted by ID before execution or acceptance.
- Requirement-level priority is `Not specified` in the RTM. Runtime event priorities P0–P4 are not requirement priorities.
- All 173 statuses remain `Not Verified`. Documentation in this repository is design evidence only, not test evidence.
- MRS/RCR state that 171 acceptance thresholds are TBD; no numeric values are added here.
- The source conflict C-06 is handled by using the 12-Week Execution Plan's P0–P8 / W1–W12 / D-01–D-24 labels for schedule references, while preserving the historic Blueprint/Technical Report identifier collision as OPEN until project sign-off.

## 5. Open requirements and conflicts affecting W1-AE-01

C-01 lens focus; C-02 head-frame axes; C-03 audio development staging; C-04 wireless audio timing; C-05 data-contract field sets; C-06 requirement/test IDs and phase-number collisions; C-07 illustrative focal-length figures; C-08 Technical Report version labelling. The full C/OD register is in [`open-decisions.md`](../decisions/open-decisions.md).

Decision IDs directly affecting the architecture baseline include OD-01/02 (camera focus and baseline), OD-03/04 (image mode and frame skew), OD-06 (YOLO model/runtime), OD-07 (head frame), OD-13/14 (cue/exposure parameters), OD-17 (StereoSGBM), OD-19 (canonical data schema), OD-21/22 (rectification alpha and ID/phase policy), OD-23 (age/expiry/confidence), and OD-24 (calibration acceptance limits). The other OD items are included for full source transparency but may be deferred from D-02 closure.

## 6. Completeness interpretation

RCR-001 reports that all 173 requirements have source references and verification methods, 134 cite at least two source documents, 8 conflicts and 24 open decisions are documented, 0 requirements are verified, 0 owners are defined in the sources, and 171 acceptance thresholds are TBD. RCR-001 also states that completeness is substantial but not proven without an independent second extraction. This repository preserves that qualification; it does not claim the MRS/RTM themselves are formally approved or fully verified.
