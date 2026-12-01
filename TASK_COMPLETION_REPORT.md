# W1-AE-01 Execution Report

- **Project:** AMAN — Awareness Beyond Sight
- **Task:** W1-AE-01 — System Architecture Baseline and Interface Contracts
- **Priority / period:** P0 / Week 1 (as stated in the task prompt)
- **Owner:** Abdelrahman El-Tayeb (as stated in the task prompt)
- **Version:** 0.1-draft
- **Status:** Draft artifacts created — pending engineering review and missing source inputs
- **Execution date:** 2026-12-01

## A. Executive outcome

Created the initial system architecture baseline, coordinate-frame note and diagram, seven draft interface contracts, logical architecture diagram, provisional requirement traceability, open-decision register, configuration manifest and repository skeleton. This is a documentation/configuration task only; no runtime algorithm or production worker was implemented.

## B. Source package actually inspected

The four uploaded engineering PDFs were inspected: Engineering Document Guide ver1.0 (5 pages), Engineering Technical Project Report ver2.1 (25 pages), End-to-End Engineering Blueprint ver1.3 (28 pages), and Stereo Vision Engineering Guide Rev 2.0 (19 pages). The prompt's MRS, RTM, RCR and 12-Week Execution Plan were not attached and are explicitly recorded as missing in `docs/requirements/source-inventory.md`.

## C. Principal architecture baseline

The logical system uses two independent perception paths: (1) stereo geometry from paired IMX219 camera frames through pairing, rectification, disparity, depth reconstruction, validity checks and obstacle-region extraction; and (2) asynchronous CPU-only YOLO detections tied to source frame identity. Spatial representation/fusion joins compatible evidence and owns fused tracks/events. The Aman Arbitration Engine is the only authority that converts candidate events into approved cues. The Audio Renderer executes commands and its audio worker is the sole playback-device owner. The Health Supervisor monitors process, sensor, timing, thermal and power conditions.

Geometric obstacle evidence remains available when semantic detection is slow, unavailable or uncertain. Unknown/invalid depth remains unknown, never free space.

## D. Coordinate conventions

The documented OpenCV camera optical convention is X right, Y down, Z forward, right-handed, with metric positions in metres. Rectified reconstruction is identified as belonging to the first/left rectified camera frame. The Technical Report's practical head-frame proposal (X forward, Y left, Z up) conflicts with the Blueprint's illustrated convention (+Z forward, +X right). The head-frame choice, transform values and azimuth sign convention are therefore left OPEN/TBD; no world frame or IMU transform is invented.

## E. Interface contracts

Draft contracts cover CameraFrame, StereoPair, DepthResult, Detection, Track, SpatialEvent and AudioCommand. Source-specific `StereoFrame`, `DepthFrame`, `ObstacleRegion` and `ObstacleEvent` fields are retained through explicit mapping notes. Canonical names in the contract are proposed only; C-05 / AMAN-SW-003 remains open pending formal schema approval.

## F. Configuration and repository

The YAML manifest records confirmed hardware baseline fields separately from provisional or unknown values. Image mode, runtime resolution/frame rate, camera IDs, calibration identity and parameters, detector model/hash/runtime, timing thresholds, operating range, power/battery profile and audio latency remain TBD where not established. A documentation-only directory skeleton and local Git history were created. No remote repository was configured and nothing was pushed.

## G. Open engineering decisions

The register includes the task-prompt decision set C-01, C-02, C-05, C-06, OD-03, OD-04, OD-07, OD-19, OD-23 and OD-24. The camera focus conflict is retained as an unresolved inspection item: the Technical Report describes the supplied pair as fixed-focus, while the Blueprint and Stereo Guide refer to adjustable focus and setting a repeatable focus position. Other roadmap/phase-number and test-ID collisions are not silently reconciled.

## H. Acceptance review

See `docs/quality/acceptance-checklist.md`. AC-01 through AC-08 and AC-10 are met at draft-documentation level, with stated caveats. AC-09 is PARTIAL / NO because the MRS and RTM needed to authenticate unique requirement text, dependencies, ownership and acceptance criteria are missing.

## I. Remaining inputs required for closure

1. AMAN-MRS-001 — authoritative requirement statements and unique requirement identifiers.
2. AMAN-RTM-001 — dependencies, ownership, verification methods and acceptance criteria.
3. AMAN-RCR-001 — authoritative conflict and completeness audit.
4. Project AMAN 12-Week Execution Plan — P0/0.3, Week 1 schedule and actual role allocations.
5. Physical camera inspection and measurement/testing evidence to close focus, mounting, synchronization, calibration and performance TBDs.

## J. Engineering-review cautions

No requirements are marked Verified. A written schema is not evidence of runtime interoperability. Values for skew, event age, expiry, geometric confidence, semantic confidence, calibration acceptance and audio latency are not frozen. Project AMAN remains an experimental supplementary awareness aid, not a certified mobility aid or replacement for a white cane, guide dog, orientation-and-mobility training or user judgement.

## K. Revision identity

Version 0.1-draft; intended as the initial Week 1 architecture baseline for review, not the Week 2 approved architecture. Local Git commits are recorded in `GIT_COMMIT.txt`; no remote push was performed.
