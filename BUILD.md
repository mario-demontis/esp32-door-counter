# Building the firmware

The firmware is a standard Zephyr C application in `firmware/`. It can be built from any compatible West workspace (T1, T2 or T3) using Zephyr 4.5.1. Supported targets are ESP32-S3 and the 64-bit native simulator.

## Prerequisites

- Python 3.12 or newer, West, CMake 3.28 or newer, Ninja, gperf and Devicetree Compiler.
- Zephyr SDK 1.0.1 with the `xtensa-espressif_esp32s3_zephyr-elf` toolchain for ESP32-S3, or the Linux host GCC toolchain for `native_sim/native/64`.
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

## Build for ESP32-S3

From the repository root in the active T2 workspace:

```bash
west build -b esp32s3_devkitc/esp32s3/procpu -d build/esp32s3 firmware
```

For an external application in another West workspace, run the equivalent command from that workspace and substitute the absolute path to the repository:

```bash
APP_DIR=/path/to/esp32-door-counter
west build -b esp32s3_devkitc/esp32s3/procpu -d "$APP_DIR/build/esp32s3" "$APP_DIR/firmware"
```

The generic ESP32-S3 DevKitC board is used for compilation checks until a Freenove ESP32-S3 CAM board configuration is available. The build produces `build/esp32s3/zephyr/zephyr.elf` and `build/esp32s3/zephyr/zephyr.bin`. The firmware prints `Hello World!` once on startup.

## Build and run the native simulator

Use the 64-bit target on Linux (including ARM64), with the host compiler. No ESP32-S3 hardware is needed.

```bash
west build -b native_sim/native/64 -d build/native_sim firmware
west build -d build/native_sim -t run
```

The simulator prints `Hello World!` on the terminal. Press Ctrl+C to stop it, or run the executable with a fixed simulation duration:

```bash
build/native_sim/zephyr/zephyr.exe -stop_at=0.1
```

For an external application, pass the absolute source and build paths as in the ESP32-S3 example.

Separate build directories allow switching between boards without reconfiguring an existing build.

To rebuild from scratch, add `-p always` to the build command.
