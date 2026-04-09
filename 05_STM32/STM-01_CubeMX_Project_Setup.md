# STM-01 — STM32 Family, CubeMX, and Project Structure
**Module:** STM32 | **Time:** ~2 hours | **Level:** Beginner-Intermediate

---

## Learning Objectives
- Know the STM32 family and pick the right MCU
- Set up STM32CubeIDE and CubeMX
- Understand the generated project structure
- Know what every generated file does
- Write your first bare-metal blink without HAL

---

## 1. STM32 Family Overview

```
STM32F0/F1/F3  → Entry-level Cortex-M0/M3/M4  → 48-168MHz, basic peripherals
STM32F4        → High-performance Cortex-M4F   → 168MHz, FPU, USB HS, Ethernet
STM32F7        → High-performance Cortex-M7    → 216MHz, FPU, LCD controller (YOUR BOARD)
STM32H7        → Top-performance Cortex-M7     → 480MHz, dual-core, L1 cache
STM32L0/L1/L4  → Ultra-low-power              → Deep sleep 50nA, coin cell
STM32G0/G4     → General purpose Cortex-M0+/M4 → Cost-optimised, good for production
STM32WB        → Wireless Cortex-M4/M0+        → BLE + Zigbee on-chip
STM32MP1       → Application processor (Linux) → Cortex-A7 + Cortex-M4
```

Your board: **STM32F746G-DISCO** = STM32F746NGH6
- Cortex-M7 @ 216MHz
- 1MB Flash + 320KB SRAM
- FPU (single + double precision)
- 4.3" LCD (480×272), touchscreen
- Ethernet, USB OTG HS, Camera interface
- All the peripherals you need for learning

---

## 2. CubeMX — The Pin Configurator

CubeMX generates the startup code so you can focus on your application.

### Install
Download from: st.com/stm32cubemx

### Workflow
```
1. New Project → Select MCU (STM32F746NGHx)
2. Pinout view → configure each pin:
   - Click pin → assign function (GPIO, UART, SPI, etc.)
3. Configuration tab → set peripheral parameters:
   - UART: baud rate, word length, parity
   - SPI: mode, CPOL/CPHA, prescaler
   - Timer: prescaler, period, PWM
4. Clock Configuration tab:
   - Set PLL to reach 216MHz system clock
   - Configure APB1/APB2 bus clocks
5. Project Manager:
   - Set project name and path
   - IDE: STM32CubeIDE
6. Generate Code
```

---

## 3. Generated Project Structure

```
MyProject/
├── Core/
│   ├── Inc/
│   │   ├── main.h              ← pin defines (PA5, GPIO_PIN_5, etc.)
│   │   ├── stm32f7xx_hal_conf.h ← which HAL modules to include
│   │   └── stm32f7xx_it.h      ← ISR declarations
│   └── Src/
│       ├── main.c              ← YOUR APPLICATION CODE GOES HERE
│       ├── stm32f7xx_hal_msp.c ← MSP: low-level peripheral init
│       ├── stm32f7xx_it.c      ← ISR definitions (SysTick, UART, etc.)
│       └── system_stm32f7xx.c  ← SystemInit(), clock setup
│
├── Drivers/
│   ├── CMSIS/                  ← ARM architecture headers
│   │   ├── Include/
│   │   │   ├── core_cm7.h      ← Cortex-M7 core registers
│   │   │   └── cmsis_gcc.h     ← GCC intrinsics
│   │   └── Device/ST/STM32F7xx/
│   │       └── Include/
│   │           └── stm32f746xx.h ← ALL register definitions for F746
│   └── STM32F7xx_HAL_Driver/   ← HAL source files
│       ├── Inc/
│       └── Src/
│
├── startup_stm32f746xx.s       ← Assembly startup, vector table
├── STM32F746NGHx_FLASH.ld      ← Linker script (RAM/Flash layout)
└── MyProject.ioc               ← CubeMX project file
```

---

## 4. What main.c Looks Like (Generated)

```c
/* USER CODE BEGIN Includes */
#include "app.h"          // YOUR code goes between USER CODE tags
/* USER CODE END Includes */

int main(void) {
    /* MCU Configuration: don't touch this */
    HAL_Init();
    SystemClock_Config();

    /* Initialize peripherals: don't touch this */
    MX_GPIO_Init();
    MX_USART6_UART_Init();

    /* USER CODE BEGIN 2 */
    App_Run();   // call your code here
    /* USER CODE END 2 */

    while (1) {
        /* USER CODE BEGIN WHILE */
        /* USER CODE END WHILE */
    }
}
```

**RULE:** Only write code between `USER CODE BEGIN` and `USER CODE END` comments.
CubeMX regenerates the file but preserves these sections.
Everything outside gets overwritten.

---

## 5. The Linker Script — Understanding Memory Layout

