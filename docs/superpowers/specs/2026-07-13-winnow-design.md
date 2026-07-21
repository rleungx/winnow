# Winnow Design

Created: 2026-07-13 | Updated: 2026-07-21 | Status: awaiting written-spec review

## 1. Summary

Winnow is a local-first, conservative router for agent Skills. It solves three
related problems:

1. Agents select a plausible but wrong Skill.
2. Agents load a complex Skill for a task they can handle directly.
3. A large model-visible Skill catalog consumes context before any Skill is
   needed.

Winnow keeps the complete catalog outside model context, decides whether a task
needs any Skill, and discloses only instructions that are sufficiently safe to
use. `no_skill` is a first-class result. When evidence is uncertain, Winnow
prefers to miss a Skill rather than load the wrong one.

The first release manages `SKILL.md` bundles and targets Codex. Catalog,
identity, routing, and storage interfaces remain host-neutral so later adapters
can support other agents without changing core semantics.

For Codex, Winnow is delivered as a Plugin with one compact stdio MCP router.
The user completes setup once, restarts Codex, and continues to run normal
`codex`. There is no wrapper command or system daemon.

## 2. Goals and scope

### 2.1 Goals

- Keep automatic Skill selection conservative and explainable.
- Make startup context size independent of the number of managed Skills.
- Preserve explicit host-native Skill invocation.
- Support zero, one, or multiple genuinely applicable Skills.
- Treat Skill files as authoritative and the local database as disposable.
- Detect changes made by editors, scripts, Git, and synchronization tools
  before a later routing decision.
- Index host-native Skills and explicitly configured additional directories.
- Deduplicate exact copies without merging merely similar Skills.
- Support approximately 10,000 deduplicated Skills on a developer laptop.
- Keep prompts, indexes, models, and routing local at runtime.
- Fail open so Winnow never prevents a normal Codex task from continuing.

### 2.2 Non-goals for v0.1

- A persistent daemon or user-managed background service.
- A `winnow codex` launcher, shell alias, or modified Codex binary.
- Moving, rewriting, or becoming the canonical store for Skill files.
- Executing Skill workflows inside Winnow.
- Remote Skill discovery, synchronization, marketplace, or Web UI.
- Team hosting or remote telemetry.
- User-selectable embedding or reranker providers.
- Managing arbitrary user prompts, agents, commands, MCP servers, or other
  plugin assets.
- Perfect recall or instantaneous consistency while Codex is not running.
- Depending on undocumented shared process state or a Codex fork.

## 3. Key decisions

- The filesystem is authoritative. SQLite and vector data are derived and
  rebuildable.
- Codex sees one compact Winnow router instead of metadata for every managed
  Skill.
- Winnow exposes exactly one model-facing MCP tool: `route_skills`.
- `UserPromptSubmit` does not perform retrieval and is not required by the
  baseline design.
- Codex owns the MCP process lifecycle. The process loads the semantic model
  once per verified client lifecycle and exits with its Codex client.
- A standard `SessionStart` Hook may be used only if the MCP feasibility spike
  proves that documented MCP session metadata is insufficient to obtain the
  exact native inventory. Such a Hook records inventory, emits no model
  context, and contains no routing logic.
- The runtime uses lexical and local semantic evidence. Similarity generates
  evidence; it never by itself authorizes Skill loading.
- Automatic decisions have three states: `none`, `selected`, and `ambiguous`.
- Implicit ambiguity never loads a Skill. An explicit but ambiguous capability
  request may return compact names for user clarification.
- Explicit `$skill-name` references remain owned by Codex and are excluded from
  duplicate implicit delivery.
- Routing uses versioned thresholds and ambiguity rules, not a fixed Top-K,
  maximum-one, Top-3, or Top-5 policy.
- Multiple Skills may be selected only when each independently passes policy
  and corresponds to distinct task evidence.
- Exact duplicate bundles collapse. Similar bundles do not.
- Thresholds, delivery budgets, and model choices are release policy, not user
  configuration.
- Any unavailable, stale, conflicting, or insufficiently supported result
  abstains.

## 4. Architecture

