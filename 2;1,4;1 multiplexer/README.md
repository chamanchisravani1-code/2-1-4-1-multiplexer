# Verilog Multiplexer (2:1 and 4:1)

## Overview
This project implements **2:1** and **4:1 multiplexers** using Verilog HDL. It also includes testbenches for functional verification and simulation waveforms.

## Objectives
- Design a 2:1 multiplexer.
- Design a 4:1 multiplexer.
- Verify functionality using testbenches.
- Simulate using ModelSim, Vivado, or Icarus Verilog.

## Tools Used
- Verilog HDL
- ModelSim / Vivado Simulator / GTKWave
- GitHub

## Project Structure
```
Verilog-Multiplexer
│
├── src
│   ├── mux2to1.v
│   └── mux4to1.v
│
├── testbench
│   ├── tb_mux2to1.v
│   └── tb_mux4to1.v
│
└── simulation
    ├── mux2to1_waveform.png
    └── mux4to1_waveform.png
```

## 2:1 Multiplexer Truth Table

| S | Y |
|---|---|
| 0 | A |
| 1 | B |

## 4:1 Multiplexer Truth Table

| S1 | S0 | Y |
|----|----|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

## Simulation

Compile using Icarus Verilog:

```bash
iverilog -o mux2 tb_mux2to1.v mux2to1.v
vvp mux2
```

For waveform:

```bash
gtkwave mux2.vcd
```

## Author
Your Name

## License
MIT License