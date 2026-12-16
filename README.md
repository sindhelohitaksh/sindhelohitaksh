<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" width="880" alt="Lohitaksh Sindhe, RTL design and verification">
  </picture>
</div>

> I write the RTL, then I write the testbench that is supposed to catch me.

Second-year B.Tech EEE at ABV-IIITM Gwalior, heading for digital design and verification. Every repo below ships a self-checking testbench, deliberately injected bugs to prove the testbench bites, and CI that runs both on every push.

## shipped

### [sync-fifo-verilog](https://github.com/sindhelohitaksh/sync-fifo-verilog)

`Verilog` &nbsp; [![test](https://github.com/sindhelohitaksh/sync-fifo-verilog/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/sync-fifo-verilog/actions/workflows/test.yml)

Parameterized single-clock FIFO with full, empty and occupancy flags, and safe overflow and underflow. Directed corner cases plus 20,000 random cycles at two depths, then four injected RTL bugs, all caught.

### [alu32-sv](https://github.com/sindhelohitaksh/alu32-sv)

`SystemVerilog` &nbsp; [![test](https://github.com/sindhelohitaksh/alu32-sv/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/alu32-sv/actions/workflows/test.yml)

32-bit combinational ALU, 10 operations, zero, carry, overflow and negative flags. 100,000 random vectors checked against a reference model, then five injected bugs, all caught.

### [fsm-seq-handshake](https://github.com/sindhelohitaksh/fsm-seq-handshake)

`SystemVerilog` &nbsp; [![test](https://github.com/sindhelohitaksh/fsm-seq-handshake/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/fsm-seq-handshake/actions/workflows/test.yml)

Overlapping 4-bit Mealy sequence detector and a parameterized ready/busy/done handshake FSM. Cycle-accurate golden models, 5,000 fixed-seed random cycles, then five injected bugs, all caught.

## building

| block | what it has to do | status |
| :--- | :--- | :--- |
| **RV32I core** | five-stage pipeline, hazard detection, runs a compiled C program | building |
| **INT8 MAC** | pipelined multiply-accumulate, timing closed in synthesis | building |
| **async FIFO** | two clock domains, gray-coded pointers, no metastability | next |
| **AXI4-Lite slave** | a verification environment, not only a testbench | next |

## toolchain

`Verilog` `SystemVerilog` `Icarus Verilog` `Verilator` `GTKWave` `GNU Make` `GitHub Actions` `git`

HDLBits: all problems solved.

## elsewhere

Looking for an RTL design or verification internship for summer 2028.

[LinkedIn](https://www.linkedin.com/in/lohitaksh-sindhe-a35a5b382/) &nbsp;·&nbsp; [premsai5142@gmail.com](mailto:premsai5142@gmail.com)
