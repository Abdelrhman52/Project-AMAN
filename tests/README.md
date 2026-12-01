# Verification and Validation — W1-AE-01

This directory is reserved for future test plans, procedures, datasets and evidence. No requirement is marked Verified by the architecture draft.

Priority evidence to produce:

1. Camera identity, capture timestamp and synchronisation readiness logs.
2. Left/right skew distribution and dropped-frame measurements under representative motion/load.
3. Calibration and rectification evidence using held-out target poses.
4. Validity-aware disparity/depth test evidence, including unknown/invalid regions.
5. Obstacle-region and robust object-to-depth association tests.
6. CPU-only YOLO benchmark under concurrent stereo workload.
7. Track/time-alignment, event age/expiry and arbitration replay tests.
8. End-to-end cue latency, audio device failure, cue comprehension and ambient-hearing evaluation.
9. Thermal, power, battery and controlled degraded-state tests.

Every result must identify hardware/mount revision, image mode, calibration ID, matcher/model/audio configuration, software revision, date, conditions and test method.
