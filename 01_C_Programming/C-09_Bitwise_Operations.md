# C-09 — Bitwise Operations
**Module:** C Programming | **Time:** ~2 hours | **Level:** Intermediate
> The most used skill in embedded programming. Every register is controlled with these.

---

## Learning Objectives
- Master all 6 bitwise operators
- Set, clear, toggle, and read individual bits
- Build and decode register values like a pro
- Understand masks, flags, and packed data

---

## 1. The 6 Bitwise Operators

```
& = AND     | = OR      ^ = XOR
~ = NOT     << = left shift    >> = right shift
```

Visual truth table (for each bit position):

```
A   B  | A&B  A|B  A^B  ~A
0   0  |  0    0    0    1
0   1  |  0    1    1    1
1   0  |  0    1    1    0
1   1  |  1    1    0    0
```

---

## 2. AND — Masking / Reading Bits

AND forces selected bits to 0. Use it to **read** or **isolate** bits.

```c
uint8_t reg = 0b10110110;   // 0xB6

// Is bit 2 set?
if (reg & (1 << 2)) { /* bit 2 is set */ }   // (1<<2) = 0b00000100

// Read lower nibble (bits 3:0)
uint8_t low  = reg & 0x0F;    // 0b00000110 = 6
// Read upper nibble (bits 7:4)
uint8_t high = (reg >> 4) & 0x0F;   // 0b00001011 = 11

// Read a multi-bit field (bits 4:2 = 3 bits)
uint8_t field = (reg >> 2) & 0x07;  // 0x07 = 0b00000111 (3-bit mask)
// field = bits [4:2] of reg = 0b101 = 5
```

---

## 3. OR — Setting Bits

OR forces selected bits to 1. Use it to **set** bits without changing others.

```c
uint8_t reg = 0b10000000;   // 0x80

reg |= (1 << 2);    // Set bit 2:  reg = 0b10000100
reg |= (1 << 0);    // Set bit 0:  reg = 0b10000101
reg |= 0x0F;        // Set lower 4 bits: reg = 0b10001111

// In STM32 — enable GPIOB clock in RCC_AHB1ENR:
// Bit 1 = GPIOBEN
RCC->AHB1ENR |= (1 << 1);   // set bit 1, leave all others unchanged
```

---

## 4. AND + NOT — Clearing Bits

To clear a bit, AND with the complement of the mask.

```c
uint8_t reg = 0b11111111;

reg &= ~(1 << 3);    // Clear bit 3:  reg = 0b11110111
reg &= ~(0x0F);      // Clear lower 4 bits: reg = 0b11110000

// In STM32 — set GPIO mode to input (bits 3:2 = 00) for pin 1:
// First clear the field, then set new value
GPIOB->MODER &= ~(0x3 << (1 * 2));   // clear bits [3:2]
GPIOB->MODER |=  (0x1 << (1 * 2));   // set to 01 (output mode)
```

---

## 5. XOR — Toggling Bits

XOR flips selected bits. Same bit XOR'd twice returns to original.

```c
uint8_t reg = 0b10110110;

reg ^= (1 << 0);   // toggle bit 0: 0b10110111
reg ^= (1 << 0);   // toggle again:  0b10110110  (back to original)

// LED blink using XOR toggle:
while (1) {
    GPIOB->ODR ^= (1 << LED_PIN);   // toggle LED pin
    HAL_Delay(500);
}
```

---

## 6. NOT — Bitwise Complement

Flips every bit.

```c
uint8_t mask = ~(0x0F);    // 0b11110000 — complement of lower nibble

// Useful for clearing with AND:
uint8_t reg = 0xFF;
reg &= ~(1 << 5);   // clear bit 5
// ~(1<<5) = ~0b00100000 = 0b11011111
```

---

## 7. Shift Operators

```c
// Left shift << multiplies by 2^n
uint8_t a = 1;
a << 0;   // 0b00000001 = 1
a << 1;   // 0b00000010 = 2
a << 2;   // 0b00000100 = 4
a << 3;   // 0b00001000 = 8
a << 7;   // 0b10000000 = 128

// Right shift >> divides by 2^n
uint8_t b = 128;
b >> 1;   // 0b01000000 = 64
b >> 2;   // 0b00100000 = 32
b >> 7;   // 0b00000001 = 1

// WARNING: right shift of signed value is implementation-defined!
int8_t c = -8;   // 0b11111000
c >> 1;   // could be 0b11111100 (-4) or 0b01111100 (124) — compiler decides
// Rule: only right shift unsigned values
```

---

## 8. The 3 Essential Bit Operations

These three patterns cover 90% of embedded register work:

```c
// ── SET a bit ───────────────────────────────
#define BIT_SET(reg, bit)    ((reg) |=  (1U << (bit)))

// ── CLEAR a bit ─────────────────────────────
#define BIT_CLEAR(reg, bit)  ((reg) &= ~(1U << (bit)))

// ── TOGGLE a bit ────────────────────────────
#define BIT_TOGGLE(reg, bit) ((reg) ^=  (1U << (bit)))

// ── READ a bit (returns 0 or 1) ─────────────
#define BIT_READ(reg, bit)   (((reg) >> (bit)) & 1U)

// Usage:
volatile uint32_t *ODR = (volatile uint32_t*)0x40020414;

BIT_SET(*ODR, 5);      // Set pin 5 high
BIT_CLEAR(*ODR, 5);    // Set pin 5 low
BIT_TOGGLE(*ODR, 5);   // Toggle pin 5

if (BIT_READ(*IDR, 5)) {
    // pin 5 is high
}
```

