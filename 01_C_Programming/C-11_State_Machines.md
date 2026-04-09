# C-11 — State Machines in C
**Module:** C Programming | **Time:** ~2 hours | **Level:** Intermediate
> The most important design pattern in embedded firmware. Used in every real project.

---

## Learning Objectives
- Understand why state machines are used in embedded
- Implement a Finite State Machine (FSM) in C
- Handle events, transitions, and actions
- Build a real UART protocol parser using FSM

---

## 1. Why State Machines?

Embedded systems must respond to events in the real world.
Without structure, code becomes a pile of `if/else` — impossible to maintain.

A **Finite State Machine (FSM)** describes:
- A set of **states** (what mode the system is in)
- **Events** (inputs that cause transitions)
- **Transitions** (what state to move to on an event)
- **Actions** (what to do during transitions or in states)

Real examples where you MUST use FSMs:
- UART packet parser (waiting → receiving → validating → done)
- Button handler (released → pressed → held → released)
- Motor controller (idle → accelerating → running → braking → stopped)
- TCP connection (closed → listening → connected → closing)

---

## 2. Simple FSM — Traffic Light

```
States:  RED → GREEN → YELLOW → RED → ...
Events:  TIMER_EXPIRED

Diagram:
  ┌──────────────────────────────────┐
  │                                  │
  ▼                                  │
[RED] ──timer──► [GREEN] ──timer──► [YELLOW] ──timer──┘
```

### Implementation — Switch/Case (simplest)

```c
#include <stdint.h>
#include <stdio.h>

typedef enum {
    STATE_RED    = 0,
    STATE_GREEN  = 1,
    STATE_YELLOW = 2,
} TrafficState;

typedef enum {
    EVENT_TIMER = 0,
} TrafficEvent;

TrafficState current_state = STATE_RED;

void fsm_run(TrafficEvent event) {
    switch (current_state) {

        case STATE_RED:
            if (event == EVENT_TIMER) {
                printf("RED → GREEN: Turn on green light\n");
                current_state = STATE_GREEN;
            }
            break;

        case STATE_GREEN:
            if (event == EVENT_TIMER) {
                printf("GREEN → YELLOW: Slow down warning\n");
                current_state = STATE_YELLOW;
            }
            break;

        case STATE_YELLOW:
            if (event == EVENT_TIMER) {
                printf("YELLOW → RED: Stop!\n");
                current_state = STATE_RED;
            }
            break;
    }
}

int main(void) {
    for (int i = 0; i < 9; i++) {
        fsm_run(EVENT_TIMER);
    }
    return 0;
}
```

---

## 3. Better FSM — Table-Driven (Professional Style)

```c
#include <stdint.h>
#include <stdio.h>

// States and events
typedef enum { ST_IDLE, ST_RUNNING, ST_ERROR, ST_COUNT } State;
typedef enum { EV_START, EV_STOP, EV_FAULT, EV_RESET, EV_COUNT } Event;

// Action function type
typedef void (*action_fn)(void);

// Transition table entry
typedef struct {
    State      next_state;
    action_fn  action;
} Transition;

// Action functions
void on_start(void)  { printf("[ACTION] Motor starting\n"); }
void on_stop(void)   { printf("[ACTION] Motor stopping\n"); }
void on_fault(void)  { printf("[ACTION] FAULT! Shutting down\n"); }
void on_reset(void)  { printf("[ACTION] System reset\n"); }
void do_nothing(void){ }

// Transition table [current_state][event] → {next_state, action}
const Transition fsm_table[ST_COUNT][EV_COUNT] = {
    // ST_IDLE
    [ST_IDLE] = {
        [EV_START] = { ST_RUNNING, on_start  },
        [EV_STOP]  = { ST_IDLE,    do_nothing },
        [EV_FAULT] = { ST_ERROR,   on_fault  },
        [EV_RESET] = { ST_IDLE,    on_reset  },
    },
    // ST_RUNNING
    [ST_RUNNING] = {
        [EV_START] = { ST_RUNNING, do_nothing },
        [EV_STOP]  = { ST_IDLE,    on_stop    },
        [EV_FAULT] = { ST_ERROR,   on_fault   },
        [EV_RESET] = { ST_IDLE,    on_reset   },
    },
    // ST_ERROR
    [ST_ERROR] = {
        [EV_START] = { ST_ERROR,   do_nothing },
        [EV_STOP]  = { ST_ERROR,   do_nothing },
        [EV_FAULT] = { ST_ERROR,   do_nothing },
        [EV_RESET] = { ST_IDLE,    on_reset   },
    },
};

// FSM engine — same code runs for any table
typedef struct {
    State current;
} FSM;

void fsm_init(FSM *fsm) { fsm->current = ST_IDLE; }

void fsm_process(FSM *fsm, Event event) {
    const Transition *t = &fsm_table[fsm->current][event];
    printf("State: %d + Event: %d → State: %d\n",
           fsm->current, event, t->next_state);
    if (t->action) t->action();
    fsm->current = t->next_state;
}

int main(void) {
    FSM motor;
    fsm_init(&motor);

    fsm_process(&motor, EV_START);   // IDLE → RUNNING
    fsm_process(&motor, EV_FAULT);   // RUNNING → ERROR
    fsm_process(&motor, EV_START);   // stays ERROR (no action)
    fsm_process(&motor, EV_RESET);   // ERROR → IDLE
    fsm_process(&motor, EV_STOP);    // IDLE → IDLE (no action)
    return 0;
}
```

---

## 4. Real Embedded Example — UART Packet Parser

UART packets have format: `[0xAA][0xBB][LEN][DATA...][CHECKSUM]`

