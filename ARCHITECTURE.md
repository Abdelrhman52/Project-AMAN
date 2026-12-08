# Project AMAN — Repository Architecture

**Architecture status:** initial repository structure proposal based on the current staged prototype baseline. It is not a claim that any firmware or application module has been implemented or verified.

## 1. Selected repository shape

The repository has two top-level executable/runtime boundaries because the system has two physically distinct processing nodes:

1. `esp32/` owns the ESP32-WROOM-32 firmware and the single reusable five-sensor ToF acquisition subsystem.
2. `raspberry_pi/` owns the Stage 2 host application running on Raspberry Pi 4 Model B.

Within each runtime, directories are organized around confirmed capabilities rather than a universal layer template. The structure intentionally does not introduce a monorepo package system, hexagonal architecture, domain/application layers, generic `common` or `utils` directories, or a mandatory APP/MODULE/INTERFACE/BSP/PLATFORM hierarchy.

## 2. Approved implementation baseline

### Stage 1 — ToF-only prototype

The ESP32 owns the five VL53L1X sensors. Its responsibilities include sensor initialization and identification, XSHUT control, unique I2C address assignment, polling, status/validity handling, timestamped measurement records, configured directional mapping, sector interpretation, and basic alert generation through a buzzer and/or haptic output.

The five logical sensing regions are front-centre, front-left, front-right, ground-facing, and overhead-facing. Each sensor is a single-zone ranging device; the array must not be represented as a depth camera or continuous spatial map.

### Stage 2 — Camera Option A

Stage 2 retains the ESP32 ToF subsystem unchanged as the acquisition owner and adds a Raspberry Pi 4 Model B with one camera. The Pi captures frames, runs a lightweight object detector, receives timestamped ESP32 records, associates object labels with directional evidence only when the available camera geometry and ToF evidence support it, arbitrates candidate alerts, and generates concise offline speech.

The current implementation documents USB serial as the ESP32-to-Pi transport. This does **not** freeze the wire format: framing, baud rate, checksum, encoding, and reconnect behaviour remain implementation decisions to document and test.

## 3. Directory ownership

### `esp32/src/tof_sensing/`

**Owns:** the VL53L1X device-specific driver responsibility and five-sensor acquisition coordination: initialization, XSHUT/address sequence, polling, measurement validity/status, timestamps, and sensor identity/directional mapping.

**Does not own:** camera processing, Raspberry Pi serial parsing, cross-modal evidence association, speech, or the Stage 2 arbitration policy.

**Why it exists:** this is the central reusable sensing subsystem and must have one clear owner across both stages. Keeping the device and array responsibility cohesive avoids speculative driver/bus layers before the exact framework and breakout boards are selected.

### `esp32/src/obstacle_alerts/`

**Owns:** Stage 1 sector interpretation, configurable proximity rules, simple stability behaviour such as hysteresis/persistence where adopted, and basic buzzer/haptic alert behaviour.

**Does not own:** VL53L1X register access, sensor bus management, camera labels, cross-modal association, or Raspberry Pi speech arbitration.

**Why it exists:** directional obstacle interpretation and the basic local alert are a distinct Stage 1 product behaviour consuming validated ToF records.

### `esp32/src/sensor_stream/`

**Owns:** Stage 2 outbound publication of the ESP32 sensor records over the documented USB-serial link, including transport-side serialization once the packet contract is selected.

**Does not own:** sensor acquisition, sector policy, camera detection, or Pi-side parsing.

**Why it exists:** the ToF acquisition module remains reusable without depending on the Raspberry Pi transport. The exact packet framing and encoding are deliberately not represented by placeholder configuration.

### `esp32/tests/`

Reserved for ESP32-runtime integration and hardware-facing tests, such as multi-sensor startup/addressing, sensor identity, timing, invalid-data handling, directional coverage, alert behaviour, and stream publication. Focused unit tests may be colocated with their owning module when the selected language and build system make that practical.

### `raspberry_pi/src/camera_perception/`

