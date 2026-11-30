# Memoryd design

- **Status:** Draft v0.1.
- **Scope:** Standalone local `memoryd` daemon, collector sidecar, MCP front
  end, provider adapters, evidence model, projection pipeline, recall path, and
  storage boundaries.
- **Audience:** Implementers, design reviewers, Axinite integrators, and
  operators running local coding-agent memory infrastructure.
- **Companion documents:** `docs/terms-of-reference.md`,
  `docs/rfcs/rfc-0001-standalone-evidence-inbox.md`,
  `docs/rfcs/rfc-0002-projection-tiers-and-promotion-rules.md`,
  `docs/rfcs/rfc-0003-hierarchical-materialization.md`,
  `docs/rfcs/rfc-0004-theme-detection-and-rebalancing.md`,
  `docs/rfcs/rfc-0005-hierarchical-recall.md`,
  `docs/adrs/adr-0001-qdrant-is-a-serving-index.md`,
  `docs/adrs/adr-0002-dual-path-semantic-extraction.md`,
  `docs/adrs/adr-0003-memoryd-owns-theme-management.md`,
  `docs/adrs/adr-0004-dual-mode-recall-gating.md`,
  `docs/adrs/adr-0005-hexagonal-architecture-boundary.md`,
  `docs/adrs/adr-0006-tenant-isolation-and-corbusier-context.md`,
  `docs/adrs/adr-0007-standard-conversation-ingestion-port.md`,
  `docs/adrs/adr-0008-source-health-and-coverage-foundation.md`,
  `docs/adrs/adr-0009-claim-identity-and-interpretive-kind.md`,
  `docs/adrs/adr-0010-typed-support-edges.md`,
  `docs/adrs/adr-0011-projection-activity-lineage.md`,
  `docs/adrs/adr-0012-durable-recall-audits.md`, and
  `docs/rfcs/rfc-0006-epistemic-health-empiricism-falsification-and-semirings.md`.
- **Last substantive revision:** 2026-11-30.

## 1. Problem statement

`memoryd` turns coding-agent session history into durable, local,
evidence-backed memory. Codex CLI, Claude Code, Axinite, and manual imports all
produce useful records, but their native formats are tool-specific and mix
human assertions, assistant guesses, tool calls, tool output, file edits,
errors, and compaction summaries. A standalone service must preserve those
records as evidence, derive memory artefacts with explicit provenance, and
serve bounded recall context without making Qdrant or model output the source
of truth.

The design imports the Axinite `memoryd` RFC set, then changes the ingestion
boundary. Axinite’s original design consumes a transactional PostgreSQL outbox
written inside IronClaw’s persistence transactions.[^1] Standalone `memoryd`
cannot assume external tools share that database. It replaces the single
Axinite outbox with a local evidence inbox fed by provider adapters, while
retaining Axinite’s projection taxonomy, provenance rules, Qdrant/Oxigraph
split, Chutoro theme boundary, and hierarchical recall model.[^2][^3][^4][^5]

## 2. Design goals and non-goals

### 2.1 Goals

- Ingest Codex CLI rollout logs, Claude Code hook and transcript data, Axinite
  conversations, Axinite workspace documents, and manual imports through
  provider adapters.
- Normalize provider records into a canonical evidence model before projection.
- Preserve evidence references from every retrievable semantic artefact back to
  source sessions, ordinals, byte ranges, hashes, and provider metadata.
- Keep Qdrant as a serving index, Oxigraph as graph-shaped provenance and fact
  authority, and the evidence store as raw-event authority.
- Use Ollama for local embeddings, summarization, structured extraction, and
  optional judge-model recall gating.
- Use Chutoro for clustering proposals over accepted semantic carriers while
  keeping durable theme identity inside `memoryd`.
- Expose an MCP front end shaped like Dear Diary’s ergonomic server, but route
  every operation through `memoryd` instead of exposing Qdrant directly.[^6]
- Keep Axinite usable as a first-class provider and optional projection sink.
- Support Corbusier-compatible tenant isolation through authenticated request
  context, tenant-scoped workspaces, tenant-aware storage, tenant-scoped
  serving indexes, tenant-scoped graph namespaces, and tenant-scoped Chutoro
  checkpoints.
- Define a standard conversation ingestion port that supports structured
  Corbusier and Axinite sources, filesystem-backed Codex and Claude workers,
  and manual imports through source-specific adapters.
- Provide an early minimum useful deployment that can deliver curated memory
  and flat recall before graph promotion, themes, or hierarchical recall are
  active.
- Model source health, stable claim identity, interpretive claim kind, typed
  support edges, projection activity lineage, and optional durable recall
  audits as pre-1.0 substrate capabilities.

### 2.2 Non-goals

- `memoryd` does not generate final answers. It returns context packs and
  provenance for clients to use.
- `memoryd` does not write into Codex CLI or Claude Code transcript files.
- `memoryd` does not inject memory ambiently into every agent session by
  default.
- `memoryd` does not expose arbitrary file reads through MCP.
- `memoryd` does not make Chutoro cluster labels durable theme IDs.
- `memoryd` does not infer causality, run experiments, or model organizational
  uptake in the v1 design. RFC 0006 defines the post-1.0 substrate for those
  Axinite v1.2 experiments.
- `memoryd` does not attempt hosted, organization-wide analytics, billing,
  central compliance reporting, or tenant lifecycle administration in this
  design. Tenant isolation for Corbusier-compatible callers is in scope; a
  hosted control plane is not.

### 2.3 Minimum useful deployment

The first public value milestone is release 0.1: a local daemon, SQLite as the
default local evidence store under the ADR 013 joint SQLite/PostgreSQL policy,
Qdrant serving index, Ollama embedding provider, curated memory writes,
`flat_v1` recall, session browsing, health, redaction, tenant scoping, and
purge safeguards. This deployment requires only:

- `memoryd`;
- `memoryd-mcp`;
- the SQLite evidence store;
- Qdrant;
- Ollama.

`memoryd-collector` becomes part of release 0.1 when Codex and Claude observe
mode is enabled. Oxigraph and Chutoro remain part of the target v1 capability
set, but release 0.1 may run without them by limiting itself to curated memory,
evidence-backed manual records, flat vector recall, retraction, explanation,
and rebuildable Qdrant projections. In that mode, `memoryd` must not claim
graph-backed facts, contradiction handling, profile promotion, theme recall, or
hierarchical recall are available.

Release 0.1 exposes exactly the seven MCP tools accepted in
[ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md): `memory_store`,
`memory_recall`, `memory_retract`, `memory_sessions`, `memory_import_session`,
`memory_explain`, and `memory_health`. `memory_profile` is not part of release
0.1; it arrives with graph-backed profile promotion in roadmap 5.2.3.

This is a deployment profile, not a different architecture. Qdrant remains a
serving index, not memory truth. The evidence inbox remains authoritative for
curated memory and projection repair. When Oxigraph is later enabled, graph
facts and provenance are built from stored evidence and projection activity
rather than imported from Qdrant payloads.

### 2.4 Alternatives considered

The strongest simpler alternative is an enriched Dear Diary shape: one Rust MCP
binary backed by SQLite and Qdrant, plus redaction and evidence-reference
payloads. It would ship faster and prove whether transcript-derived memory is
useful. It would not preserve Axinite-compatible provenance, graph-backed
contradiction and retraction semantics, tenant-aware projection repair,
Chutoro-backed theme navigation, or the post-1.0 epistemic-health substrate.

The selected design keeps the richer daemon architecture because Axinite and
Corbusier compatibility require more than direct vector storage. The roadmap
therefore borrows the alternative's useful constraint: phase 3 is a release 0.1
checkpoint that must provide Dear Diary-equivalent value through the daemon
before the graph and theme layers become blocking.

## 3. Research summary

| Source                           | Finding                                                                                                                                                                      | Design consequence                                                                                                                                  |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Axinite RFC 0007                 | The original sidecar uses local Rust, UDS RPC, capability scopes, Ollama, Qdrant, Oxigraph, and a transactional outbox.                                                      | Preserve the processing and trust model, but replace the producer boundary with provider adapters and a local evidence inbox.                       |
| Axinite RFC 0014                 | Trustworthy recall needs projection classes, epistemic status, observer/subject scope, promotion, contradiction handling, and reconciliation metadata.                       | Keep these semantics as the standalone memory contract.                                                                                             |
| Axinite RFC 0015                 | Raw evidence, episodes, semantic carriers, and themes are separate hierarchy levels; themes are not truth claims.                                                            | Build an additive projection pipeline with support-reference validation before recall.                                                              |
| Axinite RFCs 0016 and 0017       | Chutoro-backed themes and hierarchical recall improve navigation only if provenance and projection classes remain visible.                                                   | Add theme management and recall profiles after evidence capture and flat recall work.                                                               |
| Axinite ADRs 003-005             | Theme identity belongs in `memoryd`; semantic extraction needs dual paths; recall expansion needs proxy and optional model-assisted gating.                                  | Import these decisions as standalone ADRs with provider-adapter wording.                                                                            |
| Dear Diary                       | A small Rust MCP server can expose simple store, find, and deprecate tools over Qdrant with read-only gates.                                                                 | Reuse the ergonomic MCP shape, but replace direct Qdrant operations with `memoryd` RPC calls.                                                       |
| Chutoro                          | Chutoro implements FISHDBC with HNSW, arbitrary `DataSource` metrics, sessions, and snapshots.                                                                               | Use Chutoro as a cluster proposal engine over semantic-carrier vectors, not as memory policy.                                                       |
| Axinite v1.2 epistemic proposals | Claim validity, omission observability, causal hypotheses, and outcome learning need a memory substrate, but not agentic judgement inside `memoryd`.                         | Add source health, claim identity, support edges, projection activity, and recall audits before v1; defer claim graphs and experiments to RFC 0006. |
| Corbusier tenant context         | Corbusier carries tenant, correlation, causation, user, and session identifiers in `RequestContext`, and plans PostgreSQL RLS through transaction-local tenant settings.[^9] | Make tenant context part of every tenant-owned use case and port, rather than optional metadata.                                                    |
| Corbusier conversations          | Corbusier stores conversations as append-only message sequences behind request-context-aware repositories.[^15]                                                              | Map Corbusier messages into canonical conversation deltas without losing tenant, sequence, role, content, or message metadata.                      |
| Axinite conversations            | Axinite stores conversations with channel, user, thread, metadata, message role, content, and timestamps.[^16]                                                               | Map Axinite conversations through a dedicated adapter rather than making Axinite impersonate Codex or Claude.                                       |
| PostgreSQL RLS                   | Row security policies restrict rows returned or modified, default to deny without policies, and can use session or transaction settings for tenant identity.[^10][^11]       | PostgreSQL adapters should combine application scoping with database-enforced tenant policies.                                                      |
| Qdrant multitenancy              | Qdrant recommends shared collections with tenant payload filters and tenant keyword indexes for high-cardinality multitenancy.[^12]                                          | Support payload-partitioned collections as a hosted strategy, while keeping mandatory daemon-injected tenant filters.                               |
| OWASP multitenancy               | Tenant context should be established early, bound to authenticated identity, propagated through layers, and audited with tenant-aware resource checks.[^13]                  | Derive tenant context before application use cases run and audit all tenant-owned access decisions.                                                 |
| RDF named graphs                 | RDF datasets contain named graphs that can keep graph contents separately addressable.[^14]                                                                                  | Scope Oxigraph graph names by tenant and workspace.                                                                                                 |
| Claude Code hooks                | Hooks provide lifecycle events, command hooks receive JSON on standard input, async hooks cannot block, and command hooks run with the user's permissions.[^7]               | Treat hooks as wake-up signals and source metadata, not as trusted long-running ingestion workers.                                                  |
| MCP specification                | MCP uses JSON-RPC 2.0, server tools/resources/prompts, capability negotiation, and explicit security guidance around consent and data access.[^8]                            | Keep MCP tools narrow, read-only mode explicit, and write or purge operations capability-gated.                                                     |

