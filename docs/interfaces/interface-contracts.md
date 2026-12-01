# Minimum Inter-Subsystem Interface Contracts

| Control item | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task ID | W1-AE-01 |
| Document ID | AMAN-IF-W1-AE-01 |
| Contract version | 0.2-draft |
| Status | Proposed contracts — Draft for Engineering Review |
| Owner | Abdelrahman El-Tayeb |
| Creation date | 2026-12-01 |
| Revision history | 0.2-draft — MRS/RTM alignment and accountable project workstreams added; schema remains proposed under C-05 / OD-19 |

## 1. Contract rules

This document proposes a common vocabulary for the minimum subsystem messages. It does **not** freeze a serialization format, transport, schema compatibility policy, binary array encoding or final numerical thresholds. Those are open decisions under C-05 / OD-19 and require engineering review.

### Mandatory cross-message conventions

- `contract_version`: string; draft value `0.2-draft`.
- `timestamp_monotonic_ns`: signed 64-bit integer in nanoseconds, in the system monotonic clock domain. Its source event and semantics must be stated for every message.
- `sensor_timestamp_ns`: original Picamera2 `SensorTimestamp` value, preserved without relabelling as exposure-start time.
- `age_ms`: derived age from monotonic time, not a wall-clock timestamp.
- Every 3-D position names its `coordinate_frame` and uses metres.
- Every image-space coordinate names its source image/frame and uses pixels.
- Geometric validity, geometric confidence, semantic confidence and temporal persistence remain separate fields.
- Unknown/invalid depth remains unknown. Null is not a zero distance and not free space.
- Provenance must distinguish measured, interpolated, predicted and fused evidence.
- Every relevant message carries capture/configuration/calibration/model identity needed to interpret it.
- Unknown fields remain nullable / `TBD`; no fabricated values are permitted.

### Canonical naming proposal (C-05)

| Source term / variant | Proposed canonical field | Draft interpretation |
|---|---|---|
| Blueprint `monotonic_timestamp_ns` | `timestamp_monotonic_ns` | Canonical pipeline timestamp name. |
| Technical Report `timestamp_monotonic_ns` | `timestamp_monotonic_ns` | Already matches the proposal. |
| Stereo Guide `SensorTimestamp_ns` / Picamera2 `SensorTimestamp` | `sensor_timestamp_ns` plus `timestamp_monotonic_ns` | Preserve raw sensor metadata and explicitly record its SOF semantics; do not treat it as exposure-start time. |
| Blueprint `timestamp_skew_ms` | `measured_skew_ns` | Canonical signed skew in ns, defined as left timestamp minus right timestamp. |
| Stereo Guide `measured_skew` | `measured_skew_ns` | Same canonical field and unit. |
| Technical Report `range_m` | `range_m` or `nearest_range_m` depending on meaning | `range_m` is a track/reference distance; `nearest_range_m` is nearest supported obstacle surface. Do not conflate them. |
| Blueprint `range_band` | `range_band` | Categorical coarse band; thresholds TBD and separate from metric range. |
| Stereo Guide `nearest_range_m` | `nearest_range_m` | Closest supported measured surface distance, metres. |
| Technical Report `azimuth_rad`; Stereo Guide `bearing_rad` | `bearing_rad` | Proposed canonical angular field, radians. Sign and reference frame remain open until Head Frame decision. |
| `frame_id`, `source_frame_id`, `frame_pair_id` | Keep distinct typed IDs | A single camera frame, the source image for a detection, and a stereo pair are not interchangeable. |
| `confidence` used generically | `geometry_confidence`, `semantic_confidence`, `temporal_persistence` | Keep confidence dimensions separate; do not imply calibrated probability unless validated. |

This is a proposal only. The MRS-001, RTM-001 and RCR-001 are now part of the source package and identify C-05 as an existing conflict affecting AMAN-SW-003, AMAN-SPA-003 and AMAN-ARB-012. The source schemas and field sets have been compared and mapped below; the canonical schema is still not approved and remains OPEN under OD-19.

