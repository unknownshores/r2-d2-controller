# Contributing

Thanks for helping give older desktop droids a useful second life.

## Current project status

This repository is a documentation preview. It does not contain the controller source, an installer, or a public test suite. You cannot install or test the private owner setup from this repository. Please do not try to reproduce that setup from these documents.

Right now, useful contributions are limited to:

- reporting a typo, broken link, unclear instruction, or accessibility problem in these public documents;
- suggesting a feature or alert pattern, with a clear description of what you want the droid to do;
- sharing hardware compatibility information only after identifying the exact model and describing what you personally tested.

Do not submit private Studio logs, screenshots, audio, transcripts, internal service names, account details, Bluetooth addresses, or credentials. Never include a password, API key, pairing code, or private host name. If a report involves a safety incident, stop using the droid, switch it off, and describe the issue without attaching private logs.

## Before opening a change

1. Check the open issues and avoid duplicating active work.
2. State whether your change is documentation-only or relates to hardware you personally tested.
3. For hardware reports, include the exact droid model, operating system, and the test date. If you do not know a detail, say “unknown” rather than guessing.
4. Never include Bluetooth addresses, certificates, private host names, personal paths, event logs with private content, recordings, transcripts, or API keys in an issue or pull request.
5. Keep changes small and explain what changed. For documentation edits, check links and read the rendered Markdown before submitting.

## Safety requirements

- Do not add follow behavior.
- Do not add driving, rolling, body spinning, or fall commands.
- Do not let event text or voice transcripts become executable commands.
- New model support needs explicit identity checks and hardware test evidence.
- Preserve bounded timeouts, stale-event expiry, rate limits, and a clear kill switch.
- Do not make the Studio depend on the droid. R2 is an optional peripheral.

## Test expectations

There is no public controller code or unit-test command in this documentation preview. For a documentation-only change, review the Markdown, check any links you changed, and state that no controller tests were run.

If controller source is published later, its maintainers must add the supported test commands here before asking contributors to run them. Hardware tests must be performed with the droid in sight on a clear, stable surface. State clearly when a change was tested with a simulator only; simulator results do not establish hardware compatibility.

The project has no selected public software license yet. Until the maintainers add one, do not assume that copying, modifying, or redistributing the code is permitted.
