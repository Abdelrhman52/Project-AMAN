# Project AMAN — W1-AE-01 Architecture Baseline

**Task:** W1-AE-01 — System Architecture Baseline and Interface Contracts
**Plan mapping:** P0.3 / D-02
**Baseline label:** P0/0.3 (draft, not approved)
**Repository version:** 0.2-draft
**Status:** Source-complete documentation package for D-02 review; physical and approval evidence remains outstanding
**D-02 owner:** Abdelrahman El-Tayeb (AE)
**Planned due:** W2, 13 December 2026 (M1 gate)

> **Safety boundary:** AMAN is an experimental supplementary awareness aid. It is not a certified mobility aid and must not be represented as replacing a white cane, guide dog, orientation-and-mobility training, orientation-and-mobility assistance or the user's judgement.

## What this repository contains

This repository is the documentation/configuration package for P0 work package 0.3. It covers subsystem boundaries, independent geometric and semantic processing paths, coordinate frames, the seven draft interface contracts, all 173 MRS requirement IDs in a focused architecture-traceability index, all eight source conflicts and 24 open decisions, the team workstream allocation, plan alignment, and the configuration manifest.

No production software, runtime worker, stereo algorithm, YOLO inference, fusion implementation, DSP pipeline or benchmark has been implemented here.

## Start here

1. [`docs/plan/week-1-week-2-alignment.md`](docs/plan/week-1-week-2-alignment.md) — P0.3 / D-02 schedule, owner and M1 gate.
2. [`docs/architecture/system-architecture.md`](docs/architecture/system-architecture.md) — architecture boundaries, flows, worker responsibilities and safety rules.
3. [`docs/architecture/coordinate-frames.md`](docs/architecture/coordinate-frames.md) — camera/head/world frames and transform constraints; C-02 remains open.
4. [`docs/interfaces/interface-contracts.md`](docs/interfaces/interface-contracts.md) — seven proposed message contracts and field reconciliation under C-05.
5. [`docs/requirements/w1-ae-01-traceability.md`](docs/requirements/w1-ae-01-traceability.md) — task-critical requirements and RTM limitations.
6. [`docs/requirements/w1-ae-01-mrs-traceability.csv`](docs/requirements/w1-ae-01-mrs-traceability.csv) — all 173 unique MRS requirement IDs, classifications, source codes and artifact mappings.
7. [`docs/decisions/open-decisions.md`](docs/decisions/open-decisions.md) — C-01…C-08 and OD-01…OD-24; none silently closed.
8. [`docs/team/team-roster.md`](docs/team/team-roster.md) — six members, full names and source-name reconciliation.
9. [`docs/team/role-allocation-and-handoffs.md`](docs/team/role-allocation-and-handoffs.md) — subsystem leads, work packages and interface handoffs.
10. [`config/aman-manifest.yaml`](config/aman-manifest.yaml) — configuration identity; every unknown value remains null/TBD.
11. [`docs/quality/acceptance-checklist.md`](docs/quality/acceptance-checklist.md) and [`TASK_COMPLETION_REPORT.md`](TASK_COMPLETION_REPORT.md) — review and execution outcome.

## Key engineering invariants

- The geometric obstacle channel must continue if YOLO is slow, unavailable or uncertain.
- Invalid or missing depth is `UNKNOWN`, never free space.
- Geometry and semantic confidence remain separate.
- Only spatial representation publishes fused records/events.
- Only the Aman Arbitration Engine promotes events to user-facing cues.
- The audio worker is the sole owner of the playback device.
- Every frame/pair/result/track/event/command carries explicit identity, time, coordinate frame, validity and provenance as applicable.
- Queues are bounded; stale frames/events/commands are rejected or expired.
- Unmeasured values, decision options and numeric thresholds remain TBD.

## Source package

All task sources named in the execution prompt have been supplied and inspected for the relevant W1-AE-01 scope: the three engineering references plus the document guide, MRS-001, RTM-001, RCR-001 and the 12-Week Execution Plan. See [`docs/requirements/source-inventory.md`](docs/requirements/source-inventory.md) for versions, page counts, inspected sections and limitations.

## Review status — important

This package is **not the Week 2 approved Level 1 architecture**. The plan says W1 is for drafting and W2 (7–13 Dec 2026) is for architecture/verification-plan approval at M1. All 173 MRS requirements remain Not Verified; writing a contract or diagram is not test evidence. All 8 C-conflicts and 24 OD decisions remain open until required evidence and project approval are recorded.

## Local Git status and GitHub publishing

The local repository is initialised on branch `main` with a clean working tree at the latest committed revision. No remote URL is configured because no existing Project AMAN repository was exposed by the connected GitHub account and the available GitHub connector does not provide a create-repository operation. No push is claimed or attempted. After a private GitHub repository is created and its exact URL is known, set `origin` to that URL and push `main`; do not publish the team roster to a public repository without the team's approval.

Example commands after an empty destination repository exists:

```bash
git remote add origin https://github.com/<owner>/<repository>.git
git push -u origin main
```

See [`docs/release/github-publishing.md`](docs/release/github-publishing.md).
