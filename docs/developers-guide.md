# Developer Guide

This guide explains the contributor workflow for the generated Memoryd project.

## Local Workflow

Use `make all` as the public entrypoint for formatting, linting, and tests.
`make lint` runs rustdoc, Clippy, and Whitaker. `make test` prefers
`cargo nextest run` and falls back to `cargo test` when cargo-nextest is not
available. `make coverage` uses `cargo llvm-cov` with `lld`.

Cognitive complexity is not gated by Clippy. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Fix a finding
by extracting named helpers, never by raising the threshold. A Whitaker suite
installed before the lint existed (v0.2.12 or earlier) does not register it and
silently leaves the gate inactive, so rerun `whitaker-installer` to refresh the
suite after updating a checkout.

## Tooling

Development builds use the build standard described below: `-Zthreads=8` and,
on Linux, clang linking with `mold`, from `.cargo/config.toml`, which also
leaves the dev profile on the default LLVM backend (see
[Fast development builds](../AGENTS.md#fast-development-builds) in
`AGENTS.md`). Coverage generation uses `lld` and LLVM because coverage tooling
expects them, and selects LLVM explicitly. The pinned nightly toolchain retains
the `llvm-tools-preview` and `rustc-codegen-cranelift-preview` components, so
coverage and a Cranelift opt-in both have what they need installed.

Install `clang`, `lld`, and `mold` before running the full generated workflow
locally on Linux.

## The build standard

Development, test, lint, and typecheck builds use the parallel `rustc` frontend
(`-Zthreads=8`) and, on Linux, the `mold` linker (`-Clink-arg=-fuse-ld=mold`).
These are defaults in `.cargo/config.toml`, which Cargo discovers on its own,
so a bare `cargo build` gets them. `mold` ships for Linux only, so the linker
flag lives in a Linux-only table and macOS and Windows keep their platform
linker. Cargo selects one `rustflags` source rather than merging them, so every
source repeats the same flags apart from the linker.

An assigned `RUSTFLAGS` replaces the configuration's flags, so the Makefile
recipes that set it compose the standard's flags onto any inherited value (CI's
`setup-rust` exports one). Two builds are deliberately excluded: coverage
assigns `RUSTFLAGS` without the fast flags, because a measurement should not
depend on them, and the release recipe and workflow keep the platform linker,
because they assign `RUSTFLAGS` (even an empty value displaces the
configuration). Cargo has no per-profile `rustflags`, so a direct
`cargo build --release` takes the configuration's flags unless `RUSTFLAGS` is
assigned too.

On Linux, install `mold` before building: the configuration names it, so a
build without it fails at link time. CI installs it through `setup-rust`'s
`install-mold` input. `tests/build_standard_contract.rs` holds the standard. It
reads the configuration sources, the commands `make -n` prints for each
development target on a Linux host and a macOS host (each keeping the caller's
own `RUSTFLAGS`) and for each coverage and release target on a Linux host, and
the `setup-rust` steps of the CI workflows (each must pass `install-mold`), so
a flag lost through a recipe or workflow edit fails there.

CI also installs `clang` and `lld` through `setup-rust`'s `install-clang-lld`
input, which installs both on Linux and fails the job unless `clang` and
`ld.lld` resolve on `PATH`; the workflows carry no hand-rolled `apt-get` step.
Both inputs skip with a notice on other platforms and set no linker flag, so
`.cargo/config.toml` and the coverage step's environment still choose which
linker runs. `tests/linker_provisioning_contract.rs` reads the parsed
`setup-rust` step of each CI workflow and asserts both inputs are `'true'` and
that no step installs a linker by hand.

### Cranelift