```text
Skill files ──> Scanner / reconciler ──> SQLite catalog + lexical index
      │                    │                         │
      │                    └────> local vectors ────┤
      │                                              │
      └──────── filesystem events mark dirty paths   │
                                                     v
Codex context + current task                    Conservative router
            │                                        │
            v                                        v
      route_skills(query)                  none | selected | ambiguous
            ^                                        │
            └──────── Codex-owned stdio MCP process ─┘
```

### 4.1 Core

The core owns host-neutral concepts and policies:

- Source membership and canonical Skill locations.
- Parsed Skill artifacts and invocation eligibility.
- Exact duplicate and name-conflict groups.
- Catalog generations and freshness.
- Lexical and semantic candidate evidence.
- Thresholds, ambiguity, set selection, and abstention.
- `RouteDecision`, independent of any host transport.

The core does not know Codex Hook JSON, App Server messages, `config.toml`,
Plugin paths, MCP framing, or `$PLUGIN_ROOT`.

### 4.2 Runtime

The runtime owns I/O and process behavior:

- Filesystem scanning and change observation.
- Incremental reconciliation.
- SQLite schema, transactions, and writer coordination.
- Lexical indexing and vector storage.
- Model initialization and query encoding.
- Local logs and diagnostic records.

The MCP server and management CLI call the same application services. They do
not implement separate routing or indexing semantics.

### 4.3 Host adapter

The host-neutral adapter contract is:

```text
HostAdapter
  adapter_id
  observe_inventory(scope) -> InventoryObservation
  control_catalog_exposure(enable | restore)
  parse_host_references(task) -> HostReference[]
  render(route_decision) -> HostOutput
```

An `InventoryObservation` contains exact Skill entries reported by the host for
one observed scope. A directory inferred from those paths never authorizes
unreported host-native Skills.

The Codex adapter:

- observes native Skills through a version-gated, behaviorally verified host
  mechanism;
- suppresses the automatic model-visible Skill catalog during takeover;
- preserves explicit `$skill-name` resolution;
- packages the MCP server and any required lifecycle Hook in one Plugin; and
- maps selected results to one compact MCP response.

### 4.4 Process lifecycle

Codex launches the Plugin-provided stdio MCP process. The server completes the
MCP handshake before expensive initialization, then warms the index and semantic
model in process. A first route request may wait for initialization within the
tool deadline; later requests reuse the warm state.

The process watches authorized Source roots while it is alive. It is not a
daemon: no process remains after Codex exits, and the user never starts or stops
Winnow separately.

## 5. Catalog model

### 5.1 Sources and eligibility

Winnow has two Source origins:

- `native`: exact Skill entries observed for the active host scope.
- `configured`: a local directory explicitly added to Winnow configuration.

Routing eligibility is the union of the current valid native observation and
configured Source set. Old database rows never grant eligibility by themselves.
Removing a configured Source revokes it immediately after the new configuration
is validated and published.

Configured Sources are scanned recursively. A directory containing `SKILL.md`
is one Skill root; scanning does not treat nested files within that bundle as
additional Skills.

Host-native invocation policy is preserved. A Skill that disallows implicit
invocation is never selected implicitly by Winnow.

### 5.2 Location and artifact identity

Winnow separates locations from content identity:

```text
location_id = hash(canonical real Skill-root path)
artifact_id = hash(normalized bundle content after ignore rules)
```

The rules are:

1. Reaching one canonical location through overlapping Sources creates one
   location.
2. Identical bundle content at several locations creates one artifact with
   several locations.
3. The same normalized Skill name with different artifact IDs forms a conflict
   group and is never silently merged.
4. Lexically or semantically similar artifacts remain independent.
5. A selected artifact is emitted once even if it is both native and
   configured.

When one artifact has several eligible locations, the adapter chooses a path
deterministically: a current native location first, then a configured location,
then canonical path order.

Bundle hashing ignores versioned VCS, editor, cache, and operating-system
artifacts. Executable assets remain part of bundle identity.

Directory symlink cycles are rejected. A configured Source does not follow a
directory symlink outside its canonical root. An exact path explicitly reported
by the host remains eligible even when it resolves outside another Source.

### 5.3 Parsing and validation

`SKILL.md` must contain valid frontmatter with a non-empty `name` and
`description`. Winnow indexes the normalized name, description, headings, and
body as distinct fields. Optional host metadata, including implicit-invocation
policy, is interpreted only by the corresponding adapter.

