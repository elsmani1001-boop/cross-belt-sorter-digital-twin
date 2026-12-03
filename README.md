# Cross Belt Sorter – Digital Twin

Digital twin of an industrial **cross belt sorter**: a simulated sortation line
driven by a Siemens **S7-1500** PLC program written in **SCL** in **TIA Portal**.

> **Note:** The PLC source code is proprietary and is intentionally **not published**
> in this repository. This repo showcases the system, architecture and tooling only.
> An architecture walkthrough is available on request.

![Full line overview](01-full-line-overview.png)

## Demo

🎥 Video walkthrough: [Watch on YouTube](https://youtu.be/7oxS1RrZOIQ)

## Overview

Parcels enter from multiple induction lines, merge onto a main cross belt
conveyor made of individual carriers, and are discharged into the correct chute.
The simulation runs against a real PLC program in online mode, so every motor,
speed and chute command seen in the simulation comes from the controller.

## System at a glance

| Item | Detail |
|---|---|
| Sorter type | Cross belt (carrier-based) |
| Induction | 4 induction lines feeding the main conveyor |
| Outlets | 8 chutes (4 right, 4 left) |
| Main line length | 22.0 m |
| Carriers | 70 (pitch 0.600 m, closed loop ≈ 42 m) |
| Sorter speed | 1.20 m/s |
| Max theoretical throughput | 7,200 parcels/hour (all carriers occupied) |
| Assumed operating range | 5,400–6,120 parcels/hour (75–85% carrier occupancy) |
| Controller | Siemens S7-1500, CPU 1513-1 PN |
| Engineering tool | TIA Portal |
| Programming language | SCL |
| PLC interface | Carrier ID, carrier phase, actual speed, encoder ticks, encoder 100 mm pulse, home signal |
| PLC outputs | Main motor, main speed command, per-chute commands |

## Throughput

Capacity follows from the sorter speed and the carrier pitch (configuration parameters):

```
Carrier rate     = v_sorter / Carrier_Pitch
                 = 1.20 m/s / 0.600 m
                 = 2 carriers/s

Max throughput   = 2 carriers/s × 3600 s/h
                 = 7,200 parcels/hour   (every carrier occupied)

Operating range  = 7,200 × (0.75 to 0.85)
                 = 5,400 to 6,120 parcels/hour
```

The 7,200 parcels/hour figure is a theoretical design limit. The 75–85% carrier
occupancy used for the operating range is an assumption, not a measured value.
Running two or more of the four induction lines in parallel is intended to supply
the sorter at this rate.

## Program architecture

The control logic is **modular**, with one top-level function block called
from a cyclic interrupt (OB30), and sub-blocks for each responsibility:

```
OB30 (Cyclic interrupt)
 └── FB_SorterControl
      ├── Drive      – main conveyor motor and speed control
      ├── Tracking   – carrier tracking and travel distance
      └── Induction  – induction line control and parcel release
```

Chute outputs and diagnostics are exchanged through a central state data block.

## Features

- Modular function-block design (drive, tracking, induction)
- Carrier tracking based on carrier ID, phase and encoder feedback
- Multi-line induction onto a single sorter
- Per-chute discharge commands for 8 outlets
- Live validation using TIA Portal online monitoring

## Screenshots

| | |
|---|---|
| ![Cross belt and chutes](02-cross-belt-and-chutes.png) | ![Induction merge](03-induction-merge.png) |
| Carriers and chutes | Induction lines merging onto the main conveyor |
| ![Sorting in action](04-sorting-in-action.png) | ![Live monitoring](05-live-plc-monitoring.png) |
| Sorting in action | Live PLC values in online monitoring |

## Concept Visualization

Illustrative images showing how the simulated system could look in a real
facility. These are **concept visualizations, not photos of an installed system**.

![Concept 1](real-world-concept-01.jpg)
![Concept 2](real-world-concept-02.jpg)
![Concept 3](real-world-concept-03.jpg)

## Challenges

1. **Parcels not centered on the carrier at angled entry**
   Parcels drift and settle near the carrier edge or the divider instead of the center as they transfer from the angled induction conveyor.

2. **Synchronizing induction points and preventing parcel overlap**
   Multiple induction lines must be coordinated precisely with the continuously moving carriers, so a parcel is never released onto an occupied carrier or causes a collision.

3. **Discharge path deviation and friction at the chutes**
   Parcels do not always land in the middle of the chute opening on either side of the sorter, and they rub against side guides or stall at the transition edge.

4. **Tracking accuracy under speed changes**
   Keeping parcel and carrier positions accurate while the sorter speed changes, especially during start-up and stopping phases.

5. **Photoelectric sensor setup in the simulation**
   Tuning sensor dimensions and height, and aligning their detection zone with the parcel path so detection behaves realistically.

6. **Parcel slipping and rotation during the angular transfer**
   Parcels lose stability or change orientation as they move from the side induction belt onto the moving carrier surface.

## About

**Ahmad Elsamani** – Control & Automation Engineer
Open to opportunities in industrial automation and PLC programming.

🔗 LinkedIn: [linkedin.com/in/ahmed-salah-automation](https://www.linkedin.com/in/ahmed-salah-automation)

---
*Source code is proprietary and not published. Architecture walkthrough available on request.*
