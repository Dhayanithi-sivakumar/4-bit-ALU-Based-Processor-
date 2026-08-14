# 4-bit-ALU-Based-Processor-

# 64-Bit ALU-Based Processor

## Overview

This project implements a **64-bit ALU-based processor architecture using Verilog HDL**.

The design demonstrates how a simple processor can perform arithmetic and logical operations by combining a **64-bit ALU, memory, PIPO registers, and a finite state machine (FSM)-based controller**.

The processor accepts two 64-bit operands and a 64-bit opcode, stores them in memory, loads them into PIPO registers, performs the selected ALU operation, and stores the result back into memory.

This project is intended for learning and demonstrating the fundamentals of **digital processor design, RTL design, Verilog HDL, ALU operation, memory interfacing, and finite state machines**.

---

## Features

* 64-bit data processing
* 64-bit ALU
* 64-bit operands
* 64-bit opcode
* Arithmetic operations
* Logical operations
* Shift operations
* Comparison operations
* 64-bit multiplication and division
* 8 × 64-bit memory
* Three 64-bit PIPO registers
* FSM-based controller
* Synchronous memory write
* Asynchronous memory read
* Reset support
* Modular Verilog design

---

## Architecture

The processor consists of four major functional blocks:

```text
              ┌──────────────────────┐
              │      Input Data      │
              │                      │
              │  in1   in2   opcode  │
              └────┬────┬─────┬──────┘
                   │    │     │
                   ▼    ▼     ▼
              ┌──────────────────────┐
              │       MEMORY         │
              │                      │
              │ M[0] = Operand 1     │
              │ M[1] = Operand 2     │
              │ M[2] = Opcode        │
              │ M[3] = ALU Result    │
              └────┬────┬─────┬──────┘
                   │    │     │
                   ▼    ▼     ▼
                ┌────┐ ┌────┐ ┌────┐
                │PIPO│ │PIPO│ │PIPO│
                │ 1  │ │ 2  │ │ 3  │
                └─┬──┘ └─┬──┘ └─┬──┘
                  │      │      │
                  │      │      │
                  └──────┼──────┘
                         ▼
                ┌─────────────────┐
                │    64-bit ALU   │
                │                 │
                │  ADD / SUB /    │
                │  MUL / DIV /    │
                │  SHIFT / LOGIC  │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │     Result      │
                │    Memory[3]    │
                └─────────────────┘

             ┌─────────────────────┐
             │     Controller      │
             │      FSM + Counter  │
             └─────────────────────┘
```

---

## Main Modules

### 1. ALU

The `alu` module is the main computational unit of the processor.

It accepts:

* `in1` – 64-bit first operand
* `in2` – 64-bit second operand
* `opcode` – 64-bit operation code
* `out` – 64-bit result

The ALU supports the following operations:

| Opcode | Operation    | Description  |
| :----: | ------------ | ------------ |
|  `0x0` | ADD          | `in1 + in2`  |
|  `0x1` | SUB          | `in1 - in2`  |
|  `0x2` | MUL          | `in1 × in2`  |
|  `0x3` | DIV          | `in1 / in2`  |
|  `0x4` | RIGHT SHIFT  | `in1 >> in2` |
|  `0x5` | LEFT SHIFT   | `in1 << in2` |
|  `0x6` | LESS THAN    | `in1 < in2`  |
|  `0x7` | GREATER THAN | `in1 > in2`  |
|  `0x8` | AND          | `in1 & in2`  |
|  `0x9` | OR           | `in1 \| in2` |
|  `0xA` | XOR          | `in1 ^ in2`  |
|  `0xB` | NOT          | `~in1`       |

For division, the ALU checks whether `in2` is zero. If the divisor is zero, the output is set to `0`.

---

## 2. Memory

The `memory` module implements an **8-location memory**, where each location stores 64 bits.

```text
Memory
┌─────────────┬────────────────────────┐
│ Address     │ Data                   │
├─────────────┼────────────────────────┤
│ 0           │ Operand 1              │
│ 1           │ Operand 2              │
│ 2           │ Opcode                 │
│ 3           │ ALU Result             │
│ 4           │ Available              │
│ 5           │ Available              │
│ 6           │ Available              │
│ 7           │ Available              │
└─────────────┴────────────────────────┘
```

The memory uses:

* **Synchronous write** using the clock
* **Asynchronous read** using the selected address

---

## 3. PIPO Registers

Three 64-bit PIPO (Parallel-In Parallel-Out) registers are used to temporarily hold the operands and opcode.

### PIPO 1

Stores the first operand:

```text
Memory[0] → PIPO1 → ALU input 1
```

### PIPO 2

Stores the second operand:

```text
Memory[1] → PIPO2 → ALU input 2
```

### PIPO 3

Stores the opcode:

```text
Memory[2] → PIPO3 → ALU operation select
```

All PIPO registers support:

* Clock
* Reset
* Enable
* 64-bit input
* 64-bit output

---

## 4. Controller

The `controller` module coordinates the operation of the processor.

It is implemented using a **Finite State Machine (FSM)** and a counter.

The controller generates:

* Memory write enable (`wr`)
* PIPO enable signals (`en1`, `en2`, `en3`)
* Memory address
* Memory input data
* Next FSM state

### FSM States

The controller contains seven states:

```text
S0 → S1 → S2 → S3 → S4 → S5 → S6
 ↑                                  │
 └──────────────────────────────────┘
```

