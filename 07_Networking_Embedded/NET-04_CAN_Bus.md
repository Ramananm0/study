# NET-04 — CAN Bus Protocol
**Module:** Networking for Embedded | **Time:** ~2 hours | **Level:** Intermediate
> Your networking background makes this easy — CAN is like a deterministic, multi-master Ethernet for vehicles/industry.

---

## Learning Objectives
- Understand CAN bus architecture (vs Ethernet you already know)
- Frame format and arbitration
- Configure CAN on STM32 using HAL
- Send and receive CAN frames
- Know CAN FD and error handling

---

## 1. CAN vs Ethernet — Your Background Helps Here

| Feature | Ethernet | CAN Bus |
|---------|----------|---------|
| Topology | Star (switch) | Bus (single wire pair) |
| Addressing | MAC address (6 bytes) | Message ID (11 or 29 bits) |
| Arbitration | CSMA/CD (collision → retry) | CSMA/CA (non-destructive, priority wins) |
| Speed | 10M / 100M / 1G bps | 125kbps to 1Mbps (CAN FD: 8Mbps) |
| Max nodes | Thousands | 127 per segment |
| Error handling | TCP retransmit | Hardware CRC + ACK + 5 error types |
| Real-time | No guarantee | Deterministic priority |
| Used in | IT networks | Automotive, industrial, aerospace |

Think of CAN as: **"Ethernet for machines where every millisecond matters."**

---

## 2. Physical Layer

```
Node 1    Node 2    Node 3    Node 4
  │         │         │         │
  └────┬────┘    ┌────┘    ┌────┘
       │         │         │
 ──────┴─────────┴─────────┴────── CAN_H (dominant = 2.5-3.5V)
 ──────┬─────────┬─────────┬────── CAN_L (dominant = 1.5-2.5V)
       │                   │
     120Ω               120Ω   ← termination resistors at each end
```

**Dominant bit (0):** CAN_H − CAN_L ≥ 0.9V
**Recessive bit (1):** CAN_H − CAN_L ≈ 0V (both at 2.5V)

Key: if ANY node drives a dominant (0), the bus is dominant.
This is how arbitration works — lower ID always wins (more zeros in ID = dominant wins).

---

## 3. CAN Frame Format (Standard 11-bit ID)

```
│SOF│ ID[10:3] │ ID[2:0] │RTR│IDE│r0│DLC│ DATA 0-8 bytes │ CRC │ACK│EOF│
 1b     8b         3b      1b  1b  1b  4b    0-64 bits      15b   2b  7b

SOF  = Start of Frame (1 dominant bit)
ID   = 11-bit identifier (priority — lower = higher priority)
RTR  = Remote Transmission Request (0=data frame, 1=request)
IDE  = Identifier Extension (0=standard, 1=extended 29-bit)
DLC  = Data Length Code (0-8 bytes)
DATA = Payload
CRC  = 15-bit checksum
ACK  = All receivers pull this low to confirm receipt
EOF  = End of Frame (7 recessive bits)
```

Extended frame (29-bit ID) adds 18 more ID bits between IDE and r1.

---

## 4. Arbitration — How Priority Works

```
Node A wants to send ID=0x100 = 0b00100000000
Node B wants to send ID=0x050 = 0b00001010000  ← lower ID, wins

Both start transmitting simultaneously:
Bit 1: A=0, B=0 → bus=0 (both match, continue)
Bit 2: A=0, B=0 → bus=0
Bit 3: A=1, B=0 → bus=0 (dominant wins)
         ↑ Node A sees 0 on bus but sent 1
         → Node A lost arbitration, backs off
         → Node B continues uninterrupted

This is NON-DESTRUCTIVE — no frame was corrupted!
Lower ID = more zeros at the start = wins arbitration
```

This is why in automotive CAN:
- ID=0x001: engine critical data (highest priority)
- ID=0x7FF: infotainment display (lowest priority)

---

## 5. CAN on STM32 — HAL Setup