_Table 1: Research findings that shape the standalone design._

## 4. Terminology

| Term                | Definition                                                                                                                                |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Provider adapter    | Component that converts one producer’s native records into canonical `memoryd` evidence events.                                           |
| Evidence inbox      | Durable local store for source sessions, cursors, raw events, raw spans, ingest jobs, projection sync state, and audit history.           |
| Evidence event      | Canonical record of an observed provider event, such as a user message, assistant message, tool call, compaction, approval, or file edit. |
| Evidence reference  | Stable pointer to source path, line or byte range, provider session, event ordinal, and content hash.                                     |
| Source health       | Tenant-scoped status for a configured source, including freshness, parse state, accessibility, lag, and last error.                       |
| Source observation  | Bounded report of one attempted source check, ordered within a source generation and health epoch.                                        |
| Health epoch        | Health-only ownership interval for one source; changing observer or re-enabling the source advances it and fences old reports.            |
| Episode             | Bounded chronological memory unit materialized from raw evidence.                                                                         |
| Semantic carrier    | Validated statement distilled from one or more episodes or document spans and used to support facts, concepts, profiles, or themes.       |
| Claim               | Stable claim-bearing memory object with a canonical statement, claim kind, epistemic status, validity state, and support edges.           |
| Claim kind          | Interpretive role for a claim, such as observation, instruction, hypothesis, causal candidate, preference, or profile trait.              |
| Support edge        | Typed relation between a claim and evidence, another claim, or a derivation activity, with validation and lifecycle state.                |
| Projection activity | Derivation record linking input artefacts to output artefacts for extraction, validation, embedding, promotion, repair, or audit.         |
| Projection          | Derived artefact or serving record written from evidence, such as an episode summary, fact, graph edge, Qdrant payload, or theme.         |
| Theme               | Durable navigation grouping over accepted semantic carriers. A theme is not evidence and is not a fact.                                   |
| Recall context pack | Bounded response containing context blocks, projection classes, epistemic status, confidence, evidence references, and selection trace.   |
| Recall audit record | Optional durable, bounded record of a recall run, selected and rejected candidates, filters, fallback reason, and source-health summary.  |
| Tenant              | Authority boundary for evidence, projections, recall, graph state, vector indexes, themes, audit records, and purge.                      |
| Request context     | Authenticated invocation context carrying tenant, principal, session, correlation, and optional causation identifiers.                    |
| Conversation delta  | Canonical batch of conversation metadata, ordered events, evidence references, cursor metadata, and lifecycle changes sent to ingestion.  |
| Driving adapter     | Edge component that invokes a use case, such as CLI, MCP, provider collector, scheduled job, hook handler, or debug HTTP.                 |
| Driven adapter      | Edge component that implements a domain-owned port, such as persistence, Qdrant, Ollama, Oxigraph, Chutoro, clock, or audit output.       |
| Port                | Domain-owned trait that describes a capability the application needs, using domain types rather than infrastructure types.                |

_Table 2: Normative terminology._

## 5. System architecture

Standalone `memoryd` uses a provider-adapter pipeline. Producers remain
external. The collector and provider adapters read configured sources and send
canonical evidence to the daemon. The daemon owns evidence persistence,
projection, graph state, serving indexes, themes, and recall. The MCP server is
a front end over daemon RPC.

```mermaid
flowchart LR
    Codex[Codex CLI rollout JSONL]
    Claude[Claude Code hooks and transcripts]
    Axinite[Axinite adapters]
    Manual[Manual imports]

    Collector[memoryd-collector]
    Daemon[memoryd daemon]
    MCP[memoryd-mcp]

    Inbox[(Evidence inbox)]
    Graph[(Oxigraph)]
    Vector[(Qdrant)]
    Models[Ollama]
    Cluster[Chutoro]

    Codex --> Collector
    Claude --> Collector
    Axinite --> Collector
    Manual --> Collector
    Collector -->|UDS or loopback ingest RPC| Daemon
    MCP -->|UDS or loopback client RPC| Daemon
    Daemon --> Inbox
    Daemon --> Graph
    Daemon --> Vector
    Daemon --> Models
    Daemon --> Cluster
```

_Figure 1: Standalone `memoryd` process and storage topology._

### 5.1 Process boundaries

`memoryd-collector` owns provider discovery, file cursors, hook handling, and
redaction before ingest. It does not project memory and does not talk to
Qdrant, Oxigraph, Ollama, or Chutoro.

The collector lifecycle is long-running sidecar by default. It maintains source
cursors, watches or polls configured provider roots, accepts fast Claude hook
wake-ups, batches discovered deltas, and submits them to the daemon over the
ingest RPC. Periodic one-shot mode is permitted for debugging, explicit
imports, and constrained systems, but it is not the default user-facing model.
Command hooks are doorbells only: they record provider metadata, wake the
sidecar, and exit without projection, summarization, Qdrant writes, or graph
work.

`memoryd` owns durable evidence storage, jobs, projection, reconciliation,
security policy, Qdrant updates, Oxigraph graph writes, Ollama calls, Chutoro
theme operations, and recall.

`memoryd-mcp` exposes MCP tools to clients. It stays thin: it validates MCP
requests, applies read-only mode, requests a scoped daemon token, calls the
daemon, and formats tool responses.

### 5.2 Trust boundaries

Provider logs, hook payloads, transcript text, tool outputs, and manual imports
are untrusted input. The collector redacts and hashes before sending evidence
to the daemon. The daemon validates every support reference emitted by a model
or extractor before a semantic carrier becomes retrievable.

MCP clients are untrusted callers with scoped capabilities. Read-only mode
permits recall, explanation, session listing, and health. It disables curated
writes, imports, retractions, profile updates, and purge.

Qdrant, Ollama, and Oxigraph are local dependencies. Qdrant and Ollama may use
loopback network ports, but Oxigraph remains embedded and private. The daemon
is the only component allowed to write serving indexes, graph state, or
projection state.

### 5.3 Hexagonal dependency rule

`memoryd` follows hexagonal architecture. The domain and application layers own
the memory language and the port traits. Adapters implement those ports or
translate external calls into application commands. Dependencies point inward:
domain code must not import provider parser types, storage clients, model
software development kits (SDKs), clustering SDKs, UDS transport types, HTTP
types, or MCP runtime types.

The intended module boundary is:

| Layer       | Owns                                                                                                                                                                                   | Must not own                                                                                                                    |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Domain      | Workspaces, sources, evidence, claims, support edges, episodes, semantic carriers, facts, profiles, themes, retractions, recall context packs, recall audits, and pure domain services | Filesystem watching, SQL, Qdrant, Oxigraph, Ollama, Chutoro, MCP, UDS, HTTP, or process config                                  |
| Application | Use cases such as ingest, finalize, recall, read facts, store curated memory, retract, import, list sessions, source health, durable recall audit, health, and purge                   | Concrete adapter construction or infrastructure-specific request and response types                                             |
| Adapters    | Provider parsing, persistence drivers, Qdrant, Ollama, Oxigraph, Chutoro, MCP, CLI, UDS, loopback HTTP, and filesystem integration                                                     | Memory policy, claim validity, support validation, promotion rules, contradiction handling, theme identity, or recall selection |
| Composition | Binary entrypoints, configuration loading, dependency injection, feature wiring, and runtime lifecycle                                                                                 | Domain decisions beyond selecting configured adapter implementations                                                            |

_Table 3: Hexagonal ownership boundaries._

Domain-owned driven ports include evidence repositories, source-health
repositories, claim repositories, support-edge repositories, graph
repositories, vector indexes, embedding providers, extraction providers,
clustering providers, recall-audit repositories, audit sinks, clocks,
identifier generation, and policy stores. Driving adapters include CLI
commands, MCP tools, provider collector loops, collector hook commands,
file-watch wake-ups, scheduled jobs, and debug loopback HTTP handlers.

Port definitions follow a port-budget discipline. A port graduates into a
public domain crate API only when it serves at least two distinct adapters, two
distinct use cases, or one use case with a clear second adapter scheduled in
the roadmap. A boundary that only separates one adapter from one use case may
begin as an internal module until the second pressure arrives. This discipline
keeps the dependency rule without turning early implementation into interface
theatre. Internal visibility never permits a second delta definition or a
source-specific ingestion contract in another crate.

The conversation-ingestion boundaries apply the budget as follows. The port
ledger itself is recorded in
[ADR 005](adrs/adr-0005-hexagonal-architecture-boundary.md).

- `ConversationPushIngestPort` is public: it is designed to serve Corbusier,
  the Axinite transactional outbox, and the manual/MCP import surface.
- `ConversationSourcePort` is public: it is designed to serve Codex rollout,
  Claude transcript, and Axinite pull-mode source adapters.
- `CollectedConversationIngestPort` is an internal workspace implementation
  contract: `memoryd-collector` is its single driving adapter. It remains a
  required logical boundary because it carries collector trust, batch
  sequencing, and cursor preconditions that the push command must not accept.
  It graduates only when a second adapter, a second use case, or a
  roadmap-scheduled second adapter arrives; no adapter is invented to satisfy
  the budget.

Collector orchestration belongs to an application service wired at the
collector composition root. That service invokes injected
`ConversationSourcePort` implementations and the collected-ingestion command;
it does not reach a concrete adapter or daemon client directly. The domain owns
the shared port contracts, and the application owns the two ingest use cases.

Adapters never call one another directly. For example, the Claude Code adapter
does not write Qdrant; it emits evidence through the ingest use case. The MCP
adapter does not read Oxigraph or Qdrant; it calls recall or read use cases.
The theme adapter around Chutoro never decides durable theme identity; the
domain `ThemeManager` does.

The dependency rule must be enforced by a Rust-native architecture lint once
the crate spine exists. The intended shape follows existing local Rust prior
art: Wildside uses a repo-local `tools/architecture-lint` crate, `syn` path
collection, and behaviour scenarios to reject wrong-layer imports; Corbusier
uses domain-oriented modules where bounded contexts expose domain, ports,
services, and adapters deliberately. Memoryd should combine both ideas:
Cargo-metadata graph checks for forbidden crate dependencies, and source-path
checks for direct infrastructure SDK imports or intra-crate module leaks during
incremental extraction.

### 5.4 Tenant isolation boundary

