# Meteo1ne Configurations & Indicative Pricing

Approximate small-batch estimates only (excludes shipping). Batteries are not included or shipped (antennas are included where applicable), and all units are pre-assembled and tested before dispatch.

| Bundle / Node | Key Details | Indicative Price |
| :--- | :--- | :--- |
| Core Kit | Outdoor unit + 7.0-inch LCD console (USB-C, BMP390, microSD) | ~€150 |
| Headless Gateway | Outdoor unit + screenless receiver (USB-C, BMP390, microSD) | ~€95 |
| Indoor Node | Comfort-face monitor | ~€30 |
| Soil Node (Full) | Base soil node + 1× Analog probe + 1× Full RS485 probe (Temp/Hum/EC/pH) | ~€60 |
| Soil Extra (Single + Lux) | Base soil node + 1× Analog soil probe + ambient lux sensor | ~€40 |

## Outdoor Sensors & Accessories (Optional Add-ons)

| Sensor / Accessory | Tier / IC | Key Details | Indicative Price |
| :--- | :--- | :--- | :--- |
| **Solar Radiation & UV** | Accessory | Irradiance (W/m²) & UV index sensor | ~€20 |
| **Temp & Humidity (Basic)** | Basic (`SHT40`) | RJ11 probe (±0.2 °C, ±1.8% RH) | ~€10 |
| **Temp & Humidity (Medium)** | Medium (`SHT41`) | RJ11 probe (±0.2 °C, ±1.8% RH, tighter spec) | ~€15 |
| **Temp & Humidity (Pro)** | Pro (`SHT45` / `HDC3022`) | High-accuracy RJ11 probe (±0.1 °C, ±0.5–1.0% RH) | ~€25 |
| **Precision Temp Probe** | Pro (`TMP117`) | High-accuracy digital temperature probe (±0.1 °C) | ~€15 |
| **Ultra-Precision Temp Probe** | Pro+ (`TMP119`) | Laboratory-grade temperature probe (±0.08 °C) | ~€20 |
| **Solar Radiation Shield** | Accessory | Multi-plate passive radiation shield | ~€15 |
| **Misol Anemometer** | Accessory | Wind speed & direction sensor (RJ11) | ~€25 |
| **Misol Rain Gauge** | Accessory | Tipping bucket rain collector (RJ11) | ~€25 |
| **Analog Soil Moisture** | Soil (Analog) | Capacitive / analog soil moisture probe | €15 |
| **RS485 Soil Probe (T/H)** | Soil (RS485) | Industrial RS485 soil temperature & moisture probe | €15 |
| **RS485 Soil Probe (Full)** | Soil (RS485 Pro) | Industrial RS485 soil moisture, temp, EC & pH probe | €30 |

## LoRa DIP Switch Reference (EU 869.525 MHz & AU 915.255 MHz)

*Active-low DIP logic: switch **ON** pulls the pin **LOW (0)**; switch **OFF** leaves it **HIGH (1)**.*

| A0 | A1 | LoRa Setting | Interval Mode | Packet Sent | On-Air Time | Duty Cycle |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | SF7 / BW125 | 40 s | SHORT (48 B) | 112.9 ms | 0.28% |
| 0 | 1 | SF9 / BW125 | 40 s | SHORT (48 B) | 353.3 ms | 0.88% |
| 1 | 0 | SF10 / BW125 | 120 s | MEDIUM (21 B / 74 B on 5th) | 411.6 ms / 903.2 ms | 0.42% avg (0.75% peak) |
| 1 | 1 | SF12 / BW62.5 | 600 s | LONG (73 B) | 7225.3 ms | 1.20% |

*US 915.255 MHz / BW500 note: SF12 is ~804.9 ms on-air time (0.134% duty cycle). Temp/humidity sampling runs every 20 s.*

For batch availability or custom builds, email `lineameteostazione@gmail.com`.

