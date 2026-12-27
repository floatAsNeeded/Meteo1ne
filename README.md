Meteo1ne Documentation & Public Examples

Public manuals, wiring notes, and standalone example sketches for the Meteo1ne solar LoRa weather and environment station.

## Hardware Architecture
- **Sensor nodes:** `ATmega328PB` + 32 kHz crystal in power-save mode (low-power anemometer and rain gauge sampling), I²C multiplexer with startup auto-detection, LoRa transceiver.
- **Display console:** ESP32 driving a 7.0-inch DWIN touchscreen (dynamic weather backgrounds, built-in BMP390, microSD logging, 5V USB-C with 18650 backup, or headless gateway mode).

## Links & Docs
- **Configurations & At-Cost Pricing:** [CONFIGURATIONS.md](./CONFIGURATIONS.md)
- **User Manual:** [docs/MANUAL.md](./docs/MANUAL.md)
- **Live Dashboard:** [Meteo1ne Dashboard](https://meteostazione-77b29.web.app/dashboard.html?deviceId=24DCC34CAA58)
- **Live Weather Networks:** [LineaMeteo](https://www.lineameteo.it/stazioni.php?id=1484) · [Weather Underground](https://www.wunderground.com/dashboard/pws/IGUALD16) · [Weathercloud](https://app.weathercloud.net/d5602915664#profile) · [PWSweather](https://www.pwsweather.com/station/pws/FLAMINIASTAZIONE) · [WOW](https://wow.meteo.be/en/?id=019bc613-1036-73e5-9435-16d57fca45a2&lang=en&zoomLevel=13&lat=43.239649&long=12.774698)

## Contact & Orders
Email `lineameteostazione@gmail.com` with your region/frequency band (`EU 868`, `AU/US 915`, etc.) and desired nodes.

Repository structure

• docs/manual.md and docs/Meteo1ne-Manual.pdf — Main Meteo1ne user manual (outdoor unit, 7.0-inch LCD / 7.5-inch E-ink console, wiring, LoRa settings, app setup, and specifications)
• docs/indoor-monitor-manual.md — Separate guide for the 2.7-inch E-ink indoor monitor (ESP32, SHT40, SX1276)
• examples/ — Standalone Arduino helper sketches (such as calcSunriseSunset())
• THIRD-PARTY-NOTICES.txt — UI design attribution, Flaticon icon credits, and third-party open-source library notices

Licensing

This repository uses separate licenses by folder:
• Documentation (docs/ and original photos/diagrams): Licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).
• Example code (examples/): Licensed under the MIT License.
• Third-party assets and libraries: Remain under their respective copyright holders and licenses listed in THIRD-PARTY-NOTICES.txt (including CC BY 4.0 UI elements and Flaticon Free License icons).
• Not included / All rights reserved: PCB schematics, Gerbers, BOMs, enclosure CAD/STL files, cloud backend rules, production firmware, and the Meteo1ne name/branding are proprietary and Copyright © 2026 [Eugenio Iaquinta]. All rights reserved.
See LICENSE for full terms.
