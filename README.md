# SWYNEX VLSI Design Internship – Task 02

## Digital Controller Design and Verification using Verilog HDL

### 1. Project Overview
This project implements and verifies a combinational digital controller using Verilog HDL as part of the SWYNEX VLSI Design Internship Task 02.

The controller generates an output based on reset, enable, and two input signals.

### 2. Boolean Expression

Y = (~reset) & enable & input_a & input_b

### 3. RTL Design

The design is implemented using synthesizable Verilog HDL.

**Inputs:**
- reset
- enable
- input_a
- input_b

**Output:**
- output_y

### 4. Tools Used
- Xilinx Vivado 2025.2
- Verilog HDL
- Behavioral Simulation
- Microsoft Excel

### 5. Verification Methodology

The testbench verifies the digital controller using:
- 16 normal functional test cases (T01–T16).
- One unknown-state test (M01).
- One testbench-side invalid integer validation (C01).

### 6. Simulation Results

| Test Category | Result |
|---|---|
| Normal test cases | 16 PASS |
| Unknown-state test | 1 PASS |
| Integer validation check | 1 PASS |
| Total | 18 PASS, 0 FAIL |

These results are based on the recorded Vivado simulation log.

### 7. CSV Validation

Synthetic practice data was used for testing.

A separate CSV file was created with a blank input_a field to demonstrate missing-cell detection.

Excel's ISBLANK() function was used to identify the missing value.

This CSV check was performed separately and was not automatically processed by the Verilog testbench.

### 8. Unknown-State Handling

An X value was applied to input_a in the testbench.

The output became X under the given conditions, demonstrating four-state logic behavior in Verilog simulation.

### 9. Assumptions and Limitations

- The controller is a combinational circuit.
- No clock signal is required.
- No sequential storage elements are used.
- The invalid integer test is a testbench-side validation only.
- The hardware RTL does not implement rejection of invalid numeric values.
- The missing CSV field is checked separately and is not automatically imported into Verilog.

### 10. Synthesis

The recorded Vivado synthesis report indicates:
- LUTs: 1
- Flip-Flops: 0
- Bonded I/O: 5
- Synthesis errors: 0

### 11. Project Outcome

The combinational digital controller was implemented using Verilog HDL and verified through behavioral simulation.

The recorded simulation results show 18 passing checks and zero failures.

The project demonstrates basic RTL design, functional verification, four-state simulation behavior, CSV validation, and synthesis analysis.

---

**Internship:** SWYNEX VLSI Design Internship  
**Task:** Task 02 – Write Verilog  
**Project:** Digital Controller Design and Verification using Verilog HDL