Invalid revisions are excluded and diagnosed. Winnow never silently falls back
to an older body after observing that a Skill changed.

## 6. Storage and reconciliation

### 6.1 SQLite

One per-user SQLite database stores:

- Sources and eligible locations.
- Parsed artifacts and validation status.
- Exact duplicate and conflict relationships.
- Lexical fields and precomputed vectors.
- Catalog generations and file fingerprints.
- Adapter observations and configuration ownership.
- Bounded local diagnostic events.

SQLite FTS5 is the v0.1 lexical implementation behind a small `LexicalIndex`
interface. WAL permits concurrent readers. A cross-process writer lease and
SQLite transaction publish one complete generation atomically.

The database has an internal schema version because it may need migration or
rebuild. This does not require a user-visible configuration version.

### 6.2 Startup reconciliation

At MCP startup Winnow:

1. Reads and validates configured Sources.
2. Obtains the native observation for the active Codex scope.
3. Compares stored fingerprints with current filesystem metadata.
4. Rehashes and re-embeds only changed bundles.
5. Publishes one complete generation.

Initialization may continue after the MCP handshake. A route request never
uses a partially published generation.

### 6.3 Changes while Codex is running

Filesystem events mark paths or whole Sources dirty; events do not directly
change routing state. Before a later route, Winnow coalesces and reconciles the
affected bundles, then publishes a new generation.

The Winnow configuration file is observed by the same mechanism. A changed
configuration is completely validated before its Source membership is
published.

Editor atomic saves, renames, deletes, Git updates, and synchronization scripts
are supported. An event queue overflow marks the whole Source dirty. If a
complete reconciliation cannot finish within the tool deadline, affected
results abstain instead of using stale data.

When Codex is not running, no watcher exists. All intervening changes are found
by the next startup reconciliation. No `winnow refresh` command is required.

This is a before-next-use consistency contract, not a promise that the database
changes at the instant a file is written.

| Change | Becomes eligible |
| --- | --- |
| Edit or delete an observed native Skill | Next route after reconciliation |
| Add a new native Skill | Next successful native inventory observation |
| Add, edit, or delete a configured Skill | Next route after reconciliation |
| Add or remove a configured Source | Next route after complete validation |

## 7. Routing

### 7.1 MCP contract

Winnow exposes one read-only tool:

```text
route_skills(query: string) -> RouteDecision
```

`query` is a concise task intent synthesized by Codex from the complete
conversation and current prompt. It is not the transcript. The tool description
instructs Codex to call only when a task may require an installed specialized
workflow, private capability, external operation, or domain-specific procedure.
Ordinary explanation, editing, writing, and general coding should proceed
without calling Winnow.

The MCP schema and server instructions contain no catalog, examples, scores, or
diagnostic prose. The server advertises only this tool.

### 7.2 Candidate evidence

The router:

1. Excludes exact host-managed references from duplicate implicit routing.
2. Normalizes the query with Unicode NFKC and case folding.
3. Retrieves lexical evidence from weighted name, description, heading, and
   body fields.
4. Encodes the query with the warm local multilingual semantic model and scores
   stored vectors built from each Skill's name, description, and headings.
5. Combines evidence with exact-name, description, conflict, and separation
   features.
6. Applies one versioned routing policy.

Candidate generation and logical selection have no fixed Top-K. Implementations
may use an index to avoid unnecessary work, but a truncation that could change
the threshold-derived result must be reported internally and must not
auto-select a Skill.

The first model candidate is `minishlab/potion-multilingual-128M`, pinned to
revision `73908c3438cf03b6a01bcb9611d62b23d0726f08`. Its MIT-licensed F32
SafeTensors artifact is 512,361,560 bytes with SHA-256
`14b5eb39cb4ce5666da8ad1f3dc6be4346e9b2d601c073302fa0a31bf7943397`.
It is acquired during setup, verified before use, and never downloaded during a
route. Release adoption remains conditional on the full routing quality gates.

### 7.3 Decision states

The model-facing result has three states.

#### `none`

```json
{"decision":"none"}
```

