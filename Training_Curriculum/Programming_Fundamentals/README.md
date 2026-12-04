# Programming Fundamentals — VSD Squadron Ultra

The kit is programmed in Arduino IDE using the externally installed board support package for **VSD Squadron Ultra**. Arduino IDE is the software environment; the target hardware is VSD Squadron Ultra, not a generic Arduino development board.

## Before writing code
Students should answer:
- Which physical component are we controlling or reading?
- What is its working principle?
- Which verified VSD board pin or bus is connected?
- What signal type is used?
- What supply and electrical limits apply?
- What should the program do with the signal?

## 1. Embedded program structure

A typical Arduino-framework sketch has two main functions:

```cpp
void setup() {
    // Runs once after startup.
    // Initialize hardware and configure pins.
}

void loop() {
    // Runs repeatedly.
    // Read inputs, process logic and update outputs.
}
```

Explain that the board core/framework provides startup and calls these functions. Students must identify the actual VSD board configuration before compiling and uploading.

## 2. C/C++ concepts
| Concept | Meaning | Kit application |
|---|---|---|
| Variables | Store changing data | Sensor reading, button state |
| Constants | Store fixed values | Verified pin assignment, threshold |
| Data types | Define kind/range of data | ADC count, floating measurement |
| Operators | Calculations/comparisons | Threshold and power |
| if / else | Choose actions | Light threshold or alarm |
| Loops | Repeat instructions | LED sequence, sampling |
| Functions | Reusable logic | Read sensor, update display |
| Arrays | Store related values | Multiple LED states/readings |
| Debug output | Inspect program values | Troubleshooting |

## 3. GPIO
- GPIO can be configured as input or output, subject to VSD pin capabilities.
- Digital signals are interpreted as logic states.
- Confirm actual pin mapping and input circuitry before using a pin.
- Do not assume every GPIO supports PWM, ADC or every alternate function.

Typical Arduino-framework functions include `pinMode()`, `digitalWrite()` and `digitalRead()`; verify support and pin naming in the installed VSD Squadron Ultra board core.

## 4. Analog input and ADC
Teach ADC resolution, reference voltage, allowed input range, relationship between input voltage and raw reading, sensor-specific scaling and calibration, and the difference between raw counts and engineering units.

Use the exact ADC fitted on the VSD PCB and its datasheet. Do not assume an ADC library or conversion formula before confirming the part number.

## 5. PWM and actuator control
PWM changes the duty cycle of a digital waveform. It may be used for LED brightness or supported actuator control. Identify which VSD GPIO pins support the required timer/PWM function. A servo needs an appropriate signal and supply; never power a motor directly from a GPIO.

## 6. I2C
Teach SDA, SCL, controller/master and peripheral roles, addresses, pull-up resistors, bus voltage and register reads/writes where applicable. Confirm the actual OLED and ADC interface, addresses, voltage levels and library compatibility from the hardware design.

## 7. Program explanation method
1. Draw a flowchart before coding.
2. Identify inputs, processing and outputs.
3. Explain initialization.
4. Explain variables and functions.
5. Predict output before uploading.
6. Test and record actual output.
7. Modify one parameter and explain the change.

## 8. Debugging
1. Check selected board is VSD Squadron Ultra.
2. Check board package and IDE version.
3. Check USB cable, port and upload procedure.
4. Check pin mapping against VSD schematic.
5. Check connector orientation, power and ground.
6. Check library compatibility.
7. Test one hardware block at a time.
8. Record the exact compile/upload/runtime error.

Code examples must use verified VSD Squadron Ultra pin assignments and compatible APIs. Never copy a pin number from an unrelated Arduino board example.