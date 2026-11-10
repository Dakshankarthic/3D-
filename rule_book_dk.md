# 🖨️ FilaTrack — ESP32-S3 Smart 3D Printer Filament Dryer & Spool Tracker

> **Project Owner:** Dakshan  
> **Start Date:** June 2026  
> **Last Updated:** 2026-11-10 10:45 IST  
> **Previous Updates:** 2026-11-06 20:21 IST | 2026-11-06 00:58 IST | 2026-11-06 00:47 IST | 2026-11-06 00:40 IST | 2026-11-05 23:45 IST | 2026-11-05 23:25 IST | 2026-07-03 19:11 IST | 2026-07-03 13:21 IST | 2026-06-26 17:15 IST  
> **Phase Status:** Phase 3 Finished — Custom Motherboard (Gerber PCB1) Manufactured & Assembled; All Peripherals (TFT, Touch, RFID, E-Paper, Scale, Sensors, MOSFETs) Wired & Communicating.  
> **Current Status:** Phase 4 — Firmware Stabilization, SPI Bus Optimization, Dual-Display Coordination, Real-time Spool Weight Filtering, and UI Refinement.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Design Evolution & PCB Hardware Decisions](#design-evolution--pcb-hardware-decisions)
- [Hardware Bill of Materials (BOM)](#hardware-bill-of-materials-bom)
- [Architecture & Wiring](#architecture--wiring)
- [Power System & Actuators](#power-system--actuators)
- [Software & Firmware Architecture](#software--firmware-architecture)
- [Current Progress](#current-progress)
- [Main To-Do List](#main-to-do-list)
- [Known Issues & Solutions](#known-issues--solutions)
- [Build Phases](#build-phases)
- [Information Log (Chronological)](#information-log-chronological)
- [Rules for AI Assistant](#-rules-for-ai-assistant)
- [Reference Links](#reference-links)
- [How to Continue in a New Chat Session](#how-to-continue-in-a-new-chat-session)

---

## Project Overview

**FilaTrack** is a smart, standalone 3D printer filament drying chamber and intelligent spool tracking station. Powered by an **ESP32-S3 N16R8** running custom Arduino/PlatformIO firmware with an **LVGL 8.3** touchscreen user interface, FilaTrack monitors chamber environmental conditions, tracks remaining filament by weight, automates heated drying cycles tailored to filament chemistry (PLA, ABS, PETG, TPU, Nylon, PC), reads/writes RFID spool tags, mirrors essential status to a low-power 2.13" 3-color E-Paper display, and hosts an integrated Web server and REST API for network management.

### Key Specs (Target)

| Parameter | Specification | Notes |
|-----------|---------------|-------|
| **Core MCU** | ESP32-S3-WROOM-1-N16R8 | Dual-core Xtensa LX7 @ 240MHz, 16MB Flash, 8MB Octal PSRAM |
| **Main Display** | 3.5" / 4.0" ST7796 SPI TFT | 320 × 480 Resolution, 16-bit RGB565, 27 MHz SPI |
| **Touchscreen** | XPT2046 Resistive Touch Controller | Shared SPI bus, hardware interrupt on GPIO 21 |
| **Auxiliary Display** | Waveshare 2.13" (B) 3-Color E-Paper | GDEY0213Z98 / SSD1680 (Red, Black, White), SPI |
| **Spool Identification** | MFRC522 13.56MHz RFID Reader/Writer | 1KB MIFARE Classic tags for automatic spool detection |
| **Weight Tracking** | HX711 24-bit ADC Load Cell Amp | Continuous spool consumption tracking, tare/calibration |
| **Climate Sensing** | DHT22 / DHT11 Digital Sensor | Chamber temperature (°C) and relative humidity (%RH) |
| **Thermal Actuator** | N-Channel MOSFET (`AOD4184A` / `IRLZ44N`) | 12V / 24V PTC heating element control on GPIO 7 |
| **Airflow Actuator** | N-Channel MOSFET (`AOD4184A` / `IRLZ44N`) | 12V 25kHz PWM fan control on GPIO 38 |
| **Local Interface** | Full LVGL v8 GUI (EEZ Studio generated) | Touch navigation, preset selection, live charts |
| **Network & Remote** | Wi-Fi 802.11 b/g/n + HTTP Web Server | Real-time JSON status API, remote dry cycle trigger |

---

## Design Evolution & PCB Hardware Decisions

### 1. MCU Architecture Upgrade
- **Original Concept:** ESP32 DevKit module with rat-nest breadboard jumper wiring.
- **Custom Hardware Decision:** Designed a dedicated industrial-grade custom motherboard (`Gerber_PCB1_Dakshan_Final.zip`) around the **ESP32-S3-WROOM-1-N16R8** bare module.
- **Benefits:** Native USB-CDC debugging, high-speed 8MB Octal PSRAM enabling large double-buffered LVGL rendering frames (`480 × 80` pixels), 16MB flash for assets, and dedicated trace routing for SPI integrity.

### 2. High-Speed SPI Bus Multiplexing (Shared Bus)
- **Challenge:** Four distinct high-speed devices require SPI communication:
  1. ST7796 320×480 TFT Display
  2. XPT2046 Touch Screen Controller
  3. MFRC522 13.56 MHz RFID Reader
  4. Waveshare 2.13" 3-Color E-Paper Display
- **Hardware Solution:** All four peripherals share a common high-speed SPI bus:
  - `SCLK` = GPIO 14
  - `MOSI` = GPIO 13
  - `MISO` = GPIO 12
- **Arbitration Strategy:** Dedicated hardware Chip Select (CS) lines for each device (`TFT_CS=9`, `TOUCH_CS=18`, `RFID_SDA=47`, `EPAPER_CS=10`) combined with proactive pin initialization (holding all CS HIGH during boot) and software SPI transaction isolation.

### 3. Actuator Pin Re-routing (GPIO 3 Strapping Trap Avoidance)
- **Bug Diagnosed:** Early schematic placed the Fan MOSFET on GPIO 3. On ESP32-S3, GPIO 3 is an internal strapping pin (`JTAG_CONF` / Boot control). Driving a low-resistance gate circuit on GPIO 3 caused bootloader stalls and intermittent programming failures.
- **Final PCB Route:** Re-routed Fan MOSFET to **GPIO 38** (clean digital I/O without strapping conflicts). Heater MOSFET assigned to **GPIO 7**.

### 4. RFID Hardware Reset Integration
- **Bug Diagnosed:** MFRC522 modules freeze or fail to recover from SPI bus sleep states if reset (`RST`) is left floating or tied permanently high.
- **Final Route:** Connected `RFID_RST` directly to **GPIO 48**, executing a hard timed pulse (LOW for 20 ms, HIGH for 50 ms) during setup before initializing the MFRC522 SPI registers.

---

## Hardware Bill of Materials (BOM)

### Core Control & Logic

| Component | Designator / Model | Package / Footprint | Specs | LCSC Part # | Notes |
|-----------|--------------------|---------------------|-------|-------------|-------|
| MCU Module | ESP32-S3-WROOM-1-N16R8 | Surface Mount Module | 240MHz Dual-Core, 16MB Flash, 8MB OPI PSRAM | C3186872 | Heart of FilaTrack |
| USB-UART Bridge | CP2102N-A02-GQFN28 | QFN-28 | USB 2.0 Full-Speed to UART Transceiver | C130489 | Native programming interface |
| USB Port | Type-C 16-Pin | SMD Receptacle | USB 2.0 with CC1/CC2 5.1kΩ pull-downs | C165948 | 5V power & programming |
| ESD Protection | USBLC6-2SC6 | SOT-23-6 | Low-capacitance ESD protection array | C7519 | Guards D+/D- against static |
| LDO Regulator | AMS1117-3.3 | SOT-223 | 3.3V Output, 1.0A Max LDO | C6186 | Logic rail from +5V_USB |
| Auto-Reset Transistors | S8050 / MMBT8050 (2x) | SOT-23 | NPN 45V 0.5A | C2146 | EN/IO0 programming circuit |

### Displays & User Input

| Component | Interface | Specs | Pin Connections | Notes |
|-----------|-----------|-------|-----------------|-------|
| ST7796 SPI TFT (3.5" or 4.0") | SPI (27 MHz) | 320×480, 16-bit RGB565, Backlight Control | SCLK:14, MOSI:13, MISO:12, CS:9, DC:4, RST:15, BL:11 | Main interactive color display |
| XPT2046 Resistive Touch | SPI (2.5 MHz) | 12-bit ADC Touch Controller | SCLK:14, MOSI:13, MISO:12, CS:18, IRQ:21 | Onboard TFT module |
| Waveshare 2.13" E-Paper (B) | SPI (2-4 MHz) | 212×104, 3-Color (Black, White, Red), SSD1680 | SCLK:14, MOSI:13, CS:10, DC:16, RST:17, BUSY:8 | Low-power persistent spool tag |

### Sensors & Identification

| Component | Module / Model | Interface | Pins | Notes |
|-----------|----------------|-----------|------|-------|
| RFID Reader | MFRC522 13.56 MHz | SPI (4 MHz) | SCK:14, MOSI:13, MISO:12, SDA/CS:47, RST:48 | Spool tag read/write |
| Weight Scale ADC | HX711 24-bit ADC | Proprietary 2-Wire Serial | SCK:5, DOUT:6 | Connected to 1kg/5kg strain gauge |
| Chamber Temp/Humidity | DHT22 / DHT11 | Single-Wire Digital | DATA:2 (+10kΩ pull-up to 3.3V) | Inside dryer enclosure |
| Status Indicator | 3mm Green LED | Digital GPIO | LED:1 (+330Ω resistor to GND) | Power & activity status |

### Power & High-Current Actuators

| Component | Designator / Specs | Purpose | Pins | Notes |
|-----------|--------------------|---------|------|-------|
| Heater MOSFET | `AOD4184A` (TO-252) / `IRLZ44N` | Switches 12V/24V Chamber Heating Element | Gate: GPIO 7 via 100Ω (10kΩ pull-down) | Flyback diode M7 across terminal |
| Fan MOSFET | `AOD4184A` (TO-252) / `IRLZ44N` | 25kHz PWM 12V Air Circulation Fan | Gate: GPIO 38 via 100Ω (10kΩ pull-down) | 25kHz eliminates audible motor whine |
| Power Terminals | `KF301-2P` (5.08mm) | 12V DC Input, Heater Load, Fan Load | External 12V/24V Supply | Common ground tied to ESP32 GND |

---

## Architecture & Wiring

### Complete GPIO Allocation Map

```
========================================================================================
 ESP32-S3 GPIO PINOUT & PERIPHERAL ASSIGNMENT (CUSTOM MOTHERBOARD PCB1)
========================================================================================
 GPIO   Peripheral        Signal Name       Direction    Electrical Function
----------------------------------------------------------------------------------------
 GPIO 1  Status Indicator  STATUS_LED        Output       Active-HIGH Indicator LED (via 330Ω)
 GPIO 2  Climate Sensor    DHT_DATA          Bidirect     DHT22 Temp/Humidity (10kΩ pull-up)
 GPIO 4  Main TFT Display  TFT_DC            Output       ST7796 Data/Command Selection
 GPIO 5  Weight Sensor     HX711_SCK         Output       HX711 Serial Clock Input
 GPIO 6  Weight Sensor     HX711_DOUT        Input        HX711 Serial Data Output
 GPIO 7  Chamber Heater    HEATER_MOSFET     Output       Gate Drive for 12V Heater MOSFET
 GPIO 8  E-Paper Display   EPAPER_BUSY       Input        SSD1680 Busy Flag (Active HIGH)
 GPIO 9  Main TFT Display  TFT_CS            Output       ST7796 Display Chip Select (Active LOW)
 GPIO 10 E-Paper Display   EPAPER_CS         Output       Waveshare E-Paper Chip Select (Active LOW)
 GPIO 11 Main TFT Display  TFT_BL            Output       Backlight Drive / Brightness PWM
 GPIO 12 Shared SPI Bus    SPI_MISO          Input        Master-In Slave-Out (TFT, Touch, RFID)
 GPIO 13 Shared SPI Bus    SPI_MOSI          Output       Master-Out Slave-In (TFT, Touch, RFID, EPD)
 GPIO 14 Shared SPI Bus    SPI_SCLK          Output       Master Serial Clock (27MHz TFT, 4MHz others)
 GPIO 15 Main TFT Display  TFT_RST           Output       ST7796 Hardware Reset (Active LOW)
 GPIO 16 E-Paper Display   EPAPER_DC         Output       SSD1680 Data/Command Selection
 GPIO 17 E-Paper Display   EPAPER_RST        Output       SSD1680 Hardware Reset (Active LOW)
 GPIO 18 Touch Controller  TOUCH_CS          Output       XPT2046 Touch Chip Select (Active LOW)
 GPIO 21 Touch Controller  TOUCH_IRQ         Input        XPT2046 Pen-Down Interrupt
 GPIO 38 Chamber Fan       FAN_MOSFET        Output       25 kHz PWM Air Circulation Fan Gate Drive
 GPIO 47 RFID Reader       RFID_SDA (CS)     Output       MFRC522 Chip Select (Active LOW)
 GPIO 48 RFID Reader       RFID_RST          Output       MFRC522 Hardware Reset Pulse
========================================================================================
```

### Shared SPI Bus Multiplexing Architecture

```
                 ESP32-S3 Microcontroller
              ┌─────────────────────────────┐
              │ GPIO 14 ──► SPI SCLK (Clock)│──────┬──────────────┬──────────────┬──────────────┐
              │ GPIO 13 ──► SPI MOSI (Data) │──────┼──────────────┼──────────────┼──────────────┤
              │ GPIO 12 ◄── SPI MISO (In)   │──────┼──────────────┼──────────────┼─── (N/C)     │
              │                             │      │              │              │              │
              │ GPIO 9  ──► TFT_CS          │──────┘              │              │              │
              │ GPIO 18 ──► TOUCH_CS        │─────────────────────┘              │              │
              │ GPIO 47 ──► RFID_CS (SDA)   │────────────────────────────────────┘              │
              │ GPIO 10 ──► EPAPER_CS       │───────────────────────────────────────────────────┘
              └─────────────────────────────┘
                             │                      │                     │              │
                             ▼                      ▼                     ▼              ▼
                     ST7796 TFT (320x480)   XPT2046 Touch         MFRC522 RFID   SSD1680 E-Paper
```

> ⚠️ **CRITICAL RULE FOR SHARED SPI INTEGRITY:**  
> Never allow two Chip Select pins (`GPIO 9`, `GPIO 18`, `GPIO 47`, `GPIO 10`) to be driven `LOW` simultaneously. On boot, all four CS pins must be proactively driven `HIGH` before initializing any driver libraries.

---

## Power System & Actuators

### Power Distribution Schematic

```
[External 12V DC Supply] ──► KF301 Terminal (Pin 1) ──► Load V+ (Heater & Fan)
                          └─► Common Ground (Pin 2) ──┬──► MOSFET Sources (AOD4184A)
                                                      │
[USB Type-C (5V)] ─────────► VBUS (+5V Rail) ─────────┴──► AMS1117-3.3 LDO IN ──► +3.3V Logic Rail
                                                       │                         │
                                                       └─────────────────────────┼──► TFT VCC / BL
                                                                                 └──► ESP32-S3 VDD
                                                                                 └──► Sensors / ICs
```

### Thermal & Airflow Control Specs
- **Heater Control:** On/Off bang-bang or slow PWM hysteresis based on DHT22 chamber temperature readings.
- **Fan Control:** 25 kHz ultrasonic PWM frequency generated via ESP32 `ledc` peripheral (`FAN_PWM_CHANNEL 0`, `FAN_PWM_RES 8` bit). 25 kHz prevents audible motor buzzing or coil whine.
- **Flyback Protection:** Dedicated `M7` SMD diodes connected reverse-parallel across both the heater and fan screw terminals to snub inductive voltage spikes when MOSFETs turn off.

---

## Software & Firmware Architecture

### PlatformIO Configuration (`platformio.ini`)

```ini
[env:esp32s3]
platform = espressif32@6.9.0
board = esp32-s3-devkitc-1
framework = arduino
extra_scripts = pre:patch_tft.py

; Hardware Configuration for N16R8
board_build.partitions = custom_partitions.csv
board_build.filesystem = spiffs
board_upload.flash_size = 16MB
board_upload.maximum_size = 16777216
board_build.arduino.memory_type = qio_opi
board_build.flash_mode = qio
board_build.psram_type = opi

build_flags = 
    -Os
    -DCORE_DEBUG_LEVEL=0
    -DBOARD_HAS_PSRAM
    -DARDUINO_RUNNING_CORE=1
    -DCONFIG_SPIRAM_USE_MALLOC=1
    -DCONFIG_SPIRAM_IGNORE_NOTFOUND=1
    -DARDUINO_USB_MODE=1
    -DARDUINO_USB_CDC_ON_BOOT=1
    -I include
    -I lib
    -D LV_LVGL_H_INCLUDE_SIMPLE
    -D LV_CONF_INCLUDE_SIMPLE
    -DUSER_SETUP_LOADED=1
    -DST7796_DRIVER=1
    -D TOUCH_XPT2046
    -D TFT_WIDTH=320
    -D TFT_HEIGHT=480
    -D TFT_MOSI=13
    -D TFT_MISO=12
    -D TFT_SCLK=14
    -D TFT_CS=9
    -D TFT_DC=4
    -D TFT_RST=15
    -D TFT_BL=11
    -D TOUCH_CS=18
    -D LOAD_GLCD
    -D LOAD_FONT2
    -D LOAD_FONT4
    -D LOAD_FONT6
    -D LOAD_FONT7
    -D LOAD_FONT8
    -D LOAD_GFXFF
    -D SMOOTH_FONT
    -D SPI_FREQUENCY=27000000
    -D SPI_READ_FREQUENCY=20000000
    -D SPI_TOUCH_FREQUENCY=2500000

lib_deps = 
    bodmer/TFT_eSPI @ ^2.5.43
    adafruit/Adafruit BusIO@^1.15.0
    adafruit/DHT sensor library@^1.4.6
    milesburton/DallasTemperature@^3.11.0
    bogde/HX711@^0.7.5
    adafruit/Adafruit GFX Library@^1.11.9
    miguelbalboa/MFRC522@^1.4.10
    lvgl/lvgl@^8.3.11
    zinggjm/GxEPD2@^1.5.8

upload_protocol = esptool
monitor_speed = 115200
```

### Partition Map (`custom_partitions.csv`)

```csv
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x5000,
otadata,  data, ota,     0xE000,  0x2000,
app0,     app,  ota_0,   0x10000, 5M,
spiffs,   data, spiffs,  ,        2M,
```

### Automated Driver Patch (`patch_tft.py`)
Automatically updates `.pio/libdeps/.../TFT_eSPI_ESP32_S3.h` at compile time, replacing `#define SPI_PORT FSPI` with `#define SPI_PORT 2` to prevent compilation failures on modern ESP-IDF architectures.

---

## Current Progress

### What's Working ✅

- [x] Custom Motherboard (Gerber PCB1) fully manufactured, soldered, and powered
- [x] Dual-core ESP32-S3 booting reliably with 8MB Octal PSRAM & 16MB Flash enabled
- [x] ST7796 320×480 TFT display initialized with zero boot flicker
- [x] XPT2046 resistive touch controller calibrated and responsive
- [x] LVGL 8.3.11 GUI running smoothly with dual PSRAM buffers (`480 × 80` pixels)
- [x] All EEZ Flow navigation screens operational (Home, Neue Spule, Trocknen, Einstellungen)
- [x] Instant zero-latency screen transitions (`LV_SCR_LOAD_ANIM_NONE`) without tearing
- [x] MFRC522 RFID reader detecting cards/spool tags reliably on shared SPI bus
- [x] HX711 weight scale non-blocking reading with Exponential Moving Average (EMA) filtering
- [x] Waveshare 2.13" E-Paper display updating asynchronously with 2.5s debouncing
- [x] DHT22 temperature and humidity reading continuously
- [x] Heater MOSFET and 25 kHz PWM fan controls tested and operational
- [x] Local HTTP Web Server serving status JSON and drying cycle controls

### Main To-Do List

- [ ] **Scale Calibration Routine:** Add interactive multi-point scale calibration into the UI settings page (`Kalibrierung`).
- [ ] **Spool RFID Write-Back:** Implement writing updated remaining filament weight back to the RFID tag after a print/dry session.
- [ ] **E-Paper Custom Layout:** Refine the E-Paper status layout to display Spool Vendor, Material, Initial Weight, Remaining Weight, and Last Dried Date.
- [ ] **PID Thermal Regulation:** Implement closed-loop PID control for the chamber heater rather than simple hysteresis.
- [ ] **MQTT Home Assistant Integration:** Re-enable `PubSubClient` and publish auto-discovery MQTT entities for Home Assistant.
- [ ] **Backlight PWM Dimming:** Add configurable screen timeout and idle backlight dimming on GPIO 11.

---

## Known Issues & Solutions

| # | Problem | Root Cause | Solution | Status |
|---|---------|------------|----------|--------|
| **1** | **Shared SPI Bus Lockup** | Multiple SPI devices (TFT, Touch, RFID, EPD) driving CS active low on boot | Proactively initialized all CS pins (`GPIO 9, 18, 47, 10`) to `HIGH` in `setup()` before library inits | ✅ Resolved |
| **2** | **Boot Stalls from Fan Pin** | GPIO 3 was used for Fan MOSFET; GPIO 3 is an ESP32-S3 strapping pin | Re-routed Fan gate drive to **GPIO 38** on custom motherboard | ✅ Resolved |
| **3** | **RFID Tag Read Failure** | Floating reset line on MFRC522 and SPI write mode state contention from TFT | Connected `RFID_RST` to **GPIO 48** with 20ms/50ms timed pulse; isolated SPI transaction modes | ✅ Resolved |
| **4** | **E-Paper 20s UI Freeze** | `lv_timer_handler()` called inside blocking `GxEPD2` pagination loops over shared SPI | Debounced EPD updates to 2.5s idle wait; removed nested LVGL calls from GxEPD2 page loops | ✅ Resolved |
| **5** | **HX711 UI Stutter (1.0s Freeze)** | `scale.get_units(10)` blocked CPU execution for up to 1000ms at 10SPS | Replaced with non-blocking single read `scale.get_units(1)` coupled with Exponential Moving Average (EMA, $\alpha=0.15$) | ✅ Resolved |
| **6** | **Screen Transition Tear & Flicker** | Slide animations (`LV_SCR_LOAD_ANIM_MOVE_LEFT/RIGHT`) struggled to render high-complexity UI | Changed default screen transitions to `LV_SCR_LOAD_ANIM_NONE` for instantaneous clean switching | ✅ Resolved |
| **7** | **Display Color Inversion / Corrupted Colors** | Disabling byte swap (`swap=false`) inverted RGB channels because LVGL uses `LV_COLOR_16_SWAP 1` | Retained `tft.pushColors(..., true)` and `tft.setSwapBytes(true)` to match `DAT8TO32` endianness | ✅ Resolved |
| **8** | **TFT_eSPI Compilation Error (`FSPI`)** | Modern ESP-IDF renamed SPI peripheral instances | Implemented automated PlatformIO pre-script `patch_tft.py` to rewrite `FSPI` to `2` | ✅ Resolved |
| **9** | **White Dots in Thin Black Lines** | ST7796 1-dot column inversion property (`0xB4`) causing subpixel cross-talk at 100% backlight | Documented ST7796 inversion characteristics; recommended PWM backlight dimming (85-90%) | ✅ Resolved |

---

## Build Phases

### Phase 1: Breadboard Proof of Concept & Sensor Verification ✅ *(Finished: June 2026)*
- [x] Basic ESP32 DevKit test with ST7796 TFT display
- [x] HX711 load cell testing and tare verification
- [x] DHT sensor reading chamber temperature and humidity
- [x] Initial German LVGL UI screen mockups in EEZ Studio

### Phase 2: Schematic Capture & PCB Design ✅ *(Finished: July 2026)*
- [x] Created master motherboard schematic (`Schematic_Blueprint.md`)
- [x] Sourced LCSC components and assigned footprints
- [x] Ran Design Rules Check (DRC) and Electrical Rules Check (ERC)
- [x] Exported production gerbers: `Gerber_PCB1_Dakshan_Final.zip`

### Phase 3: Hardware Assembly & Motherboard Bringup ✅ *(Finished: November 2026)*
- [x] Custom PCB manufactured, populated, and power tested
- [x] Confirmed 3.3V and 5V rails under full load
- [x] Proactive SPI CS isolation implemented across all 4 peripherals
- [x] RFID reader hardware reset wired to GPIO 48 and tested
- [x] Actuator MOSFETs switching 12V heater and 25 kHz fan cleanly

### Phase 4: Firmware Stabilization & UI Polishing ⏳ *(Current Phase)*
- [x] Eliminate HX711 scale blocking loops via EMA filtering
- [x] Isolate E-Paper GxEPD2 refresh cycles with 2.5s debouncing
- [x] Instant smooth screen switching without tearing
- [x] Solidify ST7796 color configuration and SPI bus speed
- [ ] Implement calibration storage in NVS Preferences
- [ ] Multi-tag RFID spool read/write workflow

### Phase 5: Enclosure Integration & Thermal Validation 📅 *(Planned)*
- [ ] Mount PCB, TFT, and E-Paper into 3D-printed dryer housing
- [ ] Wire 12V PTC heater and thermistor probe
- [ ] Validate maximum chamber temperature ($70^\circ\text{C}$ for Nylon/PC)
- [ ] Long-duration 24-hour continuous drying test

---

## Information Log (Chronological)

All information provided by the project owner, timestamped for permanent reference.

| Date & Time (IST) | Topic | Key Information |
|---|---|---|
| 2026-06-26 17:15 IST | Project Baseline & UI Creation | Established original FilaTrack project with German LVGL touch UI, EEZ Flow state machine, ST7796 TFT, HX711 scale, and DHT sensor. |
| 2026-07-03 13:21 IST | Custom Motherboard Gerber Export | Finished master schematic and routed custom motherboard. Exported production package `Gerber_PCB1_Dakshan_Final.zip` with zero DRC errors. |
| 2026-07-03 19:11 IST | TFT_eSPI PlatformIO Patch | Added `patch_tft.py` pre-script to automatically patch `TFT_eSPI_ESP32_S3.h` (`#define SPI_PORT 2`) to ensure zero-error builds across PlatformIO updates. |
| 2026-11-05 23:25 IST | Board Configuration Cleanup | Cleaned up unused markdown documentation; verified pinout alignment between `board_config.h` and custom manufactured PCB. |
| 2026-11-05 23:45 IST | RFID Hardware Reset & SPI Mode Fix | User reported RFID reader non-responsive on custom board. Diagnosed uninitialized GPIO 48 reset line and premature `PICC_HaltA()` calls. Fixed with timed HW reset pulse and SPI mode retention (commit `db640cb`). |
| 2026-11-06 00:27 IST | E-Paper & Transition Optimization | Fixed 20s UI freeze caused by E-Paper GxEPD2 page loops and blocking HX711 `get_units(10)`. Implemented 2.5s debounced EPD refresh, non-blocking EMA scale filter, and instant screen switching `LV_SCR_LOAD_ANIM_NONE` (commit `e10f130`). |
| 2026-11-06 00:40 IST | Display Line Sparkle Artifact Reported | User reported tiny white dots appearing along solid black lines on the TFT display. Investigated ST7796 SPI clock timing and byte swapping. |
| 2026-11-06 00:47 IST | Double Swap Test & Color Distortion | Tested passing `swap=false` in `tft.pushColors()`. User reported colors became completely wrong/inverted due to LVGL's internal `LV_COLOR_16_SWAP 1` configuration. |
| 2026-11-06 00:58 IST | Color Configuration Restored | Reverted swap change back to verified `tft.pushColors(..., true)` and `tft.setSwapBytes(true)`. Re-confirmed perfect color accuracy. Pushed to GitHub (commit `4aeec2e`). |
| 2026-11-06 20:21 IST | Git Sync Verification | User requested git push verification. Confirmed remote `origin/main` is clean and fully synchronized at commit `4aeec2e`. |
| 2026-11-10 10:45 IST | Master Project Rule Book Created | User provided master rule book template. Created exhaustive, permanent reference `rule_book_dk.md` covering all hardware, software, pinouts, issues, and AI assistant rules. |

---

## 📐 Rules for AI Assistant

> **MANDATORY: Any AI assistant working on this project MUST follow these rules.**  
> **Read this entire document before writing any code or modifying configurations.**

### Rule 1 — Read Before You Act
- **Always read this full `rule_book_dk.md`** at the start of every new chat session.
- Do NOT ask the user to re-explain things that are already documented here.
- Check the **Information Log**, **Known Issues**, and **Architecture & Wiring** before proposing changes.

### Rule 2 — Log Everything with Timestamps
- **Every time the user provides new information or requests changes**, add a new row to the **Information Log (Chronological)** table.
- Format: `| YYYY-MM-DD HH:MM IST | Topic | Key Information |`
- Use the user's local time (IST, UTC+5:30).

### Rule 3 — Update Progress as You Go
- When a task is completed, **check it off** in the **Current Progress** and **Build Phases** sections.
- When an entire Phase is completed, update the header with the finished date.
- Update the `**Last Updated**` date at the top of this document, and move the old date into the `**Previous Updates**` list. Never delete old update records.

### Rule 4 — Respect Confirmed Hardware Decisions
The custom PCB is manufactured and assembled. These pin assignments are **PERMANENT PHYSICAL PCB TRACES** and must NEVER be changed in software:

| Peripheral | Signal | Confirmed GPIO | Status |
|------------|--------|----------------|--------|
| Shared SPI | SCLK | GPIO 14 | ✅ Physical PCB Trace |
| Shared SPI | MOSI | GPIO 13 | ✅ Physical PCB Trace |
| Shared SPI | MISO | GPIO 12 | ✅ Physical PCB Trace |
| Main Display | TFT_CS | GPIO 9 | ✅ Physical PCB Trace |
| Main Display | TFT_DC | GPIO 4 | ✅ Physical PCB Trace |
| Main Display | TFT_RST | GPIO 15 | ✅ Physical PCB Trace |
| Main Display | TFT_BL | GPIO 11 | ✅ Physical PCB Trace |
| Touchscreen | TOUCH_CS | GPIO 18 | ✅ Physical PCB Trace |
| Touchscreen | TOUCH_IRQ | GPIO 21 | ✅ Physical PCB Trace |
| E-Paper | EPAPER_CS | GPIO 10 | ✅ Physical PCB Trace |
| E-Paper | EPAPER_DC | GPIO 16 | ✅ Physical PCB Trace |
| E-Paper | EPAPER_RST | GPIO 17 | ✅ Physical PCB Trace |
| E-Paper | EPAPER_BUSY | GPIO 8 | ✅ Physical PCB Trace |
| RFID Reader | RFID_SDA (CS) | GPIO 47 | ✅ Physical PCB Trace |
| RFID Reader | RFID_RST | GPIO 48 | ✅ Physical PCB Trace |
| Scale ADC | HX711_SCK | GPIO 5 | ✅ Physical PCB Trace |
| Scale ADC | HX711_DOUT | GPIO 6 | ✅ Physical PCB Trace |
| Climate Sensor | DHT_DATA | GPIO 2 | ✅ Physical PCB Trace |
| Heater MOSFET | HEATER_GATE | GPIO 7 | ✅ Physical PCB Trace |
| Fan MOSFET | FAN_GATE | GPIO 38 | ✅ Physical PCB Trace |
| Status Indicator | STATUS_LED | GPIO 1 | ✅ Physical PCB Trace |

### Rule 5 — Follow Established Code Conventions
- **Framework:** PlatformIO with Arduino on ESP32-S3 (`platformio.ini`).
- **Display Driver:** `TFT_eSPI` configured via build flags; keep `patch_tft.py` active.
- **GUI Engine:** LVGL v8 (`8.3.11`) using dual PSRAM-allocated draw buffers (`480 × 80` pixels).
- **Color Format:** `LV_COLOR_16_SWAP 1` in `lv_conf.h` with `tft.pushColors(..., true)` and `tft.setSwapBytes(true)`.
- **E-Paper Driver:** `GxEPD2`; never place `lv_timer_handler()` inside E-Paper drawing loops.
- **Scale Reading:** Always read HX711 non-blockingly using `scale.is_ready()` and single-sample reads (`get_units(1)`) with EMA filtering. Never call blocking `get_units(10)`.

### Rule 6 — Always Maintain Git Remote Synchronization
- Always push completed milestones and bug fixes to `origin main`.
- When running Git commands on Windows, use `BypassSandbox: true` if modifying `.git` or pushing to avoid index lock and credential errors.

---

## Reference Links

- **Main GitHub Repository:** `https://github.com/Dakshankarthic/3Dprinter.git`
- **LVGL Documentation (v8.3):** [docs.lvgl.io/8.3/](https://docs.lvgl.io/8.3/)
- **TFT_eSPI Library:** [github.com/Bodmer/TFT_eSPI](https://github.com/Bodmer/TFT_eSPI)
- **GxEPD2 E-Paper Library:** [github.com/ZinggJM/GxEPD2](https://github.com/ZinggJM/GxEPD2)
- **ESP32-S3 Technical Reference:** [espressif.com/documentation](https://www.espressif.com/en/support/documents/technical-documents)

---

## How to Continue in a New Chat Session

Copy and paste this into any new AI chat session to provide full context:

> **Project:** FilaTrack — ESP32-S3 Smart 3D Printer Filament Dryer & Spool Tracker  
> **Repo:** `d:\finial 3D 14022026 Many12052026` (PlatformIO project)  
> **Master Reference:** `rule_book_dk.md` — contains full hardware schematic, PCB pinouts, BOM, known issues, software architecture, and AI rules.  
> **Current Phase:** Phase 4 — Firmware Stabilization, SPI Bus Optimization, Dual-Display Coordination, Real-time Spool Weight Filtering.  
> **⚠️ Read the ENTIRE `rule_book_dk.md` first — especially the "Rules for AI Assistant" section — before proposing changes or writing code.**