Tenant isolation is part of the domain and application contract, not an adapter
afterthought. Every tenant-owned use case receives a `RequestContext` carrying
`TenantId`, principal or user ID, session ID, correlation ID, and optional
causation ID. Driving adapters derive that context from authenticated daemon
capability tokens, Corbusier request context, MCP configuration, scheduled-job
state, or the configured local default before invoking application services.
Untrusted request fields may narrow filters, but they do not establish tenant
identity.

The driving boundary resolves the complete context — tenant, principal or
service identity, session, correlation, optional causation, and authorized
workspace scope — before application logic runs. The configured local tenant is
selected only by an explicit local deployment mode; missing Corbusier
credentials are an authentication failure, not a fallback trigger. The resolved
context is immutable for the operation, and worker jobs carry it through
retries, storage calls, and audit events.

Canonical scope fields describe provenance and must agree with the resolved
context. A disagreement is a typed rejection, never an instruction to replace
the context. Allowed-workspace hints cannot broaden authenticated permissions.
[ADR 006](adrs/adr-0006-tenant-isolation-and-corbusier-context.md) records the
authority matrix and the permitted effect of each input.

Workspace identity is scoped by tenant. The normative identity boundary is
`(tenant_id, workspace_id)`. A repository-derived workspace ID is not globally
authoritative without the tenant that owns it. Local single-user mode uses a
stable default local tenant, so local-first deployments exercise the same
tenant-aware code paths as Corbusier mode.

Repository workspaces derive from the normalized Git origin URL, a hash of the
local repository root path, and an optional configured profile name. Non-Git
workspaces derive from a hash of the canonical configured root path and profile
name. Operators may define explicit workspace aliases or overrides in
configuration. If derivation detects a collision inside one tenant, ingestion
must fail with an auditable collision diagnostic rather than merging evidence.
[ADR 015](adrs/adr-0015-local-safety-defaults.md) records the derivation
contract in detail: a versioned, length-prefixed descriptor, the origin
normalization rules, the separate Git and non-Git tags, the digest and
canonical-root binding that registration persists, and the explicit descriptor
join that an intentional merge requires. Because full origin and root-path
fidelity is part of identity, a root move, a different worktree, or a change to
the normalized origin yields a new workspace rather than silently reusing an
existing one. Changing the raw origin without changing its normalized identity
— rotating HTTP credentials, which normalization omits — does not.

Driven adapters enforce tenant context using the strongest mechanism available
for their store:

- persistence adapters carry `tenant_id` in tenant-owned rows and composite
  keys;
- PostgreSQL adapters set a transaction-local tenant setting and enable RLS for
  tenant-owned tables;
- Qdrant adapters inject tenant and workspace filters on every upsert, search,
  delete, and repair operation;
- Oxigraph adapters address only tenant-and-workspace named graphs;
- Chutoro adapters load only tenant-and-workspace sessions and checkpoints.

Enforcement stays in the adapters. Only the SQL evidence-store contract gates
the first implementation. This design does not fix a Qdrant collection layout
or an Oxigraph or Chutoro operational strategy; those remain deferred to
roadmap 3.1, 5.1, and 6.1, and their isolation requirements bind when those
slices implement them. Acceptance of
[ADR 006](adrs/adr-0006-tenant-isolation-and-corbusier-context.md) ratifies the
isolation invariants, not those layouts.

The same boundary applies to observability and error handling. Audit records
carry tenant context. Metrics labels must avoid unbounded tenant names or raw
IDs unless explicitly approved. Cross-tenant read attempts should fail as
denied or not found without revealing whether the target object exists in a
different tenant.

## 6. Provider adapters

Push provider adapters drive the ingest use case; source-reader adapters are
driven by collector orchestration, which invokes the collected-ingestion
command. They sit above native provider storage and below semantic projection.
They must not leak provider-specific event shapes into the core pipeline or
write to driven adapters such as persistence, Qdrant, Oxigraph, Ollama, or
Chutoro directly.

```mermaid
flowchart TB
    Native[Provider-native records]
    Adapter[Provider adapter]
    Evidence[Canonical evidence events]
    Pipeline[memoryd projection pipeline]

    Native --> Adapter
    Adapter --> Evidence
    Evidence --> Pipeline
```

_Figure 2: Adapter boundary between provider records and memory projection._

### 6.1 Standard conversation ingestion ports

Conversation ingestion has one canonical delta type, two daemon-facing
application commands, and one standard source-reader contract.

`IngestConversationPush` is the authenticated push command. Corbusier, Axinite
transactional outboxes, and MCP/manual import surfaces use it when the caller
already owns a trustworthy request context and can submit one logical
conversation delta. It requires a capability token with `memory.ingest` and
uses caller-supplied request, correlation, causation, and workspace context.

`SubmitCollectedConversationBatch` is the worker-originated command. The
collector sidecar uses it after discovering, tailing, redacting, and
normalizing Codex, Claude, Axinite pull-mode, or other source records. It
requires a collector token with `memory.ingest`, accepts one or more
`CanonicalConversationDelta` values plus source cursor updates, and records
worker provenance and batch sequencing.

Both commands write the same evidence inbox records and use the same canonical
delta. The trust, capability, sequencing, cursor, and idempotency checks differ
at the application-command boundary instead of being hidden inside one
polymorphic function body. The ingest application layer remains responsible for
redaction checks, source-session materialization, raw event and span writes,
idempotency keys, cursor updates, projection jobs, and audit records.

Push and collected ingestion share the delta but not their trust rules. A push
token is not a collector token. Push cursor metadata is provenance only and
cannot advance collector resume state. Collected ingestion additionally checks
collector identity, batch identity, sequence, source binding, and cursor
preconditions. [ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md)
is the canonical record of acceptance, retry, cursor, correction, and reporting
semantics; §6.2 summarizes the contract for implementers.

`ConversationSourcePort` is the source-reader contract implemented by adapters
when `memoryd-collector` must discover, tail, page, or replay source material.
It supports pull and tail sources such as Codex rollout files, Claude
transcripts, Axinite pull mode, and future filesystem or database imports.
Push-mode producers, such as Corbusier or an Axinite transactional outbox, call
`IngestConversationPush` directly but must emit the same canonical delta.

```rust
trait ConversationPushIngestPort {
    async fn ingest_conversation_push(
        &self,
        ctx: &RequestContext,
        delta: CanonicalConversationDelta,
    ) -> Result<IngestReport, IngestError>;
}

trait CollectedConversationIngestPort {
    async fn submit_collected_conversation_batch(
        &self,
        ctx: &RequestContext,
        batch: CollectedConversationBatch,
    ) -> Result<IngestReport, IngestError>;
}

trait ConversationSourcePort {
    fn source_id(&self) -> SourceId;

    async fn discover_conversations(
        &self,
        ctx: &RequestContext,
        cursor: Option<SourceCursor>,
        limit: PageLimit,
    ) -> Result<ConversationDiscoveryPage, SourceReadError>;

    async fn read_conversation_delta(
        &self,
        ctx: &RequestContext,
        handle: SourceConversationHandle,
        after: Option<SourceCursor>,
        limit: PageLimit,
    ) -> Result<ConversationDeltaPage, SourceReadError>;

    async fn read_evidence_span(
        &self,
        ctx: &RequestContext,
        evidence_ref: EvidenceRef,
    ) -> Result<RedactedSpan, SourceReadError>;
}
```

_Listing 1: Normative port shape. Concrete Rust names may change, but the
separate push, collected-batch, and source-reader boundaries are design
requirements._

A canonical conversation delta contains:

- source identity: provider, provider conversation ID, optional provider event
  ID, source URI, source kind, source version, and source fingerprint;
- request scope: tenant ID, principal or user ID, session ID, correlation ID,
  optional causation ID, workspace ID, and optional allowed-workspace policy;
- conversation metadata: title, lifecycle, parent conversation, channel,
  thread, model, agent, repository metadata, start time, update time, and end
  time;
- ordered events: ordinal, role, actor, event kind, timestamp, content parts,
  tool metadata, compaction markers, file-edit summaries, payload hash,
  redaction state, and evidence references;
- cursor metadata: source cursor, source offset, sequence, timestamp, provider
  checkpoint token, and replay mode;
- deletion and correction metadata: tombstones, source redactions, superseded
  events, and provider-side compaction.

The first content-part set is `text`, `tool_call`, `tool_result`,
`file_reference`, `file_edit`, `compaction_summary`, `attachment_reference`, and
`provider_metadata`. Provider-specific payload remains in redacted JSON
metadata unless the domain needs a new event kind with distinct behaviour.

Required fields depend on the producer kind:

| Producer kind        | Required fields                                                                                                                                  | Optional or best-effort fields                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Corbusier push       | tenant, principal or service identity, conversation ID, message sequence, role, content part, timestamp, source fingerprint, and workspace scope | repository metadata, model, tool metadata, file edits, and parent conversation                                  |
| Axinite push         | tenant, conversation ID, message role, content, timestamp, channel or thread where present, source fingerprint, and workspace scope              | outbox ID, workspace document revision, model, branch, repository metadata, and projection sink hints           |
| Codex worker source  | tenant, source path, line or byte offset, line hash, rollout item kind, ordinal, actor or role, timestamp where present, and redaction state     | git branch, Git SHA, origin URL, model provider, CLI version, tool metadata, file edits, and compaction context |
| Claude worker source | tenant, transcript path, transcript offset, hook event or transcript line identity, actor or role, timestamp where present, and redaction state  | model, cwd, stop reason, compaction summary, tool metadata, and subagent metadata                               |
| Manual import        | tenant, configured import root, source path, import request ID, content hash, timestamp, workspace scope, and redaction state                    | provider-specific metadata, model, branch, and explicit provenance notes                                        |

_Table 4: Minimum viable canonical delta fields by producer kind._

The collector worker is a runtime adapter at the collector composition root. It
invokes the collector application service, which orchestrates the configured
`ConversationSourcePort` implementations, persists cursors through the daemon,
and calls `SubmitCollectedConversationBatch` with canonical deltas. The daemon
does not scrape `~/.codex`, `~/.claude`, or provider databases directly.

```mermaid
flowchart LR
    Corbusier[Corbusier service or repository]
    Axinite[Axinite outbox or repository]
    Codex[CODEX_HOME rollout files]
    Claude[Claude hooks and transcripts]

    SourcePort[ConversationSourcePort adapters]
    Worker[memoryd-collector worker]
    Push[IngestConversationPush]
    Batch[SubmitCollectedConversationBatch]
    Inbox[(Evidence inbox)]

    Corbusier -->|push canonical delta| Push
    Axinite -->|push canonical delta| Push
    Codex --> SourcePort
    Claude --> SourcePort
    SourcePort --> Worker
    Worker -->|collected batch| Batch
    Push --> Inbox
    Batch --> Inbox
```

_Figure 3: Standard conversation ingestion paths._

