# STM32 peripheral notes

## GPIO
Configure a pin's mode, output type, pull-up/pull-down and speed according to the connected circuit.

## ADC
For a voltage-divider measurement, calculate the divider ratio and ensure the ADC pin voltage remains within the MCU's specified input range. Convert raw ADC counts using the configured resolution and reference voltage, then compensate for the divider ratio.

## PWM
PWM duty cycle is the fraction of each period for which the output is active. Timer period and prescaler determine frequency; compare value determines duty cycle.

## UART
UART communication requires matching baud rate, data bits, parity and stop bits at both ends.

## I²C and SPI
I²C uses a shared clock and addressed data bus. SPI uses clock, data lines and typically a chip-select signal for each peripheral.

> These notes are conceptual. Use the reference manual and datasheet for the exact STM32 device before selecting register values or electrical limits.
