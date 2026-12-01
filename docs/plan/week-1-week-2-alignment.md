# W1-AE-01 Alignment with the 12-Week Execution Plan

| Control | Value |
|---|---|
| Plan | Project AMAN — 12-Week Execution Plan, issued 28 Nov 2026 |
| Plan period | 30 Nov 2026 – 21 Feb 2027 |
| Current task | W1-AE-01 / P0.3 / D-02 |
| Version | 0.2-draft |
| D-02 owner | AE — Abdelrahman El-Tayeb |
| D-02 due | W2 (7–13 Dec 2026) |

## Traceability to the execution plan

The plan labels **P0.3** as “Architecture baseline, frames, data contracts, repo” and assigns it to AE. Page 3 defines the P0 deliverable D-02 as “Architecture baseline: coordinate frames, data contracts, configuration manifest” (Week 2). Page 11 repeats D-02, P0, owner AE, due W2. This repository is the supporting artifact package for that deliverable.

## W1 and W2 schedule context

| Week | Dates | Plan focus relevant to this task | Architecture task exit / dependency |
|---|---|---|---|
| W1 | 30 Nov–6 Dec 2026 | Kick-off, role charter/calendar check; Pi 5 + dual IMX219 bring-up starts; carrier CAD; architecture baseline drafted; YOLO class list/annotation protocol; verification plan drafted | Draft D-02; confirm roster/work-package mapping; record open interface decisions rather than freezing unsupported values |
| W2 | 7–13 Dec 2026 | Both cameras streaming; bench power/cooling baseline; architecture and verification plan approved; calibration toolchain and target ready | D-02 review and approval at M1; D-02 owner AE. M1 is the Level 1 architecture/hardware baseline gate |

**Important:** W1-AE-01 drafting is not M1 approval. The package is deliberately marked `0.2-draft`; the project lead / team must review the architecture and formally approve the Level 1 baseline at M1. No camera bring-up, power measurement or verification evidence is claimed by this documentation package.

## Milestone and companion deliverables

| Plan item | Owner | Due | Relationship to W1-AE-01 |
|---|---|---|---|
| D-01 — System requirements specification and SYS ↔ V traceability matrix | KO | W2 | Companion requirements/verification deliverable; team role allocation is recorded, but D-01 is not relabelled as D-02 |
| D-02 — Architecture baseline: frames, contracts, manifest | AE | W2 | Primary deliverable represented by this repository |
| D-03 — Camera identity and concurrent-capture log | MK | W2 | Required hardware evidence input; not available from architecture drafting alone |
| D-04 — Bench power and thermal baseline note | SM | W2 | Required hardware evidence input; not available from architecture drafting alone |

M1 is scheduled at the end of W2 (13 Dec 2026). Its exit evidence includes both cameras streaming with logged IDs/timestamps, stable bench power/temperature, and approved Level 1 architecture baseline (12-Week Execution Plan p.2).

## Phase / test identifier caution (C-06 / OD-22)

Use the **12-Week Execution Plan** identifiers for schedule references in this repository: P0–P8; W1–W12; D-01–D-24; and verification references V-01–V-18 following Technical Report ver2.1, as stated in the plan executive summary. The older Blueprint uses P0–P7 and a shorter V-series, and the MRS records C-06. This is a controlled plan-reference convention for this task, not a claim that C-06 has been permanently resolved across every historic source.
