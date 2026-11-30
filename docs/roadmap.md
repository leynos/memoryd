# Memoryd roadmap

This roadmap translates the current terms of reference, standalone design,
ADRs, and RFCs into an outcome-oriented implementation sequence. It does not
promise dates. Each phase carries a testable GIST idea, each step is a
workstream that answers a sequencing question, and each task is a review-sized
execution unit with explicit source citations.

The primary design sources are [Memoryd design](memoryd-design.md), the
[terms of reference](terms-of-reference.md), ADRs 001-012, and RFCs 0001-0006.
The roadmap keeps their central boundary intact: logs are evidence, Qdrant is a
serving index, Oxigraph owns graph-shaped truth, Ollama is an extractor and
embedding provider, Chutoro proposes clusters, and `memoryd` owns memory
policy. ADR 005 adds the implementation boundary: domain and application code
own ports and use cases, while provider, storage, model, clustering, transport,
CLI, and MCP code stay in adapters wired at the composition root. ADR 006 adds
the tenant boundary: tenant context is part of every tenant-owned use case and
port, while SQL, Qdrant, Oxigraph, and Chutoro adapters enforce that context
with store-specific mechanisms. ADR 007 adds the ingestion boundary:
source-specific adapters emit canonical conversation deltas through a standard
daemon ingestion port, while worker adapters discover and tail
filesystem-backed Codex and Claude sources through a standard source-reader
port. ADRs 008-012 add the pre-1.0 epistemic substrate: source health, stable
claim identity, typed support edges, projection activity lineage, and durable
recall audit modes. RFC 0006 records the post-1.0 direction for Axinite v1.2
epistemic health, empiricism, falsification, and semiring-shaped provenance.

The first public value checkpoint is release 0.1 at the end of phase 3:
daemon-mediated curated memory, `flat_v1` recall, retraction, explanation,
health, source sessions, tenant scoping, and rebuildable Qdrant projection.
Release 0.1 is the Dear Diary-equivalent proof point for Memoryd. Oxigraph
facts, Chutoro themes, hierarchical recall, Axinite write-back, and post-1.0
epistemic-health features remain in later phases and must not block the first
useful local deployment.

## 1. Foundational contracts and build spine

Idea: if Memoryd settles the contracts that would otherwise reshape storage,
process boundaries, provider adapters, and safety policy before feature work
starts, later slices can converge on one coherent v1 architecture instead of
reworking the same interfaces.

This phase is deliberately narrow. It turns only the decisions that would block
evidence capture and a Dear Diary-style flat memory loop into implementation
contracts. Decisions that belong to graph promotion, themes, Axinite
write-back, claim graphs, and post-1.0 epistemic health move to the slices that
first use them. That keeps phase 1 small enough for a solo implementer to cross
before the project delivers visible value.

### 1.1. Ratify only the decisions that gate first value

This step answers which unsettled decisions must be fixed before the repository
can ingest evidence, browse sessions, and run a small flat recall loop. It
deliberately postpones decisions whose first irreversible consequence appears
in later slices. See terms-of-reference.md §§8-9, memoryd-design.md §§16-17,
and RFC 0006.

- [x] 1.1.1. Record the evidence-store engine and migration policy.
  - Decided: v1 uses SQLite as the local default and PostgreSQL as a
    first-class deployment path, abstracted through Diesel and maintained with
    lockstep migrations per ADR 013.
  - See terms-of-reference.md §9, memoryd-design.md §7, and RFC 0001 §7.
  - Success: one accepted ADR defines the default store, migration format,
    backup expectations, and first-slice test matrix for the evidence inbox.
- [x] 1.1.2. Record local safety defaults for workspace, redaction, and purge.
  - Requires 1.1.1.
  - Decided: ADR 015 accepts all ten defaults named below, with worked
    examples. Workspace identity is a versioned descriptor over normalized
    origin, root digest, and profile, compared in full on registration, with
    typed collision errors and explicit operator joins instead of implicit
    merges. Redaction stores `redacted` text by default behind mandatory
    exclusions and a versioned detector corpus, and rejects `encrypted` as
    unsupported. Purge requires a scope-bound confirmation and a pre-purge
    backup acknowledgement, and leaves a content-free tombstone that blocks
    recapture until an operator re-enables the scope. Enforcement stays with
    roadmap 2.2.3, 2.2.4, and 5.3.1.
  - See terms-of-reference.md §§7-9, memoryd-design.md §§5.4, 8.4, and 13, and
    RFC 0001's Goals and non-goals, Proposed design, and Compatibility and
    migration headings.
  - Success: provider adapters can ingest safely without waiting for graph,
    theme, or Axinite write-back decisions.
- [x] 1.1.3. Accept or revise the hexagonal, tenant, and ingestion boundaries.
  - Requires 1.1.1 and 1.1.2.
  - Confirm the dependency rule, request-context propagation, port-budget
    discipline, `ConversationPushIngestPort`,
    `CollectedConversationIngestPort`, `ConversationSourcePort`, canonical
    conversation deltas, cursor semantics, and adapter conformance fixtures.
  - Decided: ADRs 005-007 are accepted with the port ledger, authenticated
    `(tenant_id, workspace_id)` authority, one canonical delta, and separate
    push and collected-batch acceptance, retry, and cursor contracts.
    Conformance fixtures and verification owners are handed off to roadmap
    1.2.6 through 5.3.6; no runtime behaviour is implemented.
  - See the [ExecPlan](execplans/1-1-3-accept-or-revise-boundaries.md),
    [memoryd-design.md](memoryd-design.md) §§5.3-6.1, and ADRs
    [005](adrs/adr-0005-hexagonal-architecture-boundary.md),
    [006](adrs/adr-0006-tenant-isolation-and-corbusier-context.md), and
    [007](adrs/adr-0007-standard-conversation-ingestion-port.md).
  - Success: Corbusier, Axinite, Codex, Claude, and manual import adapters can
    target one canonical delta while push and worker-batch use cases keep
    their trust and idempotency invariants separate.
- [x] 1.1.4. Confirm the minimum public MCP tool set for the first public
  value slice.
  - Requires 1.1.1-1.1.3.
  - Choose which of `memory_store`, `memory_recall`, `memory_retract`,
    `memory_sessions`, `memory_import_session`, `memory_profile`,
    `memory_explain`, and `memory_health` must ship before graph promotion,
    themes, or post-1.0 epistemic-health features.
  - Decided: ADR 016 requires seven tools for release 0.1 — store, recall,
    retract, sessions, import, explain, and health — and defers
    `memory_profile` to graph-backed promotion in 5.2.3. A writable server
    advertises all seven; a read-only server advertises the four reads. An
    unadvertised name returns JSON-RPC `-32602` without dispatch, while a
    recognized tool with an unsupported operand returns `isError: true`.
    Implementation remains with 2.2.5, 2.4.2, 3.2.2, 3.2.3, 3.3.1, and 3.3.3.
  - See the [ExecPlan](execplans/1-1-4-confirm-minimum-public-mcp-tool-set.md),
    [memoryd-design.md](memoryd-design.md) §11, ADR
    [016](adrs/adr-0016-minimum-public-mcp-tool-set.md), and RFC 0005's
    Profiles and Compatibility and migration headings.
  - Success: the MCP crate can reject out-of-scope tools deliberately rather
    than accidentally omitting required v1 behaviour.
