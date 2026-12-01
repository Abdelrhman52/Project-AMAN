# Hardware Inventory — W1-AE-01

**Status:** Draft inventory template; no physical inspection performed during this documentation task.

## Confirmed project baseline

| Item | Baseline | Inventory still required |
|---|---|---|
| Compute | Raspberry Pi 5, 8 GB RAM | Board revision, serial/asset ID, cooling and power configuration. |
| Cameras | 2 × Raspberry Pi Camera Module 2 / Sony IMX219 | Physical left/right assignment, camera identity/serial, lens/focus variant and state. |
| Stereo carrier | Rigid mounting carrier; 45–50 mm optical-centre baseline is provisional | Drawing revision, measured optical-centre separation, camera pose and repeatability. |
| Camera links | Pi 5 dual CSI connections | Cable type/length, adapter orientation, strain relief and connector condition. |
| Audio | USB audio adapter/DAC and wired open-ear or bone-conduction candidate | Exact DAC, headset model, ALSA device mapping, latency and user-comprehension test. |
| IMU | Optional/deferred 6-axis device | Part number, axes, mounting and calibration only if approved for integration. |
| Power | Bench supply; portable regulated 5 V solution later | Supply model, measured peak load, regulator, battery, protection and runtime. |
| Cooling | Active Cooler or equivalent recommended | Exact cooler/enclosure airflow and thermal validation. |

## Inspection record to complete

| Field | Left camera | Right camera |
|---|---|---|
| Physical model / sensor | TBD | TBD |
| Serial / camera identity | TBD | TBD |
| Lens focus mechanism | TBD — C-01 | TBD — C-01 |
| Focus position / fixed state | TBD — C-01 | TBD — C-01 |
| Runtime image mode | TBD — OD-03 | TBD — OD-03 |
| Cable / connector identity | TBD | TBD |
| Inspection date / inspector | TBD | TBD |

Do not infer focus state from the Camera Module 2 product-family name. The Engineering Document Guide records a conflict between fixed-focus and adjustable-focus descriptions; inspect the supplied hardware before configuration freeze.
