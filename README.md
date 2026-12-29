# 💀 CyberSkull GPS

**A GPS and clock firmware for the M5Stack Cardputer ADV, hosted by an animated 3D skull made of 0s and 1s.**

<img width="200" height="128" alt="cardputer 1" src="https://github.com/user-attachments/assets/27fc361e-60c5-4d57-9ce5-9698928bdd39" />

<img width="400" height="254" alt="cardputer 2" src="https://github.com/user-attachments/assets/352e1f55-b4c9-4734-8f22-48842d73740a" />


*by MOY*

## Features

- **Living skull:** real-time 3D rendering, moods, jaw and eye expressions, eye flames, and idle activities (laptop, music, sleep)
- **GPS info:** latitude, longitude, altitude, speed, course, satellites, HDOP, time
- **Offline track map:** your path, heading arrow, waypoints, zoom, north-up or heading-up
- **Compass:** GPS course while moving, gyro estimate while stopped
- **Waypoints:** mark up to 20 places and navigate back to any of them
- **Trail back:** follow your recorded track back to the start
- **Logging:** daily CSV and GPX files on the SD card
- **Trip computer:** distance, moving time, max and average speed
- **Big clock:** the skull's bits flow into the digits, synced by GPS
- **Extras:** file browser and text editor, 8 color themes

No WiFi and no internet needed.

## Hardware

| Part | Notes |
|---|---|
| M5Stack Cardputer ADV | ESP32-S3 |
| Cap LoRa-1262 (GNSS) | Cardputer RX = G15, TX = G13, 115200 baud |
| microSD card | FAT32, for logs, waypoints and theme |

Attach the cap with the power off, and fit the LoRa antenna before powering on.

## Installation

1. Install [Arduino IDE](https://www.arduino.cc/en/software) and the M5Stack board package.
2. Install the libraries **M5Cardputer** (with its dependencies) and **TinyGPSPlus**.
3. Open `CyberSkull_v9.ino`, select the **M5Cardputer** board and upload.

If no port appears, switch the device off, hold **G0** and plug in USB.

## Controls

The arrow keys are `;` (up), `.` (down), `,` (left), `/` (right). The `` ` `` key goes back.

| Screen | Keys |
|---|---|
| Skull | `ENTER` menu, `1`–`7` moods, `SPACE` talk, `f` flames, `l` activity, `m` mark |
| Menu | arrows to move, `ENTER` select |
| GPS Info | `m` mark |
| Map | `m` mark, `-` / `=` zoom, `h` rotate mode, `r` record on/off |
| Compass | `m` mark |
| Waypoints | `ENTER` navigate, `m` mark, `DEL` delete |
| Trip | `r` record on/off, `c` clear |
| Files | `ENTER` open, `n` new note, `DEL` twice to delete |
| Editor | `Fn+s` save, `Fn+arrows` move, `` Fn+` `` exit |
| Settings | arrows to pick a color, `ENTER` save |

## Quick start

1. Go outside and wait for **GPS: FIX OK**. The first fix can take a few minutes.
2. Press `m` to mark your starting point.
3. Walk. Your track is drawn on the **Map** and logged to the SD card.
4. To return, open **Waypoints**, pick your mark or **Trail back to start**, and follow the arrow.

## Files on the SD card

| Path | Content |
|---|---|
| `/tracks/YYYYMMDD.csv` | time (UTC), position, altitude, speed |
| `/tracks/YYYYMMDD.gpx` | track for map apps |
| `/waypoints.csv` | saved waypoints |
| `/theme.txt` | selected color |

The on-device editor opens `.txt`, `.csv` and `.gpx` files up to 8 KB.

## Limitations

- There is no magnetometer support, so the compass heading is only reliable while moving.
- The map has no background tiles; it shows your track and waypoints.
- The clock is fixed to UTC+3. The date shown is the UTC date.
- Do not rely on this as your only navigation tool.

---

## 🇹🇷 Kısaca

M5Stack Cardputer ADV için GPS ve saat odaklı, 0 ve 1'lerden oluşan hareketli 3D kuru kafalı bir firmware. Konum işaretleyebilir, rotanı haritada görebilir, pusulayla işaretli noktaya dönebilir ve gittiğin yerleri SD karta kaydedebilirsin.

Credits

Created by MOY, with code written with the help of Claude (Anthropic).

Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com>
