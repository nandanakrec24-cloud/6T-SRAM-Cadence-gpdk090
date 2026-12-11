# 6T SRAM Cell Design and Simulation – Cadence Virtuoso (gpdk090)

Transistor-level design and transient simulation of a **6T SRAM column**: the bit cell, bitline precharge and equalisation, write driver and latch-type sense amplifier. Built in **Cadence Virtuoso 6.1.5** with the **gpdk090 (90 nm)** process at **VDD = 1.2 V** and simulated with **Spectre**.

> Alternative Assessment Tool (AAT), *Fundamentals of VLSI (23EC5PCFOV)*, Dept. of ECE, B.M.S. College of Engineering, Bengaluru.
> Guide: Prof. Monika Sharma D

---

## Overview

| Block | Purpose |
|---|---|
| **6T SRAM cell** | Two cross-coupled CMOS inverters store the bit on Q / QB; two NMOS access transistors connect them to BL / BLB when the word line (WL) is high |
| **Precharge + equaliser** | Pulls BL and BLB to VDD and equalises them before every access (active-low `PRE_b`) |
| **Write driver** | Two series NMOS stacks (gated by `write_en` and `data` / `data_bar`) pull one bitline low to force the cell |
| **Sense amplifier** | Latch-type SA enabled by `SAE`, amplifies the small bitline difference to a full-swing `OUT` / `OUTB` |

### Operation sequence (16 ns transient)

| Time | Operation |
|---|---|
| 0 – 4 ns | Write **1** |
| 4 – 8 ns | Read **1** |
| 8 – 12 ns | Write **0** |
| 12 – 16 ns | Read **0** |

Each 4 ns cycle: precharge first, then WL high, then write enable or sense enable.

---

## Transistor sizing (L = 100 nm)

| Transistor | Width |
|---|---|
| Pull-up PMOS (PU) | 200 nm |
| Pull-down NMOS (PD) | 600 nm |
| Access NMOS (AX) | 300 nm |
| Precharge PMOS / equaliser | 400 nm / 200 nm |
| Write driver NMOS | 800 nm |
| SA latch PMOS / NMOS / tail / isolation | 200 / 400 / 800 / 400 nm |

- **Cell ratio** CR = PD / AX = **2** → read stability (cell is not flipped during a read)
- **Pull-up ratio** PR = AX / PU = **1.5** → writability (access transistor can overpower the pull-up)

---

## Schematics

| 6T SRAM cell | Precharge |
|---|---|
| ![6T cell](schematics/6t_sram_cell.png) | ![Precharge](schematics/precharge.png) |

| Sense amplifier | Testbench |
|---|---|
| ![Sense amp](schematics/sense_amplifier.png) | ![Testbench](schematics/testbench.png) |

Symbols are in [`symbols/`](symbols).

---

## Results

![Transient waveform](results/transient_waveform.png)

| Parameter | Value |
|---|---|
| Write 1 / Read 1 / Write 0 / Read 0 | ✅ All pass |
| Read delay (WL → 100 mV bitline split) | ≈ 50 ps |
| Sense amplifier delay (SAE → output) | ≈ 6.9 ps |
| Write delay (write 0) | ≈ 124 ps |
| Read disturb on the "0" node | ≈ 160 mV (well below the inverter trip point) |
| Average power | ≈ 44.1 µW |
| Power-delay product | ≈ 2.2 fJ |
| Cell area (Σ W × L) | 0.22 µm² |

More screenshots (ADE outputs, Q/QB nodes, supply current) are in [`results/`](results).

---

## Documentation

- 📄 [Full report (PDF)](docs/6T_SRAM_AAT_Report.pdf)
- 📊 [Presentation (PDF)](docs/6T_SRAM_Presentation.pdf)

---

## Tools

Cadence Virtuoso 6.1.5 · Spectre · ADE L · ViVA · gpdk090 (`nmos1v` / `pmos1v`) · analogLib

## Future work

- Static Noise Margin (butterfly curve) for hold / read / write
- Corner and temperature analysis
- Layout, DRC / LVS and post-layout simulation
- Scaling to a multi-row, multi-column array with row and column decoders

## Reference

- [vachanukb04/512-Bit-SRAM](https://github.com/vachanukb04/512-Bit-SRAM)
- N. Weste, D. Harris, *CMOS VLSI Design*, 4th ed., Pearson

## Author

**Nandana K R**, B.E. Electronics and Communication Engineering, B.M.S. College of Engineering, Bengaluru
