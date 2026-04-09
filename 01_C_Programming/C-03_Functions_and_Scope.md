# C-03 — Functions and Scope
**Module:** C Programming | **Time:** ~2 hours | **Level:** Beginner

---

## Learning Objectives
- Write and call functions in C
- Understand scope: local, global, static
- Pass by value vs pass by pointer
- Understand the call stack and stack frames
- Write reusable, modular embedded code

---

## 1. Function Basics

```c
// Syntax:
// return_type function_name(parameter_type param_name, ...) { body }

// Declaration (prototype) — in .h file
uint16_t adc_read(uint8_t channel);

// Definition — in .c file
uint16_t adc_read(uint8_t channel) {
    ADC1->SQR3 = channel;
    ADC1->CR2 |= ADC_CR2_SWSTART;
    while (!(ADC1->SR & ADC_SR_EOC)) {}    // wait for conversion
    return (uint16_t)ADC1->DR;
}

// void function — does not return a value
void led_toggle(void) {
    GPIOI->ODR ^= (1 << 1);
}

// Call:
uint16_t raw = adc_read(0);
led_toggle();
```

---

## 2. Parameters — Pass by Value vs Pass by Pointer

```c
// ── Pass by VALUE ───────────────────────────────────────────
// A COPY of the value is made. Original is unchanged.
void double_value(int x) {
    x = x * 2;    // only changes the local copy
}

int a = 5;
double_value(a);
// a is still 5!

// ── Pass by POINTER ─────────────────────────────────────────
// The address is passed. Function can modify the original.
void double_value_ptr(int *x) {
    *x = *x * 2;   // modifies the value at address x
}

int a = 5;
double_value_ptr(&a);
// a is now 10!

// ── Embedded example: return multiple values ─────────────────
// C can only return one value. Use output parameters for multiple.
typedef struct {
    float roll;
    float pitch;
    float yaw;
} Euler_t;

void quaternion_to_euler(float q0, float q1, float q2, float q3,
                          Euler_t *out) {
    out->roll  = atan2f(2*(q0*q1 + q2*q3), 1 - 2*(q1*q1 + q2*q2));
    out->pitch = asinf(2*(q0*q2 - q3*q1));
    out->yaw   = atan2f(2*(q0*q3 + q1*q2), 1 - 2*(q2*q2 + q3*q3));
}

// Call:
Euler_t angles;
quaternion_to_euler(q0, q1, q2, q3, &angles);
// angles.roll, angles.pitch, angles.yaw are now filled
```

---

## 3. Scope — Where Variables Live

```c
// ── Global scope ─────────────────────────────────────────────
// Defined outside all functions. Visible everywhere in the file.
static uint8_t g_error_count = 0;   // file-scope global (static)

// ── Local scope ──────────────────────────────────────────────
void process(void) {
    uint8_t local_var = 42;   // only visible inside process()
    // local_var destroyed when function returns
}
// local_var does NOT exist here

// ── Block scope ───────────────────────────────────────────────
for (int i = 0; i < 10; i++) {
    int temp = buffer[i];   // temp only lives inside the for block
}
// temp does NOT exist here

// ── static local ─────────────────────────────────────────────
// Persists across function calls (lives in .data/.bss, not stack)
void count_calls(void) {
    static uint32_t call_count = 0;   // initialized once, persists
    call_count++;
    printf("Called %lu times\n", call_count);
}
count_calls();   // "Called 1 times"
count_calls();   // "Called 2 times"
count_calls();   // "Called 3 times"
```

---

## 4. static Keyword — Two Different Uses

```c
// ── static on a LOCAL variable: persistent lifetime ──────────
void uart_get_byte(uint8_t *out) {
    static uint8_t last_byte = 0;   // remembers last value between calls
    if (UART_DataAvailable()) {
        last_byte = UART_Read();
    }
    *out = last_byte;
}

// ── static on a GLOBAL variable/function: file-private ───────
// Only visible in THIS .c file — won't conflict with other files
static uint8_t tx_buffer[256];
static uint16_t tx_head = 0;
static uint16_t tx_tail = 0;

static void tx_buffer_push(uint8_t byte) {   // private helper
    tx_buffer[tx_head] = byte;
    tx_head = (tx_head + 1) % 256;
}

// Rule: make everything static unless it needs to be public
// This prevents naming conflicts across .c files
```

---

## 5. The Call Stack

```
RAM:
┌──────────────────┐  ← top of RAM (0x20050000 for STM32F746)
│   Stack          │  grows downward ↓
│  ┌────────────┐  │
│  │ main frame │  │  local vars of main()
│  ├────────────┤  │
│  │ foo frame  │  │  local vars of foo() ← current SP
│  └────────────┘  │
│                  │
│   Heap           │  grows upward ↑ (malloc/free)
│                  │
│   .bss           │  uninitialized globals (zero'd)
│   .data          │  initialized globals
│   .text          │  code (in Flash, not RAM)
└──────────────────┘
```