| Adapter                        | Source records                                                                                            | Boundary rule                                                                                                                     |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Corbusier conversation adapter | Request context, conversations, immutable messages, sequence numbers, content parts, and message metadata | Preserve tenant context and sequence order; emit canonical conversation deltas without leaking Corbusier domain types inward.     |
| Codex rollout adapter          | `CODEX_HOME` rollout JSONL and archived rollout JSONL                                                     | Tail configured roots, persist byte offsets, and key idempotency by path, line, and line hash.                                    |
| Claude Code adapter            | Hook JSON, transcript paths, compaction events, and transcript lines                                      | Treat command hooks as wake-up signals; tail transcripts asynchronously; never run long projection work inside hooks.             |
| Axinite conversation adapter   | Conversations, messages, workspace documents, outbox events, and metadata                                 | Map Axinite conversations to source sessions and messages to evidence events without pretending they are Codex or Claude records. |
| Axinite projection sink        | Optional curated/profile/fact projection writes back to Axinite workspace documents                       | Require policy gating and provenance metadata to prevent self-reinforcing write-back loops.                                       |
| Manual import adapter          | Operator-supplied transcript or rollout paths                                                             | Read only explicitly supplied files under configured roots and record import actor and request ID.                                |

_Table 5: Provider adapters and their source boundaries._

### 6.2 Acceptance, retry, and cursor contract

[ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md) is the
normative record; this section and the implementors' guide are derived
summaries that must be corrected if they diverge.

An ingest call reports an accepted result, an identical retry, or a typed
failure. Report counts distinguish newly accepted events from already-seen
ones. Typed failures distinguish at least malformed input, scope or capability
denial, a conflicting duplicate, a stale cursor or sequence, and a retryable
storage failure. Error text never echoes raw source payloads.

A collected batch commits atomically within one tenant and one authorized
workspace: evidence, spans, jobs, accepted batch identity, and cursor
transitions together. The accepted batch identity is the durable record of the
committed operation identity, including its sequence and cursor vector. An
invalid member or storage failure leaves those acceptance effects unchanged,
though a content-free rejection audit may still be recorded. The collector
partitions cross-workspace work before submission; cross-workspace atomicity
has no first-value consumer.

Record-level safety rejection and batch atomicity apply at different stages.
ADR 015's per-record redaction, detector, and processing-ceiling checks run in
the collector before submission: a failing record is not submitted, blocks
advancement at its source position, surfaces a sanitized source-health error,
and leaves committed neighbours intact, while later records wait for a
disposition. Only an admissible set is submitted, and the daemon commits that
batch atomically. A daemon-side invalid member or storage failure therefore
commits nothing, and the collector resubmits the whole batch after resolving
the cause.

Operation identity is namespaced by tenant, operation kind, and authenticated
producer or collector-stream identity. A push request's identity is bound to
the logical payload; its cursor metadata is provenance and contributes no
expected cursor. A collected batch's identity is bound to the logical payload
and to the entire expected and next cursor vector. The same identity with a
changed payload, or with a changed cursor vector where one applies, is a
conflict, never an identical retry. An identical committed retry is recognized
before stale-update rejection. Sequence numbers belong to a stable
`(tenant, workspace, collector-stream)` namespace that survives worker restart
and advances only on accepted fresh batches.

Cursors are bound to tenant, workspace, source identity, and source generation,
and provider checkpoint tokens are opaque. A cursor advances only past
committed complete items or durable dispositions; a partial trailing record is
not consumed, an empty read does not advance unless it carries an explicit
valid source checkpoint or disposition, and source truncation, rotation, or a
fingerprint mismatch triggers generation reconciliation rather than a silent
offset reset. Corrections and tombstones are new versioned operations, not
retries that overwrite.

Configured limits bound encoded input bytes, events per delta, deltas per
batch, and source page size. Oversized input is rejected before acceptance
effects or cursor advancement. The expected and next cursor vectors are bounded
by the configured source registry, and the report is a fixed set of count
fields, so neither grows with batch size. Numeric defaults belong to
configuration and runtime delivery, and tests must cover below, at, and above
each bound.

## 7. Canonical evidence model

The evidence inbox replaces Axinite’s single transactional outbox. It preserves
the same reliability intent: deduplicate inputs, retain source ordering, record
processing state, and expose replay and audit data.

The authoritative relational tables are:

```sql
CREATE TABLE source_session (
  id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  provider TEXT NOT NULL,
  provider_session_id TEXT NOT NULL,
  workspace_id TEXT NOT NULL,
  cwd TEXT,
  repo_origin TEXT,
  git_branch TEXT,
  git_sha TEXT,
  model TEXT,
  cli_version TEXT,
  started_at TEXT,
  ended_at TEXT,
  transcript_uri TEXT,
  parent_session_id TEXT,
  source_kind TEXT NOT NULL
);

CREATE TABLE source_cursor (
  tenant_id TEXT NOT NULL,
  provider TEXT NOT NULL,
  path TEXT NOT NULL,
  device TEXT,
  inode TEXT,
  last_offset INTEGER NOT NULL,
  last_line_no INTEGER NOT NULL,
  last_seen_mtime TEXT,
  file_fingerprint TEXT,
  status TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  PRIMARY KEY (tenant_id, provider, path)
);

CREATE TABLE source_registry (
  tenant_id TEXT NOT NULL,
  source_id TEXT NOT NULL,
  workspace_id TEXT,
  provider TEXT NOT NULL,
  source_kind TEXT NOT NULL,
  source_uri TEXT NOT NULL,
  enabled INTEGER NOT NULL,
  source_generation INTEGER NOT NULL,
  health_epoch INTEGER NOT NULL,
  freshness_mode TEXT NOT NULL,
  freshness_policy_state TEXT NOT NULL,
  freshness_diagnostic_code TEXT,
  freshness_deadline_seconds INTEGER,
  freshness_cadence_seconds INTEGER,
  freshness_allowance_seconds INTEGER,
  status TEXT NOT NULL,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  PRIMARY KEY (tenant_id, source_id)
);

CREATE TABLE source_observation (
  observation_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  source_id TEXT NOT NULL,
  workspace_id TEXT,
  source_generation INTEGER NOT NULL,
  health_epoch INTEGER NOT NULL,
  health_revision INTEGER NOT NULL,
  outcome TEXT NOT NULL,
  check_started_at TEXT,
  captured_at TEXT NOT NULL,
  parsed_record_count INTEGER,
  skipped_record_count INTEGER,
  redacted_record_count INTEGER,
  observed_lag_seconds INTEGER,
  UNIQUE (tenant_id, source_id, source_generation, health_epoch, health_revision)
);

CREATE TABLE source_health_snapshot (
  snapshot_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  source_id TEXT NOT NULL,
  workspace_id TEXT,
  source_generation INTEGER NOT NULL,
  health_epoch INTEGER NOT NULL,
  health_revision INTEGER NOT NULL,
  observation_outcome TEXT NOT NULL,
  freshness_mode TEXT NOT NULL,
  freshness_policy_state TEXT NOT NULL,
  freshness_diagnostic_code TEXT,
  freshness_deadline_seconds INTEGER,
  freshness_cadence_seconds INTEGER,
  freshness_allowance_seconds INTEGER,
  freshness_anchor TEXT,
  last_successful_discovery TEXT,
  last_successful_read TEXT,
  last_successful_parse TEXT,
  last_cursor_update TEXT,
  observed_lag_seconds INTEGER,
  parsed_record_count INTEGER,
  skipped_record_count INTEGER,
  redacted_record_count INTEGER,
  captured_at TEXT NOT NULL,
  UNIQUE (tenant_id, source_id, source_generation, health_epoch, health_revision)
);

CREATE TABLE source_health_reason (
  tenant_id TEXT NOT NULL,
  snapshot_id TEXT NOT NULL,
  reason_code TEXT NOT NULL,
  PRIMARY KEY (tenant_id, snapshot_id, reason_code)
);

CREATE TABLE raw_event (
  event_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  source_session_id TEXT NOT NULL,
  provider_event_id TEXT,
  ordinal INTEGER NOT NULL,
  observed_at TEXT NOT NULL,
  kind TEXT NOT NULL,
  actor TEXT NOT NULL,
  payload_redacted_json TEXT NOT NULL,
  payload_hash TEXT NOT NULL,
  source_offset_start INTEGER,
  source_offset_end INTEGER
);

CREATE TABLE raw_span (
  span_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  event_id TEXT NOT NULL,
  role TEXT NOT NULL,
  text_redacted TEXT,
  content_hash TEXT NOT NULL,
  start_char INTEGER,
  end_char INTEGER,
  tool_name TEXT,
  tool_call_id TEXT
);

CREATE TABLE ingest_job (
  job_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  kind TEXT NOT NULL,
  workspace_id TEXT NOT NULL,
  status TEXT NOT NULL,
  idempotency_key TEXT NOT NULL,
  retry_count INTEGER NOT NULL,
  last_error TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  UNIQUE (tenant_id, idempotency_key)
);

CREATE TABLE projection_state (
  projection_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  raw_event_id TEXT NOT NULL,
  target TEXT NOT NULL,
  status TEXT NOT NULL,
  retry_count INTEGER NOT NULL,
  last_error TEXT,
  last_synced_at TEXT,
  deleted_soft INTEGER NOT NULL,
  deleted_hard INTEGER NOT NULL
);

CREATE TABLE claim (
  claim_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  workspace_id TEXT NOT NULL,
  canonical_statement TEXT NOT NULL,
  claim_kind TEXT NOT NULL,
  projection_class TEXT NOT NULL,
  epistemic_status TEXT NOT NULL,
  validity_state TEXT NOT NULL,
  lifecycle_state TEXT NOT NULL,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE TABLE support_edge (
  support_edge_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  workspace_id TEXT NOT NULL,
  claim_id TEXT NOT NULL,
  support_role TEXT NOT NULL,
  evidence_ref_json TEXT,
  source_claim_id TEXT,
  activity_id TEXT,
  validation_state TEXT NOT NULL,
  validation_reason TEXT,
  lifecycle_state TEXT NOT NULL,
  validated_at TEXT
);

CREATE TABLE projection_activity (
  activity_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  workspace_id TEXT NOT NULL,
  activity_kind TEXT NOT NULL,
  input_refs_json TEXT NOT NULL,
  output_refs_json TEXT NOT NULL,
  producer_identity TEXT NOT NULL,
  configuration_digest TEXT,
  status TEXT NOT NULL,
  diagnostic_ref TEXT,
  started_at TEXT NOT NULL,
  completed_at TEXT
);

CREATE TABLE recall_audit (
  recall_audit_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  workspace_id TEXT,
  principal_id TEXT,
  audit_mode TEXT NOT NULL,
  query_hash TEXT NOT NULL,
  query_redacted TEXT,
  recall_profile TEXT NOT NULL,
  token_budget INTEGER NOT NULL,
  selected_refs_json TEXT NOT NULL,
  rejected_refs_json TEXT NOT NULL,
  filter_trace_json TEXT NOT NULL,
  fallback_reason TEXT,
  source_health_summary_json TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE audit_log (
  audit_id TEXT PRIMARY KEY,
  tenant_id TEXT NOT NULL,
  actor TEXT NOT NULL,
  method TEXT NOT NULL,
  workspace_id TEXT,
  target_kind TEXT NOT NULL,
  target_id TEXT NOT NULL,
  decision TEXT NOT NULL,
  reason TEXT,
  at TEXT NOT NULL
);
```