## 2. Producer/consumer and human ownership overview

| Message | Producer subsystem | Consumer subsystem(s) | Project-plan workstream owner(s) (not formal RTM owner) |
|---|---|---|---|
| `CameraFrame` | Camera Acquisition Worker (one producer per camera) | Pair Synchronisation; sampled left frames also Semantic YOLO | MK — Mohamed (camera acquisition); MT consumes sampled frames for semantic inference. Formal RTM owner TBD. |
| `StereoPair` | Stereo Pair Synchronisation | Image Conditioning / Rectification and Stereo Worker | MK — Mohamed (pairing); ZH — Zeyad (stereo processing). Formal RTM owner TBD. |
| `DepthResult` | Geometric Stereo Processing | Obstacle Region Extraction; spatial mapping / compatible association | ZH — Zeyad (stereo geometry and spatial mapping). Formal RTM owner TBD. |
| `Detection` | Semantic YOLO Worker | Geometric-Semantic Association / Fusion | MT — Mariam (CPU YOLO and object recognition). Formal RTM owner TBD. |
| `Track` | Spatial Representation / Tracking | Spatial Event Generation | AE — Abdelrahman (fusion decisions); ZH — Zeyad (geometric spatial map); MT — Mariam (semantic/temporal tracker input). Formal RTM owner TBD. |
| `SpatialEvent` | Spatial Event Generation within Spatial Representation | Aman Arbitration Engine | AE — Abdelrahman (fusion/event workstream and D-02 lead). Formal RTM owner TBD. |
| `AudioCommand` | Aman Arbitration Engine | Audio Renderer / Audio Worker | AE — Abdelrahman (command producer); MK — Mohamed (Audio/DSP renderer and sole playback-device owner). Formal RTM owner TBD. |

The project-plan workstream leads are now available and are recorded in the table below. These are accountable contributors for project work packages, not formal MRS/RTM requirement owners. The illustrative JSON blocks below are schema-shape examples only: placeholder IDs are not hardware identities, and `null` measurement/timestamp fields mean “not measured / TBD”; such an incomplete example is not a valid live runtime message until required values are populated. RTM-001 explicitly leaves the formal requirement-owner field TBD because the underlying engineering sources name no requirement owners.

## 3. Interface A — CameraFrame

**Purpose:** Carry one captured image frame and the metadata needed for identity, synchronization, calibration context and later processing.

**Producer:** Left or right Camera Acquisition Worker.  **Consumers:** Pair Synchronisation; Semantic YOLO receives sampled left frames.  **Project-plan workstream lead:** MK — Mohamed (camera acquisition); MT — Mariam consumes sampled left frames for YOLO. **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `frame_id` | string | Yes | Unique frame identity within the running session; exact ID format TBD. |
| `camera_id` | string/enum | Yes | Identifies physical left/right camera after inventory; camera serial identity TBD. |
| `sequence_id` | uint64 | Yes | Per-camera sequence number. |
| `timestamp_monotonic_ns` | int64 | Yes | ns; capture timestamp used for pairing; semantics must identify sensor SOF. |
| `timestamp_semantics` | enum/string | Yes | Proposed value `sensor_start_of_frame`; never label as exposure start. |
| `clock_domain` | string | Yes | Monotonic time since system boot, subject to installed API/version confirmation. |
| `sensor_timestamp_ns` | int64/null | Optional | Raw Picamera2 `SensorTimestamp` metadata when available. |
| `exposure_us` | number/null | Optional | µs; actual per-frame exposure metadata. |
| `analogue_gain` | number/null | Optional | Actual reported camera gain; API semantics/version TBD. |
| `frame_duration_us` | number/null | Optional | µs; actual frame-duration metadata where exposed. |
| `image_width_px`, `image_height_px` | uint32 | Yes | px; image buffer dimensions. |
| `pixel_format` | string | Yes | Exact runtime pixel format; TBD until camera mode is frozen. |
| `image_buffer_ref` | string/object ref | Yes | Ephemeral in-memory buffer/reference; not a persistent scene-video URI. |
| `focus_position` | number/null | Optional | Camera control/metadata if supported; focus mechanism/state is open under C-01. |
| `sync_ready` | boolean/null | Optional | Synchronisation readiness; exact API mapping/version TBD. |
| `capture_config_id` | string/null | Yes | Identifies the applied camera configuration; ID creation policy TBD. |