The estate standard is LLVM, so LLVM is the default backend here. The Cranelift
selection in `.cargo/config.toml` is commented out; the
`[unstable] codegen-backend` key and the `rustc-codegen-cranelift-preview`
component stay for an opt-in. See the
[concordat decision record](https://github.com/leynos/concordat/blob/main/docs/adrs/adr-0004-cranelift-is-not-part-of-the-rust-build-standard.md),
with review due 14 May 2027. An inherited `CARGO_PROFILE_*_CODEGEN_BACKEND`
variable can still select Cranelift, and Cranelift does not unwind, so no test
may rely on a caught panic under an opt-in. Stable Cargo refuses the
`[unstable]` table, so every build in this repository, the release workflow's
`cross build --release` included, runs on the nightly that
`rust-toolchain.toml` pins. `make coverage` selects LLVM explicitly.

## Development build footprint

The repository follows the Concordat `rust-dev-build-footprint` rule.
`Cargo.toml`'s default development profile sets `incremental = false` and
`debug = 0`, and the test profile inherits both, so builds keep no incremental
state and no debug information and write far fewer intermediate artefacts. The
trade-off is that a debugger sees no symbols or line tables in a default
development build and every rebuild recompiles whole crates. To debug, run with
`CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1`. `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key for nightlies from
2026-07-31, so Cargo coordinates metadata output itself. No raw rustc metadata
flags are used, and the pin is not moved to suit the key. Stable Cargo, which
builds the release, ignores the `[unstable]` table.
`tests/footprint_contract.rs` asks Cargo itself (`--unit-graph` and
`config get`, which compile nothing) for the effective profiles and the key, so
an override in any configuration file Cargo merges is caught as well as the
manifest's own table.

## Lint baseline

Memoryd is a single crate with no `[workspace]` table, so its lint tables live
directly under `[lints.clippy]`, `[lints.rust]`, and `[lints.rustdoc]` in
`Cargo.toml`, rather than under `[workspace.lints]` with per-member
inheritance. They implement the estate's phase 2 Rust baseline. `Cargo.toml` is
authoritative for the exact set and level of each lint; this section summarizes
intent rather than duplicating the list.

Violations must be fixed, not silenced. Where a violation is a genuine,
scheduled deferral, annotate the site with
`#[expect(clippy::<lint>, reason = "...")]`, never `#[allow(...)]`: once the
site is fixed, the unfulfilled expectation itself becomes a warning, so the
backlog announces its own shrinkage instead of rotting silently.

`clippy.toml` carries the numeric thresholds (argument count, function length,
nesting depth; cognitive complexity lives in `dylint.toml`) and the
`disallowed-methods` list that forbids direct `std::env::var`/`set_var`/
`remove_var` calls and their `_os`/ `vars` siblings; inject an environment
reader instead so environment access stays testable.

The pinned nightly toolchain in `rust-toolchain.toml` supplies the `rustfmt`,
`clippy`, and `rust-analyzer` components the lint and formatting gates depend
on.

Behavioural tests that describe externally observable workflows should use
`rstest-bdd` so Gherkin scenarios, `rstest` fixtures, and Rust assertions run
under the standard Cargo test harness. PostgreSQL migration and repository
tests for the evidence store must prefer `POSTGRES_TEST_URL` when an external
database is configured, and otherwise use `pg_embedded_setup_unpriv` when the
local host satisfies its prerequisites. See
[rstest-bdd user's guide](rstest-bdd-users-guide.md) and
[pg_embedded_setup_unpriv user guide](pg-embed-setup-unpriv-users-guide.md) for
the detailed setup and test-support APIs.

## Local safety policy reuse

[ADR 015](adrs/adr-0015-local-safety-defaults.md) settles the local safety
defaults for workspace identity, redaction, and purge. The policy is one
domain-owned decision used by every ingestion and purge path; it is not a
per-adapter convention, and it is not a library that adapters may reimplement.
Read the ADR for the normative rules and this section for where the
implementing code belongs.

Ownership: the workspace descriptor and its versioned serialization, the digest
and normalization rules, exclusion and deny-pattern evaluation, the redaction
decision, the processing limits, and the purge scope and tombstone types are
domain values and pure decisions. Application use cases orchestrate them.
Filesystem and Git discovery, SQL and Diesel bindings, capability resolution,
terminal input, and backup tooling remain adapters. Runtime names and
signatures belong to the owning implementation slice after its abstraction
sweep; this section fixes contracts, not APIs.

Permitted callers: both existing ingestion ports (`ConversationPushIngestPort`
and `CollectedConversationIngestPort`), the collector's source-reader
implementations, and the purge use case. Adapters may call the policy, never
bypass it. A pushing provider need not redact locally, because the daemon
revalidates push and worker input and must not trust a caller-supplied redacted
flag. Do not add a universal safety port or framework, and do not introduce a
provider-specific branch into the shared pipeline to reach a provider's own
normalization or redaction helper.

Composition order is fixed: establish authority, resolve the workspace, apply
exclusions and deny patterns, redact, then persist or project. A stage may
transform a record — redaction replaces matched intervals — but no stage may
persist, project, or embed partial output. Each stage resolves a record to
exactly one of three outcomes:

- **accepted**, possibly transformed, and carried to the next stage;
- an **intentional exclusion** — a mandatory default exclusion, a deny-pattern
  match, or an operator's audited skip of one source position — recorded as
  deliberately skipped, which **does advance** the source cursor, because
  re-reading it would only be excluded again;
- a **processing failure** — a failed redaction, a detector or policy error, a
  breached processing ceiling, or a store error — which stores nothing, partial
  or otherwise, **does not advance** the source cursor, and surfaces as a
  source-health error for an operator to repair or explicitly skip.

[ADR 015](adrs/adr-0015-local-safety-defaults.md) states this cursor rule
canonically and in full; the three outcomes above restate it for implementers
and must not diverge from it. Authority comes from the authenticated request
context; the pair of authenticated tenant and workspace is the authority, and a
workspace string, a provider field, or a descriptor alone is not.

Validated inputs: workspace registration requires a structurally valid
versioned descriptor, and the daemon rejects an unsupported version rather than
guessing. Digests are compared in full; a collision is a conflict error and
never an implicit join. A descriptor joins an existing workspace only through
an explicitly configured mapping scoped to one tenant, and the registry never
learns a join from provider payloads. Redaction requires in-bounds, valid UTF-8
intervals; an invalid interval is an error, not an empty or pass-through
result. Inside a field the schema declares as JSON, the renderer emits the
marker as a valid JSON string rather than pasting bare marker bytes over the
matched span, so a redacted document still parses and the daemon's
malformed-JSON rule is not tripped by the renderer's own output. The marker is
one logical value with two serialized forms, `[REDACTED]` in text and
`"[REDACTED]"` in JSON, and a consumer compares it by value. The replacement is
a string even where it stands in for an object or an array: whole-value
replacement avoids retaining the original value's internal structure, which can
itself disclose sensitive information, so callers must not rely on the JSON
type of a field redaction may have touched. Purge requires an authenticated
tenant, an allowed workspace, and a purge capability before it produces a
preview, and the confirmation must match that preview's scope and policy
revision.

Semantic errors: use the envelope from [Error Contracts](#error-contracts) and
prefer specific codes over string matching. A breach of the policy is an error;
a deliberate exclusion is not, though it is reported so operators and callers
can see what was skipped and why. The safety surface must at least distinguish
an unsupported descriptor version, a workspace registration conflict, a
cross-tenant scope violation, a redaction failure, a processing-bound failure,
insufficient capability, a stale or mismatched purge preview, a missing or
invalidated backup acknowledgement, and a partial purge with pending cleanup.
It must also report an intentional exclusion — a denied path, a mandatory
default exclusion, or an audited skip — as a distinct skipped outcome carrying
its sanitized reason code, not as an error and not as a silent drop.
Diagnostics carry the exclusion reason, never the matched content: report a
sanitized reason and a bounded location, not the payload, the pattern text, or
a raw filesystem path.

These rules constrain storage bindings. The tombstone recorded after a
successful purge is control metadata holding tenant and workspace identifiers
and operation state only; it is not retained evidence and not a recall audit,
so it must not live in the evidence or audit tables it fences off. Tenant and
workspace ownership must be explicit columns on every record the scoped-delete
transition touches, because the purge kernel's correctness depends on a tenant
predicate that SQL must not supply by convention. Interval provenance must
survive whatever representation the store uses, so a stored redaction record
identifies source positions instead of re-deriving them from rendered output.

### Obligations, witnesses, and proof-to-test relationships

The abstract models V-ID, V-TEXT, and V-PURGE are introduced here and stated as
delivery obligations in the ExecPlan for roadmap task 1.1.2; the design
document's verification strategy carries the corresponding design-level
targets. No claim is discharged by this documentation slice, and the proof
files and a project proof target do not exist yet. Each obligation below names
its later roadmap owner, its witness, its negative control, the proof command
planned for that owner, and the integration test that must accompany it. Refine
or remove a lemma once executable verification conditions exist; nothing here
is a frozen proof decomposition.

V-ID (workspace registration preserves existing bindings and never adds an
unapproved descriptor). Owner: roadmap 2.2.4. Witnesses: two distinct
descriptors forced to the same final digest, and two distinct canonical roots
forced to the same root digest. Negative control: remove descriptor comparison
and require verification or tests to reject it. Proof command:
`prover-tools verus run --repo-root . --proof-file verus/workspace_binding.rs`.
Integration test: `tests/workspace_safety.rs`, with `rstest` cases for
transport separation, explicit origin joins, absent origin, linked worktrees,
root moves, non-Git roots, profiles, invalid encodings, cross-tenant keys,
forced root and final-digest collisions, different SSH usernames, and override
conflicts, plus `proptest` for deterministic serialization and field-boundary
separation.

V-TEXT (no output segment copies a covered source byte position, copied
segments preserve source order from the complement, and a rendered JSON field
still parses). Owner: roadmap 2.2.3. Witnesses: empty, full, overlapping, and
adjacent intervals, multibyte text, and a redacted field whose replacement must
remain valid JSON. Negative control: copy one covered byte and require a
counterexample or a failed proof; separately emit the bare marker inside a JSON
field and require daemon revalidation to reject it; and require that
`SSH-2.0-OpenSSH_9.6` is not matched as a JWT, which fails any implementation
that counts dot-separated base64url-shaped segments without checking that the
first decodes to a JSON object. Proof command:
`prover-tools verus run --repo-root . --proof-file verus/redaction_intervals.rs`.
Integration test: `tests/redaction_safety.rs`, covering each detector with
positive, negative, malformed, boundary, and nested-metadata cases; deny
matches; symlink escapes; policy errors; all three branches of the
escaped-string rule, including a value-scanning match whose escape falls inside
the matched span; a collector-to-daemon round trip in which every redacted JSON
document must still parse; and the `none`, `redacted`, and rejected `encrypted`
modes. Detector completeness is an external limitation and must not be inferred
from this proof.

V-PURGE (deleting a scope preserves every item outside it; a rejected
authorization or confirmation leaves state unchanged; repeated deletion is
idempotent). Owner: roadmap 5.3.1. Witnesses: two tenants with the same
workspace label, plus a third workspace in the target tenant. Negative control:
drop the tenant predicate. Proof command:
`prover-tools verus run --repo-root . --proof-file verus/purge_scope.rs`.
Integration test: `tests/local_safety_e2e.rs` and
`tests/features/local_safety.feature`, using `rstest-bdd` and preserving the
four acceptance scenarios recorded in the ExecPlan, plus denied capability,
stale preview, missing backup acknowledgement, partial store failure, restart
with the tombstone present, explicit re-enablement, delayed ingest after a
successful purge, and a successful idempotent retry.

Treat the external interfaces as assumptions rather than proof targets: Git
discovery, filesystem canonicalization, SHA-256 determinism (never
injectivity), the authenticated request context, glob semantics, database
backup interfaces, and storage deletion acknowledgements. Exercise those at
their real boundaries. Because a later proof must connect runtime byte offsets,
renderer branches, SQL, asynchronous retries, and physical erasure to the
models, record the production mapping with the implementation and verify the
executable kernel or a substantive refinement; a spec mirror alone does not
discharge an obligation.

## Interface Conventions

Application services expose domain use cases through port traits. Keep those
traits in `memoryd` language: request context, tenant, workspace, evidence,
source session, recall, projection, and health types belong in the core;
Qdrant, Ollama, Oxigraph, Chutoro, filesystem, transport, and MCP software
development kit (SDK) types belong in adapters.

Driving adapters are responsible for translating external requests into domain
commands. Driven adapters are responsible for translating domain port calls
into infrastructure operations. Neither adapter family should make
memory-policy decisions that belong in the domain or application layer.

Evidence-store adapters follow
[Architecture Decision Record (ADR) 013](adrs/adr-0013-evidence-store-engine-and-migration-policy.md):
SQLite is the local default, PostgreSQL is a first-class deployment path,
Diesel remains behind adapter boundaries, and paired SQLite and PostgreSQL
migrations must preserve one logical evidence-store contract. Domain ports must
not expose Diesel, SQL connection, migration harness, or
`pg_embedded_setup_unpriv` types.

## Error Contracts

Use semantic error types inside libraries and convert them to structured
transport errors at the boundary. Do not expose `eyre::Report`, raw provider
errors, SQL errors, Qdrant errors, Ollama errors, filesystem paths, or
unredacted payload snippets through public MCP or RPC responses.

MCP and internal RPC responses should use a stable error envelope containing:

- a machine-readable error code;
- a human-readable summary safe for logs and clients;
- the request ID and correlation ID where available;
- whether the caller may retry the operation;
- the envelope kind, method, tenant, and workspace scope when safe to expose;
- optional redacted details for validation, compatibility, or dependency
  failures.

Prefer specific error codes over string matching. The first implementation
should distinguish at least validation errors, unauthenticated requests,
unauthorized capability use, tenant or workspace scope violations, not found
results, conflicts, idempotency replays, incompatible schema features,
dependency unavailable states, and internal errors.

Authorization and tenant-scope failures must be audited with the authenticated
tenant context when one exists. Missing authentication must not be converted
into a default tenant unless the caller is explicitly running through the local
single-user configuration path.

## Pagination Contracts

All list, browse, and transcript-like reads must be bounded. Do not add
unbounded `list_all` style methods to ports, RPC, or MCP tools. Session
listing, source-event browsing, source-health history, recall audit browsing,
and future claim or projection browsing should use cursor-based pagination.

Pagination requests should include a caller-supplied limit subject to a
server-side maximum. Pagination responses should include the returned items, an
opaque next cursor when more data exists, and enough stable ordering metadata
for tests to prove deterministic replay.

Cursors are tenant-scoped capabilities, not trusted query predicates. They must
be derived from domain state or adapter state, validated before use, and
intersected with the authenticated request context. A cursor from one tenant,
workspace, provider, or filter set must not page through another tenant's data.

Adapters may keep provider-specific cursor material such as file offsets, line
numbers, source hashes, or database watermarks. That material stays behind the
`ConversationSourcePort` or persistence adapter boundary unless the domain
needs it as redacted evidence metadata.

## Authentication and Authorization

Every tenant-owned command, query, and scheduled operation must carry or derive
a `RequestContext` before application logic runs. The context is established
from an authenticated capability token, Corbusier request context, scheduled
job record, or configured local default. Tenant or workspace identifiers found
inside provider logs, MCP request bodies, or import files may narrow a request,
but they must not establish authority by themselves.

Capability checks happen at the driving-adapter boundary and are preserved in
the application command. Internal RPC envelopes carry the required capability
scope, envelope kind, method, schema version, request context, accepted
features, and idempotency key where the method mutates state. Unknown required
features fail with a compatibility error before the method runs.

Workspace filters supplied by callers are always intersected with the allowed
workspace set from the authenticated context. Read-only mode disables write
tools at the MCP layer, but daemon-side capability checks remain authoritative.
`memory.purge` requires a high-privilege tenant-bound token and an explicit
confirmation string for the target tenant workspace.

Tests for new ports or adapters should include negative fixtures for missing
context, mismatched tenant and workspace, insufficient capability, reused
cursor from another scope, and cross-tenant read or write attempts.

## Conversation ingestion contracts

[ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md) is the
normative record of the canonical delta, the three ingestion boundaries, and
the push, batch, retry, cursor, correction, and reporting rules. This section
is the implementor handoff: it maps each producer family to its path, names the
obligations and their future owners, and specifies the fixtures later slices
must write. Nothing here is implemented. The port traits, storage writes,
cursor table, and fixture harness arrive with roadmap 1.2, 2.1, 2.2, 2.3, and
5.3. A fixture described below is a specification, not evidence that any real
provider version is supported. This handoff is a derived summary of ADR 007 and
the design; it must be corrected if it diverges from either.

### Producer families and their paths

The path follows the producer's trust and sequencing evidence, not its
transport convenience. Table 1 assigns every family exactly one primary path;
Axinite appears twice because its outbox and pull modes have different trust.

| Producer family   | Ingestion path                      | Illustrative adapter name         | Request or operation identity          | Cursor ownership       | Owner        |
| ----------------- | ----------------------------------- | --------------------------------- | -------------------------------------- | ---------------------- | ------------ |
| Corbusier         | `ConversationPushIngestPort`        | `CorbusierConversationAdapter`    | Caller-supplied request ID             | Provenance only        | 5.3.5, 5.3.6 |
| Axinite outbox    | `ConversationPushIngestPort`        | `AxiniteConversationAdapter`      | Outbox event identity                  | Provenance only        | 5.3.2        |
| Axinite pull      | `ConversationSourcePort` then batch | `AxiniteConversationAdapter`      | Collector operation and batch identity | Collector resume state | 5.3.2        |
| Codex rollout     | `ConversationSourcePort` then batch | `CodexRolloutSourceAdapter`       | Collector operation and batch identity | Collector resume state | 2.3.1        |
| Claude transcript | `ConversationSourcePort` then batch | `ClaudeTranscriptSourceAdapter`   | Collector operation and batch identity | Collector resume state | 2.3.2        |
| Manual import     | `ConversationPushIngestPort`        | `ManualConversationImportAdapter` | Explicit import request ID             | Provenance only        | 2.2.5        |

_Table 1: Conversation producer families and their ingestion paths._

A push caller submits one logical canonical delta under `memory.ingest`. A push
token is not a collector token. A push delta's cursor metadata records where
the producer believed it was; it cannot advance collector resume state. Manual
import validates configured roots and keeps filesystem reading at the edge, but
it does not gain collector trust by reading files.

### Shared semantics and provider-only fields

Each family must project the same canonical semantics for the data its source
genuinely carries. The minimum-field sets are in the design document's
producer-minimum table; the lists below state what a conformance comparison may
assert and what stays provider-specific.

- **Corbusier** (5.3.5, 5.3.6). Shared: tenant, principal or service identity,
  conversation ID, message sequence, role, content part, timestamp, source
  fingerprint, and workspace scope. Provider-only: repository metadata, model,
  tool metadata, file edits, parent conversation, and Corbusier identifiers
  outside the canonical scope.
- **Axinite** (5.3.2). Shared: tenant, conversation ID, message role, content,
  timestamp, channel or thread where present, source fingerprint, and workspace
  scope. Provider-only: outbox ID, workspace document revision, model, branch,
  repository metadata, and projection sink hints. Outbox mode pushes; pull mode
  reads through `ConversationSourcePort`.
- **Codex rollout** (2.3.1). Shared: tenant, source path, line or byte offset,
  line hash, rollout item kind, ordinal, actor or role, timestamp where
  present, and redaction state. Provider-only: Git branch, Git SHA, origin URL,
  model provider, CLI version, tool metadata, file edits, and compaction
  context.
- **Claude transcript** (2.3.2). Shared: tenant, transcript path, transcript
  offset, hook event or transcript line identity, actor or role, timestamp
  where present, and redaction state. Provider-only: model, working directory,
  stop reason, compaction summary, tool metadata, and subagent metadata.
- **Manual import** (2.2.5). Shared: tenant, configured import root, source
  path, import request ID, content hash, timestamp, workspace scope, and
  redaction state. Provider-only: provider-specific metadata, model, branch,
  and explicit provenance notes.

Missing optional source data stays absent. An adapter must not fabricate a
timestamp, actor, workspace, or authority value to make a shared field line up.
Compare shared semantic projections, never transport IDs, source paths, or
invented values.

### Obligations and their owners

Table 2 maps every contract obligation to the slice that must produce
executable evidence for it. A documentation statement alone does not discharge
an obligation.

| Obligation                               | Contract                    | Evidence expected later                                           | Owner                             |
| ---------------------------------------- | --------------------------- | ----------------------------------------------------------------- | --------------------------------- |
| Canonical delta and port vocabulary      | ADR 005, ADR 007; design §6 | Domain types compile without infrastructure; fixture round trips  | 1.2.1                             |
| Port ledger and inward dependency rule   | ADR 005                     | Architecture lint rejects seeded forbidden edges                  | 1.2.7                             |
| Authenticated tenant context             | ADR 006                     | Tenant-isolation fitness checks and two-tenant fixtures           | 1.2.8, 2.2.2                      |
| Payload scope agrees with context        | ADR 006, ADR 007            | Forged-tenant and widened-workspace rejections                    | 2.2.2                             |
| Push request deduplication               | ADR 007                     | Identical-retry no-op and changed-payload conflict                | 2.2.2                             |
| Event identity and correction            | ADR 007, ADR 015            | Conflicting-key rejection; versioned correction                   | 2.2.2, 2.2.3                      |
| Atomic collected-batch acceptance        | ADR 007                     | Invalid-member, lost-acknowledgement, and crash tests             | 2.2.2                             |
| Cursor progress and source generations   | ADR 007                     | Partial, empty, append, rotation, and stale-writer cases          | 2.2.1, 2.2.2                      |
| Configured input and batch limits        | ADR 007                     | Below, at, and above each bound, including byte-heavy events      | 2.2.2                             |
| Reusable conformance fixture corpus      | ADR 007; design §15         | Harness used by fakes and real adapters without a parallel format | 1.2.6                             |
| Provider parsing and adapter conformance | ADR 007                     | Adapter tests against the shared corpus                           | 2.2.5, 2.3.1, 2.3.2, 5.3.2, 5.3.6 |
| Detector-independent ingestion identity  | ADR 007, ADR 015            | Redacted bytes never define event identity                        | 2.2.3                             |
| Pure transition kernel and non-vacuity   | ADR 007; design §15         | Verus kernel, property histories, and crash tests                 | 2.1.3, 2.2.2                      |
| Source-health diagnostics                | ADR 008                     | Lag, stale cursor, parse error, and denial surfacing              | 2.3.3                             |

_Table 2: Ingestion obligations and their future owners._

### Negative controls

A conforming implementation must fail these seeded defects. They are the
counterexamples later suites must include, not optional hardening.

- Trusting the payload tenant or workspace instead of the resolved context.
- Falling back to the local tenant when Corbusier credentials are missing.
- Accepting a push token as collector authority.
- Deduplicating a push by request ID alone, so changed content is treated as a
  replay.
- Treating an event-key collision with different content as an identical retry.
- Implementing a correction as an overwrite that reuses the original event key.
- Resetting a file offset silently when a source is truncated or rotated.
- Consuming a partial trailing record, or advancing on an empty read without an
  explicit valid source checkpoint or disposition.
- Deriving ingestion identity from redacted bytes or from a detector version.
- Merging two tenants that reuse the same workspace label and provider keys.
- Duplicating evidence or jobs after a lost acknowledgement is replayed.
- Approving a generated snapshot merely because the mapper produced it.
- A domain crate importing an adapter crate or an infrastructure SDK type.
- An application crate importing an infrastructure SDK type.
- An inbound adapter importing an outbound adapter, or the reverse.

The last three controls belong to the architecture fitness check in roadmap
1.2.7; the design document's verification strategy defines the four import
directions it must reject.

### Observability obligations

Roadmap 2.3.3 owns ingestion observability. Its counters must distinguish
accepted events, identical retries, each rejection class, stale-cursor and
conflict rates, and batch latency. Labels stay low-cardinality: tenant and
workspace names, request identifiers, payload fragments, and file paths never
become labels, and error text is classified rather than echoed.

### Fixture specifications

Each fixture must record its provider and source version or provenance, its
input, the shared semantics it expects, the provider-only fields it excludes,
its expected rejection where applicable, and its owning roadmap item. A
provider-envelope fixture records the provider or CLI version, the capture
command, and the capture date; a synthetic input says so explicitly and is
never presented as provider capture. Table 3 lists the acceptance cases and
Table 4 the rejection and recovery cases. The common human-message example is
one synthetic canonical input that every family must project identically; it
tests the contract, while each family's provider envelope remains a separate
fixture.

The five specifications below instantiate that rule independently for each
producer family. They are documentation inputs and expectations, not executable
fixtures, and none claims provider compatibility until captured provenance and
an adapter run support it.

**Corbusier push.**

- **Provenance.** Synthetic Corbusier push envelope. A captured fixture must
  record the Corbusier service version and the capture date.
- **Input.** One push delta for a two-message conversation: a user text message
  and an assistant text message carrying repository metadata. The payload names
  a tenant and workspace that the fixture also supplies as authenticated
  context.
- **Expected shared projection.** Tenant and workspace come from context;
  principal or service identity, conversation ID, message sequence, role,
  content part, timestamp, and source fingerprint project into the canonical
  delta. The payload tenant and workspace remain provenance.
- **Provider-only fields.** Repository metadata, model, tool metadata, file
  edits, parent conversation, and Corbusier identifiers outside the canonical
  scope.
- **Rejection expectation.** A payload claiming a tenant or workspace outside
  the authenticated context is denied with no acceptance effects; reusing the
  request ID with changed content is a conflict (owner 1.2.8, 2.2.2).
- **Owner.** 5.3.5 and 5.3.6 for the adapter; 2.2.2 for acceptance evidence.

**Axinite push.**

- **Provenance.** Synthetic outbox row. A captured fixture must record the
  Axinite commit, schema version, and capture date.
- **Input.** One outbox record with conversation ID, message role, content,
  timestamp, channel, source fingerprint, outbox ID, workspace document
  revision, and a projection sink hint.
- **Expected shared projection.** Conversation ID, role, content, timestamp,
  channel where present, source fingerprint, and context-derived tenant and
  workspace. A carried cursor field is provenance only.
- **Provider-only fields.** Outbox ID, workspace document revision, model,
  branch, repository metadata, and projection sink hints.
- **Rejection expectation.** Reusing the operation identity with a changed
  payload or cursor vector is a conflict; a push token is not collector
  authority (owner 1.2.5, 2.2.2).
- **Owner.** 5.3.2 for the outbox adapter; 2.2.2 for acceptance evidence.

**Codex rollout source.**

- **Provenance.** Synthetic rollout JSONL. A captured fixture must record the
  Codex CLI version, capture command, and capture date.
- **Input.** A rollout with a session-meta line and two response items: an
  assistant message and a matching tool call and result pair. One line omits
  the timestamp.
- **Expected shared projection.** Source path, line or byte offset, line hash,
  rollout item kind, ordinal, actor or role, timestamp where present, and
  redaction state. The tool call and result remain two ordered content parts
  with their linkage preserved, and the absent timestamp stays absent.
- **Provider-only fields.** Git branch, Git SHA, origin URL, model provider, CLI
  version, tool metadata, file edits, and compaction context.
- **Rejection expectation.** A partial trailing line leaves the cursor before
  it; a malformed complete line blocks advancement until an audited disposition
  exists (owner 2.2.1, 2.3.1).
- **Owner.** 2.3.1 for the source adapter; 2.2.2 for acceptance evidence.

**Claude transcript source.**

- **Provenance.** Synthetic transcript and hook-event pair. A captured fixture
  must record the Claude CLI version, capture command, and capture date.
- **Input.** A transcript with a user message and an assistant message
  containing a tool-use block, plus a hook event identifying one transcript
  line. The assistant message omits the model field.
- **Expected shared projection.** Transcript path, offset, hook event or
  transcript line identity, actor or role, timestamp where present, and
  redaction state. The omitted model stays absent.
- **Provider-only fields.** Model, working directory, stop reason, compaction
  summary, tool metadata, and subagent metadata.
- **Rejection expectation.** A partial trailing record is not consumed; a
  malformed line blocks advancement until disposition; a missing optional field
  is not a rejection (owner 2.2.1, 2.3.2).
- **Owner.** 2.3.2 for the source adapter; 2.2.2 for acceptance evidence.

**Manual import.**

- **Provenance.** Synthetic import file under a configured root. A captured
  fixture must record the exporter name and version and the capture date.
- **Input.** One imported conversation file with a declared import request ID,
  content hash, timestamp, and provider provenance notes; the payload also
  names a tenant and workspace.
- **Expected shared projection.** Tenant and workspace from context, configured
  import root, source path, import request ID, content hash, timestamp, and
  redaction state. The payload scope is provenance.
- **Provider-only fields.** Provider-specific metadata, model, branch, and
  explicit provenance notes.
- **Rejection expectation.** A path outside the configured import root is
  denied before acceptance; reusing the import request ID with changed content
  is a conflict (owner 2.2.5, 2.2.2).
- **Owner.** 2.2.5 for the import adapter; 2.2.2 for acceptance evidence.

| Case                     | Producers and provenance                                 | Input                                               | Expected shared semantics                                                         | Provider-only expectations                      | Owner               |
| ------------------------ | -------------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------- |
| Canonical common message | One synthetic canonical input; provider envelopes follow | One human message with role, text, and timestamp    | Same conversation identity, event kind, order, role, text, and timestamp          | Provider IDs, paths, and metadata differ        | 1.2.6, 2.2.2        |
| Tool call and result     | Corbusier, Axinite, Codex, Claude                        | Assistant tool call followed by its matching result | Two ordered content parts with their linkage preserved                            | Tool names, arguments, and result payloads      | 2.2.2, 2.3.1, 2.3.2 |
| Compaction summary       | Codex, Claude, and Axinite where surfaced                | A provider compaction marker                        | `compaction_summary` content part and boundary; no invented pre-compaction text   | Provider compaction metadata                    | 2.2.2, 2.3.1, 2.3.2 |
| Correction and tombstone | All five                                                 | A corrected message and a deleted event             | New versioned operations that reference the earlier event; the original remains   | Provider redaction or supersession detail       | 2.2.2               |
| Absent metadata          | All five                                                 | A message lacking model, actor, or workspace hints  | Absent fields stay absent; no fabricated timestamp, actor, or scope               | None                                            | 1.2.6, 2.2.2        |
| Ordinary append          | Codex, Claude, Axinite pull                              | New records appended to an existing source          | Same source generation; cursor advances past committed complete items             | File growth and digest changes are not identity | 2.2.1, 2.3.1, 2.3.2 |
| Collector restart        | Codex, Claude, Axinite pull                              | Accepted batch, then a new worker process           | Sequence namespace persists; replay adds no duplicates; cursor comes from storage | Worker process identity is not the namespace    | 2.2.1, 2.2.2        |
| Push cursor injection    | Corbusier, Axinite outbox, manual import                 | A push delta carrying cursor fields                 | Provenance only; collector resume state is unchanged                              | Producer checkpoint token stays opaque          | 2.2.2               |

_Table 3: Acceptance fixture specifications._

| Case                       | Producers and provenance    | Input                                                           | Expected outcome                                                                              | Owner                      |
| -------------------------- | --------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------- |
| Unauthorized scope         | Push producers              | Delta claims a tenant or workspace outside authority            | Denied before the use case; no acceptance effects                                             | 1.2.8, 2.2.2               |
| Missing context            | Corbusier mode              | No credential; delta claims a tenant                            | Denied; no fallback to the local tenant                                                       | 1.2.8                      |
| Token substitution         | Push and collected paths    | Push token submitted to the collected command                   | Denied; a push token is not collector authority                                               | 1.2.5, 2.2.2               |
| Same ID, changed payload   | Push producers              | Committed request ID with different content                     | Conflict; no acceptance effects                                                               | 2.2.2                      |
| Same ID, changed cursor    | Collected batch             | Committed operation ID with a different cursor vector           | Conflict; never treated as an identical retry                                                 | 2.2.2                      |
| Competing stale batch      | Collected batch             | Two batches expecting the same prior cursor                     | First commits; second is rejected as stale                                                    | 2.2.2                      |
| Partial trailing record    | Codex, Claude               | Read ending in an incomplete record                             | Cursor stays before the partial record                                                        | 2.2.1, 2.3.1, 2.3.2        |
| Malformed complete record  | Codex, Claude               | Read encountering a malformed complete record                   | Advancement blocked until an audited disposition exists                                       | 2.2.1, 2.3.1, 2.3.2        |
| Deny-pattern exclusion     | All producers               | Record matched by a mandatory deny pattern                      | Advances only with a durable content-free disposition                                         | 2.2.3                      |
| Lost acknowledgement       | Collected batch             | Identical committed batch replayed                              | No duplicate evidence or jobs; cursor unchanged                                               | 2.2.2                      |
| Invalid batch member       | Collected batch             | Batch containing one invalid delta                              | No member accepted; prior cursor retained                                                     | 2.2.2                      |
| Source rotation            | Codex, Claude, Axinite pull | Source reports a different generation                           | Reconciliation required; no silent offset reset                                               | 2.2.1, 2.3.1, 2.3.2        |
| Source truncation          | Codex, Claude, Axinite pull | Source shortens below a committed offset                        | Generation reconciliation; no silent reset or data loss                                       | 2.2.1, 2.2.2, 2.3.1, 2.3.2 |
| Record fails safety check  | All producers               | Record exceeds a redaction, detector, or processing ceiling     | Not submitted; cursor blocked at that record; committed neighbours stand; source-health error | 2.2.1, 2.2.3               |
| Empty read                 | Codex, Claude, Axinite pull | No items and no valid checkpoint                                | Cursor unchanged                                                                              | 2.2.1                      |
| Empty read with checkpoint | Codex, Claude, Axinite pull | No items but an explicit valid source checkpoint or disposition | Cursor advances to the checkpoint; no evidence invented                                       | 2.2.1                      |

_Table 4: Rejection and recovery fixture specifications._

The record-safety row is the collector-stage per-record rejection required by
ADR 015; the invalid-batch-member row is the daemon-stage atomic rejection
required by ADR 007. They describe different stages, not competing outcomes.

Wrong event order and dropped tool-result linkage are required negative
controls for the acceptance fixtures. A fixture must not claim compatibility
with a real provider version unless its provenance names that version and the
adapter was exercised against it.

### Fixture reuse and ownership

The domain owns canonical values, the application layer owns acceptance policy,
and adapters own parsing. Roadmap 1.2.6 owns the shared fixture harness and its
stable file format; concrete adapters reuse that harness, and production code
must never depend on fixture helpers. Before introducing any new fixture
abstraction, sweep the repository for an existing equivalent and record the
intended scope and re-use policy, as the repository's abstraction policy
requires. A later slice may extend the harness; it must not fork a parallel
format.

### Proof and test relationship

The design document's verification strategy owns the correctness surfaces and
the representation relationship; this guide owns the implementor-facing cases.
B1 is discharged by document review now and architecture lint in 1.2.7. B2 uses
the worked authority examples now and tenant fixtures in 1.2.8 and 2.2.2. B3
uses the five producer specifications above, then `rstest` cases and
`googletest` matchers over the shared corpus in 2.2.1 and 2.2.2. B4 warrants a
small Verus transition kernel in 2.1.3 and 2.2.2, paired with `proptest`
operation histories and real daemon/collector crash tests. The kernel must
state and prove scope preservation, retry idempotence, commit-prefix safety,
and stale-writer exclusion. It must also pass non-vacuity cases for an empty
and a non-empty valid state, an accepted write, an identical retry, a rejected
conflict, two competing writers, and an advanced cursor without evidence or
disposition; a proof whose preconditions only the empty state satisfies
discharges nothing.

No proof artefact exists in this slice, and no theorem is claimed. A later
proof of a pure transition function does not establish that SQL transactions,
parsers, or retries satisfy the representation relationship; the owning slice
must record the production mapping and retain the integration tests. External
assumptions — token validation, adapter successor correctness, database commit
and durability, and filesystem observation — are tested at their real
boundaries rather than restated as theorems. Passing fixtures prove conformance
to this specification, not compatibility with every provider version.

## Fetching dependencies before tests

Some tests start their own `cargo`. Cargo resolves dependencies while it holds
the package-cache lock in `$CARGO_HOME`, so a nested `cargo` that resolves cold
can wait on another build for many minutes, or reach the network in the middle
of a test. `make test` therefore runs `cargo fetch --locked` first, for the
effective test target (`CARGO_BUILD_TARGET` when set, otherwise the host), and
a failed fetch stops the run before any test starts. Nested cargo calls in
tests then run offline. Prepare a direct `cargo test` or `cargo nextest` run
with the same fetch first. The estate lint rule `nested-cargo-offline-tests`
checks both halves. No Cargo configuration file here sets `build.target`; if
one ever does, the fetch must name that target too.

## MCP tool-surface contracts

[ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md) is the normative record
of the release-0.1 MCP tool set, its discovery modes, and its refusal
semantics. This section is the implementor handoff: it states the catalogue
model an MCP crate must implement, the independent oracle its tests must use,
worked protocol examples, and the verification owners. Nothing here is
implemented. The catalogue, handlers, and tests arrive with roadmap 1.2.2
onwards, and the tool implementations remain with 2.2.5, 2.4.2, 3.2.2, 3.2.3,
3.3.1, and 3.3.3. This handoff is a derived summary of ADR 016 and the design;
correct it if it diverges from either.

### Catalogue model and the independent oracle

Let U be the eight target-v1 names, R the seven required names, D the singleton
`memory_profile`, W the three writes, I the implemented subset of R, and ro the
server's read-only flag. Discovery is `L = I \ W` when ro is true, otherwise
`L = I`. Release 0.1 completeness means `I = R`; a dependency outage does not
change I. A `tools/call` may dispatch only when its name belongs to L, and
successful execution additionally requires valid arguments and authoritative
daemon permission.

| Tool                    | Mode  | Release 0.1 | Read-only discovery |
| ----------------------- | ----- | ----------- | ------------------- |
| `memory_store`          | Write | Required    | Hidden              |
| `memory_recall`         | Read  | Required    | Listed              |
| `memory_retract`        | Write | Required    | Hidden              |
| `memory_sessions`       | Read  | Required    | Listed              |
| `memory_import_session` | Write | Required    | Hidden              |
| `memory_explain`        | Read  | Required    | Listed              |
| `memory_health`         | Read  | Required    | Listed              |
| `memory_profile`        | Both  | Deferred    | Never               |

_Table 1: Release-0.1 catalogue modes and read-only visibility._

The catalogue owns wire names, modes, and operand metadata; application use
cases own policy. An independently maintained expected table owns the oracle: a
test must never calculate its expected set from the production registry, or a
registry that loses a tool would silently rewrite its own expectation. Shared
catalogue fixtures live in the future MCP crate, not in a shared utility crate
for one user. Before extracting a helper or port, record its ownership and
call-sites.

Ordering of `tools/list` is not contractual: compare the advertised names as a
set and assert that each appears exactly once.

### Worked discovery results

A writable release-0.1 server advertises the seven required tools. Each entry
also carries its catalogue-owned description and `inputSchema`; the excerpt
below fixes only the name set and cardinality, which is what the discovery
assertion compares.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      { "name": "memory_store" },
      { "name": "memory_recall" },
      { "name": "memory_retract" },
      { "name": "memory_sessions" },
      { "name": "memory_import_session" },
      { "name": "memory_explain" },
      { "name": "memory_health" }
    ]
  }
}
```

A read-only server advertises the four reads only. `memory_profile` is absent
in both modes.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      { "name": "memory_recall" },
      { "name": "memory_sessions" },
      { "name": "memory_explain" },
      { "name": "memory_health" }
    ]
  }
}
```

