LFSR-MISR Based Built-In Self-Test (BIST) Architecture Using SystemVerilog

1. Project Overview

This project presents the design and simulation of a Built-In Self-Test (BIST) architecture using a Linear Feedback Shift Register (LFSR) and a Multiple Input Signature Register (MISR).

The proposed architecture is designed to test multiple digital circuits by generating test patterns using an LFSR and compacting the output responses using a MISR. A signature comparator is used to compare the generated signature with the expected fault-free signature to identify faulty circuit behaviour.

The system consists of three Circuits Under Test (CUTs):

- Arithmetic Logic Unit (ALU)
- Multiplexer (MUX)
- Counter

The design is implemented using SystemVerilog and simulated using Xilinx Vivado.

2. Project Objectives

- To design an LFSR-based test pattern generator.
- To implement a MISR-based response compaction technique.
- To test multiple digital circuits using a common BIST architecture.
- To perform fault injection and analyse the fault detection capability.
- To compare the generated signatures with the expected signatures.
- To verify the BIST architecture through different simulation test cases.

3. Proposed Architecture

The proposed BIST architecture consists of the following major blocks:

1. LFSR (Linear Feedback Shift Register): Generates pseudo-random test patterns for the circuits under test.

2. Circuits Under Test (CUTs): Three digital circuits (ALU, MUX and Counter) are tested using the generated patterns.

3. MISR (Multiple Input Signature Register): Compacts the output responses of the CUTs into a signature.

4. Signature Comparator: Compares the generated signature with the corresponding expected fault-free signature to identify faulty behaviour.

4. Circuits Under Test (CUTs)

The architecture includes the following three digital circuits:

CUT| Description
ALU| Performs arithmetic and logical operations.
MUX| Selects one of the input signals based on the selection line.
Counter| Performs sequential counting operations.

5. Simulation Test Cases

The BIST architecture is verified using five simulation test cases.

Test Case| Description
TC1| Fault-free condition: All CUTs operate normally.
TC2| ALU fault injection.
TC3| MUX fault injection.
TC4| Simultaneous fault injection in both ALU and MUX.
TC5| Counter fault injection.

These test cases are used to analyse the signature generation and fault detection behaviour of the proposed BIST architecture.

6. Tools and Technologies

- Hardware Description Language: SystemVerilog
- Simulation and Synthesis Tool: Xilinx Vivado
- Verification: SystemVerilog Testbench
- Version Control: Git and GitHub

7. Expected Outcomes

- Successful generation of pseudo-random test patterns using LFSR.
- Successful response compaction using MISR.
- Generation of signatures for the respective CUTs.
- Detection of faulty behaviour through signature comparison.
- Verification of the BIST architecture under fault-free and fault-injected conditions.

8. Applications

- Digital circuit testing
- VLSI testing and verification
- Design-for-Testability (DFT)
- Hardware fault detection
- Built-In Self-Test techniques

9. Future Scope

- FPGA implementation of the proposed BIST architecture.
- Extension to more complex digital circuits.
- Improvement in fault coverage.
- Exploration of advanced test pattern generation techniques.

10. Conclusion

This project demonstrates an LFSR-MISR-based BIST architecture for testing multiple digital circuits. By integrating test pattern generation, response compaction and signature comparison, the proposed design provides a structured approach to identifying faulty circuit behaviour.

The architecture is verified through five simulation test cases using SystemVerilog and Xilinx Vivado.

---

Project Domain: VLSI Design and Design for Testability (DFT)
Language: SystemVerilog
Simulation Tool: Xilinx Vivado
