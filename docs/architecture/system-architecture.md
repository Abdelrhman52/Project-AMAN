# System Architecture Baseline

| Control item | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task ID | W1-AE-01 |
| Document ID | AMAN-ARCH-W1-AE-01 |
| Version | 0.2-draft |
| Status | Draft for Engineering Review — D-02 package for W2 / M1 approval |
| Baseline label | P0/0.3 — initial draft target, not approved |
| Owner | Abdelrahman El-Tayeb |
| Creation date | 2026-12-01 |
| Revision history | 0.2-draft — source-backed requirement traceability, team workstreams and plan alignment added |

## 1. Purpose and scope

This document establishes a first logical architecture for the Project AMAN prototype. It defines subsystem boundaries, data ownership, processing paths, scheduling intent, queue policy and degraded-operation behaviour so contributors can exchange evidence without silently mixing coordinate frames, units, timestamps, validity or confidence.

The system is a head-worn, local-processing supplementary awareness prototype. It observes selected portions of the forward scene, extracts geometrically supported obstacle evidence, optionally enriches it with semantic detections, maintains a compact spatial representation, and sends selected candidate events through the Aman Arbitration Engine before any user-facing audio cue is rendered.

### In scope

- Two-camera acquisition using the existing pair of Raspberry Pi Camera Module 2 / Sony IMX219 modules.
- Timestamp-aware stereo pairing and rejection of unsuitable pairs.
- Calibration, rectification, disparity, 3-D reprojection and validity-aware depth processing.
- Semi-dense obstacle-region extraction and temporary tracking.
- Independent asynchronous CPU-only YOLO semantic detection.
- Geometric/semantic association, spatial representation and candidate SpatialEvent generation.
- Aman Arbitration Engine, AudioCommand interface, audio worker and health supervision.
- Local/offline operation and configuration identity management.

### Explicitly outside this baseline

- Additional cameras, Camera Module 3 / IMX708, AI HAT, Hailo, or any other external inference accelerator.
- Cloud-dependent runtime processing.
- Production implementation of perception, fusion, tracking, arbitration or audio DSP in this documentation task.
- A world map, global localisation, world-stabilised cues or a mandatory world coordinate frame.
- A calibrated/validated IMU orientation pipeline; IMU integration is optional/deferred.
- Certified collision avoidance, drop-off detection, complete scene reconstruction or guaranteed obstacle detection in every scene.

This architecture is not evidence that frame rate, depth accuracy, object-recognition accuracy, event-to-audio latency, battery runtime, comfort or user benefit has been achieved. These require prototype measurement and validation.

## 2. Hardware system boundary

| Element | Current position | Status and qualification |
|---|---|---|
| Compute | Raspberry Pi 5, 8 GB RAM | **Confirmed Project Baseline** in Technical Report ver2.1 and Blueprint ver1.3. Actual board revision is TBD. |
| Stereo cameras | 2 × Raspberry Pi Camera Module 2 using Sony IMX219 | **Confirmed Project Baseline**. Camera identities/serial numbers and left/right assignment must be inventoried. |
| Camera connection | Two Pi 5 camera connectors with compatible CSI links | **Confirmed architecture boundary**; cable inventory and connector orientation require physical check. |
| Lens focus | Technical Report describes supplied units as fixed-focus; Blueprint and Stereo Guide describe adjustable-focus units and recommend a repeatable secured setting | **Open Engineering Decision C-01**. Do not freeze focus state until both physical modules are inspected. |
| Stereo baseline | 45–50 mm optical-centre separation | **Experimental** starting interval only; measure optical centres and validate near-field overlap, occlusion and depth error. |
| Semantic inference | YOLO-family software function on Pi 5 CPU | **Confirmed architecture constraint**: CPU-only; model, runtime, hash, image size and cadence are TBD and must be benchmarked concurrently with stereo. |
| Audio interface | USB audio adapter / DAC with ALSA-compatible output path | **Engineering Recommendation / candidate implementation**. Exact device and driver identity are TBD. |
| Acoustic output | Wired open-ear or bone-conduction transducer for initial prototype | **Engineering Recommendation**. Wireless operation is deferred until latency and reliability are measured. |
| Orientation | Optional 6-axis IMU over I²C | **Deferred/optional**. IMU axes, mounting, calibration and IMU-to-head transform are TBD. |
| Power | Bench supply for development; portable battery plus regulated 5 V rail for wearable configuration | **Engineering Recommendation**. Supply must be qualified against peak concurrent load; battery and regulator are TBD. |
| Cooling | Raspberry Pi Active Cooler or equivalent airflow arrangement | **Engineering Recommendation**; validate in final enclosure. |