The runtime adapter follows the negotiated protocol revision for the whole
envelope. These excerpts fix the advertised names, not the SDK's serialization
details.

### Worked refusal and degradation results

An authenticated `tools/call` for a name outside L returns a JSON-RPC protocol
error with code `-32602` and invokes no application use case. Use one generic
message form for every unadvertised name so a deferred tool is not
distinguishable from a typo, and introduce no private JSON-RPC error code.
Never echo the requested name; it is caller-controlled data that could be a
path.

```json
{"jsonrpc": "2.0", "id": 3, "method": "tools/call",
 "params": {"name": "memory_profile", "arguments": {}}}
```

```json
{"jsonrpc": "2.0", "id": 3,
 "error": {"code": -32602, "message": "Unknown tool"}}
```

A read-only server refuses a write the same way, whether or not the client
listed tools first. The daemon would reject the mutation even if the adapter
dispatched it; refusing at the catalogue prevents the dispatch entirely.

```json
{"jsonrpc": "2.0", "id": 4, "method": "tools/call",
 "params": {"name": "memory_store", "arguments": {}}}
```

```json
{"jsonrpc": "2.0", "id": 4,
 "error": {"code": -32602, "message": "Unknown tool"}}
```

An unknown name is refused identically.

```json
{"jsonrpc": "2.0", "id": 5, "method": "tools/call",
 "params": {"name": "memory_unknown", "arguments": {}}}
```

