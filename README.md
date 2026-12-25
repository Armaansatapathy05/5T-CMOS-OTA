# 5-Transistor CMOS Operational Transconductance Amplifier (5T OTA)
**5-Transistor CMOS Operational Transconductance Amplifier (OTA)** designed in **250 nm CMOS technology** using **Tanner T-Spice**. Transistor sizing was performed using the **gm/ID methodology** with **gm/ID lookup tables**, followed by schematic-level optimization and validation through DC, AC, and transient simulations.

---

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Technology | 250 nm CMOS (BSIM3) |
| Supply Voltage | 2.5 V |
| Load Capacitance | 10 pF |
| Bias Current | 50 µA |
| Bias Circuit | NMOS diode-connected current mirror |

---

## Transistor Dimensions

| Device | Function | W/L (µm/µm) |
|--------|----------|-------------|
| M1, M2 | NMOS Differential Pair | 10 / 1 |
| M3, M4 | PMOS Active Load | 70 / 0.825 |
| M5 | NMOS Tail Current Source | 13 / 1 |
| M6 | NMOS Bias Transistor | 13 / 1 |

---

## Performance Summary

| Parameter | Measured Value |
|-----------|----------------|
| Differential Gain (Ad) | 37.39 dB |
| Common Mode Gain (Acm) | -45.29 dB |
| CMRR | 82.68 dB |
| Unity Gain Bandwidth | 4.8 MHz |
| Phase Margin | 88.8° |
| Slew Rate |  V/µs |
| ICMR | 0.80 V – 2.30 V |
| Output Swing | 0.75 V – 2.35 V |

---

## Simulations Performed

- DC Operating Point
- DC Transfer Characteristics
- AC Frequency Response
- Phase Margin Analysis
- Slew Rate Analysis
- CMRR Analysis
- ICMR Analysis
- Output Swing Analysis


## Tools Used

- Tanner EDA
- T-Spice
- gm/ID Lookup 

---

## Author
Armaan Satapathy