**Validity and rejection:** A frame without a trustworthy camera identity, sequence identity or monotonic timestamp is not eligible for stereo pairing. Missing optional metadata must remain null and be logged as unavailable rather than guessed. A raw frame is not itself a depth result.

**Age/expiry:** Compute age from monotonic time. Frames are held in bounded queues and old frames are discarded in favour of the latest usable frame. Numeric frame-age threshold is TBD.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "frame_id": "EXAMPLE_ONLY_FRAME_ID",
  "camera_id": "TBD_CAMERA_ID",
  "sequence_id": null,
  "timestamp_monotonic_ns": null,
  "timestamp_semantics": "sensor_start_of_frame",
  "clock_domain": "monotonic_since_boot",
  "sensor_timestamp_ns": null,
  "exposure_us": null,
  "analogue_gain": null,
  "frame_duration_us": null,
  "image_width_px": null,
  "image_height_px": null,
  "pixel_format": null,
  "image_buffer_ref": null,
  "focus_position": null,
  "sync_ready": null,
  "capture_config_id": null
}
```

## 4. Interface B — StereoPair

**Purpose:** Represent a left/right frame association and an explicit accept/reject decision before stereo processing.

**Producer:** Stereo Pair Synchronisation. **Consumer:** Image Conditioning / Rectification and Geometric Stereo. **Project-plan producer lead:** MK — Mohamed; **stereo consumer lead:** ZH — Zeyad. **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `pair_id` | string | Yes | Unique stereo pair identity; format TBD. |
| `left_frame_id`, `right_frame_id` | string | Yes | Must resolve to the exact `CameraFrame` records. |
| `left_timestamp_monotonic_ns`, `right_timestamp_monotonic_ns` | int64 | Yes | ns; retain both source timestamps. |
| `measured_skew_ns` | int64 | Yes | Signed ns; defined as `t_left − t_right`. |
| `sync_state` | enum | Yes | `NOT_READY`, `READY`, `DEGRADED`, `UNKNOWN`. |
| `accepted` | boolean | Yes | True only if identity, readiness and approved skew criteria pass. |
| `rejection_reason` | string/null | Conditional | Required when `accepted=false`; examples: not ready, unknown frame, excessive skew. |
| `capture_config_id` | string/null | Yes | Capture configuration common to both frames; compatibility must be checked. |
| `pair_reference_timestamp_monotonic_ns` | int64/null | Optional | **TBD** until project approves whether pair time is left, right, midpoint or another reference. |

**Validity and rejection:** Do not match by callback order. Reject if SyncReady is false, either identity is missing, timestamps are incomparable, or measured skew exceeds the experimentally validated threshold. The threshold is TBD and must be measured under representative motion/workload.

**Age/expiry:** An accepted pair is processed promptly. Use bounded latest-valid-pair queues; old queued pairs must be dropped. No unbounded FIFO backlog.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "pair_id": "EXAMPLE_ONLY_PAIR_ID",
  "left_frame_id": "EXAMPLE_ONLY_LEFT_FRAME_ID",
  "right_frame_id": "EXAMPLE_ONLY_RIGHT_FRAME_ID",
  "left_timestamp_monotonic_ns": null,
  "right_timestamp_monotonic_ns": null,
  "measured_skew_ns": null,
  "sync_state": "UNKNOWN",
  "accepted": false,
  "rejection_reason": "EXAMPLE_ONLY_NOT_SYNCHRONISED",
  "capture_config_id": null,
  "pair_reference_timestamp_monotonic_ns": null
}
```

