# VSD Squadron Ultra — Component Study Handbook

Students must study a component before using it. Use the actual VSD Thejas Ultra PCB, approved schematic and BOM. Use actual VSD Squadron Ultra/kit photographs only; do not use generic Arduino board images.

## Required study format
1. Component name and PCB reference/designator.
2. Photograph of the actual VSD PCB section.
3. Symbol and physical identification.
4. Pin names and functions.
5. Exact part number and datasheet.
6. Electrical operating conditions and limits.
7. Working principle.
8. Connection to VSD Squadron Ultra.
9. Input/output signal and interface.
10. Programming concepts and compatible API/library.
11. Practical application.
12. Safety precautions and common faults.

## Visible PCB component inventory

| Component / label | What students should understand | Practical use |
|---|---|---|
| VSDSQUADRON ULTRA controller platform | Controller role, RISC-V basics, GPIO, memory, clock and execution | Embedded application |
| D1–D5 LEDs | Polarity, current limiting, GPIO drive | Output patterns |
| SW1–SW5 buttons | Switch contacts, input logic, pull-up/down and debounce | User input/menu |
| Buzzer | Active/passive type, driver circuit and control | Sound alerts |
| Potentiometer RV1 | Resistive track, wiper and voltage divider | Adjustable analog input |
| LDR section | Light-dependent resistance and divider output | Light detection |
| TEMP SENSOR section | Exact sensor type, output and datasheet conversion | Temperature monitoring |
| 16 BIT ADC – I2C | Resolution, input range, reference, I2C address and conversion | Analog measurement |
| VOLTAGE SENSOR section | Input scaling, divider/protection, calibration and safe range | DC voltage measurement |
| CURRENT SENSOR section | Sensor topology, direction, output scaling and calibration | DC current measurement |
| OLED DISPLAY / J7 | Actual protocol, resolution, controller and supply | Readout/dashboard |
| SERVO MOTOR connector | Signal, supply, ground, current and control pulses | Position control |
| J6 / J8 | Connector pinout, signals, power and ground | Expansion/peripherals |
| GPIO headers | Pin functions, alternate functions and voltage tolerance | External circuits |
| BOOT switch | Board-specific boot function and upload procedure | Firmware upload/recovery |
| SW8 | Exact function from schematic | TBD |
| U4 and nearby passives | IC identity and circuit role from BOM/schematic | Power/interface circuitry |

## Student worksheet template

**Component name:**  
**PCB reference:**  
**Exact part number:**  
**Datasheet:**  
**Actual VSD PCB photograph:**  

### A. Identification
- What is this component?
- How can you identify it on the PCB?
- What are its pins/terminals?

### B. Working principle
- What physical/electrical principle does it use?
- What is its input and output?
- What affects its output?

### C. Circuit connection
- Which verified VSD signal/pin is connected?
- Is it digital, analog, I2C, PWM or another interface?
- What supply and ground does it require?
- What are its verified electrical limits?

### D. Programming
- Which library or board API is needed?
- What initialization is required?
- What data is read or written?
- What is the program flow?

### E. Application
- Where is this component used in real products?
- What experiment demonstrates it?
- What can go wrong and how can it be tested?

## Verification note
This inventory is based on visible PCB labels and the supplied render. Exact sensor/IC part numbers, GPIO mappings, connector pinouts, voltage/current ranges, OLED protocol and BOOT behaviour must be verified. Do not turn an unverified guess into a student instruction.