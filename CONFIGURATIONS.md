# Meteo1ne Configurations & Indicative Pricing

Approximate small-batch estimates only (excludes shipping).

| Bundle / Node | Key Details | Indicative Price |
| :--- | :--- | :--- |
| **Core Kit** | Outdoor sensor unit (with temp/humidity sensor) + 7.0-inch LCD console (USB-C, BMP390, microSD included) | ~€150 |
| **Headless Gateway** | Outdoor sensor unit + screenless LoRa-to-Wi-Fi receiver | ~€85 |
| **Indoor Node** | Comfort-face indoor temperature & humidity monitor | ~€35 |
| **Soil Node** | Dual-channel analog and RS485 soil moisture/temp probe | ~€45 |
| **Soil Extra (Single + Lux)** | Single analog soil probe + ambient lux sensor | ~€40 |

## Optional Sensors & Accessories

| Add-on | Description | Indicative Price |
| :--- | :--- | :--- |
| **Solar Radiation Shield** | Multi-plate passive radiation shield for accurate outdoor temp/humidity | ~€15 |
| **Misol Anemometer** | Wind speed and wind direction sensor (RJ11 plug-and-play) | ~€22 |
| **Misol Rain Gauge** | Self-emptying tipping bucket rain collector (RJ11 plug-and-play) | ~€22 |
| **Solar Radiation & UV Sensor** | Outdoor irradiance (W/m²) and UV index sensor module | ~€20 |

## LoRa DIP Switch Reference (EU 869.525 MHz & AU 915.255 MHz)

| A0 | A1 | LoRa Setting | Interval Mode | Packet Sent | On-Air Time | Duty Cycle |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | SF7 / BW125 | 40 s | SHORT (48 B) | 112.9 ms | 0.28% |
| 0 | 1 | SF9 / BW125 | 40 s | SHORT (48 B) | 353.3 ms | 0.88% |
| 1 | 0 | SF10 / BW125 | 120 s | MEDIUM (21 B / 74 B on 5th) | 411.6 ms / 903.2 ms | 0.42% avg (0.75% peak) |
| 1 | 1 | SF12 / BW62.5 | 600 s | LONG (73 B) | 7225.3 ms | 1.20% |

*Note: US operation (915.255 MHz, BW500): SF12 drops to 804.9 ms on-air time (0.134% duty cycle). Temperature & humidity are sampled every 20 s regardless of transmission interval.*

For availability or custom builds, email `lineameteostazione@gmail.com` with your region and node list.
