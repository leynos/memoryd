# Architectural decision record (ADR) 008: Source health and coverage foundation

## Status

Accepted on 2026-11-30. Memoryd adopts a normalized, pre-1.0 source-health
foundation: a tenant-scoped source registry, ordered source observations,
immutable health snapshots, and a total status classifier with six statuses.
Observation success is defined separately from evidence yield, cursor
advancement, and coverage. Health revisions are separate from ingestion
sequence and cursor state. This record fixes the contract; it does not
implement or enforce it. Runtime delivery belongs to roadmap items 1.2.1,
2.1.5, 2.3.3, 2.4.2, and 2.4.3, and the pure classifier kernel with its
explicit proof belongs to 2.1.5.

## Date

2026-11-30.

## Context and problem statement

`memoryd` ingests external evidence streams that can go stale, disappear,
change format, or become inaccessible without producing a direct failure in
recall. Codex and Claude sources can stop writing expected files. Axinite and
Corbusier adapters can fall behind their source systems. Manual imports can
leave important configured roots untouched. A memory system that only records
observed evidence cannot distinguish "nothing relevant happened" from "the
expected source was not observed".

The v1 design already reports daemon health, collector lag, dependency health,
and adapter status. That is necessary but not enough. Axinite's post-1.0
epistemic-health work will need richer coverage expectations and omission
alerts, but the core v1 daemon should establish the source-health substrate
before evidence capture ships.

Three failures motivated accepting this decision rather than leaving it
proposed. First, a naive healthy label is false assurance: an empty successful
read says the check ran, not that the world was quiet. Second, a cached old
success can mask a current failure when status precedence, observation order,
expiry, and recovery are settled separately. Third, two tenants can configure
the same provider and source identifier, so ownership must be composite or one
tenant's health leaks into another's.

## Decision drivers

- Source freshness and parse failures are broadly useful before semantic
  projection exists.
- Health data must be tenant-scoped and workspace-aware.
- Provider-specific discovery remains in adapters.
- The daemon must own the normalized source-health vocabulary.
- Read surfaces should expose missing or stale sources without exposing raw
  transcript content.
- The design must preserve the hexagonal dependency rule from
  [ADR 005](adr-0005-hexagonal-architecture-boundary.md) and the tenant
  boundary from [ADR 006](adr-0006-tenant-isolation-and-corbusier-context.md).
- Source health must work without projection, Qdrant, Ollama, raw transcripts,
  or evidence-text reads.
- Health reporting must not disturb the ingestion acceptance, cursor, and
  source-generation contracts in
  [ADR 007](adr-0007-standard-conversation-ingestion-port.md).

## Options considered

| Option                                   | Consequence                                                                                                                 |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Treat source health as log output only   | Simple, but leaves recall, explanation, and post-incident review unable to reason about missing evidence.                   |
| Keep provider-specific health structures | Preserves adapter detail, but forces every caller to understand Codex, Claude, Axinite, and Corbusier status differently.   |
| Add normalized source-health records     | Adds a small v1 persistence surface and gives all providers one way to report freshness, parse, and accessibility problems. |

_Table 1: Source-health options._

## Decision outcome / proposed direction

Adopt a normalized, pre-1.0 source-health foundation.

The domain model includes these seven named types:

- `SourceId`;
- `SourceKind`;
- `SourceRegistryEntry`;
- `SourceObservation`;
- `SourceHealthSnapshot`;
- `SourceHealthStatus`;
- `SourceHealthReason`.

A registry entry identifies a configured source. An observation is a bounded
report of an attempted check. A snapshot preserves normalized diagnostic facts
and their capture time. A health report evaluates those facts at a specified
query time. A cursor is an ingestion resume position, not a freshness clock. A
source generation distinguishes incarnations of a source after replacement or
reset.

This ADR fixes semantics, not Rust signatures. The type names, field
vocabularies, and the six statuses are normative; concrete module layout,
constructor shape, and serialization belong to roadmap 1.2.1 together with the
executable kernel in 2.1.5.

### Registry, observation, and ownership

Each registry entry carries tenant, optional workspace, opaque source identity,
provider, source kind, protected locator, enabled state, generation, freshness
policy, and creation and update times. Registry enabled state is separate from
health status; the existing ambiguous registry `status` column is not reused
for health.

