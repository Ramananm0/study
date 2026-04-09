# BM-03 — Interrupts: NVIC, ISR, Priority, EXTI
**Module:** Bare-Metal Coding | **Time:** ~2 hours | **Level:** Intermediate
> Interrupts are the heartbeat of embedded systems. Master these and everything else clicks.

---

## Learning Objectives
- Understand what an interrupt is and why it exists
- Configure NVIC (Nested Vector Interrupt Controller) on ARM Cortex-M
- Write correct ISRs
- Use EXTI for GPIO interrupts
- Handle shared data safely between ISR and main

---

## 1. What Is an Interrupt?

Without interrupts, you must **poll** — constantly checking if something happened:

```c
// POLLING — wastes CPU while waiting
while (1) {
    if (UART_DR_ready) {      // check every loop
        process_data();
    }
    if (button_pressed) {     // check every loop
        handle_button();
    }
    do_other_work();           // delayed by polling overhead
}
```

With **interrupts**, the CPU does real work and hardware taps it on the shoulder:

```
Normal execution:    ──────────────────────────────────────────────────►
                                        │                │
                          UART byte arrives         GPIO edge
                                        │                │
                                        ▼                ▼
ISR executes:                     [UART_ISR]        [EXTI_ISR]
                                        │                │
                                        ▼                ▼
Resume normal:    ──────────────────────────────────────────────────────►
```

---

## 2. ARM Cortex-M Interrupt Architecture

```
┌─────────────────────────────────────────────┐
│              ARM Cortex-M7 (STM32F7)        │
│                                             │
│  CPU ◄──────── NVIC ◄──── IRQ0 (WWDG)      │
│                │     ◄──── IRQ1 (PVD)      │
│                │     ◄──── IRQ4 (EXTI0)    │
│                │     ◄──── IRQ37 (USART1)  │
│                │     ◄──── IRQ38 (USART2)  │
│                │     ◄──── ... (240 total) │
│                │                           │
│  SysTick ──────┘                           │
└─────────────────────────────────────────────┘

NVIC = Nested Vector Interrupt Controller
     - Manages all 240 external interrupts
     - Handles priority (0=highest, 255=lowest)
     - Supports nesting (higher priority can interrupt lower)
```

---

## 3. Interrupt Vector Table

The vector table is an array of function pointers in flash at address 0x00000000.

```c
// Simplified vector table (actual one has 256+ entries)
// In startup_stm32f746xx.s (assembly file in your project)
__Vectors:
    .word   _estack              // Stack pointer initial value
    .word   Reset_Handler        // 0: Reset
    .word   NMI_Handler          // 1: NMI
    .word   HardFault_Handler    // 2: Hard Fault
    .word   ...
    .word   SysTick_Handler      // 15: SysTick
    .word   WWDG_IRQHandler      // 16: IRQ0
    .word   ...
    .word   USART1_IRQHandler    // 53: IRQ37
    .word   EXTI0_IRQHandler     // 22: IRQ6
```

Your ISR function name MUST match exactly what the startup file expects.

---

## 4. Writing a Correct ISR

```c
// ── Rules for ISRs ──────────────────────────────────────────
// 1. Keep it SHORT — do minimum work, set a flag, exit
// 2. No blocking calls (HAL_Delay, printf, etc.)
// 3. No dynamic memory (malloc/free)
// 4. Clear the interrupt flag at the start or end
// 5. Variables shared with main must be volatile

volatile uint8_t uart_rx_flag = 0;
volatile uint8_t uart_rx_data = 0;

// ISR for USART1 receive
void USART1_IRQHandler(void) {
    // 1. Check which interrupt fired (RX not empty)
    if (USART1->SR & USART_SR_RXNE) {
        uart_rx_data = (uint8_t)(USART1->DR & 0xFF);  // clears RXNE
        uart_rx_flag = 1;
    }
    // 2. Handle TX complete if needed
    if (USART1->SR & USART_SR_TC) {
        USART1->CR1 &= ~USART_CR1_TCIE;  // disable TC interrupt
    }
}

// Main loop processes the flag:
int main(void) {
    // ... setup ...
    while (1) {
        if (uart_rx_flag) {
            uart_rx_flag = 0;           // clear flag first!
            process_byte(uart_rx_data);
        }
    }
}
```

