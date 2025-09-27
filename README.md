# MC34063 model - "TF34063"

## General info
(Version 1.0, September 2025)
- This is a simulation model for the MC34063 chip and was developed because of bad performance and instability of various models found online.
- This was verified to work using LTspice and Ngspice.
- Chip GND doesn't have to be connected to the global circuit GND. The simulation model should work with or without starting the supply voltage from zero.

### What is and what isn't modeled
- The model was mostly verified against various datasheets, several random physical chips and the TI SLVA252B note. It should meet major datasheet parameters. Some pin-related PN junctions/transistors and rough parasitic capacitances are modeled, at least on pins where they are likely to be relevant in normal operation.
- Parasitic package inductances are not included and the model is mostly behavioral (not exactly modeled against the physical circuit, not based on deep reverse engineering of the chip). Internally, the signals from various pins 

### Model pinout
- 1: SWC, switch collector
- 2: SWE, switch emitter
- 3: CT, timing capacitor
- 4: GND, chip ground
- 5: FB, comparator input (feedback)
- 6: VCC, power input
- 7: IPK, peak current sense
- 8: DRC, driver collector

---

## Using the model
### Including the model in LTspice (and other simulators)
- Put the model subcircuit file (tf34063.sub) in the same directory as the schematic file or in the search paths for models/libraries.
- Include the .sub file using the SPICE include directive: .include "tf34063.sub"
- Use the DIP8 symbol (Place Component -> search for DIP8) 
- Change the symbol's SpiceLine (right click on symbol) to tf34063
For other simulators, the process will be generally similar (e.g. in KiCad, use the text function to include the model and set symbol's SPICE model).

### Using multiple models in one circuits
- The symbol can't be just copied, as this will behave like if both chips are paralleled.
- To circumvent this, make multiple copies of the file, name the copies (for example) tf30463a, tf34063b and also change the name in the line starting with ".subckt" in each of the file. Then select the separate "new" model for each symbol.

### Testing the model
- A working LTspice simulation for the inverting version is in the "TF34063 inverting converter test.asc" file.

---

## Licensing
(c) 2025 František Štefanec ("Tefa's electronics"). License: BSD 3-clause, or CC BY-SA 3.0/4.0. The model is provided for free with little restriction, but without any warranty.
