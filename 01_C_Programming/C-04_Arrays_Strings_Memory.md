# C-04 — Arrays, Strings, and Memory
**Module:** C Programming | **Time:** ~2 hours | **Level:** Beginner-Intermediate

---

## Learning Objectives
- Declare and use arrays (1D, 2D, multi-dim)
- Understand strings in C (null-terminated char arrays)
- Use memset, memcpy, memmove safely
- Understand stack vs heap vs static memory
- Avoid buffer overflows and memory bugs

---

## 1. Arrays

```c
#include <stdint.h>
#include <string.h>   // memset, memcpy

// ── Declaration and initialization ───────────────────────────
uint8_t rx_buf[256];                // uninitialized (garbage until set)
uint8_t tx_buf[8] = {0};           // all zeros
uint8_t magic[4] = {0xDE, 0xAD, 0xBE, 0xEF};

// Initialization without size — compiler counts for you
uint8_t header[] = {0x55, 0xAA, 0x01};  // size = 3

// Size of array (elements)
uint16_t n = sizeof(rx_buf) / sizeof(rx_buf[0]);  // 256 / 1 = 256
// sizeof gives BYTES. For uint8_t this is the same as element count.
// For uint32_t:
uint32_t data[64];
uint16_t elements = sizeof(data) / sizeof(data[0]);  // 256 / 4 = 64

// ── Access ────────────────────────────────────────────────────
rx_buf[0] = 0xAA;        // first element (index 0)
rx_buf[255] = 0xFF;      // last element
// rx_buf[256] → OUT OF BOUNDS → undefined behavior → hard fault!

// ── 2D arrays ────────────────────────────────────────────────
uint8_t image[272][480];         // 272 rows, 480 columns (LCD framebuffer)
image[0][0] = 0xFF;              // top-left pixel
image[271][479] = 0x00;          // bottom-right pixel

// Stored row-major in memory:
// image[0][0], image[0][1], ..., image[0][479], image[1][0], ...

// ── Pass array to function ────────────────────────────────────
// Arrays decay to pointer — size info is LOST
void process(uint8_t *buf, uint16_t len) {
    for (uint16_t i = 0; i < len; i++) {
        buf[i] ^= 0xFF;   // invert all bytes
    }
}

uint8_t packet[64];
process(packet, sizeof(packet));   // pass size explicitly
```

---

## 2. Strings in C

```c
#include <string.h>
#include <stdio.h>

// C string = array of chars, TERMINATED BY '\0' (null byte)
char msg[] = "Hello";
// In memory: ['H','e','l','l','o','\0']  — length 5, size 6!

char name[32] = {0};    // 32 bytes, all zero — good practice

// String length (does NOT include null)
uint8_t len = strlen("Hello");   // 5

// String functions:
char src[] = "Firmware v1.0";
char dst[64];

// Copy — safe version: limit to dst size - 1 for null
strncpy(dst, src, sizeof(dst) - 1);
dst[sizeof(dst) - 1] = '\0';   // always null-terminate!

// Concatenate
strcat(dst, " OK");   // dangerous if dst too small
// Safe: strncat(dst, " OK", sizeof(dst) - strlen(dst) - 1);

// Compare
if (strcmp(cmd, "RESET") == 0) {
    reset_system();
}

// Search
char *pos = strchr(msg, 'l');   // pointer to first 'l'
if (pos != NULL) {
    // found at pos - msg = index 2
}

// Format into string
char log_buf[128];
snprintf(log_buf, sizeof(log_buf), "[%lu] Temp=%u°C\n", HAL_GetTick(), temp);
// snprintf is safe — will NOT write beyond the buffer

// ── Embedded string parsing ───────────────────────────────────
// Parse "AT+BAUD=115200"
char cmd_str[] = "AT+BAUD=115200";
uint32_t baud = 0;
if (sscanf(cmd_str, "AT+BAUD=%lu", &baud) == 1) {
    uart_set_baud(baud);
}
```

---

## 3. Memory Functions

```c
#include <string.h>

// ── memset — fill memory with a byte value ────────────────────
uint8_t buf[256];
memset(buf, 0x00, sizeof(buf));        // clear to zero
memset(buf, 0xFF, sizeof(buf));        // fill with 0xFF

// Clear a struct:
typedef struct { float x, y, z; } Vec3_t;
Vec3_t v;
memset(&v, 0, sizeof(v));   // zero all fields

// ── memcpy — copy non-overlapping regions ─────────────────────
uint8_t src[16] = {0x01, 0x02, 0x03, /* ... */};
uint8_t dst[16];
memcpy(dst, src, sizeof(src));

// Copy struct:
Vec3_t a = {1.0f, 2.0f, 3.0f};
Vec3_t b;
memcpy(&b, &a, sizeof(a));   // b is now a copy of a

// ── memmove — handles overlapping regions ─────────────────────
// Shift buffer left by 1 (overlapping regions!)
memmove(buf, buf + 1, sizeof(buf) - 1);
// Use memmove, NOT memcpy when src and dst overlap!

// ── memcmp — compare memory ───────────────────────────────────
uint8_t expected_magic[4] = {0xDE, 0xAD, 0xBE, 0xEF};
uint8_t received[4];

if (memcmp(received, expected_magic, 4) == 0) {
    // valid packet header
}
```

---

