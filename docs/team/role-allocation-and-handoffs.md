# Team Workstream Allocation and Interface Handoffs

| Control | Value |
|---|---|
| Task | W1-AE-01 / P0.3 / D-02 |
| Version | 0.2-draft |
| Status | Project-plan workstream allocation; not a replacement for MRS/RTM formal requirement ownership |
| Primary owner of D-02 | AE — Abdelrahman El-Tayeb |
| Plan source | 12-Week Execution Plan pp.3–4, 9–11 |

## Subsystem / deliverable accountability

| Workstream | Accountable contributor | Plan work packages | Relevant outputs / interfaces |
|---|---|---|---|
| System architecture, data contracts, configuration baseline | AE — Abdelrahman El-Tayeb | 0.3; 3.3; 5.1; 5.2 | D-02 architecture baseline; fusion/event interfaces; Arbitration Engine and `AudioCommand` policy |
| Camera acquisition, synchronisation, supervisor, embedded runtime | MK — Mohamed Saad Khalifa Abdel-Kareem | 0.1; 2.1; 2.2; 6.1–6.4; 7.6–7.7 | `CameraFrame`, `StereoPair`, capture metadata, sync and health state; audio rendering/TTS worker |
| Mechanical / wearable / power / thermal | SM — Shahd Ayman Mustafa Abu El-Alaa | 0.2; 1.1; 7.1–7.5 | Camera carrier, measured optical baseline, enclosure, wiring, power and thermal interfaces |
| Stereo geometry / calibration / spatial mapping | ZH — Zeyad Ahmed Hamed Sayed | 1.0; 1.2; 1.3; 3.1; 3.2; 3.4; 7.8 | Calibration package, `DepthResult`, obstacle geometry, coordinate transforms and Auditory Digital Twin inputs |
| Semantic perception / object recognition / tracker | MT — Mariam Milad Taqi Nasif | 4.0–4.5 | `Detection`, approved classes, CPU-only model identity, semantic confidence and temporal track inputs |
| Integration / test / verification / metrics | KO — Kholoud Abu El-Oyoun Kamal Sayed | 0.4; 2.3; VV.1–VV.4; 8.2 | System requirements / verification traceability (D-01), instrumentation, integrated builds, test evidence and defect reports |

## Plan-defined artefact handoffs

| From | To | Artefact | Planned timing |
|---|---|---|---|
| MK | ZH | Synchronised stereo pairs with timestamps and measured skew | W4 |
| SM | ZH | Rigid carrier with measured baseline and drawing rev A | W3 |
| ZH | AE | Depth map and validity mask; later Digital Twin records | W5 / W8 |
| MT | AE | Detections, classes, confidences and track IDs | W6 / W8 |
| AE | MK | `AudioCommand` stream: direction, pattern, priority and expiry | W9 |
| SM | MK | Regulated 5 V rail and enclosure for firmware integration | W8 |
| All subsystem owners | KO | Tagged build and configuration manifest each week for test | W6 onward |

Handoffs are artefacts, not shared package ownership. KO executes V-01–V-18 and reports defects; the relevant subsystem owner fixes them. The project lead owns arbitration and fusion decisions and resolves interface disputes within the week (12-Week Execution Plan p.10).

## W1-AE-01 ownership

`W1-AE-01` maps to P0 work package `0.3`, owned by AE. Its content is the architecture baseline, coordinate frames, data contracts and repository. The corresponding plan deliverable is **D-02 — Architecture baseline: coordinate frames, data contracts, configuration manifest**, due W2. The complete D-02 package is therefore produced by AE with named inputs/handoffs from the other workstreams; it does not reassign ownership of D-01, D-03 or D-04.
