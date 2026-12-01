# W1-AE-01 Requirements Traceability

| Control item | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task ID | W1-AE-01 |
| Document ID | AMAN-RT-W1-AE-01 |
| Version | 0.1-draft |
| Status | Preliminary cross-reference — MRS/RTM not supplied |
| Owner | Abdelrahman El-Tayeb |
| Creation date | 2026-12-01 |
| Revision history | 0.1-draft — requirement IDs mapped from task instructions and current engineering PDFs |

## 1. Source availability and traceability limitation

The current upload contains the Engineering Document Guide, Technical Report ver2.1, End-to-End Blueprint ver1.3 and Stereo Guide Rev 2.0. The following requested requirement/audit sources were not present:

- AMAN Master Requirements Specification (AMAN-MRS-001; described in the task prompt as 173 requirements / 134 pages).
- AMAN Requirements Traceability Matrix (AMAN-RTM-001).
- AMAN Requirements Completeness Report (AMAN-RCR-001).

Therefore, the table below is a **preliminary architecture cross-reference**, not an extraction from MRS/RTM. The IDs and short descriptions below are reproduced from the W1-AE-01 task instructions. Exact requirement statements, classification, dependencies, owners, acceptance criteria and current verification status must be confirmed from the actual MRS/RTM. The C-series and OD-series descriptions also remain prompt-specified until the RCR/MRS are supplied.

The task instructions state that the requirements package currently marks requirements Not Verified because it contains no verification evidence. Since the MRS/RTM files are unavailable, this draft does not independently validate that status; it preserves **Not Verified / verification evidence unavailable** rather than marking anything Verified.

## 2. Relevant requirement cross-reference

| Requirement ID | Scope stated in task instructions (not independently verified against MRS) | Architecture / artifact constrained | Available engineering evidence | Current draft status |
|---|---|---|---|---|
| AMAN-SYS-004 | Geometric obstacle channel independence | Geometric path; YOLO isolation; fault behaviour | Technical Report §4.1–4.3, §9 (PDF pp.6–7, 14); Blueprint §3.2–3.3, §5.4, §8.4 (PDF pp.5–6, 12, 21); Stereo Guide §10.1 (PDF p.13) | Drafted; source MRS/RTM confirmation pending; Not Verified |
| AMAN-SW-002 | Process/thread design and module boundaries | System architecture, logical diagram, worker boundaries | Blueprint §8.2 (PDF p.21); Technical Report §14 (PDF p.18) | Drafted; source MRS/RTM confirmation pending; Not Verified |
| AMAN-SW-003 | Minimum data contracts | Seven message contracts and C-05 field mapping | Blueprint §8.3 (PDF p.21); Technical Report Appendix B (PDF p.24); Stereo Guide Appendix B (PDF pp.18–19) | Proposed schema only; C-05/OD-19 open; Not Verified |
| AMAN-SW-004 | Interface and data-ownership rules | Producer/consumer matrix; fusion/arbitration/audio authority | Technical Report §4.2–4.3 (PDF p.7); Stereo Guide §10.4 (PDF p.14) | Drafted; source MRS/RTM confirmation pending; Not Verified |
| AMAN-SW-005 | Scheduling priority | Queue and scheduling policy | Blueprint §3.3 (PDF p.6); Technical Report §14.2–14.4 (PDF p.18) | Relative priority documented; numerical deadlines TBD; Not Verified |
| AMAN-SW-006 | Health Supervisor | Health monitor boundary, fault/degraded status | Technical Report §4.2, §14 (PDF pp.7, 18); Blueprint §8.2 and §8.4 (PDF p.21) | Boundary documented; supervisor self-failure policy incomplete; Not Verified |
| AMAN-SPA-008 | Coordinate-frame labelling, units and sign validation | Frame/unit convention and coordinate validation | Technical Report §6.1–6.6 and Appendix A (PDF pp.8–10, 24); Stereo Guide §3.4 and Appendix A (PDF pp.6, 18) | Camera convention documented; Head Frame signs open; Not Verified |
| AMAN-SPA-009 | Camera optical frame | Camera optical frame axes | Technical Report §6.1 (PDF p.8); Stereo Guide §3.4 (PDF p.6) | Drafted; Not Verified |
| AMAN-SPA-010 | Rectified-left-camera-to-head transform chain | Rectification and camera-to-head transform chain | Technical Report §6.2–6.7 (PDF pp.9–11); Stereo Guide §3.4 (PDF p.6) | Chain naming drafted; transform calibration TBD; Not Verified |
| AMAN-SPA-011 | Head Frame definition | Head axes, origin, azimuth/elevation signs | Technical Report §6.3 (PDF p.9); Blueprint §7.6 (PDF p.16); task prompt identifies C-02 | OPEN under C-02 / OD-07; Not Verified |
| AMAN-SPA-016 | Data flow from camera frames to SpatialEvent | Architecture diagram and contracts | Blueprint §3.2 and §8.2–8.3 (PDF pp.5, 21); Technical Report §4, §10 (PDF pp.6–7, 15); Stereo Guide §10 (PDF pp.13–14) | Drafted; source MRS/RTM confirmation pending; Not Verified |