_Listing 2: Evidence inbox schema outline. ADR 013 records the evidence-store
engine policy: this logical contract is implemented through paired SQLite and
PostgreSQL stores, with SQLite as the local default and PostgreSQL as the
enterprise-ready deployment path._

The source-health tables carry the contract accepted by
[ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md). Four
constraints on the outline follow from it and bind the migrations that roadmap
2.1.1 writes.

- `source_registry.source_id` is unique within its tenant, so a provider or
  source identifier reused by two tenants is two registry entries. The
  tenant-scoped key is `(tenant_id, source_id)`.
- A registry entry's workspace scope is immutable after registration. A move to
  another workspace, or between a workspace and tenant-wide scope, is a new
  registration that starts with no inherited success, so earlier facts are
  never reported against a scope they were not observed in.
- `workspace_id` is nullable and, where present, must belong to the same
  tenant. A null value means tenant-wide, which is an explicit scope rather
  than a wildcard. The workspace registry table does not exist at roadmap 2.1.1
  — roadmap 2.2.4 owns it — so 2.1.1 cannot yet declare that foreign key. The
  authoritative source of ownership until then is the resolved request context:
  a workspace entering the registry must be one the authenticated caller is
  authorized for, per ADR 006. A workspace the context does not cover is
  rejected on write, and a read joins only sources whose workspace is in the
  caller's authorized set. The composite `(tenant_id, workspace_id)` foreign
  key is added with the registry in 2.2.4; no migration may reference a table
  it cannot create.
- Each observation and snapshot is keyed by tenant, source, source generation,
  and health epoch, with a monotonically increasing health revision.
  `check_started_at` is nullable: a success whose anchor was lost across a
  restart is retained and reported as `unknown`, never given a fabricated start
  time. The evidence cursor and accepted-batch sequence are not part of that
  key and are not advanced by a health write.
- A snapshot is resolved against the registry entry at write time, and that
  check requires the snapshot's tenant, source, and workspace scope to match
  and its `source_generation` to equal the registry entry's current generation
  and its `health_epoch` to equal the current epoch. A report arriving for a
  superseded generation or epoch is rejected as a stale writer rather than
  stored. Snapshots accepted before an advance are retained unchanged and are
  reported as historical state for the generation they inspected, while the
  classifier reads only observations in the current generation and health
  epoch. A cross-tenant reference is rejected at write time and never repaired.
  Retention of superseded snapshots follows the same policy as other
  evidence-store history and is purged with its workspace or tenant.

`source_registry.status` is the pre-existing ambiguous column. Health never
writes it; enabled state lives in `enabled` and health status is derived by the
classifier. `freshness_policy_state` is `valid` or `invalid_configuration`, and
`freshness_diagnostic_code` carries a normalized reason when it is the latter.
An invalid override must remain representable and reportable rather than being
rejected at registration or read as an effective policy, because rule 1 of the
precedence classifies it as `misconfigured`. The classifier reads the state,
not the raw numbers, so a stored zero or negative deadline can never be treated
as a live deadline.

For a `valid` policy, freshness columns are null for on-demand mode; a periodic
entry must carry a positive deadline, and a cadence plus allowance whose sum
fits it. A snapshot copies the whole effective policy — mode, policy state,
diagnostic code, deadline, cadence, and allowance — rather than a reference to
the registry, so a later registry edit, including one that repairs an invalid
override, cannot rewrite the record of what an observation was judged under. A
snapshot taken while the policy was invalid therefore still reports that it was
judged under an invalid configuration. The classifier evaluates expiry against
the registry's current effective policy at query time, so an operator who
tightens a deadline sees the source become `stale` immediately rather than
after the old deadline elapses. The snapshot's copied policy is the audit
record of the write-time judgment; the registry's current policy is the
operative one for reporting. Strings, timestamps, and counts above are the
logical contract; roadmap 2.1.1 chooses concrete column types per backend.

Idempotency keys are provider-specific:

- Codex: `codex:{rollout_path}:{line_no}:{line_hash}`.
- Claude transcript: `claude:{transcript_path}:{line_no}:{line_hash}`.
- Claude hook-only event:
  `claude-hook:{session_id}:{hook_event}:{monotonic_or_hash}`.
- Axinite outbox: `axinite:{outbox_id}:{event_id}`.
- Corbusier conversation:
  `corbusier:{conversation_id}:{sequence_no}:{message_id}`.
- MCP/manual write: `mcp:{client_id}:{request_id}`.

The effective idempotency key is tenant-scoped. The same provider path, manual
request ID, or Axinite outbox identifier may exist for different tenants
without collision. Source-session and projection uniqueness rules follow the
same pattern: tenant identity is part of the logical key even when surrogate
IDs are globally unique.

Event identity and request identity are distinct. A push request ID
deduplicates the logical request; a provider event key deduplicates evidence.
Reusing a request ID with changed logical content is a conflict even when every
event has already been seen. Each event key is bound to its full source and
workspace identity and to a detector-independent content identity, so the Codex
and Claude `{line_hash}` input must not cover redacted bytes; roadmap 2.2.3
fixes the exact encoding. A correction or tombstone is a new versioned
operation that references the earlier event rather than reusing its key.

### 7.1 Source health

[ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md) is the
normative record of the source-health contract; this subsection and the schema
outline above are derived summaries that must be corrected if they diverge.

Source health answers one question: was the configured source observed, and if
so, under what terms? It does not answer whether the world produced anything
worth remembering. Those are different claims, and conflating them is the
failure this substrate exists to prevent.

#### 7.1.1 Observation, not evidence

An observation is a bounded report of one attempted check. It says a check
started, what the adapter saw, and how it ended. It is not evidence, does not
create a `source_session`, and does not move an ingestion cursor. Empty
successful checks are healthy while their policy and higher-precedence
conditions permit, and make no evidence-yield claim; a source that never
reported is `unknown`. An evidence count alone never changes health.

Health reception is independent of ingestion acceptance. Only
[ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md)'s durable
acceptance advances the evidence cursor or the accepted-batch sequence. A
health write that arrives between two accepted batches changes no batch
identity, no cursor, and no replay key.

#### 7.1.2 Ordering, epochs, and generations

Each observation carries a health revision scoped by tenant, source, source
generation, and health epoch. The registered authenticated observer allocates
revisions at check start and persists them across restart. Observations are
whole and ordered: an identical retry is a no-op, an older report cannot clear
a newer fault, and two differing reports at the same identity conflict.

The health epoch is health-only state. Disabling and re-enabling a source, or
handing observation to a different registered observer, advances it; both fence
old writers without touching ADR 007's source generation, evidence incarnation,
or purge fence. A new generation or a new epoch starts with no inherited
success.

#### 7.1.3 Freshness

For periodic checks the anchor is the daemon-established check start, captured
before inspection and bound to the authenticated source, generation, epoch, and
revision. Freshness age is query time minus that anchor for the latest
successful completed check in the current generation and epoch. Age equal to
the deadline is fresh; greater is stale. Read-only queries recompute age
without mutation.

The default is 300 seconds for enabled periodic Codex, Claude, and Axinite pull
checks. That is a product default, not a provider guarantee. Corbusier push,
Axinite outbox push, and manual imports are on-demand: no recurring deadline,
and healthy means only that the last attempt succeeded. Per-source periodic
overrides are positive whole seconds; zero and negative values are
misconfigured. A periodic policy must fit its cadence plus a positive
completion and delivery allowance inside the deadline.

This measures an upper bound on time since successful inspection. It does not
trust remote wall clocks, and it does not infer that a quiet push source is
stale. A success with no verifiable anchor has unknown freshness and cannot be
healthy under a periodic policy.

#### 7.1.4 Classification

Classification is total and ordered. Additional reasons accompany the primary
status.

| Order | Condition                                                                   | Status          |
| ----- | --------------------------------------------------------------------------- | --------------- |
| 1     | Invalid configuration                                                       | `misconfigured` |
| 2     | Disabled or inaccessible source                                             | `blocked`       |
| 3     | No usable observation, invalid clock, or a periodic success with no anchor  | `unknown`       |
| 4     | Expired periodic success                                                    | `stale`         |
| 5     | Current usable failure, such as a partial read, bad parse, or failed ingest | `degraded`      |
| 6     | Successful completed check                                                  | `healthy`       |

_Table 6: Source-health precedence._

A usable failure before any success is `degraded`; no attempt at all is
`unknown`. A later fully successful check clears the current transient fault,
and historical error metadata does not keep the source degraded. Explicit
policy skips are counted and disclosed; they are neither a parse failure nor a
claim of full coverage. An empty registry reports no configured sources rather
than an aggregate assertion of health.

#### 7.1.5 Reports

A report evaluates at a query time and returns source identity and kind,
workspace scope, enabled state, status, normalized reasons, freshness policy
and age, success times, lag, and skip counts. It enumerates authorized
configured sources by joining from the registry, so a source with no snapshot
still appears. Cross-tenant identifiers yield no data and no identifying error.
Protected locators, credentials, free-form provider errors, and transcript
content never appear.

The report distinguishes no configured source from a configured source not
observed. It cannot distinguish "no matching evidence", because it carries no
evidence query; that distinction belongs to the evidence-search result that
carries source context. It cannot prove absence outside the observed scope and
time. Storage and query failures are errors, not empty healthy reports. Listing
is bounded and paginated after authorization, with deterministic source
ordering.

## 8. Projection and storage model

The daemon projects evidence through the same hierarchy imported from Axinite:

```mermaid
flowchart LR
    Raw[Raw evidence]
    Draft[Draft episode]
    Final[Final episode]
    Summary[Episode summary]
    Extraction[Structured extraction]
    Validation[Support-reference validation]
    Semantic[Semantic carrier]
    Fact[Fact, concept, or profile candidate]
    Theme[Theme assignment]
    Recall[Recall indexes]

    Raw --> Draft --> Final --> Summary
    Final --> Extraction --> Validation --> Semantic
    Semantic --> Fact
    Semantic --> Theme
    Summary --> Recall
    Fact --> Recall
    Theme --> Recall
```

_Figure 4: Projection pipeline from evidence to recall-serving artefacts._

### 8.1 Source-of-truth boundaries

| Store               | Authority                                                                                                         | Not authoritative for                                                    |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Evidence inbox      | Source sessions, cursors, raw events, spans, jobs, projection sync state, and audit history                       | Graph relationships, vector ranking, or durable theme identity by itself |
| Oxigraph            | Facts, concepts, provenance edges, contradiction records, retractions, theme lineage, and temporal edges          | Raw transcript storage or vector ranking                                 |
| Qdrant              | Vector indexes and denormalized serving payloads for episodes, summaries, semantic carriers, themes, and profiles | Truth, provenance, or retraction authority                               |
| Chutoro checkpoints | Rebuildable clustering acceleration state                                                                         | Durable memory identity or theme membership authority                    |

_Table 7: Store authority boundaries._

Every store boundary is tenant-aware. Evidence rows carry `tenant_id`; Oxigraph
named graphs include tenant and workspace; Qdrant payloads and collection names
carry tenant scope; Chutoro checkpoint paths include a tenant-and-workspace
prefix. `memoryd` never treats workspace ID alone as an authorization boundary.