---

## 5. NVIC Configuration

```c
#include "stm32f7xx.h"  // CMSIS

// ── Enable an interrupt ─────────────────────────────────────
void enable_uart1_interrupt(void) {
    // Step 1: Configure peripheral to generate interrupt
    USART1->CR1 |= USART_CR1_RXNEIE;   // enable RX interrupt in USART

    // Step 2: Set priority (0 = highest, 15 = lowest for 4-bit priority)
    NVIC_SetPriority(USART1_IRQn, 5);   // priority 5

    // Step 3: Enable in NVIC
    NVIC_EnableIRQ(USART1_IRQn);
}

// ── Disable an interrupt ────────────────────────────────────
void disable_uart1_interrupt(void) {
    NVIC_DisableIRQ(USART1_IRQn);
}

// ── Global interrupt enable/disable ─────────────────────────
__disable_irq();   // disable ALL interrupts (critical section)
// ... do atomic operation ...
__enable_irq();    // re-enable ALL interrupts

// ── Better: save and restore ────────────────────────────────
uint32_t primask = __get_PRIMASK();
__disable_irq();
// ... critical section ...
__set_PRIMASK(primask);   // restore previous state
```

---

## 6. Priority — The Most Misunderstood Part

On STM32 with 4-bit priority (16 levels):

```
Priority 0  = HIGHEST (can interrupt everything)
Priority 15 = LOWEST

Priority grouping (NVIC_PriorityGroupConfig):
  Group 4: 4 bits preemption, 0 bits sub-priority (use this in HAL)
  Group 3: 3 bits preemption, 1 bit sub-priority
  ...

Preemption priority: can interrupt a lower-priority ISR
Sub-priority: tie-breaking when two same-preemption IRQs fire together

Rule of thumb (HAL default = Group 4):
  0-4:   System critical (SysTick at 15, not 0!)
  5-10:  Peripheral ISRs (UART, SPI, I2C, timers)
  10-15: Low priority tasks

Common HAL assignments:
  SysTick: 15   (lowest — can be preempted by anything)
  UART RX:  5
  Timer:    6
  GPIO:     7
```

---

## 7. EXTI — External GPIO Interrupts

```c
// Trigger an interrupt when a pin changes state

#include "stm32f7xx_hal.h"

// Example: Button on PC13 (STM32F746-DISCO user button)

void MX_GPIO_Init(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    // Enable GPIOC clock
    __HAL_RCC_GPIOC_CLK_ENABLE();

    // Configure PC13 as interrupt input
    GPIO_InitStruct.Pin   = GPIO_PIN_13;
    GPIO_InitStruct.Mode  = GPIO_MODE_IT_FALLING;  // interrupt on falling edge
    // GPIO_MODE_IT_RISING  = rising edge
    // GPIO_MODE_IT_RISING_FALLING = both edges
    GPIO_InitStruct.Pull  = GPIO_NOPULL;
    HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

    // Configure NVIC for EXTI line 13
    HAL_NVIC_SetPriority(EXTI15_10_IRQn, 7, 0);
    HAL_NVIC_EnableIRQ(EXTI15_10_IRQn);
}

// ISR — called for EXTI10 to EXTI15
void EXTI15_10_IRQHandler(void) {
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_13);  // HAL clears flag, calls callback
}

// Callback — called by HAL after clearing the flag
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    if (GPIO_Pin == GPIO_PIN_13) {
        // Button was pressed — do something minimal here
        button_event = 1;   // set flag, handle in main
    }
}
```

---

## 8. SysTick — The System Heartbeat

SysTick fires every 1ms (default in HAL) and is used for `HAL_GetTick()`.