## 3. Additional requirement families to map when RTM is supplied

The task prompt asks for relevant ACQ, HW, PERF, ARB and AUD requirements where supported by the RTM. The RTM is not attached, so unique IDs must not be invented. The engineering sources do support the following requirement topics, but no unique MRS IDs are asserted here:

| Topic family | Source-supported architecture constraint | Evidence location |
|---|---|---|
| Acquisition / camera timing | Identify left/right cameras and sequence IDs; timestamp frames; pair on timestamp and synchronisation state; reject invalid/excessive-skew pairs. | Blueprint §2.1 and §3.2 (PDF pp.5–6); Stereo Guide §4.2–4.5 (PDF pp.7–8). |
| Hardware baseline | Raspberry Pi 5 8 GB; 2 × IMX219; no external accelerator; final camera mode, focus and measured baseline require confirmation. | Technical Report §5 (PDF pp.7–8); Blueprint document boundary and §3.1 (PDF pp.1, 5–6). |
| Performance | Characterise complete concurrent workload, stage latency, thermal and power; do not state unmeasured frame rate/range/accuracy. | Technical Report §5.1 and §18–19 (PDF pp.7, 20–21); Stereo Guide §12 (PDF pp.16–17). |
| Arbitration | All user-facing outputs go through Aman Arbitration Engine; stale/duplicate events suppressed; priority and expiry validated. | Technical Report §3, §11 (PDF pp.6, 15–16); Blueprint §6.4 and §7.11 (PDF pp.13, 20). |
| Audio | Approved cue commands; preserve ambient awareness; distinguish directional/proximity/identity/status cues; exact thresholds require user testing. | Technical Report §12 (PDF pp.17–18); Blueprint §7.7–7.12 (PDF pp.16–20). |
| Safety / privacy | Supplementary awareness only; local/offline pipeline; no default persistent identifiable scene-video storage; explicit degraded/status handling. | Technical Report §2 and §20 (PDF pp.4, 22–23); Blueprint §12.3 (PDF p.26). |

## 4. Requirement verification status

No requirement is marked Verified by this architecture task. The produced artifacts are design/documentation evidence only. They do not constitute hardware tests, camera timing measurements, calibration acceptance, detector evaluation, audio evaluation, safety validation or user testing.

For each requirement, the MRS/RTM owner must later add the authoritative statement, allocation, verification method, acceptance criteria, evidence reference, hardware/configuration revision and test date. The Technical Report explicitly states that a requirement is not verified merely because a feature appears to work in a demonstration (Technical Report §3.1, PDF p.6).

## 5. Missing source inputs required to complete traceability

1. AMAN-MRS-001 — exact requirement text, type, applicability and revision.
2. AMAN-RTM-001 — requirement-to-source mapping, dependencies, subsystem/human ownership, verification method and acceptance criteria.
3. AMAN-RCR-001 — source conflicts C-01/C-02/C-05/C-06, open decisions OD-03/04/07/19/23/24, missing-field audit and conflict closure status.
4. 12-Week Execution Plan — P0/0.3 page 3, Week 1 schedule page 8, roles page 9.

Until then this table remains preliminary and no requirement status is upgraded.