```c
// Stack frame is created when you call a function:
// - return address pushed
// - parameters pushed
// - local variables allocated

// Stack OVERFLOW risk:
// - Large local arrays
// - Deep recursion
// - Interrupt during deep call chain

// Bad: 10KB local array eats your entire stack
void bad_function(void) {
    uint8_t big_array[10000];   // ← stack overflow on most MCUs!
    // ...
}

// Good: put large buffers in global or static scope
static uint8_t big_array[10000];   // in .bss — safe
void good_function(void) {
    // work with big_array
}
```

---

## 6. Function Pointers — Callback Pattern

```c
// A function pointer holds the address of a function
// Syntax: return_type (*name)(param_types)

typedef void (*callback_t)(uint8_t event);

// Function that matches the signature:
void on_button_press(uint8_t event) {
    if (event == BTN_SHORT) led_toggle();
    if (event == BTN_LONG)  enter_sleep();
}

// Register the callback:
callback_t user_callback = NULL;

void button_register_callback(callback_t cb) {
    user_callback = cb;
}

// In ISR, call the callback:
void EXTI0_IRQHandler(void) {
    if (user_callback != NULL) {
        user_callback(detect_press_type());
    }
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_0);
}

// Usage:
button_register_callback(on_button_press);

// Table of function pointers (state machine):
typedef void (*state_handler_t)(void);
state_handler_t state_table[] = {
    handle_idle,    // STATE_IDLE = 0
    handle_run,     // STATE_RUN  = 1
    handle_error,   // STATE_ERROR= 2
};
state_table[current_state]();   // call current state handler
```

---

## 7. inline Functions vs Macros

```c
// Macro — text substitution, no type checking
#define SQUARE(x)  ((x) * (x))
// Problem: SQUARE(a++) increments twice!

// inline function — type-safe, debuggable
static inline uint32_t square(uint32_t x) {
    return x * x;
}
// square(a++) only increments once

// inline suggestion — compiler may or may not obey
// For embedded, use __attribute__((always_inline)) to force it
static __attribute__((always_inline)) inline uint32_t clamp_u8(int32_t x) {
    if (x < 0)   return 0;
    if (x > 255) return 255;
    return (uint32_t)x;
}
```

---

## 8. Organizing Code — Header and Source Files

```
project/
├── Core/
│   ├── Inc/
│   │   ├── uart_driver.h      ← public interface (declarations)
│   │   └── main.h
│   └── Src/
│       ├── uart_driver.c      ← implementation (definitions)
│       └── main.c
```

```c
// uart_driver.h — public interface
#ifndef UART_DRIVER_H          // include guard
#define UART_DRIVER_H

#include <stdint.h>

// Public types
typedef enum {
    UART_OK      = 0,
    UART_ERR_TIMEOUT,
    UART_ERR_OVERRUN,
} UART_Status_t;

// Public function declarations
UART_Status_t UART_Init(uint32_t baud);
UART_Status_t UART_Send(const uint8_t *data, uint16_t len);
UART_Status_t UART_Recv(uint8_t *data, uint16_t len, uint32_t timeout_ms);

#endif // UART_DRIVER_H

// uart_driver.c — implementation
#include "uart_driver.h"
#include "stm32f7xx_hal.h"

// Private (static) variables — NOT visible outside this file
static UART_HandleTypeDef h_uart;
static uint8_t rx_ring[256];
static volatile uint16_t rx_head = 0;
static volatile uint16_t rx_tail = 0;

// Private helper
static void flush_rx(void) {
    rx_head = rx_tail = 0;
}

// Public function definition
UART_Status_t UART_Init(uint32_t baud) {
    h_uart.Instance        = USART6;
    h_uart.Init.BaudRate   = baud;
    // ...
    return (HAL_UART_Init(&h_uart) == HAL_OK) ? UART_OK : UART_ERR_TIMEOUT;
}
```

---

## Exercises

1. Write a function `map_range(int32_t x, int32_t in_min, int32_t in_max, int32_t out_min, int32_t out_max)` that maps x from one range to another (like Arduino's `map()`). Handle the case where `in_max == in_min`.

2. Write a `ring_buffer` module: `ring_buf.h` and `ring_buf.c` with `RingBuf_Init`, `RingBuf_Write`, `RingBuf_Read`, `RingBuf_IsEmpty`, `RingBuf_IsFull`. Use static for private variables.

3. Count how many times an ISR fires using a `static` variable inside the ISR. Print the count every second from main().

4. Write a function pointer table for a UART command parser: commands 'R' = reset, 'S' = start, 'P' = pause, '?' = status. Each command calls a different function via the table.

---

## Key Takeaways

- `static` on a local variable = persistent lifetime
- `static` on a global/function = file-private (use for all internal helpers)
- Pass by pointer to modify the original or return multiple values
- Avoid large local arrays — use static or global buffers
- Function pointers enable callbacks and table-driven dispatch
- Always write `.h` + `.c` pairs with include guards

---

**Next:** C-04 — Arrays, Strings, and Memory
