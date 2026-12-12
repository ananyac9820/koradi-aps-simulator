# Koradi 660 MW — Automatic Plant Startup (APS) Simulator

An interactive simulator of the Automatic Plant Startup and shutdown sequence of a 660 MW coal-fired unit, built from the break-point flow diagrams of the APS write-up.

**Live:** https://koradi-aps-simulator.vercel.app

## What it does
- 14 startup break points (APS prep → unit prep → LP/HP cleanup → boiler cold cleanup → furnace purge → light-off → turbine startup → sync → 20/30/50/75/100 % load) and 8 shutdown break points.
- APS IN / HOLD / OUT; optional operator confirmation at each step (turn off *Auto-confirm*).
- Live process values: MS pressure/temperature, turbine speed (400 RPM rub check, 800 RPM JOP stop, 2000 RPM soak, 2950 AOP stop), vacuum, DA pressure, feedwater temperature, bypass positions, mills and burners.
- Cold / warm / hot start modes with the document's soak and hold times.
- Dashboards: water/steam mimic, KPI tiles, equipment status, break-point progress, trend strips, reference cold-startup curve, event/alarm log, permissive checklists and a data table.

A full cold startup is ~946 simulated minutes; at 1200× it finishes in about 45 seconds.

## Running it
It is a single static file with no dependencies and no server — open `index.html` in any browser.

## Deploying
```
npx vercel@latest deploy --prod
```
