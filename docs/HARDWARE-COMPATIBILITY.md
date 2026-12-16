# Hardware compatibility

## Tested

| Hardware | Status | Notes |
| --- | --- | --- |
| 2017 Sphero R2-D2 | Tested on one owner's Mac | Bluetooth control for verified sounds and lights. The droid has no microphone. Voice recognition runs on the host device. |

## Not yet verified

| Hardware | Status | Notes |
| --- | --- | --- |
| Sphero BB-8 | Unverified | Separate adapter and safety tests are required. Rolling must remain disabled for desktop use. |
| Other Sphero app-enabled droids | Unverified | Do not assume model, sound, light, sensor, or Bluetooth compatibility. |
| Build Your Own R2-D2 fan-home kit | Not supported | This is a different product with different hardware and control software. |

Used droids may have worn batteries, missing chargers, pairing problems, or different firmware. Confirm the exact model and test battery, charging, Bluetooth pairing, sound, and lights before buying or connecting it to this controller.

## Adding a model

A model is not supported until its adapter has:

1. Verified the exact device identity before sending commands.
2. Listed only the actions that were confirmed on physical hardware.
3. Enforced the project safety policy in code, not only in documentation.
4. Passed hardware-free unit tests and a watched physical test.
5. Documented model and firmware limitations, battery behavior, and recovery steps.
