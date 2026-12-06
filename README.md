# Approximate MAC Unit for Image Processing (Verilog)

A 16-bit signed multiply-accumulate unit built on a **rounding-based approximate multiplier** (A×B ≈ A·Bᵣ + B·Aᵣ − Aᵣ·Bᵣ, where Aᵣ/Bᵣ are rounded to the nearest power of two), using parallel-prefix adders. Tested on real images by converting them to `.mem` files.

## Features
- Sign detection → magnitude rounding → shift-based partial products (no array multiplier)
- Kogge-Stone and Han-Carlson 32-bit parallel-prefix adders
- Sign restoration and 32-bit accumulator
- Python scripts to convert an image ↔ `.mem` file for simulation

## Interface
| Signal | Dir | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | Clock |
| `rst` | in | 1 | Active-high reset |
| `en` | in | 1 | Accumulate enable |
| `a` | in | 16 (signed) | Multiplicand |
| `b` | in | 16 (signed) | Multiplier |
| `final_result` | out | 32 | Accumulated result |

## Verification
Testbench `Test_Bench/mac_top_tb.v` streams pixel data from the `.mem` file through the MAC. Simulation screenshots are in `Schematic_and_simulation/`.

## How to run
```bash
python3 Python_Code/image_to_memfile.py      # input.jpeg -> image.mem
iverilog -g2012 -o mac Verilog_Code/*.v Test_Bench/mac_top_tb.v && vvp mac
python3 Python_Code/memfile_to_image.py      # output .mem -> image
```

## Files
```
Python_Code/image_to_memfile.py
Python_Code/memfile_to_image.py
Test_Bench/mac_top_tb.v
Verilog_Code/HCA_adder_32bit.v
Verilog_Code/accumulator.v
Verilog_Code/adder.v
Verilog_Code/log.v
Verilog_Code/mac_top.v
Verilog_Code/round_to.v
Verilog_Code/sign_det.v
Verilog_Code/signed_set.v
Verilog_Code/subtractor.v
```

## Tools
Verilog / SystemVerilog · Verilator · Icarus Verilog · Yosys · GTKWave

---
Author: **Varun Prasad S** · [GitHub](https://github.com/VarunPrasad07) · [LinkedIn](https://www.linkedin.com/in/varunprasad07/)
