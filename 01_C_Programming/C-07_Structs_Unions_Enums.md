# C-07 — Structs, Unions, and Enums
**Module:** C Programming | **Time:** ~2 hours | **Level:** Intermediate

---

## Learning Objectives
- Define and use struct, union, enum
- Understand struct padding and packing
- Use typedef for clean type definitions
- Apply bitfields for register-level programming
- Parse binary protocols using union overlays

---

## 1. struct — Grouping Related Data

```c
#include <stdint.h>

// Define a struct:
struct Sensor {
    uint8_t  id;
    uint16_t raw;
    float    temperature;
    uint32_t timestamp_ms;
};

// typedef for clean usage (no need to write "struct" everywhere):
typedef struct {
    uint8_t  id;
    uint16_t raw;
    float    temperature;
    uint32_t timestamp_ms;
} Sensor_t;

// ── Create and access ──────────────────────────────────────────
Sensor_t s1;
s1.id          = 1;
s1.raw         = 2048;
s1.temperature = 25.3f;
s1.timestamp_ms = HAL_GetTick();

// Designated initializer (C99):
Sensor_t s2 = {
    .id          = 2,
    .raw         = 0,
    .temperature = 0.0f,
    .timestamp_ms = 0,
};

// Zero-initialize:
Sensor_t s3 = {0};   // all fields = 0

// Array of structs:
Sensor_t sensors[8] = {0};
sensors[0].id = 0;
sensors[1].id = 1;

// ── Nested structs ────────────────────────────────────────────
typedef struct {
    float x, y, z;
} Vec3_t;

typedef struct {
    Vec3_t accel;
    Vec3_t gyro;
    Vec3_t mag;
    uint32_t timestamp_us;
} IMU_Data_t;

IMU_Data_t imu = {0};
imu.accel.x = 0.12f;
imu.gyro.z  = -0.05f;
```

---

## 2. Struct Padding and Packing

```c
// Processor accesses memory aligned to data size:
// uint8_t  → 1-byte aligned (any address)
// uint16_t → 2-byte aligned (even address)
// uint32_t → 4-byte aligned (multiple of 4)
// float    → 4-byte aligned

// Compiler inserts PADDING bytes to keep alignment:
typedef struct {
    uint8_t  a;   // 1 byte  at offset 0
    // 1 byte PADDING at offset 1
    uint16_t b;   // 2 bytes at offset 2
    uint8_t  c;   // 1 byte  at offset 4
    // 3 bytes PADDING at offsets 5,6,7
    uint32_t d;   // 4 bytes at offset 8
} Padded_t;
// sizeof(Padded_t) = 12, NOT 8!

// Verify:
printf("Size of Padded_t: %u\n", sizeof(Padded_t));

// ── Optimize layout: largest fields first ────────────────────
typedef struct {
    uint32_t d;   // 4 bytes at offset 0
    uint16_t b;   // 2 bytes at offset 4
    uint8_t  a;   // 1 byte  at offset 6
    uint8_t  c;   // 1 byte  at offset 7
} Packed_t;
// sizeof(Packed_t) = 8 — no padding!

// ── Force packed (no padding) — for protocol packets ─────────
// WARNING: may cause unaligned access fault on some architectures!
typedef struct __attribute__((packed)) {
    uint8_t  start_byte;   // 0x55
    uint16_t length;       // big-endian
    uint8_t  type;
    uint8_t  payload[64];
    uint16_t crc;
} __attribute__((packed)) Packet_t;

// sizeof(Packet_t) = 1+2+1+64+2 = 70 (no padding)
// Use for binary protocol parsing where layout must match wire format
```

---

## 3. union — Shared Memory Interpretation

```c
// union: all members share the same memory
// size = size of largest member

// Use case 1: type punning (reinterpret bytes)
typedef union {
    float    f;
    uint32_t u;
    uint8_t  bytes[4];
} FloatBytes_t;

FloatBytes_t fb;
fb.f = 3.14159f;
// Access the same 4 bytes as a uint32_t:
printf("Float bits: 0x%08lX\n", fb.u);
// Or byte by byte:
for (int i = 0; i < 4; i++) {
    printf("Byte[%d] = 0x%02X\n", i, fb.bytes[i]);
}

// Use case 2: protocol frame overlay
typedef union {
    uint8_t raw[8];           // access as raw bytes
    struct {
        uint16_t id;
        uint8_t  dlc;
        uint8_t  data[5];
    };
} CanFrame_t;

CanFrame_t frame;
frame.raw[0] = 0x02;          // fill raw bytes from UART
frame.raw[1] = 0x01;
// Now access as structured:
printf("CAN ID: 0x%04X\n", frame.id);

// Use case 3: register overlay
typedef union {
    uint32_t word;            // write whole register at once
    struct {
        uint32_t PE   : 1;   // power enable
        uint32_t TE   : 1;   // transmit enable
        uint32_t RE   : 1;   // receive enable
        uint32_t      : 5;   // reserved
        uint32_t BAUD : 4;   // baud prescaler
        uint32_t      : 20;  // reserved
    } bits;
} USART_CR1_t;
```

---

## 4. enum — Named Constants