```json
{"jsonrpc": "2.0", "id": 5,
 "error": {"code": -32602, "message": "Unknown tool"}}
```

A recognized, advertised tool whose execution fails returns a tool result with
`isError: true` and safe semantic details. The field names in the following
arguments belong to the owning slice's input schema; this example fixes the
error class and the no-mutation outcome, not the schema.

```json
{"jsonrpc": "2.0", "id": 6, "method": "tools/call",
 "params": {"name": "memory_retract",
            "arguments": {"target": {"kind": "theme", "id": "theme-1"}}}}
```

```json
{"jsonrpc": "2.0", "id": 6, "result": {
  "content": [{"type": "text", "text": "Unsupported retraction target kind: theme"}],
  "isError": true}}
```

The same split applies to an unsupported recall profile, a denied import path,
and a retraction the caller is not authorized to perform. A schema-valid
request for an operand this release cannot provide is a tool execution error.

An argument that fails the tool's declared input schema is also an
input-validation execution error: the adapter returns `isError: true` naming
the offending argument, and no use case runs. A request that fails the
protocol's own request schema, such as a `tools/call` with no `name`, is a
JSON-RPC protocol error, as is an unadvertised name. An argument-schema failure
is not a protocol error. The 2026-07-28 schema keeps these separate, and the
2025-11-25 tools page lists input validation under tool execution errors. Do
not collapse them: a client repairs an invalid argument from an execution
result, but it cannot dispatch a malformed request at all.

