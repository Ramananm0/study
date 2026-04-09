# C-02 — Control Flow
**Module:** C Programming | **Time:** ~2 hours | **Level:** Beginner

---

## Learning Objectives
- Master if/else, switch, for, while, do-while
- Understand break, continue, goto (and when NOT to use goto)
- Write control flow for embedded patterns (state polling, timeout loops)
- Use ternary operator and conditional macros

---

## 1. if / else

```c
#include <stdint.h>

uint8_t temperature = 85;

// Basic if
if (temperature > 80) {
    // overheat action
}

// if / else
if (temperature > 80) {
    fan_speed = 100;
} else {
    fan_speed = 50;
}

// if / else if / else
if (temperature > 100) {
    shutdown_system();
} else if (temperature > 80) {
    fan_speed = 100;
} else if (temperature > 60) {
    fan_speed = 70;
} else {
    fan_speed = 30;
}

// Common embedded mistake — comparing unsigned to negative
uint8_t x = 0;
if (x >= 0) {  // ALWAYS TRUE — uint8_t is always >= 0
    // This block always executes
}
// Fix: don't compare unsigned to 0 with >=
```

---

## 2. Ternary Operator

```c
// value = (condition) ? if_true : if_false
uint8_t led_state = (button_pressed) ? 1 : 0;

// Nested ternary (readable only for simple cases)
const char* status = (temp > 100) ? "CRITICAL" :
                     (temp > 80)  ? "WARNING"  :
                                    "NORMAL";

// Useful in macros:
#define MAX(a, b)  ((a) > (b) ? (a) : (b))
#define MIN(a, b)  ((a) < (b) ? (a) : (b))
#define CLAMP(x, lo, hi)  MIN(MAX(x, lo), hi)

uint8_t pwm = CLAMP(duty_cycle, 0, 255);
```

---

## 3. switch / case

```c
// switch on integer or enum
typedef enum { MODE_IDLE, MODE_CALIB, MODE_RUN, MODE_ERROR } mode_t;

mode_t current_mode = MODE_RUN;

switch (current_mode) {
    case MODE_IDLE:
        handle_idle();
        break;       // ← REQUIRED: without break, falls through!

    case MODE_CALIB:
        handle_calibration();
        break;

    case MODE_RUN:
        handle_run();
        break;

    case MODE_ERROR:
        handle_error();
        break;

    default:
        // Unknown mode — should never happen
        reset_system();
        break;
}

// Intentional fall-through (document it!)
switch (error_code) {
    case ERR_UART_TIMEOUT:
    case ERR_UART_OVERRUN:   // fall-through intentional
        uart_reset();
        break;

    case ERR_SPI_FAULT:
        spi_reset();
        break;
}

// switch on char
char cmd = 'R';
switch (cmd) {
    case 'R': reset();   break;
    case 'S': start();   break;
    case 'P': pause();   break;
    default:  break;
}
```

---

## 4. for Loop

```c
// Standard for loop
for (int i = 0; i < 10; i++) {
    process(i);
}

// In embedded: use uint types, be explicit about size
for (uint8_t i = 0; i < 100; i++) {
    buffer[i] = 0;
}

// Iterate over array
uint8_t data[8] = {0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08};
for (uint8_t i = 0; i < sizeof(data); i++) {
    checksum ^= data[i];
}

// Count down
for (int i = 10; i >= 0; i--) {
    countdown[i] = i;
}

// Step by 2
for (int i = 0; i < 256; i += 2) {
    even_values[i/2] = i;
}

// Infinite loop (common in embedded main loop)
for (;;) {
    // main task
}
```

---

## 5. while Loop

```c
// Standard while
uint8_t byte = 0;
while (UART_DataAvailable()) {
    byte = UART_ReadByte();
    process_byte(byte);
}

// Wait for hardware ready (polling)
while (!(SPI1->SR & SPI_SR_TXE)) {
    // wait for TX empty
}
SPI1->DR = data;

// Timeout pattern — CRITICAL for embedded
uint32_t timeout_ms = 100;
uint32_t start = HAL_GetTick();
while (!(SPI1->SR & SPI_SR_RXNE)) {
    if ((HAL_GetTick() - start) >= timeout_ms) {
        return ERR_TIMEOUT;   // don't hang forever!
    }
}

// do-while — always executes at least once
uint8_t retry_count = 0;
do {
    result = sensor_read(&data);
    retry_count++;
} while (result != OK && retry_count < 3);
```

---

## 6. break and continue