```c
// Without enum: magic numbers everywhere
#define STATE_IDLE  0
#define STATE_RUN   1
#define STATE_ERROR 2

// With enum: type-checked, grouped, self-documenting
typedef enum {
    STATE_IDLE  = 0,
    STATE_RUN,        // = 1 (auto-increments)
    STATE_CALIB,      // = 2
    STATE_ERROR,      // = 3
    STATE_COUNT       // = 4 (useful for bounds checking and array sizing)
} SystemState_t;

SystemState_t current_state = STATE_IDLE;

// Switch on enum — compiler warns if you miss a case (with -Wall):
switch (current_state) {
    case STATE_IDLE:  handle_idle();  break;
    case STATE_RUN:   handle_run();   break;
    case STATE_CALIB: handle_calib(); break;
    case STATE_ERROR: handle_error(); break;
    default: break;
}

// Enum with explicit values (for bit flags):
typedef enum {
    PERM_NONE  = 0x00,
    PERM_READ  = 0x01,
    PERM_WRITE = 0x02,
    PERM_EXEC  = 0x04,
    PERM_ALL   = 0x07,
} Permission_t;

uint8_t access = PERM_READ | PERM_WRITE;

// String conversion (useful for logging):
const char *state_names[STATE_COUNT] = {
    "IDLE", "RUN", "CALIB", "ERROR"
};
printf("State: %s\n", state_names[current_state]);
```

---

## 5. Bitfields — Register-Level Access

```c
// Bitfield: struct member with explicit bit width
typedef struct {
    uint32_t UE     : 1;   // USART Enable (bit 0)
    uint32_t UESM   : 1;   // USART Enable in Stop mode (bit 1)
    uint32_t RE     : 1;   // Receiver Enable (bit 2)
    uint32_t TE     : 1;   // Transmitter Enable (bit 3)
    uint32_t IDLEIE : 1;   // Idle interrupt enable (bit 4)
    uint32_t RXNEIE : 1;   // RX interrupt enable (bit 5)
    uint32_t        : 2;   // Reserved (bits 6-7)
    uint32_t PS     : 1;   // Parity selection (bit 8)
    uint32_t PCE    : 1;   // Parity control enable (bit 9)
    uint32_t        : 1;   // Reserved (bit 10)
    uint32_t M0     : 1;   // Word length bit 0 (bit 11)
    uint32_t        : 20;  // Reserved
} USART_CR1_Bits_t;

// Bitfield in a union with the raw register:
typedef union {
    uint32_t word;
    USART_CR1_Bits_t bits;
} USART_CR1_t;

// Usage:
USART_CR1_t cr1;
cr1.word = 0;        // start clean
cr1.bits.UE = 1;     // enable USART
cr1.bits.TE = 1;     // enable transmitter
cr1.bits.RE = 1;     // enable receiver
USART6->CR1 = cr1.word;  // write register

// ── Warning: bitfield layout is implementation-defined ────────
// Order of bits within the word is compiler/architecture specific.
// For portable code, use explicit masks and shifts.
// For platform-specific code (STM32 only), bitfields are fine.
```

---

## 6. Complete Example: UART Packet with Struct + Union

```c
// Protocol: [0xAA][TYPE][LEN][DATA up to 32 bytes][CRC8]
#define PKT_MAX_DATA   32
#define PKT_START_BYTE 0xAA

typedef enum {
    PKT_TYPE_CMD    = 0x01,
    PKT_TYPE_DATA   = 0x02,
    PKT_TYPE_ACK    = 0x03,
    PKT_TYPE_ERROR  = 0xFF,
} PktType_t;

typedef struct __attribute__((packed)) {
    uint8_t  start;           // 0xAA
    uint8_t  type;            // PktType_t
    uint8_t  length;          // data length (0-32)
    uint8_t  data[PKT_MAX_DATA];
    uint8_t  crc;
} Packet_t;

typedef union {
    Packet_t pkt;
    uint8_t  raw[sizeof(Packet_t)];
} PacketBuf_t;

uint8_t crc8(const uint8_t *data, uint8_t len) {
    uint8_t crc = 0;
    while (len--) crc ^= *data++;
    return crc;
}

void packet_build(PacketBuf_t *buf, PktType_t type,
                  const uint8_t *data, uint8_t len) {
    buf->pkt.start  = PKT_START_BYTE;
    buf->pkt.type   = (uint8_t)type;
    buf->pkt.length = len;
    memcpy(buf->pkt.data, data, len);
    // CRC over type + length + data
    buf->pkt.crc = crc8(&buf->raw[1], 2 + len);
}

int packet_verify(const PacketBuf_t *buf) {
    if (buf->pkt.start != PKT_START_BYTE) return 0;
    uint8_t expected = crc8(&buf->raw[1], 2 + buf->pkt.length);
    return buf->pkt.crc == expected;
}
```

---

## Exercises

1. Define a `Color_t` union with: `uint32_t rgba`, `struct { uint8_t r, g, b, a; }`, and `uint8_t bytes[4]`. Demonstrate all three access methods on the same value `0xFF8040C0`.

2. Create a `Config_t` struct to hold: firmware version (major, minor, patch as `uint8_t`), device serial (uint32_t), and 8 feature flags. Use a bitfield for the 8 flags. Demonstrate setting and reading individual flags.

3. Write a `Packet_t` parser that reads a byte stream (array simulation) and assembles packets: wait for start byte → read type → read len → read data → verify CRC → call handler.

4. Measure `sizeof` for: `uint8_t`, `uint16_t`, `uint32_t`, a 3-member unoptimized struct, the same struct optimized by reordering. Use `offsetof(Struct, member)` to print each field's offset.

---

## Key Takeaways

- Use `typedef struct {} Name_t` — avoid writing `struct` everywhere
- Field order matters: put largest fields first to minimize padding
- Use `__attribute__((packed))` ONLY for wire protocol buffers (risk of misaligned access)
- `union` = same bytes, multiple interpretations — powerful for type punning
- `enum` = named integer constants — always prefer over `#define` numbers
- Bitfields are readable but implementation-defined — use macros for portable register access

---

**Next:** C-08 — Dynamic Memory and Memory Management