The camera focus discrepancy is recorded in the Engineering Document Guide, Section 8 (PDF p.4), and is not resolved by this draft.

## 3. Functional subsystem decomposition

Subsystem labels below define logical responsibilities, not mandated process count. Project-plan workstream leads are mapped in `docs/team/role-allocation-and-handoffs.md`. These assignments govern delivery work packages, not formal MRS/RTM requirement ownership; the RTM states that requirement owners are not named in the source documents. W1-AE-01 / P0.3 / D-02 is owned by AE — Abdelrahman El-Tayeb.

| Subsystem | Primary responsibility | Inputs | Outputs / interface | Consumer | Scheduling / fault boundary |
|---|---|---|---|---|---|
| 1. Camera Acquisition Workers | Independently acquire left and right camera frames; attach identity, sequence, metadata and monotonic sensor timestamp. | Camera controls, capture requests. | `CameraFrame` per camera; liveness and capture status. | Pair Synchronisation; sampled left frames also feed Semantic YOLO. | High priority. Separate workers/processes are recommended. A missing camera inhibits stereo metric depth; do not substitute monocular range. |
| 2. Stereo Pair Synchronisation | Match frames by timestamp and synchronisation state; compute signed skew and reject unsuitable pairs. | Left/right `CameraFrame`, SyncReady state. | `StereoPair` accepted or rejected with reason. | Rectification / Geometric Stereo. | High priority. Do not pair by callback arrival order. Maximum acceptable skew remains TBD pending measurement. |
| 3. Image Conditioning and Rectification | Apply configuration-consistent image conditioning and calibrated rectification maps. | Accepted `StereoPair`, image buffers, calibration package. | Rectified left/right images plus frame/ROI references. | Geometric Stereo. | High priority. Invalid/mismatched calibration inhibits metric depth. No untracked crop/resize after calibration. |
| 4. Geometric Stereo Processing | Estimate disparity and reproject valid correspondences to 3-D in the rectified-left-camera frame. | Rectified image pair, `Q`, matcher configuration. | `DepthResult` containing disparity, XYZ/depth references, validity and geometric-quality evidence. | Obstacle Region Extraction. | High priority and independent of YOLO. Invalid depth remains unknown; no free-space inference from missing depth. |
| 5. Obstacle Region Extraction | Aggregate compatible valid 3-D samples into obstacle regions and estimate nearest supported surface and extent. | `DepthResult`, validity mask, ROI/configuration. | Internal `ObstacleRegion` records with support, extent, range, bearing/frame, provenance and confidence. | Spatial Representation / Tracking. | High priority geometric path. Do not bridge depth discontinuities or treat interpolation as direct measurement. |
| 6. Semantic YOLO Detection | Run class-limited inference asynchronously on sampled left-camera frames. | Sampled `CameraFrame` and model/config identity. | `Detection` records with source frame ID, image bbox and semantic score. | Geometric-Semantic Association. | Medium priority. Drop stale results. A stall, low score or missing class must not block or suppress geometry. |
| 7. Geometric-Semantic Association | Associate detections with geometrically supported regions using frame/time compatibility and robust interior depth samples. | `Detection`, `ObstacleRegion` / `DepthResult`. | Association evidence, optional label attached to a region/track. | Spatial Representation / Tracking. | Must not convert a 2-D bbox into metric localisation on its own. Use a robust coherent depth region, not a single bbox-centre pixel. |
| 8. Spatial Representation and Object Tracking | Maintain the compact Auditory Digital Twin: tracked spatial objects, separate geometry/semantic evidence and temporal persistence. | Obstacle regions, optional semantic associations, time-aligned observations. | `Track` records. | Spatial Event Generation. | Medium tracking worker; geometric regions remain available without labels. Track motion is valid only with time-aligned observations and uncertainty/head-motion considerations. |
| 9. Spatial Event Generation | Convert current tracks into time-limited candidate event statements with validity, provenance and age. | `Track`, system state and event policy configuration. | `SpatialEvent` candidates. | Aman Arbitration Engine. | Candidate events are not user commands. Stale/invalid events are marked or removed; numeric age/expiry limits are TBD. |
| 10. Aman Arbitration Engine | Validate current candidate events, apply priority, suppress duplicates, choose modality, handle interruption and expiry, and issue approved commands. | `SpatialEvent`, health/degraded status, user settings. | `AudioCommand` or explicit suppression/silence decision. | Audio Renderer. | High priority. Sole authority for user-facing event promotion and final cue priority. |
| 11. Audio Renderer / Audio Worker | Execute approved tone/pattern/phrase commands and report actual output/device status. | `AudioCommand`, audio configuration. | Audible output and playback status/fault. | User; Health Supervisor consumes device status. | High-priority dispatch; audio worker is sole owner of playback device. Must not infer distance or urgency. Audio failure must not be reported as successful cue delivery. |
| 12. Health Supervisor | Monitor process liveness, temperatures, CPU use, dropped frames, storage, battery and device state; publish degraded/fault status. | Worker heartbeats, sensor/device and system telemetry. | Health/Fault status and state-transition notices. | Arbitration Engine and relevant subsystem control paths. | Monitoring/control plane. Must not fabricate a spatial warning. Degraded state and controlled shutdown behaviour require explicit status. |

