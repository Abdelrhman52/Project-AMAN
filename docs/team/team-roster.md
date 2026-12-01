# Project AMAN — Team Roster and Project Roles

| Control | Value |
|---|---|
| Project | AMAN — Awareness Beyond Sight |
| Task | W1-AE-01 / P0 work package 0.3 / Deliverable D-02 |
| Version | 0.2-draft |
| Status | Team roles mapped from the supplied roster and 12-Week Execution Plan; formal requirement ownership remains TBD in MRS/RTM |
| Source basis | User-supplied team card + role statement; 12-Week Execution Plan pp.1, 9–10 |

## Roster

The common faculty is recorded as **Faculty of Artificial Intelligence and Data Management**, as provided by the project lead. Programme labels below follow the team card. Student IDs and passed-credit values are intentionally not reproduced because they are not needed for engineering ownership or traceability.

| Key | Full name used in this draft | Programme (team card) | Project role | 12-week plan responsibility |
|---|---|---|---|---|
| AE | **Abdelrahman El-Tayeb** | Data Science | Project Lead / Supervisor; Systems Engineer | System architecture and data contracts; fusion/events; Aman Arbitration Engine; project gate decisions |
| ZH | **Zeyad Ahmed Hamed Sayed** | Data Science | Computer Vision / Stereo Engineer | Stereo calibration/rectification, StereoSGBM depth, 3-D spatial mapping / Auditory Digital Twin |
| KO | **Kholoud Abu El-Oyoun Kamal Sayed** | Data Science | Integration / Test Engineer | End-to-end integration, V-01–V-18 verification/validation, benchmarking and metrics |
| MK | **Mohamed Saad Khalifa Abdel-Kareem** | Computer Science | Hardware / Embedded Engineer; Audio / DSP Engineer | Raspberry Pi 5 embedded firmware, camera acquisition/synchronisation/supervisor; spatial audio, offline TTS and DSP |
| MT | **Mariam Milad Taqi Nasif** | Artificial Intelligence | AI / Object-Recognition Engineer | CPU-only YOLO optimisation, asynchronous detection, obstacle classification and temporal tracking |
| SM | **Shahd Ayman Mustafa Abu El-Alaa** | Information Technology | Mechanical / Wearable Engineer | Rigid stereo carrier, wearable enclosure, wiring/strain relief, power regulation and thermal management |

## Source-name reconciliation (do not silently normalise)

1. The free-text team details contain the lead label `Ahmed`; the supplied team-card image and the 12-Week Execution Plan p.9 both identify the project lead as **Abdelrahman El-Tayeb**. This baseline uses Abdelrahman El-Tayeb for AE / D-02 because those two project records agree. Confirm whether `Ahmed` was a placeholder or an intended alternative display name.
2. The team-card image and supplied full name use **Zeyad**; the execution plan abbreviates the same stereo engineer as **Ziad Ahmed Hamed**. This baseline preserves the supplied full name and maps it to plan key `ZH`.
3. The roster card and user-supplied full name use **Shahd Ayman Mustafa**, while the execution plan uses **Shahd Ayman Mostafa**. This baseline preserves the supplied full name and maps it to plan key `SM`.
4. The user-supplied Kholoud name uses **Abu El-Oyoun**; the plan/card spellings are shortened or differ slightly (`Abou El-Ouyoun` / `Abol-Eyon`). The supplied full name is preserved under plan key `KO`.
5. The execution plan shortens other names to omit middle/family elements. The full names above follow the user-provided roster; plan keys (AE, ZH, KO, MK, MT, SM) are retained for work-package traceability.
6. These spelling differences do not alter technical ownership. If the institution requires an exact legal-name register, confirm the spellings before a formal submission.

## Governance distinction

- The execution plan assigns **work-package accountability**. These people are used below as workstream leads for project delivery.
- AMAN-MRS-001 / AMAN-RTM-001 explicitly state that **formal requirement owners are not named in the source documents**. The formal RTM owner field therefore remains `TBD`; a workstream lead is not silently substituted into that field.
- The project plan states one accountable owner per work package; phase exit evidence is signed by the phase lead, and milestone gates are signed by the project lead (12-Week Execution Plan p.10).
