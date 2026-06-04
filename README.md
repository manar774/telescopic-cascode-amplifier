# Telescopic Cascode Differential Amplifier – TSMC 65nm CMOS

Full-custom design and simulation of a telescopic cascode CMOS differential amplifier in TSMC 65-nm technology targeting high gain and low power operation. The design uses the gm/ID methodology with simulation-based Lookup Tables (LUTs) to replace inaccurate square-law sizing in deep-submicron CMOS.

---

## Performance Summary

| Parameter | Target | Simulated | Notes |
|---|---|---|---|
| Voltage Gain (Avd) | ≥ 500 V/V | **619.7 V/V** | Nominal corner |
| Power Consumption | ≤ 3 mW | **93.93 µW** | Well below target |
| Bandwidth | — | **78.14 MHz** | −3dB frequency |
| Phase Margin | — | **41°** | Stable operation |
| Supply Voltage | 1.2 V | 1.2 V | TSMC 65nm |
| Tail Current (Iss) | ≤ 2.5 mA | 75.92 µA | |

### Monte Carlo (1000 samples)
| Parameter | Mean | Std Dev | Min Observed |
|---|---|---|---|
| Gain (Avd) | 619.5 V/V | 2.89 | 609 V/V |
| Power | 91.1 µW | 779.9 nW | — |

---

## Design Methodology — gm/ID Approach

The design uses simulation-driven gm/ID methodology instead of the classical square-law model, which fails in 65nm due to short-channel effects.

**Key steps:**
1. **LUT Generation** — DC sweeps extract gm/ID, gmro, and ID/W curves for NMOS and PMOS across L values from 0.1 µm to 1 µm
2. **Device Sizing** — Transistor lengths and widths chosen from LUTs to target specific inversion regions
3. **Global Scaling** — K = 0.4 applied to widths and currents to reduce power while preserving operating point (ro ∝ 1/ID improves with lower current)
4. **Bias Derivation** — VICM, Vb1, Vb2, Vb3, VOCM calculated analytically from device parameters
5. **Frequency Analysis** — Poles and zeros derived using Miller approximation and low-frequency resistance method

---

## Transistor Sizing (Final Design)

| Transistor | Role | L (µm) | W (µm) | gm (µS) | ro (kΩ) |
|---|---|---|---|---|---|
| M1, M2 | NMOS input pair | 0.15 | 5.355 | 693 | 37.6 |
| M3, M4 | NMOS cascode active load | 0.35 | 6.913 | 583.4 | 58.75 |
| M5, M6 | PMOS cascode active load | 0.44 | 25.93 | 586.2 | 69.6 |
| M7, M8 | PMOS current source | 0.50 | 29.61 | 578.4 | 57.27 |
| M9 | Tail current source | 1.00 | 6.879 | 587.2 | 39.5 |

**ID = 40 µA per branch, Iss = 80 µA**

---

## Bias Voltages

| Signal | Value |
|---|---|
| VDD | 1.2 V |
| VICM | 0.7 V |
| Vb1 | 0.95 V |
| Vb2 | 0.6 V |
| Vb3 | 0.8085 V |
| VOCM | 0.72 V |

---

## Frequency Response

| Pole | Frequency | Node |
|---|---|---|
| fp1 | 421.5 MHz | R1 = 2.98 kΩ |
| fp2 | 25.73 MHz | R2 = 864 kΩ (dominant) |
| fp3 | 206 MHz | R3 = 24.23 kΩ |
| fz1 | 99.4 GHz | Non-dominant zero |

**Dominant pole at fp2 = 25.73 MHz** sets the −3dB bandwidth. Simulated BW = 78.14 MHz (analytical = 166.5 MHz; deviation due to short-channel parasitics).

---

## Simulations Performed

- DC operating point — all transistors verified in saturation
- AC small-signal — gain and bandwidth extraction
- Phase margin — 41° confirms stable single-pole-dominant behavior
- Corner analysis (FF, SS, FS, SF) — gain fails FF corner (reduced ro in fast process)
- Monte Carlo (1000 runs) — gain yield ~60%, power 100% yield

---

## Project Structure

```
telescopic-cascode-amplifier/
├── cadence/               # Cadence Virtuoso project files (requires Virtuoso + TSMC 65nm PDK)
├── docs/
│   ├── project_report.pdf # Full report: LUT charts, schematics, simulation results, Monte Carlo
│   └── project_brief.pdf  # ECE 315 project specification
└── README.md
```

> **Note:** Cadence `.oa` schematic files require Cadence Virtuoso IC + TSMC 65nm PDK to open. All schematics, operating point results, AC plots, corner analysis, and Monte Carlo histograms are available in `docs/project_report.pdf`.

---

## Tools

- Cadence Virtuoso Schematic Editor
- Cadence Spectre Simulator (DC, AC, Monte Carlo, Corners)
- TSMC 65-nm CMOS PDK, 1.2 V supply

---

## Author

Manar Saber Abdelrahim  
Communication Systems Engineering — Ain Shams University & University of East London  
manarsaber372@gmail.com