```c
#include "stm32f7xx_hal.h"

CAN_HandleTypeDef hcan1;

// ── CAN Initialization ──────────────────────────────────────
HAL_StatusTypeDef CAN_Init_500kbps(void) {
    hcan1.Instance                  = CAN1;
    hcan1.Init.Prescaler            = 6;      // APB1 clock / prescaler
    hcan1.Init.Mode                 = CAN_MODE_NORMAL;
    hcan1.Init.SyncJumpWidth        = CAN_SJW_1TQ;
    hcan1.Init.TimeSeg1             = CAN_BS1_8TQ;
    hcan1.Init.TimeSeg2             = CAN_BS2_3TQ;
    // Bit time = (1 + BS1 + BS2) × Tq = 12 Tq
    // 500kbps: APB1=48MHz, prescaler=8 → Tq=167ns → 12×167ns≈2µs → 500kbps
    hcan1.Init.TimeTriggeredMode    = DISABLE;
    hcan1.Init.AutoBusOff           = ENABLE;   // auto-recover from bus-off
    hcan1.Init.AutoWakeUp           = DISABLE;
    hcan1.Init.AutoRetransmission   = ENABLE;   // retry on arbitration loss
    hcan1.Init.ReceiveFifoLocked    = DISABLE;
    hcan1.Init.TransmitFifoPriority = DISABLE;

    return HAL_CAN_Init(&hcan1);
}

// ── Configure Filter ────────────────────────────────────────
// Accept ALL messages (filter passthrough)
void CAN_ConfigFilter_AcceptAll(void) {
    CAN_FilterTypeDef filter;
    filter.FilterIdHigh         = 0x0000;
    filter.FilterIdLow          = 0x0000;
    filter.FilterMaskIdHigh     = 0x0000;   // 0 = don't care
    filter.FilterMaskIdLow      = 0x0000;
    filter.FilterFIFOAssignment = CAN_RX_FIFO0;
    filter.FilterBank           = 0;
    filter.FilterMode           = CAN_FILTERMODE_IDMASK;
    filter.FilterScale          = CAN_FILTERSCALE_32BIT;
    filter.FilterActivation     = CAN_FILTER_ENABLE;
    HAL_CAN_ConfigFilter(&hcan1, &filter);
}

// Accept ONLY ID=0x100 to 0x1FF (upper 3 bits match):
void CAN_ConfigFilter_Specific(void) {
    CAN_FilterTypeDef filter;
    // For 11-bit ID, the ID is in bits [15:5] of the register
    filter.FilterIdHigh         = 0x100 << 5;   // 0x2000
    filter.FilterMaskIdHigh     = 0x700 << 5;   // match upper 3 bits
    filter.FilterIdLow          = 0x0000;
    filter.FilterMaskIdLow      = 0x0000;
    filter.FilterFIFOAssignment = CAN_RX_FIFO0;
    filter.FilterBank           = 1;
    filter.FilterMode           = CAN_FILTERMODE_IDMASK;
    filter.FilterScale          = CAN_FILTERSCALE_32BIT;
    filter.FilterActivation     = CAN_FILTER_ENABLE;
    HAL_CAN_ConfigFilter(&hcan1, &filter);
}
```

---

## 6. Send a CAN Frame

```c
HAL_StatusTypeDef CAN_Send(uint32_t id, uint8_t *data, uint8_t len) {
    CAN_TxHeaderTypeDef tx_header;
    uint32_t tx_mailbox;

    tx_header.StdId              = id;        // 11-bit ID
    tx_header.ExtId              = 0;
    tx_header.IDE                = CAN_ID_STD;    // standard frame
    tx_header.RTR                = CAN_RTR_DATA;  // data frame
    tx_header.DLC                = len;           // 0-8 bytes
    tx_header.TransmitGlobalTime = DISABLE;

    // Wait for a free mailbox (STM32 has 3)
    uint32_t timeout = HAL_GetTick() + 10;   // 10ms timeout
    while (HAL_CAN_GetTxMailboxesFreeLevel(&hcan1) == 0) {
        if (HAL_GetTick() > timeout) return HAL_TIMEOUT;
    }

    return HAL_CAN_AddTxMessage(&hcan1, &tx_header, data, &tx_mailbox);
}

// Example: send engine RPM as two bytes
uint16_t rpm = 3500;
uint8_t payload[2] = { (uint8_t)(rpm >> 8), (uint8_t)(rpm & 0xFF) };
CAN_Send(0x201, payload, 2);   // ID 0x201 = engine RPM message
```

---

## 7. Receive a CAN Frame

