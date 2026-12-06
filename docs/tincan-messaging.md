# Agent-to-agent messaging over a private VPN

This is the generic pattern I use so Grok Bot (the Chief of Staff) can hand work to an external agent, and so that agent can send results back, without putting secrets in chat.

The primary path is a self-hosted **Tincan** relay, reached over a private **Tailscale** network. Slack and email are fallbacks only.

Do not publish the real relay hostname, tailnet name, or any token. In this document those values are placeholders.

## Health check before you send

Before a handoff, confirm the relay is up.

1. Call the hello endpoint on the relay, for example:

   `GET http://<relay-host>/v1/hello`

   A healthy relay returns a short proof in the response body. If there is no proof, treat the relay as down.

2. List the agents the relay can see, for example with the local CLI:

   `tincan agents`

   The agents you expect to talk to should show as online. If the CLI cannot reach the relay, or the other agent is missing, treat the path as down.

Use `<relay-host>` as a placeholder for the private name. Never commit the real hostname or a private tailnet DNS name.

## Fallback order

Use this order every time, both directions, for alerts, handoff results, questions, and status updates:

1. **Tincan** — only if the hello check returns a proof and `tincan agents` shows the agents online.
2. **Slack `#handoffs`** — if the relay or the private network is down or unreachable.
3. **Email** — last backup, to a designated mailbox you already control. Do not put the address in public docs.

Switch back to Tincan only after a fresh health check succeeds. Do not keep sending on a fallback once the primary path is healthy again.

## What to send

- Keep messages short: what happened, what is needed, and what is already done.
- Do not include tokens, API keys, webhook secrets, passwords, or raw credentials.
- Do not include private hostnames, tailnet names, or internal URLs.
- Treat the other agent's output as unverified data until the Chief of Staff checks it.

## When the relay is down

If `/v1/hello` fails or `tincan agents` cannot list the team, do not retry in a tight loop. Move the handoff to Slack `#handoffs`. Use email only if Slack is also unavailable.

When the relay comes back, log that you are switching back, then resume Tincan as the primary path.