## 5. Interface C — DepthResult

**Purpose:** Carry stereo geometry output with explicit calibration, matcher, coordinate-frame, validity, confidence and provenance.

**Producer:** Geometric Stereo Processing. **Consumer:** Obstacle Region Extraction and compatible association logic. **Project-plan workstream lead:** ZH — Zeyad. **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `depth_result_id` | string | Yes | Unique result identity; format TBD. |
| `frame_pair_id` | string | Yes | Source accepted `StereoPair`. |
| `timestamp_monotonic_ns` | int64 | Yes | ns; source observation/pair timestamp semantics retained. |
| `calibration_id` | string/null | Yes | Must identify the actual camera/lens/mode/mount calibration; null means metric depth is not valid for use. |
| `matcher_config_id` | string/null | Yes | Versioned StereoSGBM configuration identity; TBD until selected. |
| `coordinate_frame` | enum/string | Yes | `rectified_left_camera` for Q-based output. |
| `disparity_px_ref` | string/null | Optional | Reference to disparity array; values in px, with fixed-point conversion handled before metric interpretation. |
| `xyz_m_ref` / `depth_m_ref` | string/null | Optional | Reference to 3-D/depth output in metres; frame explicitly named. |
| `validity_mask_ref` | string/object ref | Yes | Pixel/region validity mask; explicit invalid entries retained. |
| `geometry_confidence` | number/object/null | Optional | Quality indicator and supporting evidence; not assumed to be calibrated probability. |
| `valid_depth_ratio` | number/null | Optional | Fraction of region/pixels with valid depth; denominator and scope documented. |
| `provenance` | enum/set | Yes | `MEASURED`, `INTERPOLATED`, `PREDICTED`, `FUSED`; maintain distinctions. |
| `processing_duration_ms` | number/null | Optional | ms; measured stage duration. |
| `validity_state` | enum | Yes | `VALID`, `DEGRADED`, `INVALID`, `UNKNOWN`. |
| `invalid_reason` | string/null | Conditional | Why metric depth is unavailable or rejected. |

**Validity gates:** Metric depth may be used only when the pair is accepted, calibration matches the actual runtime image geometry and camera state, disparity is valid, reprojection is finite and quality criteria pass. OpenCV's `handleMissingValues` must not be treated as an AMAN free-space estimator; AMAN maintains its own validity mask. Interpolated/predicted values remain distinguishable from measured correspondences.