```c
// break — exit loop immediately
for (uint8_t i = 0; i < 100; i++) {
    if (buffer[i] == 0x00) {
        end_index = i;
        break;   // found null terminator, stop
    }
}

// continue — skip rest of loop body, go to next iteration
for (uint8_t i = 0; i < 256; i++) {
    if (data[i] == 0xFF) continue;   // skip erased bytes
    process(data[i]);
}

// break in switch vs break in loop
// break in switch only exits the switch, not any outer loop!
for (int i = 0; i < 10; i++) {
    switch (state) {
        case DONE:
            break;    // exits switch, NOT the for loop!
    }
    // still in the for loop here
}

// To break out of loop from inside switch, use a flag:
int done = 0;
for (int i = 0; i < 10 && !done; i++) {
    switch (state) {
        case DONE: done = 1; break;
    }
}
```

---

## 7. goto — Use Sparingly

```c
// goto is generally bad practice — spaghetti code
// ONE legitimate use in C: error cleanup in embedded

int init_system(void) {
    if (uart_init() != OK) goto cleanup_none;
    if (spi_init()  != OK) goto cleanup_uart;
    if (i2c_init()  != OK) goto cleanup_spi;

    return OK;

cleanup_spi:
    spi_deinit();
cleanup_uart:
    uart_deinit();
cleanup_none:
    return ERR_INIT_FAILED;
}

// Without goto you need nested ifs or repeated cleanup code
// This pattern is used in the Linux kernel
// Outside of this pattern: don't use goto
```

---

## 8. Embedded Control Flow Patterns

### Pattern 1: Ring Buffer Write
```c
void ring_buffer_write(RingBuf_t *rb, uint8_t byte) {
    uint16_t next_head = (rb->head + 1) % RING_BUF_SIZE;

    if (next_head == rb->tail) {
        // Buffer full — drop byte or overwrite (policy decision)
        return;
    }
    rb->data[rb->head] = byte;
    rb->head = next_head;
}
```

### Pattern 2: Timeout with Tick Counter
```c
// Returns 1 if elapsed, 0 if still waiting
// Works even if HAL_GetTick() overflows (uint32 wraps ~every 49 days)
int timeout_elapsed(uint32_t start, uint32_t duration_ms) {
    return (HAL_GetTick() - start) >= duration_ms;
}

// Usage:
uint32_t t0 = HAL_GetTick();
while (!sensor_ready()) {
    if (timeout_elapsed(t0, 500)) {
        return ERR_TIMEOUT;
    }
}
```

### Pattern 3: Debounce Button
```c
#define DEBOUNCE_MS  20

typedef struct {
    uint8_t  raw;        // GPIO reading
    uint8_t  stable;     // debounced state
    uint32_t last_change;
} Button_t;

void Button_Update(Button_t *btn) {
    uint8_t reading = HAL_GPIO_ReadPin(BTN_PORT, BTN_PIN);

    if (reading != btn->raw) {
        btn->raw = reading;
        btn->last_change = HAL_GetTick();
    }

    if ((HAL_GetTick() - btn->last_change) > DEBOUNCE_MS) {
        btn->stable = btn->raw;
    }
}
```

---

## 9. Common Mistakes

```c
// ❌ Assignment in condition (= instead of ==)
if (x = 5) { ... }   // WRONG: assigns 5, always true if nonzero
if (x == 5) { ... }  // CORRECT

// Trick: put constant on left — compiler error if you use = by mistake
if (5 == x) { ... }  // "Yoda condition" — won't compile if you write 5 = x

// ❌ Missing braces — silent bug when adding a line
if (error)
    log_error();
    reset();     // This ALWAYS runs, NOT only on error!

// CORRECT: always use braces
if (error) {
    log_error();
    reset();
}

// ❌ Off-by-one errors
uint8_t arr[10];
for (int i = 0; i <= 10; i++) {  // WRONG: arr[10] is out of bounds
    arr[i] = 0;
}
for (int i = 0; i < 10; i++) {   // CORRECT
    arr[i] = 0;
}

// ❌ Infinite loop without exit condition
while (1) {
    do_work();
    // MISSING: break or timeout condition
}
```

---

## Exercises

1. Write a function `find_byte(uint8_t *buf, uint16_t len, uint8_t target)` that returns the index of the first occurrence of `target` in `buf`, or -1 if not found.

2. Write a state machine for a traffic light: RED (3s) → GREEN (2s) → YELLOW (1s) → RED. Use a `switch` statement and `HAL_GetTick()` for timing.

3. Write a timeout wrapper: `wait_for_flag(volatile uint32_t *reg, uint32_t mask, uint32_t timeout_ms)` that polls a register bit and returns `ERR_TIMEOUT` if the bit never sets.

4. Implement a `safe_memset(void *dst, uint8_t val, size_t n)` without using standard library. What happens if `n = 0`?

---

## Key Takeaways

- Always use braces `{}` even for single-line if bodies
- Always have `break` in switch cases unless fall-through is intentional (and documented)
- Polling loops MUST have timeouts — never block forever in embedded
- `uint32_t` subtraction for timing is safe even when `HAL_GetTick()` overflows
- `switch` + `enum` is the idiomatic FSM in C

---

**Next:** C-03 — Functions and Scope
