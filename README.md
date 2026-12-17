<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-light.svg" width="880" alt="Lohitaksh Sindhe, RTL design and verification">
  </picture>
</div>

> *I write the RTL, then I write the testbench that is supposed to catch me.*

Second-year B.Tech EEE at **ABV-IIITM Gwalior**, focusing on digital design and RTL verification. Every shipped block pairs clean synthesizable RTL with a self-checking reference model, deliberately injected `BUG_x` mutations to prove the testbench catches regressions, and GitHub Actions CI on every push.

---

## Shipped RTL

| Block | Verification | Mutants | CI |
| :--- | :--- | :---: | :--- |
| [**sync-fifo-verilog**](https://github.com/sindhelohitaksh/sync-fifo-verilog) | Directed T1–T10, 20k random cycles | `4 / 4` | [![test](https://github.com/sindhelohitaksh/sync-fifo-verilog/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/sync-fifo-verilog/actions/workflows/test.yml) |
| [**alu32-sv**](https://github.com/sindhelohitaksh/alu32-sv) | 10 ops + flags, 100k random vectors | `5 / 5` | [![test](https://github.com/sindhelohitaksh/alu32-sv/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/alu32-sv/actions/workflows/test.yml) |
| [**fsm-seq-handshake**](https://github.com/sindhelohitaksh/fsm-seq-handshake) | Mealy detector + FSM, 5k cycles | `5 / 5` | [![test](https://github.com/sindhelohitaksh/fsm-seq-handshake/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/fsm-seq-handshake/actions/workflows/test.yml) |
| [**uart-tx-sv**](https://github.com/sindhelohitaksh/uart-tx-sv) | 8N1 valid/ready, 14.6k cycles | `5 / 5` | [![test](https://github.com/sindhelohitaksh/uart-tx-sv/actions/workflows/test.yml/badge.svg)](https://github.com/sindhelohitaksh/uart-tx-sv/actions/workflows/test.yml) |

### [sync-fifo-verilog](https://github.com/sindhelohitaksh/sync-fifo-verilog)

`Verilog` · [RTL](https://github.com/sindhelohitaksh/sync-fifo-verilog/blob/main/rtl/sync_fifo.v) · [Testbench](https://github.com/sindhelohitaksh/sync-fifo-verilog/blob/main/tb/tb_sync_fifo.v) · [Test Plan](https://github.com/sindhelohitaksh/sync-fifo-verilog/blob/main/docs/test_plan.md)

Parameterized single-clock FIFO with `full`, `empty`, and occupancy `count` flags, plus safe overflow and underflow protection. Verified across directed corner cases and 20,000 random cycles at two depths (`16` and `4`), catching all four injected RTL bugs.

### [alu32-sv](https://github.com/sindhelohitaksh/alu32-sv)

`SystemVerilog` · [RTL](https://github.com/sindhelohitaksh/alu32-sv/blob/main/rtl/alu32.sv) · [Testbench](https://github.com/sindhelohitaksh/alu32-sv/blob/main/tb/tb_alu32.sv) · [Test Plan](https://github.com/sindhelohitaksh/alu32-sv/blob/main/docs/test_plan.md)

32-bit combinational ALU supporting 10 operations with `zero`, `carry`, `overflow`, and `negative` status flags. Verified with 100,000 random vectors and directed edge matrices against a reference model, catching all five injected bugs.

### [fsm-seq-handshake](https://github.com/sindhelohitaksh/fsm-seq-handshake)

`SystemVerilog` · [RTL](https://github.com/sindhelohitaksh/fsm-seq-handshake/blob/main/rtl/fsm_handshake.sv) · [Testbench](https://github.com/sindhelohitaksh/fsm-seq-handshake/blob/main/tb/tb_fsm_handshake.sv) · [Test Plan](https://github.com/sindhelohitaksh/fsm-seq-handshake/blob/main/docs/test_plan.md)

Overlapping 4-bit Mealy sequence detector and parameterized `ready`/`busy`/`done` handshake FSM. Verified against cycle-accurate golden models over 5,000 fixed-seed random cycles, catching all five injected bugs.

### [uart-tx-sv](https://github.com/sindhelohitaksh/uart-tx-sv)

`SystemVerilog` · [RTL](https://github.com/sindhelohitaksh/uart-tx-sv/blob/main/rtl/uart_tx.sv) · [Testbench](https://github.com/sindhelohitaksh/uart-tx-sv/blob/main/tb/tb_uart_tx.sv) · [Test Plan](https://github.com/sindhelohitaksh/uart-tx-sv/blob/main/docs/test_plan.md)

Parameterized 8N1 UART transmitter with `tx_valid`/`tx_ready` handshaking and zero-gap back-to-back frame streaming. Verified against cycle-accurate golden models and an 8N1 serial decoder across `DIV=8` and default `DIV=434` (`50 MHz` / `115200` baud) over 14,620 cycles, catching all five injected bugs.

---

## Building Next

| Block | Target Spec | Status |
| :--- | :--- | :--- |
| **RV32I core** | Five-stage pipeline, hazard detection, runs a compiled C program | `● building` |
| **INT8 MAC** | Pipelined multiply-accumulate, timing closed in synthesis | `● building` |
| **async FIFO** | Two clock domains, gray-coded pointers, CDC safe | `○ next` |
| **AXI4-Lite slave** | Self-checking verification environment beyond standalone TBs | `○ next` |

---

## Toolchain

| Area | Tools |
| :--- | :--- |
| **HDL & Simulation** | `Verilog` · `SystemVerilog` · `Icarus Verilog` · `Verilator` |
| **Debug & Automation** | `GTKWave` · `GNU Make` · `GitHub Actions` · `git` |
| **Practice** | HDLBits — all problems solved |

---

## Elsewhere

> Open to **RTL Design** or **Verification** internships for **Summer 2028**.

[LinkedIn](https://www.linkedin.com/in/lohitaksh-sindhe-a35a5b382/) &nbsp;·&nbsp; [premsai5142@gmail.com](mailto:premsai5142@gmail.com)
