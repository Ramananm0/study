# Embedded Engineer Study Plan
### Background: 2 Years Network Engineering Experience
### Time per file: ~2 hours | Total: ~80+ hours of structured learning

---

## How to use this folder

1. Read each `.md` file top to bottom
2. Type every code example yourself — don't copy-paste
3. Complete the exercises at the end of each file
4. Tick off files as you finish them

---

## Recommended Order (Week by Week)

| Week | Module | Files |
|------|--------|-------|
| 1–2 | C Programming Basics | C-01 to C-06 |
| 3–4 | C Advanced (critical for embedded) | C-07 to C-12 |
| 5 | Digital Electronics | DE-01 to DE-03 |
| 6–7 | Bare-Metal Coding | BM-01 to BM-08 |
| 8–9 | STM32 Specific | STM-01 to STM-08 |
| 10 | RTOS / FreeRTOS | RTOS-01 to RTOS-05 |
| 11 | C++ for Embedded | CPP-01 to CPP-05 |
| 12 | Python for Embedded | PY-01 to PY-06 |
| 13 | Networking (builds on your background) | NET-01 to NET-06 |
| 14 | DBMS | DB-01 to DB-04 |
| 15 | Tools & Debugging | TOOL-01 to TOOL-05 |

---

## Full File List

### Module 1 — C Programming (12 files)
```
C-01  Variables, Data Types, Operators
C-02  Control Flow — if, loops, switch
C-03  Functions, Scope, Recursion
C-04  Arrays and Strings
C-05  Pointers — Part 1 (concept, arithmetic)     ← MOST IMPORTANT
C-06  Pointers — Part 2 (function ptrs, arrays)   ← MOST IMPORTANT
C-07  Structs, Unions, Enums, Bitfields
C-08  Memory Management — stack, heap, malloc/free
C-09  Bitwise Operations                           ← MOST IMPORTANT FOR EMBEDDED
C-10  Preprocessor, Macros, #define
C-11  State Machines in C                          ← KEY EMBEDDED PATTERN
C-12  Linked Lists and Data Structures in C
```

### Module 2 — C++ for Embedded (5 files)
```
CPP-01  OOP — Classes, Objects, Constructors
CPP-02  Inheritance, Polymorphism, Virtual
CPP-03  Templates and RAII
CPP-04  C++ STL basics (vector, map, string)
CPP-05  C++ for Embedded (no RTTI, no exceptions, constexpr)
```

### Module 3 — Python (6 files)
```
PY-01  Python Basics (types, control flow, functions)
PY-02  OOP in Python
PY-03  File I/O, JSON, CSV
PY-04  pyserial — Talk to your STM32 from PC
PY-05  Python for Embedded Testing and Automation
PY-06  NumPy and SciPy for Signal Processing
```

### Module 4 — Bare-Metal Coding (8 files)
```
BM-01  Microcontroller Architecture (CPU, memory map, registers)
BM-02  GPIO — Registers, Input/Output, Pull-up/down
BM-03  Interrupts — NVIC, ISR, priority, EXTI
BM-04  Timers — Basic counting, delays, PWM
BM-05  UART — Serial communication bare-metal
BM-06  SPI — Master/slave, timing, registers
BM-07  I2C — Addressing, ACK, multi-master
BM-08  DMA — Direct Memory Access, circular mode
```

### Module 5 — STM32 (8 files)
```
STM-01  STM32 Family, CubeMX, Project Structure
STM-02  HAL vs LL vs Register-level — When to use what
STM-03  Clock Tree — RCC, PLL, peripheral clocks
STM-04  GPIO and EXTI with HAL
STM-05  Timers — TIM basic, PWM, input capture, encoder
STM-06  UART/USART — DMA-based, ring buffer
STM-07  SPI and I2C — HAL + real sensor examples
STM-08  ADC, DAC, and DMA on STM32
```

### Module 6 — RTOS / FreeRTOS (5 files)
```
RTOS-01  RTOS Concepts — tasks, scheduling, preemption
RTOS-02  FreeRTOS Tasks — create, priority, stack
RTOS-03  Queues and Semaphores
RTOS-04  Mutexes and Event Groups
RTOS-05  FreeRTOS on STM32 — real project integration
```

### Module 7 — Networking for Embedded (6 files)
```
NET-01  TCP/IP stack in embedded context (builds on your background)
NET-02  MQTT — IoT messaging protocol
NET-03  HTTP/REST on embedded (ESP32/STM32)
NET-04  CAN Bus — automotive/industrial protocol
NET-05  Modbus RTU/TCP — industrial standard
NET-06  BLE basics for embedded
```

### Module 8 — DBMS (4 files)
```
DB-01  SQL Fundamentals — CREATE, INSERT, SELECT, UPDATE
DB-02  Joins, Relationships, Normalization
DB-03  SQLite — Embedded database, use in Python/C
DB-04  InfluxDB / Time-series for IoT sensor data
```