- [x] 1.1.5. Confirm the source-health foundation needed for observe mode.
  - Requires 1.1.3.
  - Confirm source registry entries, source-health snapshots, status values,
    freshness defaults, tenant scoping, and health-report exposure. Leave full
    post-1.0 coverage expectations and omission alerts in RFC 0006.
  - Decided: ADR 008 is accepted with the seven named types, ordered
    observations, immutable snapshots, and six statuses evaluated in a fixed
    precedence. Observation success is defined separately from evidence yield,
    cursor advancement, and coverage, so an empty successful check and a source
    that never reported stay distinguishable. Health revisions and health
    epochs are separate from ADR 007 ingestion identity, so a health write
    never advances the evidence cursor or the accepted-batch sequence. The
    freshness default is 300 seconds for enabled periodic Codex, Claude, and
    Axinite pull checks and on-demand for Corbusier push, Axinite outbox, and
    manual imports, with validated positive-whole-second overrides. Reports
    join from the registry, are tenant- and workspace-authorized, paginated,
    and free of locators, credentials, and transcript content.
  - See the [ExecPlan](execplans/1-1-5-confirm-source-health-foundation.md),
    [memoryd-design.md](memoryd-design.md) §§4, 7, 7.1, 12, 15, and 17, RFC
    0001 §6, and
    [ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md).
  - Success: evidence capture can distinguish a missing source observation from
    a successful check that found no new evidence, before projection work
    starts. Neither outcome claims proven absence. Storage, collector
    diagnostics, the `memory_health` surface, and the formal classifier kernel
    remain roadmap 2.1.5, 2.3.3, 2.4.2, and 2.4.3.
- [ ] 1.1.6. Record the postponed decision ledger.
  - Requires 1.1.1-1.1.5.
  - Explicitly move Oxigraph fallback policy to 5.1, Axinite write-back policy
    to 5.3, Chutoro checkpoint policy to 6.1, durable recall-audit policy to
    3.2, and claim identity, support-edge, and projection-activity detail to
    4.2.
  - See memoryd-design.md §§8-10 and 16-17, ADRs 009-012, and RFC 0006.
  - Success: phase 1 ends with a documented deferral map instead of forcing all
    future memory semantics through a pre-value ratification gate.

### 1.2. Establish the process, crate, and configuration spine

This step answers whether the repository shape can support the three visible
processes and their shared contracts without leaking infrastructure details
into domain code. Its outcome unlocks all vertical slices. See
memoryd-design.md §§5, 12, and 14.

- [ ] 1.2.1. Define the domain model and domain-owned port traits before any
  infrastructure adapter is implemented.
  - Requires 1.1.1-1.1.5.
  - Cover the minimum spine for first value: tenants, request context,
    workspaces, evidence, canonical conversation deltas, conversation source
    ports, push ingest ports, collected-batch ingest ports, source health,
    curated memory, flat recall context packs, audit decisions, clocks,
    identifier generation, evidence repositories, vector indexes, embedding
    providers, and audit sinks.
  - Apply the port-budget discipline from memoryd-design.md §5.3: keep a
    boundary internal unless it serves at least two adapters, two use cases, or
    one use case with a scheduled second adapter.
  - Leave claims, support edges, graph facts, profiles, themes, projection
    activities, and durable recall audits to the slices that implement them.
  - See memoryd-design.md §§4-6.1 and ADRs 005-008.
  - Success: domain tests compile and run without database, filesystem,
    Qdrant, Oxigraph, Ollama, Chutoro, UDS, HTTP, or MCP dependencies.
- [ ] 1.2.2. Split the scaffold into reviewable crates for domain contracts,
  application use cases, daemon runtime, collector runtime, MCP front end, and
  adapters.
  - Requires 1.2.1.
  - Keep shared types and driven ports in the domain crate, use cases in the
    application crate, adapter implementations at the edge, and binary
    entrypoints thin.
  - See memoryd-design.md §§5.1, 5.3, 6, 11, and 12 and ADR 005.
  - Success: `memoryd`, `memoryd-collector`, and `memoryd-mcp` build as
    separate binaries with no direct Qdrant, Oxigraph, Ollama, or Chutoro
    dependency in domain or application crates.
- [ ] 1.2.3. Implement the initial TOML configuration model and validation
  errors.
  - Requires 1.2.2.
  - Cover daemon, store, tenant, Qdrant, Ollama, provider, source-health, and
    privacy sections. Add graph, Chutoro, and recall-audit configuration in
    their implementation slices.
  - See memoryd-design.md §§5.3-5.4 and 14 and ADR 008.
  - Success: invalid configurations fail with semantic errors and valid
    minimal configurations can be composed into adapter selections at the
    binary edge.
- [ ] 1.2.4. Implement process startup, shutdown, and structured diagnostics
  for all binaries.
  - Requires 1.2.2 and 1.2.3.
  - Add tracing spans, health-oriented state fields, graceful shutdown
    handling for foreground and daemon modes, collector sidecar lifecycle
    state, and startup reconciliation of expired in-flight jobs.
  - See memoryd-design.md §§5.1, 12, and 15.
  - Success: each binary reports startup configuration, dependency mode,
    collector lifecycle mode, recovered job counts, and shutdown reason
    without using unstructured standard output in library code.
- [ ] 1.2.5. Implement the internal RPC envelope and capability-token driving
  adapter.
  - Requires 1.2.2 and 1.2.3.
  - Define UDS defaults, loopback debug mode, bearer or capability token
    parsing, tenant ID, allowed workspace IDs, principal, session,
    correlation, request IDs, command/query/schedule envelope kinds, schema
    version, feature negotiation, idempotency keys, and error envelopes.
  - See memoryd-design.md §§5.2-5.4 and 12 and RFC 0001 §5.
  - Success: collector and MCP callers can authenticate to a test daemon with
    scoped capabilities, incompatible schema features fail with structured
    errors, and unauthorized methods are rejected before application use cases
    run.
- [ ] 1.2.6. Add the shared contract fixture harness.
  - Requires 1.2.1-1.2.5.
  - Store provider input examples, canonical conversation deltas, normalized
    evidence JSON, redaction examples, two-tenant isolation examples, recall
    request examples, source-health examples, and projection examples as stable
    fixtures. Add claim, support-edge, projection-activity, and recall-audit
    fixtures in their delivery slices.
  - Include port contract tests that fakes and real adapters must satisfy.
  - See memoryd-design.md §§5.3-6.1, 6-8, and 15, ADRs 005-008, and RFCs
    0001-0005.
  - Success: each later slice can add fixture-backed behaviour and adapter
    conformance tests without inventing a parallel test format.
- [ ] 1.2.7. Add architecture fitness checks for the dependency rule.
  - Requires 1.2.2.
  - Add a repo-local Rust architecture-lint tool modelled on the sibling Rust
    prior art: Wildside's `tools/architecture-lint` executable guardrail and
    Corbusier's domain, ports, services, and adapters module convention.
  - Use Cargo metadata to fail forbidden crate dependency edges, and use
    source-path scanning for direct infrastructure software development kit
    (SDK) imports or intra-crate adapter leaks while the workspace is still
    being split.
  - Wire the lint into `make lint` or `make all`, document the composition-root
    allow-list, and include negative fixtures for domain-to-adapter,
    application-to-SDK, inbound-to-outbound, and outbound-to-inbound imports.
  - See memoryd-design.md §§5.3 and 15 and ADR 005.
  - Success: deliberate dependency-rule violations fail with deterministic
    diagnostics before review, and valid domain, application, adapter, and
    composition-root examples pass.
- [ ] 1.2.8. Add tenant-isolation fitness checks for request context and
  adapter enforcement.
  - Requires 1.1.3, 1.2.5, and 1.2.6.
  - Add fixtures proving every tenant-owned use case requires a request
    context, every capability token resolves to one tenant, and every fake or
    real persistence, Qdrant, Oxigraph, and Chutoro adapter rejects
    cross-tenant reads, writes, recall, repair, and purge.
  - Include negative fixtures for missing tenant context, mismatched tenant and
    workspace filters, unfiltered Qdrant search, broad Oxigraph graph reads,
    and mixed-tenant Chutoro checkpoints.
  - See memoryd-design.md §§5.4 and 15 and ADR 006.
  - Success: tenant-boundary regressions fail before provider evidence can be
    captured or recalled.

