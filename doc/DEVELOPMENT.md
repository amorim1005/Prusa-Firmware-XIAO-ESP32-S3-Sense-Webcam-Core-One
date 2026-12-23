# Development

How to build the firmware and bring in new official versions. For flashing, setup and use, see
the [README](../README.md).

<a name="compile"></a>
## How to compile

The firmware compiles with the **ESP32 core 4.0.0** (arduino-esp32, ESP-IDF 6.1.1) and the exact
libraries in this repository's `libraries/` folder:

| Library | Version | License |
|---|---|---|
| ArduinoJson | 7.4.3 | MIT |
| ArduinoUniqueID | 1.3.0 | MIT |
| Async TCP (ESP32Async) | 3.6.1 | LGPL-3.0 |
| ESP Async WebServer (ESP32Async) | 3.12.1 | LGPL-3.0 |
| WebSockets (Links2004) | 2.7.2 | LGPL-2.1 |
| DHTNEW | 0.5.5 | MIT |
| OV5640 Auto Focus for ESP32 Camera | 0.1.1 | MIT |

> Use **these versions**: they are the ones of the official 1.1.4, plus the OV5640 autofocus.

The XIAO ESP32-S3 Sense is already selected in `ESP32_PrusaConnectCam/mcu_cfg.h`
(`CAMERA_MODEL_XIAO_ESP32_S3_CAM true`); its pins are in
`ESP32_PrusaConnectCam/src/boards/module_XIAO_ESP32-S3-cam.h`.

### Option A: Arduino IDE 2

