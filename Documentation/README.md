# VSD Thejas Ultra Kit — Documentation

This folder contains the technical and educational documentation for the VSD Thejas Ultra Kit, built around the VSDSquadron Ultra development platform and a custom educational PCB.

## Documentation map

| Document | Purpose |
|---|---|
| [Hardware overview](hardware/README.md) | PCB sections and component inventory |
| [Arduino IDE setup](arduino-ide/README.md) | External board package and upload workflow |
| [Experiments](experiments/README.md) | Practical activity roadmap and experiment format |
| [Pin mapping](hardware/PIN_MAPPING.md) | Verified GPIO and connector mapping |
| [Safety](SAFETY.md) | Electrical and handling precautions |
| [Revision history](REVISION_HISTORY.md) | Documentation and hardware changes |

## Accuracy policy

- A pin number is published only after it is checked against the schematic, board design, or a tested sketch.
- A component's exact part number is published only after it is read from the BOM, schematic, or component marking.
- Unverified details are marked **TBD — verification required**.
- Do not connect external voltages until the relevant input range and protection circuit have been confirmed.

## Suggested contribution workflow

1. Add each experiment in its own folder under `experiments/`.
2. Include a README, tested Arduino sketch, wiring/connection diagram, and expected output.
3. Record the board package version, IDE version, library versions, and test date.
4. Update the pin mapping only with verified information.
