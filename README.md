# Meteo1ne Documentation & Public Examples

Public manuals, wiring notes, and standalone example sketches for the **Meteo1ne** solar LoRa weather and environment station.

## Hardware Architecture
- **Sensor nodes:** `ATmega328PB` + 32 kHz crystal in power-save mode (low-power anemometer and rain gauge sampling), I²C multiplexer with startup auto-detection, and LoRa transceiver.
- **Display console:** ESP32 driving a 7.0-inch DWIN touchscreen with dynamic weather backgrounds, built-in BMP390, microSD logging, and 5V USB-C power with 18650 backup (also supports headless gateway mode; 7.5-inch E-ink planned).

## Live Demos & Weather Networks
- **Dashboard:** [Meteo1ne Live Dashboard](https://meteostazione-77b29.web.app/dashboard.html?deviceId=24DCC34CAA58)
- **Weather networks:** [LineaMeteo](https://www.lineameteo.it/stazioni.php?id=1484) · [Weather Underground](https://www.wunderground.com/dashboard/pws/IGUALD16) · [Weathercloud](https://app.weathercloud.net/d5602915664#profile) · [PWSweather](https://www.pwsweather.com/station/pws/FLAMINIASTAZIONE) · [WOW](https://wow.meteo.be/en/?id=019bc613-1036-73e5-9435-16d57fca45a2&lang=en&zoomLevel=13&lat=43.239649&long=12.774698)

## Configurations, Pricing & Manuals
- **Configurations & at-cost pricing:** [CONFIGURATIONS.md](./CONFIGURATIONS.md)
- **Main user manual (live published Google Doc, read-only):** [Meteo1ne Manual](https://docs.google.com/document/d/e/2PACX-1vTLDYBmJD55xmRAHuDE9bUFifxcTM8mpz2TZWeevLam3knLzw3nBcg_acQh1zHMfaiDZ0ctZ2GWH7F2/pub)
- **Indoor monitor manual:** [docs/indoor-monitor-manual.md](./docs/indoor-monitor-manual.md)

## Repository Structure
- `CONFIGURATIONS.md` — Node bundles, indicative at-cost pricing, and LoRa frequency/DIP references.
- `docs/indoor-monitor-manual.md` — Guide for the 2.7-inch E-ink indoor monitor (`ESP32`, `SHT40`, `SX1276`).
- `docs/Meteo1ne-Manual.pdf` — Optional release snapshot of the main manual (if retained).
- `examples/` — Standalone Arduino helper sketches (such as `calcSunriseSunset()`).
- `THIRD-PARTY-NOTICES.txt` — UI attribution, Flaticon icon credits, and third-party library notices.

## Contact & Orders
Email `lineameteostazione@gmail.com` with your region/frequency band (`EU 868`, `AU/US 915`, etc.) and desired nodes.

## Licensing
This repository uses separate licenses by scope (see [LICENSE](./LICENSE) for full terms):
- **Documentation & original media** (manuals, photos, diagrams): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Example code** (`examples/`): MIT License.
- **Third-party assets & libraries:** Governed by their respective holders in `THIRD-PARTY-NOTICES.txt` (including CC BY 4.0 UI elements and Flaticon Free License icons).
- **Proprietary / all rights reserved:** PCB schematics, Gerbers, BOMs, enclosure CAD/STL files, cloud backend rules, production firmware, and Meteo1ne branding are Copyright © 2026 Eugenio Iaquinta. All rights reserved.

