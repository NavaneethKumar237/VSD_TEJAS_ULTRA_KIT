# VSD_TEJAS_ULTRA_KIT

## Learn Electronics. Program RISC-V. Build Real Products.

The kit uses a **custom-designed PCB** with built-in LEDs, input/output interfaces, energy measurement circuits, and additional expansion/PDM pins.

It is designed to provide students with a structured learning journey — starting from a simple **LED experiment** and gradually progressing toward a complete **Smart Energy Meter** project.

---

## Project Vision

The main goal of this kit is to make embedded systems and electronics learning more practical and project-oriented.

Instead of directly giving students a complex final project, the kit follows a step-by-step approach where every experiment introduces a new concept.

```text
Basic Electronics
        ↓
LED & GPIO
        ↓
Digital Inputs
        ↓
Sensors
        ↓
ADC
        ↓
Voltage Measurement
        ↓
Current Measurement
        ↓
Power Calculation
        ↓
Energy Calculation
        ↓
SMART ENERGY METER
```

By the end of the learning journey, students understand how individual electronic components, embedded programming, sensors, ADC and real-world measurements can be combined into a complete engineering system.

---

## About the Hardware

The platform is built around the **VSDSquadron Ultra**, a RISC-V based development platform.

A **custom educational PCB** has been designed to work with the VSDSquadron Ultra and provide students with dedicated hardware for learning and experimentation.

The custom PCB reduces the need for repeated breadboard connections and provides an organized platform for performing experiments.

## Custom PCB Features

- On-board LEDs
- Digital input/output interfaces
- Energy measurement section
- Voltage sensing interface
- Current sensing interface
- Additional PDM/expansion pins
- Easily accessible GPIO connections
- Dedicated experiment interfaces
- Connections for the final Energy Meter project

## Learning Objectives

After completing the experiments in this kit, students will gain practical knowledge of:

- Basic and digital electronics
- GPIO programming and embedded programming
- Digital input and output
- Sensor interfacing and analog signals
- ADC
- Voltage and current measurement
- Power and energy calculation
- RISC-V based embedded systems
- Hardware/software integration
- PCB-based product development

## Learning Path

1. **Getting started:** board introduction, software setup, first program and upload.
2. **Basic electronics:** LEDs, buttons, buzzer and GPIO.
3. **GPIO and sensors:** digital/analog sensors and sensor-based control.
4. **ADC and analog measurement:** analog signals, conversion and calibration.
5. **Electrical measurement:** voltage, current, power and energy.
6. **Smart Energy Meter:** integrate measurement, processing and dashboard.

## Experiment List

| No. | Experiment | Main concept |
|---:|---|---|
| 01 | LED Blink | GPIO output |
| 02 | Multiple LED Control | Digital output |
| 03 | Push Button | Digital input |
| 04 | LED + Push Button | Input/output |
| 05 | Buzzer | GPIO control |
| 06 | Sensor Interface | Sensor interfacing |
| 07 | Analog Input | ADC |
| 08 | Voltage Measurement | Voltage sensing |
| 09 | Current Measurement | Current sensing |
| 10 | Power Calculation | Embedded processing |
| 11 | Energy Calculation | Energy measurement |
| 12 | Smart Energy Meter | Complete application |

## Smart Energy Meter Concept

```text
             ELECTRICAL LOAD
                   │
          ┌────────┴────────┐
          │                 │
   Voltage Sensor     Current Sensor
          │                 │
          └────────┬────────┘
                   │
                  ADC
                   │
                   ↓
          VSDSquadron Ultra
                   │
                   ↓
           Data Processing
                   │
                   ↓
          Power Calculation
                   │
                   ↓
          Energy Calculation
                   │
                   ↓
          Energy Dashboard
```

Basic relationships:

```text
Power = Voltage × Current
Energy = Power × Time
```

## Detailed Documentation

The expanded hardware reference, Arduino IDE setup guide, experiment roadmap, pin-mapping worksheet and safety notes are maintained in the **[Documentation folder](Documentation/README.md)**.

Start here:

- [Hardware overview and visible PCB component inventory](Documentation/hardware/README.md)
- [Pin-mapping verification worksheet](Documentation/hardware/PIN_MAPPING.md)
- [Arduino IDE and external board package setup](Documentation/arduino-ide/README.md)
- [Practical experiment roadmap and experiment template](Documentation/experiments/README.md)
- [Safety guidelines](Documentation/SAFETY.md)
- [Revision history](Documentation/REVISION_HISTORY.md)

## PCB Image

The custom PCB is the educational interface between the student and the VSDSquadron Ultra. Add the approved PCB render or photograph to the repository and link it here.

## Educational Methodology

```text
LEARN
  ↓
UNDERSTAND
  ↓
BUILD
  ↓
EXPERIMENT
  ↓
DEBUG
  ↓
INTEGRATE
  ↓
CREATE
```

Students learn individual building blocks and combine them into a complete application.

## Project Status

| Component | Status |
|---|---|
| VSDSquadron Ultra integration | Completed (as recorded in project notes) |
| Custom educational PCB | Completed (as recorded in project notes) |
| LED and GPIO experiments | In development |
| Sensor experiments | In development |
| ADC experiments | Previously marked completed; re-verify against current hardware |
| Voltage/current/energy measurement | Previously marked completed; re-verify against current hardware |
| Smart Energy Meter | Previously marked completed; re-verify against current hardware |

## Important Hardware Documentation Note

The documentation identifies components from the supplied PCB render. Exact MCU GPIO assignments, sensor/ADC part numbers, connector pinouts, voltage/current ranges, board package URL and upload settings are intentionally marked for verification. Consult the approved schematic, BOM and tested board configuration before wiring or publishing code.

Never connect mains voltage to this educational PCB. Use only verified, isolated, current-limited low-voltage DC sources within the documented hardware ratings.