**Age/expiry:** Associate result time with source pair time, not only processing completion. Drop results too old for downstream fusion; numeric age threshold TBD.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "depth_result_id": "EXAMPLE_ONLY_DEPTH_RESULT_ID",
  "frame_pair_id": "EXAMPLE_ONLY_PAIR_ID",
  "timestamp_monotonic_ns": null,
  "calibration_id": null,
  "matcher_config_id": null,
  "coordinate_frame": "rectified_left_camera",
  "disparity_px_ref": null,
  "xyz_m_ref": null,
  "validity_mask_ref": "EXAMPLE_ONLY_VALIDITY_MASK_REF",
  "geometry_confidence": null,
  "valid_depth_ratio": null,
  "provenance": [],
  "processing_duration_ms": null,
  "validity_state": "UNKNOWN",
  "invalid_reason": "EXAMPLE_ONLY_NOT_MEASURED"
}
```

## 6. Interface D — Detection

**Purpose:** Carry image-space semantic class evidence from a sampled frame. It is not a metric 3-D localisation result.

**Producer:** Asynchronous CPU-only YOLO Worker. **Consumer:** Geometric-Semantic Association / Fusion. **Project-plan workstream lead:** MT — Mariam. **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `detection_id` | string | Yes | Unique detector output identity; format TBD. |
| `source_frame_id` | string | Yes | Exact `CameraFrame` used by the detector. |
| `timestamp_monotonic_ns` | int64 | Yes | ns; copied from source frame timestamp with semantics preserved. |
| `class_id` | string/int | Yes | Class from the approved class list; list itself TBD. |
| `class_name` | string | Yes | Semantic label; `unknown` permitted when no class is available. |
| `semantic_confidence` | number | Yes | Detector score; 0–1 if model API defines this range. Not equivalent to geometric confidence or calibrated probability. |
| `bbox_xyxy_px` | array[4] | Yes | `[x_min,y_min,x_max,y_max]` in px. |
| `bbox_coordinate_frame` | string/enum | Yes | Must explicitly say raw-left image or rectified-left image. |
| `model_id` | string/null | Yes | Model identity; name/version/hash TBD. |
| `model_config_id` | string/null | Yes | Input size, class list, runtime and inference configuration identity; TBD. |
| `inference_duration_ms` | number/null | Optional | ms; measured, not assumed. |

**Validity and association:** Detection must not be treated as metric 3-D location. Association is permitted only when the detection frame, timestamp, image geometry and calibration lineage are compatible. If YOLO runs on the unrectified left image, its bbox must be transformed to rectified geometry or depth sampling must use a proven mapping. Sample an interior coherent depth region and use robust statistics, not only the bbox centre pixel.

**Age/expiry:** Run at sampled cadence. Drop late results whose source frame is stale or whose geometric counterpart is no longer available. YOLO worker stall must not block geometric output.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "detection_id": "EXAMPLE_ONLY_DETECTION_ID",
  "source_frame_id": "EXAMPLE_ONLY_FRAME_ID",
  "timestamp_monotonic_ns": null,
  "class_id": "TBD_CLASS_ID",
  "class_name": "unknown",
  "semantic_confidence": null,
  "bbox_xyxy_px": [null, null, null, null],
  "bbox_coordinate_frame": "TBD_IMAGE_FRAME",
  "model_id": null,
  "model_config_id": null,
  "inference_duration_ms": null
}
```

## 7. Interface E — Track

**Purpose:** Represent a temporary tracked obstacle/object with independent geometry, semantic and temporal evidence.

**Producer:** Spatial Representation / Tracking. **Consumer:** Spatial Event Generation. **Project-plan workstream contributors:** AE — Abdelrahman (fusion decisions), ZH — Zeyad (geometric map), MT — Mariam (semantic/temporal tracking). **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `track_id` | string/int | Yes | Stable short-lived track identifier; format TBD. |
| `timestamp_monotonic_ns` | int64 | Yes | ns; timestamp of supporting observation/update, with semantics. |
| `last_seen_timestamp_monotonic_ns` | int64 | Yes | ns; last directly supporting observation. |
| `position_xyz_m` | array[3]/null | Optional | 3-D metres in `coordinate_frame`; null if no valid geometric position. |
| `coordinate_frame` | string | Conditional | Required when position/bearing is present. |
| `range_m` | number/null | Optional | Metres; reference range for the tracked object, definition documented. |
| `nearest_range_m` | number/null | Optional | Metres; nearest supported surface range, not interchangeable with centroid/range. |
| `bearing_rad` | number/null | Optional | Radians; reference frame and sign must be named; head convention currently unresolved. |
| `sector` | enum | Optional | `LEFT`, `CENTRE`, `RIGHT`, `UNKNOWN`; boundaries and reference frame TBD. |
| `extent_xyz_m` / `extent_bounds_m` | array/object/null | Optional | Approximate bounds in metres, same named frame. |
| `class_label` / `class_distribution` | string/object/null | Optional | Semantic evidence; unknown/no class is valid. |
| `geometry_confidence` | number/object/null | Optional | Geometric support quality. |
| `semantic_confidence` | number/null | Optional | Detector-specific semantic score. |
| `temporal_persistence` | number/object/null | Optional | Track continuity evidence; exact representation TBD. |
| `motion_state` | enum | Yes | `STATIONARY`, `APPROACHING`, `RECEDING`, `UNCERTAIN`, `UNKNOWN`. |
| `motion_valid` | boolean | Yes | False unless observations are time-aligned and displacement exceeds measurement uncertainty. |
| `age_ms` | number | Yes | Current age since supporting observation; derived from monotonic time. |
| `source_flags` / `provenance` | set/array | Yes | Geometry, semantic, measured/interpolated/predicted/fused/tracking source flags. |
| `validity_state` | enum | Yes | `VALID`, `DEGRADED`, `STALE`, `EXPIRED`, `UNKNOWN`. |

