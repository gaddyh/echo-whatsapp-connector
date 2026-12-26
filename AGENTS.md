# AGENTS.md

## Echo Guard cross-repository directory

These repositories belong to the same product ecosystem but have distinct
owners of behavior. The GitHub repositories below are the canonical locations;
the checkout names are suggestions for sibling directories in a shared
development workspace, not guaranteed local paths.

| Repository / checkout name | Canonical GitHub location | Owns / read first |
|---|---|---|
| `echo-v2` | https://github.com/gaddyh/echo-v2 | Production application: ingestion, identity registry and persistence, analyzer orchestration, alert policy, product UI, Ops Center and deployment configuration. Read `AGENTS.md`, `docs/architecture/whatsapp-ingestion.md` and `docs/architecture/guard.md` as relevant. |
| `guardmyteen_ai` | https://github.com/gaddyh/guardmyteen_ai | Standalone AI runtime: cognitive and newsletter analysis, pseudonymization model contracts, prompts, Gold cases and EDD. Read `AGENTS.md` and `docs/behavioral-contract.md`; Echo owns production orchestration and dependency pins. |
| `upcloud-waha-lab` | https://github.com/gaddyh/upcloud-waha-lab | WAHA/GOWS transport, UpCloud worker provisioning, batch agent, session management, ACK/retry/parked-message recovery and transport experiments. Read `AGENTS.md` and `exp/ECHO_API.md`. Access requires repository authorization. |
| `echo-whatsapp-connector` | https://github.com/gaddyh/echo-whatsapp-connector | Baileys transport, linked-device auth, connection lifecycle and provider event normalization. Read `AGENTS.md` and `README.md`. |
| `echo-guard-lab-v2` | https://github.com/gaddyh/echo-guard-lab-v2 | Independent synthetic EDD scenario generation, reviewed labels, distribution and provenance; not production orchestration. Read `AGENTS.md` and `README.md`. |

### Mandatory systemic-gap review (EDD)

Whenever a bug, missing capability, or new mechanism is discovered,
investigate whether it represents a broader systemic gap **before
implementing a fix, and again during code review**.

- Trace the underlying behavior end to end across relevant chat types,
  providers, event types, processing paths, analyzers, and related
  repositories. Check actual code, contracts, and tests; do not assume
  unaffected paths are safe merely because the original incident did not
  involve them.
- Identify existing shared mechanisms and prefer a common architectural
  solution over an incident-specific patch when the semantics are shared.
  Preserve intentional differences, repository ownership, and product
  policy; do not generalize blindly or expand scope without evidence.
- Check downstream consequences for privacy, identity, persistence,
  ordering, idempotency, concurrency, retries, analysis scheduling, and
  deployment compatibility wherever relevant.
- Document which paths are affected, unaffected (with evidence), or still
  unverified, and why any narrower scope is intentional. Add regression
  tests and, for AI behavior changes, EDD evaluations covering the
  relevant variants. Flag remaining cross-repository work explicitly.

### Working across repositories

- First look for sibling checkouts (for example, `../echo-v2`); verify the
  checkout's Git remote and current revision. If absent, use the canonical
  GitHub URL for authorized read access or cloning. Do not assume a fixed
  machine-specific path, credentials, branch, or deployed revision.
- Read the target repository's own `AGENTS.md` and relevant contracts before
  investigating or editing it. Its local instructions govern work there.
- Trace cross-service failures end to end: transport/wire behavior in the
  appropriate connector, ingestion and identity/persistence in Echo, and
  AI behavior in GuardMyTeen AI. Do not patch the wrong layer to mask an error.
- Verify both sides of any shared contract against actual code and tests.
  Coordinate separate PRs with explicit dependencies, compatibility,
  integration tests, rollout order and rollback instructions where needed.
- Verify the actual pinned revision and deployed version before drawing
  production conclusions. A change in a dependency repository does not
  automatically update Echo. Do not change pins, deploy, replay parked rows
  or alter production data without the required authorization.
- Never copy credentials, session keys, raw child messages or other sensitive
  data between repositories. Use synthetic fixtures and redacted evidence.
- Keep this directory synchronized across these repositories when their
  canonical locations or responsibilities change.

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
