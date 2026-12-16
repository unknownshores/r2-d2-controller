# Voice and privacy

The tested 2017 Sphero R2-D2 has a speaker but no built-in microphone. Voice input comes from a computer or phone microphone. The droid receives a small, typed intent such as `greet` or `mute`; it does not understand speech by itself.

## Supported spoken commands in the current setup

Address R2 by name. Examples include:

- “Hello R2” or “Hey Artoo” to greet.
- “R2?” or “Artoo!” to get his attention.
- “Good boy, R2” or “Thank you, R2” to praise him.
- “Goodnight, R2” to request the quiet response.
- “R2, be quiet” to latch the mute.
- “R2, sound on” or “Unmute R2” to clear the mute.
- “R2, I got it” to acknowledge a presented human-attention alert.

The listener intentionally ignores unrelated conversation and negated commands. Recognition confidence, debounce, and rate limits reduce accidental activations.

## Data handling

- The phone listener uses on-device speech recognition. It deletes temporary audio chunks after processing and sends only a typed intent to the Mac over an authenticated local connection.
- The Mac listener processes speech on the host. The current design does not retain audio or transcripts.
- The alert controller stores event and acknowledgement state locally so it can avoid losing or repeating alerts after a restart.
- Network access is limited to the configured local connection between the phone and Mac. Voice control is optional.

These statements describe the tested owner setup. Before a public release, maintainers must recheck the actual source, permissions, logs, and network behavior of the exact published revision.

## Microphone controls

Voice listening is a separate service from the Bluetooth controller. Users must be able to stop listening, revoke microphone permission, and mute R2 without disabling the rest of their computer. A future installer must make these controls visible and explain how to confirm the listener is stopped.
