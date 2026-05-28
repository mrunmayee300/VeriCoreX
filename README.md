# VeriCoreX — Design Verification Fundamentals & UVM Projects

<p align="center">
  <img src="https://img.shields.io/badge/SystemVerilog-UVM-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Verification-Functional%20Coverage-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulator-Synopsys%20VCS-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-AMBA%20APB-red?style=for-the-badge" />
</p>

## Overview

VeriCoreX is a hands-on Design Verification repository focused on building strong industry-oriented verification skills using **SystemVerilog**, **UVM**, **SVA**, and **Functional Coverage**.

The repository contains practical verification projects, reusable UVM testbench components, APB protocol verification environments, assertions, constrained random verification flows, and automation scripts developed during Design Verification training at **ChipEdge** using **Synopsys VCS**.

This project demonstrates real verification methodologies used in semiconductor companies working on ASIC and SoC validation.

---

# Key Highlights

* Full UVM-based APB Protocol Verification Environment
* SystemVerilog Testbench Development
* Assertions using SVA (SystemVerilog Assertions)
* Functional Coverage Collection & Analysis
* Constrained Random Verification
* Python Automation/Scripting
* Verification Components: Driver, Monitor, Sequencer, Scoreboard
* Simulation & Debugging using Synopsys VCS
* Reusable Verification Architecture

---

# Tech Stack

| Category           | Technologies                    |
| ------------------ | ------------------------------- |
| HDL / Verification | SystemVerilog, UVM, Verilog     |
| Assertions         | SVA                             |
| Automation         | Python                          |
| Simulator          | Synopsys VCS                    |
| Protocols          | AMBA APB                        |
| Methodology        | Constrained Random Verification |

---

# Repository Structure

```bash
VeriCoreX/
│
├── APB_UVM/
│   ├── rtl/
│   ├── tb/
│   ├── env/
│   ├── agent/
│   ├── sequence/
│   ├── scoreboard/
│   ├── coverage/
│   ├── assertions/
│   └── tests/
│
├── SystemVerilog_Basics/
├── Assertions/
├── Functional_Coverage/
├── Python_Scripts/
├── Simulation_Logs/
└── README.md
```

---

# Verification Architecture

The APB verification environment follows a layered reusable UVM architecture.

```mermaid
flowchart LR

A[Test Case] --> B[Sequence]
B --> C[Sequencer]
C --> D[Driver]
D --> E[DUT - APB RTL]

E --> F[Monitor]
F --> G[Scoreboard]
F --> H[Coverage Collector]
F --> I[SVA Assertions]

G --> J[Pass/Fail Reports]
H --> K[Coverage Metrics]
I --> L[Protocol Validation]
```

---

# UVM Workflow

The verification workflow implemented in this repository follows an industry-standard constrained-random methodology.

```mermaid
flowchart TD

A[Generate Transactions] --> B[Sequence Items]
B --> C[Driver Converts Transactions to Pin-Level Signals]
C --> D[DUT Execution]
D --> E[Monitor Captures DUT Activity]
E --> F[Scoreboard Comparison]
E --> G[Functional Coverage Sampling]
E --> H[SVA Assertion Checking]

F --> I{Verification Status}
I -->|PASS| J[Test Passed]
I -->|FAIL| K[Debug & Fix]

G --> L[Coverage Closure]
H --> M[Protocol Compliance]
```

---

# APB Verification Features

## Implemented Checks

* APB Read Transactions
* APB Write Transactions
* Address/Data Validation
* Ready & Enable Handshake Verification
* Protocol Timing Checks
* Error Detection Mechanisms
* Functional Coverage Bins
* Assertion-Based Verification

---

# Functional Coverage

The repository includes coverage models for:

* Address Coverage
* Read/Write Operation Coverage
* Transaction Type Coverage
* Corner Case Validation
* Cross Coverage
* Protocol State Coverage

Coverage-driven verification helps ensure maximum verification completeness.

---

# Assertions (SVA)

SystemVerilog Assertions are used for:

* APB Protocol Compliance
* Handshake Validation
* Timing Checks
* Illegal State Detection
* Signal Stability Verification
* Reset Behavior Validation

---

# Python Automation

Python scripts are included for:

* Simulation Automation
* Log Parsing
* Regression Execution
* Coverage Report Handling
* Batch Test Execution

---

# Simulation Flow

```mermaid
sequenceDiagram
    participant User
    participant VCS
    participant Testbench
    participant DUT
    participant Coverage

    User->>VCS: Compile & Run Simulation
    VCS->>Testbench: Start UVM Environment
    Testbench->>DUT: Drive Transactions
    DUT-->>Testbench: Response Signals
    Testbench->>Coverage: Sample Coverage
    Testbench->>VCS: Generate Logs & Reports
    VCS-->>User: Pass/Fail + Coverage Results
```

---

# Getting Started

## Prerequisites

Make sure the following tools are installed:

* Synopsys VCS
* Linux/WSL Environment
* Python 3.x
* Basic UVM Library Setup

---

# Running Simulations

## Compile

```bash
vcs -full64 -sverilog top.sv -ntb_opts uvm
```

## Run Simulation

```bash
./simv
```

## Run with Coverage

```bash
./simv +coverage
```

---

# Learning Outcomes

This repository demonstrates practical experience in:

* ASIC Verification Methodologies
* UVM Testbench Development
* Protocol Verification
* Assertion-Based Verification
* Coverage-Driven Verification
* Debugging RTL/Testbench Issues
* Industry Verification Workflows

---

# Applications

This project is highly relevant for:

* Design Verification Engineer Roles
* ASIC/SoC Verification Internships
* Semiconductor Industry Interviews
* UVM/SystemVerilog Learning
* Verification Methodology Practice

---

# Future Improvements

* AXI Protocol Verification Environment
* Advanced UVM Sequences
* Register Abstraction Layer (RAL)
* UVM Factory Overrides
* Regression Dashboard
* CI/CD Integration for Verification Runs
* Formal Verification Exploration

---

