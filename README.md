# stm32-exti-debounce-baremetal

Target MCU: STM32F103C8T6 (BluePill)

### Desciption
This project demonstrates interrupt-driven GPIO control using bare-metal register programming on STM32.

A push button connected to PA0 triggers an EXTI interrupt that cycles through multiple LED modes on PC13.

### Features
-Direct register level GPIO configuration
-EXTI interrupt using AFIO and NVIC
-Interrupt driven state machine (mode switching)
-Software button debouncing by temporarily masking EXTI
-No delay inside ISR

### Debouncing strategy
-EXTI interrupt is disabled inside the ISR
-A timestamp is recorded using SysTick
-EXTI is re-enabled in the main loop after 50ms

### Notes
-HAL is used only for SysTick timing (HAL_Delay, HAL_GetTick)
