# 7-segment-display
# 0-9 Counter using 555 Timer and CD4026

A 7-segment display counter built on a breadboard. No code needed.

## Components
- 555 timer IC
- CD4026 counter IC
- Common cathode 7-segment display
- 10k potentiometer
- 1k resistor
- 100uF 16V capacitor
- Red LED
- 9V battery

## Working
The 555 timer generates clock pulses. The CD4026 counts
them and drives the display from 0 to 9. The potentiometer
changes the counting speed.

## Challenge
My display was common cathode, but I had wired it
as common anode. So it did not work at first.
