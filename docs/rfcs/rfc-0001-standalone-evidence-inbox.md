# RFC 0001: Standalone evidence inbox

## Preamble

- **RFC number:** 0001
- **Status:** Proposed
- **Created:** 2026-05-25
- **Adapted from:** `../axinite/docs/rfcs/0007-secure-memory-sidecar-design.md`

## Summary

This RFC adapts Axinite’s secure memory sidecar design to a standalone daemon.
Axinite’s transactional outbox remains a supported provider mode, but standalone
`memoryd` introduces a local evidence inbox so Codex CLI, Claude Code,
Axinite, and manual imports can all feed the same projection pipeline.

## Problem

Axinite can publish memory events from inside its own database transactions.
Codex CLI and Claude Code are external producers. They expose rollout files,
transcripts, hooks, and metadata, not a shared PostgreSQL transaction. A
standalone service therefore needs durable cursors, idempotency keys, raw event
storage, redaction, audit records, and retryable projection state that does not
depend on one host application.

## Current state

`docs/terms-of-reference.md` identifies evidence capture as the first delivery
slice. Axinite RFC 0007 supplies the original local sidecar constraints: Qdrant
for vectors, Ollama for embeddings and extraction, Oxigraph for graph facts and
relations, UDS RPC, capability scopes, and a security-first posture.

## Goals and non-goals

- Goals:
  - Define the standalone evidence inbox entities.
  - Define provider-adapter responsibilities.
  - Define a standard conversation ingestion port for structured application
    sources and filesystem-backed worker sources.
  - Preserve Axinite compatibility through a provider adapter.
  - Keep ingestion idempotent across restarts, file rotations, hook retries,
    and manual imports.
  - Preserve source health, projection activity, and recall audit records
    needed by the pre-1.0 epistemic substrate.
  - Keep collector privileges narrower than daemon privileges.
- Non-goals:
  - Define projection classes. RFC 0002 owns that.
  - Define episode materialization. RFC 0003 owns that.
  - Define final MCP tool behaviour. The design document owns the top-level
    tool contract.

## Proposed design

### Provider adapters

Provider adapters convert native records into canonical evidence:

- `CorbusierConversationAdapter` maps Corbusier request context,
  conversations, immutable messages, sequence numbers, roles, content parts,
  and message metadata into canonical conversation deltas.
- `CodexRolloutAdapter` tails configured rollout JSONL roots.
- `ClaudeCodeAdapter` handles hook wake-ups and tails transcripts.
- `AxiniteConversationSource` reads Axinite conversations and messages.
- `AxiniteWorkspaceSource` reads Axinite workspace documents and revisions.
- `AxiniteProjectionSink` optionally writes curated projections back to
  Axinite with provenance metadata.
- `ManualImportAdapter` imports explicitly requested files under configured
  roots.

### Standard conversation ingestion ports

Conversation ingestion has one canonical delta, two daemon-facing ingest
commands, and one source-reader port.

`ConversationPushIngestPort` is the authenticated push command. Corbusier,
Axinite transactional outboxes, and MCP/manual import tools use this command
when they already own a trustworthy request context and submit one logical
canonical conversation delta.

`CollectedConversationIngestPort` is the worker-originated batch command. The
collector sidecar uses this command after discovering, tailing, redacting, and
normalizing Codex, Claude, Axinite pull-mode, or other worker-read sources. It
submits canonical deltas plus cursor updates and worker provenance.

`ConversationSourcePort` is the source-reader contract implemented by adapters
that the worker must discover, tail, page, or replay. Codex rollout scraping,
Claude transcript scraping, Axinite pull mode, and future filesystem or
database imports use this port. Push-mode sources, including Corbusier service
hooks or Axinite transactional outbox events, may bypass the source-reader port
and call `ConversationPushIngestPort` directly, but they must still emit the
same canonical conversation delta.

The canonical delta contains source identity, tenant request scope,
conversation metadata, ordered events, content parts, cursor metadata,
tombstones, correction metadata, and evidence references. Source-specific
payload remains in redacted metadata unless the domain needs a new canonical
event kind.

The daemon does not scrape `~/.codex` or `~/.claude` directly. The
`memoryd-collector` worker owns filesystem source adapters, persistent source
cursors, and replay scheduling, then calls the worker-batch ingest command with
canonical deltas. Both ingest commands create the same evidence inbox records;
their trust, capability, sequencing, cursor, and idempotency checks differ at
the application-command boundary.