**Owns:** one-camera capture and lightweight object-detection output, including detection metadata needed by later processing.

**Does not own:** ToF acquisition, serial record decoding, alert arbitration, or text-to-speech.

### `raspberry_pi/src/tof_input/`

**Owns:** reception of ESP32 sensor records over USB serial, parsing according to the eventually approved packet contract, and handling missing, malformed, duplicated, or stale records.

**Does not own:** direct I2C access to the VL53L1X array or a second sensor driver. The Pi consumes ESP32 measurements; it does not recreate them.

### `raspberry_pi/src/evidence_association/`

**Owns:** association of camera detections with directional ToF evidence where camera geometry and sensor evidence justify the association.

**Does not own:** camera capture/model execution, low-level serial transport, sensor acquisition, or final alert priority/output policy. A camera bounding-box centre alone is not a metric range measurement.

### `raspberry_pi/src/alert_arbitration/`

**Owns:** combining candidate events, proximity priority, speech rate-limiting, repeat suppression, stale-event handling, and the decision about which hint should be presented.

**Does not own:** hardware sensor drivers, camera capture, model inference, or audio-device implementation.

### `raspberry_pi/src/speech_output/`

**Owns:** offline text-to-speech rendering and the chosen spoken-output backend once selected. Speech should remain concise, rate-limited, and interruptible.

**Does not own:** object detection, sensor acquisition, evidence association, or alert priority decisions.

### `raspberry_pi/tests/`

Reserved for Pi application integration and hardware-in-the-loop tests: camera capture, detector behaviour, serial parsing, evidence association, arbitration, offline speech, concurrent load, and degraded/fault cases. Focused unit tests may be colocated with their owning module when the selected runtime supports it.

## 4. Data flow and dependency rules

### Stage 1 flow

```text
VL53L1X devices
      │
      ▼
esp32/tof_sensing
      │ validated, identified, timestamped records
      ▼
esp32/obstacle_alerts
      │
      ▼
Basic buzzer and/or haptic output
```

### Stage 2 flow

```text
VL53L1X devices                 One camera
      │                             │
      ▼                             ▼
esp32/tof_sensing          raspberry_pi/camera_perception
      │                             │ detections
      ▼                             │
esp32/sensor_stream                 │
      │ USB serial                   │
      ▼                             ▼
raspberry_pi/tof_input ───► raspberry_pi/evidence_association
                                     │ supported candidate events
                                     ▼
                         raspberry_pi/alert_arbitration
                                     │ selected spoken hint
                                     ▼
                           raspberry_pi/speech_output
```

### Allowed dependency directions

- ESP32 `tof_sensing` produces measurement records. `obstacle_alerts` and `sensor_stream` consume those records; neither reimplements sensor acquisition.
- `sensor_stream` depends on the ToF record contract, not on the internals of the sensor driver.
- Raspberry Pi `tof_input` and `camera_perception` produce separate evidence records.
- `evidence_association` may consume those records, but may not reach into camera SDK or sensor-driver internals.
- `alert_arbitration` consumes candidate events and owns priority/suppression policy. `speech_output` consumes selected output commands; it does not decide which hazard has priority.
- Raspberry Pi source must not import or duplicate ESP32 implementation code. The cross-device boundary is a documented data contract carried over USB serial, not a shared implementation folder.
- Hardware/framework APIs remain at the relevant runtime edge. Product decisions must not depend directly on vendor register definitions, a camera SDK, or RTOS internals.
- No cyclic dependencies. No sibling module may import another module's private implementation details; add a small public interface only when implementation creates a real need for one.

## 5. Decisions deliberately not encoded in the tree

The following are unresolved and must be decided from hardware inventory, engineering tests, and team agreement. No directories or framework files have been added solely for these choices.

