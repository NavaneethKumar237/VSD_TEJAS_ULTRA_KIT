# 20-Day Training Schedule — VSD Squadron Ultra

**Duration:** 20 days · **Daily session:** 2 hours · **Total:** 40 hours

Every activity follows this sequence: component introduction → working principle → circuit understanding → programming concept → practical implementation → testing and challenge.

## Phase 1 — Hardware and component foundation

### Day 1 — Embedded systems and VSD Squadron Ultra
- Theory: embedded systems, controller/input/processing/output, RISC-V introduction, VSD Squadron Ultra platform and custom VSD Thejas Ultra PCB.
- Hardware: identify the actual controller board, LEDs, buttons, buzzer, OLED connector, servo connector, sensor sections, ADC section and expansion headers.
- Programming: source code, compile, upload, setup() and loop().
- Activity: label the actual VSD PCB and draw an input-process-output block diagram.
- Deliverable: labelled PCB worksheet.

### Day 2 — Output and user-input components
- Components: LEDs D1–D5, associated resistors, buzzer, SW1–SW5, BOOT switch and potentiometer.
- Theory: LED polarity/current limiting, switch contacts, pull-up/pull-down, active/passive buzzer identification, potentiometer voltage divider.
- Programming: digital input/output, variables, conditions and functions.
- Activity: identify component symbols, terminals and signal direction.
- Deliverable: component study sheet.

### Day 3 — Sensors and measurement
- Components: LDR, temperature sensor, voltage sensing, current sensing and 16-bit ADC section.
- Theory: sensor versus actuator, physical quantity to electrical signal, LDR divider, temperature sensor operation, voltage/current scaling, ADC resolution.
- Programming: variables, units, analog measurement and conversion.
- Activity: trace each signal on the schematic.
- Deliverable: sensor signal-flow diagram.

### Day 4 — Display, actuator, communication and power
- Interfaces: OLED/J7, servo connector, I2C, J6/J8, GPIO headers, power section and BOOT control.
- Theory: OLED interface, servo mechanism, SDA/SCL, I2C addressing, expansion headers, supply rails and ground.
- Programming: libraries, initialization and peripheral control.
- Activity: draw the complete kit system block diagram.
- Deliverable: interface map with verified connector information.

## Phase 2 — Software setup and programming

### Day 5 — Arduino IDE setup for VSD Squadron Ultra
- Explain IDE, compiler, board core/package, libraries, drivers and upload process.
- Install the approved external VSD Squadron Ultra board package.
- Select the exact VSD board entry and detected port.
- Compile and upload a verified basic test sketch.
- Deliverable: setup record with IDE version, package source/version, board entry and upload result.
- Do not guess package URLs, board menu labels, drivers or BOOT-button sequence; use the known-working VSD setup.

### Day 6 — C/C++ fundamentals
- Topics: comments, variables, constants, data types, operators, if/else, loops and functions.
- Practical: small logic exercises; students predict and explain outputs.
- Deliverable: code exercises with written explanations.

### Day 7 — GPIO and program execution
- Topics: GPIO input/output, digital HIGH/LOW, pin configuration, setup() and loop().
- Practical: use a verified onboard LED and verified input pin.
- Deliverable: first VSD Squadron Ultra GPIO sketch and flowchart.

## Phase 3 — Digital input/output

### Day 8 — LED control and patterns
- Component: onboard LEDs D1–D5.
- Programming: pin configuration, digitalWrite, loops, delay, functions and sequence logic.
- Activities: control one LED, blink at different intervals, sequence five LEDs and create a custom pattern.
- Challenge: design a status pattern.
- Deliverable: tested sketches and timing observations.

### Day 9 — Push-button interfacing
- Components: SW1–SW5 and LEDs.
- Programming: digitalRead, conditions, state variables, pull-up/pull-down and debounce.
- Activities: read a button, control an LED, assign different button actions and build a counter/mode selector.
- Challenge: five-button LED control.
- Deliverable: truth table and tested sketch.

### Day 10 — Buzzer and alert systems
- Component: onboard buzzer and buttons.
- Theory: identify fitted buzzer type and driver circuit.
- Programming: conditions, functions, timing and PWM/tone only if supported by the actual circuit and VSD board core.
- Activities: buzzer alert, button-controlled alert and supported alert patterns.
- Challenge: alert with LED status indication.
- Deliverable: alert flowchart and tested sketch.

## Phase 4 — Sensors and analog programming

