# STM32 Embedded Projects

A collection of practical STM32 firmware experiments and peripheral-interfacing examples, written in C.

The goal of this repository is to document embedded fundamentals through small, understandable projects: peripheral setup, register/HAL usage, measurement, communication and debugging.

## Topics

- GPIO input/output
- ADC measurement and voltage-divider interfacing
- PWM generation
- UART communication
- I²C and SPI peripheral communication
- Timers and interrupts
- Debugging and firmware organization

## Repository structure

```text
STM32-Embedded-Projects/
├── examples/
│   ├── gpio-blink/
│   ├── adc-voltage-monitor/
│   ├── pwm-output/
│   └── uart-communication/
├── docs/
│   ├── setup.md
│   └── peripheral-notes.md
└── README.md
```

## Hardware and software

Examples are intended for STM32 microcontrollers and STM32CubeIDE / STM32CubeMX workflows. Exact MCU, board, clock and pin configuration must be recorded per example.

## Getting started

1. Open the example folder you want to explore.
2. Read its local README for hardware assumptions and pin configuration.
3. Configure the project for your exact STM32 part and board.
4. Build and flash using the appropriate ST-LINK/debug setup.

## Status

This repository begins as a structured learning and project log. Individual examples will be added with tested source code, wiring notes and expected results as they are validated.
