<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

Digital traffic light with a timer, driven by clock pulses. A 7-segment display shows the countdown for each phase:

1. **Green:** counts from 4 to 1 over 8 pulses (each digit lasts 2 pulses).
2. **"A" phase (yellow):** a 1-pulse transition to red.
3. **Red:** counts from 3 to 1.

If the pedestrian request (DIP switch) is set to 1 when the display reaches 2 or 1, green is cut short and the light goes straight to the "A" phase. Red is then extended, counting from 5 to 1, and the display's decimal point lights up to indicate that pedestrians may cross.

## How to test

1. Apply clock pulses to advance the timer.
2. With the pedestrian DIP switch at 0, watch the normal cycle: green (4→1), "A", and red (3→1).
3. Set the pedestrian DIP switch to 1 during green: green is interrupted, "A" appears, and red counts from 5 to 1 with the decimal point lit.
4. Set the DIP switch back to 0 to return to the normal cycle.

## External hardware

- 7-segment display (with decimal point)
- DIP switch or push button for the pedestrian request
- Green, yellow, and red LEDs (optional)