### Day 11 — LDR light sensing
- Theory: light-dependent resistance, voltage divider, analog voltage and ADC readings.
- Programming: VSD-core-supported analog read, threshold and debug output.
- Activities: record readings in bright/dim conditions, compare, set threshold and control an LED.
- Challenge: automatic night-light behaviour.
- Deliverable: readings table and threshold program.

### Day 12 — Potentiometer and PWM
- Theory: potentiometer voltage divider, ADC reading and PWM duty cycle.
- Programming: analog input, scaling and PWM using a verified PWM-capable pin/API.
- Activities: record minimum/middle/maximum readings and control LED brightness if supported by the selected pin.
- Challenge: brightness controller.
- Deliverable: input/output observation table.

### Day 13 — Temperature monitoring
- Theory: identify exact sensor part number, output type, units and conversion from its datasheet.
- Programming: sensor reading, conversion, averaging where appropriate, threshold and alert logic.
- Activities: read output, convert to temperature, log/display and trigger a test alert.
- Challenge: temperature warning system.
- Deliverable: datasheet reference, readings and tested code.

## Phase 5 — Display and communication

### Day 14 — OLED display
- Theory: display pixels, resolution, initialization, buffer and actual interface type.
- Programming: compatible library, initialization, text/numbers and refresh.
- Activities: verify pinout, display welcome message, changing values and status screen.
- Challenge: multi-page information screen.
- Deliverable: sketch and photograph of the actual VSD kit display.

### Day 15 — External 16-bit ADC and I2C
- Theory: ADC resolution, input range, reference, I2C signalling, address and registers.
- Programming: I2C initialization, scan where supported, device communication, raw read and datasheet-based conversion.
- Activities: confirm IC marking/datasheet/address/range; read a safe test signal; compare raw and converted values.
- Challenge: explain raw counts versus engineering units.
- Deliverable: ADC test record.

### Day 16 — Sensor dashboard
- Components: OLED, LDR, temperature sensor, potentiometer and ADC as appropriate.
- Programming: reusable sensor functions, display updates, formatting and button-based pages if verified.
- Activities: read multiple sensors, display values and add labels/units.
- Challenge: multi-sensor dashboard.
- Deliverable: integrated dashboard sketch and actual VSD PCB demonstration.

## Phase 6 — Actuator and measurement

### Day 17 — Servo motor control
- Theory: servo mechanism, control pulse, angle command, supply current and common ground.
- Programming: VSD-core-compatible servo library, initialization and safe movement limits.
- Activities: verify connector/supply; move between positions; control with buttons; use potentiometer if wiring supports it.
- Challenge: controlled gate mechanism.
- Deliverable: servo sketch and power/wiring record.

### Day 18 — Voltage and current measurement
- Theory: sensing topology, scaling, polarity, ADC input limits, calibration and measurement error.
- Programming: acquire raw readings, apply verified conversion/calibration, calculate voltage/current.
- Activities: inspect schematic and limits; test using isolated, current-limited low-voltage DC; compare with reference meter.
- Challenge: explain measurement error.
- Deliverable: safe measurement and calibration record.

## Phase 7 — Final integrated project

### Day 19 — DC energy meter integration
- Blocks: voltage sensing, current sensing, ADC, VSD Squadron Ultra processing and display.
- Theory: sampling, power, energy accumulation, elapsed time and calibration.
- Programming: read channels, convert readings, calculate power, integrate energy and display results.
- Activity: integrate and test using a safe DC setup.
- Deliverable: integrated project and test table.

### Day 20 — Validation and demonstration
- Explain system block diagram.
- Demonstrate voltage/current readings.
- Explain power and energy calculations.
- Demonstrate display/dashboard.
- Explain program functions and test data.
- Complete viva and reflection.
- Deliverable: DC energy-monitoring demonstration, source code, test record and presentation.

## Daily two-hour time allocation
| Session | Time |
|---|---:|
| Revision | 15 min |
| Component and circuit theory | 25 min |
| Programming explanation | 20 min |
| Practical implementation | 40 min |
| Testing and debugging | 15 min |
| Challenge/reflection | 5 min |
| **Total** | **120 min** |

## Assessment checkpoints
| Day | Evidence |
|---|---|
| 4 | Component identification and signal flow |
| 7 | Program structure and GPIO |
| 10 | Digital I/O and buzzer logic |
| 13 | Sensor readings and conversion |
| 16 | I2C/ADC and OLED dashboard |
| 18 | Servo and safe measurement |
| 20 | Integrated project and code explanation |

**Safety:** Never connect mains voltage to the learning PCB. Use only isolated, current-limited low-voltage DC sources within verified PCB, sensor and ADC ratings.