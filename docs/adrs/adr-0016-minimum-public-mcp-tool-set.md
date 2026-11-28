# Architectural decision record (ADR) 0016: Minimum public MCP tool set for release 0.1

## Status

Accepted on 2026-11-28. Release 0.1 exposes exactly seven Model Context
Protocol (MCP) tools: `memory_store`, `memory_recall`, `memory_retract`,
`memory_sessions`, `memory_import_session`, `memory_explain`, and
`memory_health`. `memory_profile` is deferred to roadmap 5.2.3 with
graph-backed profile promotion. This ADR records that decision, the discovery
and refusal contract that expresses it, and the semantic limits each tool must
preserve. It does not implement or enforce any of them. Runtime ownership
remains with roadmap items 2.2.5, 2.4.2, 3.2.2, 3.2.3, 3.3.1, and the
release-0.1 end-to-end suite in 3.3.3. Until those land, the binary remains the
application stub described in the ExecPlan.

## Date

2026-11-28.

## Context and problem statement

Roadmap item 1.1.4 asks which MCP tools must ship before graph promotion,
themes, and post-1.0 epistemic-health features. The design document lists eight
target-v1 tools without classifying them by release
([memoryd-design.md §11](../memoryd-design.md)), and the terms of reference
leaves the question open
([terms-of-reference.md §9](../terms-of-reference.md)). The roadmap already
assigns each tool a runtime owner: manual import to 2.2.5, session browsing and
health to 2.4.2, store and recall to 3.2.2, explanation to 3.2.3, retraction to
3.3.1, and profiles to 5.2.3.

Two failure modes matter more than the exact count.

The first is confusing the first evidence slice with release 0.1. Release 0.1
is the checkpoint at the end of phase 3, not the earlier observe-mode slice, so
a tool set sized for session browsing alone would omit retraction and
explanation while still being described as "first release". The roadmap's
release-0.1 suite in 3.3.3 requires the full memory loop, so the decision must
name what that loop needs.

The second is exposing a target-v1 name whose operand kinds or dependency
capabilities do not exist yet. A known tool that silently accepts a future
operand, or that pretends to run a recall profile it cannot implement, is worse
than a deliberate refusal: it turns a missing capability into plausible but
wrong output. The decision therefore has to separate required tool names from
supported operands and from dependency capabilities.

Three boundaries constrain the answer. MCP is a driving adapter under
[ADR 005](adr-0005-hexagonal-architecture-boundary.md), not a second memory
policy engine. Every authenticated call is scoped by the tenant authority of
[ADR 006](adr-0006-tenant-isolation-and-corbusier-context.md), and discovery
can never grant that authority. Import must use the canonical ingestion
contract of [ADR 007](adr-0007-standard-conversation-ingestion-port.md) and the
safety defaults of [ADR 015](adr-0015-local-safety-defaults.md) rather than
reading provider files directly.

## Decision drivers

- Release 0.1 is the phase-3 checkpoint and must deliver the Dear Diary-style
  memory loop through the daemon.
- A deliberate refusal is reviewable; an accidental omission is not.
- Discovery is not a grant. The daemon must enforce capability and tenant scope
  even for a caller that never calls `tools/list`.
- A future operand on a supported tool must fail explicitly, not be accepted
  and ignored.
- Import must remain application-mediated and confined to configured roots.
- Health must remain useful when optional graph or theme services are absent,
  and when a configured dependency is degraded.
- Documentation must not describe planned behaviour as shipped enforcement.
- Deferring `memory_profile` keeps a graph-backed capability with the slice
  that builds graph promotion.

## Requirements

### Functional requirements

- Release 0.1 implements exactly seven MCP tools: three writes
  (`memory_store`, `memory_retract`, `memory_import_session`) and four reads
  (`memory_recall`, `memory_sessions`, `memory_explain`, `memory_health`).
- `memory_profile` is not implemented, advertised, or reachable in release 0.1.
- A writable server advertises all seven implemented tools. A read-only server
  advertises the four reads and none of the three writes.
- A `tools/call` for a name that is not advertised returns a JSON-RPC protocol
  error with code `-32602` and does not dispatch any tool use case.
- A recognized, advertised tool whose execution fails returns an MCP tool
  result with `isError: true` and safe semantic error details.
- A schema-valid request for an operand or profile this release cannot provide
  is refused as a tool execution error, not approximated.
- A `tools/call` request that does not satisfy the protocol's request schema is
  a JSON-RPC protocol error and is not dispatched.
