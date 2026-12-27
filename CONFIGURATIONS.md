# Meteo1ne Configurations & Indicative Pricing

Approximate small-batch estimates only (excludes shipping, taxes, VAT/import fees, and optional 18650/AAA cells).

| Bundle / Node | Key Details | Indicative Price |
| :--- | :--- | :--- |
| Core Kit | Outdoor unit + 7.0-inch LCD console (5V USB-C, 18650 backup, BMP390, microSD) | ~€[XXX]–€[XXX] |
| Headless Gateway | Outdoor unit + screenless receiver | ~€[XXX]–€[XXX] |
| Indoor Node | Comfort-face monitor  | ~€[XX]–€[XX] |
| Soil Node | Analog and RS485 probe | ~€[XX]–€[XX] |
| Soil Extra (Single + Lux) | Single analog soil probe + lux sensor | ~€[XX]–€[XX] |

## LoRa DIP Switch Reference (EU 869.525 MHz & AU 915.255 MHz)

| A0 | A1 | LoRa Setting | Interval Mode | Packet Sent | On-Air Time | Duty Cycle |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | SF7 / BW125 | 40 s | SHORT (48 B) | 112.9 ms | 0.28% |
| 0 | 1 | SF9 / BW125 | 40 s | SHORT (48 B) | 353.3 ms | 0.88% |
| 1 | 0 | SF10 / BW125 | 120 s | MEDIUM (21 B / 74 B on 5th) | 411.6 ms / 903.2 ms | 0.42% avg (0.75% peak) |
| 1 | 1 | SF12 / BW62.5 | 600 s | LONG (73 B) | 7225.3 ms | 1.20% |

*Note: US operation (915.255 MHz, BW500): SF12 drops to 804.9 ms on-air time (0.134% duty cycle). Temperature & humidity are sampled every 20 s regardless of transmission interval.*

For availability or custom builds, email `lineameteostazione@gmail.com` with your region and node list.