### 1.3. Build the day-one operator surface

This step answers whether operators and developers can inspect a running
scaffold before ingestion exists. It reduces local adoption risk and provides
the diagnostic pattern used by later slices. See README.md, users-guide.md,
developers-guide.md, and memoryd-design.md §§12 and 15.

- [ ] 1.3.1. Replace the stub binary with `memoryd health` and
  `memoryd config check`.
  - Requires steps 1.1-1.2.
  - Keep the commands local-only and safe when no external dependencies are
    running.
  - See memoryd-design.md §§5.3, 12, 14, and 15.
  - Success: the README quick start can demonstrate a real command that
    validates configuration and reports daemon readiness.
- [ ] 1.3.2. Add `memoryd-collector health` and `memoryd-mcp health` command
  stubs backed by the shared configuration and RPC envelope.
  - Requires 1.2.3 and 1.2.5.
  - See memoryd-design.md §§5.1, 5.3, 11, and 12.
  - Success: all three binaries expose a consistent operator health contract
    before provider ingestion starts.
- [ ] 1.3.3. Update the README, users' guide, and developers' guide for the
  real operator surface.
  - Requires 1.3.1 and 1.3.2.
  - See README.md, docs/users-guide.md, docs/developers-guide.md, and
    docs/contents.md.
  - Success: the documented quick start, public Makefile targets, and binary
    examples all run against the implemented commands.

## 2. Vertical slice 1: Evidence capture and session browsing

Idea: if Memoryd can capture external provider records as redacted, idempotent,
browseable evidence before projection exists, it proves the logs-as-evidence
model and leaves behind useful session inspection even if semantic extraction
is disabled.

This slice delivers the first usable product surface: configured providers can
feed the daemon, the daemon persists normalized evidence, and an operator can
browse sessions and health state through CLI and MCP surfaces.

### 2.1. Persist canonical evidence without semantic projection

This step answers whether the evidence inbox can act as the durable boundary
between untrusted provider input and later memory projection. It informs every
adapter and replay path. See memoryd-design.md §7 and RFC 0001.

- [ ] 2.1.1. Implement evidence inbox migrations and repository APIs.
  - Requires 1.1.1, 1.2.6, 1.2.7, and 1.2.8.
  - Cover `source_session`, `source_cursor`, `raw_event`, `raw_span`,
    `source_registry`, `source_observation`, `source_health_snapshot`,
    `source_health_reason`, `ingest_job`, `projection_state`, and `audit_log`.
    Add `projection_activity` and `recall_audit` migrations in the projection
    and recall slices that first use them.
  - Include `tenant_id` on tenant-owned rows and tenant-scoped uniqueness for
    idempotency keys, source sessions, workspace-owned names, and audit
    records.
  - See memoryd-design.md §§5.4 and 7, RFC 0001 §§6-7, and ADR 008.
  - Success: fixture data can be inserted, replayed, and queried through
    port-backed APIs without exposing SQL details to domain or application
    code.
- [ ] 2.1.2. Implement provider-neutral evidence, span, and evidence-reference
  domain types.
  - Requires 2.1.1.
  - Include actor, event kind, ordinal, observed time, payload hash, offset,
    text span, tool metadata, tenant context, and workspace context.
  - See memoryd-design.md §§4, 5.4, and 7 and RFC 0001 §§7-8.
  - Success: Codex, Claude, Axinite, and manual fixtures can round-trip through
    one canonical evidence schema.
- [ ] 2.1.3. Implement idempotent ingest jobs and cursor updates.
  - Requires 2.1.1 and 2.1.2.
  - Encode tenant-scoped provider-specific idempotency keys and retry states.
  - See memoryd-design.md §§5.4 and 7 and RFC 0001 §9.
  - Success: property tests over repeated lines, hook retries, file rotations,
    manual request IDs, and two tenants using identical provider keys produce
    one stored event per tenant idempotency key.
- [ ] 2.1.4. Implement audit records for ingest, import, retraction-ready
  placeholders, and purge-ready placeholders.
  - Requires 2.1.1.
  - See memoryd-design.md §§5.4, 7, 12, and 13 and RFC 0001 §7.
  - Success: every mutating ingest path records tenant, actor, method,
    workspace, target, decision, reason, and timestamp.
- [ ] 2.1.5. Implement source registry and source-health repository APIs.
  - Requires 2.1.1 and 2.1.2.
  - Store configured source entries, ordered observations, health snapshots,
    health-only revisions and epochs, freshness policy and anchors, last
    successful discovery, read, and parse, cursor update, lag, skip and
    redaction counts, and normalized reason codes inside the caller's tenant
    context.
  - Implement the pure classifier and its substantive Verus proof, the
    property histories behind it, and the numeric report and reason limits the
    runtime enforces. Health writes must not advance the evidence cursor or the
    accepted-batch sequence.
  - See memoryd-design.md §§4, 7, 7.1, 12, and 15, RFC 0001 §6, and ADR 008.
  - Success: adapters can report healthy, stale, blocked, misconfigured,
    degraded, and unknown source states without exposing provider-specific
    structures to application services, and the classifier's scope, ageing,
    and ordering lemmas pass their proof target alongside repository tests.

### 2.2. Capture provider evidence through bounded adapters

This step answers whether external tools can be supported without making the
core model Codex-shaped, Claude-shaped, or Axinite-shaped. It informs the
projection pipeline and compatibility story. See memoryd-design.md §6 and RFC
0001 §§6 and 8.

- [ ] 2.2.1. Implement the collector-side provider adapter trait and adapter
  registry.
  - Requires 1.1.3 and 2.1.2.
  - Implement `ConversationSourcePort` for worker-driven discovery, event
    reads, evidence-span reads, cursor persistence, tenant binding, replay,
    tombstones, and capability checks.
  - See memoryd-design.md §§5.3-6.1 and 6 and RFC 0001 §6.
  - Success: a fixture adapter can feed canonical events through the same
    application use case as real adapters without calling persistence,
    Qdrant, Oxigraph, Ollama, or Chutoro adapters directly.
- [ ] 2.2.2. Implement the daemon-side conversation ingestion use case.
  - Requires 1.1.3, 2.1.1, and 2.1.2.
  - Implement `ConversationPushIngestPort` and
    `CollectedConversationIngestPort` for canonical conversation deltas,
    source-session materialization, ordered raw events, raw spans, cursor
    updates, idempotency records, redaction state, worker batch provenance,
    and audit records.
  - See memoryd-design.md §6.1, ADR 007, and RFC 0001 §6.
  - Success: Corbusier, Axinite, Codex, Claude, and manual fixtures can all
    enter the evidence inbox through one canonical delta, while push fixtures
    and worker-batch fixtures exercise different capability and idempotency
    paths.
- [ ] 2.2.3. Implement the redaction pipeline before storage and embedding.
  - Requires 1.1.2 and 2.2.2.
  - Detect configured secret classes, deny patterns, high-entropy blobs, and
    raw-text storage mode.
  - See memoryd-design.md §13 and terms-of-reference.md §§7.2 and 8.1.
  - Success: redaction fixtures prove that sensitive text is replaced before
    evidence rows or future embedding payloads are written.
- [ ] 2.2.4. Implement workspace derivation for provider evidence.
  - Requires 1.1.2, 1.1.3, and 2.2.1.
  - Derive workspace IDs inside the authenticated tenant context from
    repository origin, root path hash, and optional profile name, with
    configured overrides.
  - See terms-of-reference.md §8.2 and memoryd-design.md §§5.4, 8.4, and 13.
  - Success: fixtures for Git, non-Git, moved paths, and origin aliases resolve
    to expected workspace IDs or explicit collision errors.
