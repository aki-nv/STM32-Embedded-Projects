# STM32 Embedded Projects

A collection of STM32 firmware experiments and peripheral-interfacing examples developed while learning embedded systems. The repository preserves the original STM32CubeMX-generated source files and project configurations supplied for each exercise.

## Included exercises

| Folder | Exercise | Main concepts |
|---|---|---|
| `ADC_c0/` | ADC input and voltage calculation | 12-bit ADC, conversion, UART output |
| `ADC_display/` | ADC display experiment | ADC, voltage calculation, UART configuration |
| `I2C/` | I2C communication test | I2C master transmit |
| `UART3_LED/` | USART3 and LED test | UART initialization, GPIO |
| `UART/` | UART transmission | USART2 transmit |
| `PWM/` | Variable-duty-cycle PWM | TIM3, PWM channel 1 |
| `XY_Stepper_Control/` | XY stepper motor movement | GPIO STEP/DIR control; related to the [XY Keyboard Tester](https://github.com/aki-nv/XY-Keyboard-Tester) |
| `STM_ESP_UART/` | STM32 UART communication test | USART1 transmit/receive experiment |
| `UserSwitch_ADC/` | Button-triggered ADC measurement | ADC, button input, voltage-divider resistance calculation |
| `GPIO_UserSwitch/` | GPIO output switching | GPIO, independent output toggling |

The `GPIO/1_LED_blinking.ioc` file is also included as a standalone CubeMX configuration. The duplicate ADC CubeMX configuration is retained as `ADC_c0/ADC_c0-duplicate.ioc`.

## Project files

Each exercise folder contains the available `main.c`, `main.h`, and `.ioc` files from the corresponding upload. Some experiments were supplied without every generated project file; the repository does not fabricate missing startup, linker, HAL, or build files.

## Important notes

- These are learning experiments and source snapshots, not all fully packaged, independently buildable CubeIDE projects.
- Review the MCU, pin mapping, clock configuration, wiring, and required generated HAL files before building.
- Some experiments have known implementation gaps. For example, the STM32–ESP UART exercise mixes blocking receive with an interrupt callback, and its interrupt receive is not started in the supplied code.
- The ADC/button resistance example depends on the actual external voltage-divider wiring and on serial-output initialization being present in the complete project.
- The XY stepper firmware is included here as an embedded-control example and is also documented in its dedicated project repository.

## Toolchain

STM32CubeMX / STM32CubeIDE, STM32 HAL, C.

## Related project

- [XY Keyboard Tester](https://github.com/aki-nv/XY-Keyboard-Tester)