`memory_health` is the deliberate exception to a simple success criterion: an
unavailable configured Ollama or Qdrant produces a successful result naming the
degraded dependency. `isError: true` is reserved for a query that cannot
execute, and health never waits on embedding, repair, or an absent graph
service. Error text exposes no tenant identities, paths, transcripts, or
backend diagnostics.

### Positive execution witnesses

EP-M2 requires a positive and a negative example for each contract. This
section witnesses each tool's successful path; argument and result field names
belong to the owning slice's schema, so the examples fix the outcome class and
visible evidence, not a final schema.

A local authorized curated write returns a successful result naming the stored
memory and its evidence, with `isError: false`:

```json
{"jsonrpc": "2.0", "id": 7, "method": "tools/call",
 "params": {"name": "memory_store",
            "arguments": {"text": "Prefer SQLite for local deployments.",
                          "evidence": ["evidence-1"]}}}
```

```json
{"jsonrpc": "2.0", "id": 7, "result": {
  "content": [{"type": "text", "text": "Stored memory memory-1 with 1 evidence reference."}],
  "isError": false}}
```

An allowed import inside a configured root is read by the import adapter, which
emits one canonical delta through the push-ingestion port; the application
service accepts it and reports the session:

```json
{"jsonrpc": "2.0", "id": 8, "method": "tools/call",
 "params": {"name": "memory_import_session",
            "arguments": {"path": "<configured-root>/sessions/example.jsonl"}}}
```

