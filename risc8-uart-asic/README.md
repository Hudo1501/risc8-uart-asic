# RISC8 CPU + UART ASIC — From RTL to GDSII on SKY130

> A Verilog 8-bit multi-cycle RISC CPU with a program ROM, 16-byte data RAM and a memory-mapped UART (115,200 baud, 8N1), taken through simulation, synthesis, equivalence checking, gate-level simulation, static timing analysis and place-and-route with open-source tools.

**Project status:** RTL and gate-level simulation pass, LEC proves 306/306 points, and a GDSII layout was generated. At the 200 MHz target the **typical corner (TT) passes**, but the **slow corner (SS) has setup violations (WNS −2.758 ns)**. This is not tapeout-ready, and no silicon or FPGA-board validation is claimed.

**Design language:** Verilog · **PDK:** SKY130 HD · **Tools:** Icarus Verilog, GTKWave, Yosys, OpenSTA, LibreLane 3.0.17 / OpenROAD, KLayout · **Follow-on project:** [AXI4-Lite RISC8 SoC](https://github.com/Hudo1501/axi4lite-risc8-soc)

![Routed layout](screenshot/F1_OpenROAD_Routed.png)

## Contents

1. [Overview](#1-overview)
2. [System architecture](#2-system-architecture)
3. [CPU and instruction set](#3-cpu-and-instruction-set)
4. [UART and memory map](#4-uart-and-memory-map)
5. [Repository structure](#5-repository-structure)
6. [Getting started](#6-getting-started)
7. [Verification](#7-verification)
8. [Synthesis and timing](#8-synthesis-and-timing)
9. [Physical design and signoff](#9-physical-design-and-signoff)
10. [Limitations and next steps](#10-limitations-and-next-steps)
11. [Credits](#11-credits)

## 1. Overview

After reset, the CPU prints `OK!\r\n` over the UART, then echoes every received byte, passing it through data RAM on the way.

| Component | Specification |
| --- | --- |
| CPU | 8-bit datapath, 16-bit instructions, FETCH → DECODE → EXECUTE (3 clocks) |
| Registers | 8 × 8-bit, `r0` reads as zero |
| Program memory | 256 × 16-bit ROM written in Verilog |
| Data memory | 16 × 8-bit RAM built from flip-flops |
| UART | 8N1, 115,200 baud, 2-flip-flop synchronizer on RX |
| Clock target | 200 MHz (`CLKS_PER_BIT = 1736`) |
| Chip pins | `clk`, `rst_n`, `uart_rx`, `uart_tx`, `halted` |

## 2. System architecture

```mermaid
flowchart LR
    ROM["prog_rom\n256 x 16"] -->|instr| CPU["risc8_core\nregfile + ALU + FSM"]
    CPU -->|pc| ROM
    CPU <--> DEC{"address decode"}
    DEC <--> RAM["data_ram\n0x00-0x0F"]
    DEC -->|0xF0| TX["uart_tx"]
    TX -->|"0xF1 status"| DEC
    RX["uart_rx\n2-FF sync"] -->|"0xF2 data"| DEC
    TX --> PTX([uart_tx])
    PRX([uart_rx]) --> RX
```

![Top-level schematic](screenshot/F2_Schematic_Top.png)

| CPU core | ALU |
| --- | --- |
| ![CPU](screenshot/F3_Schematic_CPU.png) | ![ALU](screenshot/F4_Schematic_ALU.png) |

## 3. CPU and instruction set

| Opcode | Instruction | Operation |
| --- | --- | --- |
| `0` | `NOP` | — |
| `1`–`5` | `ADD SUB AND OR XOR rd, rs1, rs2` | `rd = rs1 op rs2` |
| `6`, `7` | `SHL`, `SHR rd, rs1` | shift by one bit |
| `8` | `LDI rd, imm` | `rd = imm` |
| `9` | `ADDI rd, imm` | `rd = rd + imm` |
| `A` | `LD rd, [rs1]` | `rd = mem[rs1]` |
| `B` | `ST rd, [rs1]` | `mem[rs1] = rd` |
| `C`, `D` | `BEQZ`, `BNEZ rd, addr` | branch on `rd == 0` / `rd != 0` |
| `E` | `JMP addr` | `pc = addr` |
| `F` | `HALT` | stop until reset |

Operands are latched in DECODE, which splits the register-read → ALU → write-back path to help timing.

## 4. UART and memory map

| Address | Register | Access |
| --- | --- | --- |
| `0x00`–`0x0F` | Data RAM | read / write |
| `0xF0` | TX data | write: starts a frame |
| `0xF1` | Status: bit 0 `tx_busy`, bit 1 `rx_valid` | read |
| `0xF2` | RX data | read: clears `rx_valid` |

The receiver checks the start bit at its midpoint and samples each data bit mid-bit, LSB first. Software polls the status register; there are no interrupts.

| UART TX | UART RX |
| --- | --- |
| ![TX](screenshot/F5_Schematic_UART_TX.png) | ![RX](screenshot/F6_Schematic_UART_RX.png) |

| Synchronizer (RTL) | Synchronizer (SKY130 mapped) |
| --- | --- |
| ![RTL](screenshot/F7_Synchronizer_RTL.png) | ![SKY130](screenshot/F8_Synchronizer_SKY130.png) |

## 5. Repository structure

```text
risc8-uart-asic/
├── .gitignore
├── README.md
├── Presentation.pdf
├── Makefile
├── config.json                 # LibreLane, 200 MHz
├── config_100mhz.json          # LibreLane, 100 MHz option
├── rtl/
│   ├── risc8_uart_top.v
│   ├── risc8_core.v
│   ├── alu.v
│   ├── regfile.v
│   ├── prog_rom.v
│   ├── data_ram.v
│   ├── uart_tx.v
│   └── uart_rx.v
├── tb/
│   └── tb_risc8_uart.v
├── constraints/
│   ├── risc8_uart.sdc
│   └── risc8_uart_100mhz.sdc
├── scripts/
│   ├── run_sim.sh, run_sim_jitter.sh
│   ├── run_synth.sh, run_lec.sh, run_gls.sh
│   ├── run_sta.sh, sta.tcl
│   ├── run_sta_jitter.sh, sta_jitter.tcl
│   └── signoff_summary.cpp
└── screenshot/                 # schematics, waveforms, layouts, logs
```

## 6. Getting started

**Simulation** needs only Icarus Verilog (GTKWave optional):

```bash
make sim          # expected: TEST PASSED, ends at 9,650 ns
make sim_jitter   # jittery clock: 4.424 - 5.596 ns periods, TEST PASSED
gtkwave sim/tb_risc8_uart.vcd
```

**Synthesis, STA and layout** need LibreLane (Docker) and the SKY130 PDK:

```bash
librelane --dockerized                 # open the tool shell
make synth sta sta_jitter              # inside the tool shell
exit
make lec gls                           # needs Yosys and the SKY130 liberty file
make flow                              # 200 MHz -> runs/run_200mhz
make summary                           # TT PASS/FAIL table
./scripts/signoff_summary runs/run_200mhz ss
```

## 7. Verification

| Level | Result |
| --- | --- |
| RTL simulation (self-checking) | 7/7 bytes (`O K ! \r \n A z`), 0 errors |
| Jitter simulation | 1,926 periods between 4.424 and 5.596 ns, test passes |
| Logic equivalence (RTL vs netlist) | 306/306 proven, 0 unproven |
| Gate-level simulation (functional cell models, no SDF) | PASS, 7 bytes at the real baud rate |

In RTL simulation the testbench uses 16 clocks per bit (80 ns) to keep runs short. The ASIC uses 1736.

![Full timeline](screenshot/F12_Waveform_Full_Timeline.png)

| TX frame of `O` (0x4F) | RX and echo |
| --- | --- |
| ![TX frame](screenshot/F17_Waveform_UART_TX_Frame.png) | ![RX echo](screenshot/F18_Waveform_UART_RX_Echo.png) |

**Clock-domain crossing**

![CDC](screenshot/F11_Waveform_CDC.png)

<details>
<summary>GTKWave captures and terminal log</summary>

![Reset](screenshot/F9_GTKWave_Reset.png)
![UART TX start](screenshot/F10_GTKWave_UART_TX.png)
![GLS and LEC log](screenshot/F13_Terminal_GLS_LEC.png)

</details>

## 8. Synthesis and timing

Mapped cell area: **14,139.81 µm²**.

Pre-layout STA, typical library, 5 ns clock, 0.25 ns uncertainty:

| Check | Worst slack | TNS |
| --- | ---: | ---: |
| Setup | +1.313 ns | 0 |
| Hold | +0.115 ns | 0 |

Raising clock uncertainty to model jitter:

| Check | Still passes | Fails |
| --- | --- | --- |
| Setup | +0.063 ns at 1.50 ns | −0.437 ns at 2.00 ns |
| Hold | +0.015 ns at 0.35 ns | −0.035 ns at 0.40 ns |

## 9. Physical design and signoff

| Floorplan | Power distribution | Final GDSII (KLayout) |
| --- | --- | --- |
| ![Floorplan](screenshot/F14_Floorplan.png) | ![PDN](screenshot/F15_PDN.png) | ![GDS](screenshot/F16_KLayout_GDSII.png) |

Die 178.46 × 189.18 µm · core area 27,705.3 µm² · 3,520 instances.

Post-layout results at 200 MHz:

| Metric | TT (25 °C, 1.80 V) | SS (100 °C, 1.60 V) |
| --- | ---: | ---: |
| Setup worst slack (ns) | +0.852 | **−2.758** |
| Setup TNS (ns) | 0.000 | **−300.697** |
| Hold worst slack (ns) | +0.308 | +0.345 |
| Hold TNS (ns) | 0.000 | 0.000 |
| Reported clock skew (ns) | 0.032 | 0.048 |
| DRC / LVS / antenna errors | 0 / 0 / 0 | 0 / 0 / 0 |
| Summary checks | 10/10 pass | 8/10 pass |

## 10. Limitations and next steps

- **SS setup timing is not closed** at 200 MHz. `config_100mhz.json` and `constraints/risc8_uart_100mhz.sdc` provide a 100 MHz variant (`CLKS_PER_BIT = 868`); its layout results are not reported here.
- Slew and capacitance warnings remain at SS; reset loading and floating nets still need investigation.
- Gate-level simulation is functional only. Timing is checked by STA.
- RTL simulation cannot demonstrate physical metastability.

## 11. Credits

The RTL, testbench, scripts and constraints follow the course lab manual *P4 Lab Manual: RISC8 CPU + UART, RTL to GDSII* (GUVI | HCL). The implementation runs, measurements and screenshots reported here are from this project. The course material remains the property of its authors, so no open-source license is attached to this repository.