## 4. Memory Regions in Embedded

```c
// ── .text (Flash) ─── code and read-only data
const uint8_t font_table[256][8] = { /* ... */ };   // const → stays in Flash
// Without const → copied to RAM at startup → wastes precious RAM!

// ── .bss (RAM) ─── uninitialized globals (zero'd by startup code)
static uint8_t rx_buffer[1024];   // 1KB in RAM, zeroed at boot

// ── .data (RAM) ─── initialized globals (copied from Flash)
static uint32_t sequence_num = 1;   // initial value in Flash, copy in RAM

// ── Stack (RAM) ─── local variables, function frames
void my_func(void) {
    uint8_t local[64];   // on stack — vanishes when function returns
}

// ── Heap (RAM) ─── dynamic allocation (AVOID in embedded)
// malloc/free in embedded is dangerous:
// - Fragmentation causes allocation failure at random times
// - Hard to predict runtime RAM usage
// - Alternative: static pool allocator or pre-allocated buffers

// Rule: in bare-metal embedded, NEVER use malloc/free
// Exception: if you need dynamic allocation, use a pool allocator
```

---

## 5. Buffer Overflow — Most Common Bug

```c
// ── What is buffer overflow ───────────────────────────────────
uint8_t buf[4];
buf[0] = 0xAA;
buf[1] = 0xBB;
buf[2] = 0xCC;
buf[3] = 0xDD;
buf[4] = 0xEE;   // ← OVERFLOW: overwrites whatever is next on the stack!
                 // Could corrupt local variables, return address, etc.
                 // Often causes HardFault or subtle data corruption

// ── Safe copy function ────────────────────────────────────────
int safe_copy(uint8_t *dst, uint16_t dst_size,
              const uint8_t *src, uint16_t src_len) {
    if (src_len > dst_size) {
        return -1;   // won't fit, refuse to copy
    }
    memcpy(dst, src, src_len);
    return 0;
}

// ── Packet parser with bounds check ──────────────────────────
#define MAX_PACKET_SIZE  256

int parse_packet(uint8_t *raw, uint16_t raw_len) {
    if (raw_len < 4) return -1;   // too short

    uint16_t payload_len = (raw[2] << 8) | raw[3];

    if (payload_len > MAX_PACKET_SIZE - 4) {
        return -1;   // claimed length would overflow our buffer
    }
    // safe to process payload_len bytes
    return 0;
}
```

---

## 6. Useful Array Patterns for Embedded

```c
// ── Lookup table (LUT) — fast computation via table ──────────
// Precomputed sine table for 0-360 degrees scaled to 0-255
const uint8_t sine_lut[360] = {
    128, 130, 133, /* ... precomputed values */
};
uint8_t sin_val = sine_lut[angle_deg % 360];

// ── Circular buffer ───────────────────────────────────────────
#define CIRC_SIZE 64
uint8_t circ_buf[CIRC_SIZE];
uint16_t circ_head = 0;
uint16_t circ_tail = 0;

void circ_push(uint8_t byte) {
    circ_buf[circ_head] = byte;
    circ_head = (circ_head + 1) % CIRC_SIZE;
}

uint8_t circ_pop(void) {
    uint8_t val = circ_buf[circ_tail];
    circ_tail = (circ_tail + 1) % CIRC_SIZE;
    return val;
}

// ── Moving average filter (smoothing sensor data) ─────────────
#define FILTER_LEN 8

uint16_t filter_buf[FILTER_LEN] = {0};
uint8_t  filter_idx = 0;
uint32_t filter_sum = 0;

uint16_t moving_avg(uint16_t new_sample) {
    filter_sum -= filter_buf[filter_idx];
    filter_buf[filter_idx] = new_sample;
    filter_sum += new_sample;
    filter_idx = (filter_idx + 1) % FILTER_LEN;
    return (uint16_t)(filter_sum / FILTER_LEN);
}
```

---

## Exercises

1. Implement `safe_strncpy(char *dst, const char *src, size_t n)` that always null-terminates the result and never overflows `dst`. Test with strings shorter and longer than `n`.

2. Write a `PacketBuffer` with: `uint8_t data[256]`, `uint8_t length`, `uint8_t checksum`. Write `packet_build(uint8_t *payload, uint8_t len)` that fills the struct and computes XOR checksum. Write `packet_verify(PacketBuffer *pkt)` that returns 1 if checksum is valid.

3. Implement a moving average filter for 16-bit ADC samples with configurable window size (8, 16, or 32). Compare filtered vs raw output on a noisy signal (generate with rand()).

4. Write a function that searches a 2D array of `uint8_t pixel[272][480]` for all pixels above a threshold and returns their count. How does row-major order affect cache performance?

---

## Key Takeaways

- Array index starts at 0; `arr[N]` is OUT OF BOUNDS for `arr[N]` (size N)
- `sizeof(arr) / sizeof(arr[0])` = element count (only works when `arr` is the array, not a pointer!)
- Always null-terminate strings; use `snprintf` not `sprintf`
- Use `memset` to clear structs; use `memcpy` for non-overlapping copies; `memmove` for overlapping
- Put large constant tables in `const` global — they stay in Flash, not RAM
- Avoid `malloc`/`free` in embedded — use static pre-allocated buffers

---

**Next:** C-05 — Pointers (Part 1)