- Arguments that fail a tool's declared input schema are an input-validation
  failure: the adapter returns a tool result with `isError: true`, and no
  application use case runs. They are not reported as a protocol error.
- `memory_retract` withdraws curated memory from default recall while
  preserving history; it is not an irreversible purge and exposes no purge path.
- `memory_import_session` accepts only paths inside configured roots; its
  adapter reads the source and emits the canonical delta through the
  push-ingestion port, and the daemon applies acceptance policy.
- `memory_health` distinguishes a component that is not configured from a
  configured dependency that has failed, and reports degraded dependencies
  without failing the query.
- `memory_recall` supports `flat_v1` only. A request for another profile is
  refused explicitly and names the unsupported profile.

### Technical requirements

- The MCP catalogue owns canonical wire names, modes, and supported operand
  metadata. Application use cases own policy and authority.
- No tenant identity, local path, raw transcript content, or backend diagnostic
  appears in an error message or protocol error.
- The daemon independently rejects unauthorized writes and tenant or workspace
  scope violations; request payloads cannot establish authority.
- Bounded result lists and evidence details follow the developers' guide
  pagination and response-limit conventions. Numeric defaults remain with the
  owning runtime slices.
- This decision adds no dependency, transport implementation, or Rust source.
  An MCP SDK is selected by the owning runtime slice, which rechecks the
  negotiated protocol revision.

## Options considered

| Option                                                         | Consequence                                                                                                                                                                                          |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Four-tool minimum: store, recall, sessions, health             | Matches the smallest evidence-browsing deployment, but omits `memory_import_session`, `memory_explain`, and `memory_retract`, all of which the roadmap requires before the release-0.1 suite.        |
| Seven required tools with `memory_profile` deferred (selected) | Covers the phase-3 memory loop and keeps the one graph-dependent name with graph promotion. Requires an explicit refusal for profiles rather than a silently missing tool.                           |
| All eight tools required                                       | Makes graph-backed profile promotion a release-0.1 prerequisite and forces stub behaviour for a capability whose storage does not exist yet.                                                         |
| Defer import, explanation, and retraction to phase 5           | Simplifies the first slice, but contradicts roadmap owners 2.2.5, 3.2.3, and 3.3.1 and leaves release 0.1 without withdrawal or explanation, so the first public contract would change later anyway. |
| Separate experimental or preview MCP surface                   | Adds a second contract and a compatibility obligation that no roadmap item owns, and does not remove the need to decide the stable surface.                                                          |

_Table 1: Release-0.1 tool selection options._

## Decision outcome / proposed direction

### Required and deferred tools

| Tool                    | Release 0.1 disposition | Minimum meaning and runtime owner                                                                          |
| ----------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| `memory_store`          | Required; write         | Evidence-backed curated memory through the daemon; 3.1.3 and 3.2.2.                                        |
| `memory_recall`         | Required; read          | Bounded, tenant-scoped `flat_v1` context with evidence and selection diagnostics; 3.2.1–3.2.2.             |
| `memory_retract`        | Required; write         | Retract curated memories and exclude serving payloads from default recall while preserving history; 3.3.1. |
| `memory_sessions`       | Required; read          | Bounded browsing of ingested sessions with authorized filters; 2.4.1–2.4.2.                                |
| `memory_import_session` | Required; write         | Explicit import inside configured roots using canonical ingestion and safety policy; 2.2.5.                |
| `memory_profile`        | Deferred                | Stable profile read/update and graph-backed promotion; 5.2.3.                                              |
| `memory_explain`        | Required; read          | Curated-memory evidence, projection state, scores, filter reasons, and relevant source health; 3.2.3.      |
| `memory_health`         | Required; read          | Scoped daemon, configured dependencies, collector/source and projection health; 2.4.2 and 3.3.2.           |

_Table 2: Release-0.1 tool contract and implementation owners._

The seven required names and the deferred name partition the eight target-v1
candidates. No candidate is left without a disposition, and no ninth name is
introduced. A future tool or operand kind requires a new decision or an
explicit extension of its owning roadmap item; it is not added by widening one
of these tools silently.

### Semantic limits per tool

`memory_store` writes curated memory with evidence references. It does not
accept arbitrary transcript content as curated memory, and it does not bypass
the evidence store. `memory_recall` returns bounded `flat_v1` context with
evidence references, projection class, status, confidence, token estimate, and
selection diagnostics. Graph facts, themes, episodes, and profile material are
not release-0.1 inputs to that context.