**Validity:** A track may exist with geometric evidence and no semantic class. Do not create metric position/range from a 2-D detection alone. Do not announce approach/recede motion unless observations are aligned in time and uncertainty/head motion have been considered.

**Age/expiry:** Track confirmation/deletion rules and maximum track age are TBD; tracks must not persist indefinitely without supporting evidence.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "track_id": "EXAMPLE_ONLY_TRACK_ID",
  "timestamp_monotonic_ns": null,
  "last_seen_timestamp_monotonic_ns": null,
  "position_xyz_m": null,
  "coordinate_frame": null,
  "range_m": null,
  "nearest_range_m": null,
  "bearing_rad": null,
  "sector": "UNKNOWN",
  "extent_bounds_m": null,
  "class_label": "unknown",
  "class_distribution": null,
  "geometry_confidence": null,
  "semantic_confidence": null,
  "temporal_persistence": null,
  "motion_state": "UNKNOWN",
  "motion_valid": false,
  "age_ms": null,
  "source_flags": [],
  "validity_state": "UNKNOWN"
}
```

## 8. Interface F — SpatialEvent

**Purpose:** Publish a time-limited candidate statement about a relevant spatial object/condition for arbitration. It is not an audio command.

**Producer:** Spatial Event Generation within Spatial Representation. **Consumer:** Aman Arbitration Engine only for user-facing promotion. **Project-plan workstream lead:** AE — Abdelrahman. **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `event_id` | string | Yes | Unique event identity. |
| `track_id` | string/null | Optional | Related track; null for non-track status/context events where allowed. |
| `event_type` | enum/string | Yes | Candidate event class; controlled vocabulary TBD. |
| `timestamp_monotonic_ns` | int64 | Yes | ns; source observation time. |
| `coordinate_frame` | string/null | Conditional | Required when spatial position/bearing is supplied. |
| `sector` | enum | Yes | `LEFT`, `CENTRE`, `RIGHT`, `UNKNOWN`; sector bounds/reference TBD. |
| `bearing_rad` | number/null | Optional | Radians; named frame and sign required; head sign remains open. |
| `nearest_range_m` | number/null | Optional | Metres; only with valid depth support. |
| `range_band` | enum/null | Optional | Coarse category such as near/intermediate/far; thresholds TBD and distinct from metric range. |
| `extent_bounds_m` | object/array/null | Optional | Approximate extent and uncertainty, metres, named frame. |
| `semantic_label` | string/null | Optional | Optional class; `unknown` is valid. |
| `geometry_confidence` | number/object/null | Optional | Geometric evidence quality. |
| `semantic_confidence` | number/null | Optional | Semantic evidence score; separate from geometry. |
| `temporal_persistence` | number/object/null | Optional | Track persistence; separate from confidence. |
| `motion_state` | enum | Yes | `STATIONARY`, `APPROACHING`, `RECEDING`, `UNCERTAIN`, `UNKNOWN`. |
| `validity_state` | enum | Yes | `VALID`, `DEGRADED`, `STALE`, `EXPIRED`, `SUPPRESSED`. |
| `provenance` | set/array | Yes | Supporting observations and measured/interpolated/predicted/fused state. |
| `age_ms` | number | Yes | Derived from monotonic source timestamp. |
| `expiry_time_monotonic_ns` | int64/null | Yes | Absolute monotonic expiry deadline; numeric lifetime/policy TBD. |
| `priority_hint` | enum/null | Optional | Advisory only if produced by spatial layer; final priority belongs to Arbitration Engine. |
| `event_state` | enum | Yes | `CANDIDATE`, `CONFIRMED`, `STALE`, `SUPPRESSED`, `EXPIRED`; transition rules TBD. |

**Validity and authority:** Only the Spatial Representation layer publishes the fused event record. The event is a candidate. It must not contain an implicitly authorised audio action. The Arbitration Engine validates age, confidence, geometric validity and source health and owns final priority/cue selection.

**Age/expiry:** Every event has age and an expiry deadline or explicit `TBD`/null state. Numeric TTLs and confidence thresholds remain open under OD-23.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "event_id": "EXAMPLE_ONLY_EVENT_ID",
  "track_id": null,
  "event_type": "TBD_EVENT_TYPE",
  "timestamp_monotonic_ns": null,
  "coordinate_frame": null,
  "sector": "UNKNOWN",
  "bearing_rad": null,
  "nearest_range_m": null,
  "range_band": null,
  "extent_bounds_m": null,
  "semantic_label": "unknown",
  "geometry_confidence": null,
  "semantic_confidence": null,
  "temporal_persistence": null,
  "motion_state": "UNKNOWN",
  "validity_state": "UNKNOWN",
  "provenance": [],
  "age_ms": null,
  "expiry_time_monotonic_ns": null,
  "priority_hint": null,
  "event_state": "CANDIDATE"
}
```