- [ ] 2.2.5. Implement manual import for explicitly configured transcript and
  rollout paths.
  - Requires 2.2.1-2.2.4.
  - Enforce configured roots and reject arbitrary file reads.
  - See memoryd-design.md §§6, 11, and 13 and RFC 0001 §6.
  - Success: `memory_import_session` can import allowed files and refuses
    paths outside configured roots with an auditable denial.

### 2.3. Deliver Codex and Claude ingestion in observe mode

This step answers whether the first external producers can be captured with
their native persistence surfaces and without long-running work inside hooks.
It informs adapter abstractions before Axinite support lands. See
memoryd-design.md §§6-7 and RFC 0001.

- [ ] 2.3.1. Implement Codex rollout discovery and tailing.
  - Requires 2.2.1-2.2.4.
  - Honour `CODEX_HOME`, discover session and archived-session JSONL roots,
    persist byte offsets, and map rollout items to canonical conversation
    deltas.
  - See memoryd-design.md §§6-6.1 and RFC 0001 §§6 and 9.
  - Success: representative Codex rollout fixtures ingest incrementally across
    restart without duplicated events.
- [ ] 2.3.2. Implement Claude Code hook intake and transcript tailing.
  - Requires 2.2.1-2.2.4.
  - Keep hook handling as a fast wake-up path and tail transcript content
    asynchronously through the long-running collector sidecar and
    `ConversationSourcePort`.
  - See terms-of-reference.md §8.1, memoryd-design.md §§6-6.1 and 13, and RFC
    0001 §§6 and 9.
  - Success: hook fixtures for session start, prompt, compaction, stop, and
    session end wake the sidecar and enqueue ingest without running projection
    in the hook command.
- [ ] 2.3.3. Implement provider lag, cursor, and parse diagnostics.
  - Requires 2.1.5, 2.3.1, and 2.3.2.
  - Surface unreadable files, parse errors, stale cursors, last offsets,
    ignored deny-pattern matches, retry state, source freshness, and
    normalized source-health status.
  - See memoryd-design.md §§7, 12, and 15, RFC 0001 §7, and ADR 008.
  - Success: `memoryd-collector health` reports each provider state without
    exposing raw transcript content.

### 2.4. Expose session browsing and health through CLI and MCP

This step answers whether captured evidence is useful before memory projection
exists. It informs the MCP request and response conventions used by later
recall tools. See memoryd-design.md §§11-12.

- [ ] 2.4.1. Implement `ListSessions` and session-detail daemon RPC methods.
  - Requires steps 2.1-2.3.
  - Filter by provider, workspace, repository, model, branch, status, and time
    range inside the authenticated tenant context.
  - See terms-of-reference.md §7.1 and memoryd-design.md §§5.4 and 11-12.
  - Success: operators can browse captured sessions without reading raw
    transcript files or crossing tenant boundaries.
- [ ] 2.4.2. Implement `memory_sessions` and `memory_health` MCP tools.
  - Requires 1.1.4, 1.2.5, 2.1.5, and 2.4.1.
  - Preserve read-only mode, capability enforcement, source-health summaries,
    and tenant-scoped provider status.
  - See memoryd-design.md §§7 and 11-12 and ADR 008.
  - Success: MCP clients can inspect sessions and daemon health in read-only
    mode, while write tools remain unavailable.
- [ ] 2.4.3. Add an end-to-end observe-mode ingest suite.
  - Requires 2.4.1 and 2.4.2.
  - Cover Codex, Claude, manual import, restart, repeated observation, and
    read-only MCP session browsing.
  - See memoryd-design.md §15 and RFC 0001 §9.
  - Success: the suite proves provider ingestion is idempotent and browseable
    without enabling projection.

## 3. Vertical slice 2: Curated memory and flat recall

Idea: if Memoryd can provide Dear Diary-like usefulness through the daemon
while still preserving provenance, audit, and retraction semantics, it can
deliver immediate value without exposing Qdrant as the public memory contract.

This slice creates the first memory loop: operators can store curated memory,
embed it, retrieve it through `flat_v1`, retract it, and explain why it was
selected. It deliberately avoids episodes, themes, and graph promotion until
the daemon-mediated flat path is dependable.

### 3.1. Index curated memory through daemon-owned Qdrant projections

This step answers whether Qdrant can serve recall without becoming the source
of truth. It informs projection-state repair and later episode indexing. See
ADR 001 and memoryd-design.md §§8.1 and 8.4.

- [ ] 3.1.1. Implement the Qdrant client port and collection manager.
  - Requires 1.1.2, 1.1.3, 1.2.3, and 2.1.1.
  - Support per-tenant-workspace collections, named vectors, payload schemas,
    lazy collection creation, expected collection-count reporting, mandatory
    tenant and workspace payload filters, optional payload-partitioned
    strategy, collection embedding metadata, and rebuildable projection writes.
  - See memoryd-design.md §§5.4, 8.1, and 8.4 and ADRs 001 and 006.
  - Success: projection writes can be replayed after collection deletion
    without losing evidence, tenant scope, model identity, or audit state.
- [ ] 3.1.2. Implement the Ollama embedding provider and embedding-model
  contract.
  - Requires 1.2.3.
  - Validate vector dimensions, record model identity with projections, detect
    Qdrant collection metadata mismatches, and report missing Ollama models
    with clear diagnostics.
  - See memoryd-design.md §§8.3, 8.4, and 14.
  - Success: ingestion and query paths reject mismatched embedding models
    before corrupting Qdrant collections or returning mixed-vector recall.
- [ ] 3.1.3. Implement `StoreCuratedMemory` with evidence-backed manual
  records.
  - Requires 2.1.4, 3.1.1, and 3.1.2.
  - Persist manual memory as evidence, mark it `curated`, and write serving
    payloads only through projection state inside the caller's tenant context.
  - See memoryd-design.md §§5.4, 8.1, 8.2, 11, and 12 and RFC 0002 §§5-6.
  - Success: curated writes can be recalled, audited, and rebuilt without
    relying on Qdrant as authority.

### 3.2. Deliver `flat_v1` recall and explanation

This step answers whether a small MCP-facing recall loop can return useful
context packs before hierarchical materialization exists. It informs the
context-block format and trace fields used by later profiles. See
memoryd-design.md §10 and RFC 0005.

- [ ] 3.2.1. Implement `Recall` with the `flat_v1` profile.
  - Requires 3.1.1-3.1.3.
  - Embed the query once, retrieve Qdrant candidates, apply graph-free filters,
    apply tenant and workspace filters, and return bounded context blocks.
  - See memoryd-design.md §§5.4 and 10 and RFC 0005 §§4-6.
  - Success: recall returns projection class, status, confidence, token
    estimate, evidence references, and fallback reason fields.
- [ ] 3.2.2. Implement `memory_recall` and `memory_store` MCP tools.
  - Requires 1.1.4, 3.1.3, and 3.2.1.
  - Keep tool request types stable, hide Qdrant collection names, and enforce
    read-only gates and tenant context.
  - See memoryd-design.md §§5.4 and 11 and ADRs 001 and 006.
  - Success: an MCP client can store curated memory and recall it without any
    direct Qdrant request parameters.
- [ ] 3.2.3. Implement `memory_explain` for curated and flat-recall results.
  - Requires 3.2.1 and 3.2.2.
  - Return evidence references, projection IDs, serving-index state, recall
    scores, selected filter reasons, and source-health context where it
    affects recall.
  - See terms-of-reference.md §7.1, memoryd-design.md §§7 and 10-12, ADR 008,
    and RFC 0005 §6.
  - Success: each recalled curated memory can be traced back to stored evidence
    and its Qdrant projection state.
