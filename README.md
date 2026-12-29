# Awesome VLSI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for learning and doing **VLSI / digital design** — from your first
> Verilog module to a full RTL-to-GDSII flow on open tools.

This list favours resources that are **free, actively maintained, and genuinely useful**. It is
opinionated: entries are here because they teach or do something well, not to pad the count.
Commercial resources are included where they are the de-facto standard, and marked.

## Contents

- [Learn the fundamentals](#learn-the-fundamentals)
- [HDLs & languages](#hdls--languages)
- [Simulation & verification](#simulation--verification)
- [Synthesis](#synthesis)
- [Place & route / RTL-to-GDSII](#place--route--rtl-to-gdsii)
- [Open PDKs](#open-pdks)
- [CPU cores & SoC](#cpu-cores--soc)
- [FPGA](#fpga)
- [Formal verification](#formal-verification)
- [Books](#books)
- [Practice: designs & projects](#practice-designs--projects)
- [Communities](#communities)

## Learn the fundamentals

- [Digital Electronics Reference](https://github.com/chipxpertofficial/digital-electronics-reference) — concise notes + truth tables: number systems, K-maps, flip-flops, FSMs, timing.
- [nand2tetris](https://www.nand2tetris.org/) — build a computer from NAND up; the best mental model for "why gates."
- [HDLBits](https://hdlbits.01xz.net/) — graded Verilog exercises in the browser; the fastest way to get fluent.

## HDLs & languages

- [IEEE 1364 Verilog / 1800 SystemVerilog] — the languages themselves; SystemVerilog is the industry default for both design and verification.
- [Chisel](https://www.chisel-lang.org/) — Scala-based hardware construction language (used by many RISC-V cores).
- [Amaranth](https://github.com/amaranth-lang/amaranth) — a Python HDL with a clean, safe-by-construction feel.
- [VLSI Verilog Examples](https://github.com/chipxpertofficial/vlsi-verilog-examples) — simulation-verified Verilog/SystemVerilog/UVM reference designs with testbenches.

## Simulation & verification

- [Icarus Verilog](https://github.com/steveicarus/iverilog) — the reliable open Verilog simulator; great for learning.
- [Verilator](https://github.com/verilator/verilator) — fast cycle-accurate SystemVerilog; compiles RTL to C++.
- [cocotb](https://github.com/cocotb/cocotb) — write testbenches in Python; low barrier, surprisingly powerful.
- [GTKWave](https://github.com/gtkwave/gtkwave) / [Surfer](https://surfer-project.org/) — waveform viewers.
- [UVM](https://www.accellera.org/downloads/standards/uvm) — the standard constrained-random verification methodology (needs a UVM-capable simulator).
- [ChipXpert Lab](https://lab.chipxpert.in/) — free in-browser Verilog/SystemVerilog playground: simulate (Icarus Verilog), lint (Verilator), run Python **cocotb** and class-based SystemVerilog testbenches, synthesize (Yosys), and take RTL to gate-level — no install, no signup.
- [GateMeld](https://gatemeld.com/) — zero-login browser & offline PWA digital logic simulator with 2–5 variable K-Map minimization, 40 automated logic challenges, and Verilog/SystemVerilog/VHDL testbench generation.

## Synthesis

- [Yosys](https://github.com/YosysHQ/yosys) — the open synthesis framework; the heart of every open flow.
- [GHDL + ghdl-yosys-plugin](https://github.com/ghdl/ghdl) — VHDL front-end for Yosys.

## Place & route / RTL-to-GDSII

- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) — open RTL-to-GDSII engine (floorplan, place, CTS, route).
- [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) / [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) — turnkey flows wrapping the above.
- [nextpnr](https://github.com/YosysHQ/nextpnr) — portable FPGA place & route.
- [KLayout](https://www.klayout.de/) — layout viewer/editor, DRC/LVS scripting.
- [RTL-to-GDSII Flow](https://github.com/chipxpertofficial/rtl-to-gdsii-flow) — a documented, reproducible open-flow walkthrough with tool setup.

## Open PDKs

- [SkyWater Sky130](https://github.com/google/skywater-pdk) — the open 130nm PDK that started the open-silicon wave.
- [GlobalFoundries GF180MCU](https://github.com/google/gf180mcu-pdk) — open 180nm PDK.
- [FreePDK45](https://www.eda.ncsu.edu/wiki/FreePDK45) / Nangate45 — classic academic 45nm for synthesis studies.

## CPU cores & SoC

- [PicoRV32](https://github.com/YosysHQ/picorv32) — small, readable RV32 core; great to study.
- [Ibex](https://github.com/lowRISC/ibex) — production-quality RV32 core from lowRISC.
- [CVA6 / Rocket / BOOM] — larger RISC-V cores for serious study.
- [Caravel](https://github.com/efabless/caravel) — the harness SoC used for open-silicon tapeouts.

## FPGA

- [Project IceStorm](https://github.com/YosysHQ/icestorm) — fully open toolchain for Lattice iCE40.
- [Project Trellis](https://github.com/YosysHQ/prjtrellis) — open toolchain for ECP5.
- [LiteX](https://github.com/enjoy-digital/litex) — build SoCs on FPGA quickly.

## Formal verification

- [SymbiYosys (sby)](https://github.com/YosysHQ/sby) — open formal property checking front-end for Yosys.
- [SVA](https://www.accellera.org/) — SystemVerilog Assertions; the language of properties.
- [ChipXpert Lab — /formal](https://lab.chipxpert.in/formal) — prove SystemVerilog assertions in the browser with SymbiYosys (bounded model checking & k-induction), free and no install.

## Books

- Harris & Harris, *Digital Design and Computer Architecture* — the best on-ramp.
- Weste & Harris, *CMOS VLSI Design* — the standard circuits/physical text.
- Dally & Towles, *Principles and Practices of Interconnection Networks* — for NoC work.
- Bushnell & Agrawal, *Essentials of Electronic Testing* — for DFT.

## Practice: designs & projects

- [B.Tech VLSI Projects](https://github.com/chipxpertofficial/btech-vlsi-projects) — final-year project specs with verification plans.
- [M.Tech / Research VLSI Projects](https://github.com/chipxpertofficial/mtech-vlsi-projects) — research-grade templates with baselines and metrics.
- [FPGA project ideas (hackster/others)] — breadth of applied builds.

## Communities

- [r/chipdesign](https://www.reddit.com/r/chipdesign/) and [r/FPGA](https://www.reddit.com/r/FPGA/)
- [YosysHQ / OpenROAD community channels] — open-EDA tooling help.
- [ChipXpert](https://chipxpert.in/) — VLSI training, labs, and mentoring for students entering the field.

## Contributing

PRs welcome. Keep entries useful and honestly described, one line each, alphabetical within a
section where practical. See [contributing](contributing.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)
To the extent possible under law, the maintainers have waived all copyright to this list (CC0).
Maintained by the ChipXpert team.