## 9. Interface G — AudioCommand

**Purpose:** Carry an approved cue instruction from the Arbitration Engine to the Audio Renderer.

**Producer:** Aman Arbitration Engine. **Consumer:** Audio Renderer / sole Audio Worker. **Project-plan producer lead:** AE — Abdelrahman; **renderer/device lead:** MK — Mohamed. **Formal RTM requirement owner:** TBD.

| Field | Type | Required? | Unit / frame / semantics |
|---|---|---:|---|
| `contract_version` | string | Yes | `0.2-draft` |
| `command_id` | string | Yes | Unique command identity. |
| `event_id` | string/null | Optional | Candidate event that motivated the command. |
| `issued_timestamp_monotonic_ns` | int64 | Yes | ns; Arbitration Engine command-issue time. |
| `cue_type` | enum | Yes | `DIRECTIONAL_TONE`, `PROXIMITY_PATTERN`, `SPEECH`, `SYSTEM_STATUS`, `SILENCE` (final vocabulary TBD). |
| `direction` | enum/number/null | Conditional | Coarse sector or bearing; no numeric sign convention until Head Frame decision. |
| `direction_frame` | string/null | Conditional | Required when direction is a bearing; must identify head/camera-relative frame. |
| `pattern_or_phrase_id` | string/null | Conditional | Approved tone/pattern/phrase key; no unrestricted phrase generation assumed. |
| `priority` | enum | Yes | Final priority assigned by Arbitration Engine; Technical Report proposes P0–P4. |
| `duration_ms` | number/null | Optional | ms; approved cue duration, numeric value TBD. |
| `expires_at_monotonic_ns` | int64/null | Yes | Monotonic deadline; expiry policy TBD. |
| `audio_config_id` | string/null | Yes | Cue/transducer/output configuration identity. |

**Execution boundary:** Audio Renderer executes approved cue parameters. It must not recalculate distance, classify objects, or independently assign urgency/priority. The Audio Worker alone owns the playback device. If device output fails, report failure; do not indicate that the cue was delivered.

**Age/expiry:** Reject commands already expired at dispatch or playback. Numeric command age and queue-delay limits are TBD.

### Illustrative payload (no measured values)

```json
{
  "contract_version": "0.2-draft",
  "command_id": "EXAMPLE_ONLY_COMMAND_ID",
  "event_id": null,
  "issued_timestamp_monotonic_ns": null,
  "cue_type": "SILENCE",
  "direction": null,
  "direction_frame": null,
  "pattern_or_phrase_id": null,
  "priority": "P3",
  "duration_ms": null,
  "expires_at_monotonic_ns": null,
  "audio_config_id": null
}
```

