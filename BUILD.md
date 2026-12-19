# Building the firmware

The firmware is a standard Zephyr C application in `firmware/`. It can be built from any compatible West workspace (T1, T2 or T3) using Zephyr 4.5.1 and the ESP32-S3 Xtensa toolchain from Zephyr SDK 1.0.1.

## Prerequisites

- Python 3.12 or newer, West, CMake 3.28 or newer, Ninja, gperf and Devicetree Compiler.
- Zephyr SDK 1.0.1 with the `xtensa-espressif_esp32s3_zephyr-elf` toolchain.
- Zephyr and its Espressif HAL modules. The optional `west.yml` manifest pins the dependencies for a T2 workspace.

Activate the Python environment used by your workspace. On the current development machine:

```bash
source ~/.venvs/zephyr-4.5/bin/activate
```

From your West workspace, refresh the dependencies using its manifest and fetch the ESP32-S3 binary blobs if needed:

```bash
west update --narrow --fetch-opt=--depth=1
west blobs fetch -l '^lib/esp32s3/' hal_espressif
```

## Build

From the repository root in the active T2 workspace:

```bash
west build -b esp32s3_devkitc/esp32s3/procpu -d build firmware
```

For an external application in another West workspace, run the equivalent command from that workspace and substitute the absolute path to the repository:

```bash
APP_DIR=/path/to/esp32-door-counter
west build -b esp32s3_devkitc/esp32s3/procpu -d "$APP_DIR/build" "$APP_DIR/firmware"
```

The generic ESP32-S3 DevKitC board is used for compilation checks until a Freenove ESP32-S3 CAM board configuration is available. The build produces `build/zephyr/zephyr.elf` and `build/zephyr/zephyr.bin`. The firmware prints `Hello World!` once on startup.

To rebuild from scratch, add `-p always` to the build command.