- [ ] 3.2.4. Implement durable recall audit modes for `flat_v1`.
  - Requires 2.1.1, 3.2.1, and 3.2.3.
  - Confirm ADR 012 as the entry decision for this slice, then support `none`,
    `errors_only`, `decision_relevant`, `sampled`, and `all` modes with query
    hashing, optional redacted query text, selected and rejected candidate
    traces, filters, fallback reasons, source-health summaries, and purge-ready
    tenant scoping.
  - See memoryd-design.md §§10 and 15, RFC 0005 §5, ADR 012, and RFC 0006.
  - Success: policy can require durable traces for decision-relevant recall
    without raw query text being stored by default.

### 3.3. Make retraction and repair real before adding richer projection

This step answers whether daemon-owned memory can be safely corrected. It
reduces risk before model-derived claims, graph facts, and themes arrive. See
RFC 0002 and memoryd-design.md §§8 and 13.

- [ ] 3.3.1. Implement retraction for curated memories and serving payloads.
  - Requires 3.1.3 and 3.2.1.
  - Soft-delete projections, mark recall exclusion state, and preserve audit
    history.
  - See memoryd-design.md §§8.1, 11, and 12 and RFC 0002 §§8-10.
  - Success: retracted curated memory is excluded from default recall and
    visible only when explicitly requested by a privileged caller.
- [ ] 3.3.2. Implement Qdrant projection repair and reconciliation reporting.
  - Requires 3.1.1 and 3.3.1.
  - Retry failed writes, rebuild missing collections, detect model metadata
    mismatches, schedule re-embedding where needed, and surface projection
    failures in health output.
  - See ADR 001 and RFC 0002 §10.
  - Success: deleting a workspace collection and running repair restores
    non-retracted serving payloads from authoritative stores.
- [ ] 3.3.3. Add an end-to-end flat-memory MCP suite.
  - Requires 3.2.2, 3.2.4, and 3.3.1.
  - Cover store, recall, explain, retract, read-only denials, and projection
    repair, plus recall-audit mode behaviour.
  - See memoryd-design.md §15 and RFC 0005 §§5-7.
  - Success: the suite proves the first public memory loop works without
    episodes, Oxigraph facts, or themes.

- [ ] 3.3.4. Prepare the release 0.1 operator checkpoint.
  - Requires 3.3.3.
  - Document the minimum useful deployment, dependency-light capability limits,
    Qdrant collection expectations, Ollama degraded modes, purge backup
    warning, and feedback channels for transcript usefulness.
  - See memoryd-design.md §§2.3, 8.4, 11-13, and 16.
  - Success: a local operator can install the release 0.1 profile, store and
    recall curated memory through MCP, understand which graph and theme
    features are absent, and report whether the first memory loop is useful.

## 4. Vertical slice 3: Episodes and semantic projection

Idea: if Memoryd can turn noisy session evidence into episodes and validated
semantic carriers while rejecting unsupported model output, it can move from
"search my logs" to trustworthy derived memory without losing provenance.

This slice introduces the projection hierarchy below facts and themes:
episodes, summaries, semantic carriers, extraction outputs, support-reference
validation, and projection state.

### 4.1. Materialize episodes from provider evidence

This step answers whether provider sessions can be grouped into useful memory
units without losing chronology or hard boundary rules. It informs semantic
extraction and future raw-block expansion. See memoryd-design.md §8 and RFC
0003.

- [ ] 4.1.1. Implement draft and finalized episode materializations.
  - Requires phase 2.
  - Store source session IDs, observed start and end, title, summary slots,
    message counts, tool counts, files touched, evidence references, and
    tenant-scoped lifecycle state.
  - See memoryd-design.md §§5.4, 8, and 16 and RFC 0003 §§4-5.
  - Success: Codex, Claude, and manual fixtures produce stable episode IDs and
    evidence references across repeated projection.
- [ ] 4.1.2. Implement hard episode boundary rules for coding-agent logs.
  - Requires 4.1.1.
  - Split on provider session, workspace change, compaction, idle gap, tool
    burst, file-edit/test sequence, and model or agent switch.
  - See memoryd-design.md §§5.4 and 8 and RFC 0003 §5.
  - Success: boundary fixtures produce expected episode partitions and never
    cross tenant or workspace IDs.
- [ ] 4.1.3. Implement episode summary projection and Qdrant indexing.
  - Requires 3.1.1, 3.1.2, and 4.1.1.
  - Use Ollama summarization where configured and a bounded extractive summary
    fallback where it is not.
  - See memoryd-design.md §§8.3-8.4 and RFC 0003 §§4 and 6.
  - Success: episode summaries are retrievable in `flat_v1` with evidence
    references and are rebuildable from finalized episodes.

### 4.2. Extract semantic carriers through the dual-path validator

This step answers whether model and non-model extraction can share one contract
and one provenance gate. It informs graph promotion and theme assignment. See
ADR 002, memoryd-design.md §8.3, and RFC 0003 §6.

- [ ] 4.2.1. Implement sentence and span mapping for evidence-backed
  extraction.
  - Requires 4.1.1.
  - Preserve source positions, content hashes, role, tool metadata, and
    redaction state through episode text windows.
  - See ADR 002 and memoryd-design.md §§7 and 8.3.
  - Success: extracted spans resolve to stored raw spans even after redaction
    and episode summarization.
- [ ] 4.2.2. Implement the `encoder_extractive` semantic extractor.
  - Requires 4.2.1.
  - Emit canonical or extractive text, semantic kind, support references,
    confidence, temporal hints, and extraction mode.
  - See ADR 002 and RFC 0003 §6.
  - Success: fixtures can produce semantic-carrier candidates without a
    generative model.
- [ ] 4.2.3. Implement the `llm_structured` Ollama extractor in shadow mode.
  - Requires 3.1.2 and 4.2.1.
  - Emit structured JSON for summaries, entities, relations, candidate facts,
    confidence, temporal hints, and evidence spans.
  - See ADR 002 and memoryd-design.md §8.3.
  - Success: invalid JSON, missing support references, and unsupported claims
    become diagnostics rather than retrievable memory.
- [ ] 4.2.4. Implement the shared support-reference validator.
  - Requires 4.2.2 and 4.2.3.
  - Validate evidence references, spans, hashes, workspace scope, temporal
    basis, tenant scope, and redaction boundaries.
  - See memoryd-design.md §§5.2, 5.4, and 8.3 and ADRs 002 and 006.
  - Success: only validated semantic carriers can enter Qdrant, Oxigraph, or
    theme management.
- [ ] 4.2.5. Implement stable claim identity and interpretive kind.
  - Requires 4.2.4.
  - Confirm ADR 009 as the entry decision for this slice, then assign
    `ClaimId`, `ClaimKind`, validity state, and lifecycle state to every
    claim-bearing semantic carrier candidate before indexing or graph
    promotion.
  - See memoryd-design.md §§4 and 8.2, RFC 0002 §§5-7, ADR 009, and RFC 0006.
  - Success: extracted claims can be referenced consistently across rejection,
    acceptance, explanation, retraction, and future claim-graph backfill.
- [ ] 4.2.6. Implement typed support-edge records.
  - Requires 2.1.5, 4.2.4, and 4.2.5.
  - Confirm ADR 010 as the entry decision for this slice, then persist support
    roles, validation state, validation reason, lifecycle state, evidence
    reference, source freshness, source-health summary, and related claim or
    activity IDs.
  - See memoryd-design.md §§8.2-8.3 and 15, RFC 0002 §6, ADR 010, and RFC
    0006.
  - Success: direct, weak, corroborating, contradictory, superseding, and
    refuting fixtures produce auditable support edges and invalid edges never
    contribute to promotion.
- [ ] 4.2.7. Implement projection activity lineage for extraction and
  validation.
  - Requires 4.2.5 and 4.2.6.
  - Confirm ADR 011 as the entry decision for this slice, then record activity
    inputs, outputs, producer identity, configuration digest, status, and
    diagnostics for episode finalization, summaries, semantic extraction,
    support validation, embedding, and projection repair.
  - See memoryd-design.md §§7 and 8.3, RFC 0001 §6, RFC 0003 §6, ADR 011, and
    RFC 0006.
  - Success: an operator can determine which extractor, validator, model, or
    configuration produced a semantic carrier or rejection.