```json
{"jsonrpc": "2.0", "id": 8, "result": {
  "content": [{"type": "text", "text": "Imported session session-1: 42 events accepted."}],
  "isError": false}}
```

A read-only session list returns a bounded page of entries and an opaque cursor:

```json
{"jsonrpc": "2.0", "id": 9, "method": "tools/call",
 "params": {"name": "memory_sessions", "arguments": {"limit": 20}}}
```

```json
{"jsonrpc": "2.0", "id": 9, "result": {
  "content": [{"type": "text", "text": "{\"sessions\":[{\"id\":\"session-1\",\"provider\":\"codex\"},{\"id\":\"session-2\",\"provider\":\"claude\"}],\"next_cursor\":\"opaque-cursor-1\"}"}],
  "isError": false}}
```

A curated-memory retraction succeeds and makes the memory absent from default
recall while its history remains:

```json
{"jsonrpc": "2.0", "id": 10, "method": "tools/call",
 "params": {"name": "memory_retract",
            "arguments": {"target": {"kind": "curated_memory", "id": "memory-1"}}}}
```

```json
{"jsonrpc": "2.0", "id": 10, "result": {
  "content": [{"type": "text", "text": "Retracted memory-1; history preserved."}],
  "isError": false}}
```

A `flat_v1` recall returns a bounded context with evidence and selection
diagnostics:

```json
{"jsonrpc": "2.0", "id": 11, "method": "tools/call",
 "params": {"name": "memory_recall",
            "arguments": {"query": "local database choice", "profile": "flat_v1", "budget": 800}}}
```

```json
{"jsonrpc": "2.0", "id": 11, "result": {
  "content": [{"type": "text", "text": "1 context block: memory-2 (score 0.82, evidence evidence-2)."}],
  "isError": false}}
```

Explanation returns the evidence and projection state behind a memory:

```json
{"jsonrpc": "2.0", "id": 12, "method": "tools/call",
 "params": {"name": "memory_explain", "arguments": {"memory_id": "memory-2"}}}
```

```json
{"jsonrpc": "2.0", "id": 12, "result": {
  "content": [{"type": "text", "text": "memory-2: evidence-2; projection indexed; score 0.82; filters: none."}],
  "isError": false}}
```

Repeating the identical import is idempotent on acceptance effects, as ADR 007
requires for an identical push request identity; the retry adds no evidence and
no cursor transition.

Each witness's negative case must fail without a mutation or prove isolation:

- `memory_store`: a principal without `memory.write_curated` is refused, and a
  store whose argument shape fails the input schema returns an input-validation
  error. Neither writes evidence.
- `memory_recall`: a request for `hierarchical_v2` returns the unsupported
  profile error in [ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md)'s
  Table 4.
- `memory_retract`: a theme target returns the unsupported target error in ADR
  016's Table 4, and an unauthorized retraction is refused.
- `memory_sessions`: a filter naming a workspace outside the authenticated scope
  is denied, per ADR 006's widened-workspace rule, and never returns foreign
  sessions. An empty successful page is not an acceptable outcome.
- `memory_import_session`: a path outside every configured root is refused as
  in ADR 016's Table 4.
- `memory_explain`: an unknown memory identifier returns a not-found tool
  error, not a fabricated explanation.
- `memory_health`: a query that cannot execute returns `isError: true`, while a
  degraded but reachable dependency does not.

### Verification owners and test methods

| Contract                                                        | Test obligation                                                                                         | Owner        |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------ |
| Catalogue partition, modes, and the 8-name × 2-mode truth table | `rstest` table over all names and modes, plus all 128 implemented-subset masks; exact listing equality. | 2.4.2        |
| Refusal of unadvertised names and zero dispatch                 | Mixed `proptest` strategy over arbitrary and near-miss names with an independent exact-name oracle.     | 2.4.2        |
| Read-only bypass and protocol error shape                       | `rstest-bdd` scenarios with a counting fake at the application boundary and real MCP serialization.     | 2.4.2, 3.3.3 |
| Import policy and configured-root denial                        | Unit and behavioural cases; end-to-end allowed, denied, and repeated import.                            | 2.2.5, 2.4.3 |
| Store, recall, and `flat_v1` support                            | Tool binding tests plus the real daemon path; unsupported profile refusal.                              | 3.2.2        |
| Explanation evidence, projection state, and filter reasons      | Structured assertions and `insta` snapshots of stable fields.                                           | 3.2.3        |
| Retraction, unsupported target kinds, and history preservation  | Binding tests at 3.3.1 and the full release loop at 3.3.3.                                              | 3.3.1, 3.3.3 |
| Health differentiation and degraded dependencies                | Behavioural cases for not-configured versus failed, plus an unavailable-Ollama case.                    | 2.4.2, 3.3.2 |
| Release completeness (`I = R`) and the seven-tool surface       | Independent release oracle that an empty or partial implementation cannot satisfy.                      | 3.3.3        |

_Table 2: MCP contract verification owners._

The truth table exhausts the finite catalogue and mode model, including all 128
implemented-subset masks. The property test is a different adversary: it
samples arbitrary UTF-8 names plus every canonical name and explicit empty,
case-changed, prefix, suffix, and near-miss examples, and compares each to the
independent exact-name oracle. It does not prove dispatch behaviour for every
possible name, because its input space is unbounded; it tests the relation on
sampled names. Neither method proves an unbounded policy claim, and no Verus
milestone belongs to this surface: selecting tool names introduces no new
unbounded algorithm or semantic lemma. If a later slice introduces one, stop
and plan its states, premises, postconditions, representation, and semantic
lemmas before implementing a proof. Catalogue tests do not prove SDK,
filesystem, database, or model-provider internals; exercise those at their real
boundaries.

Use `insta` snapshots for the structured and text representations of discovery,
unsupported-tool errors, explanation, and health where those output forms
exist. Redact unstable identifiers, never semantic status, scope, or error
fields. Snapshots supplement semantic assertions; they do not replace them.

### External client evidence

The local `mcp` 0.6.2 client and `mcp-tester` 0.8.0 crate can act as the real
MCP client once a server exists; neither is a dependency or gate here. The
ExecPlan records their configuration and limits, and adopting either belongs to
the MCP crate owner in 1.2.2 onwards.

## Source health contracts

[ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md) is the
normative record of the source-health foundation; the design document's §7
schema outline and §7.1 semantics are derived summaries. This section is the
implementor handoff: it names the independent model, states the obligations and
their future owners, and works every case through to an expected outcome. None
of it is implemented. The registry, observation, snapshot, and classifier code
arrives with roadmap 1.2.1 and 2.1.5; collector diagnostics with 2.3.3; MCP
exposure with 2.4.2, where ADR 016 already makes `memory_health` required for
release 0.1, and observe-mode end-to-end checks with 2.4.3. This handoff must
be corrected if it diverges from ADR 008 or the design.

### What source health must never conflate

Health answers whether a configured source was observed and under what terms.
It does not answer whether anything worth remembering happened. Four quantities
are distinct and must stay distinct in code, storage, and reports:

- **Observation success** — a check ran to completion and reported its term.
- **Evidence yield** — how many events the check accepted into evidence.
- **Cursor position** — the ingestion resume point, owned by ADR 007's
  acceptance path.
- **Coverage** — whether the observed scope could have contained everything
  that mattered. This is explicitly not claimed by this ADR.

