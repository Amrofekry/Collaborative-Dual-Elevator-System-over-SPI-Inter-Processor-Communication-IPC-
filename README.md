[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/wgyqY83G)


# STM32F401VE — Collaborative Dual-Elevator System over SPI IPC

> **Course:** Embedded Systems Level 1 (Cortex-M4)  
> **Project Type:** Distributed Reactive System & Hardware IPC Challenge  
> **Target MCU:** STM32F401VE (×2)  
> **Toolchain:** ARM GCC + CMake + Ninja  
> **Simulator:** Proteus 8

---

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Hardware & IO Mapping](#hardware--io-mapping)
4. [SPI IPC Protocol](#spi-ipc-protocol)
5. [Task Allocation Algorithm](#task-allocation-algorithm)
6. [Finite State Machine](#finite-state-machine)
7. [Software Engineering Requirements](#software-engineering-requirements)
8. [Project Structure](#project-structure)
9. [Building the Project](#building-the-project)
10. [Proteus Simulation](#proteus-simulation)
11. [Fast VT Timing Configuration](#fast-vt-timing-configuration)
12. [Evaluation Rubric](#evaluation-rubric)
13. [References](#references)

---

## Overview

This project implements a coordinated two-elevator control system serving **4 floors** across **two independent STM32F401VE microcontrollers** linked via a Full-Duplex hardware SPI bus.

- **Master MCU** acts as the central dispatcher and directly controls **Elevator A**.
- **Slave MCU** controls **Elevator B** and receives commands via the SPI IPC link.
- A **Master-driven Task Allocation Algorithm** optimizes floor-call assignments based on elevator direction, position, and state — simple Round-Robin or "Nearest Idle Only" is explicitly forbidden per the project spec.

All drivers are written at the **bare-metal register level** (no HAL/CubeMX abstraction). The application layer sits cleanly on top of these drivers, separating concerns between hardware control and elevator logic.

---

## System Architecture

```
┌───────────────────────────────────┐        ┌───────────────────────────────────┐
│         MASTER MCU (Board A)      │        │         SLAVE MCU (Board B)       │
│  ┌─────────────┐  ┌────────────┐  │  SPI2  │  ┌────────────┐  ┌─────────────┐ │
│  │  Dispatcher │  │ Elevator A │  │◄──────►│  │ Elevator B │  │  SPI Slave  │ │
│  │  (Allocator)│  │    FSM     │  │8-byte  │  │    FSM     │  │  (pre-load) │ │
│  └─────────────┘  └────────────┘  │ frame  │  └────────────┘  └─────────────┘ │
│                                   │        │                                   │
│  Inputs: Cabin btns, Hallway      │        │  Inputs: Cabin btns, Floor sensors│
│          calls, Floor sensors,    │        │          Emergency stop            │
│          Emergency stop           │        │                                   │
│  Outputs: PWM motor LED, UART TX  │        │  Outputs: PWM motor LED, UART TX  │
└───────────────────────────────────┘        └───────────────────────────────────┘
```

**Register-level drivers provided:**

| Driver | Peripherals |
|--------|------------|
| `Rcc`  | Clock enable for all peripherals |
| `Gpio` | Pin mode, output type, pull, alternate function |
| `Exti` | Edge-triggered external interrupts |
| `Nvic` | Priority grouping, enable, priority assignment |
| `Timer`| Base timer, up-counting, interrupt generation |
| `Pwm`  | Timer output compare, duty-cycle update |
| `Usart`| Async TX, polling TX for telemetry |
| `Spi`  | Full-duplex master (polling 8-byte burst) and slave (interrupt-driven) |

---

## Hardware & IO Mapping

### Core Pins (Both Boards)

| Function | Pin | Direction |
|---|---|---|
| PWM motor LED | PA6 (TIM3_CH1) | Output |
| UART TX | PA9 (USART1) | Output |
| UART RX | PA10 (USART1) | Input |
| SPI2 SCK | PB13 | Master: Output / Slave: Input |
| SPI2 MISO | PB14 | Master: Input / Slave: Output |
| SPI2 MOSI | PB15 | Master: Output / Slave: Input |
| SPI2 CS / Frame Sync | PA4 | Master: Output / Slave: EXTI Input |

### Inputs (EXTI-only, Asynchronous)

| Input Device | Master MCU (Board A) | Slave MCU (Board B) |
|---|---|---|
| Cabin Floor Buttons | 4 buttons — internal call requests | 4 buttons — internal call requests |
| Emergency Stop | 1 button — highest NVIC priority | 1 button — highest NVIC priority |
| Hallway Floor Calls | 6 buttons: U1, D2, U2, D3, U3, D4 | None (received via SPI from Master) |
| Floor Sensors | 4 sensors — position tracking | 4 sensors — position tracking |

> All hallway call buttons are wired only to the Master. The Slave receives hallway state through the SPI packet, never directly.

### Outputs

| Output | Description |
|---|---|
| Motor Simulation LED (PWM) | Duty cycle = speed: 0% Stop · 20% Slow · 100% Full |
| UART Telemetry | Status update to PC terminal every 200 ms (non-blocking) |

> See `PROTEUS_GUIDE.md` for complete button/sensor pin assignments on Port D.

---

## SPI IPC Protocol

The two MCUs exchange state over **hardware SPI2** on PB13/PB14/PB15. The master initiates a short 8-byte polling transaction every **25 ms**; the slave is interrupt-driven and pre-loads its TX byte before the master clocks the frame.

### Packet Structure (8 bytes, Full-Duplex)

```
 Byte 0   Byte 1       Byte 2         Byte 3         Byte 4–6      Byte 7
┌────────┬────────────┬──────────────┬──────────────┬─────────────┬──────────┐
│ 0xA5   │ FSM State  │ Current Floor│ Target Floor │  Reserved   │ Checksum │
│ Header │ (enum u8)  │  (1–4)       │  (1–4)       │  / Flags    │  (XOR)   │
└────────┴────────────┴──────────────┴──────────────┴─────────────┴──────────┘
```

- **Header** `0xA5` — frame start sentinel; receiver discards packets not starting with this byte.
- **FSM State** — encodes `IDLE`, `MOVING_UP`, `MOVING_DOWN`, `DOORS_OPEN`, `EMERGENCY`.
- **Checksum** — XOR of bytes 0–6; verified on receipt to detect noise/glitches.
- **Comm Fault** — if the master does not receive a valid packet within a timeout window, it sets a fault flag, takes all hallway calls itself, and the slave enters Independent/Emergency mode.

### SPI Driver Notes

- **Master:** polling 8-byte burst, CS toggled manually via PA4.
- **Slave:** interrupt-driven; TX register pre-loaded before master clocks the frame (no race on first byte).
- **Critical sections** wrap all reads and writes to the shared SPI RX/TX buffers in both master and slave contexts.
- PB3/PB4/PB5 are avoided intentionally — they conflict with the SWD debug pins. All SPI is on **SPI2 only**.

---

## Task Allocation Algorithm

The Master is the "brain." Every time a hallway call button is pressed, it runs the following priority-ordered decision logic:

```
Hallway Call Received
        │
        ▼
┌───────────────────────────────┐
│ 1. Comm Fault?                │──YES──► Master takes all calls
│    (SPI timeout detected)     │         Slave → Independent mode
└───────────────────────────────┘
        │ NO
        ▼
┌───────────────────────────────┐
│ 2. Immediate Match?           │──YES──► Assign to that elevator
│    Elevator at floor AND IDLE │
└───────────────────────────────┘
        │ NO
        ▼
┌───────────────────────────────┐
│ 3. Perfect Match?             │──YES──► Assign to that elevator
│    Moving toward floor in     │
│    same direction as call     │
└───────────────────────────────┘
        │ NO
        ▼
┌───────────────────────────────┐
│ 4. Passed Match?              │──YES──► Assign (lower priority)
│    Same direction but already │
│    passed the target floor    │
└───────────────────────────────┘
        │ NO
        ▼
┌───────────────────────────────┐
│ 5. Opposite Direction?        │──YES──► Do NOT assign yet;
│    Moving away from call dir  │         re-evaluate after path
└───────────────────────────────┘
        │ NO
        ▼
┌───────────────────────────────┐
│ 6. Idle Match                 │──────► Assign to nearest IDLE
│    No directional match found │         elevator
└───────────────────────────────┘
```

> Simple Round-Robin and "Nearest Idle Only" strategies are **explicitly forbidden** by the project specification.

---

## Finite State Machine

Each elevator runs an independent FSM. State transitions are driven by EXTI events (floor sensors, buttons) and software timer flags — **never by polling delays**.

```
                    ┌─────────────────┐
          ┌────────►│      IDLE       │◄────────────────┐
          │         └────────┬────────┘                 │
          │                  │ Call assigned             │
          │                  ▼                           │
          │         ┌─────────────────┐                 │
          │         │   MOVING_UP /   │                 │
          │         │   MOVING_DOWN   │                 │
          │         └────────┬────────┘                 │
          │                  │ Floor sensor fires        │
          │                  ▼                           │
          │         ┌─────────────────┐                 │
          │         │   DOORS_OPEN    │─────────────────┘
          │         └─────────────────┘  Door timer expires
          │
          │  Emergency stop (highest NVIC priority)
          ▼
   ┌─────────────────┐
   │    EMERGENCY    │  (halts motor, sends flag via SPI)
   └─────────────────┘
```

**PWM duty cycle by state:**

| State | Duty Cycle |
|---|---|
| IDLE / DOORS_OPEN | 0% |
| MOVING (slow approach) | 20% |
| MOVING (full speed) | 100% |

---

## Software Engineering Requirements

| Requirement | Implementation |
|---|---|
| `volatile` keyword | All flags shared between ISRs and the main FSM loop |
| Critical sections | `Enter_Critical()` / `Exit_Critical()` wrapping SPI RX/TX buffer access |
| Non-blocking timing | All delays via hardware timers + interrupts; polling allowed only for UART telemetry output |
| FSM design | Both elevators implemented as explicit state machines |
| Concurrency safety | No shared variable modified in both ISR and main without protection |

**Bonus (+5 pts):** Implement **DMA** for the 200 ms UART telemetry report, achieving zero CPU overhead for the status output.

---

## Project Structure

```
dual-elevator-spi/
├── CMakeLists.txt
├── cmake/
│   └── ArmToolchain.cmake          # Set your ARM GCC path here
├── src/
│   ├── main.c                      # Entry point, role-selected at compile time
│   ├── drivers/
│   │   ├── rcc.c / rcc.h
│   │   ├── gpio.c / gpio.h
│   │   ├── exti.c / exti.h
│   │   ├── nvic.c / nvic.h
│   │   ├── timer.c / timer.h
│   │   ├── pwm.c / pwm.h
│   │   ├── usart.c / usart.h
│   │   └── spi.c / spi.h
│   └── app/
│       ├── elevator_fsm.c / .h     # FSM for both elevators
│       ├── dispatcher.c / .h       # Master allocation algorithm
│       ├── spi_protocol.c / .h     # Packet build, parse, checksum
│       └── critical.h              # Enter/Exit critical section macros
├── PROTEUS_GUIDE.md                # Full Proteus wiring & configuration
└── LAB_PREP.md                     # Register map, PWM math, packet diagram
```

---

## Building the Project

### Prerequisites

- ARM GCC toolchain (e.g. `arm-none-eabi-gcc`)
- CMake ≥ 3.20
- Ninja build system

### Step 1 — Set toolchain path

Edit `cmake/ArmToolchain.cmake` and point `TOOLCHAIN_PREFIX` to your ARM GCC installation.

### Step 2 — Build Master firmware

```bash
cmake -S . -B build-master -G Ninja -DELEVATOR_ROLE=MASTER
cmake --build build-master
```

### Step 3 — Build Slave firmware

```bash
cmake -S . -B build-slave -G Ninja -DELEVATOR_ROLE=SLAVE
cmake --build build-slave
```

### Output HEX files

| File | Load onto |
|---|---|
| `build-master/dual-elevator-spi.hex` | Master STM32F401VE |
| `build-slave/dual-elevator-spi.hex` | Slave STM32F401VE |

---

## Proteus Simulation

Refer to **`PROTEUS_GUIDE.md`** for the complete step-by-step wiring guide. Key points:

- Both STM32F401VE ICs share the SPI2 bus: connect PB13 (SCK), PB14 (MISO), PB15 (MOSI), and PA4 (CS) across the two boards.
- Floor call buttons and hallway sensors are wired to **Port D** on both boards.
- Load the respective `.hex` files into each MCU component in Proteus before running the simulation.
- UART virtual terminal connects to PA9/PA10 on each board for telemetry monitoring.

---

## Fast VT Timing Configuration

These values are active by default (optimized for fast simulation verification):

| Parameter | Fast VT Value | Original Value |
|---|---|---|
| Telemetry period | 200 ms | 500 ms |
| SPI exchange period | 25 ms | 50 ms |
| Floor travel simulation | 400 ms/floor | 1000 ms/floor |
| Door open time | 600 ms | 1500 ms |
| Input port | Port D | Port D |

> SPI uses **hardware SPI2** on PB13/PB14/PB15 to avoid the PB3/PB4/PB5 debug-pin conflict present in earlier Port-D builds.

---

## Evaluation Rubric

| Category | Weight | Key Criteria |
|---|---|---|
| IPC Reliability | 30% | Robust SPI exchange, no glitched data, correct checksum, non-blocking master/slave drivers |
| Algorithm Quality | 20% | Strict adherence to directional optimization rules, system efficiency |
| Race Condition Handling | 20% | Correct `volatile` usage, atomic access, critical sections; no hangs under rapid button presses |
| Architecture | 15% | Clean driver/application separation, hardware-based scheduler |
| Functionality | 15% | Emergency stop instant response, PWM speed ramp, accurate UART telemetry |
| **Bonus** | +5 pts | DMA-driven UART telemetry with zero CPU overhead |

---

## References

- `PROTEUS_GUIDE.md` — Proteus wiring, component placement, and simulation configuration.
- `LAB_PREP.md` — Full register map (RCC, GPIO, EXTI, NVIC, TIM, SPI, UART base addresses), PWM PSC/ARR calculations for 10 kHz, and the 8-byte SPI packet diagram.
- STM32F401xE Reference Manual (RM0368) — authoritative register-level documentation.
- Cortex-M4 Generic User Guide — NVIC priority grouping, SysTick, and memory-mapped register access.