### 4.3. Serve semantic projection with explainable failure states

This step answers whether extracted memory can be inspected and repaired before
graph promotion. It informs operator trust and shadow evaluation. See
memoryd-design.md §§10-12 and RFC 0005.

- [ ] 4.3.1. Index accepted semantic carriers and rejected-extraction
  diagnostics.
  - Requires 3.1.1, 4.1.3, and 4.2.7.
  - Write accepted carriers to Qdrant and keep rejected extractor output as
    diagnostics only. Denormalize claim ID, claim kind, support summary, and
    projection activity references into serving payloads without making Qdrant
    authoritative for them.
  - See memoryd-design.md §§8.1-8.4 and ADRs 001, 009, 010, and 011.
  - Success: accepted carriers are recallable, rejected carriers are
    explainable, and neither path loses support-reference details.
- [ ] 4.3.2. Extend `memory_explain` to cover episodes, summaries, semantic
  carriers, and extraction failures.
  - Requires 4.3.1.
  - Include claim ID, claim kind, typed support edges, source-health state,
    projection activities, and rejection diagnostics where available.
  - See terms-of-reference.md §7.1, memoryd-design.md §§7-12, ADRs 008-011,
    and RFC 0005 §6.
  - Success: an operator can inspect why a semantic carrier exists or why an
    extractor output was rejected.
- [ ] 4.3.3. Add an end-to-end projection provenance suite.
  - Requires steps 4.1-4.3.
  - Cover episode boundaries, encoder extraction, LLM shadow extraction,
    support validation, claim identity, support edges, projection activity,
    Qdrant projection, repair, and recall.
  - See memoryd-design.md §15, ADRs 002 and 008-011, and RFC 0003 §§5-8.
  - Success: unsupported semantic carriers never reach serving indexes, graph
    state, or theme assignment.

## 5. Vertical slice 4: Facts, profiles, and graph-backed trust

Idea: if Memoryd can promote validated semantic carriers into graph-backed
facts and profiles with contradiction, retraction, and purge semantics, it can
make recalled memory trustworthy enough for repeated agent use.

This slice adds the graph source of truth, promotion rules, contradiction
records, profile material, and workspace purge completeness. It also adds
Axinite source adapters once the canonical evidence and graph contracts are
stable.

### 5.1. Make Oxigraph the graph-shaped authority

This step answers whether the graph boundary can own facts, provenance,
temporal edges, contradictions, retractions, and theme lineage without leaking
into Qdrant payload conventions. See memoryd-design.md §8.1, ADR 001, and RFC
0002.

- [ ] 5.1.1. Implement the graph repository and named-graph workspace layout.
  - Requires 1.1.1, 1.1.2, 1.1.3, and 4.2.4.
  - Confirm the Oxigraph requirement and fallback policy as the entry decision
    for this slice, then create tenant-and-workspace graph namespaces for
    facts, provenance, retractions, themes, and temporal edges.
  - See memoryd-design.md §§5.4 and 8.1 and ADRs 001 and 006.
  - Success: graph writes and reads are scoped by tenant workspace and never
    require clients to address Oxigraph directly.
- [ ] 5.1.2. Implement projection classes, epistemic status, scope, and
  reconciliation metadata in graph state.
  - Requires 4.2.6 and 5.1.1.
  - Represent `episode`, `summary`, `concept`, `fact`, and `profile` links,
    plus `ClaimId`, `ClaimKind`, support-edge relations, `explicit`,
    `curated`, `deduced`, `hypothesized`, and `retracted` statuses.
  - See memoryd-design.md §8.2, RFC 0002 §§5-9, ADR 009, and ADR 010.
  - Success: graph reads can distinguish direct human assertions, curated
    writes, model hypotheses, deductions, and retractions.
- [ ] 5.1.3. Implement temporal edges and valid-time basis.
  - Requires 5.1.2.
  - Track observed time, valid time, temporal basis, precedes, overlaps, and
    supersedes edges.
  - See RFC 0003 §7 and memoryd-design.md §§8.1-8.2.
  - Success: temporal recall and explanation can show whether time came from
    metadata, explicit evidence, inference, or unknown basis.

### 5.2. Promote and reconcile claim-bearing memory

This step answers whether validated semantic carriers can become facts and
profiles without treating model guesses as equivalent to human or curated
evidence. See RFC 0002 and ADR 002.

- [ ] 5.2.1. Implement promotion rules for explicit, curated, hypothesized,
  deduced, and profile candidate material.
  - Requires 4.3.1 and 5.1.2.
  - Keep model-derived statements hypothesized unless trusted evidence,
    operator curation, validated support edges, or rule-backed deduction
    upgrades them.
  - See RFC 0002 §§5-8, memoryd-design.md §8.2, ADR 009, and ADR 010.
  - Success: fixture claims promote or remain weak according to their evidence
    source and status.
- [ ] 5.2.2. Implement contradiction records and automatic weak-claim
  retraction.
  - Requires 5.2.1.
  - Auto-retract weaker conflicting hypotheses or deductions when explicit
    evidence arrives, and require operator resolution for strong conflicts.
  - See RFC 0002 §9 and terms-of-reference.md §7.1.
  - Success: contradiction fixtures produce auditable state transitions and do
    not erase historical evidence.
- [ ] 5.2.3. Implement `ReadFacts`, `memory_profile`, and graph-backed
  `memory_explain`.
  - Requires 5.1.3 and 5.2.2.
  - Preserve read-only mode and require write scope for profile updates.
    Return claim IDs, claim kind, support edges, validity state, source health,
    and activity lineage where available.
  - See memoryd-design.md §§8.2, 8.3, and 11-12, RFC 0002 §§5-8, and ADRs
    008-011.
  - Success: clients can read facts and profile material with status,
    confidence, scope, and evidence refs.

### 5.3. Prove purge, retraction, and Axinite compatibility

This step answers whether the system can correct or delete memory across all
authoritative and serving stores, then bring Axinite in without changing the
core evidence model. See terms-of-reference.md §§7-8, memoryd-design.md §§6,
13, and 15.

- [ ] 5.3.1. Implement workspace purge across evidence, graph, Qdrant, and
  checkpoint state.
  - Requires 3.3.2 and 5.1.1.
  - Require high-privilege tenant-bound capability and explicit confirmation
    string.
  - Include source-health rows, claims, support edges, projection activities,
    recall audits, and future post-1.0 epistemic-health records in the purge
    plan.
  - See terms-of-reference.md §7.2, memoryd-design.md §§5.4, 7, 12-13, and
    15, ADRs 008-012, and RFC 0006.
  - Success: purge removes raw evidence, graph namespaces, Qdrant collections,
    and future checkpoint state for the target tenant workspace.
- [ ] 5.3.2. Implement Axinite conversation and workspace source adapters.
  - Requires 1.1.3, 2.2.2, 5.1.2, and 5.2.1.
  - Map Axinite conversations to canonical conversation deltas, messages to
    ordered events, and workspace documents or revisions to document-revision
    evidence.
  - See terms-of-reference.md §§5-6, memoryd-design.md §§6-6.1, ADR 007, and
    RFC 0001 §8.
  - Success: Axinite fixtures ingest without pretending to be Codex or Claude
    records.
- [ ] 5.3.3. Implement policy-gated Axinite projection sink in shadow mode.
  - Requires 5.2.3 and 5.3.2.
  - Confirm the Axinite write-back policy and loop-prevention contract as the
    entry decision for this slice. Write no Axinite document by default; emit
    proposed write-back records with provenance and loop-prevention metadata.
  - See memoryd-design.md §§6 and 16 and RFC 0001 §6.
  - Success: operators can inspect proposed Axinite write-back without
    triggering self-reinforcing projection loops.
