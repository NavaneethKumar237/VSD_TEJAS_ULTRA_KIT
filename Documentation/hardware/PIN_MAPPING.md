# Pin Mapping — Verification Worksheet

**Status: Not yet verified. Do not use guessed GPIO numbers in sketches.**

Complete this table from the board schematic / PCB design and confirm each signal with a continuity check or test program.

| PCB function | Reference | MCU GPIO / Arduino pin | Interface | Active level / notes | Verified |
|---|---|---|---|---|---|
| LED 1 | D1 | TBD | GPIO | TBD | No |
| LED 2 | D2 | TBD | GPIO | TBD | No |
| LED 3 | D3 | TBD | GPIO | TBD | No |
| LED 4 | D4 | TBD | GPIO | TBD | No |
| LED 5 | D5 | TBD | GPIO | TBD | No |
| Push button 1 | SW1 | TBD | GPIO input | Pull-up/down TBD | No |
| Push button 2 | SW2 | TBD | GPIO input | Pull-up/down TBD | No |
| Push button 3 | SW3 | TBD | GPIO input | Pull-up/down TBD | No |
| Push button 4 | SW4 | TBD | GPIO input | Pull-up/down TBD | No |
| Push button 5 | SW5 | TBD | GPIO input | Pull-up/down TBD | No |
| Buzzer | Buzzer driver | TBD | GPIO / PWM | Driver circuit TBD | No |
| OLED | J7 | TBD | I2C or SPI | Confirm from schematic | No |
| Servo signal | Servo connector | TBD | PWM / timer | Supply separate from signal | No |
| LDR output | LDR section | TBD | ADC | Divider topology TBD | No |
| Temperature output | TEMP SENSOR | TBD | ADC / digital | Exact sensor TBD | No |
| Potentiometer wiper | RV1 | TBD | ADC | Confirm range | No |
| External ADC | 16-bit ADC | TBD | I2C | IC/address TBD | No |
| Voltage measurement | Voltage sensor | TBD | ADC / external ADC | Input range TBD | No |
| Current measurement | Current sensor | TBD | ADC / external ADC | Range TBD | No |

## Verification checklist

- [ ] Identify the exact MCU module and board revision.
- [ ] Obtain the schematic and PCB source files.
- [ ] Confirm every connector pin 1 and ground.
- [ ] Confirm signal voltage levels and MCU absolute maximum ratings.
- [ ] Confirm analog input ranges and any divider/amplifier scaling.
- [ ] Confirm OLED interface and I2C address, if applicable.
- [ ] Confirm ADC IC marking, I2C address and reference/input range.
- [ ] Confirm servo supply voltage/current capacity.
- [ ] Test each signal with a small sketch before publishing its pin number.

Record the source of each mapping (schematic sheet/net label, PCB net, or test) in a future revision of this file.
