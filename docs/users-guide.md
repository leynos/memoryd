# User Guide

This guide explains how to use the generated Memoryd project after rendering it
from the template.

## Local safety defaults (planned)

These defaults are accepted policy in
[ADR 015](adrs/adr-0015-local-safety-defaults.md) but are **not yet enforced**:
the daemon, collector, and MCP server do not implement workspace derivation,
redaction, deny patterns, or purge. Treat this section as the target contract
for planned behaviour; the build and test commands later in this guide are the
tooling that actually runs today.

### What a workspace is

A workspace is a tenant-owned evidence namespace. Its authoritative identity is
the pair of authenticated tenant and workspace; a workspace name on its own is
never authority. Memoryd derives a workspace from a versioned descriptor:

- for a Git repository, the normalized `remote.origin.url`, a digest of the
  canonical local repository root path, and an optional profile name;
- for a non-Git directory, a digest of the canonical root path and the profile
  name.

Consequences to plan for:

- **A moved root is a new workspace.** Renaming or moving the local directory
  changes the derived workspace, and existing evidence stays with the old one.
  Use an explicit operator mapping when the two must line up.
- **A changed normalized origin is a new workspace.** Changing
  `remote.origin.url` changes the derived workspace only if its normalized
  identity changes. Rotating HTTP credentials does not change that identity,
  because authentication userinfo is omitted; switching between SSH and HTTPS
  forms of the same repository does. Different bindings do not merge
  implicitly; an authorized join can associate them with one configured
  workspace, and a collision causes registration to fail.
- **Linked worktrees are separate workspaces.** Git's shared common directory
  does not merge them, so a checkout and its linked worktree do not share
  evidence by default.
- **Cross-machine identity depends on the path, not the machine.** The root
  path is part of the identity, so different canonical paths produce different
  descriptor bindings. They remain separate unless an operator explicitly joins
  them; a collision causes registration to fail. Two different machines are not
  separated by themselves: if the same repository is cloned to the *same*
  canonical path under the same tenant, origin, and profile, the two clones
  derive the same descriptor and register as one workspace. Nothing in the
  identity records which machine it came from. To keep two machines separate,
  give them different canonical paths; to share evidence between divergent
  paths deliberately, use an explicit operator mapping rather than relying on
  the paths happening to match.

Operators can map an exact descriptor to a chosen workspace identifier, scoped
to one tenant. An intentional merge requires listing the descriptors
explicitly. Memoryd never learns a merge from provider payloads, and a digest
collision is an error rather than an automatic merge.

### What is excluded and redacted

Redaction runs before storage and before embedding, and neither can be disabled
in the first release. The planned default configuration is:

```toml
[privacy]
redact_before_store = true
redact_before_embedding = true
store_raw_text = "redacted" # none | redacted | encrypted
```

`redacted` is the default and keeps sanitized text for search and explanation.
`none` keeps identities and minimal structural metadata but drops all free-text
payloads, so text-derived recall and summaries are unavailable for that
workspace. `encrypted` is **rejected as unsupported** until a separate
key-management decision exists; selecting it is a configuration error, not a
silent fallback. There is no plaintext mode.

The first detector corpus covers provider API keys, OAuth bearer and basic
values, JSON Web Tokens, PEM and OpenSSH private-key blocks, dotenv and
password assignments, cookies, cloud credentials, credential-bearing database
URLs, and high-entropy blobs. Known secret prefixes are redacted aggressively,
so a short or malformed token after a known prefix is removed too. Expect false
positives: a random-looking 32-byte string can become `[REDACTED]` when it is
not a secret. Redaction is a mitigation, not a guarantee, so do not treat
Memoryd as making a sensitive workspace safe to store.

A redacted value is a marker, not a masked copy of the original: inside JSON it
is the string `"[REDACTED]"`, even where the value it replaces was an object or
an array. Whole-value replacement avoids retaining the original value's
internal structure, which can itself disclose sensitive information, so do not
write code that depends on the JSON type of a field redaction may have touched,
and compare the marker by value rather than by raw bytes.

