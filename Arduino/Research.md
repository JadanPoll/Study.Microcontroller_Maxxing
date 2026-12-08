
**Start with** **arduino/arduino-cli****.** It's the best entry point for understanding how firmware goes from source code to a physical Arduino board.

Three repositories are particularly relevant:
| Repository | What you'll learn |
| --- | --- |
| **arduino-cli** | Compiling, board detection, uploading firmware, invoking toolchains |
| ArduinoCore-avr | AVR startup code, hardware registers, interrupts, board configuration |
| arduino-fwuploader | Firmware uploading and updating for supported Arduino boards |

For the actual low-level flashing protocol, also investigate avrdude (maintained outside Arduino's organization).

**The critical progression:**

`Source → Compiler → .hex/.bin → Upload tool → Bootloader/programmer → Flash memory → Reset → Execution`

If you're especially interested in crossing from software into hardware, **ArduinoCore-avr + avrdude** is the most revealing combination.
