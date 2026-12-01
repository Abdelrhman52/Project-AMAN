# Calibration Data — W1-AE-01

This directory is reserved for versioned calibration packages. It intentionally contains no invented calibration files or parameters.

A future calibration package should preserve, as one configuration-controlled unit:

- Physical camera IDs/serials and left/right assignment.
- Lens variant and focus state for both modules.
- Mechanical mount revision and measured optical-centre baseline.
- Exact runtime image size, crop, scaling, pixel format and relevant camera controls.
- Per-camera intrinsics and distortion parameters (`K`, `D`).
- Stereo extrinsics (`R`, `T`) and measured baseline.
- Rectification transforms/maps (`R1`, `R2`), projections (`P1`, `P2`), `Q`, valid ROIs and image dimensions.
- Calibration method, target geometry, capture set, date, operator and software versions.
- Reprojection and epipolar residuals, rectified overlap, repeatability and range-error evidence.
- Calibration ID, revision, acceptance status and validity conditions.

Calibration acceptance thresholds are TBD. The Stereo Guide explicitly advises against universal numerical limits before the target, lens and operating range are characterised (Rev 2.0 §5.3, PDF p.8).
