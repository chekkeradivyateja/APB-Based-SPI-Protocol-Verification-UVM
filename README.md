# APB-Based SPI Protocol Verification Using UVM & RAL

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-UVM%201.1d-blue)
![Simulator](https://img.shields.io/badge/Simulator-QuestaSim-green)
![Coverage](https://img.shields.io/badge/Functional%20Coverage-100%25-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

A complete UVM testbench built from scratch to functionally verify an 
APB-interfaced SPI Master Controller— covering all 4 SPI modes, 
LSB/MSB transmission, RAL-based register verification, self-checking 
scoreboard, and 100% functional coverage.

---

## 📌 Project Overview

|       Item      |                         Details                    |
|-----------------|----------------------------------------------------|
| **DUT**         | SPI Master Controller with APB slave interface     |
| **Protocols**   | APB (config bus) + SPI (serial data bus)           |
| **Methodology** | UVM + RAL, Constrained Random, Functional Coverage |
| **Simulator**   | QuestaSim                                          |
| **Language**    | SystemVerilog, UVM 1.1d                            |
| **Coverage**    | 100% Functional Coverage                           |
| **Tests**       | 10 Tests — Regressed & Merged                      |

---

## 🏗️ Testbench Architecture
## General architecture, not this project's
```
┌─────────────────────────────────────────────┐
│                  UVM ENV                    │
│  ┌──────────────┐    ┌──────────────────┐   │
│  │  APB Agent   │    │    SPI Agent     │   │
│  │  (driver +   │    │  (driver +       │   │
│  │   monitor)   │    │   monitor)       │   │
│  └──────┬───────┘    └────────┬─────────┘   │
│         │  TLM FIFO           │ TLM FIFO    │
│         └────────┬────────────┘             │
│              ┌───▼────────┐                 │
│              │ Scoreboard │                 │
│              └────────────┘                 │
│         ┌──────────────────┐                │
│         │    RAL Model     │                │
│         │  (spi_reg_block) │                │
│         └──────────────────┘                │
└─────────────────────────────────────────────┘
```

---

## 🔌 SPI Modes Verified

| Mode | CPOL | CPHA | SCLK Idle | Sample Edge |
|------|------|------|-----------|-------------|
|  0   |   0  |  0   |   LOW     |   posedge   |
|  1   |   0  |  1   |   LOW     |   negedge   |
|  2   |   1  |  0   |   HIGH    |   negedge   |
|  3   |   1  |  1   |   HIGH    |   posedge   |

---

## 📋 Register Map (APB)

| Address | Register | Access |         Description        |
|---------|----------|--------|----------------------------|
| `3'b000`|   CR1    |   RW   | CPOL, CPHA, SPE, LSB       |
| `3'b001`|   CR2    |   RW   | SPISWAI, BIDIROE           |
| `3'b010`|   BR     |   RW   | SCLK frequency (SPPR, SPR) |
| `3'b101`|   DR     |   RW   | TX/RX Data Register        |

---

## ✅ RAL — Register Abstraction Layer

- Frontdoor access — goes through APB bus, drives PSEL/PENABLE/PADDR/PWDATA  
- Backdoor access — bypasses APB via DPI for direct RTL signal read  
- All registers verified: CR1 (`0xFF` ✓), CR2 (`0x19` ✓), BR (`0x13` ✓)

---

## 🐛 Key Bugs Debugged

|          Bug             |            Root Cause            |                 Fix                    |
|--------------------------|----------------------------------|----------------------------------------|
| SIGSEGV in build_phase   | `set()` called after `create()`  | Call `set()` before `create()`         |
| SPI driver hung          | Missed SS pulse(sequential flow) | Fork APB→SPI sequences                 |
| Scoreboard MOSI mismatch | Stale `a_xtns` used              | Queue-based sync with `apb_write_q[$]` |
| RAL always read 0 for DR | TX register clears after transfer| Verify DR via MOSI comparison          |
| Low power test hang      | Phase 2 started during Phase 1   | `#15000` wait + fork                   |

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/APB-SPI-Verification-UVM.git
cd APB-SPI-Verification-UVM

# 2. Launch QuestaSim and source the run script
cd sim/
vsim -do run.do
```

---

## 📊 Coverage Results

- ✅ APB covergroup — PADDR, PWDATA, PRDATA, PSEL, PENABLE, PREADY, PSLVERR + cross coverage  
- ✅ SPI covergroup — SS, MOSI, MISO, interrupt, all 4 modes, LSB/MSB, low power  
- ✅ **100% functional coverage achieved across 10 regression tests**

---


## 🙋 Author

Divya Teja Chekkera