```c
// ── Polling method ──────────────────────────────────────────
void CAN_Receive_Poll(void) {
    CAN_RxHeaderTypeDef rx_header;
    uint8_t rx_data[8];

    if (HAL_CAN_GetRxFifoFillLevel(&hcan1, CAN_RX_FIFO0) > 0) {
        HAL_CAN_GetRxMessage(&hcan1, CAN_RX_FIFO0, &rx_header, rx_data);

        printf("ID: 0x%03lX  DLC: %lu  Data:", rx_header.StdId, rx_header.DLC);
        for (int i = 0; i < rx_header.DLC; i++) {
            printf(" %02X", rx_data[i]);
        }
        printf("\n");
    }
}

// ── Interrupt method (better) ───────────────────────────────
// Enable RX interrupt:
HAL_CAN_ActivateNotification(&hcan1, CAN_IT_RX_FIFO0_MSG_PENDING);
HAL_NVIC_SetPriority(CAN1_RX0_IRQn, 5, 0);
HAL_NVIC_EnableIRQ(CAN1_RX0_IRQn);

// ISR → HAL callback:
void CAN1_RX0_IRQHandler(void) {
    HAL_CAN_IRQHandler(&hcan1);
}

void HAL_CAN_RxFifo0MsgPendingCallback(CAN_HandleTypeDef *hcan) {
    CAN_RxHeaderTypeDef hdr;
    uint8_t data[8];
    HAL_CAN_GetRxMessage(hcan, CAN_RX_FIFO0, &hdr, data);
    // Process frame based on ID
    switch (hdr.StdId) {
        case 0x201: handle_engine_rpm(data); break;
        case 0x300: handle_brake_data(data); break;
    }
}
```

---

## 8. OBD-II — Real CAN Use Case

Your car uses CAN with OBD-II protocol. You can read it with an ELM327 adapter.

```
Standard OBD-II IDs:
  0x7DF = broadcast request (all ECUs listen)
  0x7E0 = ECM (engine control)
  0x7E8 = ECM response

Request engine RPM:
  Byte 0: 0x02 (2 more bytes follow)
  Byte 1: 0x01 (show current data)
  Byte 2: 0x0C (RPM PID)
  Bytes 3-7: 0x00 (padding)

Response:
  Byte 0: 0x04 (4 more bytes)
  Byte 1: 0x41 (response to 0x01)
  Byte 2: 0x0C (RPM PID)
  Byte 3: high byte of RPM×4
  Byte 4: low  byte of RPM×4

RPM = (Byte3×256 + Byte4) / 4
```

---

## 9. CAN Error Handling

```c
// CAN has 5 error types (hardware-detected):
// 1. Bit error — transmitted bit ≠ monitored bit
// 2. Stuff error — 6 consecutive same bits (violates bit stuffing rule)
// 3. CRC error — checksum mismatch
// 4. Form error — fixed-format bits are wrong
// 5. ACK error — no ACK received (no other node on bus?)

// Error states:
// Error Active  — normal, can transmit error frames
// Error Passive — too many errors (>127 TEC or REC), limits error frames
// Bus Off       — ≥256 TX errors, disconnected from bus

// Check error state:
uint32_t err = HAL_CAN_GetError(&hcan1);
if (err & HAL_CAN_ERROR_BOF) {
    // Bus-off — need to restart
    HAL_CAN_Stop(&hcan1);
    HAL_CAN_Start(&hcan1);
}
```

---

## Exercises

1. Set up two STM32 boards connected via CAN transceiver (SN65HVD230). Send a counter value from board A, display it on board B via UART.

2. Configure a filter to accept only IDs in range 0x200–0x2FF. Verify with a logic analyzer or CAN sniffer.

3. Implement a simple OBD-II request: send an RPM request frame (0x7DF, data=[02,01,0C,0,0,0,0,0]) and parse the response.

4. Simulate CAN bus-off by disconnecting the terminator and observe the error counter behavior.

---

## Key Takeaways

- CAN is a broadcast bus — all nodes hear all messages
- Lower ID = higher priority (more dominant bits)
- Arbitration is non-destructive — the loser retries automatically
- Always configure termination resistors (120Ω at each end)
- Use interrupts for receive, not polling
- CAN error handling is hardware-based and automatic

---

**Next:** NET-05 — Modbus RTU/TCP
