# 🧠 Simple Processor Design

This project is a **simple processor** implemented in Verilog HDL. The processor contains basic modules that together simulate a simple CPU architecture.

---

## 📐 Architecture Overview

![Processor Architecture](https://drive.google.com/uc?export=view&id=12nc1bq0xxzflSuSN3P4vS3CPaD8LRmeF)

The processor consists of:

- **Accumulator (register_ac)**: Stores arithmetic/logic results.
- **Instruction Register (register_ir)**: Stores the currently executing instruction.
- **ALU**: Performs arithmetic and logic operations.
- **Program Counter (counter_pc)**: Points to the address of the next instruction.
- **Memory (memory_inst)**: Holds both instructions and data.
- **Controller (controller_inst)**: Generates control signals.
- **Phase Generator (counter_clk)**: Handles execution phases.
- **Address Multiplexer (address_mux)**: Selects the address input to memory.
- **Driver**: Handles data movement onto shared buses.

---

## 📌 Note:
 The tests folder was provided by the internship instructor and used to validate the processor design.
