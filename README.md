# 🚦 FSM Traffic Light Controller — Verilog + Cadence

[![HDL](https://img.shields.io/badge/HDL-Verilog-0a0)](#)
[![EDA](https://img.shields.io/badge/EDA-Cadence%20Virtuoso-06f)](#)
[![Topic](https://img.shields.io/badge/Topic-Finite%20State%20Machines-orange)](#)

**Author:** Mukesh Sekar • **Course:** ECE571 — VLSI System Design  
**Lab 8:** FSM Traffic Light Controller (three-way intersection with sensor-triggered lane)  
**Report:** [`paper/LAB8.pdf`](./paper/LAB8.pdf)

---

## 🚀 Overview
A synchronous **Finite State Machine (FSM)** that controls traffic lights for a **three-road intersection (A, B, C)**.  
Road **A** carries heavy traffic (with dedicated **green/yellow left-turn arrows**), road **C** is **sensor-triggered**, and timing uses two intervals: **TL** (steady) and **TS** (transition). Design flow includes **state minimization**, **binary encoding**, **T-FF excitation**, and **Boolean logic derivation**, then **Verilog implementation** and **Cadence** simulation. :contentReference[oaicite:1]{index=1}

---

## 🎯 Objectives
- Apply the **6-step FSM method**: diagram → minimization → encoding → excitation (T-FF) → equations → implementation.  
- Guarantee **no conflicting flows**, prioritize throughput on A, and serve C **only when a vehicle is detected**.  
- Validate functionality with **testbench scenarios** for `C=0` and `C=1`, and timing via TL/TS. :contentReference[oaicite:2]{index=2}

---

## 🧩 FSM Design
**States:** `s0 … s7` encode all valid signal phases and transitions driven by **Timer (T)** and **Car sensor (C)**.  
**Flip-flops:** **T-FF**-based encoding simplifies toggling between adjacent states.  
**Key Equations (examples):**
Ta+ = b·c·T
Tb+ = b'·C·t + a·c·T + C·t·c
Tc+ = T

AG = a'·b' AY = a'·b·c AR = a
BG = a·b·c' BY = a·b·c BR = a' + b'
CG = a·b'·c' CY = a·b'·c CR = a' + b
(‘A/B/C’ subscripts denote lights per road; primes indicate inversion.) :contentReference[oaicite:3]{index=3}

---

## 🧪 Simulation Scenarios
- **No vehicle on C (`C=0`)** → A and B alternate per TL/TS; C remains red.  
- **Vehicle on C (`C=1`)** → C is granted a timed green/yellow slot, then control returns to A.  
Waveforms and symbol views are included in the report (schematic, TB, `C=0`, `C=1`). :contentReference[oaicite:4]{index=4}

---

## 🔧 Implementation Notes
- **Synchronous design** avoids race conditions; hazards mitigated by proper **state encoding**.  
- **State reduction** lowers gates/power; **T-FF selection** minimizes control logic for toggling sequences.  
- Verilog RTL + Cadence schematic/simulation; testbench stimulates transitions across TL/TS and sensor inputs. :contentReference[oaicite:5]{index=5}

---

## 📂 Repository Structure
├── README.md
├── paper/
│ └── LAB8.pdf # Full lab report (schematics, equations, waveforms)
├── rtl/
│ ├── fsm_traffic_ctrl.v # FSM RTL (state regs, next-state, outputs)
│ └── tff.v # T flip-flop primitive / wrapper
├── tb/
│ └── fsm_traffic_ctrl_tb.v # Testbench (C=0/C=1, TL/TS timing)
├── figures/
│ ├── fsm_diagram.png
│ ├── tff_logic.png
│ ├── tb_c0_wave.png
│ └── tb_c1_wave.png
└── viz/
└── traffic-fsm.html # (Optional) interactive state/timing animation
## ▶️ How to Run
```bash
# simulate (ModelSim/Questa as example)
vlog rtl/tff.v rtl/fsm_traffic_ctrl.v tb/fsm_traffic_ctrl_tb.v
vsim work.fsm_traffic_ctrl_tb -do "run -all"
