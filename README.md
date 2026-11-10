# 🖨️ FilaTrack — ESP32-S3 Smart 3D Printer Filament Dryer & Spool Tracker

[![PlatformIO CI](https://img.shields.io/badge/PlatformIO-ESP32--S3-orange.svg)](https://platformio.org/)
[![Framework](https://img.shields.io/badge/Framework-Arduino-blue.svg)](https://www.arduino.cc/)
[![UI](https://img.shields.io/badge/GUI-LVGL%208.3-green.svg)](https://lvgl.io/)
[![Hardware](https://img.shields.io/badge/PCB-Custom%20Motherboard%20PCB1-purple.svg)]()

> **Project Owner:** Dakshan  
> **Master Reference & AI Guidelines:** See [`rule_book_dk.md`](./rule_book_dk.md) for the complete engineering rule book, BOM, schematics, known issues, and AI assistant rules.

---

## 📖 Overview

**FilaTrack** is a smart 3D printer filament dryer and spool management station built on a custom **ESP32-S3 N16R8** motherboard. It features an interactive **LVGL 8.3** color touchscreen interface, an auxiliary **2.13" 3-color E-Paper display**, an **MFRC522 RFID reader** for automatic spool tagging, a high-precision **HX711 weight scale** for real-time filament consumption tracking, and chamber climate sensing with automated heating and 25 kHz PWM circulation fan control.

---

## ⚡ Quick Specs

| Component | Specification |
|-----------|---------------|
| **MCU** | ESP32-S3-WROOM-1-N16R8 (16MB Flash, 8MB Octal PSRAM) |
| **Main Display** | 3.5"/4.0" ST7796 320×480 SPI TFT with XPT2046 Resistive Touch |
| **E-Paper Display** | Waveshare 2.13" 3-Color (Black, White, Red) SSD1680 |
| **RFID Reader** | MFRC522 13.56 MHz (SPI) with hardware reset |
| **Weight Scale** | HX711 24-bit ADC with Exponential Moving Average filter |
| **Sensors** | DHT22 / DHT11 (Chamber Temperature & Humidity) |
| **Actuators** | 12V/24V Heater MOSFET (GPIO 7) & 25 kHz PWM Fan MOSFET (GPIO 38) |
| **Connectivity** | Wi-Fi 802.11 b/g/n, HTTP Web Server & REST API |

---

## 📌 Hardware Pinout (Custom PCB1)

| Peripheral | Signal | GPIO | Notes |
|------------|--------|------|-------|
| **Shared SPI Bus** | SCLK | GPIO 14 | Clock shared by TFT, Touch, RFID, E-Paper |
| **Shared SPI Bus** | MOSI | GPIO 13 | Master-Out Slave-In shared line |
| **Shared SPI Bus** | MISO | GPIO 12 | Master-In Slave-Out shared line |
| **ST7796 TFT** | CS / DC / RST / BL | 9 / 4 / 15 / 11 | Chip Select, Data/Command, Reset, Backlight |
| **XPT2046 Touch** | CS / IRQ | 18 / 21 | Touch Chip Select, Pen Interrupt |
| **Waveshare E-Paper**| CS / DC / RST / BUSY | 10 / 16 / 17 / 8 | E-Paper Control Lines |
| **MFRC522 RFID** | SDA(CS) / RST | 47 / 48 | RFID Chip Select and Hardware Reset |
| **HX711 Weight Scale** | SCK / DOUT | 5 / 6 | Load Cell Clock and Data |
| **DHT22 Climate** | DATA | GPIO 2 | 10kΩ pull-up to 3.3V |
| **Chamber Heater** | GATE | GPIO 7 | N-Channel MOSFET Gate |
| **Chamber Fan** | GATE | GPIO 38 | 25 kHz PWM MOSFET Gate |
| **Status LED** | LED | GPIO 1 | Active-HIGH Indicator LED |

---

## 🚀 Building & Flashing

```bash
# 1. Clone repository
git clone https://github.com/Dakshankarthic/3Dprinter.git
cd 3Dprinter

# 2. Build firmware with PlatformIO
pio run

# 3. Upload to ESP32-S3
pio run --target upload

# 4. Open Serial Monitor (115200 baud)
pio device monitor
```

---

## 📚 Complete Documentation

For the full architectural breakdown, LCSC bill of materials, SPI multiplexing strategy, known issues history, and AI assistant rules, consult:
👉 **[`rule_book_dk.md`](./rule_book_dk.md)**