### Ownership and authority rules

- Only Spatial Representation / Fusion publishes fused spatial-object and spatial-event records.
- Only the Aman Arbitration Engine promotes candidate events into user-facing cues and assigns final output priority.
- The Audio Renderer executes approved cue parameters; it does not independently infer range, urgency or semantic meaning.
- The Audio Worker is the sole owner of the playback device.
- The Health Supervisor owns system-health monitoring and reports degraded operation; it is not an obstacle-perception substitute.
- Camera, stereo and YOLO workers do not play audio directly.
- The 12-week plan workstream leads are identified in Section 7; formal MRS/RTM requirement-owner fields remain **TBD** because the RTM does not name requirement owners.

## 4. Logical data flow

### Geometric obstacle channel — primary and independent

`Camera L/R → Camera Acquisition Workers → Stereo Pair Synchronisation → Image Conditioning / Rectification → Disparity → 3-D Reprojection → Validity Filtering → Obstacle Regions`

This channel must continue to produce geometrically supported obstacle regions when YOLO is unavailable, slow, stalled, low-confidence or unable to classify an object. A novel or unknown object can still occupy space. Invalid/missing depth must be represented as unknown, never as free space.

### Semantic channel — asynchronous enrichment

`Sampled Left Camera Frames → CPU-only YOLO Worker → Detection`

The semantic path is sampled and asynchronous. Detection supplies class and image-space bounding box evidence, not metric 3-D localisation. Any association requires source-frame/time compatibility and robust depth sampling in a geometrically compatible coordinate frame.

### Fusion and user-output chain

`ObstacleRegion + Optional Detection → Association / Tracking → Track → SpatialEvent → Aman Arbitration Engine → AudioCommand → Audio Worker / Renderer → Open-Ear Output`

Spatial Events are candidate outputs, not immediate audio commands. Arbitration validates age, confidence, depth validity and system state before selecting a cue or silence.

### Health supervision

`Camera / Worker / CPU / Thermal / Battery / Storage / Audio Status → Health Supervisor → Health/Fault Status → Arbitration and controlled degraded-state handling`

Health and system-status cues must remain distinguishable from spatial obstacle-direction cues.

See [`architecture-diagram.mmd`](architecture-diagram.mmd) for the logical architecture.

## 5. Scheduling and queue policy

The following is the supported relative priority structure. It does not assign numerical deadlines or thread scheduling values.

| Relative priority | Workers / activities | Policy |
|---|---|---|
| High | Camera acquisition and stereo processing | Separate camera workers; bounded latest-valid-frame/pair queues; do not wait behind semantic inference. |
| High | Fusion/event validation and audio cue dispatch | Process current geometric evidence and validated events promptly; do not allow long backlog. |
| Medium | YOLO inference and object tracking | YOLO runs asynchronously on sampled frames; drop stale detections. Tracking must not block acquisition or stereo. |
| Low | Diagnostics, logging and optional data capture | Must not block real-time processing. Persistent scene-video recording is disabled by default. |

### Queue and staleness rules

