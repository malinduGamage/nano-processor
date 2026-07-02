# 4-bit Nano Processor - Vivado Project

This directory contains the files for the Xilinx Vivado design suite project of the 4-bit Nano Processor.

## Getting Started

### Prerequisites
* **Xilinx Vivado Design Suite** (version 2020.1 or newer recommended).
* **Basys 3 FPGA Development Board** (if synthesizing and programming to physical hardware).

### Opening the Project
1. Launch **Xilinx Vivado**.
2. Select **Open Project**.
3. Browse to this directory and select the project file: [4bit-NanoProcessor.xpr](4bit-NanoProcessor.xpr).

### Project Layout
* **Design Sources:** Located in [4bit-NanoProcessor.srcs/sources_1/new/](4bit-NanoProcessor.srcs/sources_1/new/). The top-level entity is `Nano_Processor_4bit.vhd`.
* **Simulation Testbenches:** Located in [4bit-NanoProcessor.srcs/sim_1/new/](4bit-NanoProcessor.srcs/sim_1/new/).
* **Constraints:** The physical pins mapping file for the Basys 3 board is located in [4bit-NanoProcessor.srcs/constrs_1/imports/](4bit-NanoProcessor.srcs/constrs_1/imports/).

## Running Simulations
1. Open the project in Vivado.
2. In the **Sources** pane, expand the **Simulation Sources** tree.
3. Right-click the testbench you wish to run (e.g., `TB_Nano_Processor_4`) and select **Set as Top**.
4. In the Flow Navigator, click **Run Simulation** -> **Run Behavioral Simulation**.