### State Operation

#### S0 – Store Operand 1

```text
Memory[0] = in1
```

#### S1 – Store Operand 2

```text
Memory[1] = in2
```

#### S2 – Store Opcode

```text
Memory[2] = opcode
```

#### S3 – Load Operand 1

```text
Memory[0] → PIPO1
```

#### S4 – Load Operand 2

```text
Memory[1] → PIPO2
```

#### S5 – Load Opcode

```text
Memory[2] → PIPO3
```

#### S6 – Store Result

```text
Memory[3] = ALU output
```

After completing S6, the controller returns to S0 and starts the next operation.

---

## Processor Operation

The complete data flow is:

```text
Input Operand 1
       │
       ▼
   Memory[0]
       │
       ▼
     PIPO1
       │
       │
       ├──────────────┐
       │              │
Input Operand 2       │
       │              │
       ▼              │
   Memory[1]           │
       │              │
       ▼              │
     PIPO2 ───────────┤
                      ▼
                   64-bit
                    ALU
                      ▲
                      │
                    PIPO3
                      ▲
                      │
                   Memory[2]
                      ▲
                      │
                    Opcode

                      │
                      ▼
                 ALU Result
                      │
                      ▼
                  Memory[3]
```

---

## ⏱️ Execution Sequence

For every operation, the controller performs the following sequence:

```text
1. Store in1       → Memory[0]
2. Store in2       → Memory[1]
3. Store opcode    → Memory[2]
4. Load in1        → PIPO1
5. Load in2        → PIPO2
6. Load opcode     → PIPO3
7. Execute ALU operation
8. Store result    → Memory[3]
9. Start next operation
```

The ALU is combinational, so once the PIPO registers contain valid operands and the opcode, the ALU continuously generates the corresponding result.

---

## Top Module

The `top` module connects all components together.

```text
                 ┌──────────────┐
in1 ────────────►│              │
in2 ────────────►│     TOP      │──────► result
opcode ─────────►│              │
clk ────────────►│              │
rst ────────────►│              │
                 └──────────────┘
```

The top module instantiates:

* `alu`
* `memory`
* `pipo` × 3
* `controller`

The final ALU output is connected to the `result` output.

---

## Example

Suppose the inputs are:

```text
in1    = 20
in2    = 5
opcode = 0x0
```

Since opcode `0x0` represents ADD:

```text
Result = 20 + 5
       = 25
```

Another example:

```text
in1    = 20
in2    = 5
opcode = 0x1
```

The ALU performs subtraction:

```text
Result = 20 - 5
       = 15
```

For multiplication:

```text
in1    = 10
in2    = 5
opcode = 0x2

Result = 10 × 5
       = 50
```

---

## Technologies Used

* **Verilog HDL**
* RTL Design
* Finite State Machine (FSM)
* Combinational Logic
* Sequential Logic
* Digital Memory
* ALU Design

The design can be simulated using Verilog-compatible tools such as **Icarus Verilog, ModelSim, QuestaSim, Vivado, or other HDL simulators**.

---

## 📁 Suggested Project Structure

```text
64-bit-alu-processor/
│
├── src/
│   ├── alu.v
│   ├── memory.v
│   ├── pipo.v
│   ├── controller.v
│   └── top.v
│
├── simulation/
│   └── testbench.v
│
├── waveform/
│   └── waveform.vcd
│
├── docs/
│   └── architecture.png
│
└── README.md
```

---

## Verification

The design can be verified using a Verilog testbench by providing different combinations of:

* Input operands
* Opcodes
* Reset
* Clock

Example operations to verify:

```text
ADD       → 10 + 5
SUB       → 10 - 5
MUL       → 10 × 5
DIV       → 10 / 5
RIGHT     → 10 >> 1
LEFT      → 10 << 1
LESS THAN → 10 < 20
GREATER   → 20 > 10
AND       → 10 & 5
OR        → 10 | 5
XOR       → 10 ^ 5
NOT       → ~10
```

Waveforms can be observed to verify the FSM transitions, memory operations, PIPO register loading, and ALU output.

---

## Project Objectives

* Design a 64-bit ALU using Verilog.
* Implement multiple arithmetic and logical operations.
* Understand the interaction between memory and processing units.
* Implement PIPO registers for temporary data storage.
* Design an FSM-based processor controller.
* Understand sequential and combinational RTL design.
* Develop a modular 64-bit processor architecture.
* Verify processor functionality through simulation.

---

## 🔮 Future Improvements

The current design can be extended with several features:

* Instruction memory and instruction format
* Dedicated register file
* Program Counter (PC)
* Larger memory
* More advanced instruction set
* Separate data and instruction memory
* Status flags such as Carry, Zero, Negative, and Overflow
* Signed arithmetic support
* Dedicated multiply/divide units
* Pipelined execution
* Branch and jump instructions
* Interrupt support
* FPGA implementation

---

## Important Design Note

This project is an **educational 64-bit ALU-based processor**, rather than a complete general-purpose CPU.

The current architecture does not contain a conventional instruction decoder, program counter, register file, or pipelined datapath. Instead, it demonstrates processor-like operation using a **64-bit ALU + memory + PIPO registers + FSM controller**.

This makes the project suitable for learning the fundamentals of processor datapaths and RTL-based digital design.

---

## Author

**[Your Name]**

### 64-Bit ALU-Based Processor

Designed and implemented using **Verilog HDL** as a digital design / processor architecture project.

---