1. Use bounded queues at acquisition, pairing, detection, fusion and audio boundaries.
2. Prefer the latest valid frame/pair over a long FIFO backlog of old frames.
3. Pair left/right frames by monotonic timestamp and synchronisation state, not callback order.
4. Reject a pair when camera identity is unknown, synchronisation is not ready, frame identity is missing, or measured skew exceeds the experimentally approved limit. The numeric skew limit is TBD.
5. Drop semantic detections whose source frames are stale or no longer compatible with geometric evidence.
6. Compute age from monotonic timestamps; do not use wall-clock time for pairing or age.
7. Expire candidate events and audio commands using configured monotonic deadlines. Numeric thresholds and expiry intervals are TBD.
8. The audio worker must not block acquisition or stereo workers.
9. Instrument stage latency, event age at arbitration/playback, queue depth, dropped frames and worker stalls before setting thresholds.

## 6. Fault handling and degraded operation

The table separates behaviours directly stated in the current engineering documents from additional policy details that still require review.

| Fault / condition | Required draft behaviour | Status / evidence |
|---|---|---|
| One camera unavailable | Inhibit stereo metric range, report degraded state; do not silently substitute monocular range. | Source-supported: Blueprint §8.4, PDF p.21. |
| Stereo calibration missing/invalid | Disable metric depth; retain only explicitly non-metric semantic information if useful. | Source-supported: Blueprint §8.4, PDF p.21; stereo calibration validity rules in Stereo Guide §5, PDF pp.8–9. |
| Invalid disparity / depth | Preserve invalid mask and unknown state; do not convert missing depth to free space or report metric range. | Source-supported: Technical Report §8, PDF pp.12–14; Stereo Guide §7, PDF pp.10–12. |
| YOLO stall / failure | Drop semantic output; keep geometric obstacle channel running. | Source-supported: Blueprint §8.4, PDF p.21; Technical Report §9.4, PDF p.14. |
| Audio device disappears | Mark audio unavailable; do not imply cues are being delivered; report status through a separate system-status mechanism where available. | Source-supported: Blueprint §8.4 and §7.11, PDF pp.20–21. Exact status presentation remains TBD. |
| Thermal throttling | Reduce semantic cadence and log degraded performance; protect stereo/audio processing. | Source-supported: Blueprint §8.4, PDF p.21. Quantitative trigger/limits TBD. |
| Low battery / undervoltage | Issue a distinct status indication and perform orderly shutdown. | Source-supported: Blueprint §8.4, PDF p.21. Trigger threshold and shutdown reserve TBD. |
| Stale/duplicate event | Reject, suppress or expire according to configured rules; do not replay stale cues. | Source-supported: Technical Report §3 and §11, PDF pp.6, 15–16. Numeric limits TBD. |
| YOLO CPU contention | Reduce detector cadence or image size before allowing stereo latency to grow. | Source-supported: Blueprint §5.4 and Technical Report §9.4. Actual benchmark required. |
| Capture queue backlog | Drop old frames/pairs and retain latest valid input. | Source-supported: Technical Report §4.3, PDF p.7; Stereo Guide §4.5, PDF p.8. |
| Health Supervisor failure | **TBD** — define independent watchdog / safe shutdown response and verify. | The available documents define monitoring duties, but do not completely specify supervisor self-failure handling. |

## 7. Human ownership and workstream matrix

The named contributors below are the **project-plan workstream/accountable package owners** from the 12-Week Execution Plan (pp.3–4, 9–10). They are not substituted into the formal MRS/RTM requirement-owner fields: RTM-001 states that those source fields are not specified and therefore remain `TBD`.

| Workstream / interface | Named project-plan owner(s) | Responsibility / hand-off |
|---|---|---|
| W1-AE-01 / P0.3 / D-02 | AE — Abdelrahman El-Tayeb | Owns system architecture, coordinate-frame note, interface contracts, configuration manifest and repository baseline. D-02 is due W2 and requires M1 review/approval. |
| Camera acquisition, synchronisation and health supervisor | MK — Mohamed Saad Khalifa Abdel-Kareem | Owns dual camera acquisition, timestamps, frame pairing/synchronisation, bounded queues, supervisor and embedded runtime. Hands synchronised pairs to ZH (W4); publishes tagged builds/configuration to KO. |
| Stereo geometry, calibration and spatial mapping | ZH — Zeyad Ahmed Hamed Sayed | Owns stereo calibration/rectification, StereoSGBM/depth estimation and 3-D spatial mapping. Receives synchronised pairs from MK (W4); hands depth map/validity mask to AE (W5), then Digital Twin records (W8). |
| Semantic perception and object recognition | MT — Mariam Milad Taqi Nasif | Owns CPU-only YOLO, approved classes, asynchronous detections, confidence and temporal tracking. Hands detections/classes/confidence/track IDs to AE (W6/W8). |
| Fusion, event generation and arbitration | AE — Abdelrahman El-Tayeb | Owns project fusion decisions, geometry-semantic association/event work package 3.3, Aman Arbitration Engine and AudioCommand policy. Hands AudioCommand stream to MK (W9). |
| Audio rendering / DSP / TTS | MK — Mohamed Saad Khalifa Abdel-Kareem | Owns audio renderer, playback-device access, spatial audio/DSP and offline TTS integration; executes approved AudioCommand only. |
| Mechanical / wearable / power / thermal | SM — Shahd Ayman Mustafa Abu El-Alaa | Owns rigid carrier, wearable enclosure, physical wiring/strain relief, power regulation and thermal management. Hands measured-baseline carrier drawing to ZH (W3), regulated 5 V rail/enclosure to MK (W8). |
| Integration, verification and test | KO — Kholoud Abu El-Oyoun Kamal Sayed | Owns end-to-end integration, verification/validation V-01–V-18 and metrics. Receives tagged builds/configuration manifests from all workstreams from W6 onward; reports defects to the responsible subsystem owner. |

