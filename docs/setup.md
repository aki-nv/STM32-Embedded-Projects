# Development setup

## Recommended tools

- STM32CubeIDE
- STM32CubeMX (integrated with CubeIDE in current workflows)
- ST-LINK debugger/programmer
- A serial terminal for UART examples
- A multimeter for checking supply and analog voltages

## Before building an example

Record:
- Exact STM32 part number and development board
- Clock source and clock configuration
- Pin assignments
- Peripheral configuration
- Supply voltage and input limits
- Toolchain and firmware package version

Do not assume pin mappings or ADC reference values from a different STM32 family.