### 8.2 Projection classes and epistemic status

The standalone service keeps Axinite’s projection classes: `episode`, `summary`,
`concept`, `fact`, and `profile`. Claim-bearing artefacts carry one of
`explicit`, `curated`, `deduced`, `hypothesized`, or `retracted`. Episodes and
summaries remain evidence or summaries of evidence rather than facts.

The extractor defaults model-derived claims to `hypothesized`. It uses
`explicit` for direct human statements and `curated` for operator-approved MCP
writes or trusted document material. Contradiction handling follows RFC 0002:
explicit evidence retracts weaker conflicting hypotheses automatically, while
conflicts between explicit or curated claims require operator resolution.

Every claim-bearing semantic carrier, fact, and profile candidate receives a
stable `ClaimId` and `ClaimKind` before v1. `ClaimKind` describes interpretive
role, not truth. The first set is `observation`, `user_assertion`,
`assistant_inference`, `decision`, `preference`, `instruction`, `hypothesis`,
`causal_candidate`, `profile_trait`, `recommendation_support`, and `unknown`.
Promotion remains governed by epistemic status, support, contradiction state,
and policy. `ClaimId` gives later claim graphs, falsification workflows, and
outcome records a stable anchor without requiring those post-1.0 features in
the v1 daemon.

### 8.3 Extraction

`memoryd` supports two extractors behind a shared schema:

- `encoder_extractive`: cheaper path that emits extractive spans, support
  references, confidence, and temporal hints without a generative model.
- `llm_structured`: Ollama-backed structured extraction that emits canonical
  statements, entities, relations, confidence, temporal hints, and evidence
  spans.

Both paths must pass the same support-reference validator. Unsupported semantic
carriers remain diagnostics and never enter Qdrant, Oxigraph, or theme
management.

Accepted claim-bearing outputs create typed support edges rather than only flat
evidence-reference arrays. Support roles include `direct_support`,
`corroborates`, `weak_support`, `derived_from`, `context`, `contradicts`,
`supersedes`, and `refutes`. Each edge records validation state, validation
reason, lifecycle state, source freshness, and source health where available.
Qdrant may carry denormalized support summaries, but Oxigraph and the evidence
store own support truth.

Projection work also records activity lineage. Episode finalization,
summarization, semantic extraction, support validation, embedding, promotion,
theme assignment, projection repair, and recall-audit capture produce
`ProjectionActivity` records that link inputs to outputs with producer identity
and configuration digest. These records support v1 debugging and post-1.0
validity recomputation.

Ollama work is not uniformly on the request path. Query embedding for recall is
synchronous because retrieval needs a query vector. Evidence embedding, episode
summarization, structured extraction, support validation that requires a model,
and theme summary refresh run as background projection jobs. Judge-model recall
gating is optional; latency-sensitive deployments should prefer `cheap_v2` or
`flat_v1` instead of `evidence_v2`.

### 8.4 Qdrant layout

Qdrant uses collection-per-tenant-workspace by default in local mode to
simplify purge and reduce filter-isolation risk. A shared-collection strategy
is permitted only for hosted or high-cardinality deployments where the adapter
injects mandatory tenant and workspace filters on every upsert, search, delete,
repair, and scroll operation.

Default collections:

- `memoryd_{tenant}_{workspace}_episodes`
- `memoryd_{tenant}_{workspace}_summaries`
- `memoryd_{tenant}_{workspace}_semantic_carriers`
- `memoryd_{tenant}_{workspace}_themes`
- `memoryd_{tenant}_{workspace}_profiles`

Typical local use across one to five workspaces therefore creates five to 25
collections. A developer with 20 active repositories may create about 100
collections. Collection creation is lazy: the adapter creates a collection only
when the first projection for that class and tenant workspace is written. A
workspace registration or source-health record must not pre-create all five
collections.

Payloads must include projection class, epistemic status, tenant ID, workspace
ID, provider, source session, repository origin, observed and valid time,
confidence, retraction state, support count, evidence references, and optional
theme ID. Shared-collection deployments must also create a tenant keyword
payload index and treat absence of a tenant filter as a programming error, not
as an unfiltered query.

Each collection stores embedding model name, model digest when available,
vector dimension, distance metric, and vector-schema version in collection
metadata. Each projection payload also records the embedding model identity and
dimension used for that vector. On startup and before recall, the Qdrant
adapter compares configured embedding identity with stored metadata. A mismatch
disables recall for the affected projection class or schedules re-embedding; it
must not return silently mixed-vector results.

## 9. Theme management

The `ThemeManager` is scoped to `(tenant_id, workspace_id)`. It feeds accepted
semantic-carrier vectors for one tenant workspace into Chutoro, maps Chutoro
point indices back to semantic-carrier IDs, and maps cluster proposals into
durable theme records.

Chutoro remains a cluster proposal engine. `memoryd` owns:

- stable theme IDs;
- lineage for attach, split, merge, retraction, and rebuild;
- tenant workspace purge and security boundaries;
- curated-memory precedence;
- theme summaries and refresh jobs;
- retrieval-aware split and merge policy.

The default policy starts in shadow mode:

| Setting                   | Default | Purpose                                                    |
| ------------------------- | ------- | ---------------------------------------------------------- |
| `bootstrap_min_semantics` | `24`    | First point where workspace clustering becomes meaningful. |
| `max_semantics_per_theme` | `12`    | Upper bound before split evaluation.                       |
| `min_semantics_per_theme` | `3`     | Lower bound before merge or singleton handling.            |
| `theme_knn_k`             | `10`    | Neighbour graph width for routing and merge evaluation.    |
| `split_cooldown`          | `1h`    | Prevents repeated churn in the same dense region.          |
| `merge_cooldown`          | `1h`    | Prevents repeated merge oscillation.                       |

_Table 8: Initial theme-management policy._

## 10. Recall

Recall embeds the query once, gathers projection-aware candidates, selects a
compact high-level skeleton, and expands to episodes or raw-message blocks only
when the gain justifies the token cost.

Required recall profiles:

| Profile           | Behaviour                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| `flat_v1`         | Vector retrieval without theme expansion. Release 0.1 requires no graph; graph enrichment is later (ADR 016). |
| `cheap_v2`        | Hierarchical recall with deterministic proxy gating and no raw-message expansion by default.                  |
| `hierarchical_v2` | Default top-down theme, semantic-carrier, and episode retrieval.                                              |
| `evidence_v2`     | Hierarchical recall with optional model-assisted expansion gating.                                            |

_Table 9: Recall profiles._

The daemon returns context blocks, selected theme IDs, selected semantic IDs,
selected episode IDs, provenance references, fallback reasons, and a selection
trace. It never returns an unbounded transcript dump.

Recall traces may be persisted as durable recall audit records according to
policy. Supported audit modes are `none`, `errors_only`, `decision_relevant`,
`sampled`, and `all`. Audit records are bounded and tenant-scoped. They store
query hash, optional redacted query text when policy allows it, recall profile,
token budget, selected artefact IDs, top rejected candidate IDs and reason
codes, filter trace, fallback reason, source-health summary, and configuration
digests. MCP clients may request stricter audit, but they cannot disable a
policy-required audit.

## 11. MCP front end

The MCP server follows Dear Diary’s practical structure: typed request objects,
tool routing, read-only gates, and a small operator-facing tool set. The
semantics differ: tools call `memoryd`, not Qdrant.

[ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md) fixes the release-0.1
contract: seven tools are required and `memory_profile` is deferred to graph
promotion in roadmap 5.2.3. A writable release-0.1 server advertises the seven
required tools; a read-only server advertises only the four reads. The
`memory_profile` row describes target-v1 intent, not release-0.1 availability.

| Tool                    | Mode       | Release 0.1 | Purpose                                                                   |
| ----------------------- | ---------- | ----------- | ------------------------------------------------------------------------- |
| `memory_store`          | Write      | Required    | Store curated or explicit memory through the daemon.                      |
| `memory_recall`         | Read       | Required    | Retrieve a bounded context pack.                                          |
| `memory_explain`        | Read       | Required    | Explain why a memory exists or why recall selected it.                    |
| `memory_retract`        | Write      | Required    | Retract a memory, fact, episode, theme, or source session.                |
| `memory_sessions`       | Read       | Required    | Browse ingested sessions by provider, workspace, model, branch, and time. |
| `memory_import_session` | Write      | Required    | Import an explicit transcript or rollout file.                            |
| `memory_profile`        | Read/write | Deferred    | Read or update stable profile material.                                   |
| `memory_health`         | Read       | Required    | Report daemon, dependency, collector, and theme state.                    |

_Table 10: MCP tool surface and release-0.1 disposition._

A required tool name does not imply every target-v1 operand kind. In release
0.1, `memory_retract` withdraws curated memories and rejects graph facts,
episodes, themes, and source sessions as unsupported targets, and
`memory_recall` supports `flat_v1` only. The owning slices add the remaining
operand kinds and profiles.

Read-only mode disables `memory_store`, `memory_retract`, and
`memory_import_session`; once `memory_profile` exists, it disables profile
updates too. The daemon also enforces capability scopes, so read-only mode is a
convenience gate rather than the only authorization layer.

Discovery is not a grant. A `tools/call` for a name the server did not
advertise, including a deferred tool or a write hidden by read-only mode,
returns JSON-RPC `-32602` and dispatches no use case. A recognized tool whose
execution fails returns a tool result with `isError: true` and safe details. An
argument-schema failure is rejected before any use case runs; a schema-valid
unsupported operand or profile may reach application validation, which must
refuse without a forbidden read or mutation. The protocol-error cases are an
unadvertised name and a malformed request; an argument-schema failure is not.
The exact SDK envelope belongs to the adapter, and the daemon independently
rejects unauthorized writes and scope violations. Error messages expose no
tenant identities, local paths, raw transcripts, or backend diagnostics.

MCP tools do not accept arbitrary tenant claims as trusted input. In Corbusier
mode, the MCP or RPC front end maps authenticated Corbusier identity into a
daemon `RequestContext`. In local mode, the front end uses the configured
default tenant. Tool filters may include workspaces, providers, and time
ranges, but the daemon intersects them with the tenant context before use cases
run.

## 12. Internal RPC

Collector and MCP components call the daemon over Unix domain socket by
default. HTTP loopback is a debug or container mode and requires bearer or
capability tokens. Every RPC envelope carries or derives a `RequestContext`
before it reaches an application use case.

Internal methods are grouped by envelope kind:

- Commands: `IngestConversationPush`, `SubmitCollectedConversationBatch`,
  `FinalizeSession`, `StoreCuratedMemory`, `Retract`, `Reinforce`,
  `ImportTranscript`, `PurgeWorkspace`, and `PurgeTenant`.
- Queries: `Recall`, `ReadFacts`, `ReadEpisode`, `ReadTheme`,
  `ListSessions`, `ExplainMemory`, and `Health`.
- Schedules: `ScheduleConsolidation`, `ScheduleProjectionRepair`,
  `ScheduleReembedding`, and `ScheduleThemeRefresh`.