`memory_retract` is a logical withdrawal of curated memory. It excludes the
retracted memory from default serving and preserves history for audit. Graph
facts, episodes, themes, and source-session retraction are not implicit
consequences of shipping this tool; later slices own those operand kinds, and
the release-0.1 tool rejects them as unsupported targets. Retraction exposes no
purge path, no tenant-wide deletion, and no way to bypass the confirmation and
backup requirements of ADR 015 for an irreversible operation.

`memory_sessions` browses ingested sessions with authorized filters and bounded
results. It does not return raw transcript files, filesystem paths, or content
outside the calling tenant and its allowed workspaces. `memory_import_session`
imports one explicitly named source inside a configured root through the
application service. It does not accept arbitrary filesystem paths, does not
read files outside configured roots, and does not turn MCP into a general file
reader.

`memory_explain` reports stored evidence, projection state, recall scores,
selected filter reasons, and source-health context where it affects recall. It
does not imply typed claim support or graph lineage before those exist, and it
does not promise durable audit persistence; roadmap 3.2.4 retains that policy.

`memory_health` reports scoped daemon, dependency, collector, source, and
projection health. It must distinguish a component that is disabled or not
configured from a configured dependency that has failed. It must not present
absent graph or theme functionality as either working or as a release-0.1
startup requirement. A successful health query may report degraded Qdrant or
Ollama. `isError: true` is reserved for a health query that cannot execute, and
the query is never blocked on embedding, repair, or an absent graph service.

### Discovery and dispatch contract

Let U be the eight names above, R the seven required names, D the singleton
deferred name, W the three writes, I the implemented subset of R, and ro the
server's read-only flag. Discovery is `L = I \ W` when ro is true, otherwise
`L = I`. A release-0.1 server has `I = R`; a dependency outage does not change
I. A call dispatches only when its name belongs to L. Successful execution
additionally requires valid arguments and authoritative daemon permission.
Discovery is not a grant.

| Server mode | `tools/list` result                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| Writable    | The seven required tools, each exactly once, with `memory_profile` absent.                                    |
| Read-only   | `memory_recall`, `memory_sessions`, `memory_explain`, and `memory_health`; no writes and no `memory_profile`. |

_Table 3: Required discovery results by server mode._

Incremental development may expose fewer implemented tools than R. That state
is not release-0.1 completeness, and the release test separately requires
`I = R` so an empty implementation cannot pass as complete. Dependency outages
do not remove implemented tools from discovery; the call fails and health
reports the degradation.

An authenticated `tools/call` for a name outside L, including a deferred tool
or a write hidden by read-only mode, returns a JSON-RPC protocol error with code
`-32602` and does not invoke a daemon mutation. This follows the MCP tools
specification's separation of unknown tools as protocol errors from execution
failures as tool results.[^mcp-tools] No private JSON-RPC error code is
introduced. Capability changes and `tools/list_changed` handling follow the
eventual negotiated protocol; this decision does not introduce dynamic
configuration reload.

A recognized, advertised tool whose execution fails returns a tool result with
`isError: true` and safe semantic details. Arguments that fail the tool's
declared input schema take the same channel: they are reported as an
input-validation failure with `isError: true` before any use case runs. Two
request-level cases are protocol errors: an unadvertised name, and a request
that fails the protocol's own request schema. An argument-schema failure is not
one of them. The distinction matters because a client can repair an execution
error by changing its request, whereas a protocol error indicates a request the
server will not dispatch at all. The exact SDK envelope belongs to the runtime
adapter, not to domain interfaces.

### Worked refusal examples

| Situation                                              | Mode      | Advertised | Expected result                                                                              |
| ------------------------------------------------------ | --------- | ---------- | -------------------------------------------------------------------------------------------- |
| Call `memory_profile` on a complete release-0.1 server | Writable  | No         | JSON-RPC `-32602`; no application use case invoked.                                          |
| Call `memory_store` without listing tools              | Read-only | No         | JSON-RPC `-32602`; no memory mutation.                                                       |
| Call `memory_unknown`                                  | Either    | No         | JSON-RPC `-32602`; no dispatch.                                                              |
| Retract a theme with an otherwise valid request        | Writable  | Yes        | Tool result `isError: true` naming the unsupported target kind; no mutation.                 |
| Import a path outside every configured root            | Writable  | Yes        | Tool result `isError: true` naming the denied import; no ingestion.                          |
| Recall with profile `hierarchical_v2`                  | Writable  | Yes        | Tool result `isError: true` naming the unsupported profile; no hierarchy is simulated.       |
| Health while a configured Ollama is unavailable        | Either    | Yes        | Successful tool result reporting the degraded dependency; no embedding or repair is awaited. |
| Store with arguments that fail the tool's input schema | Writable  | Yes        | Tool result `isError: true` naming the invalid argument; no use case runs.                   |
| Send a `tools/call` without a tool name                | Either    | n/a        | JSON-RPC protocol error; the request is not dispatched.                                      |

