# C-06 — Pointers Part 2: Advanced Usage
**Module:** C Programming | **Time:** ~2 hours | **Level:** Intermediate

---

## Learning Objectives
- Pointer arithmetic and array pointer equivalence
- Pointers to structs (arrow operator)
- Double pointers
- const correctness with pointers
- Pointer to function (callbacks, vtables)
- volatile pointer (hardware register access)

---

## 1. Pointer Arithmetic

```c
#include <stdint.h>

// Pointer arithmetic moves by sizeof(pointed_type)
uint8_t buf[8] = {0x10, 0x20, 0x30, 0x40, 0x50, 0x60, 0x70, 0x80};
uint8_t *p = buf;   // p points to buf[0]

p++;       // p now points to buf[1] (moved by 1 byte)
p += 3;    // p now points to buf[4] (moved by 3 bytes)
p--;       // p now points to buf[3]

// Pointer difference (number of elements between two pointers)
uint8_t *start = buf;
uint8_t *end   = buf + 8;
ptrdiff_t count = end - start;   // 8

// Array indexing IS pointer arithmetic:
buf[3]      ← same as →   *(buf + 3)
*(buf + 3)  ← same as →   *(3 + buf)  ← same as →   3[buf]  (valid but ugly)

// For 32-bit types, arithmetic steps by 4 bytes:
uint32_t regs[4] = {0};
uint32_t *rp = regs;
rp++;   // moves 4 bytes (one uint32_t)

// Walking through a buffer:
uint8_t *ptr = buf;
uint8_t *buf_end = buf + sizeof(buf);
while (ptr < buf_end) {
    *ptr++ = 0x00;   // write 0, then advance pointer
}
```

---

## 2. Pointers and Arrays

```c
// Array name IS a pointer to its first element (in most contexts)
uint8_t arr[8];
uint8_t *p = arr;    // valid — arr decays to &arr[0]

// But: sizeof(arr) ≠ sizeof(p)
// sizeof(arr) = 8 (total bytes)
// sizeof(p)   = 4 or 8 (pointer size, platform-dependent)

// Passing array to function: size info lost
void fill(uint8_t *buf, uint16_t len, uint8_t val) {
    for (uint16_t i = 0; i < len; i++) {
        buf[i] = val;
    }
}

// String traversal using pointer:
char *s = "Hello";
while (*s != '\0') {
    uart_send_char(*s);
    s++;
}

// Pointer to first element vs pointer to array:
uint8_t a[4] = {1, 2, 3, 4};
uint8_t  *p1 = a;       // pointer to uint8_t, points to a[0]
uint8_t (*p2)[4] = &a;  // pointer to array of 4 uint8_t

p1 + 1;   // → a[1] (moves 1 byte)
p2 + 1;   // → past end of whole array (moves 4 bytes)
```

---

## 3. Pointers to Structs

```c
typedef struct {
    uint16_t x;
    uint16_t y;
    uint8_t  color;
} Pixel_t;

Pixel_t px = {100, 200, 0xFF};
Pixel_t *ptr = &px;

// Access via pointer:
(*ptr).x = 50;    // dereference then access field
ptr->x   = 50;    // arrow operator — shorthand (preferred!)
ptr->y   = 75;
ptr->color = 0x00;

// Function that modifies a struct via pointer:
void pixel_set(Pixel_t *px, uint16_t x, uint16_t y, uint8_t color) {
    px->x     = x;
    px->y     = y;
    px->color = color;
}

pixel_set(&px, 10, 20, 0x55);

// Array of structs:
#define MAX_SENSORS 8
typedef struct {
    uint8_t  id;
    uint16_t raw_value;
    float    calibrated;
} Sensor_t;

Sensor_t sensors[MAX_SENSORS];
Sensor_t *s = sensors;   // pointer to first sensor

for (uint8_t i = 0; i < MAX_SENSORS; i++) {
    sensors[i].id = i;
    sensors[i].raw_value = adc_read(i);
}

// Walk via pointer:
for (Sensor_t *sp = sensors; sp < sensors + MAX_SENSORS; sp++) {
    sp->calibrated = (float)sp->raw_value * 3.3f / 4096.0f;
}
```

---

## 4. Double Pointers

```c
// A double pointer holds the address of a pointer
uint8_t  value = 42;
uint8_t  *ptr  = &value;   // ptr holds address of value
uint8_t **dptr = &ptr;     // dptr holds address of ptr

**dptr = 100;    // modify value through two levels
*dptr = NULL;    // set ptr to NULL through dptr

// Use case 1: function that changes what a pointer points to
void init_uart_handle(UART_HandleTypeDef **h) {
    static UART_HandleTypeDef uart;
    // configure uart...
    *h = &uart;   // make the caller's pointer point to our static handle
}

UART_HandleTypeDef *my_handle = NULL;
init_uart_handle(&my_handle);
// my_handle now points to the static uart struct

// Use case 2: array of strings (argv-style)
const char *commands[] = {
    "RESET",
    "START",
    "STOP",
    "STATUS",
};
// commands is uint8_t** — pointer to array of pointers

// Use case 3: linked list node (common in embedded queues)
typedef struct Node_s {
    uint8_t data;
    struct Node_s *next;
} Node_t;

Node_t *head = NULL;

void list_prepend(Node_t **head, uint8_t data) {
    static Node_t pool[32];   // static pool instead of malloc
    static uint8_t pool_idx = 0;

    Node_t *node = &pool[pool_idx++];
    node->data = data;
    node->next = *head;
    *head = node;
}

list_prepend(&head, 0xAA);
list_prepend(&head, 0xBB);
// head → 0xBB → 0xAA → NULL
```