```c
#include <stdint.h>
#include <string.h>

// Parser states
typedef enum {
    PARSE_IDLE,
    PARSE_HEADER1,   // got 0xAA, waiting for 0xBB
    PARSE_LENGTH,    // got header, waiting for length
    PARSE_DATA,      // collecting data bytes
    PARSE_CHECKSUM,  // verify checksum
    PARSE_COMPLETE,
    PARSE_ERROR,
} ParseState;

#define MAX_PAYLOAD  64
#define HEADER1      0xAA
#define HEADER2      0xBB

typedef struct {
    ParseState state;
    uint8_t    payload[MAX_PAYLOAD];
    uint8_t    length;
    uint8_t    bytes_received;
    uint8_t    checksum;
} PacketParser;

void parser_init(PacketParser *p) {
    memset(p, 0, sizeof(*p));
    p->state = PARSE_IDLE;
}

void parser_reset(PacketParser *p) {
    parser_init(p);
}

// Returns 1 when a complete packet is ready
uint8_t parser_feed(PacketParser *p, uint8_t byte) {
    switch (p->state) {

        case PARSE_IDLE:
            if (byte == HEADER1) {
                p->state = PARSE_HEADER1;
            }
            break;

        case PARSE_HEADER1:
            if (byte == HEADER2) {
                p->state    = PARSE_LENGTH;
                p->checksum = 0;
            } else {
                parser_reset(p);   // bad header — start over
            }
            break;

        case PARSE_LENGTH:
            if (byte == 0 || byte > MAX_PAYLOAD) {
                p->state = PARSE_ERROR;
                break;
            }
            p->length         = byte;
            p->bytes_received = 0;
            p->checksum      += byte;
            p->state          = PARSE_DATA;
            break;

        case PARSE_DATA:
            p->payload[p->bytes_received++] = byte;
            p->checksum += byte;
            if (p->bytes_received >= p->length) {
                p->state = PARSE_CHECKSUM;
            }
            break;

        case PARSE_CHECKSUM:
            if ((uint8_t)(p->checksum + byte) == 0xFF) {
                p->state = PARSE_COMPLETE;
                return 1;   // packet ready!
            } else {
                p->state = PARSE_ERROR;
            }
            break;

        case PARSE_ERROR:
        case PARSE_COMPLETE:
            parser_reset(p);
            break;
    }
    return 0;
}

// How to use in UART ISR:
// void USART1_IRQHandler(void) {
//     uint8_t byte = USART1->DR;
//     if (parser_feed(&uart_parser, byte)) {
//         process_packet(&uart_parser);
//         parser_reset(&uart_parser);
//     }
// }
```

---

## 5. Button Debounce FSM

```c
typedef enum {
    BTN_RELEASED,
    BTN_DEBOUNCE_PRESS,
    BTN_PRESSED,
    BTN_DEBOUNCE_RELEASE,
} ButtonState;

typedef struct {
    ButtonState state;
    uint32_t    timer;
    uint8_t     pressed;    // output: 1 when button event detected
    uint8_t     released;
} Button;

#define DEBOUNCE_MS 20

void button_update(Button *btn, uint8_t raw_state, uint32_t now_ms) {
    btn->pressed  = 0;
    btn->released = 0;

    switch (btn->state) {
        case BTN_RELEASED:
            if (raw_state == 0) {   // active low
                btn->timer = now_ms;
                btn->state = BTN_DEBOUNCE_PRESS;
            }
            break;

        case BTN_DEBOUNCE_PRESS:
            if (raw_state != 0) {
                btn->state = BTN_RELEASED;   // bounced — ignore
            } else if ((now_ms - btn->timer) >= DEBOUNCE_MS) {
                btn->state   = BTN_PRESSED;
                btn->pressed = 1;   // CONFIRMED PRESS EVENT
            }
            break;

        case BTN_PRESSED:
            if (raw_state != 0) {
                btn->timer = now_ms;
                btn->state = BTN_DEBOUNCE_RELEASE;
            }
            break;

        case BTN_DEBOUNCE_RELEASE:
            if (raw_state == 0) {
                btn->state = BTN_PRESSED;   // bounced — ignore
            } else if ((now_ms - btn->timer) >= DEBOUNCE_MS) {
                btn->state    = BTN_RELEASED;
                btn->released = 1;   // CONFIRMED RELEASE EVENT
            }
            break;
    }
}

// Usage in main loop:
// Button user_btn = {0};
// while (1) {
//     uint8_t raw = !(GPIOC->IDR & (1<<13));  // active low
//     button_update(&user_btn, raw, HAL_GetTick());
//     if (user_btn.pressed)  { /* do something on press  */ }
//     if (user_btn.released) { /* do something on release */ }
// }
```

---

## Exercises

1. Implement a vending machine FSM with states: IDLE, SELECT, PAYMENT, DISPENSE, CHANGE.
   Events: ITEM_SELECTED, COIN_INSERTED, CANCEL, ITEM_DISPENSED.

2. Implement a simple serial AT-command parser FSM that processes: `AT+CMD=VALUE\r\n`
   States: WAIT_A, WAIT_T, WAIT_PLUS, COMMAND, WAIT_EQUALS, VALUE, WAIT_CR, WAIT_LF, DONE.

3. Add a HOLD state to the button FSM — fires a `held` event if button is pressed for more than 2 seconds.

4. Convert the traffic light FSM to use the table-driven approach.

---

## Key Takeaways

- FSM = current state + event → next state + action
- Switch/case is fine for simple FSMs (3–5 states)
- Table-driven FSMs scale better and are easier to extend
- UART parsers, protocol handlers, and UI flows all use FSMs
- Always reset/handle the ERROR state — never get stuck

---

**Next:** C-12 — Linked Lists and Data Structures
