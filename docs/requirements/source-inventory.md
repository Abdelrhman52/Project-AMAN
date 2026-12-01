# W1-AE-01 Source Inventory and Evidence Register

| Field | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task | W1-AE-01 / P0.3 / D-02 |
| Version | 0.2-draft |
| Status | All named task sources now supplied and inspected for the relevant scope |
| Source authority | MRS/RTM/RCR support the three engineering baseline documents; execution plan supplies work-package ownership and schedule |

## Source register

| Source | Version / pages | Purpose | Relevant inspected content | Use limitation |
|---|---|---|---|---|
| Engineering Document Guide and Reading Order | ver1.0 / 5 pages | Document hierarchy, reading order and known source conflicts | §2–5 hierarchy and order; §8 C-01 focus discrepancy; PDF pp.2–4 | Inspected with page images and parsed text; no requirements database. |
| Engineering Technical Project Report | ver2.1 / 25 pages | System requirements, functional architecture, hardware, coordinate frames, fusion, arbitration, embedded design and open decisions | §3–6, §9–14, §17–22, Appendix A–B; notably PDF pp.6–10, 14–18, 23–24 | System design baseline; numerical performance remains unmeasured. |
| End-to-End Hardware and Software Engineering Blueprint | ver1.3 / 28 pages | Implementation and integration path, work stages, minimum data contracts, fault handling and spatial audio | §2–8, §11–14; notably PDF pp.5–6, 16–21, 26–27 | Candidate implementation values and human-factors thresholds remain provisional. |
| Stereo Vision Engineering Guide | Rev 2.0 / 19 pages | Specialist camera acquisition, synchronisation, calibration, StereoSGBM, validity, uncertainty, obstacle regions and tracking | §3.4–5, §7–11, §14, Appendix A–B; PDF pp.6–9, 13–15, 18–19 | No validated performance; thresholds must be established experimentally. |
| AMAN Master Requirements Specification | AMAN-MRS-001 v1.0 draft / 134 pages | Consolidated requirement baseline; 173 unique IDs and source references | §2 system requirements; §10 software/data; §17 index; §18 conflicts/open decisions; PDF pp.7–13, 84–91, 124–133 | All requirements Not Verified; 171 acceptance thresholds TBD; no requirement owner defined by source. |
| AMAN Requirements Traceability Matrix | AMAN-RTM-001 v1.0 draft / 95 pages | Individual requirement traceability records, dependencies, verification methods and acceptance criteria | Index PDF pp.3–10; selected detailed records for SYS-004, ACQ-006, STE-014/017, SPA-011 and SW-003 | RTM explicitly leaves requirement owner and priority unspecified; all statuses Not Verified. |
| AMAN Requirements Completeness Report | AMAN-RCR-001 v1.0 draft / 7 pages | Audit of requirement extraction, 8 source conflicts, 24 open decisions and missing information | §1–9; especially PDF pp.3–7 | Substantial, not proven complete; no independent second extraction; 0 owners; 0 verified; 171 acceptance thresholds TBD. |
| Project AMAN 12-Week Execution Plan | Issued 28 Nov 2026 / 13 pages | P0–P8 work packages, W1–W12 dates, team responsibilities, handoffs, D-01–D-24 and M1–M6 | P0.3 and D-02 PDF pp.3, 6; W1/W2 schedule p.8; team roles p.9; ownership/handoffs p.10; deliverables p.11 | Plan establishes package accountability, not MRS requirement owners; W2 D-02 is planned, not evidence of approval. |
| Team roster card and supplied project-role statement | Image + user-provided text / 6 contributors | Full team names, programme labels, faculty and AMAN project roles | Team roster card; cross-check against 12-Week Execution Plan pp.1, 9–10 | Name spelling differences recorded; student IDs/credit counts excluded as irrelevant to engineering work. |

## Source hierarchy and interpretation

1. **Technical Report ver2.1** is the primary system-level engineering reference.
2. **Blueprint ver1.3** is the implementation and integration reference.
3. **Stereo Guide Rev 2.0** is the specialist stereo-depth reference.
4. **MRS-001 / RTM-001 / RCR-001** provide consolidated requirement IDs, traceability records, classification, audit conflicts and open decisions; they do not silently override original technical source text.
5. **12-Week Execution Plan** supplies project-specific work-package owners, handoffs, week dates and D-02 assignment. It does not supply formal MRS/RTM requirement owners, which remain unspecified.

## Evidence status

MRS-001 states that all 173 requirements are Not Verified. RCR-001 reports 8 conflicts (C-01…C-08), 24 open decisions (OD-01…OD-24), 171 requirements whose acceptance threshold is TBD, and zero requirement owners defined in the source documents. These remain the governing evidence constraints for this draft.

## Team-name handling

Use `docs/team/team-roster.md` for the full-name roster supplied in the current task. The plan's short forms (AE, MK, SM, ZH, MT, KO) are retained as identifiers. The two source spelling differences and the `Ahmed`/`Abdelrahman` discrepancy are recorded; the task owner is not silently reassigned.

## Source-file SHA-256 register

Original source PDFs are not duplicated into this repository. The following hashes identify the exact uploaded files used for this revision.

| Uploaded source filename | SHA-256 |
|---|---|
| `Project_AMAN_Engineering_Document_Guide_and_Reading_Order_ver1.0(4).pdf` | `1a053818d89a0a5cda177166ea841898ef4669b15c2e3033771b0888fb8dca10` |
| `Project_AMAN_Engineering_Technical_Report_ver2.1_Figures_Verified(8).pdf` | `0ea23448e05a3933f46630e09429cb3acc3abb5d166419217ad7857dfe7020a9` |
| `Project_AMAN_End_to_End_Hardware_Software_Engineering_Blueprint_ver1.3_Spatial_Auditory_Cues(6).pdf` | `c632c67ed633eddef6177f59b73dd7bc8dd34c5bc3e0bffd9f13acf5b65e58c2` |
| `Project_AMAN_Extracting_Depth_from_Stereo_Vision_Engineering_Guide_Rev2.0(4).pdf` | `43f566a7c61dc0635e2dbb1c57bd5a99abd1e9604b8d4cee7fa9ceb5a95ca333` |
| `AMAN_Master_Requirements_Specification(2).pdf` | `ab7d81f87588fa1fb8fdba576e133e29ff1e4ad6a280c00cda10a146d0a5ad57` |
| `AMAN_Requirements_Traceability_Matrix(2).pdf` | `e1dbfd80acdf18521c6a8f6a8f801fc0a614ceaf24d989a624d0dac263bb2e2e` |
| `AMAN_Requirements_Completeness_Report(2).pdf` | `5806f85298a2b41ceec8a6440186f6c72af33dc5064f0471f6ac9c36ce25b899` |
| `Project_AMAN_12_Week_Execution_(2).pdf` | `cba3cc6cffbbc7f77bbac58a7235d60e664388004a725f6fdc90b6c568738b21` |
