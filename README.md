# ESP32 LDR Light Sensor

Read ambient light levels using an LDR (Light Dependent Resistor) with ESP32.

## How it works
Reads analog value from LDR on GPIO 34 every 500ms and prints it to Serial Monitor. Higher values = more light, lower values = darkness.

## Components
- ESP32 Dev Board
- LDR
- 10kΩ resistor (voltage divider)

## Wiring
| Component      | ESP32 Pin |
|----------------|-----------|
| LDR (via divider) | GPIO 34 |

## Part of
[EC Simplified](https://www.youtube.com/@ECSimplifiedKannada) — ESP32 beginner series

