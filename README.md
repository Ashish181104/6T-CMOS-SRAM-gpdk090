<p align="center"><img src="docs/images/banner.png" alt="6T CMOS SRAM Cell in 90 nm CMOS" width="100%"></p>

# 6T CMOS SRAM Cell in 90 nm CMOS (`gpdk090`)

![PDK](https://img.shields.io/badge/PDK-gpdk090%2090nm-1e7a72)
![Simulator](https://img.shields.io/badge/EDA-Cadence%20Virtuoso%20%2B%20Spectre-2f5d9e)
![Supply](https://img.shields.io/badge/VDD-1.8%20V-blue)
![Hold SNM](https://img.shields.io/badge/Hold%20SNM-0.40%20V%20%7C%2022%25%20VDD-brightgreen)
![Peak Power](https://img.shields.io/badge/Peak%20DC%20Power-148%20uW-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A transistor-level **6-Transistor (6T) CMOS Static Random-Access Memory (SRAM) cell** designed, simulated, and characterized in **Cadence Virtuoso (`gpdk090`)** using ADE L / Spectre. The project covers full **Read/Write/Hold transient verification**, **DC Voltage Transfer Characteristics (VTC)**, **Static Noise Margin (SNM)** extraction via the **Butterfly Curve**, and **DC switching power dissipation** profiling.

<p align="center">
  <img src="docs/images/waveforms/snm_butterfly_annotated.png" alt="6T SRAM Butterfly Curve and Static Noise Margin" width="900">
  <br><sub>Cadence ADE L / Spectre Hold-mode Butterfly Curve at <code>VDD = 1.8 V</code>: switching threshold at <code>0.70 V</code> with extracted <code>SNM_H = 0.41 V</code> and <code>SNM_L = 0.40 V</code> (<code>SNM = 0.40 V</code>, ~22% of <code>VDD</code>).</sub>
</p>

**Author:** Ashish Kumar Kashyap  
**Technology:** 90 nm CMOS (`gpdk090` — `nmos1v`, `pmos1v`, `W = 120 nm`, `L = 100 nm`)  
**Tools:** Cadence Virtuoso Schematic & Layout Editor, ADE L, Spectre

---

## Contents

1. [Results at a glance](#results-at-a-glance)
2. [Architecture](#architecture)
3. [Transient analysis (Write & Read)](#transient-analysis-write--read)
4. [DC & stability analysis (VTC & SNM)](#dc--stability-analysis-vtc--snm)
5. [Power analysis](#power-analysis)
6. [Repository layout](#repository-layout)
7. [Limitations and future work](#limitations-and-future-work)
8. [References](#references)

---

## Results at a glance

| Parameter | Measured Result | Notes |
|---|---|---|
| **Technology / PDK** | `gpdk090` (90 nm CMOS) | `nmos1v` / `pmos1v` (`W = 120 nm`, `L = 100 nm`) |
| **Supply Voltage (`VDD`)** | **1.8 V** | `GND = 0 V` |
| **Switching Threshold (`V_M`)** | **~0.70 V** | Symmetric cross-coupled inverter trip point |
| **Hold Static Noise Margin (SNM)** | **0.40 V (~22% of `VDD`)** | `SNM_H = 0.41 V`, `SNM_L = 0.40 V` from Butterfly Curve |
| **Write / Hold Transient** | Verified (`0–10 µs`) | `WL` period `4 µs`, `BL`/`BLB` period `2 µs` |
| **Read Transient** | Verified (`0–20 ns`) | Differential bit-line discharge observed on `BL` / `BLB` |
| **Peak DC Switching Power** | **~148 µW** | Peaks near `V0 ≈ 0.70 V`; approaches `0 µW` at rails (`0 V`, `1.8 V`) |

---

## Architecture

<p align="center">
  <img src="docs/images/schematics/6t_sram_architecture.png" alt="6T SRAM Cell Architecture" width="46%">
  <img src="docs/images/schematics/6t_sram_cadence_schematic.jpeg" alt="Cadence Virtuoso 6T SRAM Schematic" width="52%">
</p>

The 6T SRAM cell stores one complementary bit across two cross-coupled CMOS inverters (`Q` and `Qbar`) isolated from the bit-lines (`BL`, `BLB`) by two NMOS access transistors gated by the word-line (`WL`):

| Transistor Pair | Device Type | Role |
|---|---|---|
| **Pull-Up (`M_P1`, `M_P2`)** | `pmos1v` | Hold storage nodes high (`VDD`) against leakage |
| **Pull-Down (`M_N1`, `M_N2`)** | `nmos1v` | Hold storage nodes low (`GND`) and sink read current |
| **Access (`M_A1`, `M_A2`)** | `nmos1v` | Connect `Q` / `Qbar` to `BL` / `BLB` when `WL` is asserted |

### Operating Modes

1. **Hold (`WL = 0`):** Access transistors are off; the cross-coupled inverters reinforce `Q` and `Qbar` indefinitely with minimal static leakage.
2. **Write (`WL = 1`):** Complementary data is driven onto `BL` and `BLB`, overpowering the weak pull-up PMOS to flip the stored state.
3. **Read (`WL = 1`):** `BL` and `BLB` are precharged; asserting `WL` creates a slight differential voltage drop on the bit-line connected to the `0`-storing node without disturbing the stored bit.

---

## Transient analysis (Write & Read)

<p align="center">
  <img src="docs/images/waveforms/ade_l_stimulus_setup.png" alt="ADE L Stimulus Configuration" width="48%">
  <img src="docs/images/waveforms/write_operation_transient.png" alt="Write Operation Transient Waveforms" width="48%">
</p>

- **Stimulus Setup:** `VDD = 1.8 V`, `GND = 0 V`, `WL` pulsed (`0–1 V`, `4 µs` period), `BL` and `BLB` pulsed (`0–1 V`, `2 µs` period). Because `WL` toggles at half the bit-line frequency, both **Write** (`WL = 1`) and **Hold** (`WL = 0`) intervals are exercised in a single simulation.
- **Write Verification (`0–10 µs`):** `Q` and `Qbar` track the differential bit-line inputs whenever `WL` is high and retain their complementary logic levels when `WL` returns low.

<p align="center">
  <img src="docs/images/waveforms/read_operation_transient.png" alt="Read Operation Transient Waveforms" width="850">
  <br><sub>Read-operation transient (<code>0–20 ns</code>): differential discharge between <code>/BL</code> and <code>/BLB</code> while <code>/Q</code> and <code>/Qbar</code> remain stable.</sub>
</p>

---

## DC & stability analysis (VTC & SNM)

<p align="center">
  <img src="docs/images/waveforms/dc_vtc_characteristics.png" alt="DC Voltage Transfer Characteristics" width="48%">
  <img src="docs/images/waveforms/butterfly_curve.png" alt="6T SRAM Butterfly Curve" width="48%">
</p>

- **Voltage Transfer Characteristics (VTC):** Sweeping the input node from `0 V` to `1.8 V` yields complementary inverter transfer curves intersecting at the switching threshold `V_M ≈ 0.70 V`.
- **Static Noise Margin (SNM):** Plotting `Qbar vs. Q` overlaid with `Q vs. Qbar` forms the **Butterfly Curve**. Measuring the largest nested squares inside the upper and lower lobes gives `SNM_H = 0.41 V` and `SNM_L = 0.40 V`, resulting in a Hold SNM of **`0.40 V` (~22% of `VDD`)**.

---

## Power analysis

<p align="center">
  <img src="docs/images/waveforms/ade_l_power_setup.jpeg" alt="ADE L Power Measurement Setup" width="48%">
  <img src="docs/images/waveforms/power_dissipation_profile.png" alt="DC Power Dissipation Profile" width="48%">
</p>

- **DC Power Sweep (`0 → 1.8 V`):** Static power approaches zero near `0 V` and `1.8 V` where either the pull-up PMOS or pull-down NMOS network is cut off.
- **Peak Short-Circuit Current:** Power peaks at **`~148 µW`** near `V0 ≈ 0.70 V`, where both PMOS and NMOS transistors conduct simultaneously during the inverter transition.

---

## Repository layout

```text
6T-CMOS-SRAM-gpdk090/
├── cadence/
│   └── SRAM/                                # Cadence Virtuoso library (SRAM2 schematic & layout, SRAM6T schematic)
├── docs/
│   ├── 6T_CMOS_SRAM_Deep_Learning_Guide.pdf # Detailed technical reference & simulation guide
│   └── images/
│       ├── banner.png                       # Repository banner
│       ├── schematics/                      # Conceptual architecture & Virtuoso schematic
│       └── waveforms/                       # ADE L stimulus, transient, VTC, SNM butterfly, & power plots
├── .gitignore
└── README.md
```

---

## Limitations and future work

- **Single-Cell Scope:** The current library characterizes a standalone 6T cell (`SRAM2`, `SRAM6T`) rather than a full bit-cell array with sense amplifiers, precharge circuitry, and row/column decoders.
- **Process Corners & Monte Carlo:** SNM and Read/Write margins are reported at the nominal `1.8 V` corner; future work includes PVT corner sweeps, Monte Carlo mismatch analysis, and post-layout parasitic extraction (PEX) on `SRAM2/layout`.

---

## References

1. H. K. Harshitha et al., *"Design and Simulation of Low-Power 6T SRAM Cells Using Cadence Virtuoso: From 180nm to 45nm CMOS Technology,"* 2025 2nd Asia Pacific Conference, [IEEE Xplore](https://ieeexplore.ieee.org/document/11410754).
2. V. Sharma and A. Subbarao, *"Performance Enhancement of 6T SRAM: A Comparative Study of Conventional and Stacking Techniques in 45nm Technology Using Cadence Virtuoso,"* 2025 IEEE International Student Conference, [IEEE Xplore](https://ieeexplore.ieee.org/document/10941159).
3. D. John Pragasam et al., *"Performance Analysis of 6T and 9T SRAM Cells in 90nm CMOS Technology,"* 2026 International Conference, IEEE Xplore.

---

## License

MIT License — © 2026 Ashish Kumar Kashyap
