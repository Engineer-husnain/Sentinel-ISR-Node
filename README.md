# Sentinel ISR Node Rev 1.0
### 4-Layer Mixed-Signal RF & Seismic Sensor Acquisition PCB

## Project Overview

Sentinel ISR Node is an embedded seismic monitoring system designed to detect ground vibrations using geophones, process the acquired signals, and communicate data wirelessly through sub-GHz RF technology.

The board combines four-channel sensor acquisition, analog signal conditioning, wireless communication, battery monitoring, and power management into a compact 80 × 80 mm, 4-layer PCB.

## Key Features

- Four-channel geophone signal acquisition.
- Analog signal amplification and filtering.
- STM32WL55-based processing and sub-GHz RF communication.
- RF front-end with impedance-controlled routing.
- Battery fuel gauging and power management.
- Supercapacitor depassivation circuitry.
- 3-axis magnetometer sensing.
- SWD and UART debugging interfaces.

## Main Components

| Component | Function |
|---|---|
| STM32WL55JCI6 | Main microcontroller and RF communication |
| AD8237 | Instrumentation amplifier |
| OPA2333 | Analog signal conditioning and filtering |
| ADS1220 | 24-bit analog-to-digital converter |
| BGS13S4N9E6327 | RF antenna switch |
| NX3L1T3157 | RF switching |
| TPS62740 | Buck DC-DC converter |
| MAX17260 | Battery fuel gauge |
| TPS22919 | Load switch |
| MMC5983MA | 3-axis magnetometer |
| AO3400 | MOSFET for depassivation circuitry |

## PCB Specifications

- **Board Dimensions:** 80 × 80 mm
- **PCB Layers:** 4
- **PCB Material:** FR-4
- **Design Software:** EasyEDA Pro
- **Microcontroller Package:** STM32WL55 BGA
- **RF Routing:** 50Ω Coplanar Waveguide with Ground (CPWG)

### Layer Stack-up

| Layer | Purpose |
|---|---|
| L1 – Top | Components, RF and signal routing |
| L2 – Inner 1 | Continuous ground plane |
| L3 – Inner 2 | Power distribution and secondary signal routing |
| L4 – Bottom | Signal routing and ground copper |

## My Contributions

- Component placement and complete PCB layout.
- Four-layer stack-up planning.
- STM32 BGA fanout and routing.
- RF front-end placement and impedance-controlled CPWG routing.
- Analog signal routing for four geophone channels.
- Grounding and power distribution.
- Decoupling and signal-integrity considerations.
- Mechanical layout constraints and design verification.

## Design Gallery

The `Images` folder contains screenshots and visual references of the PCB design, including:

- Final 3D PCB views.
- Top and bottom copper routing.
- STM32 BGA fanout.
- RF routing.
- Overall PCB layout.

## Key Learning Outcomes

This project helped me develop practical experience in:

- RF PCB design and impedance-controlled routing.
- BGA fanout and breakout techniques.
- Mixed-signal PCB layout.
- Analog signal integrity and grounding.
- Power distribution and battery management.
- PCB design verification and troubleshooting.

## Tools & Technologies

**EasyEDA Pro | STM32WL55 | RF Design | CPWG | BGA Routing | Mixed-Signal PCB Design**

---

**Project Status:** PCB layout completed.

**Note:** This repository documents my PCB design work and learning experience. Manufacturing and hardware validation are not claimed unless separately documented.