These paths are excluded by default and cannot be re-enabled in the first
release: `.env`, `.env.*`, `**/.env`, `**/.env.*`, `.git/**`, `**/.git/**`,
`.ssh/**`, and `**/.ssh/**`. The `.ssh` exclusion deliberately covers public
keys as well as private ones. Operators may add exclusions but not remove the
mandatory defaults. Deny patterns are case-sensitive, root-relative globs where
`*` stops at a path separator and `**` spans directories; a match always denies.

Always check whether the thing was excluded on purpose: an **intentional
exclusion** — a mandatory default exclusion, a deny-pattern match, or an
operator's audited skip of one source position — is recorded as deliberately
skipped and does advance the cursor, because re-reading it would only be
rejected again. A **processing failure** — a failed redaction, a detector or
policy error, a breached processing ceiling, or a store error — is not stored,
partially or otherwise, its source cursor does not advance, and it surfaces as
a source-health error. An operator can then fix the source or explicitly skip
that one source position; skipping is audited and is never automatic.

### Purging a workspace

Purge is irreversible and disabled by default. Read-only MCP mode exposes no
purge path, and tenant-wide purge stays administratively disabled in local
mode. A workspace purge requires an authenticated tenant, an allowed workspace,
and a purge capability before Memoryd will even show a preview.

The preview names the tenant, the workspace, the active stores that will be
affected, and the backup limitations. Interactive confirmation requires
retyping the complete displayed scope; empty input, end of input, a mismatch,
or cancellation changes nothing. Non-interactive use requires an explicit scope
and a confirmation bound to that exact preview.

Before purging, an operator must acknowledge that a restorable backup was
taken. The acknowledgement is bound to the preview scope and records the
backup's identifier or creation time. Writers must stop for the scope before
the backup and stay stopped through the purge; a write in between invalidates
the acknowledgement and requires a fresh backup and preview. Back up every
active store for the scope:

- Use SQLite's online backup API or `.backup` command rather than copying the
  database file while writers run, and a consistent custom-format `pg_dump` for
  PostgreSQL.
- Where graph storage exists, back up its directory under that store's own
  documented quiescence procedure. Graph and theme stores can be absent from a
  minimum deployment; their absence is neither an error nor a reason to start
  those services.
- Separate SQL and graph backups are not an atomic snapshot of each other.
  Sequence them under the same quiesced window and never describe the result as
  a single coordinated point-in-time copy.

There is no automatic backup and no automatic undo.

What purge cannot do: it does not securely erase filesystem blocks, it does not
delete the provider's original transcripts, and it does not reach backups an
operator made earlier. A pre-purge backup still contains the removed evidence,
so its access controls, retention, and deletion remain the operator's
responsibility. After a successful purge, Memoryd keeps a content-free
tombstone for that workspace and blocks re-collection until an operator
explicitly re-enables the scope; that re-enabling is a separate action, not a
side effect of a retry or a restart. If a purge cannot finish, it reports the
incomplete cleanup without exposing payloads, and retrying over the same scope
is safe to repeat.

## Conversation ingestion (planned)

Conversation ingestion is accepted policy in:

- [ADR 005](adrs/adr-0005-hexagonal-architecture-boundary.md)
- [ADR 006](adrs/adr-0006-tenant-isolation-and-corbusier-context.md)
- [ADR 007](adrs/adr-0007-standard-conversation-ingestion-port.md)

It is **not yet implemented**: the daemon and collector do not discover
sources, accept conversation deltas, or persist evidence. This section
describes the behaviour to expect once roadmap phases 2.2, 2.3, and 5.3 land.

### Who decides where evidence belongs

Every conversation is stored under the tenant and workspace proven by the
authenticated caller. A tenant or workspace named inside a transcript, an
import file, or an ingestion payload describes provenance only; it cannot place
evidence in a scope the caller is not authorized to write. Missing Corbusier
credentials are an authentication failure, not a reason to use the local
tenant. Local single-user mode selects the local tenant only when the
deployment is explicitly configured for it.

### Duplicates and conflicts

Submitting the same logical conversation twice is safe: an identical retry
reports the events as already seen and changes nothing. Reusing a request
identifier with different content is rejected as a conflict rather than
silently overwriting accepted evidence. A correction or deletion adds a new
versioned operation that references the earlier event, retaining it as
superseded provenance and excluding it from current recall. Purge, not a
deletion event, is the erasure path.