Winnow returns `none` when no Skill has sufficient evidence, the task does not
need a specialized workflow, required state is unavailable, or any safety rule
requires abstention. It includes no candidates, scores, explanation, or Skill
content.

#### `selected`

```json
{"decision":"selected","skills":[...]}
```

An artifact may be selected only when:

- its absolute relevance exceeds the direct-load threshold;
- competing artifacts are sufficiently separated;
- no unresolved same-name or policy conflict exists; and
- its evidence supports the requested action, not merely a related topic.

Several artifacts may be selected only when each independently passes these
conditions and distinct task evidence supports each one. Two Skills competing
for the same evidence are ambiguous, not a multi-Skill result.

For a selected artifact, Winnow returns the complete `SKILL.md` and verified
base path when it fits the versioned MCP result budget. A larger artifact is
returned as a mandatory full-file path directive. Winnow never summarizes or
truncates Skill instructions. If an otherwise valid selected set exceeds the
aggregate result budget, Winnow returns `ambiguous` rather than silently
dropping part of the set.

#### `ambiguous`

```json
{"decision":"ambiguous"}
```

Implicit ambiguity returns no Skill body. When the user's request explicitly
requires a specialized capability but does not identify a safe variant, the
response may additionally contain compact candidate names and purposes so Codex
can ask one clarification question. It never contains full candidate bodies.

### 7.4 Threshold calibration and explanations

BM25 and cosine similarity are not probabilities. Winnow does not label their
raw values as confidence. Scoring weights, the direct-load threshold, ambiguity
margin, and result budget are frozen into a `routing_policy_version` after
validation and held-out evaluation.

The release process optimizes coverage only after satisfying the accepted error
budget. A failed quality gate blocks the release; it does not cause thresholds
to be relaxed.

The model-facing tool result is deliberately terse. Detailed features, scores,
threshold decisions, conflicts, and abstention reasons are available only from:

```text
winnow route "<task>" --explain
```

## 8. Codex integration

### 8.1 Catalog takeover

Codex normally starts with a bounded list containing each available Skill's
name, description, and path, then loads a full `SKILL.md` after selection.
Winnow takeover suppresses that automatic model-visible catalog while
preserving Codex's native inventory and explicit `$skill-name` resolution.

The current adapter uses a version-gated behavioral probe for catalog
suppression because the required behavior is not guaranteed solely by the
public config reference. If the probe fails, setup refuses takeover rather than
installing a partial or duplicate router.

After takeover, Winnow-related startup context contains only the compact MCP
tool and server instruction. Its size is constant with respect to the number of
managed Skills.

### 8.2 Plugin and MCP

The installed Codex Plugin contains:

- `.codex-plugin/plugin.json`;
- one `.mcp.json` stdio server definition;
- the Winnow executable; and
- a `SessionStart` Hook only when the integration spike proves it necessary and
  a documented session binding is available.

There is no `UserPromptSubmit` routing Hook. The Plugin MCP definition uses a
Plugin-relative executable path and exposes only `route_skills`. The tool is
marked read-only; setup verifies that normal routing does not require a
per-call approval under the user's effective policy.

The integration spike must verify that the MCP process can reliably identify
the active working scope and obtain the exact native inventory. The accepted
resolution order is:

1. documented MCP session or roots metadata;
2. the verified process working directory plus the host inventory API; or
3. one documented `SessionStart` inventory handoff with a stable scope key.

If none provides a reliable binding, implementation stops for design review.
Winnow must not use a process-global "latest session" record, guess a repository,
or merge native inventories from unrelated Codex sessions.

### 8.3 Setup

The supported flow is:

```text
install Winnow
  -> winnow init --adapter codex
  -> restart Codex
  -> continue using normal `codex`
```

`winnow init --adapter codex`:

1. Detects Codex and probes the required Plugin, MCP, inventory, explicit
   invocation, and catalog-suppression behavior.
2. Installs the Plugin and verifies that exactly one Winnow MCP server is
   enabled.
3. Shows the pinned semantic artifact's size, source, license, and checksum;
   downloads and verifies it after user approval.
4. Builds the initial index from the native observation and configured Sources.
5. Explains takeover and asks permission to update Codex user configuration.
6. Writes configuration atomically and records only the values Winnow owns.
7. Reports that a new Codex process is required.