A successful empty check therefore has observation success, zero evidence
yield, an unchanged cursor, and no coverage claim. While nothing of higher
precedence applies and, for a periodic source, its anchor is still within the
deadline, that combination classifies as `healthy`. Past the deadline it is
`stale`, and it must remain distinguishable from a source that never reported.

### Independent model

Model a finite registry `R` keyed by tenant and source, an ordered observation
history `O` per source generation and health epoch, query authority `A`, and
evaluation time `t`. Let `visible(A, R)` be the authorized registry subset.

Normalize the latest admissible observation into diagnostic facts `F`, which
retains prior success facts unless the generation or epoch changed. Define
`classify(F, policy, t)` by the ordered cases in Table 5, independently of any
database or Rust representation. Evidence content is not an input to
classification; neither is the evidence count.

Preconditions are valid authority, registered source ownership, structurally
valid inputs, and admissible observation identity and order. The policy input
is a tagged valid policy or an explicit configuration diagnostic, so invalid
configuration and clock anomalies are classifier inputs rather than excluded
preconditions. Postconditions are one of the six statuses with reasons, no
change to evidence or cursors caused by a health transition, and reports
restricted to `visible(A, R)`.

Represent database nulls as optional values, seconds as checked non-negative
integers, and immutable snapshot ownership as a composite relation. Refinement
must connect executable facts and times to this abstract state, including
checked arithmetic and the current generation and epoch; a spec mirror that
omits the representation relationship discharges nothing.

### Status vocabulary and precedence

Classification is total and ordered; the first matching case wins and
additional reasons are retained alongside it.

| Order | Case                                                                                  | Status          |
| ----- | ------------------------------------------------------------------------------------- | --------------- |
| 1     | Configuration is invalid                                                              | `misconfigured` |
| 2     | Source is disabled, or access is denied                                               | `blocked`       |
| 3     | No usable observation, invalid clock, or a periodic success with no verifiable anchor | `unknown`       |
| 4     | Periodic success is older than its deadline                                           | `stale`         |
| 5     | Current usable failure, such as a partial read, bad parse, or failed ingest           | `degraded`      |
| 6     | Successful completed check                                                            | `healthy`       |

_Table 5: Source-health precedence, in evaluation order._

Case 3 covers three independently reachable inputs: the source has no usable
observation in the current generation and epoch, the clock is invalid, or a
periodic success carries no verifiable anchor. A usable failure before any
success is `degraded`; the complete absence of an attempt is `unknown`. A later
fully successful check clears a current transient fault, and historical error
metadata does not keep a source degraded.

### Worked outcomes

Every row below is an independently specified expectation. The `f` column marks
the freshness mode: `P` periodic with the stated deadline in seconds, `O`
on-demand. Times are abstract seconds from a fixed origin.

| Case                        | f      | Facts                                                        | t    | Expected                          |
| --------------------------- | ------ | ------------------------------------------------------------ | ---- | --------------------------------- |
| Empty success, fresh        | `P300` | success anchored 100, parsed 0, skipped 0                    | 400  | `healthy`, no yield claim         |
| Empty success, boundary     | `P300` | success anchored 100                                         | 400  | `healthy`; age 300 is fresh       |
| Empty success, past         | `P300` | success anchored 100                                         | 401  | `stale`                           |
| Never observed              | `P300` | no observation                                               | 400  | `unknown`, reason `not_observed`  |
| Failure before any success  | `P300` | usable failure at 380                                        | 400  | `degraded`, freshness unknown     |
| Partial parse after success | `P300` | success anchored 100; partial parse at 401                   | 401  | `stale` plus parse reason         |
| Partial parse, still fresh  | `P300` | success anchored 300; partial parse at 400                   | 400  | `degraded`, parse reason          |
| Recovery                    | `P300` | success anchored 100; failure 401; full success anchored 420 | 421  | `healthy`                         |
| Disabled                    | `P300` | enabled false, prior success anchored 100                    | 400  | `blocked`, reason `disabled`      |
| Inaccessible                | `P300` | enabled true, access denied at 390                           | 400  | `blocked`, reason `access_denied` |
| Misconfigured               | `P0`   | deadline 0                                                   | 400  | `misconfigured`                   |
| Cadence too long            | `P300` | cadence 600, allowance 60                                    | 400  | `misconfigured`                   |
| Cadence fits                | `P660` | cadence 600, allowance 60, success anchored 500              | 700  | `healthy`; age 200 is fresh       |
| Lost anchor across restart  | `P300` | success with no retained anchor                              | 400  | `unknown`, reason `no_anchor`     |
| Future anchor               | `P300` | anchor 450, query 400                                        | 400  | `unknown`, reason `clock_skew`    |
| On-demand, last ok          | `O`    | success anchored 100                                         | 9999 | `healthy`, freshness unassessed   |
| On-demand, last failed      | `O`    | usable failure at 100, prior success at 50                   | 9999 | `degraded`                        |
| On-demand, silent           | `O`    | success anchored 100, no events since                        | 9999 | `healthy`; silence proves nothing |
| Skips recorded              | `P300` | success anchored 390, parsed 4, skipped 2, redacted 1        | 400  | `healthy`, skip count 2           |

_Table 6: Worked source-health outcomes._

The on-demand rows are the reason event silence is never evidence. A push
source that has sent nothing for a day is not stale; it has simply not been
asked. Only a periodic policy has a deadline, and only a periodic success has
an anchor to age.

### Freshness, overrides, and anchors

The default deadline is 300 seconds for enabled periodic Codex, Claude, and
Axinite pull checks. That is a Memoryd product default, not a provider
guarantee, and it must be presented to users as configurable policy rather than
as an operational promise.

An override is a positive whole number of seconds. `0` and negative values are
`misconfigured`, never "disabled". Omitting the value selects the mode default,
and an explicit on-demand policy is a different value from an omitted one: the
first says "this source has no deadline", the second says "use the default for
this kind".

A periodic policy carries three numbers — deadline, cadence, and a positive
completion and delivery allowance. The cadence plus the allowance must fit
inside the deadline. A 600-second cadence with a 300-second deadline cannot be
satisfied by any schedule and is `misconfigured`. A 660-second deadline with a
600-second cadence and a 60-second allowance is valid.

The anchor is the daemon-stamped check start, taken before the source is
inspected and bound to the authenticated source, generation, epoch, and
revision. It is never replaced by receipt time or by a retry time. This is
deliberate: it measures an upper bound on time since successful inspection
without trusting a remote clock. A check anchored at 100 and received at 500 is
stale under `P300`, and a retry at 501 does not make it fresh. A success whose
anchor was lost across a restart is `unknown`, never newly fresh.

### Ordering, epochs, and recovery

Health revisions are scoped by tenant, source, source generation, and health
epoch. The observer allocates a revision at check start and persists it, so a
restart does not rewind it. Observations are whole and ordered:

- an identical retry is a no-op;
- an older report cannot clear a newer fault;
- two different reports at the same revision conflict and are rejected;
- a new generation or a new epoch inherits no success.

Disabling and re-enabling a source advances the health epoch and fences old
writers, so a delayed report from before the re-enable cannot make the source
healthy. The same fence applies when a different registered observer takes
over. Neither changes ADR 007's source generation, evidence incarnation, replay
keys, or purge fence, and neither discards a durable ingestion checkpoint.

Health receipt never advances the evidence cursor or the accepted-batch
sequence. Only ADR 007's durable acceptance does that.

### Tenant, workspace, and report scope

Registry identity is tenant-scoped, so two tenants may both configure a source
with the same provider and the same opaque identifier. Those are two entries,
and neither can observe or read the other.

A workspace, when present, must belong to the source's tenant. A null workspace
means tenant-wide, which is an explicit scope and not a wildcard. Reports
enumerate authorized configured sources by joining from the registry, so a
source with no snapshot still appears as `unknown` rather than vanishing.

A workspace-filtered report includes that workspace plus explicit tenant-wide
records, and only where the caller is authorized for them. A cross-tenant
identifier yields no data and no identifying error; the response must not
distinguish "not yours" from "does not exist".

Reports carry evaluation time, source identity and kind, workspace scope,
enabled state, status, normalized reasons, freshness policy and age, success
times, lag, and skip counts. They never carry protected locators, credentials,
free-form provider errors, or transcript content. Skipped records are counts;
there is no per-record text.

Storage and query failures are errors. They must never be rendered as an empty
or healthy report, and an empty registry says "no configured sources" rather
than asserting aggregate health.

### Two-tenant counterexample

The following is the required hostile example, specified here so the later test
has a fixed target. Tenants `A` and `B` each register provider `codex` with
opaque source identifier `s1`, in workspace `w1`, with a `P300` policy.

1. `A` completes a successful empty check at time 100.
2. `B` never reports.
3. `A` requests health at 400.

`A` must receive exactly one entry, `healthy`, with no evidence-yield claim and
no coverage claim. `B` must receive exactly one entry for its own `s1`,
`unknown` with reason `not_observed`. A mutation that drops the tenant
predicate from the registry join, the snapshot lookup, or the report projection
must make a test fail by showing `A` two entries, or by showing `B` a healthy
source it never observed.

### Source-health obligations, witnesses, and owners