Redaction, path exclusion, and raw-text storage are not specified here.
[ADR 015](../adrs/adr-0015-local-safety-defaults.md) records those defaults:
what the collector and daemon each redact, the mandatory deny patterns, the
`none` and `redacted` raw-text modes, and the processing limits that make a
failed redaction an explicit rejection. Three consequences belong to this RFC's
scope. No redaction, deny-pattern, or raw-text policy may reintroduce a
provider-specific branch into the core pipeline; the daemon revalidates push
and worker inputs rather than trusting a caller-supplied redacted flag; and
because provider idempotency keys are derived from provider line and request
identities, a detector-version change must not alter those keys. That
requirement in turn fixes a property of the key inputs: every component must be
detector-independent, so a provider line that a detector would redact is
represented in the key by its source identity and not by its redacted form. The
remaining choice of encoding belongs to roadmap 2.2.3.

### Evidence inbox tables

The logical entities are:

- `source_session`
- `source_cursor`
- `source_registry`
- `source_observation`
- `source_health_snapshot`
- `source_health_reason`
- `raw_event`
- `raw_span`
- `ingest_job`
- `projection_state`
- `projection_activity`
- `recall_audit`
- `audit_log`

The exact SQL dialect depends on the selected store, but the logical contract
is normative. The primary design document contains the schema outline.

[ADR 008](../adrs/adr-0008-source-health-and-coverage-foundation.md) is the
normative record for the source-health entities among these tables:
`source_registry`, `source_observation`, `source_health_snapshot`, and
`source_health_reason`. It fixes their tenant, workspace, generation, health
epoch, revision, freshness, and status semantics, and it separates health
receipt from the ingestion cursor and accepted-batch sequence this RFC
describes. This RFC defers to that ADR rather than restating the contract.

### Event kinds

Canonical event kinds are:

- `session_meta`
- `user_message`
- `assistant_message`
- `tool_call`
- `tool_result`
- `compaction`
- `file_edit`
- `approval`
- `error`
- `document_revision`
- `manual_memory`

Provider-specific event names stay in payload metadata and do not become core
pipeline branches unless the canonical enum lacks the needed behaviour.

### Idempotency

Every ingest job has an idempotency key:

- Codex: `codex:{rollout_path}:{line_no}:{line_hash}`.
- Claude transcript: `claude:{transcript_path}:{line_no}:{line_hash}`.
- Claude hook-only event:
  `claude-hook:{session_id}:{hook_event}:{monotonic_or_hash}`.
- Axinite outbox: `axinite:{outbox_id}:{event_id}`.
- Corbusier conversation:
  `corbusier:{conversation_id}:{sequence_no}:{message_id}`.
- MCP/manual write: `mcp:{client_id}:{request_id}`.

## Compatibility and migration

Axinite remains compatible in two modes:

- push mode, where Axinite writes its own outbox and notifies `memoryd`;
- pull mode, where `memoryd` reads Axinite conversations and workspace
  documents through adapters.

Push mode gives stronger consistency. Pull mode is easier to retrofit, but must
track watermarks and tombstones carefully.

ADR 013 resolves the evidence-store engine policy for this RFC. The standalone
evidence inbox uses SQLite as the local default and PostgreSQL as a first-class
deployment path, with Diesel-backed adapters and lockstep migrations.

[ADR 015](../adrs/adr-0015-local-safety-defaults.md) resolves the local safety
defaults this RFC depends on. Ingest outcome is unaffected in the ordinary
case: the same canonical delta, the same idempotency keys, and the same inbox
records. What changes is the cursor rule. An **intentional exclusion** — a
mandatory default exclusion, a deny-pattern match, or an operator's audited
skip of one source position — is recorded as deliberately skipped and **does
advance** the cursor. A **processing failure** — a failed redaction, a detector
or policy error, a breached processing ceiling, or a store error — is not
acknowledged as captured and its cursor **does not advance**, so a blocked
source surfaces as a sanitized source-health error rather than as silent loss.
Pull-mode watermarks and tombstones are unaffected by this ADR; the collection
tombstone that ADR 015 requires after a workspace purge is separate from the
per-source tombstones named here. Both ingest paths apply the same policy, so
an adapter that pushes directly cannot bypass the checks the collector performs.

## Open questions

- Which file-locking and cursor rules are needed for Windows Subsystem for
  Linux and native Linux?
- Which exact Codex rollout item variants should become first-class parser
  fixtures?
- Which Corbusier message metadata fields should become first-class canonical
  content parts rather than redacted provider metadata?

## Recommendation

Adopt the evidence inbox as the standalone replacement for Axinite’s
single-host transactional outbox. Keep Axinite’s outbox as one provider source,
not as the only ingestion model.
