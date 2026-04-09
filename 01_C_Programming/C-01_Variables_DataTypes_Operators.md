# C-01 — Variables, Data Types, and Operators
**Module:** C Programming | **Time:** ~2 hours | **Level:** Beginner

---

## Learning Objectives
By the end of this file you will:
- Know all C data types and their sizes
- Understand signed vs unsigned and why it matters in embedded
- Use all operators confidently
- Know what happens at the hardware level (registers, memory)

---

## 1. Why C for Embedded?

C compiles to minimal machine code. You control exactly what happens in memory.
In embedded, you talk directly to hardware registers — C lets you do this.

Python is great for tools. C++ adds object-oriented features.
But bare-metal firmware is almost always written in C.

---

## 2. Data Types

```c
#include <stdint.h>   // Always include this in embedded C!

int main(void) {

    // Standard types — SIZE VARIES by platform (dangerous in embedded!)
    char    a = 'A';       // 1 byte  — character
    int     b = 100;       // 2 or 4 bytes — avoid in embedded
    float   c = 3.14f;     // 4 bytes — floating point
    double  d = 3.14;      // 8 bytes — double precision

    // Fixed-width types from <stdint.h> — USE THESE IN EMBEDDED
    uint8_t   reg = 0xFF;  // 8-bit  unsigned (0 to 255)
    int8_t    temp = -10;  // 8-bit  signed  (-128 to 127)
    uint16_t  adc  = 4095; // 16-bit unsigned (0 to 65535)
    int16_t   vel  = -500; // 16-bit signed
    uint32_t  tick = 0;    // 32-bit unsigned — use for timestamps
    int32_t   err  = -1;   // 32-bit signed
    uint64_t  big  = 0;    // 64-bit unsigned

    return 0;
}
```

> **Rule for embedded:** ALWAYS use `uint8_t`, `uint16_t`, `uint32_t` etc.
> Never use plain `int` — its size depends on the compiler/architecture.

---

## 3. Why Signed vs Unsigned Matters

```c
uint8_t x = 255;
x = x + 1;        // x becomes 0 — wraps around! (0xFF + 1 = 0x00)

int8_t y = 127;
y = y + 1;         // y becomes -128 — overflow!

// In embedded, this matters for:
// - ADC readings (always unsigned: 0 to 4095 for 12-bit)
// - Sensor values (temperature can be negative — use signed)
// - Register values (almost always unsigned)
// - Timestamps (always unsigned — never negative)
```

---

## 4. Constants and Literals

```c
// Decimal
uint32_t a = 1000;

// Hexadecimal — MOST COMMON in embedded (matches register values)
uint32_t b = 0xFF;         // 255 in decimal
uint32_t c = 0x1234ABCD;   // 32-bit hex value

// Binary — useful for bit masks
uint8_t d = 0b10110011;    // Some compilers support this (GCC does)

// Octal — rarely used
uint8_t e = 0177;          // Starts with 0

// Constants — use #define or const
#define MAX_BUFFER_SIZE  256u        // 'u' suffix = unsigned
#define CPU_FREQ_HZ      216000000UL // 'UL' = unsigned long

const uint32_t BAUD_RATE = 115200;
```

---

## 5. Operators

### Arithmetic
```c
uint8_t a = 10, b = 3;
uint8_t sum  = a + b;   // 13
uint8_t diff = a - b;   // 7
uint8_t prod = a * b;   // 30
uint8_t quot = a / b;   // 3  (integer division — drops remainder)
uint8_t rem  = a % b;   // 1  (modulo — very useful in embedded)
```

### Comparison
```c
// Returns 1 (true) or 0 (false)
a == b   // equal
a != b   // not equal
a >  b   // greater than
a <  b   // less than
a >= b   // greater or equal
a <= b   // less or equal
```

### Logical
```c
// && and || work on whole values (0 = false, anything else = true)
if (x > 0 && x < 100)   { }  // both must be true
if (x < 0 || x > 100)   { }  // either true
if (!flag)               { }  // NOT flag
```

### Assignment
```c
x += 5;    // x = x + 5
x -= 5;    // x = x - 5
x *= 2;    // x = x * 2
x /= 2;    // x = x / 2
x %= 10;   // x = x % 10
x++;       // x = x + 1   (post-increment)
++x;       // x = x + 1   (pre-increment)
x--;       // x = x - 1
```

### Bitwise — THE MOST IMPORTANT OPERATORS FOR EMBEDDED
```c
// Covered in depth in C-09, but preview here:
uint8_t reg = 0b10110011;

reg & 0x0F;    // AND  — mask lower 4 bits → 0b00000011
reg | 0x01;    // OR   — set bit 0        → 0b10110011
reg ^ 0x01;    // XOR  — toggle bit 0     → 0b10110010
~reg;          // NOT  — invert all bits  → 0b01001100
reg << 2;      // left shift by 2         → 0b11001100
reg >> 2;      // right shift by 2        → 0b00101100
```

