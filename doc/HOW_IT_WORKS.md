# How it works

What this fork changes in the official firmware 1.1.4, and why. Back to the [README](../README.md).

## The fixes

The earlier version of this fork (1.1.2-c1) fixed 11 bugs of the official 1.1.2. The official
1.1.3 and 1.1.4 fixed 7 of them in their own way (a frame buffer kept after a failed capture, the
response loop without a timeout, a double free of the photo copy, the last 2048 bytes of some
photos, the retry loop of the capture, the photo for the web page sent while it changes, the
token in the log). These 4 are still fixed here:

| Problem | Fix | File |
|---|---|---|
| A photo upload with the stream open sends the stream's copy of the photo. The upload read the stream state several times, and the stream could replace or free its copy while the upload was still sending it (a crash, or a wrong length) | The upload reads the stream state once, and the stream does not touch its copy until the upload ends. Still open, as in the official firmware: a stream started during an upload without stream gives the photo buffer back to the camera driver | `src/connect/connect.cpp`, `src/camera/camera.cpp` |
| After the photo, the upload sent `\r\n\r\n` (4 bytes) more than the `Content-Length` | Nothing is sent after the photo | `src/connect/connect.cpp` |
| `/stream.mjpg` did not ask for the login, every other page did | The stream asks for the login when it is enabled | `src/web/WebServer.cpp` |
| When Prusa Connect could not be reached, the Wi-Fi was disconnected and connected again, which also cut the local page and the stream | The Wi-Fi is reconnected only after Prusa Connect was unreachable for 10 Wi-Fi checks in a row (about 5 minutes): that can be a broken DNS or a stuck Wi-Fi state | `src/wifi/wifi_mngt.cpp` |

## Settings kept from 1.1.2-c1

The settings are stored in the emulated EEPROM, one field after the other. Up to the external
sensor fields, 1.1.2-c1 and 1.1.4 use the same addresses (Wi-Fi, token, fingerprint, image
settings, login, network). Two small ranges differ: 1.1.2-c1 kept the flash bytes (on/off, time)
and the external sensor bytes reserved and never wrote them. After the external sensor fields,
1.1.2-c1 stored the PrusaLink settings and 1.1.4 stores Wi-Fi Enterprise (on/off, identity, user,
password) and the upload interval as 2 bytes.

This fork adds one byte at the end, `EEPROM_ADDR_FORK_LAYOUT_START`, with the value
`FORK_LAYOUT_VERSION` (1). On a start without this byte (a camera updated from 1.1.2-c1, or from
the official 1.1.3/1.1.4):

- the flash (off, 200 ms) and the external sensor (off, °C) get their factory values: after a
  `merged.bin` flash their bytes are 0xFF, which 1.1.4 would read as flash on for 65 s, longer
  than the task watchdog;
- Wi-Fi Enterprise is set to off with empty fields, so PrusaLink bytes are never read as a
  Wi-Fi Enterprise network;
- the upload interval is taken from the old 1-byte field: 0 (the value 1.1.2-c1 used for 10 min)
  becomes 600 s, other values 10–255 s stay, anything else becomes the factory 30 s;
- the byte is written, so this happens only once.

A camera with fresh flash writes the byte together with the factory settings.
Code: `Configuration::MigrateOlderLayout()` in `src/system/cfg.cpp`.

## Thermal guard

The XIAO inside the heated chamber of a Core One can get very hot. The Wi-Fi task (every 28 s)
calls `System_CheckThermalState()` (`src/system/system.cpp`):

- `System_ReadMcuTemperature()` reads the internal sensor of the ESP32-S3, installed once with the
  range 20–100 °C (error below 2 °C). The Arduino function `temperatureRead()` uses the range
  -10–80 °C, below the limits, and the chip allows only one installation of the sensor, so it is
  no longer called.
- The reading goes into an average (`THERMAL_FILTER_FACTOR` 0.2), which is the temperature shown
  on the System page and sent to Prusa Connect.
- Two states with hysteresis, in `McuTemperature` (`src/system/var.h`):

  | State | On | Off | Effect |
  |---|---|---|---|
  | `StreamSlow` | 80 °C | 75 °C | The stream waits until 1 s has passed since the last frame (`CAMERA_STREAM_HOT_FRAME_INTERVAL`) before it takes the next one (`src/web/WebStream.cpp`) |
  | `ThermalThrottling` | 88 °C | 80 °C | The running stream ends, a new stream gets a 503 answer (`src/web/WebServer.cpp`), and the upload interval is at least 60 s (`PrusaConnect::CheckSendingIntervalExpired()`), also when Prusa Connect set a shorter one |

## OV3660 and OV5640 gain

The official `Camera::ApplyCameraCfg()` writes the same calls to every sensor:
`set_aec_value`, `set_agc_gain` and `set_gainceiling(0)`. On the OV3660 and OV5640 (same driver
code) that is wrong:

- a manual exposure or gain written while the automatic control is on makes the picture dark;
- `set_gainceiling` takes the raw gain limit (16 = 1x), not the `gainceiling_t` steps of the OV2640;
- the manual gain is the real gain, so 0 is black.

For these two sensors this fork writes the manual exposure only with the automatic exposure off,
the gain limit `OV3660_AGC_GAIN_CEILING` (64 = 4x) with the automatic gain on, and the manual gain
as `level + 1` (1x–31x) with it off. The OV3660 change comes from the fork of
[dawidkulpa](https://github.com/dawidkulpa/Prusa-Firmware-ESP32-Cam); the 4x limit was chosen after
a test on a real OV3660 (much less grain, photos half the size). Other sensors keep the official
calls.

## OV5640 autofocus

`Camera::InitAutofocus()` runs after every camera init (start and every reinit, because the sensor
loses the autofocus firmware). On an OV5640 it loads the firmware with the library
`libraries/ESP32_OV5640_AF` and starts continuous autofocus. The status text is behind a mutex,
because the web server reads it while the photo task can reinit the camera.
`Camera::GetCameraSensorStatus()` gives the Camera page the sensor name and, on the OV5640, the
focus state read from the sensor (only when the frame buffer semaphore is free within 100 ms).

## Core One factory settings

Only two factory values differ from the official ones: resolution **1024×768** (official 320×240,
too small to see the part) and JPEG quality **12** (official 10: smaller photos, faster uploads). Everything else is the official default.

## Updates from this fork

`OTA_UPDATE_API_URL` points to the latest release of this repository, so *Check for Updates* and
*Update from cloud* never offer the official firmware. The release must contain
`XIAO_ESP32S3.bin` (the name the XIAO build looks for, `OTA_UPDATE_FW_FILE`).
