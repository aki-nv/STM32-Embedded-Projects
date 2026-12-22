# Source inventory and review notes

This repository preserves the uploaded STM32 source and CubeMX configuration files. File names have been normalized into descriptive folders; the source code itself is retained as supplied.

## Folder mapping

- `ADC_c0/`: original `main.c`, `main.h`, and `ADC_c0.ioc`; an identical second upload is retained as `ADC_c0-duplicate.ioc`.
- `ADC_display/`: ADC display source and `ADC_display.ioc`.
- `I2C/`: I2C source and `communication.ioc`.
- `UART3_LED/`: USART3/LED source and `hi.ioc`.
- `UART/`: UART source and `UART.ioc`.
- `PWM/`: TIM3 PWM source and `PWM.ioc`.
- `XY_Stepper_Control/`: two-motor STEP/DIR source and its CubeMX configuration.
- `STM_ESP_UART/`: USART1 test source and `STM_ESP_TESTING.ioc`.
- `UserSwitch_ADC/`: ADC/button resistance experiment and `userswitch.ioc`.
- `GPIO_UserSwitch/`: PA5/PC9 output toggling and `namankafav.ioc`.
- `GPIO/1_LED_blinking.ioc`: standalone LED-blink configuration; no matching `main.c` was supplied in this batch.

## Review notes

### ADC_c0
The source reads ADC data and calculates voltage. Keep the matching C0 CubeMX project configuration with it.

### ADC_display
The source includes ADC measurement and a UART output handle. Confirm the complete generated UART initialization and retargeted `printf` implementation are present before treating serial output as a verified build result.

### I2C
The source performs a basic I2C master transmit of a single byte. Confirm the target peripheral address and the connected device's address format against the actual hardware.

### UART3_LED
The source initializes USART3 and toggles an LED. The supplied main loop does not transmit UART data.

### UART
The source transmits a byte array through USART2. It is retained as an independent UART exercise.

### PWM
TIM3 Channel 1 is started and its compare value is swept up and down to vary duty cycle. The CubeMX file configures PA6 as the PWM output.

### XY_Stepper_Control
The source drives two stepper-driver STEP/DIR inputs through GPIO and runs a programmed six-segment movement sequence. This firmware is part of the XY Keyboard Tester work; see the linked dedicated repository. The source alone does not establish calibrated geometric accuracy or closed-loop position feedback.

### STM_ESP_UART
The source configures USART1 at 115200 baud and attempts transmit/receive. The initial receive is blocking, while the callback is written for interrupt reception; the callback's interrupt receive is not started in the supplied main flow. Verify the external device and wiring before describing this as confirmed STM32–ESP32 two-way communication.

### UserSwitch_ADC
The source samples ADC channel 0 while the user button is pressed and calculates an estimated resistance using a 1 kΩ reference resistor and a 3.3 V reference. The formula assumes a particular voltage-divider topology. The supplied source uses `printf`, so confirm UART retargeting and the physical divider wiring.

### GPIO_UserSwitch
The source toggles PA5 and PC9 as separate outputs with one-second delays. The CubeMX configuration also initializes the user button and COM1, although the loop does not use them.

## Build completeness

Only uploaded source/header/configuration files are included. The repository intentionally excludes generated build directories, caches, compile databases, and unrelated build artifacts. To build a project, open or recreate it in STM32CubeIDE with the correct MCU and matching generated HAL/startup/linker files.
