# STM32F411CEU6 BLack Pill - Button input (Bare Metal)
Direct register access. No HAL. No Library. Just Manual Reference

## What this does?
When we press the KEY Button on the board (PA0) -> LED on PC13 turn ON
When we release the KEY Button -> LED turn OFF
Active low logic on both button and LED.

## Hardware i use
- STM32F411CEU6 WeAct Black Pill
- WeAct Mini ST-Link (SWD)
- Pop!_OS 22.04 | STM32CubeIDE 2.0.0 | STM32CubeMX 6.17

## Register used
| Register | Address | Purpose |
|----------|---------|---------|
| RCC_AHB1ENR | 0x40023830 | Enable GPIOA + GPIOC clocks |
| GPIOA_MODER | 0x40020000 | PA0 as input (00) |
| GPIOA_PUPDR | 0x4002000C | PA0 pull-up enable (01) |
| GPIOA_IDR | 0x40020010 | Read PA0 button state |
| GPIOC_MODER | 0x40020800 | PC13 as output (01) |
| GPIOC_ODR | 0x40020814 | Control PC13 LED |

# Key Concept i Learned
- Memory Mapped I/O: Hardware registers = memory addresses
- volatile const for read-only register (IDR - INPUT DATA REGISTER)
- Active low: button pressed = LOW (0), LED on = LOW (0)
- Pull-up resistor: pin HIGH when not pressed

# Reference
RM0383 - STM32F411 Reference Manual
