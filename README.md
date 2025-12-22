# FPGA Target KnockDown Game  
*A Digital Logic Design project implemented on the Digilent Basys3 FPGA board using Xilinx Vivado Design Suite.*

This project demonstrates the design of a real-time interactive reflex-based game using hardware-driven logic, physical sensor interaction, and VGA display output.

---

## Project Overview

The **KnockDown Game** is a "Whac-A-Mole" style two-hand reflex game implemented entirely in hardware.  
Players physically hit targets detected using **infrared (IR) sensors**, while the game state, score, and timer are displayed on a **VGA monitor** and **7-segment displays**.

The game challenges the player with randomly activated targets, real-time score updates, and a countdown timer to create a complete and engaging hardware gaming experience.

---

## Key Features

- **Real-Time Game Logic**: Target activation, hit detection, and scoring handled synchronously in hardware  
- **Physical Interaction**: 9 IR sensors detect real-world hand movement and generate single-cycle hit pulses  
- **VGA Output**: 640×480 @ 60Hz VGA display with grid-based target rendering  
- **Dynamic Target Randomization**: LFSR-based pseudo-random target selection  
- **Game State Tracking**: Score and countdown timer displayed on VGA and 7-segment displays  
- **Robust Synchronization**: FSM-controlled flow with proper debouncing and edge detection  

---

## Target Hardware

- **FPGA**: Xilinx Artix-7 XC7A35T (Digilent Basys3 Board)  
- **Clock Frequency**:  
  - 100 MHz on-board oscillator  
  - Internally divided clocks for VGA timing and game logic  
- **Development Tools**:  
  - Vivado 2020.1 (Synthesis, Implementation, Timing Analysis)

---

## System Architecture

### Core Modules

- **top.v**  
  Integrates all submodules, manages clock distribution, reset logic, and I/O connections  

- **ir_manager.v**  
  Detects rising edges from IR sensors and generates single-cycle hit pulses  

- **game_fsm.v**  
  Controls game flow with IDLE, PLAY, and WIN states  

- **target_controller.v**  
  Uses an LFSR to pseudo-randomly activate targets across the 3×3 grid  

- **vga_display_grid.v**  
  Generates VGA timing, renders circular targets, and overlays score/timer HUD  

- **seven_seg_driver.v**  
  Drives multiplexed 7-segment displays for score and remaining time  

---

## Timing & Clocking

- **Master Clock**: 100 MHz system clock  
- **Derived Clocks**:
  - VGA pixel clock for 640×480 @ 60Hz timing  
  - Game logic clock synchronized with VGA refresh  
- **Timing Closure**:
  - Worst Negative Slack (WNS): **0.00 ns (Met)**  
  - All setup and hold constraints satisfied after Place & Route  
  - Optimized critical paths for VGA pixel logic and hit detection  

---

## Design Flow

- HDL Sources → Synthesis → Implementation → Bitstream Generation → JTAG Programming

---

## Development Process

- **Hardware Setup**  
  Mounted 9 IR sensors as physical targets on a wooden frame  

- **Clock Configuration**  
  Derived VGA and logic clocks from the 100 MHz system clock  

- **HDL Development**  
  Implemented FSM, sensor processing, VGA rendering, scoring, and timing in Verilog  

- **Simulation**  
  Verified FSM transitions, sensor hit pulses, VGA timing, and randomization using Vivado XSIM  

- **Implementation**  
  Achieved timing closure with optimized VGA math and grid-based rendering  

- **Hardware Testing**  
  Programmed FPGA via JTAG and validated real-time gameplay on physical hardware  

---

## Learning Outcomes

- Strong understanding of **finite state machine design** in real hardware  
- Practical experience with **clock domain management and timing closure**  
- Implementation of **real-time graphics generation** using VGA timing  
- Hands-on exposure to **sensor interfacing and edge detection**  
- Efficient hardware optimization to avoid timing violations  

---

## Future Improvements

- Add **sound effects** using PWM-based audio generation  
- Introduce **difficulty levels** with faster target switching  
- Support **higher VGA resolutions** (800×600, 1024×768)  
- Improve graphics using **animated sprites and transitions**  

---