```ld
/* STM32F746NGHx_FLASH.ld */
MEMORY {
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K   /* 1MB Flash */
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 320K    /* 320KB SRAM */
    ITCMRAM (rwx): ORIGIN = 0x00000000, LENGTH = 16K    /* Instruction TCM */
}

SECTIONS {
    .text : {             /* Code goes in Flash */
        *(.isr_vector)    /* vector table first */
        *(.text*)         /* all .text sections */
        *(.rodata*)       /* read-only data */
    } > FLASH

    .data : {             /* Initialized variables */
        /* Loaded from Flash, copied to RAM at startup */
    } > RAM AT > FLASH

    .bss : {              /* Uninitialized variables (zero-initialized) */
    } > RAM

    ._stack : {           /* Stack at top of RAM */
        . = ALIGN(8);
        _estack = ORIGIN(RAM) + LENGTH(RAM);
    }
}
```

Memory map summary for STM32F746:
```
0x00000000 │ ITCM RAM (16KB) — ultra-fast instruction cache
0x08000000 │ Flash (1MB) — your code
0x20000000 │ DTCM RAM (64KB) — ultra-fast data cache
0x20010000 │ SRAM1 (240KB) — regular RAM
0x20050000 │ SRAM2 (16KB)
0x40000000 │ APB1 peripherals (UART4, SPI2, I2C1, TIM2...)
0x40010000 │ APB2 peripherals (USART1, SPI1, TIM1...)
0x40020000 │ AHB1 peripherals (GPIO, DMA, RCC...)
0x50000000 │ AHB2 peripherals (USB OTG)
0xE0000000 │ Cortex-M7 core peripherals (NVIC, SysTick, SCB)
```

---

## 6. HAL — The Hardware Abstraction Layer

HAL wraps register access in readable functions:

```c
// Without HAL (register-level):
GPIOI->MODER &= ~(3 << (1 * 2));
GPIOI->MODER |=  (1 << (1 * 2));
GPIOI->ODR   |=  (1 << 1);

// With HAL:
GPIO_InitTypeDef init = {0};
init.Pin  = GPIO_PIN_1;
init.Mode = GPIO_MODE_OUTPUT_PP;
init.Pull = GPIO_NOPULL;
HAL_GPIO_Init(GPIOI, &init);
HAL_GPIO_WritePin(GPIOI, GPIO_PIN_1, GPIO_PIN_SET);

// HAL trade-off:
// ✓ Portable between STM32 families
// ✓ Handles edge cases for you
// ✗ Overhead (~2-10x slower than direct register)
// ✗ HAL bugs do exist (rare but real)
// Rule: use HAL for learning, LL or registers for production critical paths
```

---

## 7. Your First Program — LED Blink

After CubeMX setup (LED on PI1, clock 216MHz):

```c
/* main.c — in USER CODE BEGIN WHILE */

/* Method 1: HAL (simplest) */
while (1) {
    HAL_GPIO_TogglePin(GPIOI, GPIO_PIN_1);
    HAL_Delay(500);   // 500ms
}

/* Method 2: Register-level (fastest) */
while (1) {
    GPIOI->ODR ^= (1 << 1);    // toggle PI1
    HAL_Delay(500);             // still use HAL for delay (SysTick)
}

/* Method 3: Busy-wait (no HAL at all) */
void delay_ms(uint32_t ms) {
    // Approximate: 216MHz → ~216000 cycles/ms
    for (uint32_t i = 0; i < ms * 21600; i++) {
        __NOP();   // do nothing (prevents compiler optimizing away)
    }
}
while (1) {
    GPIOI->ODR ^= (1 << 1);
    delay_ms(500);
}
```

---

## 8. Debugging in STM32CubeIDE

```
1. Connect ST-Link USB
2. Run → Debug As → STM32 Cortex-M Application
3. Breakpoints: click left margin of a line
4. Watch variables: right-click variable → Add to Watch
5. Memory view: Window → Show View → Memory
6. Peripheral registers: Window → Show View → EmbSysReg

Key debugging tricks:
- SWV (Serial Wire Viewer): printf without UART
  - Enable in debug config: SWV → Core Clock 216MHz
  - Use ITM_SendChar() in code
  - SWV Data Trace Timeline shows output

- Fault handler decode:
  void HardFault_Handler(void) {
      uint32_t *sp = ...; // stack pointer
      uint32_t pc  = sp[6]; // Program Counter at fault
      // Feed PC to: arm-none-eabi-addr2line -e firmware.elf 0x08003ABC
  }
```

---

## Exercises

1. Create a new STM32CubeIDE project for STM32F746G-DISCO. Configure the LED pin (PI1) as output in CubeMX. Write a blink program that changes rate based on the user button (PC13).

2. Read the linker script. Calculate: if your .text section is 45KB and .data is 8KB and .bss is 12KB — how much Flash and RAM is used? How much remains?

3. Open `stm32f746xx.h` and find the definition of `GPIOI`. What address is it? What is the offset of `ODR`?

4. Enable SWV in STM32CubeIDE and use `ITM_SendChar()` to output "Hello" without using any UART — verify in the SWV console.

---

## Key Takeaways

- CubeMX generates boilerplate — always write your code in USER CODE tags
- Linker script defines Flash/RAM layout — understand it
- HAL = portable + safe + slower; Registers = fast + full control
- Every peripheral has a base address in the memory map
- ST-Link + SWD is your debugging connection — learn it well

---

**Next:** STM-02 — HAL vs LL vs Register-level