1. Install [Arduino IDE 2](https://www.arduino.cc/en/software).
2. **File → Preferences → Additional boards manager URLs**, add:
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. **Tools → Board → Boards Manager**: search for **esp32 by Espressif Systems** and install
   **version 4.0.0**.
4. Copy **the 7 folders** inside `libraries/` to the Arduino libraries folder (remove other
   versions of the same libraries first):
   - Windows: `Documents\Arduino\libraries\`
   - Linux: `~/Arduino/libraries/`
   - macOS: `~/Documents/Arduino/libraries/`
5. Open `ESP32_PrusaConnectCam/ESP32_PrusaConnectCam.ino`.
6. In **Tools**, choose:

   | Option | Value |
   |---|---|
   | Board | **XIAO_ESP32S3** |
   | CPU Frequency | 160MHz (WiFi) |
   | Core Debug Level | None |
   | Erase All Flash Before Sketch Upload | **Enabled only the first time**, then Disabled |
   | Events Run On | Core 1 |
   | Flash Mode | QIO 80MHz |
   | Flash Size | 8MB |
   | Arduino Runs On | Core 1 |
   | Partition Scheme | **Default with spiffs (3MB APP/1.5MB SPIFFS)** |
   | PSRAM | **OPI PSRAM** |
   | USB Mode | Hardware CDC and JTAG |

7. Connect the XIAO over USB-C, choose the port in **Tools → Port**, and press **Upload**.

> With "Erase All Flash" enabled, every upload **erases the configuration** (Wi-Fi, token).

### Option B: arduino-cli (Linux, macOS, Windows)

1. Install [arduino-cli](https://arduino.github.io/arduino-cli/latest/installation/).
2. Once:
   ```bash
   arduino-cli config init
   arduino-cli config add board_manager.additional_urls https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   arduino-cli core update-index
   arduino-cli core install esp32:esp32@4.0.0
   ```
   No need to install libraries: the build uses the ones in `libraries/`.
3. Compile:
   - **Linux / macOS:** `./build_xiao.sh` (output in `build/xiao-esp32-s3/`)
   - **Windows (PowerShell):**
     ```powershell
     arduino-cli compile -b "esp32:esp32:XIAO_ESP32S3:USBMode=hwcdc,CDCOnBoot=default,MSCOnBoot=default,DFUOnBoot=default,UploadMode=default,CPUFreq=160,FlashMode=qio,FlashSize=8M,PartitionScheme=default_8MB,DebugLevel=none,PSRAM=opi,LoopCore=1,EventsCore=1,EraseFlash=none,JTAGAdapter=default" --libraries libraries --output-dir build/xiao-esp32-s3 ESP32_PrusaConnectCam
     ```
   If other versions of the same libraries are installed in your Arduino libraries folder,
   arduino-cli may pick them: remove them, or use a config file with an empty `user` folder.

### If you change the web page

The web files are in `webpage/`. After a change, regenerate `WebPage.h`:
```bash
bash webpage/webpage_h_generator.sh
```

### Line endings

Most files of the official project use Windows line endings (CRLF). Keep them: an editor that
saves a whole file with LF makes the whole file look changed, and the next official version is hard
to merge. `git diff --stat v1.1.4` should show only the lines you changed.

### New version

1. Change `SW_VERSION` in `mcu_cfg.h` (`1.1.4-c2`, ...).
2. Add an entry at the top of the [version history](../README.md#version-history).
3. Build, commit and push.
4. Publish a GitHub release `v1.1.4-cN` with `XIAO_ESP32S3.bin` (needed by *Update from cloud*),
   the four `ESP32_PrusaConnectCam.ino.*.bin` files and their `SHA256SUMS.txt`. The binaries are
   not kept in git.

---

<a name="changed-files"></a>
## Changed files

Everything else is the official v1.1.4 as it is.

| File | Change |
|---|---|
| `ESP32_PrusaConnectCam/mcu_cfg.h` | XIAO selected, `SW_VERSION`, OTA from this fork, Core One factory resolution and quality, `OV3660_AGC_GAIN_CEILING`, `THERMAL_*`, `BACKEND_UNAVAILABLE_WIFI_RECONNECT`, `BACKEND_BACKOFF_INTERVALS`, `PRUSALINK_*`, `WEB_WRITE_HEADER_*`, settings layout byte and PrusaLink fields |
| `src/system/cfg.cpp`, `cfg.h` | Settings kept from 1.1.2-c1 (`MigrateOlderLayout`, `MigratePrusaLinkC112`) and 1.1.4-c1, PrusaLink settings |
| `src/system/system.cpp`, `system.h`, `var.cpp`, `var.h` | Thermal guard: temperature in the 20–100 °C range, average, two states; PrusaLink loop and backoff update in the photo task |
| `src/connect/connect.cpp` | Photo copy checked again before the upload, no bytes after the photo, upload interval (thermal guard, PrusaLink idle, backoff after errors) |
| `src/web/WebServer.cpp` | Login for the stream, stream refused while too hot, temperature text, sensor and autofocus in the JSON, `/set_prusalink`, CSRF header check, POST for the forms |
| `src/web/WebStream.cpp` | Thermal guard in the stream |
| `src/wifi/wifi_mngt.cpp`, `wifi_mngt.h` | Wi-Fi reconnect only after a long Prusa Connect outage |
| `src/camera/camera.cpp`, `camera.h` | OV3660/OV5640 gain, OV5640 autofocus, sensor status, resolutions 2048×1536 and 2592×1944 |
| `webpage/page_config.html`, `webpage/scripts.js`, `src/web/WebPage.h` | *Camera sensor* row, PrusaLink section, two resolutions, CSRF header and POST |
| `src/prusalink/` | **New**: PrusaLink reader (from 1.1.2-c1) |
| `src/socketio/sio_control.cpp`, `sio_control.h`, `src/serial/serial_cfg.cpp` | The two new resolutions |
| `ESP32_PrusaConnectCam.ino` | Load the PrusaLink settings |
| `libraries/` | **New**: the exact libraries |
| `build_xiao.sh` | **New**: build script |
| `README.md`, `doc/HOW_IT_WORKS.md`, `doc/DEVELOPMENT.md` | Documentation of this fork |

To see every change against the official version:
```bash
git diff v1.1.4 -- ESP32_PrusaConnectCam webpage
```

<a name="upstream"></a>
## Bringing in a new official version

The Prusa project is the `upstream` remote:

```bash
git remote add upstream https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam.git   # if it does not exist yet
git fetch upstream --tags
git merge v1.1.5          # the new official tag
```

Conflicts can only be in the files above. Keep the official code and put the fork's change back
on top of it; check first whether the official version now fixes the same thing, then drop the
fork's change. Update the libraries in `libraries/` to the versions of the new official
`fw_build.sh`, build, and test on a real camera before a release.
