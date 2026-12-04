# Practical Experiments

Experiments are organized from basic GPIO to sensor interfacing, communication, actuation and electrical measurement.

## Activity roadmap

| No. | Activity | Main concept | Hardware |
|---:|---|---|---|
| 01 | LED blink | GPIO output | Onboard LED |
| 02 | Multiple LED control | Digital output | D1–D5 |
| 03 | Push-button input | Digital input | SW1–SW5 |
| 04 | Button-controlled LED | Input/output logic | Buttons and LEDs |
| 05 | Buzzer alert | GPIO / PWM | Buzzer |
| 06 | LED sequence | Timing and loops | LEDs |
| 07 | LDR reading | Analog sensing | LDR section |
| 08 | Automatic night lamp | Threshold control | LDR and LEDs |
| 09 | Potentiometer reading | ADC / analog input | Potentiometer |
| 10 | LED brightness control | PWM | LED and potentiometer |
| 11 | Temperature reading | Sensor interfacing | Temperature sensor |
| 12 | Temperature alert | Threshold and alarm | Temperature sensor and buzzer |
| 13 | OLED hello world | Display interface | OLED connector |
| 14 | Display sensor readings | Data presentation | OLED and sensors |
| 15 | I2C scanner | I2C bus discovery | I2C peripherals |
| 16 | External ADC reading | ADC and I2C | 16-bit ADC |
| 17 | Five-button menu | Input handling | SW1–SW5 and OLED |
| 18 | Servo sweep | Actuator control | Servo connector |
| 19 | Button-controlled servo | Input + actuator | Buttons and servo |
| 20 | Potentiometer servo control | Analog + actuator | Potentiometer and servo |
| 21 | DC voltage measurement | Measurement and calibration | Voltage input |
| 22 | DC current measurement | Measurement and calibration | Current input |
| 23 | Power calculation | Embedded computation | Voltage and current readings |
| 24 | Energy calculation | Time integration | Measured power |
| 25 | DC energy meter dashboard | System integration | ADC, sensors and OLED |

**Important:** The roadmap is a proposed learning sequence, not a claim that all activities have already been tested. Mark each activity as planned, in progress, or tested only after verification on the actual PCB.

## Standard experiment folder

Each experiment should use this structure:

```text
XX_Experiment_Name/
├── README.md
├── main.ino
├── circuit_diagram.png
├── connection_diagram.png
└── expected_output.jpg
```

## Required sections in each experiment README

1. Objective
2. Learning outcomes
3. Required components
4. Hardware connections and verified pin numbers
5. Circuit / connection diagram
6. Working principle
7. Arduino IDE and library requirements
8. Complete source code (or link to `main.ino`)
9. Step-by-step procedure
10. Expected output
11. Troubleshooting
12. Questions and extension challenge
13. Test record: board revision, IDE/package version and test date

## Experiment status labels

- **Planned** — documented idea, not yet implemented.
- **In progress** — code or hardware being developed.
- **Tested** — successfully tested on the specified hardware/software revision.
