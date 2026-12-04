# Hardware Overview

## Platform

The kit combines the VSDSquadron Ultra development platform with a custom educational PCB. The PCB provides onboard learning interfaces so students can perform experiments without repeatedly assembling basic circuits on a breadboard.

## Components and interfaces visible in the PCB render

| Ref / Label | Component or interface | Learning use | Verification needed |
|---|---|---|---|
| D1–D5 | Five onboard LEDs | GPIO output, patterns, status indication | GPIO mapping and LED polarity |
| Buzzer | Onboard buzzer | Audio alerts and tone/control experiments | Active/passive type, drive circuit, GPIO |
| SW1–SW5 | Five push buttons | Digital input, counters, menu navigation | GPIO mapping and pull-up/pull-down arrangement |
| BOOT | Boot switch | Boot/programming mode | Exact boot procedure |
| OLED DISPLAY / J7 | OLED connector | Text and sensor display | I2C/SPI interface, voltage, pin order |
| SERVO MOTOR | Servo connector | Position control and automation | Signal pin, supply rail, current capacity |
| LDR SENSOR | Light-dependent resistor section | Light sensing and automatic lighting | Divider values and ADC channel |
| TEMP SENSOR | Temperature sensor section | Temperature measurement and threshold alert | Exact sensor part number and output type |
| POTENTIOMETER | Adjustable potentiometer | Analog input and variable control | Wiper connection and ADC channel |
| 16 BIT ADC – I2C | External ADC section | Analog measurement and I2C communication | ADC IC part number, address, input range |
| VOLTAGE SENSOR | Voltage measurement input | DC voltage measurement | Maximum input, scaling, protection, connector polarity |
| CURRENT SENSOR | Current measurement input | Current measurement | Sensor IC/topology, range, direction and calibration |
| J6 | Auxiliary header | Expansion / interfacing | Pinout and electrical levels |
| J8 | Multi-pin expansion connector | External peripherals | Complete pinout and voltage levels |
| GPIO header rows | Expansion headers | External digital/analog interfacing | Pin mapping and voltage tolerance |
| SW8 | Board switch (label visible) | Board control/configuration | Function to be confirmed |
| U4 | Power-related IC area (visual identification only) | Power-management study | Exact part number and circuit role |
| C4–C7 and other capacitors | Passive components | Decoupling/filtering | Values from schematic/BOM |

> The table is based on visible PCB silkscreen and the supplied render. It is not a substitute for the schematic or BOM. In particular, the exact ADC, temperature sensor, buzzer type, regulator, connector pinouts and electrical limits must be verified before code or wiring instructions are published.

## Recommended hardware files to add

- PCB top-view image
- Schematic PDF
- BOM with manufacturer part numbers
- Connector pinout drawing
- Power tree / supply limits
- Verified GPIO mapping
- Datasheets for populated ICs and sensors

## PCB image

Add the approved board image to `assets/` and link it here once it is committed.
