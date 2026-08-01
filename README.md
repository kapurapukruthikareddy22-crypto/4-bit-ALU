# 4-bit ALU using Verilog

## Overview

This project implements a **4-bit Arithmetic Logic Unit (ALU)** in Verilog HDL. The ALU performs arithmetic and logical operations on two 4-bit inputs based on a 3-bit select signal.

## Features

- 4-bit addition
- 4-bit subtraction
- Bitwise AND
- Bitwise OR
- Bitwise XOR
- Bitwise NAND
- Bitwise NOR
- Bitwise NOT

## Inputs

- `A[3:0]` – First operand
- `B[3:0]` – Second operand
- `Sel[2:0]` – Operation select

## Outputs

- `Result[3:0]` – Operation result
- `Carry` – Carry output for arithmetic operations

## Operation Table

| Sel | Operation |
|-----|-----------|
|000|Addition|
|001|Subtraction|
|010|AND|
|011|OR|
|100|XOR|
|101|NAND|
|110|NOR|
|111|NOT A|

## Project Structure

```
4bit-alu-verilog/
├── src/
├── tb/
├── sim/
├── images/
└── README.md
```

## Simulation

Compile:

```bash
iverilog -o alu src/alu4bit.v tb/alu4bit_tb.v
```

Run:

```bash
vvp alu
```

Open the waveform:

```bash
gtkwave alu4bit.vcd
```

## Applications

- Arithmetic Logic Units in CPUs
- Digital signal processing
- Embedded systems
- FPGA and ASIC designs
- Computer architecture laboratories

## License

MIT License