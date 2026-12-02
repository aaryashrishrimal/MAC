# Pipelined and Non-Pipelined Multiplier Design

A Verilog HDL project comparing iterative and pipelined implementations of a 4-bit unsigned multiplier. The designs use a Carry Select Adder (CSLA) for partial-product addition and are evaluated in terms of execution cycles, throughput, and FPGA resource utilization.

## Project Overview

The project implements and compares two multiplier architectures:

- **Non-pipelined multiplier:** Uses an iterative shift-and-add technique, processing one multiplier bit per clock cycle.
- **Pipelined multiplier:** Generates partial products in parallel and adds them across pipeline stages. A circular buffer organizes incoming operands.

The designs are evaluated at a clock period of 10 ns (100 MHz).

## Design Details

### Non-Pipelined Multiplier

- Accepts two 4-bit unsigned inputs.
- Checks one multiplier bit in each iteration.
- Adds the shifted multiplicand to the partial product when the selected bit is 1.
- Repeats the shift-and-add process for four iterations.
- Produces an 8-bit product.

### Pipelined Multiplier

- Generates partial products in parallel.
- Uses three pipeline stages: partial-product generation, partial-product addition, and final addition.
- Uses Carry Select Adders for partial-product addition.
- Uses a circular buffer to organize incoming operands.

## Architecture Comparison

| Parameter | Non-Pipelined Multiplier | Pipelined Multiplier with Circular Buffer |
|---|---:|---:|
| Multiplication technique | Iterative shift-and-add | Parallel partial-product generation and addition |
| First input cycle | 1 | 1 |
| Last output cycle | 30 | 12 |
| Total execution cycles | 29 | 11 |
| Batch throughput (reported) | 0.2 results/clock | 0.6667 results/clock |
| Steady-state throughput (reported) | 0.2 results/clock | 1 result/clock |
| LUT utilization | 28 | 41 |
| Register utilization | 33 flip-flops | 87 flip-flops |
| DSP blocks | 0 | 0 |

## Key Results

- The pipelined design completes its reported batch of 8 multiplications in 11 execution cycles, compared with 29 cycles for 6 multiplications in the non-pipelined design.
- Reported execution time decreases from 290 ns to 110 ns.
- Reported steady-state throughput increases from 0.2 to 1 result per clock cycle.
- LUT utilization increases from 28 to 41, while register utilization increases from 33 to 87 flip-flops.
- Both designs use zero DSP blocks, implementing multiplication with FPGA logic resources.

## Conclusion

The comparison demonstrates the throughput advantage of pipelining. By processing multiple multiplication operations simultaneously across pipeline stages, the pipelined architecture improves reported steady-state throughput while requiring additional LUTs and flip-flops. The non-pipelined architecture uses fewer resources but processes operations sequentially.

## Tools and Technologies

- Verilog HDL
- FPGA implementation and resource analysis
- Carry Select Adder (CSLA)
- Shift-and-add multiplication
- Pipelining and circular buffering

## Repository Contents

- `RTL/` — Design source files
- `Testbench/` — Simulation testbench files
- `FPGA Implementation/` — FPGA implementation files and results

## Project Status

Design, simulation, and implementation comparison documented. See the implementation report for the detailed results.