---

## 9. Multi-bit Fields (Register Sub-fields)

Many registers pack multiple settings into one 32-bit value.

```c
// STM32 GPIOx_MODER: 2 bits per pin, 16 pins
// Bits [2n+1 : 2n] control pin n
// 00 = input, 01 = output, 10 = alternate, 11 = analog

#define GPIO_MODER_INPUT  0x0
#define GPIO_MODER_OUTPUT 0x1
#define GPIO_MODER_AF     0x2
#define GPIO_MODER_ANALOG 0x3

void gpio_set_mode(volatile uint32_t *MODER, uint8_t pin, uint8_t mode) {
    *MODER &= ~(0x3U << (pin * 2));    // clear 2-bit field
    *MODER |=  (mode  << (pin * 2));   // set new mode
}

// Read a multi-bit field:
uint8_t get_pin_mode(volatile uint32_t *MODER, uint8_t pin) {
    return (*MODER >> (pin * 2)) & 0x3U;
}

// Example: set pin 5 to output mode
gpio_set_mode(&GPIOB->MODER, 5, GPIO_MODER_OUTPUT);
```

---

## 10. Packing and Unpacking Data

Embedded systems often pack multiple values into one variable (saves RAM/flash).

```c
// Pack: store 4-bit values in a uint16_t
// High byte = sensor A, Low byte = sensor B, each 0–15
uint16_t pack_sensors(uint8_t a, uint8_t b) {
    return ((uint16_t)(a & 0x0F) << 8) | (b & 0x0F);
}

// Unpack:
uint8_t get_sensor_a(uint16_t packed) { return (packed >> 8) & 0x0F; }
uint8_t get_sensor_b(uint16_t packed) { return  packed       & 0x0F; }

// ── Bit field struct (compiler does the packing) ──
typedef struct {
    uint8_t  mode   : 2;    // 2 bits  → 0-3
    uint8_t  speed  : 2;    // 2 bits  → 0-3
    uint8_t  pullup : 1;    // 1 bit   → 0-1
    uint8_t  irq_en : 1;    // 1 bit   → 0-1
    uint8_t  reserved : 2;  // 2 bits padding
} PinConfig;                // total: 8 bits = 1 byte

PinConfig cfg = { .mode=1, .speed=2, .pullup=1, .irq_en=0 };
```

---

## 11. Bit Manipulation for Flags

```c
// Status register — each bit is a flag
#define FLAG_READY    (1 << 0)   // 0x01
#define FLAG_BUSY     (1 << 1)   // 0x02
#define FLAG_ERROR    (1 << 2)   // 0x04
#define FLAG_OVERFLOW (1 << 3)   // 0x08

uint8_t status = 0;

// Set READY flag
status |= FLAG_READY;

// Check if BUSY
if (status & FLAG_BUSY) {
    // device is busy
}

// Clear ERROR flag after handling
status &= ~FLAG_ERROR;

// Check multiple flags at once
if ((status & (FLAG_READY | FLAG_BUSY)) == FLAG_READY) {
    // ready and NOT busy
}
```

---

## 12. Endianness — Byte Order

```c
// Little-endian (ARM Cortex-M default):
// Low byte at low address
uint32_t val = 0x12345678;
// Memory layout: [0x78][0x56][0x34][0x12]

// Big-endian (network byte order):
// High byte at low address
// Memory layout: [0x12][0x34][0x56][0x78]

// Swap endianness:
uint32_t swap32(uint32_t x) {
    return ((x & 0xFF000000) >> 24) |
           ((x & 0x00FF0000) >>  8) |
           ((x & 0x0000FF00) <<  8) |
           ((x & 0x000000FF) << 24);
}

// Your networking background: network protocols use big-endian
// Most MCUs use little-endian → swap when sending/receiving
uint32_t net_val = swap32(local_val);
```

---

## Exercises

1. Write a function `uint8_t count_bits(uint32_t x)` that counts how many bits are set to 1 in `x` (without using any loop more than 32 iterations).

2. Given register value `0xABCD1234`, extract:
   - Bits [31:24] (upper byte)
   - Bits [15:8] (3rd byte)
   - Bits [7:0] (lowest byte)
   - Bits [19:16] (a 4-bit field)

3. Write `void set_field(uint32_t *reg, uint8_t pos, uint8_t width, uint32_t val)` — sets a multi-bit field at position `pos` with `width` bits to value `val`.

4. Using only bitwise operators (no multiplication), multiply `x` by 7. (Hint: 7 = 8 - 1 = (1<<3) - 1)

5. Write a function that reverses the bits of a `uint8_t` (bit 0 becomes bit 7, bit 1 becomes bit 6, etc.).

---

## Key Takeaways

| Operation | Code | Use |
|-----------|------|-----|
| Set bit n | `reg \|= (1 << n)` | Turn on a pin, enable a peripheral |
| Clear bit n | `reg &= ~(1 << n)` | Turn off a pin, disable |
| Toggle bit n | `reg ^= (1 << n)` | Blink LED |
| Read bit n | `(reg >> n) & 1` | Read pin state, check flag |
| Set field | clear then OR | Set mode, speed, etc. |
| Check flag | `reg & FLAG` | Polling status register |

---

**Next:** C-10 — Preprocessor, Macros, and #define
