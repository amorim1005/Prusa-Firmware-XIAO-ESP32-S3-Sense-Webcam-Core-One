# Prusa ESP32 Cam: XIAO ESP32-S3 Sense edition for the Prusa Core One

A monitoring camera for a **Prusa Core One**, built on a **Seeed Studio XIAO ESP32-S3 Sense**
(OV2640, OV3660 or OV5640 camera). It uploads photos to **Prusa Connect**, can be set up from
Prusa Connect, shows a live stream on your local network, and runs inside the printer for weeks.

This repository is a **fork** of the official firmware
[prusa3d/Prusa-Firmware-ESP32-Cam](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam) by
Miroslav Pivovarsky, **base version v1.1.4**. The original history is kept, and the changes of
this fork are small commits on top of it, so the next official versions are easy to bring in.

Firmware version: **1.1.4-c2** (see the [version history](#version-history)).
The compiled firmware is in the [latest release](https://github.com/amorim1005/Prusa-Firmware-XIAO-ESP32-S3-Sense-Webcam-Core-One/releases/latest).

> **Not tested on a real camera yet.** The earlier version of this fork (1.1.2-c1) was tested on a
> XIAO ESP32-S3 Sense with the OV3660 during a 2-hour print on a Core One. Versions 1.1.4-c1 and
> 1.1.4-c2 are built on the new official 1.1.4 and still wait for their first test. Read the
> [known limitations](#known-limitations).

**What this fork adds to the official 1.1.4:**

- **Thermal guard**: the stream slows down and then stops, and the uploads slow down, when the
  chip gets too hot inside the printer;
- **OV3660 and OV5640**: automatic gain limited to 4x (much less grain in a dark chamber), manual
  exposure and gain fixed for these sensors;
- **OV5640 continuous autofocus**, and the detected sensor shown on the Camera page;
- **PrusaLink** (optional): one photo every 10 minutes while the printer is idle, the normal
  interval while it prints, and a photo right away when a print starts or ends;
- resolutions **2048×1536** (OV3660, OV5640) and **2592×1944** (OV5640);
- a **pause after Prusa Connect errors** (1, 2, 5, then 10 minutes) instead of retrying every
  interval;
- **protection against other web sites**: settings change only from the camera's own page, and
  passwords and the token are not sent in the URL;
- 4 fixes: the photo upload and the stream no longer use the same copy of the photo at the same time, no extra bytes after the
  photo, the stream asks for the login, the Wi-Fi stays connected while Prusa Connect is down;
- factory settings for the Core One (1024×768, quality 12), the XIAO selected, updates from
  the releases of this fork;
- settings kept when you update from the earlier fork version 1.1.2-c1;
- a reproducible build: exact libraries in `libraries/`, a build script, compiled binaries.

**What comes from the official 1.1.4** (not changed here): the link to Prusa Connect, which can
change the resolution, quality, rotation, upload interval, camera name and log level, and restart
the camera; Wi-Fi with hidden networks and Wi-Fi Enterprise; the sensor detection and the list of
resolutions for each sensor; the web interface; the firmware update from file or from the cloud.

---

## Contents

- [Quick start](#quick-start)
- [The board: XIAO ESP32-S3 Sense](#board)
- [How to flash the firmware](#flash)
- [First setup](#first-setup)
- [PrusaLink: fewer photos while the printer is idle](#prusalink)
- [Thermal guard and mounting in the Core One](#thermal-guard)
- [Camera sensors and focus](#camera-sensors)
- [Home Assistant](#home-assistant)
- [Firmware update](#firmware-update)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Version history](#version-history)

More documentation:
- [How it works](doc/HOW_IT_WORKS.md): what each change does and why
- [Development](doc/DEVELOPMENT.md): how to compile, the changed files, bringing in a new official version
- The official [README of version 1.1.4](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam/blob/v1.1.4/README.md):
  service AP, status LED, factory reset, serial console, web API, debug logs

---

<a name="quick-start"></a>
## Quick start

1. Download `ESP32_PrusaConnectCam.ino.merged.bin` from the [latest release](https://github.com/amorim1005/Prusa-Firmware-XIAO-ESP32-S3-Sense-Webcam-Core-One/releases/latest) and flash it
   at address 0x0 from the browser, Chrome or Edge ([how to flash](#flash)).
2. Connect to the Wi-Fi network `ESP32_camera_...` (password `12345678`), open
   <http://192.168.0.1> and set up your Wi-Fi.
3. Create the camera in Prusa Connect and paste its token on the **Camera** page
   **within 15 minutes** ([first setup](#first-setup)).

Already on version 1.1.2-c1 of this fork? Install `XIAO_ESP32S3.bin` from the System page instead:
your settings stay ([firmware update](#firmware-update)).

---

<a name="board"></a>
## The board: XIAO ESP32-S3 Sense

The camera is two small boards joined by a board-to-board connector: the **XIAO ESP32-S3**
(processor, 8 MB flash, 8 MB PSRAM, USB-C, Wi-Fi antenna connector, **R** reset and **B** boot
buttons, orange status LED) and the **Sense** expansion board (camera connector and micro SD card
slot). If the camera or the SD card is not detected, the two boards are usually not pressed
together well at the connector.

<img src="doc/XIAO_ESP32S3/boards.jpg" width=35%> <img src="doc/XIAO_ESP32S3/desription.png" width=50%>

**Camera module.** The standard module sees about 66°. In the Core One the camera is close to the
bed, so a **wide-angle module (120° or 160°)** with the same connector shows the whole bed.

| Pin | Use |
|---|---|
| GPIO2 (D1) | Factory reset: connect to GND during the start |
| GPIO21 (orange LED) | Status LED |
| GPIO7, GPIO8, GPIO9 (D8, D9, D10) | Micro SD card |

Power: 5 V over USB-C, from a supply rated for 2 A. More pictures, pinout and schematics:
[board documentation](doc/XIAO_ESP32S3/README.md).

---

<a name="flash"></a>
## How to flash the firmware

The easiest way needs only a **browser**: nothing to install and nothing to compile.

1. **Download** `ESP32_PrusaConnectCam.ino.merged.bin` from the
   **[latest release](https://github.com/amorim1005/Prusa-Firmware-XIAO-ESP32-S3-Sense-Webcam-Core-One/releases/latest)**
   (the release also has a `SHA256SUMS.txt` to check the download).
2. **Connect** the XIAO to the computer with a USB-C **data** cable (some cables only charge).
   **No port appears?** Try another cable, or hold the **B** (boot) button, plug in the cable and
   release the button.
3. Open <https://espressif.github.io/esptool-js/> in **Chrome or Edge** (Firefox and Safari cannot
   access USB ports).
4. Leave **WebUSB (CH340)** off, **Baudrate** 921600, press **Connect** and choose the XIAO's port.
5. In the file table, change **Flash Address** from `0x1000` to **`0x0`** (with `0x1000` the camera
   does not start) and choose the `merged.bin` file.
6. Press **Program** and wait for 100 %. The camera restarts by itself (if not, press **R**).

The `merged.bin` file writes the whole flash, so the settings go back to the factory settings.
Later updates are easier: see [firmware update](#firmware-update).

<details>
<summary>With esptool, and the files of a release</summary>

```bash
esptool.py --chip esp32s3 -p /dev/ttyACM0 -b 921600 --before default_reset --after hard_reset \
  write_flash --flash_mode qio --flash_size 8MB --flash_freq 80m \
  0x0 ESP32_PrusaConnectCam.ino.bootloader.bin \
  0x8000 ESP32_PrusaConnectCam.ino.partitions.bin \
  0x10000 ESP32_PrusaConnectCam.ino.bin
```
Add `--erase-all` after `write_flash` to start from the factory settings.

| File | Address | Use |
|---|---|---|
| `ESP32_PrusaConnectCam.ino.merged.bin` | 0x0 | USB, everything in one file |
| `ESP32_PrusaConnectCam.ino.bootloader.bin` | 0x0 | USB |
| `ESP32_PrusaConnectCam.ino.partitions.bin` | 0x8000 | USB |
| `ESP32_PrusaConnectCam.ino.bin` | 0x10000 | USB |
| `XIAO_ESP32S3.bin` | – | Update from file on the System page (the same as `.ino.bin`) |

</details>

---

<a name="first-setup"></a>
## First setup

> **Follow this order:** first the camera's Wi-Fi, and only then create the camera in Prusa
> Connect, so you do not miss the token's 15-minute window.

1. After flashing, the camera creates the Wi-Fi network **`ESP32_camera_` followed by numbers**,
   password **`12345678`**. Your computer may complain about "No Internet": that is normal.
2. Connect to it and open <http://192.168.0.1> (or `http://prusa-esp32cam.local`).
3. **Wi-Fi** page: choose your network, enter the password, press **Save & Connect**.
4. In **Prusa Connect** (<https://connect.prusa3d.com>): open your Core One, **Camera → Add new
   other camera**, and copy the **token**.
5. **Within 15 minutes**, paste the token on the camera's **Camera** page and press **Save**.
6. The first photo appears in Prusa Connect within a few seconds. From now on you can also change
   the resolution, quality, upload interval and camera name from Prusa Connect.
7. **Recommended:** **Authentication** page, enable the login with your own password (default
   `admin` / `admin`). It protects the stream too.
8. **Optional, PrusaLink:** on the **Camera** page enter the printer IP, the PrusaLink user
   (`maker`) and password (on the printer: *Settings → Network → PrusaLink*), press **Save**, then
   switch **PrusaLink** on. See [PrusaLink](#prusalink).

**Remove the protective film from the lens.** New camera modules have a transparent film on the
lens, which makes the image blurry.

<img src="doc/cam_prot_film.jpg" width=40% height=40%>

---

<a name="prusalink"></a>
## PrusaLink: fewer photos while the printer is idle

Prusa Connect asks for a photo every few seconds even when the printer does nothing. With
**PrusaLink** switched on, the camera reads the printer state on your local network every 10 s
(`GET /api/v1/status`, digest login) and chooses the upload interval:

| Printer state | Upload interval |
|---|---|
| Printing, paused, attention, busy | the normal interval (yours, or the one Prusa Connect sets) |
| Idle or finished | one photo every **10 minutes** (or your interval, if it is longer) |
| A print starts or ends | **one photo right away** |
| Printer off or not reachable, PrusaLink off | the normal interval |

The **Printer state** row on the Camera page shows the last answer. The password is never sent
back to the web page; leave the field empty to keep the saved one.

---

<a name="thermal-guard"></a>
## Thermal guard and mounting in the Core One

The XIAO ESP32-S3 is tiny and gets hot. Inside the enclosed Core One, with a heated chamber, Wi-Fi
and the stream running, the chip can overheat: noisy images, unstable Wi-Fi, restarts or damage.

The camera reads the chip's internal temperature about every 30 s (an average of the readings,
so one noisy reading does not switch anything) and:

| Chip temperature | What happens |
|---|---|
| below 80 °C | Normal |
| **≥ 80 °C** | The stream slows down to **1 frame per second** (normal again at 75 °C) |
| **≥ 88 °C** | The **stream is stopped** (a new stream gets the answer "too hot"), and photos to Prusa Connect are sent **at most once a minute** (normal again at 80 °C) |

The **System** page shows the temperature, with "hot" or "TOO HOT" while a level is active.
This is the chip's internal temperature, much higher than the air around it. The firmware reads
the sensor in its 20–100 °C range (the usual Arduino function stops at 80 °C). The limits are in
`mcu_cfg.h` (`THERMAL_...`).

**Mounting:**
- If possible, mount the camera **outside the heated chamber** (through the door or the glass), or
  where the air moves.
- Stick a **small aluminium heatsink** on the back of the XIAO.
- The Core One's steel frame blocks Wi-Fi: place the **external antenna outside** the frame.

---

<a name="camera-sensors"></a>
## Camera sensors and focus

Seeed has shipped the XIAO ESP32-S3 Sense with three sensors: the OV2640 (discontinued), the
OV3660, and now the OV5640 with autofocus. All three use the same connector and pins, and the
firmware detects the sensor by itself: the **Camera** page shows it, and the resolution list has
only the sizes your sensor supports, up to its maximum resolution. The biggest sizes make big
photos: the upload takes longer and the live stream is slow.

| Sensor | Max. resolution | Focus |
|---|---|---|
| OV2640 | 1600×1200 | Fixed lens |
| OV3660 | 2048×1536 | Fixed lens |
| OV5640 | 2592×1944 | **Continuous autofocus** |

**OV3660 and OV5640 brightness and grain.** The official settings were written for the OV2640.
On these two sensors this fork limits the automatic gain to **4x** (without the limit the picture
is very grainy in a dark chamber), and writes the manual exposure and gain only when the automatic
control is off (otherwise the picture gets dark). If you raised **Brightness** to compensate on an
older version, set it back to the middle.

**OV5640 autofocus.** After every camera start the firmware loads the OmniVision autofocus firmware
into the OV5640 and starts **continuous autofocus**. The Camera page shows *continuous autofocus*
with the state (focused, focusing, idle). It uses the library
[OV5640 Auto Focus for ESP32 Camera](https://github.com/0015/ESP32-OV5640-AF) 0.1.1 (MIT). The
ESP32 core 4.0.0 has an autofocus interface, but without the OV5640 autofocus firmware, so the
library is still needed.

**Manual focus (OV2640, OV3660).** These lenses are usually focused well. They can be turned by
hand with a [focus wrench](https://www.printables.com/cs/model/877739-esp32-cam-ov2640-focus-adjustment-wrench),
a few degrees at a time. **Manual focusing can damage the camera module.**

---

<a name="home-assistant"></a>
## Home Assistant

The camera works in Home Assistant as an **MJPEG IP Camera**:

1. In the router, give the camera a **fixed IP address** (DHCP reservation).
2. Home Assistant: **Settings → Devices & services → Add integration → MJPEG IP Camera**.
3. Fill in (replace `IP` with the camera address):

   | Field | Value |
   |---|---|
   | MJPEG URL | `http://IP/stream.mjpg` |
   | Still image URL | `http://IP/saved-photo.jpg` |
   | Username / Password | the camera login, if you enabled it (the stream now asks for it) |
   | Verify SSL certificate | off |

The still image does not heat the camera; the live stream does, see the
[thermal guard](#thermal-guard).

---

<a name="firmware-update"></a>
## Firmware update

**From file** (System page): choose `XIAO_ESP32S3.bin` from the
[latest release](https://github.com/amorim1005/Prusa-Firmware-XIAO-ESP32-S3-Sense-Webcam-Core-One/releases/latest)
and install it over Wi-Fi. The settings stay.

**From the cloud** (System page): *Check for Updates* shows the newest release **of this fork**
(not the official Prusa releases, which would replace this firmware), and *Update from cloud*
installs it.

**From version 1.1.2-c1 of this fork:** update from file with `XIAO_ESP32S3.bin`. Your Wi-Fi,
token, image and PrusaLink settings stay. Version 1.1.2-c1 kept PrusaLink settings in the place where 1.1.4
keeps Wi-Fi Enterprise, so on the first start they are moved, Wi-Fi Enterprise is switched off
and the upload interval is taken over (10 min stays 10 min). The health section and the Camera
Service link of 1.1.2-c1 are gone: Prusa Connect now controls the camera itself.

**From version 1.1.4-c1:** all settings stay; PrusaLink starts switched off.

**From the official Prusa firmware 1.1.3 or 1.1.4:** the same; if you used Wi-Fi Enterprise,
enter it again.

---

<a name="troubleshooting"></a>
## Troubleshooting

| Symptom | What to do |
|---|---|
| Prusa Connect status **400 / 403** | Create a new camera in Prusa Connect and paste the new token within 15 minutes |
| Prusa Connect status **404** | The printer is off: Prusa Connect accepts photos only while it is on |
| The stream answers "too hot" | See the [thermal guard](#thermal-guard) |
| The upload waits several minutes after an error | Normal: after Prusa Connect errors (no connection, 429, 5xx) the camera waits 1, 2, 5, then 10 minutes. *Send snapshot* sends right away |
| "Forbidden: changes are accepted only from the camera page" | A script or another site tried to change a setting. Scripts must send the header `X-Requested-With: XMLHttpRequest`; `/light` and `/flash` work without it |
| Camera or SD card not detected | Press the camera board and the processor board together |
| Purple or noisy image, unstable Wi-Fi | Too hot: see the [thermal guard](#thermal-guard) |
| `admin` / `admin` does not work after the first flash | Factory reset: GPIO2 to GND during the start, wait for the LED to blink |

More in the official [troubleshooting](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam/blob/v1.1.4/README.md#troubleshooting).

---

<a name="known-limitations"></a>
## Known limitations

- **Version 1.1.4-c2 is not tested on a real camera yet.** The OV2640 and the OV5640 autofocus
  were never tested on a real board.
- The thermal limits (80 / 88 °C) are an estimate for the chip's internal temperature.
- Only for the XIAO ESP32-S3 Sense. For other boards use the
  [original project](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam).

---

<a name="version-history"></a>
## Version history

Newest first.

**1.1.4-c2** (2026-12): the best of 1.1.2-c1 back on top of 1.1.4-c1.
- PrusaLink: 10 min between photos while the printer is idle, a photo when a print starts or ends
- Resolutions 2048×1536 and 2592×1944 for the sensors that support them
- Pause after Prusa Connect errors: 1, 2, 5, then 10 minutes
- Settings change only from the camera page; passwords and the token sent by POST
- PrusaLink settings of 1.1.2-c1 kept by the update

**1.1.4-c1** (2026-12): the fork rebuilt on the official 1.1.4.
- Everything from the official 1.1.3 and 1.1.4, including the link to Prusa Connect that changes
  the camera settings from Prusa Connect, and the ESP32 core 4.0.0
- Kept from 1.1.2-c1: thermal guard, OV3660/OV5640 gain, OV5640 autofocus, Core One factory
  settings, 4 fixes still missing in the official firmware (the other 7 are fixed there now)
- Dropped from 1.1.2-c1: Prusa Camera Service link, PrusaLink, health checks, separate stream task
- Settings kept when updating from 1.1.2-c1

**1.1.2-c1** (2026-11-16): first release, based on the official 1.1.2. Its code is kept in the
releases of this repository.

---

## License and credits

Original firmware by **Miroslav Pivovarsky** for Prusa Research,
[prusa3d/Prusa-Firmware-ESP32-Cam](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam). See
[LICENSE](LICENSE). The libraries in `libraries/` keep their own licenses (list in
[Development](doc/DEVELOPMENT.md#compile)).
