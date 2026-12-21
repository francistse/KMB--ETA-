# KMB ETA Display

A desk display for [ESP32-2432S028R](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display) (Cheap Yellow Display / CYD) that shows Hong Kong Observatory weather on the left and up to four [KMB](https://www.kmb.hk/) bus arrival times on the right.

中文說明見 [README.zh-Hant.md](README.zh-Hant.md)。

## Features

- Live temperature, daily high / low, and day / night weather background
- Up to 4 KMB routes with ETA in minutes
- First-run Wi‑Fi setup portal (`ESP32 Wifi`)
- Browser config page for routes, weather station, and screen brightness
- Optional 3D-printed case: `kmb-eta 2.8_ box.stl`

## What you need

| Item | Notes |
| --- | --- |
| ESP32-2432S028R (2.8" CYD) | ILI9341 panel, microSD slot |
| microSD card | FAT32, 4 GB or larger is fine |
| USB cable | Data cable for flashing |
| Wi‑Fi | 2.4 GHz only (ESP32 has no 5 GHz) |
| PlatformIO | CLI (`pio`) or PlatformIO IDE |

## Project layout

```text
KMB--ETA-/
├── platformio.ini          # CYD board + TFT_eSPI pin map
├── Arduino                 # Original sketch (kept for reference)
├── src/main.cpp            # Firmware built by PlatformIO
├── *.bmp                   # Screen graphics (copy to SD)
├── test_*.vlw              # Smooth fonts (copy to SD)
└── kmb-eta 2.8_ box.stl    # Optional enclosure
```

## Prepare the SD card

The firmware reads all images and fonts from the SD card root. Format the card as **FAT32**, then copy these files to the **root** (not inside a folder):

| File | Purpose |
| --- | --- |
| `kmb.bmp` | Full-screen splash / base layout (320×240) |
| `day.bmp` | Daytime left panel (166×240) |
| `night.bmp` | Night left panel |
| `cloud.bmp` | Cloudy day left panel |
| `night_cloud.bmp` | Cloudy night left panel |
| `test_3.vlw`, `test_8.vlw`, `test_12.vlw`, `test_16.vlw`, `test_26.vlw`, `test_32.vlw`, `test_45.vlw` | Fonts used by the UI |
| Other `test_*.vlw` | Extra sizes included in the repo; safe to copy all |

Insert the card into the CYD **before** powering it. If the SD fails to mount, the screen turns red and the serial log prints `SD Fail`.

## Build and flash

1. Install [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation.html).
2. Connect the CYD over USB.
3. If your serial port is not `/dev/cu.usbserial-2110`, edit `upload_port` / `monitor_port` in `platformio.ini` (on Windows use `COM…`, on Linux often `/dev/ttyUSB0`).
4. From the project root:

```bash
pio run -e cyd -t upload
```

Optional full erase (clears Wi‑Fi and saved routes):

```bash
pio run -e cyd -t erase
pio run -e cyd -t upload
```

Serial monitor:

```bash
pio device monitor -b 115200
```

## First-time Wi‑Fi setup

1. Power the board with the prepared SD card inserted.
2. The screen should go white, then show the KMB splash.
3. On your phone or computer, join the open hotspot **`ESP32 Wifi`**.
4. Open the captive portal (or go to `http://192.168.4.1`).
5. Choose your 2.4 GHz home Wi‑Fi and enter the password.
6. After it connects, the display starts updating weather and bus times.

To forget Wi‑Fi later, open the config page and tap **重設 WiFi** (Reset Wi‑Fi), or erase flash as above.

## Day-to-day use

### Open the config page

With the CYD already on your network:

- Preferred: [http://KMB-ETA.local](http://KMB-ETA.local)
- Or use the board’s IP from your router / serial log

### Configure weather location

1. Open the config page.
2. Under **天氣觀測地區**, pick an HKO station (default: 黃大仙).
3. Save with **儲存並更新**.

### Add bus routes (up to 4)

1. Enter a route number, e.g. `243M`.
2. Choose direction: outbound / inbound.
3. Choose service type if needed (regular `1` or special `2`).
4. Wait for the stop list to load, then pick your stop.
5. Tap **＋ 新增至清單**.
6. Repeat for more routes.
7. Tap **儲存並更新** — the board restarts and shows the new list.

### Brightness

Use the brightness slider on the config page. Values range from about `10` to `255`. The setting is stored in flash.

### Screen layout

| Area | Content |
| --- | --- |
| Left | Time, date, current temp, daily max / min, weather background |
| Right | Up to four bus rows: route, destination, ETA minutes |

ETA `0` / `-` means the bus is due; `!` means no ETA available.

Updates run about every 5 seconds while Wi‑Fi is connected.

## Optional case

Print `kmb-eta 2.8_ box.stl` for a simple desk enclosure sized for the 2.8" CYD.

## Common failures and mistakes

These are the problems that usually stop a first flash or first boot.

### Board LED is on, but flashing cannot find the ESP32

A lit screen only means the board has power. Flashing needs a **data** USB cable plugged into the computer. A charge-only cable, a wall charger, or a loose hub connection will not create a serial port.

On macOS the CYD usually appears as `/dev/cu.usbserial-2110`. If `pio device list` shows no USB serial device, reseat the cable, try another cable or port, then update `upload_port` / `monitor_port` in `platformio.ini` if the name is different.

### SD card prepared, but still sitting in the computer reader

The firmware reads images and fonts from the card **in the CYD**, not from the Mac. After copying the files, eject the card, insert it into the CYD, then power the board. Inserting the card after boot does not help: the sketch checks the SD only once at startup and then stops.

### Red screen and serial log `SD Fail`

The card did not mount. Common causes:

- Card not inserted, or inserted after power-on
- Card not formatted as FAT32
- `kmb.bmp`, the weather backgrounds, or the `test_*.vlw` fonts copied into a folder instead of the card root
- Card still in the USB reader

The serial log lists every file it can see on the root. If `kmb.bmp` is missing from that list, the splash cannot draw even if the card mounted.

### White becomes black, and red looks wrong

Some newer CYD panels, including many dual-USB / USB-C boards, boot with inverted colours. The current firmware sets `TFT_INVERSION_ON` in `platformio.ini` for that case. If an older single-USB CYD then looks inverted, change that flag to `TFT_INVERSION_OFF` and flash again.

If the picture is mirrored, shifted, or garbled rather than colour-inverted, the board is probably not the 2.8" ILI9341 CYD pinout used here.

### Splash appears, then the board seems stuck

That is usually first-run Wi‑Fi setup, not a crash. Join the open hotspot **`ESP32 Wifi`**, open `http://192.168.4.1`, and save a **2.4 GHz** network. The ESP32 cannot join 5 GHz Wi‑Fi.

A full `erase` also clears saved Wi‑Fi and routes, so the setup hotspot comes back after an erase.

### Screen stays dark or blank

Confirm the SD files, flash the current firmware, and check the serial log. The backlight is GPIO 21 and is on when driven high. The firmware must keep using `analogWrite(21, …)` for brightness; a later `digitalWrite` does not take the pin back.

### Other checks

| Symptom | What to try |
| --- | --- |
| No weather / bus data | Check internet access; confirm HKO / KMB APIs reachable |
| `KMB-ETA.local` not found | Use the IP address instead; some phones need `.local` / mDNS support |
| Flash port not found | Confirm a data cable and USB serial device, then update `upload_port` |

## Data sources

- Weather: [Hong Kong Observatory Open Data](https://data.weather.gov.hk/)
- Bus ETA: [KMB / LWB ETA API](https://data.etabus.gov.hk/)

This project is unofficial and not affiliated with KMB or HKO.

## License / credit

Firmware based on the original Arduino sketch in this repository. Build configuration targets the community CYD (ESP32-2432S028R) pin map.
