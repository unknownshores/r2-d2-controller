# R2-D2 Desktop Companion

Give a retired Sphero R2-D2 a useful second life as a small desktop companion. This project is an independent controller for safe, sound-and-light responses, spoken commands, and optional alerts from work tools.

It is being prepared by Unknown Shores Studios for a free, community release. This documentation draft does not include the working controller source or an installation package. The working controller is installed on one owner's Mac, so these pages describe the project accurately without pretending that a public installation package is ready.

## What it is intended to do

- Play distinct R2 sounds and light patterns for attention, reminders, and important events.
- Accept a small set of spoken commands through the computer or phone microphone.
- Keep the droid optional: if it is off, charging, or out of Bluetooth range, the rest of the computer and its work tools keep running.
- Let owners connect event sources through explicit, limited adapters.
- Give old Sphero droids a practical second life using community-maintained software.

## What it does today

The working installation controls one 2017 Sphero R2-D2 over Bluetooth. It has been tested on one Mac with that physical droid. The current controller includes sound and light alerts, a host-side voice listener, bounded event delivery, a manual mute, and persistent human-attention alerts.

This is an experimental project, not a ready-to-install public release. The repository does not yet contain the controller source, a clean installer, or a tested multi-droid setup. Studio-specific event connections are not a general integration for other users.

## Safety comes first

The desktop profile is stationary. It does not drive, roll, spin the body, or issue a fall command. Sound and light are the default alert channels. Any future movement feature must be separately guarded, documented, and tested on a clear surface before release.

Keep the droid away from desk edges, drinks, pets, and anything it could knock over. See [Safety](docs/SAFETY.md).

## Hardware and microphone

The tested device is the 2017 Sphero R2-D2. It does not have a built-in microphone. The computer or phone listens and sends a limited, typed command to the droid over Bluetooth or the local network. A microphone is optional if you only want sound and light alerts.

Other Sphero droids may be inexpensive used, but compatibility is not assumed. See [Hardware compatibility](docs/HARDWARE-COMPATIBILITY.md).

## Project status

**Status: private development; public release preparation.** We are documenting the existing behavior first. Public installation instructions will be added only after the source is copied into this repository, private Studio settings are removed, and a clean install is tested from the documented steps.

## Documentation

- [Alerts and event behavior](docs/ALERTS.md)
- [Safety policy](docs/SAFETY.md)
- [Voice and privacy](docs/VOICE-AND-PRIVACY.md)
- [Hardware compatibility](docs/HARDWARE-COMPATIBILITY.md)
- [Contributing](CONTRIBUTING.md)
- [Maintainer release checklist](MAINTAINER-RELEASE-CHECKLIST.md)

## Name and affiliation

This is an independent community project. Sphero and R2-D2 are referenced only to identify compatible hardware. This project is not made by, endorsed by, or affiliated with Sphero, Lucasfilm, or Disney. Follow the license terms for any third-party libraries and do not redistribute proprietary sounds, firmware, or vendor applications.