_Table 4: Worked discovery, refusal, and degradation examples._

Request payloads never establish authority. The daemon rejects an unauthorized
write or a tenant or workspace scope violation even when the caller bypasses
MCP discovery, and errors avoid exposing tenant identities, local paths, raw
transcripts, or backend diagnostics. Security audit events may still be
recorded for refused calls.

### Recall profiles

Only `flat_v1` is required and supported in release 0.1. A request for a future
profile returns an explicit unsupported-profile execution result rather than
silently running flat recall under a hierarchical name. Later hierarchy
fallback remains governed by
[RFC 0005](../rfcs/rfc-0005-hierarchical-recall.md); when hierarchy exists, its
response must name the actual profile and the fallback reason.

### Import path

Manual import is mediated by the adapter that owns it under
[ADR 007](adr-0007-standard-conversation-ingestion-port.md). MCP must not read
files itself; it invokes `ManualConversationImportAdapter`, which validates the
configured roots, reads the source at the edge, and emits one canonical delta
per imported transcript or rollout through `ConversationPushIngestPort`. The
application ingestion use case and the daemon then apply acceptance and
idempotency policy, and the daemon revalidates redaction rather than trusting a
caller flag. Provider parsing stays in adapters, never in MCP or the
application service. No catch-all tool registry port or second ingestion
abstraction is justified by this decision. The port sweep is repeated when the
crate spine exists in roadmap 1.2.2.

## Goals and non-goals

- Goals:
  - Give release 0.1 one explicit, reviewable MCP tool contract.
  - Make deliberate refusal of deferred, unknown, and read-only-hidden tools
    part of the contract rather than an accident of implementation.
  - Separate required tool names from supported operand kinds and dependency
    capabilities.
  - Hand the runtime slices a verification plan with named owners.
- Non-goals:
  - Implement the MCP server, tool handlers, storage, or proofs.
  - Select an MCP SDK or pin a negotiated protocol revision.
  - Require Oxigraph, Chutoro, graph promotion, profile materialization,
    hierarchical recall, or RFC 0006 epistemic-health features for release 0.1.
  - Define numeric page sizes, token budgets, or retention defaults owned by
    roadmap 2.4.2, 3.2.3, and 3.2.4.
  - Add arbitrary transcript reads, purge, or tenant administration to MCP.
  - Provide compatibility shims for an API that has not shipped.

## Migration plan

1. This ADR records the accepted decision and the refusal contract. It closes
   the matching question in the terms of reference and is referenced from the
   design, the RFC, and the developers' and users' guides.
2. Roadmap item 1.2.2 creates the MCP crate and repeats the abstraction sweep
   before adding a catalogue or registry.
3. Roadmap 2.2.5 implements manual import through the application ingestion
   service. Roadmap 2.4.2 implements `memory_sessions` and `memory_health` in
   both server modes, including degraded-dependency reporting.
4. Roadmap 3.2.2 implements `memory_store` and `memory_recall`; 3.2.3 adds
   `memory_explain`; 3.3.1 adds `memory_retract` and its MCP binding.
5. Roadmap 3.3.3 runs the release-0.1 end-to-end suite, which requires the full
   seven-tool implementation and the independent catalogue oracle. Roadmap
   5.2.3 owns `memory_profile` and any later graph-backed promotion.
6. Each slice runs the repository gates and records its own acceptance
   evidence. Until then, user-facing documentation labels the surface as
   planned rather than active.

## Known risks and limitations

- Release 0.1 could be mistaken for the first evidence slice, omitting
  explanation or retraction. The phase-3 checkpoint, Table 2, and the 3.3.3
  suite are the completeness oracle.
- The target-v1 catalogue is broader than release 0.1. The separation of names
  from operand kinds in Table 2 and the unsupported-operand rule prevent a
  known tool from silently accepting a future operand.