---

## 5. const Correctness

```c
// 4 combinations of const with pointers:

int x = 10;

// 1. Pointer to const int — can't modify value through pointer
const int *p1 = &x;
*p1 = 20;    // ❌ ERROR: read-only pointer
p1 = NULL;   // ✓ OK: pointer itself can change

// 2. Const pointer to int — pointer can't change, value can
int *const p2 = &x;
*p2 = 20;    // ✓ OK: can modify value
p2 = NULL;   // ❌ ERROR: pointer is const

// 3. Const pointer to const int — nothing can change
const int *const p3 = &x;
*p3 = 20;    // ❌ ERROR
p3 = NULL;   // ❌ ERROR

// 4. Regular pointer — everything can change
int *p4 = &x;
*p4 = 20;    // ✓
p4 = NULL;   // ✓

// ── In embedded: use const for read-only parameters ──────────
// Prevents accidental modification of data
void uart_send(const uint8_t *data, uint16_t len) {
    for (uint16_t i = 0; i < len; i++) {
        // data[i] = 0;  ← compiler error: read-only
        SPI1->DR = data[i];
    }
}

// const ensures the function won't corrupt your buffer!
```

---

## 6. volatile Pointer — Hardware Register Access

```c
// volatile tells compiler: this memory can change unexpectedly
// Do NOT optimize away reads/writes to this address

// Without volatile: compiler may optimize repeated reads
// With volatile: every access goes to actual hardware

// Hardware register access:
volatile uint32_t *GPIO_ODR = (volatile uint32_t *)0x40021414;
*GPIO_ODR |= (1 << 5);    // set bit 5 (turn on LED)

// struct-style register map (how CMSIS does it):
typedef struct {
    volatile uint32_t MODER;    // offset 0x00
    volatile uint32_t OTYPER;   // offset 0x04
    volatile uint32_t OSPEEDR;  // offset 0x08
    volatile uint32_t PUPDR;    // offset 0x0C
    volatile uint32_t IDR;      // offset 0x10
    volatile uint32_t ODR;      // offset 0x14
    // ... etc
} GPIO_TypeDef;

#define GPIOI  ((GPIO_TypeDef *)0x40022000)
GPIOI->ODR |= (1 << 1);   // set PI1

// volatile for ISR-shared variables:
volatile uint8_t uart_rx_ready = 0;

void USART6_IRQHandler(void) {
    rx_buffer[rx_idx++] = USART6->RDR;
    uart_rx_ready = 1;   // signal to main loop
}

// In main loop:
while (1) {
    if (uart_rx_ready) {   // without volatile, compiler may cache this
        uart_rx_ready = 0;
        process_rx();
    }
}
```

---

## 7. Function Pointers — Deeper Dive

```c
// Typedef makes function pointer syntax readable
typedef uint8_t (*crc_func_t)(const uint8_t *data, uint16_t len);

// Two different CRC implementations:
uint8_t crc8_simple(const uint8_t *data, uint16_t len) {
    uint8_t crc = 0;
    while (len--) crc ^= *data++;
    return crc;
}

uint8_t crc8_maxim(const uint8_t *data, uint16_t len) {
    uint8_t crc = 0;
    while (len--) {
        crc ^= *data++;
        for (uint8_t i = 0; i < 8; i++) {
            if (crc & 0x80) crc = (crc << 1) ^ 0x31;
            else            crc <<= 1;
        }
    }
    return crc;
}

// Select algorithm at runtime:
crc_func_t crc_fn = use_maxim ? crc8_maxim : crc8_simple;
uint8_t checksum = crc_fn(data, len);

// Dispatch table — O(1) handler lookup:
typedef void (*cmd_handler_t)(void);
cmd_handler_t dispatch[256] = {NULL};   // all NULL by default

dispatch['R'] = handle_reset;
dispatch['S'] = handle_start;
dispatch['?'] = handle_status;

uint8_t cmd = uart_recv_byte();
if (dispatch[cmd] != NULL) {
    dispatch[cmd]();
} else {
    send_error("Unknown command");
}
```

---

## Exercises

1. Write a function `reverse_bytes(uint8_t *buf, uint16_t len)` using two pointers (one from each end) without any index variable.

2. Write a generic `swap(void *a, void *b, size_t size)` using a temporary byte-by-byte swap. Test with int, float, and a struct.

3. Implement a type-safe vector (dynamic array): `Vec_uint16_t` with `vec_push`, `vec_get`, `vec_size`. Use a static pool of 128 elements max. No malloc.

4. Write a CRC-8 dispatch: given a config byte that selects which CRC algorithm to use (0=XOR, 1=Maxim, 2=CCITT), store the function pointer in a struct and call it on a buffer.

---

## Key Takeaways

- `ptr->field` = `(*ptr).field` — always prefer arrow for struct pointers
- Double pointer = pointer to pointer: used for "output pointer" parameters
- `const uint8_t *` = pointer to read-only data (common for function inputs)
- `volatile` is REQUIRED for hardware registers and ISR-shared variables
- `sizeof` on array gives bytes; on pointer gives pointer size (4 or 8)
- Function pointers enable runtime dispatch without if/else chains

---

**Next:** C-07 — Structs, Unions, Enums