### Module 9 — Digital Electronics (3 files)
```
DE-01  Number Systems — Binary, Hex, Octal, Two's complement
DE-02  Logic Gates, Boolean Algebra, Karnaugh Maps
DE-03  Flip-flops, Registers, ADC/DAC Theory
```

### Module 10 — Tools and Debugging (5 files)
```
TOOL-01  Git — version control for embedded projects
TOOL-02  Make and CMake — build systems
TOOL-03  GDB — debugging bare-metal and Linux
TOOL-04  Oscilloscope and Logic Analyzer — reading signals
TOOL-05  Unit Testing — Unity framework for C
```

---

## Your Network Background Advantage

You already know deeply:
- OSI model, TCP/IP, UDP, routing, switching
- VLANs, NAT, firewalls
- Probably Cisco CLI, network troubleshooting

This helps you in embedded because:
- NET-01 to NET-06 will feel familiar — just a different stack
- UART/SPI/I2C are like serial protocols you already understand
- CAN bus is like a deterministic Ethernet
- MQTT is like a lightweight pub/sub you can map to messaging concepts you know
- Modbus TCP/RTU — the industrial world's "HTTP"

---

## Key Tools to Install

| Tool | Purpose | Download |
|------|---------|---------|
| STM32CubeIDE | STM32 development | st.com/stm32cubeide |
| STM32CubeMX | Pin/clock config | st.com/stm32cubemx |
| Python 3.8+ | Already installed | — |
| VSCode | Code editor | code.visualstudio.com |
| Git | Version control | git-scm.com |
| Keil MDK / IAR | Alternative IDEs | keil.com |
| SEGGER Ozone | J-Link debugger | segger.com |
| Wireshark | Network + CAN capture | wireshark.org |
| SQLiteStudio | SQLite GUI | sqlitestudio.pl |

---

## Progress Tracker

Copy and paste — check off as you go:

### Module 1 — C
- [ ] C-01 Variables and Data Types
- [ ] C-02 Control Flow
- [ ] C-03 Functions
- [ ] C-04 Arrays and Strings
- [ ] C-05 Pointers Part 1
- [ ] C-06 Pointers Part 2
- [ ] C-07 Structs, Unions, Enums
- [ ] C-08 Memory Management
- [ ] C-09 Bitwise Operations
- [ ] C-10 Preprocessor and Macros
- [ ] C-11 State Machines
- [ ] C-12 Data Structures

### Module 2 — C++
- [ ] CPP-01 OOP Basics
- [ ] CPP-02 Inheritance
- [ ] CPP-03 Templates and RAII
- [ ] CPP-04 STL
- [ ] CPP-05 Embedded C++

### Module 3 — Python
- [ ] PY-01 Python Basics
- [ ] PY-02 OOP
- [ ] PY-03 File I/O
- [ ] PY-04 pyserial
- [ ] PY-05 Embedded Testing
- [ ] PY-06 NumPy/SciPy

### Module 4 — Bare-Metal
- [ ] BM-01 MCU Architecture
- [ ] BM-02 GPIO
- [ ] BM-03 Interrupts
- [ ] BM-04 Timers
- [ ] BM-05 UART
- [ ] BM-06 SPI
- [ ] BM-07 I2C
- [ ] BM-08 DMA

### Module 5 — STM32
- [ ] STM-01 CubeMX Setup
- [ ] STM-02 HAL vs LL
- [ ] STM-03 Clock Tree
- [ ] STM-04 GPIO and EXTI
- [ ] STM-05 Timers
- [ ] STM-06 UART/USART
- [ ] STM-07 SPI and I2C
- [ ] STM-08 ADC, DAC, DMA

### Module 6 — RTOS
- [ ] RTOS-01 Concepts
- [ ] RTOS-02 Tasks
- [ ] RTOS-03 Queues and Semaphores
- [ ] RTOS-04 Mutexes
- [ ] RTOS-05 FreeRTOS on STM32

### Module 7 — Networking
- [ ] NET-01 TCP/IP Embedded
- [ ] NET-02 MQTT
- [ ] NET-03 HTTP/REST
- [ ] NET-04 CAN Bus
- [ ] NET-05 Modbus
- [ ] NET-06 BLE

### Module 8 — DBMS
- [ ] DB-01 SQL Fundamentals
- [ ] DB-02 Joins
- [ ] DB-03 SQLite
- [ ] DB-04 InfluxDB

### Module 9 — Digital Electronics
- [ ] DE-01 Number Systems
- [ ] DE-02 Logic Gates
- [ ] DE-03 Flip-flops and ADC

### Module 10 — Tools
- [ ] TOOL-01 Git
- [ ] TOOL-02 Make/CMake
- [ ] TOOL-03 GDB
- [ ] TOOL-04 Oscilloscope
- [ ] TOOL-05 Unit Testing
