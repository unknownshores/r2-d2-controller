# Contributing

Thanks for helping give older desktop droids a useful second life.

## Before opening a change

1. Check the open issues and avoid duplicating active work.
2. Describe the exact droid model, operating system, and software version involved.
3. Never include Bluetooth addresses, certificates, private host names, personal paths, event logs with private content, or API keys in an issue or pull request.
4. Keep changes small and explain how they were tested.

## Safety requirements

- Do not add follow behavior.
- Do not add driving, rolling, body spinning, or fall commands.
- Do not let event text or voice transcripts become executable commands.
- New model support needs explicit identity checks and hardware test evidence.
- Preserve bounded timeouts, stale-event expiry, rate limits, and a clear kill switch.
- Do not make the Studio depend on the droid. R2 is an optional peripheral.

## Test expectations

Run the documented unit tests on every change. Hardware tests must be performed with the droid in sight on a clear, stable surface. State clearly when a change was tested with a simulator only.

The project has no selected public software license yet. Until the maintainers add one, do not assume that copying, modifying, or redistributing the code is permitted.