- [ ] 5.3.4. Add an end-to-end purge and Axinite-compatibility suite.
  - Requires 5.3.1-5.3.3.
  - Cover graph facts, profiles, contradictions, Qdrant projections, Axinite
    source evidence, shadow write-back, tenant isolation, and purge
    completeness.
  - See memoryd-design.md §15 and terms-of-reference.md §§7.2 and 7.3.
  - Success: purge and Axinite ingestion remain correct across all stores and
    serving surfaces.
- [ ] 5.3.5. Add Corbusier request-context compatibility tests and adapter
  examples.
  - Requires 1.2.8, 5.1.1, and 5.3.1.
  - Map Corbusier tenant, user, session, correlation, and causation identifiers
    into `memoryd` request context, and prove two tenants with overlapping
    workspaces cannot observe, recall, repair, or purge each other's state.
  - See memoryd-design.md §5.4 and ADR 006.
  - Success: Corbusier integration examples exercise the same tenant-bound use
    cases as MCP, collector, and repair paths.
- [ ] 5.3.6. Implement the Corbusier conversation adapter in push and fixture
  modes.
  - Requires 1.1.3, 2.2.2, and 5.3.5.
  - Map Corbusier `RequestContext`, conversations, immutable messages,
    sequence numbers, roles, content parts, and message metadata into
    canonical conversation deltas.
  - See memoryd-design.md §6.1 and ADR 007.
  - Success: Corbusier fixtures ingest through
    `ConversationPushIngestPort`, share the same canonical delta as Axinite,
    Codex, Claude, and manual imports, and preserve tenant and sequence
    boundaries.

## 6. Vertical slice 5: Themes and hierarchical recall

Idea: if Memoryd can use Chutoro-backed themes to improve recall while keeping
theme identity, provenance, and expansion decisions inside `memoryd`, it can
scale from flat memory search to bounded context assembly without weakening
trust.

This slice adds the ThemeManager, Chutoro sessions, theme lineage, split and
merge shadowing, hierarchical recall profiles, and recall evaluation traces.

### 6.1. Bootstrap tenant-workspace theme management

This step answers whether accepted semantic carriers can be grouped into
navigation themes without making Chutoro authoritative for memory identity. See
memoryd-design.md §9, ADR 003, and RFC 0004.

- [ ] 6.1.1. Implement the `ThemeManager` domain service and durable theme
  records.
  - Requires 4.3.1 and 5.1.1.
  - Confirm the Chutoro checkpoint and theme-ID churn policy as the entry
    decision for this slice, then store stable theme IDs, membership edges,
    lineage, summary state, and tenant workspace scope.
  - See memoryd-design.md §§5.4 and 9, ADRs 003 and 006, and RFC 0004 §§4-5.
  - Success: theme state remains browseable and purgeable even if Chutoro
    checkpoints are missing.
- [ ] 6.1.2. Integrate Chutoro bootstrap clustering over accepted semantic
  carriers.
  - Requires 6.1.1 and 3.1.2.
  - Map Chutoro point indices to semantic-carrier IDs and cluster proposals to
    durable theme IDs within one tenant workspace.
  - See memoryd-design.md §§5.4 and 9, ADRs 003 and 006, and RFC 0004 §5.
  - Success: a tenant workspace crossing `bootstrap_min_semantics` receives
    theme proposals without changing semantic-carrier identity.
- [ ] 6.1.3. Implement theme summaries as navigation artefacts.
  - Requires 6.1.1 and 6.1.2.
  - Use Ollama where configured and keep summaries out of fact promotion.
  - See memoryd-design.md §§8.1 and 9 and RFC 0004 §§4 and 8.
  - Success: theme summaries can be recalled and explained without becoming
    evidence or facts.

### 6.2. Keep themes balanced as workspaces grow

This step answers whether theme grouping can evolve without destabilizing
recall traces or auditability. It informs when hierarchical recall can become
the default. See RFC 0004 and ADR 003.

- [ ] 6.2.1. Implement incremental carrier attach and singleton handling.
  - Requires 6.1.2.
  - Route new semantic carriers to nearby themes or create singleton themes
    according to policy.
  - See RFC 0004 §§4-5.
  - Success: new carriers update theme state without full workspace
    reclustering.
- [ ] 6.2.2. Implement split and merge proposal jobs in shadow mode.
  - Requires 6.2.1.
  - Apply cooldowns, size thresholds, cohesion checks, and dominant-theme ID
    preservation rules.
  - See RFC 0004 §§5-6 and ADR 003.
  - Success: split and merge proposals are auditable and can be accepted or
    rejected without losing semantic-carrier provenance.
- [ ] 6.2.3. Implement Chutoro checkpoint compaction and rebuild.
  - Requires 6.2.2.
  - Compact sessions when tombstones or drift exceed thresholds and rebuild
    from active semantic carriers.
  - See memoryd-design.md §§9 and 17 and RFC 0004 §§5-7.
  - Success: deleting checkpoints affects performance but not durable theme
    membership or recall correctness.

### 6.3. Deliver hierarchical recall profiles

This step answers whether themes and semantic carriers improve recall enough to
justify additional expansion complexity. It informs default profile choice and
evaluation policy. See memoryd-design.md §10, ADR 004, and RFC 0005.

- [ ] 6.3.1. Implement the proxy expansion gate and `cheap_v2` recall profile.
  - Requires 5.2.3 and 6.1.3.
  - Score novelty, support density, temporal fit, reinforcement, and token
    cost with explicit reason codes.
  - See memoryd-design.md §10, ADR 004, and RFC 0005 §§5-7.
  - Success: hierarchical recall works without a judge model and exposes
    expansion decisions in the selection trace.
- [ ] 6.3.2. Implement `hierarchical_v2` context assembly.
  - Requires 6.3.1 and 6.2.2.
  - Select profile and fact material, theme summaries, semantic carriers,
    episodes, and optional raw-message blocks within a token budget.
  - See memoryd-design.md §10 and RFC 0005 §§5-7.
  - Success: returned context blocks remain bounded, ordered, and explainable
    by projection class and evidence reference.
- [ ] 6.3.3. Implement optional model-assisted gating and `evidence_v2`.
  - Requires 6.3.1 and a configured Ollama judge model.
  - Record disagreement between proxy and model-assisted gates for shadow
    evaluation.
  - See ADR 004 and RFC 0005 §§5 and 8.
  - Success: deployments can enable model-assisted expansion per workspace
    without making it mandatory for recall.
- [ ] 6.3.4. Add a combinatorial recall and mode-coverage suite.
  - Requires 6.3.1-6.3.3.
  - Cover provider, daemon mode, recall profile, read-only mode, fallback
    reason, purge state, and stale-theme state combinations.
  - See memoryd-design.md §15 and RFC 0005 §§7-8.
  - Success: every recall profile has at least one end-to-end path, and each
    fallback mode returns a stable reason code.

## 7. Vertical slice 6: Active operation and release hardening

Idea: if Memoryd can operate in active mode with bounded resource use,
inspectable repair paths, and documentation that matches implemented behaviour,
the project can move from design prototype to usable local daemon.

This slice hardens the already-delivered evidence, recall, graph, and theme
surfaces. It focuses on active-mode operation, repair, documentation, and
release packaging rather than adding new memory semantics.

### 7.1. Promote shadow paths into active operation

This step answers whether projection, recall, and theme paths can run
continuously without surprising the operator. It informs release readiness and
default configuration. See memoryd-design.md §§14-16.

- [ ] 7.1.1. Implement daemon mode transitions for `disabled`, `observe`,
  `project_shadow`, `recall_shadow`, and `active`.
  - Requires phases 2-6.
  - Gate projection writes, recall defaults, theme jobs, and write tools by
    mode.
  - See memoryd-design.md §§14-16.
  - Success: each mode has explicit behaviour, health output, and regression
    coverage for disabled capabilities.