Setup is idempotent. An incomplete setup does not suppress the native catalog
or claim that Winnow is active.

### 8.4 Uninstall and launch boundary

`winnow uninstall --adapter codex` removes the Plugin integration and restores
only configuration values still equal to Winnow's recorded writes. It never
edits or deletes a Skill Source. Later user changes are preserved and reported.

v0.1 supports ordinary Codex launches using the probed binary, Codex home,
working directory, and persistent configuration. Per-launch overrides that
change Skill visibility or catalog exposure are outside the supported boundary
and are reported by `doctor`.

## 9. Configuration and CLI

### 9.1 Configuration

The complete user-visible v0.1 configuration is:

```toml
[[sources]]
path = "/path/to/skills"

[[sources]]
path = "/another/path/to/skills"
```

An absent or empty file means no additional Sources. Stored paths are absolute
and canonical. Unknown fields and invalid paths produce diagnostics rather than
being ignored.

There is no visible `config_version`, threshold, model provider, budget,
watcher, daemon, or policy-profile setting. Internal formats remain versioned.

### 9.2 CLI

The user-facing commands are:

```text
winnow init --adapter codex
winnow uninstall --adapter codex
winnow source add <path>
winnow source list
winnow source remove <path>
winnow route "<task>" --explain
winnow doctor
```

`source add` validates and indexes a Source before publishing its eligibility.
`source remove` revokes configured eligibility without editing the directory.
There is no `winnow refresh` or `winnow codex` command.

Internal MCP and any lifecycle-Hook entrypoints are not public commands.

## 10. Failure, concurrency, and privacy

### 10.1 Conservative failure behavior

Any failure means no implicit Skill for the affected decision, never a relaxed
threshold or stale result:

- Index not ready: return `none`.
- Native inventory unavailable: omit native implicit routing.
- Changed invalid Skill: exclude that revision.
- Reconciliation incomplete: abstain from affected artifacts.
- Database corrupt or incompatible: rebuild the derived database; return
  `none` until a complete generation exists.
- Semantic model unavailable: do not broaden lexical auto-loading.
- Unresolved conflict: return `ambiguous` without Skill bodies.
- MCP failure: Codex continues without Winnow context.
- Catalog-suppression probe failure: setup does not enable takeover.

Explicit `$skill-name` remains available through Codex even when Winnow cannot
route implicitly.

### 10.2 Concurrency

Several Codex processes may run concurrently. Each verified Codex client
lifecycle has its own warm MCP process and filesystem observer, while all share
the derived database.

- SQLite WAL permits concurrent readers.
- One cross-process lease serializes reconciliation and adapter-state writes.
- A writer rechecks fingerprints after acquiring the lease.
- Readers bind to one committed catalog generation.
- Watcher duplication may cause redundant dirty notices but never duplicate
  artifact identity or model-visible delivery.

### 10.3 Safety and privacy

- Scanning and routing never write inside a Skill Source.
- Source authorization never expands from stale index rows.
- Symlink cycles and configured-root escapes are rejected.
- Query text is treated as data and never interpolated into a shell command.
- Raw task queries are not persisted by default.
- v0.1 sends no telemetry and performs no route-time network request.
- Model artifacts are pinned and checksum-verified.
- Configuration writes are atomic and compare-before-restore.

Bounded local diagnostics may record catalog and policy versions, selected
artifact IDs, timings, and abstention reasons. They do not store raw prompts.
`winnow route --explain` may display the task because the user supplied it
directly.

### 10.4 Doctor

`winnow doctor` reports concrete facts:

- Codex binary and capability-probe results.
- Plugin and MCP enablement.
- Catalog-suppression state and configuration ownership.
- Native inventory scope and most recent reconciliation.
- SQLite integrity, schema, generation, and lock state.
- Model revision, checksum, and load errors.
- Configured Sources, invalid Skills, duplicates, and conflicts.
- Recent abstentions, watcher overflows, and timeouts.
- Unsupported per-launch override conditions.

Diagnostics are not injected into ordinary model context.

## 11. Evaluation

### 11.1 Evaluation slices

Each slice is reported separately so an aggregate score cannot hide the target
failure modes:

