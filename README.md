# CSE312 – Vericher: Automatic Test Bench Generator

## Overview
**Vericher** is an innovative automatic test bench generator for Verilog-based digital designs.  
It automates the verification process by parsing Verilog code, generating exhaustive input stimuli, and producing complete test benches.  
This project was developed as part of the **Electronic Design Automation (CSE312)** course.

---

## Features
- **Verilog Parser**
  - Extracts modules, inputs/outputs, registers, wires, assignments, always blocks, and case/if-else structures.
- **Stimulus Generator**
  - Produces exhaustive test cases by covering all input signal combinations.
- **Test Bench Writer**
  - Generates Verilog testbench files including:
    - Input/output declarations
    - Module instantiation
    - Clock generation
    - Stimulus insertion
    - Monitors and $stop logic
- **Simulation**
  - Validated on multiple Verilog designs:
    - `mux.v`
    - `mux_logical.v`
    - `mux_case.v`
    - `mux2.v`
    - `fulladder.v`

---

## Technologies Used
- **Python** (Regex parsing, automation scripts)
- **Verilog HDL**
- **QuestaSim / ModelSim**
- **Simulation Waveform Analysis**

---

## Skills Gained
- Building custom EDA tools for HDL verification
- Writing regex-based Verilog parsers in Python
- Automating testbench creation
- Functional simulation & validation
- Exhaustive input test generation

---

## Getting Started
### Prerequisites
- Python 3.x
- Verilog Simulator (ModelSim/QuestaSim)
- Required Python files:
  - `vparse.py` → Verilog Parser
  - `stimuls.py` → Stimulus Generator
  - `testbench.py` → Testbench Writer

### Usage
1. Place your Verilog DUT file in the project folder.
2. Run the parser:
   ```bash
   python3 vparse.py <dut_file.v>
   ```
3. Generate stimulus:
   ```bash
   python3 stimuls.py
   ```
4. Create the testbench:
   ```bash
   python3 testbench.py
   ```
5. Compile the generated testbench in a Verilog simulator and analyze the waveform.

---

## Results
- Successfully tested 5 Verilog designs.
- Generated exhaustive test cases for all inputs.
- Produced waveforms validating correct DUT behavior.

---

## Authors
- Ahmed Ehab Mohamed El-Baramony (21P0261)  
- Ahmed Mohamed Mohamed (22P0283)  
- Hesham Mohamed El-Affandi (21P0054)  
- Omar Tamer Omar Kamel (21P0032)  
- Fatma Ayman Mohamed Abdel-Salam (2100327)  
- Nancy Amr Hussien Mansour (2101421)  
- Youssef Habil (21P0187)  

---

## License
This project is provided for academic purposes under the MIT License.