- [ ] 7.1.2. Implement background job scheduling, backpressure, and retry
  limits.
  - Requires 7.1.1.
  - Cover ingest, finalization, extraction, projection repair, re-embedding,
    theme refresh, Chutoro compaction, and consolidation jobs.
  - Enforce maximum concurrent projection jobs, maximum catch-up batch size,
    pause intervals between catch-up batches, retry limits, and backlog
    health thresholds before `active` mode can be the default.
  - See memoryd-design.md §§8, 9, 12, and 15.
  - Success: active mode can fall behind during an Ollama or Qdrant outage,
    recover in bounded batches, and report lag without unbounded task growth
    or synchronous queue draining.
- [ ] 7.1.3. Implement operator-visible repair commands.
  - Requires 7.1.2.
  - Provide commands to replay evidence, rebuild Qdrant collections, rebuild
    graph projections from evidence and projection activities where safe,
    compact themes, inspect failed jobs, and reconcile orphaned projection
    state after restart.
  - See memoryd-design.md §§8.1, 9, 12, and 15.
  - Success: common projection failures can be repaired without direct store
    manipulation.

### 7.2. Make release packaging and documentation match reality

This step answers whether the project can be installed, evaluated, and
contributed to using documented commands. It informs the first public release
candidate. See README.md, users-guide.md, developers-guide.md, and
memoryd-design.md §15.

- [ ] 7.2.1. Implement installation and packaging metadata for all public
  binaries.
  - Requires 7.1.1.
  - Align Cargo metadata, release assets, `cargo binstall` expectations, and
    documented binary names.
  - See README.md, docs/users-guide.md, and Cargo.toml.
  - Success: a release asset can install `memoryd`, `memoryd-collector`, and
    `memoryd-mcp` with documented commands.
- [ ] 7.2.2. Update user documentation for evidence capture, flat recall,
  hierarchical recall, purge, and Axinite compatibility.
  - Requires phases 2-6.
  - See docs/contents.md, docs/users-guide.md, docs/memoryd-design.md, and
    terms-of-reference.md §7.
  - Success: user-facing documentation describes implemented behaviour,
    including local default tenant and Corbusier tenant mode, not design-only
    capability.
- [ ] 7.2.3. Update developer documentation for crate boundaries, fixtures,
  adapters, graph state, Qdrant projections, and Chutoro checkpoints.
  - Requires phases 2-6.
  - See docs/developers-guide.md, docs/repository-layout.md,
    memoryd-design.md §§5.3-15, and ADR 005.
  - Success: a contributor can add a provider adapter, driven adapter, or
    projection path using documented port contracts, dependency rules, tenant
    request context, and fixture expectations.
- [ ] 7.2.4. Add release-readiness end-to-end validation.
  - Requires 7.2.1-7.2.3.
  - Cover local install, first-run config, observe-mode ingest, curated store,
    flat recall, hierarchical recall, tenant isolation, health, repair, and
    purge.
  - See memoryd-design.md §15 and terms-of-reference.md §7.
  - Success: the release gate exercises the same user journeys documented in
    the README and users' guide.

## 8. Deferred extensions after the core v1 promise

Idea: if the core v1 promise is already trustworthy and boring to operate, the
project can evaluate broader extensions on product value instead of letting
them destabilize local-first memory, provenance, and recall.

This phase collects design-adjacent work that is explicitly out of scope for
the core roadmap or depends on evidence from earlier phases. These items should
not block the v1 path.

### 8.1. Evaluate ambient memory injection

This step answers whether push-style context injection can be made safe enough
to complement pull-based MCP recall. See terms-of-reference.md §6.2 and
memoryd-design.md §2.2.

- [ ] 8.1.1. Decide whether ambient injection graduates from deferred scope.
  - Requires phase 7.
  - Compare explicit MCP pull recall against hook-based or client-driven
    context injection with consent, audit, and workspace policy.
  - See terms-of-reference.md §6.2 and memoryd-design.md §2.2.
  - Success: one ADR either rejects ambient injection for the next release or
    defines strict consent and safety requirements.

### 8.2. Evaluate hosted or fleet operation

This step answers whether organization-wide memory observability belongs in the
product after the local-first daemon and Corbusier-compatible tenant isolation
are stable. See terms-of-reference.md §§4 and 6.2.

- [ ] 8.2.1. Decide whether hosted analytics or tenant lifecycle administration
  is a separate product.
  - Requires phase 7.
  - Preserve local-first defaults and avoid weakening workspace purge or
    privacy guarantees.
  - See terms-of-reference.md §§4 and 6.2 and memoryd-design.md §2.2.
  - Success: hosted or fleet scope is either deferred explicitly or split into
    a separate design document without reopening v1 tenant-isolation
    guarantees.

### 8.3. Evaluate alternative dependency profiles

This step answers whether smaller deployments can keep useful memory behaviour
without the full Qdrant, Ollama, Oxigraph, and Chutoro capability set. See
terms-of-reference.md §§8.2-8.3 and memoryd-design.md §17.

- [ ] 8.3.1. Decide whether a dependency-light profile is worth supporting.
  - Requires phase 7.
  - Compare local setup complexity against lost provenance, graph, theme, and
    recall capabilities.
  - See terms-of-reference.md §§8.2-8.3, memoryd-design.md §17, ADR 001, ADR
    003, and ADR 004.
  - Success: one ADR defines any supported reduced profile and the exact
    capabilities it defers.

### 8.4. Evaluate post-1.0 epistemic health

This step answers whether the pre-1.0 epistemic substrate is sufficient to
support Axinite v1.2 claim validity, omission observability, empirical
hypothesis testing, falsification, semiring-shaped provenance, and outcome
learning without moving agentic judgement into `memoryd`. See RFC 0006 and ADRs
008-012.

- [ ] 8.4.1. Decide whether the claim graph and provenance-expression layer
  graduates from proposed scope.
  - Requires phase 7.
  - Use v1 claim IDs, support edges, source health, projection activities, and
    recall audits to backfill sample claim graph records and evaluate
    semiring-shaped provenance facets.
  - See memoryd-design.md §§8 and 10, ADRs 008-012, and RFC 0006 §§4-7.
  - Success: one accepted RFC or ADR either adopts claim graphs for the next
    release or records why v1 support edges remain sufficient.
- [ ] 8.4.2. Decide whether coverage expectations and omission alerts graduate
  from proposed scope.
  - Requires 8.4.1.
  - Evaluate source-health records against synthetic missing-source and
    missing-claim-class fixtures.
  - See ADR 008 and RFC 0006 §§7 and 12.
  - Success: one accepted design records the coverage expectation shape,
    alert-severity policy, and tenant-scoped reporting surface.
- [ ] 8.4.3. Decide whether hypothesis, experiment, and falsification records
  belong in `memoryd`.
  - Requires 8.4.1.
  - Keep experiment execution, causal judgement, and recommendation generation
    in Axinite or another agentic layer; evaluate only the durable record and
    lifecycle substrate.
  - See ADRs 009-011 and RFC 0006 §§8 and 12.
  - Success: a follow-up design either adopts substrate records for
    hypotheses, experiment runs, and refuter results or keeps them outside
    `memoryd`.
- [ ] 8.4.4. Decide whether decision, outcome, and uptake records belong in
  `memoryd`.
  - Requires 8.4.1.
  - Evaluate whether recommendation, acceptance, rejection, observation window,
    outcome, and uptake records improve recall and explanation without
    treating user acceptance as truth.
  - See ADR 012 and RFC 0006 §§9 and 12.
  - Success: a follow-up design either adopts outcome-learning substrate
    records or explicitly leaves outcome modelling to Axinite.
