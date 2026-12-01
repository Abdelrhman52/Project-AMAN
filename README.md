# Project AMAN — W1-AE-01 Architecture Baseline

**Project:** AMAN — Awareness Beyond Sight  
**Task:** W1-AE-01 — System Architecture Baseline and Interface Contracts  
**Baseline label:** P0/0.3 (initial draft target; not an approved baseline)  
**Document version:** 0.1-draft  
**Status:** Draft Artifacts Created — Pending Engineering Review  
**Owner:** Abdelrahman El-Tayeb  
**Created:** 2026-12-01

> **Safety boundary:** AMAN is an experimental supplementary awareness aid. It is not a certified mobility aid and must not be represented as a replacement for a white cane, guide dog, orientation-and-mobility training, or the user's judgement.

## Purpose

This repository contains the initial W1-AE-01 documentation baseline: subsystem boundaries, logical data flow, coordinate and unit conventions, seven draft message contracts, requirements cross-reference, open-decision register, and a configuration manifest. It is an engineering documentation baseline only. No perception, fusion, tracking, arbitration, audio-DSP, or runtime worker has been implemented here.

## Start here

1. [`docs/architecture/system-architecture.md`](docs/architecture/system-architecture.md) — subsystem responsibilities, data flow, scheduling and fault behaviour.
2. [`docs/architecture/coordinate-frames.md`](docs/architecture/coordinate-frames.md) — frame definitions, units, transform naming and unresolved Head Frame decision.
3. [`docs/interfaces/interface-contracts.md`](docs/interfaces/interface-contracts.md) — seven draft contracts and specialist stereo structures.
4. [`docs/requirements/w1-ae-01-traceability.md`](docs/requirements/w1-ae-01-traceability.md) — traceability and source-availability limitations.
5. [`docs/requirements/source-inventory.md`](docs/requirements/source-inventory.md) — inspected source inventory and missing inputs.
6. [`docs/decisions/open-decisions.md`](docs/decisions/open-decisions.md) — C-series conflicts and OD-series decisions.
7. [`config/aman-manifest.yaml`](config/aman-manifest.yaml) — known baseline and null/TBD configuration values.
8. [`docs/quality/acceptance-checklist.md`](docs/quality/acceptance-checklist.md) — acceptance criteria review.
9. [`TASK_COMPLETION_REPORT.md`](TASK_COMPLETION_REPORT.md) — W1-AE-01 execution report.

## Repository status and source limitation

The working environment contained four engineering PDFs:

- Project AMAN Engineering Document Guide and Reading Order, ver1.0 (5 pages).
- Project AMAN Engineering Technical Project Report, ver2.1 (25 pages).
- Project AMAN End-to-End Hardware and Software Engineering Blueprint, ver1.3 (28 pages).
- Extracting Depth Information from Stereo Vision: Comprehensive Engineering Guide, Rev 2.0 (19 pages).

The following inputs named in the task prompt were not present in the uploaded files: AMAN Master Requirements Specification (AMAN-MRS-001), AMAN Requirements Traceability Matrix (AMAN-RTM-001), AMAN Requirements Completeness Report (AMAN-RCR-001), and the Project AMAN 12-Week Execution Plan. Consequently, requirement-ID descriptions and C/OD decision metadata that appear only in the task prompt are marked **prompt-specified / pending source-document confirmation**. No MRS/RTM/RCR wording, owner, acceptance criterion or verification status has been fabricated.

No pre-existing Project_AMAN repository was found in the working directory. This repository was created as a new local draft. No remote was configured and no remote push was attempted.

## Controlled vocabulary

| Label | Meaning |
|---|---|
| Confirmed Project Baseline | Explicitly stated in the current engineering baseline, subject to any recorded conflict. |
| Engineering Recommendation | Proposed implementation approach requiring review and/or validation. |
| Experimental | Candidate value or method requiring measurement. |
| TBD | Not specified or not measured in the available evidence. |
| Open Engineering Decision | Conflicting or unresolved choice requiring an authorised project decision. |

## Versioning and review

- Document version: `0.1-draft`.
- Contract version: `0.1-draft`.
- Configuration manifest version: `0.1-draft`.
- This is a Week 1 initial draft, not a Week 2 approved architecture.
- Review and update decision status only when the missing source documents, physical inspection records, calibration evidence, or formal team decisions are available.

See [`docs/control/revision-record.md`](docs/control/revision-record.md) for the local revision record and commit reference.