```c
// SysTick ISR (already in HAL — shown for understanding)
void SysTick_Handler(void) {
    HAL_IncTick();      // increments uwTick counter
    // Your periodic code here (keep it short!):
    // system_tick_ms++;
}

// Override HAL_GetTick() for custom timing:
uint32_t HAL_GetTick(void) {
    return uwTick;   // global counter, incremented in SysTick_Handler
}

// Your timing pattern:
uint32_t last_time = HAL_GetTick();
while (1) {
    if (HAL_GetTick() - last_time >= 100) {  // every 100ms
        last_time = HAL_GetTick();
        do_periodic_task();
    }
}
```

---

## 9. Ring Buffer — ISR-Safe Data Exchange

The proper way to pass data from ISR to main loop:

```c
#define RX_BUFFER_SIZE 256

typedef struct {
    uint8_t  buf[RX_BUFFER_SIZE];
    volatile uint16_t head;   // written by ISR
    volatile uint16_t tail;   // read by main
} RingBuffer;

RingBuffer rx_buf = {0};

// ISR: push byte
void push_byte(RingBuffer *rb, uint8_t byte) {
    uint16_t next = (rb->head + 1) % RX_BUFFER_SIZE;
    if (next != rb->tail) {   // not full
        rb->buf[rb->head] = byte;
        rb->head = next;
    }
    // if full: drop byte (or set overflow flag)
}

// Main: pop byte
uint8_t pop_byte(RingBuffer *rb, uint8_t *byte) {
    if (rb->tail == rb->head) return 0;  // empty
    *byte    = rb->buf[rb->tail];
    rb->tail = (rb->tail + 1) % RX_BUFFER_SIZE;
    return 1;
}

// In ISR:
void USART1_IRQHandler(void) {
    if (USART1->SR & USART_SR_RXNE) {
        push_byte(&rx_buf, (uint8_t)USART1->DR);
    }
}

// In main:
uint8_t byte;
while (pop_byte(&rx_buf, &byte)) {
    process_byte(byte);
}
```

---

## 10. Common Interrupt Bugs

```c
// BUG 1: Forgetting volatile on shared variable
uint8_t flag = 0;              // BUG: compiler may cache in register
volatile uint8_t flag = 0;    // CORRECT

// BUG 2: Not clearing the interrupt flag
void USART1_IRQHandler(void) {
    // If you don't read DR or clear RXNE, interrupt fires forever!
    uint8_t data = USART1->DR;  // reading DR clears RXNE
}

// BUG 3: Too much work in ISR
void TIM6_IRQHandler(void) {
    TIM6->SR &= ~TIM_SR_UIF;   // clear flag
    printf("timer!\n");         // BUG: printf blocks! ISR never returns fast
}

// BUG 4: Wrong ISR name (silently fails!)
void USART_IRQHandler(void) { }    // WRONG — never called
void USART1_IRQHandler(void) { }   // CORRECT

// BUG 5: Priority inversion — UART ISR calls function that uses HAL_Delay
// HAL_Delay polls SysTick. If UART priority > SysTick priority → deadlock!
// Rule: never call HAL_Delay inside an ISR
```

---

## Exercises

1. Write an EXTI interrupt handler for a button on PA0. Toggle an LED on PC13 in the callback. The LED must not flicker (debounce in the ISR or use a flag).

2. Implement a ring buffer with capacity 128 bytes. Write `push` and `pop` functions. Test with a simulated ISR (just call push from a loop).

3. Configure two interrupts at different priorities. Show (via flags/counters) that the higher priority one preempts the lower one.

4. Implement a 1ms SysTick-based software timer that calls a callback function after a configurable delay.

---

## Key Takeaways

| Concept | Rule |
|---------|------|
| ISR length | Keep it under 1µs ideally. Set flag, exit. |
| Shared variables | Always `volatile` |
| ISR names | Must match startup file exactly |
| Priority | Lower number = higher priority in ARM |
| Data exchange | Use ring buffers between ISR and main |
| Never in ISR | HAL_Delay, printf, malloc, blocking loops |

---

**Next:** BM-04 — Timers (counting, delays, PWM)
