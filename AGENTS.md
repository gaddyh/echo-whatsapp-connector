# AGENTS.md

## Purpose
`echo-whatsapp-connector` is a narrow Baileys transport service for Echo Guard.
It owns WhatsApp linked-device connectivity, Baileys auth state, reconnect lifecycle,
LID/PN identity mappings, and normalization of WhatsApp events.

It does **not** own Guard analysis, alert policy, user/family domain logic, or product UX.

## Architectural contract
The public behavior of this repo must remain semantically compatible with Echo's existing provider-neutral ports:
- `WhatsAppProvisioner`
- `WhatsAppMessaging`
- `WhatsAppEventAdapter` / canonical provider events

Do not leak Baileys types (`WAMessage`, `WASocket`, LID internals, protobuf types) across the HTTP/event boundary.

## Provider neutrality
Echo Guard should be able to replace this service with Green API, Meta Cloud API, or another provider without changing Guard domain logic.

## Connection identity
Use connector `connection_id` as the opaque provider connection id exposed to Echo.
Inside the connector, prefer WhatsApp LID as canonical participant identity when available;
phone JID/number are optional metadata.

## Persistence
Production auth state must use PostgreSQL. Do not use `useMultiFileAuthState` in production.
Persist both credentials and all Signal key categories. Encrypt auth payloads before DB storage.

## Session safety
Exactly one live Baileys socket may own a connection at a time.
Never clear auth state on transient disconnects, version incompatibility, 408/428/515, or process restart.
Only mark `PAIRING_REQUIRED` / clear auth after an explicit logged-out/device-removed condition, an operator-requested unpair/delete, or a never-paired connection exhausting its pairing QR refs (`qr_expired`: auth is preserved, no reconnect is scheduled, and the pairing endpoints revive it on demand).

## Restart behavior
Stagger session startups after worker restart to avoid reconnect storms.

## Scope discipline
Do not add generic bot-platform features, marketing automation, Kubernetes, proxy rotation, or Guard analyzer logic to this repo.

## Ops log monitor
The connector includes a strictly isolated ops log monitor: a bounded in-memory
ring of its own structured logs, deterministic counters, and an hourly
LLM-written digest that is logged and optionally POSTed to the ops-alert
endpoint. It must never block or crash the transport path, its failures only
log and retry on the next interval, and only redacted data (no phone numbers,
no full connection ids, no message content) may leave the process toward the
LLM or the alert endpoint.

## Mandatory root-cause investigation before suppression (EDD)

**Never suppress unexplained data.** Before filtering, ignoring, dropping,
or classifying an unexpected input as contentless, investigate its
original payload and trace it across the entire processing pipeline.
Suppression must be evidence-based, never a workaround for an unsupported
format or an unexplained processing failure.

- Verify what the upstream provider actually emitted (event type,
  envelope, content fields, and relevant metadata), then compare each
  normalization, pseudonymization, persistence, enrichment, and analysis
  boundary. Distinguish genuinely content-free protocol traffic from
  content that was lost, unsupported, or not yet retrieved.
- Investigate representative examples and quantify affected and
  unaffected cases. Do not treat an `OTHER` type, null/empty text, a
  missing field, or a downstream error as proof that there is no relevant
  content. Check edits, replies, structured messages, media, and
  provider-specific formats wherever applicable, including other
  providers and chat types that share the mechanism.
- Document the root cause, evidence, scope, expected treatment, and any
  unresolved cases. If a format is unknown or a stage failed, distinguish
  that explicitly from a verified contentless event or successful
  no-alert outcome. Preserve existing durable retry/diagnostic paths;
  do not silently discard potentially relevant information.
- Fix information loss in the responsible layer and add regression
  coverage (and EDD evaluations when AI behavior is affected). Verify
  both that legitimate content reaches the consumer and that confirmed
  irrelevant protocol traffic does not produce duplicate analyses or
  spurious alerts. A decrease in error counts alone is not evidence of
  correctness.
- Investigate production read-only by default, using redacted metadata,
  authorized evidence, and synthetic fixtures. Never commit raw child
  messages, secrets, or personal data, or change production filtering,
  retention, replay, or deployment behavior without the required
  authorization. Existing evidence-backed suppression policies remain
  valid; re-open them if new evidence contradicts their assumptions.