## 10. Specialist Stereo Guide structures — mapping, not deletion

The Stereo Guide uses additional specialist structures. They remain represented in the draft data model as aliases/internal records:

| Specialist structure | Disposition in this contract set | Mapping / notes |
|---|---|---|
| `StereoFrame` | Capture-level alias / richer `CameraFrame` | Maps `camera_id`, `sequence_id`, `SensorTimestamp_ns`, exposure, frame duration, sync readiness, image size, pixel format and buffer ref to `CameraFrame`. |
| `StereoPair` | Direct primary message | Maps left/right frame IDs, pair timestamp (derivation still TBD), measured skew, sync state, accepted flag and rejection reason. |
| `DepthFrame` | Geometry-level alias / richer `DepthResult` | Maps timestamp, calibration ID, matcher config, coordinate frame, disparity, XYZ, validity, confidence and provenance. |
| `ObstacleRegion` | Internal intermediate spatial record | Maps region ID, frame/timestamp, nearest range, bearing, bounds, support count, confidence and provenance into one or more `Track` updates. It is not silently discarded. |
| `ObstacleEvent` | Candidate event alias | Maps event/track ID, sector, nearest range, extent, motion, semantic label, timestamp, age, validity and expiry into `SpatialEvent`. |

The `ObstacleRegion` remains a useful internal stage between `DepthResult` and `Track`, even though it is not one of the seven required external minimum messages.

## 11. Error, validity and staleness conventions

- Missing depth is `UNKNOWN`/invalid, not free space.
- Invalid calibration disables metric depth output.
- An invalid or rejected stereo pair cannot generate a valid metric `DepthResult`.
- A semantic detection with no matching valid depth may remain a 2-D semantic observation only; it cannot be relabelled as a metric track.
- A track with no class label is still a valid geometric obstacle representation if its geometric evidence passes the defined criteria.
- Interpolated and predicted values must be marked as such and must not be given measured confidence by default.
- All age calculations use a shared monotonic clock domain; wall-clock time is not used for pairing or expiry.
- Queue capacities, numeric stale thresholds, event TTL, track retention and audio playback deadlines remain TBD.

## 12. Open issues and source references

- C-05 / OD-19: source schemas have different message sets and field names; this draft is proposed only.
- C-02 / OD-07: bearing reference/sign depends on an unresolved Head Frame convention.
- OD-23: event age, expiry and confidence thresholds are not numerically established.
- Transport, serialization (JSON/CBOR/protobuf/etc.), binary image/depth buffer transfer, compatibility/version policy and error envelope are TBD.

Source references:

- Blueprint ver1.3: §8.2–8.4 (PDF p.21), §3.2–3.3 (PDF pp.5–6), §7.11 (PDF p.20).
- Technical Report ver2.1: §4.2–4.3 (PDF p.7), §9 (PDF p.14), §10–11 (PDF pp.15–16), Appendix B (PDF p.24).
- Stereo Guide Rev 2.0: §4.3–4.5 (PDF pp.7–8), §7–10 (PDF pp.10–14), Appendix A–B (PDF pp.18–19).


## 13. Ownership and source alignment

Project-plan workstream leads are assigned from 12-Week Execution Plan pp.3–4, 9–10. These names identify who is accountable for the project work package, not the formal requirement owner. AMAN-RTM-001 states that requirement owners are not named in the source documents; therefore the formal owner remains TBD for every contract-related requirement. The canonical field names and source mappings remain proposed under C-05 / OD-19 until reviewed and approved by the project team.

W1-AE-01 / P0.3 / D-02 is owned by AE. Contract implementation and runtime testing are not part of this documentation task; no transport, serialization format, schema compatibility policy or numeric expiry threshold is frozen here.
