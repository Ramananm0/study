# C-05 — Pointers Part 1: Concept, Arithmetic, and Embedded Use
**Module:** C Programming | **Time:** ~2 hours | **Level:** Intermediate
> This is the most important file in the C module. Pointers ARE embedded C.

---

## Learning Objectives
- Truly understand what a pointer is (memory address)
- Pointer arithmetic
- Pointers and arrays
- Why pointers are everywhere in embedded (register access, buffers, callbacks)

---

## 1. What Is a Pointer?

A pointer is a variable that holds a **memory address**.

```c
uint32_t value = 42;       // value is stored somewhere in RAM
uint32_t *ptr  = &value;   // ptr holds the ADDRESS of value

// &value  = "address of value"
// *ptr    = "value at the address ptr points to" (dereference)

printf("value     = %u\n",  value);   // 42
printf("&value    = %p\n",  &value);  // e.g. 0x20001000 (RAM address)
printf("ptr       = %p\n",  ptr);     // same: 0x20001000
printf("*ptr      = %u\n", *ptr);     // 42 (dereference)

// Modify through pointer:
*ptr = 100;
printf("value now = %u\n",  value);   // 100 — original changed!
```

Memory picture:
```
Address     Contents
0x20001000  [  42  ]  ← value lives here
0x20001004  [0x20001000] ← ptr lives here, holds address of value
```

---

## 2. Pointer Types

```c
uint8_t  *p8;    // pointer to 8-bit value
uint16_t *p16;   // pointer to 16-bit value
uint32_t *p32;   // pointer to 32-bit value
float    *pf;    // pointer to float
void     *pv;    // generic pointer — can point to anything

// Pointer size = address bus width of CPU
// STM32 (32-bit): pointer is always 4 bytes
// x86_64 (64-bit): pointer is always 8 bytes
```

---

## 3. Pointers and Hardware Registers (The Embedded Way)

This is WHY you need pointers. A hardware register is just a memory address.

```c
// Method 1: Cast an address to a pointer, then dereference
uint32_t *GPIOB_ODR = (uint32_t*)0x40020414;
*GPIOB_ODR = 0x00000001;   // Write 1 to GPIO output register

// Method 2: One-liner macro (you'll see this everywhere)
#define GPIOB_ODR  (*((volatile uint32_t*)0x40020414))
GPIOB_ODR = 0x00000001;    // Cleaner syntax

// Method 3: Struct overlay (used in CMSIS/HAL)
typedef struct {
    volatile uint32_t MODER;    // offset 0x00
    volatile uint32_t OTYPER;   // offset 0x04
    volatile uint32_t OSPEEDR;  // offset 0x08
    volatile uint32_t PUPDR;    // offset 0x0C
    volatile uint32_t IDR;      // offset 0x10
    volatile uint32_t ODR;      // offset 0x14
} GPIO_TypeDef;

#define GPIOB  ((GPIO_TypeDef*)0x40020400)
GPIOB->ODR = 0x00000001;   // cleanest — this is how HAL works internally
```

---

## 4. Pointer Arithmetic

```c
uint32_t arr[4] = {10, 20, 30, 40};
uint32_t *p = arr;   // points to arr[0]

printf("%u\n", *p);        // 10 — arr[0]
printf("%u\n", *(p + 1));  // 20 — arr[1]  (advances by sizeof(uint32_t) = 4 bytes)
printf("%u\n", *(p + 2));  // 30 — arr[2]
printf("%u\n", *(p + 3));  // 40 — arr[3]

p++;                       // advance pointer by 1 element (4 bytes)
printf("%u\n", *p);        // 20

// Pointer arithmetic is in units of the pointed-to type:
uint8_t  *p8  = (uint8_t*)arr;
uint32_t *p32 = arr;

p8  + 1;   // advances 1 byte
p32 + 1;   // advances 4 bytes  ← different!
```

---

## 5. const with Pointers

Four combinations — all matter in embedded:

```c
uint32_t val = 42;
uint32_t other = 99;

// 1. Pointer to mutable data (most common)
uint32_t *p1 = &val;
*p1 = 100;     // OK — can change value
p1  = &other;  // OK — can change where it points

// 2. Pointer to constant data (read-only buffer)
const uint32_t *p2 = &val;
*p2 = 100;     // ERROR — cannot change value
p2  = &other;  // OK — can change pointer

// 3. Constant pointer to mutable data (fixed address)
uint32_t * const p3 = &val;
*p3 = 100;     // OK — can change value
p3  = &other;  // ERROR — cannot change pointer

// 4. Constant pointer to constant data (read-only register)
const uint32_t * const p4 = &val;
*p4 = 100;     // ERROR
p4  = &other;  // ERROR

// In embedded, you see: const uint8_t *data — read-only flash data
// And: uint32_t * const reg — fixed hardware register address
```

