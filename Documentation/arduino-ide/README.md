# Arduino IDE Setup

The kit is programmed using Arduino IDE with the VSDSquadron Ultra board support package added externally.

## 1. Install Arduino IDE

Download Arduino IDE from the official website:

https://www.arduino.cc/en/software/

Record the tested IDE version here before publishing a release.

## 2. Install the external board package

The exact installation method and package source must match the board package used by the kit developer.

**Package source URL: TBD — add the official/recommended board package URL.**

If installed through Boards Manager:
1. Open Arduino IDE Preferences / Settings.
2. Add the board package URL to Additional Boards Manager URLs.
3. Open Boards Manager.
4. Search for the board package name.
5. Install the documented version.

If installed from a ZIP or Git repository, document the exact official source and version instead. Do not mix installation methods unless the package maintainer supports them.

## 3. Select board and upload options

The exact board menu entry and upload options must be copied from the working development setup.

| Setting | Value |
|---|---|
| Board package | TBD |
| Package version | TBD |
| Board menu entry | TBD |
| Upload method | TBD |
| Port | Select the detected board port |
| Programmer / boot mode | TBD; follow board package instructions |

## 4. First upload

Start with a minimal sketch only after the correct board and pin mapping are confirmed. Use the verified onboard LED pin from the hardware pin map.

## 5. Record a reproducible setup

For every tested example, record:
- Arduino IDE version
- Board package name and version
- Selected board entry
- Required libraries and versions
- Operating system
- Upload method and any required boot-button sequence

## Troubleshooting

| Symptom | Checks |
|---|---|
| Board not listed | Confirm package URL, installation and IDE restart |
| Port not visible | Check USB data cable, driver and operating-system port list |
| Compile error | Confirm board package version and library dependencies |
| Upload timeout | Confirm port, upload method and documented boot procedure |
| Sketch uploads but hardware does not respond | Verify pin mapping, wiring, polarity and power |

Do not publish a guessed board package URL, boot sequence or pin number. Add the exact details from the known-working setup.
