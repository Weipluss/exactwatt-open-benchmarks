# ExactWatt Open Home Backup & LiFePO4 Power Station Benchmarks

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Live Calculator](https://img.shields.io/badge/Calculator-exactwatt.com-22c55e)](https://exactwatt.com/)

Machine-readable appliance wattage tables (**72 US loads**), sizing formulas, and **24 verified portable power station benchmarks** (CC-BY-4.0) powering **[ExactWatt](https://exactwatt.com/)** across **116 canonical calculators, utility tools, budget guides, and head-to-head comparisons**.

- **Interactive Calculator:** https://exactwatt.com/
- **Appliance Wattage Chart (72 US Devices):** https://exactwatt.com/appliance-wattage-chart/
- **Solar Panel Wattage Calculator:** https://exactwatt.com/solar-panel-wattage-calculator/
- **How Many Watts to Run a House?:** https://exactwatt.com/how-many-watts-to-run-a-house/
- **Watts to Amps & Wh to Ah Converter:** https://exactwatt.com/watts-to-amps-calculator/
- **Battery Runtime & Solar Calculator:** https://exactwatt.com/battery-runtime-calculator/
- **Engineering Methodology:** https://exactwatt.com/methodology/
- **Live JSON & CSV Endpoints:** https://exactwatt.com/data/benchmarks.json | https://exactwatt.com/data/appliances.csv | https://exactwatt.com/data/stations.csv
- **LLM Context Index:** https://exactwatt.com/llms.txt | https://exactwatt.com/llms-full.txt

## Verified Sizing Formulas

- **Battery Capacity:** `Required_Battery_Wh = (Daily_Appliance_Wh * Backup_Days) / Efficiency_Factor`
  - Room temperature LiFePO4 AC conversion efficiency: `0.85`
  - Cold weather (`<40°F`) capacity derating: `0.80`
- **Inverter Headroom:** `1.2x` continuous buffer above peak simultaneous watts (plus motor startup floors for refrigerators/freezers, gas furnaces, boilers, sump pumps, well pumps, portable AC, and pellet stoves)
- **Outdoor Solar Derating:** `75%` real-world panel harvest x `85%` MPPT/battery charge efficiency (`63.75%` net stored yield) across US peak sun hour bands (`5.5h` SW/CA/TX, `4.5h` US avg, `3.5h` NE/PNW, `2.5h` stormy), plus a dynamic `1.25x to 1.65x` multi-day cloudy autonomy buffer for multi-day off-grid sizing
- **AC Inverter Idle Tare:** `15 to 30 W` continuous drain when 120V AC outlets remain active overnight

## Verified Power Station Matrix (24 Models)

| Station | Nominal | Usable (85% AC) | Continuous Output | Surge | Max Solar | UPS / Transfer | Weight |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [EcoFlow TRAIL 200 DC](https://exactwatt.com/starlink-mini-battery-pack/) | 192 Wh | DC only | 220 W DC | N/A | 110 W | Pure DC | 4.0 lbs |
| [BLUETTI Elite 30 V2](https://exactwatt.com/ecoflow-vs-bluetti/) | 288 Wh | ~245 Wh | 600 W AC | 1,500 W | 200 W | 10 ms | 9.5 lbs |
| [Jackery Explorer 600 Plus](https://exactwatt.com/jackery-vs-ecoflow/) | 632 Wh | ~537 Wh | 800 W AC | 1,600 W | 200 W | 20 ms | 16.1 lbs |
| [EcoFlow RIVER 2 Pro](https://exactwatt.com/ecoflow-river-2-pro-vs-bluetti-ac180/) | 768 Wh | ~653 Wh | 800 W AC | 1,600 W | 220 W | 30 ms | 17.2 lbs |
| [BLUETTI Elite 100 mini](https://exactwatt.com/bluetti-elite-100-mini-vs-elite-100-v2/) | 1,004.8 Wh | ~854 Wh | 700 W AC | 1,400 W (resistive) | 350 W | 10 ms | 23.6 lbs |
| [Anker SOLIX C1000 Gen 2](https://exactwatt.com/anker-solix-c1000-gen-2-vs-bluetti-elite-100-v2/) | 1,024 Wh | ~870 Wh | 2,000 W AC | 3,000 W | 600 W | 10 ms | 24.9 lbs |
| [BLUETTI Elite 100 V2](https://exactwatt.com/bluetti-elite-100-v2-vs-ecoflow-delta-3/) | 1,024 Wh | ~870 Wh | 1,800 W AC | 3,600 W | 1,000 W | 10 ms | 25.3 lbs |
| [EcoFlow DELTA 3 Classic](https://exactwatt.com/ecoflow-delta-3-classic-vs-bluetti-ac180/) | 1,024 Wh | ~870 Wh | 1,800 W AC | 3,600 W | 500 W | 10 ms | 26.6 lbs |
| [Jackery Explorer 1000 v2](https://exactwatt.com/ecoflow-delta-3-vs-jackery-1000-v2/) | 1,070 Wh | ~910 Wh | 1,500 W AC | 3,000 W | 400 W | 20 ms | 23.8 lbs |
| [BLUETTI AC180](https://exactwatt.com/ecoflow-river-2-pro-vs-bluetti-ac180/) | 1,152 Wh | ~979 Wh | 1,800 W AC | 2,700 W | 500 W | 20 ms | 35.2 lbs |
| [Jackery Explorer 2000 v2](https://exactwatt.com/jackery-vs-ecoflow/) | 2,042 Wh | ~1,736 Wh | 2,200 W AC | 4,400 W | 400 W | 20 ms | 39.5 lbs |
| [Anker SOLIX C2000 Gen 2](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-ac180/) | 2,048 Wh | ~1,741 Wh | 2,400 W AC | 4,000 W | 800 W | 10 ms | 41.7 lbs |
| [EcoFlow DELTA 2 Max](https://exactwatt.com/ecoflow-vs-bluetti/) | 2,048 Wh | ~1,741 Wh | 2,400 W AC | 4,800 W | 1,000 W | 30 ms | 50.7 lbs |
| [EcoFlow DELTA 3 Max](https://exactwatt.com/ecoflow-delta-3-max-vs-anker-solix-c2000-gen-2/) | 2,048 Wh | ~1,741 Wh | 2,400 W AC | 4,800 W | 500 W | 10 ms | 44.7 lbs |
| [EcoFlow DELTA 3 Max Plus](https://exactwatt.com/ecoflow-delta-3-max-vs-delta-3-max-plus/) | 2,048 Wh | ~1,741 Wh | 3,000 W AC | 6,000 W | 1,000 W | 10 ms | 48.7 lbs |
| [BLUETTI Elite 200 V2](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-elite-200-v2/) | 2,074 Wh | ~1,763 Wh | 2,600 W AC | 3,900 W | 1,000 W | 15 ms | 53.4 lbs |
| [BLUETTI Apex 300](https://exactwatt.com/jackery-homepower-3600-plus-vs-bluetti-apex-300/) | 2,765 Wh | ~2,350 Wh | 3,840 W AC | 7,680 W | 2,400 W | 0 ms | 83.8 lbs |
| [BLUETTI Elite 300](https://exactwatt.com/bluetti-elite-300-vs-jackery-homepower-3000/) | 3,014 Wh | ~2,562 Wh | 2,400 W AC | 4,800 W | 1,200 W | 10 ms | 58.0 lbs |
| [Jackery HomePower 3000](https://exactwatt.com/bluetti-elite-300-vs-jackery-homepower-3000/) | 3,072 Wh | ~2,611 Wh | 3,600 W AC | 7,200 W | 1,000 W | 20 ms | 59.5 lbs |
| [Jackery HomePower 3600 Plus](https://exactwatt.com/jackery-homepower-3600-plus-vs-bluetti-apex-300/) | 3,584 Wh | ~3,046 Wh | 3,600 W AC | 7,200 W | 1,000 W | <=10 ms | 76.1 lbs |
| [Anker SOLIX F3800 Plus](https://exactwatt.com/anker-solix-s5000-vs-f3800-plus/) | 3,840 Wh | ~3,264 Wh | 6,000 W AC | 9,000 W | 3,200 W | 20 ms | 135.6 lbs |
| [EcoFlow DELTA Pro 3](https://exactwatt.com/anker-solix-s5000-vs-ecoflow-delta-pro-3/) | 4,096 Wh | ~3,482 Wh | 4,000 W AC | 8,000 W | 2,600 W | 10 ms | 113.5 lbs |
| [Anker SOLIX S5000](https://exactwatt.com/anker-solix-s5000-vs-jackery-5000-plus/) | 5,024 Wh | ~4,270 Wh | 4,500 W AC | 8,000 W | 3,000 W | <=10 ms | 97.0 lbs |
| [Jackery Explorer 5000 Plus](https://exactwatt.com/anker-solix-s5000-vs-jackery-5000-plus/) | 5,040 Wh | ~4,284 Wh | 7,200 W AC | 14,400 W | 4,000 W | 0 ms Online / 20 ms | 134.5 lbs |

## Specialized US Backup Calculators & Budget Guides

- [CPAP Overnight Backup Calculator](https://exactwatt.com/cpap-power-station-calculator/)
- [Oxygen Concentrator Battery Backup Calculator](https://exactwatt.com/oxygen-concentrator-battery-backup/)
- [Aquarium Battery Backup Calculator](https://exactwatt.com/aquarium-battery-backup/)
- [Refrigerator Backup Power Calculator](https://exactwatt.com/refrigerator-backup-power/)
- [Chest Freezer Battery Backup Calculator](https://exactwatt.com/chest-freezer-battery-backup/)
- [Starlink Solar Sizing Calculator](https://exactwatt.com/starlink-solar-sizing/)
- [Starlink Mini Battery Pack Calculator](https://exactwatt.com/starlink-mini-battery-pack/)
- [Camping & RV Solar Generator Calculator](https://exactwatt.com/camping-solar-generator-calculator/)
- [RV Power Station & Solar Generator Calculator](https://exactwatt.com/rv-power-station-calculator/)
- [12V Diesel Heater Power Station Calculator](https://exactwatt.com/diesel-heater-power-station-calculator/)
- [Basement Sump Pump Backup Calculator](https://exactwatt.com/sump-pump-battery-backup/)
- [Well Pump Battery Backup Calculator (120V/240V)](https://exactwatt.com/well-pump-battery-backup/)
- [30A & 50A Transfer Switch Battery Calculator](https://exactwatt.com/transfer-switch-power-station-calculator/)
- [Gas Furnace Battery Backup Calculator](https://exactwatt.com/gas-furnace-battery-backup/)
- [Hydronic Boiler & Circulator Pump Calculator](https://exactwatt.com/boiler-battery-backup/)
- [Tankless Water Heater Battery Backup Calculator](https://exactwatt.com/tankless-water-heater-battery-backup/)
- [Rinnai & Navien Tankless Battery Backup Calculator](https://exactwatt.com/rinnai-tankless-water-heater-battery-backup/)
- [Pellet Stove Battery Backup Calculator](https://exactwatt.com/pellet-stove-battery-backup/)
- [Harman Pellet Stove Battery Backup Calculator](https://exactwatt.com/harman-pellet-stove-battery-backup/)
- [Pipe Heat Tape Battery Backup Calculator](https://exactwatt.com/pipe-heat-tape-battery-backup/)
- [Portable AC Power Station Calculator](https://exactwatt.com/portable-ac-power-station-calculator/)
- [Space Heater Battery Backup Calculator (Reality Check)](https://exactwatt.com/space-heater-battery-backup/)
- [Home Office UPS Backup Calculator](https://exactwatt.com/home-office-ups-backup-calculator/)
- [TV, PS5 & Gaming PC UPS Backup Calculator](https://exactwatt.com/gaming-pc-tv-wattage-ups-backup/)
- [Wi-Fi Router & Fiber ONT Battery Backup Calculator](https://exactwatt.com/wifi-router-battery-backup/)
- [Mini Fridge Wattage & Battery Backup Calculator](https://exactwatt.com/mini-fridge-wattage-battery-backup/)
- [Dehumidifier Wattage & Battery Backup Calculator](https://exactwatt.com/dehumidifier-wattage-battery-backup/)
- [Heated Blanket Wattage & Battery Backup Calculator](https://exactwatt.com/heated-blanket-wattage-battery-backup/)
- [Window AC Wattage & Battery Backup Calculator](https://exactwatt.com/window-ac-wattage-battery-backup/)
- [Box, Ceiling & 12V Camp Fan Wattage Calculator](https://exactwatt.com/fan-wattage-battery-backup/)
- [Washing Machine, Dryer & Dishwasher Wattage Calculator](https://exactwatt.com/washing-machine-wattage-battery-backup/)
- [Hair Dryer Wattage & Inverter Sizing Calculator](https://exactwatt.com/hair-dryer-wattage-battery-backup/)
- [Microwave Wattage & Battery Backup Calculator](https://exactwatt.com/microwave-wattage-battery-backup/)
- [Coffee Maker & Keurig Wattage Calculator](https://exactwatt.com/coffee-maker-wattage-battery-backup/)
- [Toaster & Toaster Oven Wattage Calculator](https://exactwatt.com/toaster-wattage-battery-backup/)
- [Instant Pot & Rice Cooker Wattage Calculator](https://exactwatt.com/instant-pot-wattage-battery-backup/)
- [Crock Pot & Slow Cooker Wattage Calculator](https://exactwatt.com/crock-pot-wattage-battery-backup/)
- [Air Fryer, Toaster Oven & Induction Wattage Calculator](https://exactwatt.com/air-fryer-wattage-battery-backup/)
- [Apartment Portable Power Station Sizing](https://exactwatt.com/apartment-portable-power-station/)
- [Garage Door Opener Battery Backup Calculator](https://exactwatt.com/garage-door-opener-battery-backup/)
- [Clothes Dryer Wattage & Battery Backup Calculator](https://exactwatt.com/clothes-dryer-wattage-battery-backup/)
- [Dishwasher Wattage & Battery Backup Calculator](https://exactwatt.com/dishwasher-wattage-battery-backup/)
- [Electric Kettle Wattage & Battery Backup Calculator](https://exactwatt.com/electric-kettle-wattage-battery-backup/)
- [Hot Plate & Electric Skillet Wattage Calculator](https://exactwatt.com/hot-plate-electric-skillet-wattage/)
- [Blender Wattage & Battery Backup Calculator](https://exactwatt.com/blender-wattage-battery-backup/)
- [Pellet Grill & Traeger Battery Backup Calculator](https://exactwatt.com/pellet-grill-traeger-battery-backup/)
- [Projector Wattage & Battery Backup Calculator](https://exactwatt.com/projector-wattage-battery-backup/)
- [Security Camera & PoE NVR Battery Backup Calculator](https://exactwatt.com/security-camera-battery-backup/)
- [Generator Wattage Calculator](https://exactwatt.com/generator-wattage-calculator/)
- [Electricity Cost Calculator (kWh)](https://exactwatt.com/electricity-cost-calculator/)
- [Inverter Size Calculator (Watts & Surge)](https://exactwatt.com/inverter-size-calculator/)
- [Battery Charge Time Calculator (AC & Solar)](https://exactwatt.com/battery-charge-time-calculator/)
- [LiFePO4 Battery Voltage Chart (12V, 24V, 48V)](https://exactwatt.com/lifepo4-battery-voltage-chart/)
- [12V Wire Size Calculator (AWG & Voltage Drop)](https://exactwatt.com/12v-wire-size-calculator/)
- [TV Wattage & Battery Backup Calculator](https://exactwatt.com/tv-wattage-battery-backup/)
- [Laptop Wattage & Battery Backup Calculator](https://exactwatt.com/laptop-wattage-battery-backup/)
- [3D Printer Battery Backup & UPS Calculator](https://exactwatt.com/3d-printer-battery-backup-ups/)
- [Electric Oven & Stove Wattage Calculator (240V)](https://exactwatt.com/electric-oven-stove-wattage/)
- [Heat Pump & Central AC Wattage Calculator (240V)](https://exactwatt.com/heat-pump-central-ac-wattage/)
- [Electric Water Heater Wattage Calculator (240V)](https://exactwatt.com/electric-water-heater-wattage/)
- Budget Guides: [Under $300](https://exactwatt.com/under-300/) | [Under $500](https://exactwatt.com/under-500/) | [Under $1,000](https://exactwatt.com/under-1000/) | [Under $2,000](https://exactwatt.com/under-2000/)

## Model & Brand Comparisons (39 Guides)

- Brand Hubs: [BLUETTI vs EcoFlow vs Jackery](https://exactwatt.com/bluetti-vs-ecoflow-vs-jackery/) | [EcoFlow vs BLUETTI](https://exactwatt.com/ecoflow-vs-bluetti/) | [Jackery vs EcoFlow](https://exactwatt.com/jackery-vs-ecoflow/) | [BLUETTI vs Jackery](https://exactwatt.com/bluetti-vs-jackery/) | [Anker SOLIX vs Jackery](https://exactwatt.com/anker-vs-jackery/) | [Anker SOLIX vs EcoFlow](https://exactwatt.com/anker-vs-ecoflow/) | [Anker SOLIX vs BLUETTI](https://exactwatt.com/anker-vs-bluetti/)
- [EcoFlow RIVER 2 Pro vs BLUETTI AC180](https://exactwatt.com/ecoflow-river-2-pro-vs-bluetti-ac180/)
- [EcoFlow DELTA 3 Classic vs BLUETTI AC180](https://exactwatt.com/ecoflow-delta-3-classic-vs-bluetti-ac180/)
- [BLUETTI AC180 vs BLUETTI Elite 100 V2](https://exactwatt.com/bluetti-ac180-vs-elite-100-v2/)
- [BLUETTI Elite 100 V2 vs EcoFlow DELTA 3](https://exactwatt.com/bluetti-elite-100-v2-vs-ecoflow-delta-3/)
- [BLUETTI Elite 100 mini vs BLUETTI Elite 100 V2](https://exactwatt.com/bluetti-elite-100-mini-vs-elite-100-v2/)
- [Anker SOLIX C1000 Gen 2 vs BLUETTI Elite 100 V2](https://exactwatt.com/anker-solix-c1000-gen-2-vs-bluetti-elite-100-v2/)
- [Anker SOLIX C1000 Gen 2 vs EcoFlow DELTA 3 Classic](https://exactwatt.com/anker-solix-c1000-gen-2-vs-ecoflow-delta-3/)
- [EcoFlow DELTA 3 vs Jackery Explorer 1000 v2](https://exactwatt.com/ecoflow-delta-3-vs-jackery-1000-v2/)
- [Jackery Explorer 1000 v2 vs BLUETTI AC180](https://exactwatt.com/jackery-1000-v2-vs-bluetti-ac180/)
- [Anker SOLIX C1000 Gen 2 vs Jackery Explorer 1000 v2](https://exactwatt.com/anker-solix-c1000-gen-2-vs-jackery-1000-v2/)
- [Anker SOLIX C2000 Gen 2 vs Anker SOLIX C1000 Gen 2](https://exactwatt.com/anker-solix-c2000-gen-2-vs-c1000-gen-2/)
- [BLUETTI Elite 100 V2 vs BLUETTI Elite 200 V2](https://exactwatt.com/bluetti-elite-100-v2-vs-elite-200-v2/)
- [Anker SOLIX C2000 Gen 2 vs BLUETTI AC180](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-ac180/)
- [Anker SOLIX C2000 Gen 2 vs BLUETTI Elite 200 V2](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-elite-200-v2/)
- [Anker SOLIX C2000 Gen 2 vs EcoFlow DELTA 2 Max](https://exactwatt.com/anker-solix-c2000-gen-2-vs-ecoflow-delta-2-max/)
- [EcoFlow DELTA 2 Max vs BLUETTI Elite 200 V2](https://exactwatt.com/ecoflow-delta-2-max-vs-bluetti-elite-200-v2/)
- [EcoFlow DELTA 2 Max vs EcoFlow DELTA 3 Max](https://exactwatt.com/ecoflow-delta-2-max-vs-delta-3-max/)
- [EcoFlow DELTA 3 Max vs EcoFlow DELTA 3 Max Plus](https://exactwatt.com/ecoflow-delta-3-max-vs-delta-3-max-plus/)
- [EcoFlow DELTA 3 Max vs Anker SOLIX C2000 Gen 2](https://exactwatt.com/ecoflow-delta-3-max-vs-anker-solix-c2000-gen-2/)
- [EcoFlow DELTA 3 Max Plus vs Anker SOLIX C2000 Gen 2](https://exactwatt.com/ecoflow-delta-3-max-plus-vs-anker-solix-c2000-gen-2/)
- [EcoFlow DELTA 3 Max vs BLUETTI Elite 200 V2](https://exactwatt.com/ecoflow-delta-3-max-vs-bluetti-elite-200-v2/)
- [EcoFlow DELTA 3 Max vs Jackery Explorer 2000 v2](https://exactwatt.com/ecoflow-delta-3-max-vs-jackery-2000-v2/)
- [Jackery Explorer 2000 v2 vs Anker SOLIX C2000 Gen 2](https://exactwatt.com/jackery-2000-v2-vs-anker-solix-c2000-gen-2/)
- [BLUETTI Elite 200 V2 vs BLUETTI Elite 300](https://exactwatt.com/bluetti-elite-200-v2-vs-elite-300/)
- [Anker SOLIX C2000 Gen 2 vs BLUETTI Elite 300](https://exactwatt.com/anker-solix-c2000-gen-2-vs-bluetti-elite-300/)
- [BLUETTI Elite 300 vs Jackery HomePower 3000](https://exactwatt.com/bluetti-elite-300-vs-jackery-homepower-3000/)
- [Jackery HomePower 3000 vs HomePower 3600 Plus](https://exactwatt.com/jackery-homepower-3000-vs-3600-plus/)
- [BLUETTI Elite 300 vs BLUETTI Apex 300](https://exactwatt.com/bluetti-elite-300-vs-apex-300/)
- [Jackery HomePower 3600 Plus vs BLUETTI Apex 300](https://exactwatt.com/jackery-homepower-3600-plus-vs-bluetti-apex-300/)
- [Anker SOLIX S5000 vs Jackery Explorer 5000 Plus](https://exactwatt.com/anker-solix-s5000-vs-jackery-5000-plus/)
- [Anker SOLIX S5000 vs EcoFlow DELTA Pro 3](https://exactwatt.com/anker-solix-s5000-vs-ecoflow-delta-pro-3/)
- [Anker SOLIX S5000 vs Anker SOLIX F3800 Plus](https://exactwatt.com/anker-solix-s5000-vs-f3800-plus/)

## Attribution

Licensed under **CC BY 4.0**. If you use `benchmarks.json` in an article, notebook, or sizing tool, please link back to [ExactWatt Sizing Methodology](https://exactwatt.com/methodology/).
