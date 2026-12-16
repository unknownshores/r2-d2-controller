# Alerts and event behavior

R2 is an optional alert endpoint. It should make important events easier to notice without becoming a source of missed work, repeated noise, or unsafe motion.

## Current alert behavior

| Event | Current behavior |
| --- | --- |
| A person needs to respond | Persistent alert. R2 repeats the alert every minute for 10 minutes, then every 5 minutes until acknowledged or resolved. A Mac notification is used when R2 is unavailable. |
| The owner says “R2, I got it” | Acknowledges and silences alerts that have been presented. Acknowledgement does not mean the underlying task is resolved. |
| Work completed | A brief success response, subject to delivery limits and cooldowns. |
| Work failed or blocked | Higher-priority alert with a distinct sound or light pattern. It is not displaced by routine chatter. |
| Infrastructure failure or recovery | Read-only status events can produce distinct responses when the corresponding event producer is configured. |
| New subscriber | The typed `subscriber.new` event is accepted and gets the existing success response. No Patreon, YouTube, Substack, or other platform feed is connected. |
| Service goes offline | The typed `service.offline` event gets the higher-priority failure response. A matching `service.online` recovery event gets the success response. No universal service monitor is included. |
| Critical incident | The typed `incident.critical` event gets the higher-priority failure response. |
| Follow request | Not supported and must never be added. |
| R2 is switched off, charging, or out of range | Events expire instead of accumulating for later playback. Other Studio work continues. |

These event names are an input contract, not proof that a source feed is connected. The exact integrations depend on which event producers are installed. The current Studio wiring is private and must not be presented as a turnkey integration for other users.

## Delivery rules

- Events are bounded, prioritized, deduplicated, and expired when stale.
- Important failures and human-required alerts take priority over routine events.
- Routine life-cycle chatter is rate-limited.
- Bluetooth errors are contained; they do not block the event source.
- A physical delivery is reported as successful only after the controller receives a valid result.
- The manual mute suppresses audible events and prevents muted sounds from replaying later.

## Future event integrations

Public integrations should use explicit adapters with a small allowlisted event schema. Each adapter should document its source, fields, privacy impact, retry and expiration behavior, and test procedure. Avoid broad log scraping or commands that can execute arbitrary text.
