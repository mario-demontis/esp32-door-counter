# Project knowledge base

**Generated:** 2026-12-19
**Commit:** `0ef67f0`
**Branch:** `main`

## Overview

ESP32 doorway occupancy counter, currently at the prototype specification stage.
Freenove ESP32-S3 CAM performs local machine vision; a Raspberry Pi hosts Mosquitto and Home Assistant (HA).

## Structure

`README.md` is the current MVP specification. `firmware/` contains the initial Zephyr C application. `BUILD.md` documents compilation. `west.yml` is an optional T2 workspace manifest, pinning Zephyr and its required modules. HA configuration and automated tests have yet to be introduced.

## Where to look

| Task | README section |
|---|---|
| Hardware placement and image processing | First prototype |
| Direction logic and zone transitions | Counting a crossing |
| Event contract and duplicate handling | MQTT |
| Acceptance criteria and manual validation | First test |

## Prototype conventions

- Mount the camera above the doorway, facing down, with both sides of the threshold visible.
- Process a cropped grayscale region locally using background subtraction and the centroid of the largest foreground region.
- Zone A is the hallway; zone B is the room. Keep a buffer zone at the threshold.
- A→B is entry (`in`); B→A is exit (`out`). Require brief zone dwell to stabilize transitions.
- HA displays entry count, exit count and estimated occupancy, with an empty-room occupancy reset. The intended automation turns on the light on entry and off at zero occupancy.

## MQTT contract

- Initial topic: `door_counter/porta_studio/crossing`.
- Payload fields: `event_id` (boot session ID plus sequence number, e.g. `boot-7f2a:42`) and `direction` (`in`/`out`).
- Publish with QoS 1 and retain disabled. Deduplicate event IDs at the consumer before updating counts.

## Anti-patterns

- Keep camera images on the device; transmit crossing events only.
- Emit exactly one event upon completion of a crossing. Threshold approaches and turnbacks must emit zero events.
- Avoid treating estimated occupancy as exact after a connection loss or detection error.

## Validation

- Record 40 individual crossings manually, 20 per direction, plus 10 turnbacks.
- Compare received events against the manual record. Report missed crossings, incorrect directions, duplicates and false events.
- Acceptance target: at least 38/40 crossings counted exactly once in the correct direction and 0/10 turnbacks producing events.
- Exercise closely spaced crossings, opposing traffic and sudden lighting changes; initial assumptions are one person at a time and adequate lighting.

## Development environment

- Keep the firmware independent of workspace topology (T1, T2 or T3) and resolve dependencies through the standard Zephyr build system. Avoid hard-coded workspace paths.
- The firmware uses C, Zephyr 4.5.1 and SDK 1.0.1 with the ESP32-S3 Xtensa toolchain.
- See `BUILD.md` for prerequisites and commands. On the current development machine, activate the environment and build from the repository root:

```bash
source ~/.venvs/zephyr-4.5/bin/activate
west build -b esp32s3_devkitc/esp32s3/procpu -d build/esp32s3 firmware
west build -b native_sim/native/64 -d build/native_sim firmware
```

Use the generic `esp32s3_devkitc/esp32s3/procpu` board for toolchain smoke tests until the Freenove board configuration exists. Use `native_sim/native/64` for host simulation without hardware. The initial firmware prints `Hello World!` on startup.