- Ordinary no-Skill tasks: explanations, simple edits, generic writing, and
  general coding.
- Near-miss negatives: the topic resembles a Skill, but its specialized
  capability is unnecessary.
- Clear single-Skill tasks.
- Confusable Skills with similar names or responsibilities.
- Clear multi-Skill tasks.
- Explicit `$skill-name` references.
- Invalid, duplicate, stale, and same-name-conflict fixtures.
- English, Mandarin Chinese, Hindi, Spanish, Arabic, French, Bengali,
  Portuguese, Russian, and Urdu prompts, plus mixed-language cases.
- Approximately 10,000 irrelevant distractor Skills.

Third-party evaluation datasets may be downloaded during development when
their licenses permit it. They are never copied into the distributed tool or
downloaded by a user's runtime.

### 11.2 Critical quality gate

The release gate uses selective risk rather than ordinary search accuracy.
Two errors are critical:

1. Loading any Skill for a task that should use none.
2. Automatically loading the wrong Skill or wrong Skill set.

For each critical decision class, the held-out release evaluation requires:

- zero observed critical errors; and
- at least 10,000 independently sampled or independently authored decisions.

The first denominator is at least 10,000 no-Skill decisions. The second is at
least 10,000 automatic `selected` decisions, not 10,000 arbitrary prompts.

With zero errors in 10,000 observations, the rule of three gives a one-sided
95% statistical-confidence error-rate upper bound of approximately 0.03%. The
95% value is the confidence level, not the accepted correctness rate. The
report publishes the sample count and confidence bound rather than claiming
perfect real-world accuracy.

Thresholds are chosen on a separate validation set. The held-out release set is
not used to tune them.

### 11.3 Risk and coverage

Always returning `none` is not useful and does not pass release review. Winnow
publishes a risk-coverage curve:

- Risk is the rate of unnecessary or wrong automatic Skill loads.
- Coverage is the fraction of applicable tasks automatically served at that
  risk level.

The accepted error bound is satisfied first; coverage is then maximized without
relaxing it. Clear single- and multi-Skill regression fixtures are end-to-end:
each starts from the original user prompt in a clean Codex session, must cause
Codex to call `route_skills`, and must load the exact expected Skill set. A
required-router miss is a release failure even when Winnow itself made no
decision. Explicit-reference fixtures must load the exact referenced Skill
through Codex's native explicit path and need not call Winnow. Ambiguous cases
report coverage separately and may abstain.

Router invocation and router selection are measured separately:

- unnecessary MCP call rate;
- required-router miss rate;
- `none`, `selected`, and `ambiguous` distributions; and
- final Skill-load error rate.

This distinguishes Codex tool-selection behavior from Winnow routing errors.

### 11.4 Token evaluation

`codex exec --json` usage is compared for the same clean-session prompts in
four conditions:

1. Native Codex Skill catalog without Winnow.
2. Winnow installed and the router not called.
3. Winnow called and returning `none`.
4. Winnow selecting and loading a Skill.

The report includes input, cached input, output, and reasoning tokens when
available. It verifies that startup metadata is constant with catalog size and
that the one-tool schema is smaller than the native catalog at the 10,000-Skill
fixture. MCP process reuse is reported as a latency optimization, not a Token
saving.

### 11.5 Performance evaluation

With approximately 10,000 deduplicated Skills:

- Warm server-side routing P95 must be at or below 100 ms.
- No successful warm route sample may exceed 500 ms.
- MCP handshake must complete within Codex's configured startup timeout.
- Background initialization and first-route latency are reported separately.
- End-to-end model/tool/model latency is reported separately from server work.
- A changed-Skill reconciliation either completes before routing or safely
  abstains.

The completed fresh-process spike remains evidence for the persistent boundary:

| Mode | P50 | P95 | Result |
| --- | ---: | ---: | --- |
| Lexical | 2.283 ms | 2.631 ms | viable |
| Static semantic | 885.431 ms | 937.800 ms | reject per-prompt cold load |
| Hybrid | 889.338 ms | 1187.268 ms | reject per-prompt cold load |

The same diagnostic showed semantic and hybrid Recall@1 of 0.9 versus lexical
Recall@1 of 0.4 across ten languages. It supports evaluating a warm semantic
process; it is not a release-quality accuracy claim.