- ESP32 development framework and version: ESP-IDF versus Arduino, including its actual build/component conventions.
- Whether the selected execution model needs explicit RTOS task decomposition, and whether any ISR-driven design is required. Do not assume FreeRTOS-specific module or task folders before this is established.
- Raspberry Pi application language, operating-system image, camera API, application runtime, and packaging/build tool.
- Exact camera model and whether the chosen single camera uses CSI or USB.
- Exact VL53L1X breakout-board variant, electrical details, board-specific pin mapping, I2C bus pins, XSHUT GPIO assignments, and final sensor mounting angles.
- USB-serial packet framing, baud rate, encoding, checksum, clock basis, reconnection policy, and exact record schema beyond the documented minimum fields (sensor ID, range in millimetres, validity/status, timestamp, and sequence number).
- Exact buzzer/haptic actuator, Raspberry Pi audio output device/backend, and user-facing cue grammar.
- Exact object detector, runtime, model version, class list, confidence threshold, and performance targets.
- Battery, regulators, power budget, thermal limits, final enclosure, and acceptance thresholds.

The current documents specify Raspberry Pi 4 Model B (4 GB or 8 GB) and one camera for Option A. They do not freeze the camera model, detector, or application stack.

## 6. Legacy design conflict resolution

The repository follows the later staged baseline rather than earlier Project AMAN configurations that described Raspberry Pi 5, dual IMX219 cameras, stereo depth reconstruction, and the prior spatial-audio direction. Those choices are not carried into this repository scaffold.

The Alternative Implementation Guide ver1.0 (2 December 2026) recommends implementing the five-sensor ToF-only version first and extending it with a Raspberry Pi 4 and one camera. The Engineering Technical Project Report ver2.2 Draft (8 December 2026) explicitly adopts that staged implementation as its current prototype baseline and identifies itself as superseding report ver2.1. The older `aman-manifest.yaml` is a 1 December 2026 draft tied to the earlier Raspberry Pi 5 / two-camera stereo baseline; it is not used to define this tree.

## 7. Placement rules for future files

- VL53L1X-specific register/configuration and sensor-array acquisition code belongs in `esp32/src/tof_sensing/`.
- Sector rules and Stage 1 buzzer/haptic behaviour belong in `esp32/src/obstacle_alerts/`.
- ESP32 record serialization/transmission belongs in `esp32/src/sensor_stream/` after the link contract is approved.
- Camera capture and inference wrappers belong in `raspberry_pi/src/camera_perception/`.
- USB-serial reading and record parsing belong in `raspberry_pi/src/tof_input/`.
- ToF/camera evidence matching belongs in `raspberry_pi/src/evidence_association/`.
- Event priority and duplicate/stale alert suppression belong in `raspberry_pi/src/alert_arbitration/`.
- Offline speech rendering and output-device integration belong in `raspberry_pi/src/speech_output/`.
- Do not add root-level `common`, `shared`, `utils`, `helpers`, `services`, `core`, `domain`, `application`, `platform`, `bsp`, `drivers`, or `interfaces` buckets. A purpose-named boundary may be introduced later only when actual code, ownership, reuse, or a framework convention justifies it.

## 8. Skill principles applied

- **Embedded architecture:** cohesive sensing and product modules; platform/framework details kept at the hardware edge; no forced five-layer architecture.
- **Embedded C style:** future public interfaces should document units, validity, ownership, timing, and error behaviour; fixed-width types and bounded behaviour should be considered when C is selected. No coding conventions are implemented in this structure-only archive.
- **Embedded driver design:** device-specific initialization, configuration, status, and error handling belong to the ToF owner; split bus transport only if it materially improves reuse, testing, or ownership.
- **ISR design:** any future ISR must remain short and defer processing through the APIs of the selected ESP32 framework; no ISR structure is assumed now.
- **RTOS design:** task/resource decomposition is conditional on the actual runtime choice and measured scheduling needs; no task-per-function structure is imposed.
- **Embedded documentation:** document only confirmed interfaces/configuration and label unresolved details as open; this architecture file records intent, not implementation evidence.
- **Structure Codebase:** organize around real executable boundaries and capabilities, keep the tree shallow, avoid speculative abstractions, and state dependency/placement rules alongside the directory tree.