Source health travels through the `Health` query and through a registry-joined
source listing; both are read-only, require `memory.read`, and recompute
freshness age at the request's evaluation time without mutating state. A
collector reports observations through a domain-owned reporting boundary at the
application edge, not by writing the query surface's structures. The envelope
names and any claim or observation encoding remain roadmap 1.2.5 and 2.1.5
work; §7.1 fixes their semantics.

Capability scopes:

- `memory.ingest`
- `memory.recall`
- `memory.read`
- `memory.write_curated`
- `memory.retract`
- `memory.reinforce`
- `memory.consolidate`
- `memory.admin`
- `memory.purge`

Collector tokens receive only `memory.ingest`. MCP clients receive read/write
scopes based on configuration. Tokens are bound to tenant ID and, where
configured, allowed workspace IDs. `PurgeWorkspace` requires both a
high-privilege token and an explicit confirmation string for the tenant
workspace. `PurgeTenant` is an administrative operation and remains disabled in
local mode unless explicitly configured for migration or offboarding tests.

### 12.1 Contract evolution

MCP tool schemas follow additive-only evolution rules. Existing fields never
change meaning or type. New response fields are optional, request fields gain
defaults, and enum additions require clients to tolerate unknown values. A
breaking change requires a new tool name or an explicit versioned request field.

Internal RPC uses a versioned envelope. The initial envelope version is `1` and
contains request ID, envelope kind (`command`, `query`, or `schedule`), method
name, schema version, capability scope, request context, idempotency key where
required, and accepted feature flags. Clients must perform a `Health` or
handshake call before using optional methods. The daemon may add optional
methods and fields without changing the envelope version, but it must reject
unknown required features with a structured compatibility error.

The envelope kind is normative. Commands require audit decisions and, where
applicable, idempotency keys. Queries may be audited by policy but do not
change memory state. Schedules enqueue bounded background work and report job
identity rather than completing all work synchronously.

### 12.2 Startup reconciliation and degraded dependencies

On startup, the daemon reconciles durable job state before accepting active
projection work. It scans `ingest_job`, `projection_state`, and
`ProjectionActivity` records for in-progress jobs whose worker lease expired,
marks them retryable or failed according to retry policy, validates Qdrant
collection metadata against configured embedding identity, and reports
projection backlog, stale source health, and dependency state through `Health`.

Dependency failures degrade by use case:

- Ollama down during ingest: evidence capture and source health updates
  continue, but projection jobs that need embeddings, summarization, or
  structured extraction remain queued.
- Ollama down during recall: recall may use stored vectors when the query
  embedding can be supplied by another configured provider; otherwise it fails
  with a clear model-unavailable diagnostic. It must not pretend fresh semantic
  recall was performed.
- Ollama model missing or dimension mismatch: startup and recall diagnostics
  name the configured model and expected dimension. Affected projection classes
  require re-embedding before recall resumes.
- Qdrant down during ingest: evidence capture, audit, source health, and
  projection scheduling continue. Serving-index writes remain queued.
- Qdrant down during recall: recall fails gracefully with a Qdrant-unavailable
  fallback reason unless a graph-only or evidence-only debug path is explicitly
  requested.
- Qdrant down during health: `Health` reports dependency state, queue depth,
  and last successful index operation without blocking on repair.

Source health is not a dependency of this table. §7.1's reports read only the
registry, observations, and snapshots, so they stay available when Qdrant,
Ollama, or Oxigraph are down, and a healthy source report never implies a
healthy projection pipeline. `Health` keeps source state, daemon liveness, and
dependency state as separate sections of its response.

Projection catch-up is bounded. Active mode uses configurable maximum
concurrent projection jobs, maximum catch-up batch size, and pause intervals
between batches. If backlog exceeds the configured threshold, the daemon
reports lag and drains work in bounded batches instead of trying to process the
entire queue synchronously.

Oxigraph graph state is rebuildable from evidence, projection activities, and
accepted semantic carriers. The operator repair path replays tenant-scoped
projection activities into fresh named graphs, validates support references
again, and reports any carriers that cannot be reconstructed. Rebuild never
uses Qdrant payloads as authoritative graph input.

## 13. Security and privacy

The collector redacts before storage and before embedding. The first release
must detect API keys, OAuth tokens, JSON Web Tokens (JWTs), private keys, SSH
material, `.env` content, passwords, cookies, cloud credentials, database URLs,
and high-entropy blobs. Per-workspace deny patterns block configured paths from
transcript capture and import.
[ADR 015](adrs/adr-0015-local-safety-defaults.md) turns that class list into a
versioned detector corpus with explicit prefix, assignment, JSON-key, and
entropy rules; mandatory default exclusions that an operator may extend but not
disable; the `none` and `redacted` raw-text behaviour; and fail-closed
processing limits. Redaction is a mitigation, not a guarantee: no detector
corpus finds every secret, and a high-entropy match is a warning heuristic
rather than proof.

Large tool outputs are not embedded directly. The daemon summarizes or extracts
bounded spans, records hashes and evidence references, and keeps raw references
available for explicit explanation or operator inspection.

Claude Code command hooks require special care because they run with the user’s
permissions.[^7] `memoryd` hook installation must call a narrow
`memoryd-collector hook --provider claude-code` command rather than arbitrary
shell pipelines.

Tenant context is security-sensitive. `memoryd` establishes tenant context from
authenticated capability tokens, Corbusier context, or a configured local
default before any tenant-owned command runs. Provider adapters may observe
tenant hints in source material, but those hints cannot override the
authenticated context. Cross-tenant reads, writes, repairs, and purges are
denied before storage adapters run.

PostgreSQL deployments must use non-owner application roles without
`BYPASSRLS`, set `memoryd.tenant_id` transaction-locally, and enable RLS for
tenant-owned tables. SQLite deployments still carry tenant IDs and enforce
tenant predicates in adapter contract tests, but they do not claim
database-enforced isolation. ADR 013 keeps those backend-specific mechanisms
behind storage adapters while requiring evidence-store behavioural parity.

Purge is irreversible by default. `PurgeWorkspace` and `PurgeTenant` delete
evidence rows, projection state, graph namespaces, Qdrant serving collections
or payload partitions, Chutoro checkpoints, source-health records, and recall
audits within the requested scope. Before purge, operator documentation must
recommend backing up the evidence store and graph directory, and the command
must display the tenant and workspace or tenant scope it will remove. There is
no implicit undo window unless a later backup feature is explicitly
implemented. ADR 013 requires explicit pre-migration and pre-purge operator
backups for the evidence store until automated backup tooling exists.
[ADR 015](adrs/adr-0015-local-safety-defaults.md) makes the confirmation act
scope-bound and explicit, requires a pre-purge backup acknowledgement bound to
the preview, refuses to report success before every active store deletion is
acknowledged, and retains a content-free workspace tombstone that blocks
recapture until an operator explicitly re-enables the scope. It also states
what purge cannot do: it does not securely erase filesystem blocks, does not
delete provider originals, and does not reach operator backups.

## 14. Configuration

The configuration file is TOML. This shape is normative for field names even if
the implementation later splits sections by crate.

ADR 013 defines the evidence-store engine contract behind the `[store]`
configuration: SQLite is the default local driver, PostgreSQL is a first-class
deployment path, and migrations must be maintained in lockstep across both
backends.

```toml
[daemon]
data_dir = "~/.local/share/memoryd"
uds_path = "~/.local/share/memoryd/memoryd.sock"
mode = "shadow" # disabled | observe | project_shadow | recall_shadow | active

[store]
driver = "sqlite"
sqlite_path = "~/.local/share/memoryd/memoryd.sqlite3"

[tenant]
mode = "local_single" # local_single | corbusier | hosted
local_tenant_slug = "local"
require_tenant_context = true
storage_strategy = "tenant_workspace" # tenant_workspace | payload_partitioned

[qdrant]
url = "http://127.0.0.1:6334"
api_key_env = "QDRANT_API_KEY"
collection_prefix = "memoryd"
collection_strategy = "per_tenant_workspace"
lazy_collection_creation = true

[ollama]
base_url = "http://127.0.0.1:11434"
embedding_model = "nomic-embed-text"
extraction_model = "qwen2.5:7b-instruct"
judge_model = "qwen2.5:7b-instruct"
strict_local = true

[graph]
driver = "oxigraph"
path = "~/.local/share/memoryd/graph"
required_for_release_0_1 = false

[projection]
max_concurrent_jobs = 2
catchup_batch_size = 25
catchup_pause_ms = 250
backlog_warning_threshold = 250

[chutoro]
bootstrap_min_semantics = 24
max_semantics_per_theme = 12
min_semantics_per_theme = 3
theme_knn_k = 10
split_shadow = true
merge_shadow = true

[providers.codex]
enabled = true
codex_home_env = "CODEX_HOME"
default_codex_home = "~/.codex"
watch_globs = [
  "{codex_home}/sessions/**/*.jsonl",
  "{codex_home}/archived_sessions/**/*.jsonl",
]

[providers.claude_code]
enabled = true
hook_mode = "command"
watch_transcripts = true
install_scope = "user"

[privacy]
redact_before_store = true
redact_before_embedding = true
store_raw_text = "redacted" # none | redacted | encrypted
```

_Listing 3: Initial configuration shape._

The `[privacy]` field names are normative.
[ADR 015](adrs/adr-0015-local-safety-defaults.md) fixes their meaning:
`redact_before_store` and `redact_before_embedding` are both `true` and cannot
be disabled in the first release, `store_raw_text = "redacted"` is the default,
`"none"` drops all free-text payload fields, and `"encrypted"` is rejected as
unsupported until a separate key-management decision exists. Selecting an
unsupported value is a configuration error, never a silent fallback. ADR 015
also proposes the deny-pattern limits and processing ceilings that need
configuration surface; no `[redaction]`, `[deny]`, or `[purge]` section exists
yet, so those keys remain outstanding implementation work rather than decided
field names.

## 15. Verification strategy

The design carries several correctness surfaces that deserve explicit
verification beyond ordinary unit and behavioural tests. The local-safety rows
below come from [ADR 015](adrs/adr-0015-local-safety-defaults.md); they are
requirements on the slices that implement it, not evidence that the policy is
already enforced.

