This is the circuit used that corresponds to the code as written.

## Materials
- FSRs (see [sensors page](https://github.com/smalois/HID-dancepad/wiki/Sensors))
- 10k resistors (one for each panel, plus one for the push button)
- 1 push button
- Teensy 3.2
- Assorted wires

## Procedure
Note that there are some configurable elements here. It is not necessary to use all 10k resistors, just make sure to specify what resistance value each panel uses in the resistors[] structure.

This board is configured for four panels. More panels can be added by continuing to add FSRs and resistors following the same pattern as the first four, using subsequent analog inputs (A4, A5, A6, ...).

Each FSR in the image below represents a single panel. In practice, these single FSRs represent an arrangement of FSRs as shown in the [sensors page](https://github.com/smalois/HID-dancepad/wiki/Sensors).

**Important Note:** This slightly outdated image shows 10k resistors instead of the recommended 1k. I've noticed better performance (more discrete values available) from using 1k resistors. The resistor value on the push button doesn't matter-- it's just to prevent a direct short which I've heard is bad.

![breadboard](https://github.com/smalois/HID-dancepad/blob/master/images/Electronics/dancepad_bb.jpg)

Pictured is a Teensy 3.1. I've only tested with a 3.2, but either should work.