Registry identity is scoped to a tenant. A workspace, when present, must belong
to that tenant. A null workspace means explicitly tenant-wide, never global and
never permission to read arbitrary workspaces. A snapshot is accepted only when
its tenant, source, workspace scope, and generation match its registry entry at
write time. That is an acceptance condition, not a standing one: a snapshot
accepted before a generation advance remains valid history for the generation
it inspected, as the ordering rules below state. Provider payloads cannot
create or change tenant authority. Unregistered or wrong-scope reports are
rejected without registering sources implicitly.

A registry entry's workspace scope is immutable once registered. Moving a
source to a different workspace — or between a workspace and tenant-wide scope
— is a new registration, not an edit, because the two scopes hold different
evidence and the earlier facts must not be reported against the new one. A
replacement registration starts with no inherited success. This avoids a scope
change that advances neither the source generation nor the health epoch, which
would otherwise let one scope's observations classify another's.

A source-health snapshot preserves:

- tenant, source, workspace scope, source generation, and health epoch;
- last successful discovery, read, and parse times;
- durable cursor update time;
- optional measured lag;
- the effective freshness policy, including its validity state and diagnostic;
- observation outcome and ordering identity;
- capture time;
- normalized reason codes;
- redaction and deny-skip counts.

A missing value means unknown or not applicable. It is never timestamp zero and
never a fabricated success. A completed successful check is recorded separately
from last parse: a legitimate empty read can complete a check without parsing
any new event or advancing a cursor.

### Observation revisions, epochs, and generations

Source identity and generation are reused from
[ADR 007](adr-0007-standard-conversation-ingestion-port.md). Health
observations also carry a separate durable revision scoped by tenant, source,
source generation, and a health-only observer epoch.

The registered authenticated observer allocates revisions at check start and
persists them across restart. Only one observer owns a health epoch. Changing
ownership advances an authorized health-only epoch, and reports from the old
epoch are rejected. Empty checks and failures advance health revisions; they
never advance the accepted-batch sequence.

Observations are ordered and whole. An identical retry is a no-op, an older
report cannot clear a newer fault, and conflicting reports at the same identity
are rejected. A new source generation starts with no inherited success. A
failed check preserves historic success times but records the current failure.

Health receipt never advances the evidence cursor or the ingestion sequence;
only ADR 007's durable acceptance can do that. Disabling and re-enabling a
source invalidates prior health eligibility and requires a new observation in a
new health epoch before healthy is possible. This health reset must not discard
or bypass durable ingestion checkpoints or purge fences. ADR 007 source
generation changes only on source-incarnation reconciliation — never on a
health-only disable/re-enable or an observer handoff.

Reasons come from a bounded set drawn from the normalized vocabulary. Skips are
recorded as checked counts, never as per-record text. Roadmap 2.1.5 and 2.3.3
must fix and test the numeric report and reason limits before accepting
external observations.

### Freshness and status

The default observation freshness for enabled periodic Codex and Claude
filesystem checks and for Axinite pull checks is 300 seconds. This is a Memoryd
product default, not a provider service guarantee.

Corbusier push, Axinite outbox push, and manual imports default to on-demand
freshness with no recurring deadline. Event silence in those modes does not
imply staleness. An unknown provider must declare periodic or on-demand policy
explicitly.

Per-source periodic overrides must be positive whole seconds; zero and negative
values are invalid. Omission selects the mode default, and explicit on-demand
is distinct from a missing configuration value. An invalid override is retained
as an explicit configuration diagnostic on the registry entry, not rejected at
registration and not read as an effective policy, so the entry stays reportable
as `misconfigured` rather than vanishing from a registry-joined report. A
periodic policy must declare its cadence and a positive completion and delivery
allowance whose sum fits the deadline. A 600-second cadence with a 300-second
deadline is misconfigured; an explicit 660-second deadline with a 60-second
allowance is valid. Scheduling and retries are later runtime work and introduce
no component here. For on-demand sources, healthy means the last attempt
succeeded and ongoing freshness is explicitly unassessed.

For periodic checks the anchor is a conservative check start established by the
daemon and bound to the authenticated source, source generation, health epoch,
and health revision. It is captured before source inspection, retained with the
completed observation, and never replaced by receipt or retry time. The
collector application obtains the anchor through its domain-owned reporting
boundary; the exact transport encoding belongs to the later runtime slice.
Daemon-local checks use the same clock directly. A success without a verifiable
anchor has unknown freshness and cannot be healthy under a periodic policy.
This deliberately measures an upper bound on time since successful inspection
rather than trusting remote wall clocks or designing a distributed clock
protocol.

