# Alerts and event behavior

R2 is an optional alert endpoint. It should make important events easier to notice without becoming a source of missed work, repeated noise, or unsafe motion.

## Current alert behavior

| Event | Current behavior |
| --- | --- |
| A person needs to respond | Persistent “Meatbag” alert from explicit Architect or Studio intervention requests. R2 repeats it every minute for 10 minutes, then every 5 minutes until acknowledged or resolved. A Mac notification is used when R2 is unavailable. |
| The owner says “R2, I got it” | Acknowledges and silences alerts that have been presented. Acknowledgement does not mean the underlying task is resolved. |
| Work completed | A brief success response, subject to delivery limits and cooldowns. |
| Work failed or blocked | A separate, higher-priority Studio cue with a distinct sound or light pattern. It is not the repeating Meatbag alarm and is not displaced by routine chatter. |
| Infrastructure failure or recovery | Some verified dispatch-ledger task events produce separate Studio cues. |
| New subscriber | A success cue is defined for a typed `subscriber.new` event, but no subscriber platform feed is connected and the current live ledger adapter does not forward this event. |
| Service goes offline | Failure and recovery cues are defined for typed `service.offline` and `service.online` events, but no service monitor is connected and the current live ledger adapter does not forward them. |
| Critical incident | A higher-priority failure cue is defined for typed `incident.critical` events, but no source currently feeds it through the live ledger adapter. |
| Follow request | Not supported and must never be added. |
| R2 is switched off, charging, or out of range | Events expire instead of accumulating for later playback. Other Studio work continues. |

These event names are an input contract, not proof that a source feed is connected. In the current private installation, the repeating Meatbag alarm is connected to explicit human-intervention requests. Subscriber, service-offline, and critical-incident event sources are not connected. The Studio wiring is private and is not a turnkey integration for other users.

## Delivery rules

- Events are bounded, prioritized, deduplicated, and expired when stale.
- Important failures take priority over routine cues. Human-required alerts use a separate persistent alarm path.
- Routine life-cycle chatter is rate-limited.
- Bluetooth errors are contained; they do not block the event source.
- A physical delivery is reported as successful only after the controller receives a valid result. The alarm pattern was physically demonstrated; the real-world event sources listed above have not all been exercised end to end.
- The manual mute suppresses audible events and prevents muted sounds from replaying later.

## Future event integrations

Public integrations should use explicit adapters with a small allowlisted event schema. Each adapter should document its source, fields, privacy impact, retry and expiration behavior, and test procedure. Avoid broad log scraping or commands that can execute arbitrary text.
