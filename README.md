# Arduino Function Generator using an 8-bit R-2R DAC

A simple function generator built with an **Arduino Uno** and simulated in **Proteus**. It generates **sine, square, triangle and sawtooth** waves with adjustable frequency.

## Features
- Four selectable waveforms
- Frequency control using a potentiometer
- 8-bit R-2R ladder DAC
- 20x4 LCD interface
- Output viewed on an oscilloscope

## Main Concept
The Arduino Uno has no true analog output, so an **R-2R resistor ladder** works as a Digital-to-Analog Converter (DAC).

1. The Arduino sends an 8-bit value (0–255) on pins D0–D7.
2. The ladder converts it into a proportional voltage: **Vout ≈ (Value / 256) × 5 V**
3. Sending a sequence of values repeatedly forms the waveform.
4. The speed at which the sequence repeats sets the frequency.

```
Buttons + Potentiometer -> Arduino Uno -> R-2R DAC -> Waveform Output
                                |
                                +-> LCD
```

## Components
| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| 10 kΩ resistor (7 ladder, 4 pull-down) | 11 |
| 20 kΩ resistor (8 ladder, 1 termination) | 9 |
| Push button | 4 |
| Potentiometer | 1 |
| 20x4 LCD (LM044L) | 1 |
| Oscilloscope | 1 |

## Pin Connections
| Arduino Pin | Connection |
|---|---|
| D0–D7 | DAC input (D0 = LSB, D7 = MSB) |
| D8, D9, D10, D11 | LCD D7, D6, D5, D4 |
| D12 | LCD E |
| D13 | LCD RS |
| A0 | Triangle button |
| A1 | Sawtooth button |
| A2 | Sine button |
| A3 | Square button |
| A4 | Frequency potentiometer |

## How to Run
1. Open the project file in Proteus.
2. Compile the Arduino sketch and load the `.hex` file into the Uno.
3. Start the simulation.
4. Press a button to select a waveform.
5. Turn the potentiometer to change the frequency.
6. Observe the output on the oscilloscope.

## Hardware Notes
- D0 and D1 are also the serial pins. Disconnect them if code upload fails.
- Add an op-amp buffer at the output before driving a load.