### Retries and interrupted work

Accepting a collector batch is atomic within one tenant and one authorized
workspace. If an acknowledgement is lost, replaying the identical batch adds no
duplicate evidence or jobs. A batch built on an outdated cursor is rejected, so
two collectors cannot both advance the same source. Acknowledgement follows
durable commit, never precedes it. A record that fails a safety check is
rejected at the collector before the batch is submitted, so valid neighbours
are not lost and later records wait for a disposition.

### Stalled, truncated, and unreadable sources

A partially written trailing record is not read past; the cursor waits for the
record to complete. A malformed complete record blocks progress until an
operator-visible disposition records the decision without retaining payload
text; that disposition is the audited explicit-skip path described in
[What is excluded and redacted](#what-is-excluded-and-redacted), and skipping
is never automatic. An empty read does not move the cursor unless it carries an
explicit valid source checkpoint or disposition. If a source file is truncated,
replaced, or no longer matches its recorded identity, Memoryd reconciles the
source generation instead of silently restarting from offset zero.
Reconciliation either confirms the same source generation and resumes from a
verified offset, or registers a new source generation and re-reads under that
identity; the outcome is audited and reported through source health, never
applied silently. Source health reporting for lag, parse errors, and stale
cursors is planned for roadmap 2.3.3.

Purged evidence is fenced from re-collection by the tombstone described in
[Purging a workspace](#purging-a-workspace); ingestion does not reopen a purged
scope.

## MCP tool surface (planned)

The first public MCP contract is accepted in
[ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md). It is **not yet
implemented**: the current binary is an application stub with no MCP server, so
no tool below can be called yet. This section describes the surface to expect
when the runtime slices for roadmap 2.2.5, 2.4.2, 3.2.2, 3.2.3, and 3.3.1 land.

Release 0.1 exposes seven tools.

| Tool                    | Access | What it will do                                                                     |
| ----------------------- | ------ | ----------------------------------------------------------------------------------- |
| `memory_store`          | Write  | Store curated memory with links to the evidence that supports it.                   |
| `memory_recall`         | Read   | Return a bounded `flat_v1` context pack with evidence and selection diagnostics.    |
| `memory_retract`        | Write  | Withdraw curated memory from default recall while preserving its history.           |
| `memory_sessions`       | Read   | Browse ingested sessions by provider, workspace, model, branch, and time.           |
| `memory_import_session` | Write  | Import one explicitly named transcript inside a configured root.                    |
| `memory_explain`        | Read   | Explain a stored memory or a recall selection with its evidence and filter reasons. |
| `memory_health`         | Read   | Report daemon, configured dependency, collector, source, and projection health.     |

*Table 1: Planned release-0.1 MCP tools.*

`memory_profile` is deliberately not part of release 0.1. Profiles depend on
graph-backed promotion, which arrives with roadmap 5.2.3. Themes, graph facts,
episodes, hierarchical recall, and post-1.0 epistemic-health reports are also
later features, and their absence does not make a release-0.1 deployment
incomplete.

### Read-only mode

A server started in read-only mode lists and accepts only the four reads:
recall, sessions, explain, and health. It does not list or run the three
writes, and it does not list `memory_profile`. The daemon enforces
authorization independently, so a client that calls a write without listing
tools first is refused as well; skipping discovery never grants access.

### Refusals and errors

A tool name the server did not advertise, including `memory_profile` and a
write hidden by read-only mode, is refused as unknown with a generic message:
nothing runs or is stored. An advertised tool that cannot complete the request
returns a tool error, as when retracting an unsupported target kind, importing
outside every configured root, asking for a non-`flat_v1` profile, or supplying
an argument that fails the tool's input schema. The protocol-error cases are an
unadvertised name and a malformed request such as a call with no tool name; an
argument-schema failure is not one.

Error messages do not reveal tenant identities, local file paths, raw
transcript text, or backend diagnostics. Retraction is a logical withdrawal for
recall, not an irreversible purge; permanent deletion keeps the separate
confirmation and backup requirements described in
[Purging a workspace](#purging-a-workspace).

### Import limits

`memory_import_session` imports one source named inside a configured root. It
does not read arbitrary filesystem paths, browse the filesystem, or expose
transcript files to the client. The import adapter validates the root and reads
the file, then emits the same canonical delta as any other producer through the
push path with an explicit request ID; it is not the collector batch path and
never advances collector cursor state. Redaction, acceptance, and idempotency
policy are shared: the same request identity adds no duplicate evidence, and
reusing it with different content is a conflict rather than an overwrite.

### Health during dependency outages

Health succeeds when a configured dependency is degraded: a `memory_health`
call reports an unavailable Qdrant or Ollama without failing and distinguishes
not-configured from failed. Absent graph or theme services are reported as not
configured, never as a startup requirement or as working functionality.

## Source health (planned)

Source health is accepted policy in
[ADR 008](adrs/adr-0008-source-health-and-coverage-foundation.md) but is **not
yet implemented**: the daemon and collector do not register sources, record
observations, or report health. This section describes the behaviour to expect
once roadmap items 1.2, 2.1, 2.3, and 2.4 land.

### Why a healthy source is not proof that nothing happened

Memoryd separates two questions that are easy to confuse:

- **Was the source observed?** A configured source was checked, and the check
  reported how it ended.
- **Was there anything worth remembering?** The check accepted some number of
  records, possibly zero.

A successful check that finds nothing new is healthy, provided no
higher-precedence state applies and, for a scheduled source, it is still within
its freshness deadline. A configured source that has never been checked is
reported as unknown, not as healthy. Neither outcome says anything about
evidence that may exist outside the observed scope and time, and a report never
claims an evidence-yield count. Source health never claims coverage.

This distinction is the point of the feature. Without it, a silent or broken
source looks exactly like a quiet world.

### The six states

| State           | Means                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------- |
| `healthy`       | The last completed check succeeded and, for a scheduled source, is not past its deadline |
| `stale`         | The last successful check is now older than its deadline                                 |
| `degraded`      | The current attempt partly failed, or a source with no success keeps failing             |
| `blocked`       | The source is disabled, or Memoryd cannot access it                                      |
| `misconfigured` | The configured freshness policy is invalid                                               |
| `unknown`       | There is no usable check yet, the clock is unreliable, or a required time is missing     |

*Table 1: Source-health states.*

When more than one applies, the precedence order is `misconfigured`, then
`blocked`, then `unknown`, then `stale`, then `degraded`, then `healthy`: a
disabled source reports `blocked` even if it was also stale, and an invalid
configuration reports `misconfigured` before anything else. A source can carry
extra reasons alongside its main state, so a stale source can also report a
recent parse failure.

### Scheduled and on-demand sources

Enabled Codex, Claude, and Axinite pull checks are scheduled by default with a
300-second freshness deadline. That number is a Memoryd default, not a promise
from any provider, and you can override it per source with a positive whole
number of seconds. `0` or a negative value is a configuration error rather than
a way to disable checking.

Corbusier push, Axinite outbox push, and manual imports are on-demand by
default. They have no deadline, so nothing about them ever becomes stale from
silence alone. For those sources, healthy means only that the last attempt
succeeded. Their ongoing freshness is reported as unassessed rather than
guessed.

If you configure a scheduled source, its check interval plus a completion
allowance must fit inside the deadline. A 600-second interval with a 300-second
deadline can never keep up and is reported as misconfigured; a 660-second
deadline with a 600-second interval and a 60-second allowance is valid.

### What a report contains

The `memory_health` tool named in [MCP tool surface](#mcp-tool-surface-planned)
is the read surface for this state;
[ADR 016](adrs/adr-0016-minimum-public-mcp-tool-set.md) selects it for release
0.1. A source-health result is one section of that report and stays separate
from daemon liveness and dependency health.

A report is evaluated at a stated time and lists every configured source you
are authorized to see, whether or not it has ever reported. For each source it
gives the source identity and kind, workspace, whether it is enabled, its
state, normalized reasons, its freshness policy and current age, the last
successful discovery, read, and parse times, any measured lag, and counts of
records that were skipped or redacted.

Reports never contain file paths, credentials, raw provider error text, or
transcript content. Skipped records appear as a count, not as a list of what
was skipped.

A report keeps two conditions distinct on its own: no configured source, and a
configured source that was never observed. Whether any *matching* evidence
exists is a separate question that only an evidence search can answer, so a
health report never claims it. A read failure is reported as an error; it is
never turned into an empty or healthy answer.

### Worked examples

The examples below use abstract times in seconds. They are illustrations of the
contract, not output from a running daemon.

- **Quiet but healthy.** A Codex source started a check at time 100, finished
  it, and found no new evidence. Age is measured from that check start, so at
  time 400 it reports `healthy` with an age of exactly 300 seconds, which is
  within the deadline and makes no evidence-yield claim. At time 401 the same
  source reports `stale`.
- **Never observed.** Another configured source has not been checked at all. At
  time 400 it reports `unknown` with reason `not_observed`. It is not reported
  as healthy and not reported as having no evidence.
- **Stale plus a fault.** The quiet source started a successful check at time
  100 and then hits a partial parse at time 401. It reports `stale` with a
  parse-failure reason: the state follows precedence, and the reason survives
  alongside it.
- **Degraded, then recovered.** A source fails before it ever succeeds; it
  reports `degraded` with unknown freshness. After a complete successful check
  it returns to `healthy`, and the earlier failure stops affecting its state.
- **Blocked.** A disabled source stays visible and reports `blocked` with a
  disabled reason, rather than disappearing from the report.

### Restart, re-enable, and delayed reports

Health bookkeeping is separate from ingestion bookkeeping. Recording a health
result never advances your ingestion cursor or changes which batches have been
accepted, and re-enabling a source for health purposes does not reset ingestion
position or reopen purged scope.

Disabling and re-enabling a source, or handing monitoring to a different
collector, invalidates earlier health results for that source. The source
reports `unknown` until a fresh check arrives, and a delayed report from before
the change is discarded. The same applies after a restart if the time a check
started was not retained: the result is unknown rather than newly fresh.

Health times are taken when a check starts, not when its result arrives, so a
slow delivery cannot make an old result look current.

## Generated Tooling

Generated projects use Rust 2024, a pinned nightly toolchain, strict lint
settings, and documented starter code. Library projects render `src/lib.rs`.
Application projects render `src/main.rs`, release automation, and
`[package.metadata.binstall]` metadata for binary installation.

See the [developers' guide](developers-guide.md) for the local build and linker
configuration.

## Makefile Targets

The generated `Makefile` exposes these public targets:

- `make all` runs formatting checks, linting, and tests.
- `make check-fmt` verifies Rust formatting.
- `make lint` runs rustdoc, Clippy, and Whitaker with warnings denied.
- `make test` runs `cargo nextest run` when cargo-nextest is installed and
  falls back to `cargo test` otherwise. Library projects also run doctests.
- `make build` builds the debug target.
- `make release` builds the release target.
- `make coverage` writes `lcov.info` using `cargo llvm-cov` and `lld`.
- Development builds use the default LLVM backend, `-Zthreads=8` and, on
  Linux, the `mold` linker, set in `.cargo/config.toml`; see the
  [developers' guide](developers-guide.md) for details.
- `make markdownlint` checks Markdown files.
- `make nixie` validates Mermaid diagrams.

See the [developers' guide](developers-guide.md) for the toolchain
prerequisites needed to run the full generated workflow locally.

## Building from source

The repository's Cargo defaults and the Makefile development targets
(`make test`, `make lint`, `make typecheck` and the debug build) use the
parallel `rustc` frontend (`-Zthreads=8`) and, on Linux, the `mold` linker. On
Linux, install `mold` and `clang` before building, because the configuration
names them and a build without them fails at link time. A release build
(`make release`) and the coverage build use neither flag, because an assigned
`RUSTFLAGS` displaces the configuration's flags. `make release` assigns
`RUSTFLAGS="${RUSTFLAGS-}"`, which passes the caller's value through unchanged
and adds nothing, so a shipped artefact keeps the platform linker. The coverage
build assigns its own flags and ignores caller-provided flags. To build with
the platform linker directly, assign an empty `RUSTFLAGS`:

```bash
RUSTFLAGS="" cargo build --release
```
