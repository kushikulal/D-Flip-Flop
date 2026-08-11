D Flip-Flop using Verilog HDL

## Overview

This project implements a D Flip-Flop using Verilog HDL.

A D Flip-Flop stores the value of the D input at the rising edge of the clock and provides it at the Q output. The design also includes an asynchronous reset.

## Design Features

- D Flip-Flop
- Positive-edge triggered
- Asynchronous reset
- Verilog HDL implementation
- Functional simulation using Icarus Verilog
- Waveform analysis using GTKWave
- RTL synthesis and analysis using Yosys

## Files

- `d_flip_flop.v` - D Flip-Flop RTL design
- `d_flip_flop_tb.v` - Verilog testbench
- `d_flip_flop.vcd` - Simulation waveform
- `dff_sim` - Simulation executable

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- Yosys
- WSL/Linux

## Simulation

The design was compiled and simulated using Icarus Verilog.

```bash
iverilog -o dff_sim d_flip_flop.v d_flip_flop_tb.v
vvp dff_sim
<img width="1912" height="553" alt="d flipflop waveform" src="https://github.com/user-attachments/assets/a0d42123-178e-43fe-b6a9-4b8712f32fd4" />
<img width="916" height="308" alt="d flipflop statistics" src="https://github.com/user-attachments/assets/5e732a9e-5eef-4a9f-8428-86095b241610" />
<img width="610" height="632" alt="d flip flop rtl" src="https://github.com/user-attachments/assets/ff4a762f-fcab-4bb1-8cdb-8dcba5a0b914" />