Freshness age is query time minus that anchor for the latest successful
completed check in the current source generation and health epoch. Age equal to
the deadline is fresh; greater is stale. An anchor in the future, or a detected
clock regression, produces `unknown` with a clock reason. Event timestamps and
file modification times remain diagnostics. Read-only queries recompute age
without mutation. For example, a check anchored at 100 and received
successfully at 500 is stale under a 300-second deadline, and its retry at 501
remains stale. A report whose anchor was lost across restart is unknown, never
newly fresh. Reports expose this conservative age basis and whether freshness
is unassessed.

### Status precedence

Classification is evaluated in this order. Additional reasons accompany the
primary status.

1. Invalid configuration is `misconfigured`.
2. A disabled or inaccessible source is `blocked`.
3. No usable observation in the current source generation and health epoch, an
   invalid clock, or a successful periodic observation with an unverifiable
   anchor is `unknown`. The anchor condition applies only to periodic
   successes; an on-demand success has no anchor to verify.
4. An expired periodic success is `stale`.
5. A current usable failure — a partial read, a rejected parse, a failed
   ingestion, or any other failed attempt in the current generation and epoch —
   is `degraded`.
6. Otherwise a successful completed check is `healthy`.

A failed attempt before any successful check is `degraded` when the attempt
itself is usable; no attempt is `unknown`. For periodic sources with usable
failure but no success, report `degraded` until success, with freshness
unknown. Never invent a deadline anchor.

Successful empty checks are healthy within their freshness policy, provided no
higher-precedence condition applies: a disabled source with a fresh empty
success is `blocked`, and an enabled source past its deadline is `stale`.
Explicit policy skips are counted and disclosed; they are not parse failures
and not claims of full coverage. A partial read or rejected parse adds a
degradation reason even when other records succeeded; the primary status
follows the precedence above. Success anchored at 100 followed by a partial
failure at 401 is stale with a parse-failure reason under a 300-second
deadline. A later fully successful check clears current transient faults;
historical error metadata must not keep it degraded. Disabled sources remain
visible as blocked with an explicit disabled reason. Unconfigured providers
produce no invented source rows; an empty registry reports no configured
sources, not an aggregate assertion of health.

### Reports and hexagonal boundaries

Adapters report facts; the domain owns classification. Application services
coordinate registry, observation, and query operations through domain-owned
ports. Domain code must not import SQL, provider software development kits
(SDKs), filesystem APIs, or transport types. The existing planned
evidence-store boundary is reused before any new port is added, and
[ADR 005](adr-0005-hexagonal-architecture-boundary.md)'s port budget applies.
The composition root wires adapters; adapters never call each other. The
abstraction search, permitted callers, ownership, and reuse strategy are
recorded in the developers' guide.

Health reports enumerate authorized configured sources, including those with no
snapshot, by joining from the registry rather than from observations.
Authenticated tenant context and workspace authorization are required on every
read and write. Workspace-filtered reports include that workspace and explicit
tenant-wide records only when the caller is authorized for those records.
Cross-tenant identifiers yield no data and no identifying error.

Expiry is evaluated against the registry's current effective policy at query
time, so tightening a deadline takes effect immediately. A snapshot also
retains the whole policy it was judged under at write time; that copy is the
audit record of the earlier judgment, not the operative deadline for a later
report.

A report returns evaluation time, source identity and kind, workspace scope,
enabled state, status, normalized reasons, freshness policy and age, success
times, lag, and skip counts. It never exposes protected locators, credentials,
free-form provider errors, or transcript content.

A health report distinguishes two of the three conditions on its own: no
configured source, and a configured source that was not observed. It cannot
distinguish "no matching evidence", because a health row carries no evidence
query; that distinction belongs to the evidence-search result that carries
source context, and this ADR does not claim it. Health cannot prove absence
outside the explicitly observed scope and time. Storage and query errors are
errors, never empty healthy reports. Source listings are bounded and paginated
under the developer guide's pagination conventions: authorization applies
before pagination and counts, and source ordering is deterministic.

