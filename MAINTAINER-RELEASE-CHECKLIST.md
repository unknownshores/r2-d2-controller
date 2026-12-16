# Maintainer release checklist

Public release roadmap. This repository is a documentation preview until the remaining source, license, installation, and safety checks are complete.

## Repository and legal

- [ ] Confirm repository owner and set visibility to public when the source is ready.
- [ ] Select and add a software license. Public visibility alone does not grant reuse rights.
- [ ] Add third-party dependency notices and verify each dependency's license.
- [ ] Check that no vendor app, firmware, proprietary sound files, private certificates, credentials, or Studio-only records are included.
- [ ] Add a clear independent-project trademark and affiliation notice.

## Source and install

- [ ] Move the reviewed source from the M1 runtime into the repository; exclude databases, logs, status, caches, backups, TLS private keys, local paths, and launchd state.
- [ ] Separate generic controller code from Unknown Shores Studio event producers.
- [ ] Add a clean macOS setup path and a complete uninstall path.
- [ ] Document Bluetooth and microphone permissions, listener start/stop, mute, emergency stop, and troubleshooting.
- [ ] Test installation from a fresh account on a clean supported Mac.
- [ ] Publish exact version, supported OS/Python versions, checksums, and known limitations.

## Safety and quality

- [ ] Confirm no driving, rolling, body spinning, or fall calls are reachable in the default profile.
- [ ] Verify the sound cap, mute latch, droid identity check, timeouts, and kill switch in tests.
- [ ] Confirm voice/audio behavior and local-network behavior from the exact release source.
- [ ] Run all hardware-free tests and a watched physical test on the supported R2-D2 model.
- [ ] Add issue templates for bug reports and hardware compatibility reports.
- [ ] Add CI that runs without Bluetooth, microphones, secrets, or personal files.

## Product scope

- [ ] Decide whether initial release supports only the tested 2017 Sphero R2-D2 or includes additional adapters.
- [ ] Keep subscriber alerts marked unavailable until an event source is implemented and tested.
- [ ] Keep follow behavior out of scope permanently.
- [ ] Consider BB-8 and other inexpensive used droids only after separate adapter and safety validation.