---

## 6. Null Pointer and Pointer Validation

```c
uint8_t *p = NULL;   // NULL = 0 — pointer points to nothing

// Always check before dereferencing:
if (p != NULL) {
    *p = 42;   // safe
}

// Common embedded pattern — function returns NULL on error:
uint8_t* find_buffer(uint32_t id) {
    if (id >= MAX_BUFFERS) return NULL;
    return &buffers[id][0];
}

uint8_t *buf = find_buffer(3);
if (buf == NULL) {
    // handle error
}
```

---

## 7. Passing Pointers to Functions (Pass by Reference)

```c
// Pass by VALUE — function gets a copy, original unchanged
void double_value(uint32_t x) {
    x = x * 2;   // only changes local copy
}

// Pass by POINTER — function can modify original
void double_value_ptr(uint32_t *x) {
    *x = (*x) * 2;   // modifies the original variable
}

uint32_t count = 5;
double_value(count);        // count still 5
double_value_ptr(&count);   // count is now 10

// Common embedded pattern — return multiple values via pointers:
void read_sensor(float *temp, float *humidity) {
    *temp     = 25.5f;   // write to caller's variable
    *humidity = 60.0f;
}

float t, h;
read_sensor(&t, &h);   // t = 25.5, h = 60.0
```

---

## 8. Function Pointers (Callbacks)

```c
// Declare a function pointer type
typedef void (*callback_t)(void);

// Functions that match the signature
void led_on(void)  { /* turn LED on  */ }
void led_off(void) { /* turn LED off */ }

// Store and call via function pointer
callback_t action = led_on;
action();   // calls led_on()

action = led_off;
action();   // calls led_off()

// Practical embedded use: interrupt callbacks
typedef void (*irq_handler_t)(void);
irq_handler_t uart_rx_callback = NULL;

void USART1_IRQHandler(void) {
    if (uart_rx_callback != NULL) {
        uart_rx_callback();   // call registered function
    }
}

void my_rx_handler(void) {
    // process received byte
}

// Register callback:
uart_rx_callback = my_rx_handler;
```

---

## 9. Void Pointer — Generic Memory Operations

```c
// memcpy — copies raw bytes (used everywhere in embedded)
void *memcpy(void *dst, const void *src, size_t n);

uint8_t  src[4] = {0xDE, 0xAD, 0xBE, 0xEF};
uint32_t dst;
memcpy(&dst, src, 4);   // dst = 0xEFBEADDE (little-endian on ARM)

// memset — fill memory
uint8_t buffer[256];
memset(buffer, 0, sizeof(buffer));   // zero out buffer
memset(buffer, 0xFF, sizeof(buffer)); // fill with 0xFF
```

---

## 10. Common Pointer Bugs (Know These!)

```c
// BUG 1: Uninitialized pointer (crashes or corrupts memory)
uint32_t *p;
*p = 42;    // DANGER — p points to random address!

// Fix: always initialise
uint32_t *p = NULL;
// or
uint32_t val;
uint32_t *p = &val;

// BUG 2: Dangling pointer (points to freed/out-of-scope memory)
uint32_t *get_bad_ptr(void) {
    uint32_t local = 42;
    return &local;   // DANGER — local destroyed after return!
}

// BUG 3: Buffer overrun
uint8_t arr[4];
for (int i = 0; i <= 4; i++) {   // BUG: should be i < 4
    arr[i] = i;   // arr[4] writes out of bounds!
}

// BUG 4: Integer/pointer size mismatch
uint32_t addr = 0x40020414;
uint32_t *p = addr;         // WARNING: integer to pointer cast
uint32_t *p = (uint32_t*)addr;  // CORRECT: explicit cast
```

---

## Exercises

1. Write a function `void swap(uint32_t *a, uint32_t *b)` that swaps two values using pointers.

2. Write a function `uint32_t sum_array(const uint32_t *arr, uint32_t len)` that sums an array using pointer arithmetic (no `arr[i]` indexing allowed).

3. Implement `void reverse_array(uint8_t *arr, uint32_t len)` using two pointers (one from start, one from end).

4. Write a macro `REG32(addr)` that takes an address and returns a volatile 32-bit reference to it. Use it to toggle a GPIO pin.

5. Implement a simple callback system: a function `register_callback(callback_t fn)` and another function `trigger_callback()` that calls the registered function.

---

## Key Takeaways

- A pointer is just a number — a memory address
- `*ptr` dereferences (gets the value), `&var` gets the address
- Hardware registers are accessed via pointers — this is why they matter
- Always initialise pointers, always check for NULL
- `volatile` + pointer = the correct way to access hardware
- Function pointers enable callbacks — essential for interrupt-driven design

---

**Next:** C-06 — Pointers Part 2 (arrays, strings, pointer to pointer)