Selected health surfaces share these normalized source semantics. `Health`
provides the daemon contract.
[ADR 016](adr-0016-minimum-public-mcp-tool-set.md) selects `memory_health` as
one of the seven required release-0.1 MCP tools; its implementation belongs to
roadmap 2.4.2, and its inclusion carries no coverage claim.
`memoryd-collector health` adds safe collector diagnostics. Session browsing
and later `memory_explain` may attach relevant source context without claiming
coverage. Source state stays separate from daemon liveness and dependency
health. Read-only reports do not trigger ingestion, projection, or provider
I/O. Later observability uses structured `tracing` and low-cardinality
`metrics`; identifiers and raw reasons must not become metric labels.

## Goals and non-goals

- Goals:
  - Distinguish an unobserved source from a successful observation that found
    no new evidence.
  - Give every provider one normalized freshness, parse, and accessibility
    vocabulary.
  - Keep health notification independent of ingestion acceptance and cursors.
  - Expose health without raw transcript reads or projection dependencies.
- Non-goals:
  - Coverage expectations, claim-class completeness, and omission scoring.
    Those remain post-1.0 work in
    [RFC 0006](../rfcs/rfc-0006-epistemic-health-empiricism-falsification-and-semirings.md).
  - Scheduling, retry policy, and provider I/O for checks.
  - Fixing the health RPC or MCP wire encoding.
  - Claiming that any theorem about the classifier is already proved.

## Migration plan

This ADR records a contract, so migration is delivery rather than data
movement; no persisted source-health row exists yet and no earlier derivation
needs converting.

1. Roadmap 1.2.1 defines the domain types and the domain-owned reporting and
   query ports, with the classifier as a pure function of facts, policy, and
   query time.
2. Roadmap 2.1.5 implements the registry and observation repositories, the
   classifier kernel, and the substantive proof of scope preservation, no
   fabricated observation, ageing, and order and recovery, paired with
   repository tests.
3. Roadmap 2.3.3 implements collector diagnostics, including freshness
   anchors, skip counts, and reason limits.
4. Roadmap 2.4.2 and 2.4.3 expose `memory_health` under ADR 016's required
   release-0.1 surface, and prove observe-mode behaviour end to end with
   projection disabled.

## Known risks and limitations

- A healthy label invites false assurance. Mitigated by defining observation
  success separately from evidence yield, cursor advancement, and coverage.
- An old success can mask a current failure. Mitigated by the precedence order,
  observation ordering, expiry, and recovery rules above.
- Two tenants can share a provider name. Mitigated by composite ownership and
  required two-tenant counterexamples.
- Product defaults may be mistaken for service guarantees. The 300-second
  default is labelled a Memoryd product default, per-source overrides must be
  validated, and push silence without a heartbeat agreement establishes neither
  failure nor completeness.
- Accepted documentation may look like shipped code. Every user-facing
  statement of this behaviour is labelled planned until runtime delivery.
- The freshness anchor is bounded by the daemon clock assumption; an
  undetected wall-clock error remains a residual risk that no local proof can
  remove.

## Outstanding decisions

- Numeric report and reason limits for external observations, owned by roadmap
  2.1.5 and 2.3.3.
- The exact transport encoding of the check-start anchor, owned by the runtime
  slice that implements collector reporting.
- The exact `memory_health` response encoding, owned by roadmap 2.4.2; ADR 016
  selects the tool, not its wire shape.

## References

- [Memoryd design](../memoryd-design.md).
- [RFC 0001: Standalone evidence inbox][rfc-0001].
- [ADR 005: Hexagonal architecture boundary](adr-0005-hexagonal-architecture-boundary.md).
- [ADR 006: Tenant isolation and Corbusier context](adr-0006-tenant-isolation-and-corbusier-context.md).
- [ADR 007: Standard conversation ingestion port](adr-0007-standard-conversation-ingestion-port.md).
- [ADR 013: Evidence-store engine and migration policy](adr-0013-evidence-store-engine-and-migration-policy.md).
- [ADR 015: Local safety defaults](adr-0015-local-safety-defaults.md).
- [RFC 0006: Epistemic health, empiricism, falsification, and semirings][rfc-0006].
- [Source-health foundation ExecPlan][execplan].

[rfc-0001]: ../rfcs/rfc-0001-standalone-evidence-inbox.md
[rfc-0006]: ../rfcs/rfc-0006-epistemic-health-empiricism-falsification-and-semirings.md
[execplan]: ../execplans/1-1-5-confirm-source-health-foundation.md