| Property                     | Verification method                                                                                       | Scope                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Ingestion idempotency        | Property tests over provider paths, offsets, line hashes, hook retries, and import request IDs            | `source_cursor`, `raw_event`, `raw_span`, and `ingest_job` writes               |
| Source health                | Verus classifier kernel, property histories, and provider dropout, parse error, and access fixtures       | Source registry, observations, snapshots, collector health, and MCP health      |
| Projection provenance        | Property tests and fixture-based replay that reject semantic carriers with unresolved support references  | Extractor outputs, validator, Qdrant writes, and Oxigraph writes                |
| Claim support edges          | Fixture replay that rejects dangling, stale, redacted, cross-tenant, and unsupported support relations    | Claims, support edges, validator, graph provenance, and explanations            |
| Recall audits                | Mode-combination fixtures for disabled, sampled, decision-relevant, errors-only, and full audit paths     | Recall use case, policy, redaction, persistence, purge, and MCP requests        |
| Workspace purge completeness | End-to-end fixture that creates evidence, graph edges, Qdrant payloads, Chutoro checkpoints, then purges  | Evidence inbox, Oxigraph namespaces, Qdrant collections, and checkpoint files   |
| Workspace identity           | Descriptor examples plus property tests over serialization, field boundaries, and registration sequences  | Derivation policy, descriptor codec, registration registry, and collision error |
| Redaction                    | Positive, negative, malformed, boundary, and nested-metadata cases per detector, plus generated intervals | Detector corpus, interval renderer, deny patterns, and raw-text modes           |
| Purge confirmation           | Capability, empty-input, mismatch, stale-preview, and backup-acknowledgement fixtures                     | Purge use case, confirmation policy, scope fencing, and ingestion tombstone     |
| Tenant isolation             | Two-tenant fixtures and adapter contract tests for read, write, recall, repair, and purge paths           | Request context, persistence, Qdrant, Oxigraph, Chutoro, MCP, and RPC           |

_Table 11: Design-level verification targets._

The integration surface is combinatorial: provider (`codex`, `claude_code`,
`axinite`, `manual`) × daemon mode (`observe`, `project_shadow`,
`recall_shadow`, `active`) × recall profile (`flat_v1`, `cheap_v2`,
`hierarchical_v2`, `evidence_v2`) × read-only mode. The minimum coverage set
must include each provider in `observe`, one provider in full active recall,
read-only MCP denial of each write tool, and one purge path with projected
Qdrant, Oxigraph, and Chutoro artefacts.

Hexagonal conformance is another correctness surface. Domain tests must run
without infrastructure. Application tests use fake or mocked ports. Adapter
tests verify concrete implementations against port contracts. End-to-end tests
exercise the composition root. Static architecture checks should fail if domain
or application crates import adapter crates or infrastructure SDK types. The
check should live in the repository, run from `make lint` or `make all`, report
all violations found in one pass, and keep the composition-root allow-list
explicit. The first implementation should include negative fixtures proving
that a domain-to-adapter import, application-to-SDK import, inbound-to-outbound
adapter import, and outbound-to-inbound adapter import all fail before review.

Conversation-ingestion conformance is a third surface. The developers' guide
assigns each producer family, obligation, negative control, and fixture to a
future roadmap owner. The design-level target remains the abstract model and
representation relationship recorded in the ExecPlan for roadmap 1.1.3:
tenant-scoped rows and unique keys map to accepted evidence and operations,
committed cursor rows and source generations map to cursor state, and exclusion
records map to durable dispositions. A later pure transition kernel may be
proved, but that proof must be paired with adapter and crash tests; it does not
establish SQL atomicity, parser correctness, or provider-version compatibility.
The kernel must state and prove scope preservation, retry idempotence,
commit-prefix safety, and stale-writer exclusion, and it must pass non-vacuity
cases for an empty and a non-empty valid state, an accepted write, an identical
retry, a rejected conflict, two competing writers, and an advanced cursor
without evidence or disposition.

## 16. Rollout sequence

1. **Tenant-aware evidence capture.** Implement request context, provider
   discovery, source health, cursor persistence, redaction, raw event
   normalization, session listing, and health checks. The ownership,
   tenant-authority, and conversation-ingestion boundaries this step depends on
   are ratified by:

   - [ADR 005](adrs/adr-0005-hexagonal-architecture-boundary.md)
   - [ADR 006](adrs/adr-0006-tenant-isolation-and-corbusier-context.md)
   - [ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md)
   - [ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md)
2. **Dear Diary parity through the daemon.** Add curated writes, flat recall,
   durable recall audit modes, retraction, Qdrant indexing, and audit records
   without exposing collection names through MCP. The checkpoint's MCP surface
   is the seven tools accepted in
   [ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md); `memory_profile`
   waits for graph promotion in step 4. This is the release 0.1 checkpoint and
   must have its own quick start, operator notes, and feedback loop before
   later graph and theme work becomes blocking.
3. **Episodes and semantic projection.** Add episode finalization, summaries,
   embeddings, structured extraction, stable claim IDs, typed support edges,
   projection activity lineage, and support-reference validation.
4. **Facts, profiles, and graph promotion.** Add Oxigraph facts,
   contradictions, profile promotion, and curated write precedence.
5. **Themes and hierarchical recall.** Add Chutoro bootstrap, incremental
   attach, split/merge shadowing, and recall profiles beyond `flat_v1`.
6. **Axinite write-back.** Add optional projection sink support only after
   loop-prevention metadata and approval policy are implemented.

## 17. Open design decisions

- Resolved: the tenant-isolation strategy for local, Corbusier, and
  hosted-ready modes.
  [ADR 006](adrs/adr-0006-tenant-isolation-and-corbusier-context.md) accepts
  the tenant-scoped request context, the explicit local default, and the
  adapter enforcement contract. ADR 015 fixes the workspace-identity
  derivation, collision, and override rules that the strategy must preserve.
  Per-store layouts for Qdrant, Oxigraph, and Chutoro remain deferred to
  roadmap 3.1, 5.1, and 6.1; they are not first-value design questions.
- Resolved: the ownership, dependency, and port-budget boundary.
  [ADR 005](adrs/adr-0005-hexagonal-architecture-boundary.md) accepts the
  inward dependency rule, adapter isolation, collector orchestration in the
  application layer, and the port ledger. Runtime enforcement belongs to
  roadmap 1.2.7 and 1.2.8.
- Resolved: the shared conversation-ingestion semantics.
  [ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md) accepts the
  single canonical delta, the three ports, and the push, batch, retry, cursor,
  correction, and reporting rules. The exact encoding, executable
  normalization, and provider-version fixtures remain later work in roadmap
  2.2.1–2.2.3; this decision does not close the terms of reference's
  exact-evidence-schema question.
- Resolved: the release-0.1 MCP tool set.
  [ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md) requires seven tools
  — store, recall, retract, sessions, import, explain, and health — and defers
  `memory_profile` to graph-backed promotion in roadmap 5.2.3. It fixes the
  read-only discovery set, the `-32602` refusal for unadvertised names, the
  `isError` rule for execution failures, and the per-tool semantic limits.
  Implementation remains with roadmap 2.2.5, 2.4.2, 3.2.2, 3.2.3, 3.3.1, and
  3.3.3.
- Define exact Axinite projection write-back policy.
- Define the encrypted raw-text mode, including key management.
  [ADR 015](adrs/adr-0015-local-safety-defaults.md) defines the detector corpus
  and closes the `none` and `redacted` modes, but leaves `encrypted`
  unsupported until a key-provisioning, rotation, recovery, and audit decision
  exists.
- Define the workspace-registry storage surface. ADR 015 requires a registry
  that persists the descriptor version, the canonical root path before hashing,
  and the full descriptor binding, and compares the full canonical descriptor
  before any registration write, but the evidence schema above has no workspace
  table and no `workspace_id` foreign key. The table, its tenant-scoped
  uniqueness rule, and the configured override and explicit-join configuration
  surface are settled by roadmap 2.2.4, which must also fix whether the
  registry is purged with the workspace or retained as control metadata. Note
  that the Codex and Claude idempotency keys above embed `{line_hash}` without
  saying what input it covers. The input must be detector-independent, so the
  redacted line is excluded: a detector-version change would otherwise redefine
  an idempotency key for a line whose redaction differs between versions.
  Roadmap 2.2.3 must state the precise detector-independent encoding. No key
  has been derived yet, so no earlier derivation needs migrating.
- Define the Chutoro checkpoint format and acceptable theme-ID churn during
  rebuild.
- Resolved: source-health freshness defaults.
  [ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md) fixes the
  300-second product default for enabled periodic Codex, Claude, and Axinite
  pull checks, the on-demand default for Corbusier push, Axinite outbox, and
  manual imports, the positive-whole-second override rule, and the requirement
  that a periodic cadence plus allowance fit inside its deadline. Validated
  per-source overrides and the numeric report and reason limits remain runtime
  work in 2.1.5 and 2.3.3, not design questions.
  - Resolved: the source-health field, ownership, ordering, freshness, and
  report contract. ADR 008 accepts the seven domain types, the six statuses and
  their precedence, health-only revisions and epochs separate from ADR 007
  ingestion identity, and registry-joined paginated reporting. Runtime
  implementation, collector diagnostics, MCP exposure, and the formal kernel
  remain in 1.2.1, 2.1.5, 2.3.3, 2.4.2, and 2.4.3.
- Define recall-audit retention defaults and whether redacted query text is
  ever stored by default.
- Define the operator backup format used before irreversible purge.
  [ADR 015](adrs/adr-0015-local-safety-defaults.md) fixes when a backup is
  required and what the operator must acknowledge, but not the backup format or
  the restore rehearsal procedure.

## References

[^1]: `../axinite/docs/rfcs/0007-secure-memory-sidecar-design.md`.
[^2]: `../axinite/docs/rfcs/0014-memory-projection-tiers-and-promotion-rules.md`.
[^3]: `../axinite/docs/rfcs/0015-hierarchical-memory-materialization-for-memoryd.md`.
[^4]: `../axinite/docs/rfcs/0016-theme-detection-and-sparsity-rebalancing-for-memoryd.md`.
[^5]: `../axinite/docs/rfcs/0017-hierarchical-recall-for-memoryd.md`.
[^6]: `../dear-diary/README.md` and
    `../dear-diary/crates/dear-diary-mcp/src/server.rs`.
[^7]: Claude Code hooks reference, accessed 2026-05-25:
    <https://code.claude.com/docs/en/hooks>.
[^8]: Model Context Protocol latest specification, accessed 2026-05-25:
    <https://modelcontextprotocol.io/specification/latest>.
[^9]: Corbusier tenant context references:
    `../corbusier/src/context/request_context.rs`,
    `../corbusier/src/context/ids.rs`,
    `../corbusier/src/message/adapters/postgres/tenant_tx.rs`,
    `../corbusier/docs/roadmap.md`, and
    `../corbusier/docs/users-guide.md`.
[^10]: PostgreSQL row security policies, accessed 2026-05-25:
    <https://www.postgresql.org/docs/current/ddl-rowsecurity.html>.
[^11]: AWS Database Blog, "Multi-tenant data isolation with PostgreSQL row
    level security", accessed 2026-05-25:
    <https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/>.
[^12]: Qdrant documentation, "Multitenancy", accessed 2026-05-25:
    <https://qdrant.tech/documentation/manage-data/multitenancy/>.
[^13]: OWASP Cheat Sheet Series, "Multi Tenant Security Cheat Sheet", accessed
    2026-05-25:
    <https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html>.
[^14]: W3C RDF 1.1 Concepts and Abstract Syntax, accessed 2026-05-25:
    <https://www.w3.org/TR/rdf11-concepts/>.
[^15]: Corbusier conversation references:
    `../corbusier/src/message/ports/conversation.rs`,
    `../corbusier/src/message/domain/conversation.rs`,
    `../corbusier/src/message/domain/message.rs`, and
    `../corbusier/docs/users-guide.md`.
[^16]: `../axinite/src/history/store/conversations.rs`.