## 12. Test and release strategy

### 12.1 Required MCP feasibility spike

Before implementing the full product, one narrow vertical spike must verify on
an unmodified supported Codex build:

1. A Plugin-provided stdio MCP server starts when the user runs normal `codex`.
2. Only one compact router tool is exposed.
3. The process stays warm across multiple relevant turns and exits with Codex.
4. Codex can supply a concise context-derived task query.
5. The server can bind a request to the correct working scope and exact native
   inventory without guessing.
6. Catalog suppression and explicit `$skill-name` coexist with the router.
7. Warm semantic and hybrid latency meet the server-side gate.
8. Real Token deltas are measurable for the four conditions in section 11.4.

If MCP cannot expose sufficient scope, the spike may test the documented
`SessionStart` inventory-only fallback. If neither path provides a reliable
binding, implementation pauses for a design change. It must not add a daemon,
Codex wrapper, source patch, or process-global session guess as an unreviewed
fallback.

### 12.2 Core tests

- Parsing, validation, and invocation eligibility.
- Unicode normalization and all supported language analyzers.
- Exact location and bundle deduplication.
- Overlapping Sources and dual native/configured membership.
- Same-name conflicts and similar-but-distinct artifacts.
- Lexical, semantic, hybrid, threshold, margin, and abstention behavior.
- Zero, one, and distinct-evidence multi-Skill decisions.
- Deterministic rebuild and internal schema upgrades.

### 12.3 Reconciliation tests

- Add, edit, delete, rename, atomic save, Git update, and bulk synchronization.
- Watcher event coalescing and overflow recovery.
- Changes while Codex is stopped and startup reconciliation.
- Incomplete generations, writer races, lock timeout, and crash recovery.
- Broken symlinks, cycles, and configured-root escapes.
- Database deletion and corruption recovery.

### 12.4 Codex integration tests

- Plugin install, enable, restart, and ordinary `codex` launch.
- Exact working-scope and native-inventory isolation across repositories.
- Automatic catalog suppression and explicit `$skill-name` preservation.
- One-tool schema, compact `none`, selected delivery, and ambiguity.
- MCP crash, initialization timeout, missing model, and unavailable inventory.
- Idempotent init and conservative uninstall.
- macOS and Linux packaging.

### 12.5 v0.1 release scope

v0.1 includes:

- macOS and Linux packages.
- One executable and one Codex Plugin adapter.
- One stdio MCP router tool.
- SQLite FTS5 plus one pinned local multilingual semantic model.
- Native inventory and configured local Sources.
- Filesystem observation and incremental reconciliation while Codex runs.
- Exact deduplication, conflict handling, and conservative three-state routing.
- Setup, uninstall, Source management, explain, and doctor commands.
- Public quality, Token, and performance fixtures.

The release is complete only when:

1. Users perform one setup flow and then use normal `codex`.
2. Initial model-visible routing metadata remains constant as Skill count grows.
3. Explicit `$skill-name` still works.
4. No unsupported session or workspace inference is used.
5. Changed files obey the before-next-use consistency contract.
6. Exact duplicates appear once and conflicts are never silently selected.
7. Failures abstain and never block the Codex task.
8. Critical quality, Token, and performance gates pass.
9. Installation and conservative uninstall pass on macOS and Linux.
10. The complete database can be deleted and rebuilt from files and fresh host
    observations.

## 13. Future evolution

- Additional host adapters using the same catalog and routing contracts.
- A public Codex selector-provider interface, if Codex exposes one.
- Alternative lexical or vector indexes only after comparative benchmarks show
  a user-visible benefit.
- A smaller or more accurate local model after the same release evaluation.
- Other plugin asset types after Skill routing is proven.
- Windows packaging after the Codex adapter is stable on macOS and Linux.
- A background service only if measured requirements cannot be met by the
  Codex-owned MCP lifecycle and the product trade-off is explicitly revisited.

## 14. References

- [Codex Skills](https://learn.chatgpt.com/docs/build-skills)
- [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp)
- [Codex Hooks](https://learn.chatgpt.com/docs/hooks)
- [Codex Plugins](https://learn.chatgpt.com/docs/build-plugins)
- [Codex non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
