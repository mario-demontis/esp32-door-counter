# ESP32 Door Counter

A small machine vision project that counts people crossing a doorway in either direction. An ESP32-S3 CAM processes images on the device and sends crossing events to Home Assistant over MQTT. The first use case is to turn on a light when someone enters and turn it off when the estimated occupancy returns to zero.

## First prototype

- Mount a Freenove ESP32-S3 CAM above the doorway, facing down. Frame a small area on each side of the threshold.
- Run Mosquitto and Home Assistant on a Raspberry Pi. Home Assistant shows entry and exit counts and estimated occupancy, with a way to reset occupancy when the room is empty.
- Process a cropped region in grayscale on the ESP32. Start with background subtraction and track the centroid of the largest foreground region. MQTT carries crossing events only. Images stay on the device.

## Counting a crossing

Zone A is on the hallway side and zone B is on the room side, with a buffer zone at the threshold. A complete crossing from A to B counts as an entry. A crossing from B to A counts as an exit. The firmware emits one event when the tracked person reaches the destination zone. If someone stops at the threshold and turns back, the firmware emits no event. Require the tracked position to remain in a zone briefly to reduce false transitions near its boundaries.

The first prototype assumes one person at a time and adequate lighting. Test closely spaced crossings, people passing each other, and sudden changes in lighting to see where the approach breaks down.

## MQTT

Initial event topic: `door_counter/porta_studio/crossing`. Example payload:

```json
{"event_id":"boot-7f2a:42","direction":"in"}
```

Publish events with MQTT QoS 1 and retain disabled. The event ID combines a boot session ID and a sequence number so the consumer can discard duplicates before updating the count. Estimated occupancy can drift after a disconnection or a detection error.

## First test

Manually record 40 individual crossings (20 in each direction) and 10 attempts in which a person stops and turns back. Compare the received events with the manual record and report missed crossings, incorrect directions, duplicate counts, and false events. The initial target is to count at least 38 of the 40 crossings exactly once in the correct direction and emit no events for the 10 turnbacks.
