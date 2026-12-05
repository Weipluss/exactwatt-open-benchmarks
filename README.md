# ExactWatt Open Home Backup & LiFePO4 Power Station Benchmarks

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Live Calculator](https://img.shields.io/badge/Calculator-exactwatt.com-22c55e)](https://exactwatt.com/)

Machine-readable appliance wattage tables, sizing formulas, and **11 verified portable power station benchmarks** (CC-BY-4.0) powering **[ExactWatt](https://exactwatt.com/)**.

- **Interactive Calculator:** https://exactwatt.com/
- **Engineering Methodology:** https://exactwatt.com/methodology/
- **Live JSON Endpoint:** https://exactwatt.com/data/benchmarks.json
- **LLM Context Index:** https://exactwatt.com/llms.txt

## Verified Sizing Formulas

- **Battery Capacity:** `Required_Battery_Wh = (Daily_Appliance_Wh * Backup_Days) / Efficiency_Factor`
  - Room temperature LiFePO4 AC conversion efficiency: `0.85`
  - Cold weather (`<40°F`) capacity derating: `0.80`
- **Inverter Headroom:** `1.2x` continuous buffer above peak simultaneous watts (plus motor startup floors for refrigerators/freezers, gas furnaces, sump pumps, portable AC, and pellet stoves)
- **Outdoor Solar Derating:** `75%` real-world output across US peak sun hour bands (`5.5h` SW/CA/TX, `4.5h` US avg, `3.5h` NE/PNW, `2.5h` stormy)
- **AC Inverter Idle Tare:** `15–30 W` continuous drain when 120V AC outlets remain active overnight

## Verified Power Station Matrix (11 Models)

| Station | Nominal | Usable (85% AC) | Continuous Output | Surge | Max Solar | UPS / Transfer | Weight |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [EcoFlow TRAIL 200 DC](https://exactwatt.com/starlink-solar-sizing/) | 192 Wh | DC only | 220 W DC | — | — | Pure DC | — |
| [BLUETTI Elite 30 V2](https://exactwatt.com/ecoflow-vs-bluetti/) | 288 Wh | ~245 Wh | 600 W AC | 1,500 W | 200 W | 10 ms | 9.5 lbs |
| [Jackery Explorer 600 Plus](https://exactwatt.com/jackery-vs-ecoflow/) | 632 Wh | ~537 Wh | 800 W AC | 1,600 W | 200 W | 20 ms | 16.1 lbs |
| [EcoFlow RIVER 2 Pro](https://exactwatt.com/ecoflow-river-2-pro-vs-bluetti-ac180/) | 768 Wh | ~653 Wh | 800 W AC | 1,600 W | 220 W | 30 ms | 17.2 lbs |
| [EcoFlow DELTA 3 Classic](https://exactwatt.com/ecoflow-delta-3-classic-vs-bluetti-ac180/) | 1,024 Wh | ~870 Wh | 1,800 W AC | 3,600 W | 500 W | 10 ms | 26.6 lbs |
| [Jackery Explorer 1000 v2](https://exactwatt.com/ecoflow-delta-3-vs-jackery-1000-v2/) | 1,070 Wh | ~910 Wh | 1,500 W AC | 3,000 W | 400 W | 20 ms | 23.8 lbs |
| [BLUETTI AC180](https://exactwatt.com/ecoflow-river-2-pro-vs-bluetti-ac180/) | 1,152 Wh | ~979 Wh | 1,800 W AC | 2,700 W | 500 W | 20 ms | 35.2 lbs |
| [Anker SOLIX C2000 Gen 2](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-ac180/) | 2,048 Wh | ~1,741 Wh | 2,400 W AC | 4,000 W | 800 W | 10 ms | 41.7 lbs |
| [Jackery Explorer 2000 v2](https://exactwatt.com/jackery-vs-ecoflow/) | 2,042 Wh | ~1,736 Wh | 2,200 W AC | 4,400 W | 400 W | 20 ms | 39.5 lbs |
| [EcoFlow DELTA 2 Max](https://exactwatt.com/ecoflow-vs-bluetti/) | 2,048 Wh | ~1,741 Wh | 2,400 W AC | 4,800 W | 1,000 W | 30 ms | 50.7 lbs |
| [BLUETTI Elite 200 V2](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-elite-200-v2/) | 2,074 Wh | ~1,763 Wh | 2,600 W AC | 3,900 W | 1,000 W | 15 ms | 53.4 lbs |

## Specialized US Backup Calculators

- [CPAP Overnight Backup Calculator](https://exactwatt.com/cpap-power-station-calculator/)
- [Refrigerator Backup Power Calculator](https://exactwatt.com/refrigerator-backup-power/)
- [Chest Freezer Battery Backup Calculator](https://exactwatt.com/chest-freezer-battery-backup/)
- [Starlink Solar Sizing Calculator](https://exactwatt.com/starlink-solar-sizing/)
- [Camping & RV Solar Generator Calculator](https://exactwatt.com/camping-solar-generator-calculator/)
- [Basement Sump Pump Backup Calculator](https://exactwatt.com/sump-pump-battery-backup/)
- [Gas Furnace Battery Backup Calculator](https://exactwatt.com/gas-furnace-battery-backup/)
- [Pellet Stove Battery Backup Calculator](https://exactwatt.com/pellet-stove-battery-backup/)
- [Portable AC & Space Heater Calculator](https://exactwatt.com/portable-ac-power-station-calculator/)
- [Home Office UPS Backup Calculator](https://exactwatt.com/home-office-ups-backup-calculator/)

## Attribution

Licensed under **CC BY 4.0**. If you use `benchmarks.json` in an article, notebook, or sizing tool, please link back to [ExactWatt Sizing Methodology](https://exactwatt.com/methodology/).