- Read-only discovery could be mistaken for authorization. The daemon keeps
  capability and scope checks authoritative for every call.
- Import could become arbitrary filesystem access. The configured-root and
  canonical-ingestion requirements keep it application-mediated.
- Protocol and SDK versions change. This decision records the researched
  revision and requires the owning runtime slice to recheck it and exercise the
  real protocol boundary.
- A documentation decision can be read as shipped behaviour. The Status
  section and the users' guide both state that nothing is implemented yet.

## Outstanding decisions

- The MCP SDK and negotiated protocol revision are chosen by the MCP crate
  owner in roadmap 1.2.2, with a caret requirement and its own tests.
- Numeric default page sizes, recall token budgets, and explanation detail
  limits remain with roadmap 2.4.2 and 3.2.3.
- Durable recall-audit retention and redacted query text remain with roadmap
  3.2.4.
- Source-health freshness defaults remain with roadmap 1.1.5 and ADR 008.
- Whether `mcp-tester` becomes a development dependency or gate is decided by
  the MCP crate owner, not by this ADR.

## Architectural rationale

The decision keeps MCP in the driving-adapter role. Names and modes are part of
the adapter's catalogue, while memory policy stays in application use cases
behind domain ports. That is why the refusal contract lives with the tool
surface rather than in domain error types, and why the daemon authority checks
remain independent of discovery.

Separating the required names from their operands follows the same reasoning as
the port budget in ADR 005: a contract should expose only what its owner can
implement and test. Deferring `memory_profile` rather than stubbing it avoids a
second, graph-shaped policy path appearing before graph promotion exists.

The deliberate-refusal rule also makes the decision falsifiable. A future
reviewer can compare the advertised set and the dispatch set against an
independently maintained expected table, and can inspect a refused call to
confirm that no mutation occurred. That is stronger evidence than the absence
of an implementation.

## References

- `docs/roadmap.md`, roadmap items 1.1.4, 2.2.5, 2.4.2, 3.2.2, 3.2.3, 3.3.1,
  3.3.2, 3.3.3, and 5.2.3.
- `docs/terms-of-reference.md`, sections 6, 7, and 9.
- `docs/memoryd-design.md`, sections 2.3, 5.3, 11, 12, 15, 16, and 17.
- `docs/rfcs/rfc-0005-hierarchical-recall.md`, the Profiles, Compatibility and
  migration, and Recommendation headings.
- [ADR 005](adr-0005-hexagonal-architecture-boundary.md).
- [ADR 006](adr-0006-tenant-isolation-and-corbusier-context.md).
- [ADR 007](adr-0007-standard-conversation-ingestion-port.md).
- [ADR 013](adr-0013-evidence-store-engine-and-migration-policy.md).
- [ADR 015](adr-0015-local-safety-defaults.md).
- `docs/execplans/1-1-4-confirm-minimum-public-mcp-tool-set.md`.
- `docs/documentation-style-guide.md`.
- Model Context Protocol, server tools, revision 2026-07-28:
  <https://modelcontextprotocol.io/specification/2026-07-28/server/tools>.[^mcp-tools]

[^mcp-tools]: Inspected through Firecrawl on 2026-11-28 to confirm that an
    unknown tool is a protocol error illustrated with `-32602`, while API
    failures, input validation, and business-logic failures are tool execution
    errors reported with `isError: true`. The 2025-11-25 revision inspected
    during planning states the same separation, so the decision does not depend
    on one revision's wording. This is a research baseline, not an SDK
    selection or a promise of a negotiated protocol version.

## Revision note

Initial accepted revision (2026-11-28). Transfers the roadmap 1.1.4 ExecPlan's
seven-tool decision into an accepted decision record. Names the deferred
profile, the read-only discovery contract, the `-32602` refusal for
unadvertised names, the `isError` rule for execution failures, the per-tool
semantic limits, and the runtime owners. No runtime behaviour is implemented or
claimed; the application stub remains the current binary.

Assessment revision (2026-11-28). Corrects two boundary errors found by hosted
review. A failure of a tool's declared input schema is now specified as an
input-validation result with `isError: true`, rejected before any use case
runs; a malformed `tools/call` envelope is a protocol error, as is an
unadvertised name, while an argument-schema failure is not. Import now names
`ManualConversationImportAdapter` and ADR 007's ownership: the adapter
validates configured roots and emits the canonical delta, while the daemon
applies acceptance and revalidates redaction. Nothing in the import path is
moved into MCP or the application service.
