# Water-Flow Sensor Interface Module

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
![KiCad](https://img.shields.io/badge/KiCad-EDA-blue.svg)

A 4-channel, opto-isolated interface board that adapts **5 V flow-meter sensors** to
the **24 V digital inputs** of an industrial PLC. Built for a smart-water-dispenser
retrofit, it lets the PLC count pulses from hall-effect flow sensors safely and
without ground coupling.

> 📷 **Board photo coming soon.** An interactive 3D render is included at
> [`modelos3D/mod_sensor_agua.glb`](./modelos3D/mod_sensor_agua.glb)
> (GitHub renders `.glb` in the browser — click to rotate).
>
> <!-- When you have a photo, drop it in docs/ and uncomment:
> ![Assembled board](docs/board-photo.jpg) -->

## Overview

The dispenser's flow meters output pulse trains at **5 V**, but the PLC's digital
inputs expect **24 V** logic and must stay galvanically isolated from field wiring.
This board bridges the two domains with one **PC817 optocoupler per channel**: the
sensor side drives the opto LED through a current-limiting resistor, and the PLC side
pulls a clean 24 V-referenced signal — with an indicator LED per channel for quick
visual confirmation that pulses are arriving.

Four independent channels let a single board service all of a machine's flow points.
Sensor inputs use keyed **JST-XH** connectors; power and PLC-side signals land on
**Phoenix-style terminal blocks** for field wiring.

This is the sensor-interface PCB referenced in the
[Smart Water Dispenser](https://tomasosp.github.io) portfolio project.

## Key Specs

| | |
|---|---|
| **Function** | 5 V → 24 V opto-isolated pulse interface |
| **Channels** | 4 (independent) |
| **Isolation** | Optocoupler per channel (PC817) |
| **Sensor input** | 5 V hall-effect flow meters, JST-XH 3-pin |
| **PLC output** | 24 V digital inputs |
| **Indication** | Status LED per channel |
| **Wiring** | Phoenix terminal blocks (power + signal) |
| **Construction** | Through-hole (THT), hand-solderable |

## Bill of Materials

| Ref(s) | Value | Qty | Notes |
|---|---|---:|---|
| U1–U4 | PC817 | 4 | Optocoupler, DIP-4 |
| R1, R3, R5, R7 | 3 kΩ | 4 | Opto LED current limit (sensor side) |
| R2, R4, R6, R8 | 100 kΩ | 4 | PLC-side pull |
| D1–D4 | LED | 4 | Per-channel status indicator |
| J2–J5 | JST-XH 3-pin | 4 | Flow-sensor inputs |
| J1 | Terminal block 2-pin | 1 | Supply |
| E1–E4 | Terminal block 2-pin | 4 | PLC-side signal out |

A machine-generated CSV is in [`docs/bom.csv`](./docs/bom.csv).

## Repository Layout

```
mod_sensor_agua.kicad_pro / .kicad_sch / .kicad_pcb   KiCad source (schematic + layout)
docs/water-flow-sensor-schematic.pdf                   Schematic (PDF)
docs/bom.csv                                            Bill of materials
fab/…-gerbers.zip                                       Gerbers + drill (fabrication)
modelos3D/mod_sensor_agua.glb                           Interactive 3D board render
```

## Manufacturing

The `fab/` folder contains a ready-to-send Gerber + drill package. Open the KiCad
project to regenerate outputs or modify the design (KiCad 8+).

## License

Hardware design files are released under
[**Creative Commons Attribution 4.0 International (CC BY 4.0)**](./LICENSE).
You may share and adapt the design, including commercially, as long as you give
appropriate credit.

---
*Designed by Tomás Ospina.*