### Ternary
```c
// condition ? value_if_true : value_if_false
uint8_t led = (button_pressed) ? 1 : 0;
```

---

## 6. Type Casting

```c
uint8_t  a = 200;
uint16_t b = (uint16_t)a;    // Safe — widening
uint8_t  c = (uint8_t)b;     // Possible data loss — narrowing

// Common in embedded — reading ADC:
uint16_t adc_raw = 2048;
float voltage = (float)adc_raw / 4096.0f * 3.3f;
// Without cast: adc_raw / 4096 = 0 (integer division!)
```

---

## 7. sizeof() — Know Your Types

```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    printf("uint8_t  = %zu bytes\n", sizeof(uint8_t));   // 1
    printf("uint16_t = %zu bytes\n", sizeof(uint16_t));  // 2
    printf("uint32_t = %zu bytes\n", sizeof(uint32_t));  // 4
    printf("uint64_t = %zu bytes\n", sizeof(uint64_t));  // 8
    printf("float    = %zu bytes\n", sizeof(float));     // 4
    printf("double   = %zu bytes\n", sizeof(double));    // 8
    printf("int      = %zu bytes\n", sizeof(int));       // 4 (x86) or 2 (some MCUs)
    return 0;
}
```

---

## 8. Variables in Memory

```
Stack (local variables):
┌───────────────┐  High address
│   main() vars │
│   a = 10      │  uint8_t → occupies 1 byte
│   b = 3       │  uint8_t → next byte
│   ...         │
└───────────────┘  Low address

In a microcontroller:
- Flash (ROM): where your program code lives
- SRAM: where variables live at runtime
- Registers: 32 CPU registers (R0-R15) — fastest storage
```

---

## 9. Volatile Keyword (Critical for Embedded)

```c
// Without volatile — compiler may optimise away the read:
uint32_t *reg_addr = (uint32_t*)0x40020014;  // GPIO data register
while (*reg_addr == 0) { }   // Compiler might skip this!

// With volatile — forces every read from actual address:
volatile uint32_t *reg_addr = (volatile uint32_t*)0x40020014;
while (*reg_addr == 0) { }   // Always reads from hardware

// Rule: ALWAYS use volatile for:
// 1. Hardware registers
// 2. Variables shared between ISR and main loop
// 3. Variables changed by DMA
volatile uint8_t  data_ready = 0;   // Set by ISR, read by main
volatile uint32_t tick_count = 0;   // Incremented in SysTick ISR
```

---

## 10. Practical Example — LED Blink Register

```c
#include <stdint.h>

// STM32F746 GPIO registers (from datasheet)
#define GPIOI_BASE    0x40022000UL
#define GPIOI_MODER   (*((volatile uint32_t*)(GPIOI_BASE + 0x00)))
#define GPIOI_ODR     (*((volatile uint32_t*)(GPIOI_BASE + 0x14)))

// LED is on PI1
#define LED_PIN  1

void delay(uint32_t count) {
    while (count--);
}

int main(void) {
    // Set PI1 as output (MODER bits 3:2 = 01)
    GPIOI_MODER &= ~(0x3 << (LED_PIN * 2));   // clear bits
    GPIOI_MODER |=  (0x1 << (LED_PIN * 2));   // set as output

    while (1) {
        GPIOI_ODR |=  (1 << LED_PIN);   // LED ON
        delay(1000000);
        GPIOI_ODR &= ~(1 << LED_PIN);   // LED OFF
        delay(1000000);
    }
}
```
This is real bare-metal code — no HAL, no library. Just registers.

---

## Exercises (Do these before moving on)

1. Write a program that declares one variable of each `stdint.h` type and prints all their sizes.

2. What is the result of `(uint8_t)(255 + 1)`? Why? Write code to verify.

3. Convert these to hex manually, then verify in code:
   - 255 → ?
   - 1024 → ?
   - 65535 → ?

4. Write a function that takes two `uint16_t` values and returns their average as a `float`. Be careful with integer division!

5. Declare a `volatile uint8_t flag` that simulates a hardware flag. Write a loop that polls it.

---

## Key Takeaways

- Use `<stdint.h>` types always — never plain `int` in embedded
- `volatile` is mandatory for hardware registers and ISR-shared variables
- Hex is your friend: `0xFF`, `0x1234`, `0x40020014`
- Unsigned wraps around — be careful with subtraction
- `sizeof()` is your friend when debugging memory issues

---

**Next:** C-02 — Control Flow (if/else, loops, switch)