Four semantic lemmas carry the contract. They are proof hypotheses to refine
when executable verification conditions exist, not a frozen decomposition. The
kernel and its substantive proof belong to roadmap 2.1.5; the proof target
`make verify-source-health` on `verification/source_health.rs` is a proposed
future artefact and does not exist yet.

V1 (scope preservation): an update affects only its authorized source, and a
report contains no foreign-tenant or unauthorized-workspace entry. Witnesses:
the two-tenant example above; two tenants sharing one source identifier;
distinct workspaces inside one tenant. Negative control: drop the tenant
predicate and require rejection.

V2 (no fabricated observation): a missing success cannot become `healthy`,
changing the evidence count alone cannot change health, and an empty successful
check stays distinguishable from a missing check. Witnesses: a registered
source with no observation, and a successful zero-record check. Negative
control: mutate "no observation" into success and require failure.

V3 (ageing): with facts and policy fixed, advancing valid time beyond the
deadline cannot improve health, and equality remains fresh. Witnesses: success
anchored at 100 under `P300`, queried at 399, 400, and 401. Negative control:
reverse the boundary comparator and require failure.

V4 (order and recovery): an older observation cannot overwrite newer facts, an
identical retry preserves state, a generation or epoch change inherits no
success, and a newer complete success clears a transient fault. Witnesses:
failure at revision 2, a late success at revision 1, success at revision 3, a
generation reset, and a disable/re-enable followed by a delayed old-epoch
report. Negative controls: last-arrival-wins, and inherited success across a
reset.

Table 7 assigns each obligation and each deferred check to the slice that must
produce executable evidence. A documentation statement does not discharge an
obligation.

| Obligation                          | Contract     | Evidence expected later                                                      | Owner        |
| ----------------------------------- | ------------ | ---------------------------------------------------------------------------- | ------------ |
| Domain types and reporting ports    | ADR 008      | Types compile without infrastructure; classifier is a pure function          | 1.2.1        |
| Registry, observation, snapshot DDL | ADR 008, 013 | Paired SQLite and PostgreSQL migrations with composite keys                  | 2.1.1        |
| Classifier kernel and V1–V4         | ADR 008      | Verus proof, property histories, and repository tests                        | 2.1.5        |
| Report and reason numeric limits    | ADR 008      | Below, at, and above each bound; bounded reason vocabulary                   | 2.1.5, 2.3.3 |
| Collector diagnostics and anchors   | ADR 008      | Stale cursor, parse error, skip count, and denial surfacing                  | 2.3.3        |
| MCP health surface                  | ADR 008, 016 | Read-only `memory_health` report with capability enforcement                 | 2.4.2        |
| Observe-mode end-to-end behaviour   | ADR 008      | Healthy-empty and unobserved stay distinct through restart and serialization | 2.4.3        |

_Table 7: Source-health obligations and their future owners._

### Source-health negative controls

A conforming implementation must fail these seeded defects. They are required
cases, not optional hardening.

- Trusting a provider-supplied tenant, workspace, generation, or epoch instead
  of the resolved context.
- Registering a source implicitly because an observation arrived for it.
- Treating an identical health retry as new evidence, or as a cursor advance.
- Clearing a newer fault with an older report.
- Inheriting success across a source generation or health epoch change.
- Reporting a re-enabled source as healthy before a new-epoch observation.
- Replacing a check-start anchor with receipt or retry time.
- Inferring staleness, or freshness, from event silence on an on-demand source.
- Rendering a storage or query failure as an empty or healthy report.
- Counting a policy skip as a parse failure, or as full coverage.
- Counting an empty successful read as a coverage claim, or as an absence proof.
- Exposing a protected locator, credential, provider error text, or transcript
  content in a report.
- Paging a source list before applying authorization, or with unstable
  ordering.

The last control overlaps the developer guide's pagination contract and must be
covered there as well as in the source-health suites.

### Source-health fixture ownership and reuse

Roadmap 1.2.6 owns the shared fixture harness and its stable file format. The
source-health cases above reuse it rather than forking a parallel format;
before adding any helper, sweep the repository for an existing equivalent and
record the intended scope, permitted callers, and reuse policy, as the
repository's abstraction policy requires. The domain owns the facts, policy,
and classifier; the application owns orchestration and the reporting boundary;
adapters own provider inspection and clock sampling. Production code must never
depend on fixture helpers.

An observation is a report of a check, so a fixture that asserts health must
carry the check-start anchor, the outcome, the counts, and the revision
identity. A fixture that asserts freshness must carry the deadline and the
query time. A fixture that asserts scope must carry the authenticated context
separately from the payload's provenance fields, so a test can show that the
payload does not establish authority.

### Source-health proof-to-test relationship

ADR 008 warrants a small Verus kernel for the pure classifier and its scope
projection because the contract quantifies over all admissible times and
observation histories. The kernel must state and prove V1–V4 and must connect
the representation relationship — nullable columns as optionals, checked
non-negative seconds, and composite snapshot ownership — to the abstract model.
A proof of an unrelated model, or one that assumes its own postcondition,
discharges nothing.

Non-vacuity is part of the obligation. The owning slice must exhibit a valid
precondition witness, a zero-duration configuration diagnostic that reaches
`misconfigured`, a disable/re-enable that reaches `unknown`, and three health
revisions (failure, empty success, recovery) that leave the ingestion sequence
and cursor unchanged. After a disable/re-enable, a delayed report from the old
observer must be rejected and the source must stay `unknown` until a new-epoch
observation arrives.

Executable tests accompany the proof rather than substituting for it. `rstest`
tables cover all six statuses, precedence combinations, exact boundaries,
overrides, no observations, disabled sources, empty reads, partial parses,
skips, future times, and on-demand silence. `proptest` supplies time ranges,
tenant permutations, retry and ordering sequences, and generation changes
against an independent model oracle, with recorded class coverage and no
generator that filters away material cases. Kani adds little to this unbounded
pure kernel plus property combination and is not selected.

Real SQLite and unprivileged PostgreSQL tests cover scope, composite keys,
restart, transaction rollback, and deterministic latest-snapshot selection. A
query failure must not become an empty result. `insta` snapshots cover redacted
human and structured reports when both formats exist, normalizing only
nondeterministic fields, and secret sentinels planted in provider errors and
paths must be absent from every output.

The future `tests/features/source_health.feature`, bound through `rstest-bdd`,
must include at least the quiet-versus-missing scenario below, plus time 401,
blocked access, partial parse, recovery, restart, wrong-tenant lookup, and
policy skips.

```gherkin
Feature: Source observations remain distinct from evidence yield
  Scenario: Quiet observation and missing observation
    Given tenant A has configured sources quiet and unseen
    And quiet started a successful empty check at time 100
    And unseen has never reported an observation
    And both sources have freshness deadline 300 seconds
    When tenant A requests health at time 400 in observe mode
    Then quiet is healthy with no evidence-yield claim
    And unseen is unknown with reason not_observed
    And neither result claims evidence coverage
    And no projection dependency is contacted
```

Treat the external interfaces as assumptions rather than proof targets: the
authenticated context, truthful adapter outcomes, authoritative clock sampling,
transaction isolation, and ordering persistence. Exercise those at their real
boundaries. Proofs do not establish real provider coverage, clock accuracy,
authentication, or database isolation.

## CodeScene coverage and the CV-005 contract

Main owns coverage publication (estate rule CV-005). A pull request measures
coverage for its own ratchet check only, in the `build-test` job of `ci.yml`
(`with-ratchet: 'true'`, `publish-artefact: 'false'`); it never contacts
CodeScene. `.github/workflows/coverage-main.yml` runs on every push to `main`
in the `codescene` environment, generates coverage again and uploads it with
`mode: upload`, guarded on `github.ref == 'refs/heads/main'` alone. The token
reaches the uploader only through its `access-token` input, never an `env`.
When the repository has no `CS_ACCESS_TOKEN` (no CodeScene project yet) the
uploader records a `CodeScene upload skipped` notice and a step-summary line
and the run still succeeds.

`make test-workflow-contracts` checks that shape. It runs the shared
`cv005-contracts check --repository .` from the commit named by
`CV005_CONTRACTS_REF` in the `Makefile` (a bump of that pin is a reviewed
change, never a silent upgrade), then the local wiring tests in
`tests/workflow_contracts`. It needs `uv`, Python 3.13 for the checker, and
`pytest` and `pyyaml`, pinned in the `Makefile`. Both runs go through the
vendored `scripts/uv_gate.py` helper (`UV_GATE`), which needs `python3` 3.9 or
newer, finds `uv` on `PATH` (outside `~/.lody`) and runs offline first with at
most one online attempt; there is no `UV` override. `make all` and CI run the
target; `.github/cv005.toml` holds the repository name and nothing else. A
Dependabot pull request merged by the automerge workflow fires no push event,
so that merge publishes nothing until the next push to `main` (shared-actions
issue 518 tracks the fix).

A `uv` that reports only `Git operation failed` for a Git source missing from
the cache is not retried online by the helper: warm the cache once by running
`uv tool run` on that source, or use a `uv` that names the offline reason.

`make lint` runs `make interrogate` first, which requires a docstring on every
definition under `INTERROGATE_TARGETS` (`scripts` and `tests` by default)
through the vendored helper. Add any new Python directory to the variable, and
run `make interrogate INTERROGATE_TARGETS="-vv scripts tests"` to list each
undocumented definition.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.
