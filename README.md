# Custom 4-bit Nano Processor Design

A custom 4-bit microprocessor designed in VHDL, simulated using Xilinx Vivado Simulator, and physically verified on the Basys 3 FPGA development board. This project was developed as part of the CS1050 (Computer Organization and Digital Design) course.

---

## Project Description 

### Custom 4-bit Microprocessor [academic][group]
* **Developed a custom 4-bit microprocessor** from scratch in VHDL, implementing a structural hardware design capable of executing arithmetic, logic, and conditional control-flow instructions.
* **Implemented a 4-bit ALU** (Arithmetic Logic Unit) supporting addition, subtraction, negation (via 2's complement), and zero/overflow flag generation.
* **Designed an 8x4-bit Register Bank** with register R0 hardwired to zero, employing a 3-to-8 decoder for write enable selection and 8-to-1 multiplexers for read routing.
* **Created a structural 12-bit Instruction Decoder** to extract opcodes, source/destination registers, immediate values, and branch target addresses from the instruction bus.
* **Engineered control flow logic** with a 3-bit Program Counter (PC), 3-bit Ripple Carry Adder (RCA_3) for auto-incrementing (PC + 1), and a 2-to-1 multiplexer for conditional zero-based jumps (JZR).
* **Divided clock frequencies** (Slow Clock) and designed a seven-segment Look-Up Table (LUT) to enable real-world physical debugging and verification on the Basys 3 board.
* **Conducted unit and system-level simulation testing** with detailed VHDL testbenches, verifying output waveforms and state transitions in Vivado.

**Technologies & Tools:** VHDL, Xilinx Vivado, Basys 3 FPGA, Digital Logic Design, Vivado Simulator

---

## Microarchitecture Overview

The processor operates on a **12-bit instruction word** and processes **4-bit data**. The design is fully modular, consisting of structurally modeled components connected at the top-level entity [Nano_Processor_4bit.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/Nano_Processor_4bit.vhd).

### Block Diagram & Schematics
Below is the structural block diagram showing the interconnection of the internal hardware components:

![Nano Processor Microarchitecture](Nano%20Processor/ScreenShots/NANO_PROCESSOR.png)

---

## Instruction Set Architecture (ISA)

The processor supports a 12-bit instruction format, partitioned as follows:
* **Opcode (Bits 11:10):** Determines the instruction type.
* **Register Select 1 / Destination (Bits 9:7):** Selects register $R_a$ for destination and first source operand.
* **Register Select 2 / Source (Bits 6:4):** Selects register $R_b$ for second source operand.
* **Immediate Value (Bits 3:0):** A 4-bit constant for immediate operations.
* **Jump Address (Bits 2:0):** A 3-bit memory address for jump operations.

### Instruction Formats

| Instruction | Opcode (11:10) | Register Select 1 (9:7) | Register Select 2 (6:4) | Value / Addr (3:0 or 2:0) | Arithmetic Operation | Description |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **ADD** | `00` | $R_d$ | $R_s$ | `0000` (unused) | $R_d \leftarrow R_d + R_s$ | Adds contents of register $R_s$ to register $R_d$. |
| **NEG** | `01` | $R_d$ | `000` (R0) | `0000` (unused) | $R_d \leftarrow 0 - R_d$ | Negates the value in $R_d$ using 2's complement subtraction. |
| **MOVI** | `10` | $R_d$ | `000` (unused) | $Immed\_Val$ | $R_d \leftarrow Immed\_Val$ | Loads a 4-bit immediate value into register $R_d$. |
| **JZR** | `11` | $R_{test}$ | `000` (R0) | $Jump\_Addr$ | If $R_{test} = 0$, $PC \leftarrow Jump\_Addr$ | Jumps to a 3-bit address if $R_{test}$ is zero. |

---

## Hardware Component Breakdown

The processor is built from the following individual VHDL modules:

1. **Program Counter ([PC_3.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/PC_3.vhd))**
   * A 3-bit register composed of D flip-flops ([D_FF.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/D_FF.vhd)) with asynchronous reset. It holds the address of the currently executing instruction.
   * Schematic: ![Program Counter](Nano%20Processor/ScreenShots/PC_3.png)

2. **3-Bit Ripple Carry Adder ([RCA_3.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/RCA_3.vhd))**
   * Dedicated hardware adder used to calculate the next sequential instruction address ($PC + 1$).
   * Schematic: ![RCA 3](Nano%20Processor/ScreenShots/RCA_3.png)

3. **Program ROM ([ROM_8_12.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/ROM_8_12.vhd))**
   * An $8 \times 12$-bit Read-Only Memory that stores the program instructions. It is hardcoded with the summation program.
   * Schematic: ![ROM 8 12](Nano%20Processor/ScreenShots/ROM_8_12.png)

4. **Instruction Decoder ([Instruction_Decoder.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/Instruction_Decoder.vhd))**
   * Separates the 12-bit instruction bus into registers enables, multiplexer selectors, immediate values, and jump signals.
   * Reuses the ALU adder during a `JZR` instruction by computing $0 + R_{test} = R_{test}$ to set the zero flag.
   * Schematic: ![Instruction Decoder](Nano%20Processor/ScreenShots/INSTRUCTION_DECODER.png)

5. **Register Bank ([Reg_Bank.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/Reg_Bank.vhd))**
   * Houses eight 4-bit registers ($R_0$ through $R_7$).
   * $R_0$ is hardwired to `0000` (always outputs zero).
   * Employs a 3-to-8 decoder ([Decode_3_to_8.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/Decode_3_to_8.vhd)) to route the write-enable clock pulse to the targeted destination register.
   * Schematic: ![Register Bank](Nano%20Processor/ScreenShots/REG_BANK.png)

6. **Arithmetic Logic Unit - RCAS ([RCAS_4.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/RCAS_4.vhd))**
   * A 4-bit Ripple Carry Adder Subtractor. When `ADD_SUB_SELECT` is active (`1`), it XORs operand B with 1 and injects a carry-in of 1 to perform 2's complement subtraction ($A - B$).
   * Features overflow (`OVF`) and zero (`ZERO`) output flags.
   * Schematic: ![ALU Subtractor](Nano%20Processor/ScreenShots/RCAS_4.png)

7. **Multiplexers**
   * **8-to-1 Multiplexer (4-bit) ([MUX_8_to_1_4bit.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/MUX_8_to_1_4bit.vhd)):** Selects register values to feed into ALU ports A and B based on instruction fields.
   * **2-to-1 Multiplexer (4-bit) ([MUX_2_to_1_4bit.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/MUX_2_to_1_4bit.vhd)):** Selects whether the register write-back data comes from the ALU output or the instruction's immediate value.
   * **2-to-1 Multiplexer (3-bit) ([MUX_2_to_1_3bit.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/MUX_2_to_1_3bit.vhd)):** Selects the next Program Counter input ($PC + 1$ or the jump target address).

8. **Slow Clock ([Slow_CLK.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/Slow_CLK.vhd))**
   * A clock divider that scales down the 100 MHz onboard Basys 3 crystal clock to approximately 1 Hz, slowing down instruction execution so it is visible to the human eye on LEDs.

9. **Seven-Segment LUT ([LUT_16_7.vhd](Nano%20Processor/4bit-NanoProcessor/4bit-NanoProcessor.srcs/sources_1/new/LUT_16_7.vhd))**
   * Decodes the value stored in register $R_7$ to display it as a hexadecimal digit on the onboard 7-segment display.

---

## Assembly Program Walkthrough

The processor is pre-programmed via the ROM to compute the summation of integers from 1 to 3:
$$\sum_{i=1}^{3} i = 1 + 2 + 3 = 6$$

### Assembly Code & Machine Code Representation

```assembly
; Address  Machine Code     Assembly Instruction   Description
0:         100010000011     MOVI R1, 3             ; Load immediate value 3 into R1 (Loop counter)
1:         100100000001     MOVI R2, 1             ; Load immediate value 1 into R2 (Step size)
2:         010100000000     NEG R2                 ; Negate R2 (R2 = -1) using 2's complement
3:         001110010000     ADD R7, R1             ; Accumulate: R7 = R7 + R1
4:         000010100000     ADD R1, R2             ; Decrement counter: R1 = R1 + R2 (R1 = R1 - 1)
5:         110010000111     JZR R1, 7              ; If R1 == 0, jump to exit (address 7)
6:         110000000011     JZR R0, 3              ; unconditional jump back to loop start (address 3)
7:         110000000111     JZR R0, 7              ; Infinite loop (halt state) at address 7
```

### Trace Table Execution

| Step | PC | Instruction | R1 | R2 | R7 | Zero Flag | Action |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **0** | `0` | `MOVI R1, 3` | `3` | `0` | `0` | `0` | Initialize loop counter to 3 |
| **1** | `1` | `MOVI R2, 1` | `3` | `1` | `0` | `0` | Initialize step size to 1 |
| **2** | `2` | `NEG R2` | `3` | `-1` | `0` | `0` | Convert step size to negative 1 |
| **3** | `3` | `ADD R7, R1` | `3` | `-1` | `3` | `0` | Add loop counter: $R7 = 0 + 3 = 3$ |
| **4** | `4` | `ADD R1, R2` | `2` | `-1` | `3` | `0` | Decrement counter: $R1 = 3 - 1 = 2$ |
| **5** | `5` | `JZR R1, 7` | `2` | `-1` | `3` | `0` | $R1 \neq 0$, no jump |
| **6** | `6` | `JZR R0, 3` | `2` | `-1` | `3` | `1` | $R0 = 0$, jump to address 3 |
| **7** | `3` | `ADD R7, R1` | `2` | `-1` | `5` | `0` | Add loop counter: $R7 = 3 + 2 = 5$ |
| **8** | `4` | `ADD R1, R2` | `1` | `-1` | `5` | `0` | Decrement counter: $R1 = 2 - 1 = 1$ |
| **9** | `5` | `JZR R1, 7` | `1` | `-1` | `5` | `0` | $R1 \neq 0$, no jump |
| **10**| `6` | `JZR R0, 3` | `1` | `-1` | `5` | `1` | $R0 = 0$, jump to address 3 |
| **11**| `3` | `ADD R7, R1` | `1` | `-1` | `6` | `0` | Add loop counter: $R7 = 5 + 1 = 6$ |
| **12**| `4` | `ADD R1, R2` | `0` | `-1` | `6` | `1` | Decrement counter: $R1 = 1 - 1 = 0$ |
| **13**| `5` | `JZR R1, 7` | `0` | `-1` | `6` | `1` | $R1 = 0$, jump to address 7 |
| **14**| `7` | `JZR R0, 7` | `0` | `-1` | `6` | `1` | Infinite loop at address 7 (halted, final sum = 6) |

---

## Verification & Testing

### Simulation Results
Simulations were performed using Vivado Simulator. Testbenches were written to verify each individual module before final top-level integration.

The timing diagram for the full Nano Processor execution verifies that $R_7$ successfully accumulates the values and terminates at `6` ($0110_2$):

![Nano Processor Timing Diagram](Nano%20Processor/ScreenShots/ROM_8_12.png)

### Physical Board Verification
The design was mapped to the **Basys 3 FPGA** board:
* Onboard LEDs display the binary outputs of Register $R_7$.
* The 7-segment display shows the hexadecimal representation of $R_7$.
* Onboard switches reset the program (`RES`) and apply clock pulses.
* A physical timing issue was noted during board deployment due to propagation delay differences between the simulator and hardware routing constraints.

---

## Project Structure

```text
├── Nano Processor/
│   ├── 4bit-NanoProcessor/         # Vivado Project Files
│   │   ├── 4bit-NanoProcessor.srcs/
│   │   │   ├── sources_1/new/      # Structural VHDL Design Source Files
│   │   │   ├── sim_1/new/          # VHDL Testbenches
│   │   │   └── constrs_1/imports/  # XDC Constraints file for Basys 3 board
│   ├── schematics/                 # RTL Schematics (PNGs)
│   └── ScreenShots/                # Simulation Waveforms & Circuit Images
├── Lab Report - Nano Processor.pdf # Project Documentation & Report
└── README.md                       # Main Documentation Page (This file)
```

---

## Contributors

* **Gamage M.S** (210176F) - Designed the Adder-Subtractor (RCAS_4), ROM, Slow Clock, Instruction Decoder, Seven-Segment LUT, Assembled and Debugged.
* **Prabashwara D.G.H** (210483T) - Designed the D Flip-Flops, Registers, Register Bank, Multiplexers, Decoders, 3-bit RCA, 3-bit Program Counter, Instruction Decoder.