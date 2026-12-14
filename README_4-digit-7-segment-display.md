# 4-Digit 7-Segment Display Countdown

Arduino project that counts down from 9 to 0 on a 4-digit 7-segment display. A 74HC595 shift register drives the display's segment lines, so the segments need only 3 Arduino pins (data, clock, latch) instead of 8.

Based on the Elegoo UNO R3 starter kit lesson for the 4-digit display.

## Hardware

- Arduino Uno R3 (Elegoo kit)
- 4-digit 7-segment display
- 74HC595 shift register
- Current-limiting resistors: [value and count]
- Breadboard and jumper wires

## How it works

- The sketch sends one byte to the 74HC595 with `shiftOut()` over data, clock, and latch lines. The latch pin copies the byte to the outputs all at once, so the segments change cleanly.
- Each character is stored as one byte in a lookup table. Each bit turns on one segment: bit 0 is segment a, bit 1 is b, and so on up to bit 6 for g, with bit 7 for the decimal point. For example, `0x3F` (`00111111`) lights segments a through f and draws a "0", and `0x06` draws a "1".
- The table has 17 entries: digits 0 to 9, letters A to F, and a blank entry that turns the display off.
- `loop()` counts down from 9 to 0 and repeats. Each number stays up for 1200 ms, set by `delay(1200)`.
- The sketch drives only the segment lines. The digit-select pins are wired [describe, for example "to GND"], so [describe what shows on the four digits].

## Wiring

| Arduino pin | 74HC595 pin | Function |
|---|---|---|
| 8 | DS (14) | Serial data |
| 10 | SHCP (11) | Shift clock |
| 9 | STCP (12) | Latch |
| 5V | VCC (16), MR (10) | Power, reset held high |
| GND | GND (8), OE (13) | Ground, outputs enabled |

74HC595 outputs Q0 to Q7 connect to the display's segment pins a to g and the decimal point through resistors, in bit order: [confirm the mapping used on your build].

## Run it

1. Wire the circuit as above.
2. Open the sketch in the Arduino IDE.
3. Select Arduino Uno and the right port, then upload.
4. Change the value in `delay(1200)` to speed up or slow down the countdown.

## What I practiced

- Serial-to-parallel conversion with a shift register
- Lookup tables and bit patterns for segment control
- Cutting pin count with a data, clock, and latch interface, which is the same idea as SPI

## Photo / demo

[Add a photo or short video of the build]