**Ownership rule:** one accountable owner per plan work package; hand-offs are defined artefacts rather than shared package ownership. KO executes tests and reports defects; the relevant subsystem owner fixes them. Phase exit evidence is signed by the phase lead and milestone gates by the project lead (12-Week Execution Plan p.10).

## 8. Safety, privacy and intended-use constraints

- AMAN remains an experimental supplementary awareness aid and is not a certified mobility aid.
- It must not be represented as replacing a white cane, guide dog, orientation-and-mobility training or user judgement.
- Preserve ambient hearing; user adjustment and immediate disable/mute are part of the intended audio boundary.
- Default processing is local/offline. Core perception must not depend on network or cloud services.
- Process frames in volatile memory and discard after perception by default; persistent identifiable scene-video storage is disabled unless a defined, consented development need is approved.
- Do not claim guaranteed obstacle detection, safe navigation, drop-off detection or validated user benefit.

Sources: Technical Report §2 and §20 (PDF pp.4, 22–23); Blueprint §12.3 (PDF p.26).

## 9. Architecture status and required next evidence

This package is the W1 P0.3 / D-02 draft. The plan schedules W2 (7–13 Dec 2026) for architecture and verification-plan approval at M1, ending 13 Dec 2026. Before the gate, the team must:

1. Review and formally approve the D-02 architecture package at M1.
2. Confirm the `Ahmed` versus `Abdelrahman El-Tayeb` lead-name discrepancy and the `Zeyad` versus plan shorthand `Ziad` spelling variant; see `docs/team/team-roster.md`.
3. Inspect both physical camera modules and resolve C-01 / OD-01 before creating a calibration record.
4. Approve the Head Frame axes/mechanical datum under C-02 / OD-07 and verify the transform with known targets before freezing bearing/sector semantics.
5. Review and approve the proposed C-05 / OD-19 consolidated contract schema.
6. Select and measure image mode, camera skew and stereo baseline; keep numerical limits TBD until test evidence exists.
7. Establish calibration acceptance limits from held-out target and range-error evidence under OD-24.
8. Benchmark the complete concurrent Raspberry Pi 5 workload, including CPU-only YOLO and the audio path.

No measured result, test pass or requirement verification is asserted by this document. The open decisions remain intentionally open pending evidence and authorised approval.

## 10. Source and plan traceability

- System-level intent and subsystem authority: Technical Report ver2.1 §§1–6, 9–14, 20–22 (PDF pp.3–18, 22–23).
- Implementation path, worker layout, scheduling and minimum contract fields: Blueprint ver1.3 §§3, 8 (PDF pp.5–6, 20–21).
- Stereo timing, calibration, validity, coordinate frames and obstacle tracking: Stereo Guide Rev 2.0 §§3.4–5, 7–11 and Appendices A–B (PDF pp.6–9, 11–15, 18–19).
- Requirement IDs/classification/status: MRS-001 §§2, 10, 17–18 (PDF pp.7–13, 84–91, 124–133) and RTM-001 (index pp.3–10; selected detail records cited in `w1-ae-01-traceability.md`).
- Audit conflicts and all 24 open decisions: RCR-001 §§3–6 (PDF pp.3–6).
- W1/W2 schedule, P0.3, D-02 owner and team workstreams: 12-Week Execution Plan pp.2–4, 8–11.
