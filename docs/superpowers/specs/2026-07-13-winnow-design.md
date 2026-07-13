# Winnow Design

Status: approved design
Date: 2026-07-13

## 1. Summary

Winnow is a local-first Skill catalog and routing layer for AI coding agents.
It watches user-managed Skill directories, maintains a disposable local index,
retrieves lexically matching Skills, scores every match, retains every eligible
Skill whose relevance exceeds a policy threshold, and delivers only the useful
instructions to the active host.

The first host adapter targets Codex. Host-facing names and interfaces remain
generic so that later adapters can support other agents without changing the
catalog, routing, or storage core.

The first release manages only Skills. It does not attempt to manage MCP
servers, prompts, commands, agents, or general plugin assets.

### 1.1 Problem

Coding agents normally receive metadata for every natively visible Skill.
Large collections waste context, weaken selection quality, and increase the
chance that an irrelevant Skill is chosen. Keeping a large collection outside
the host's native roots avoids the initial context cost, but then requires a
reliable way to discover and deliver the right instructions for each prompt.

Winnow supplies that missing layer:

1. Observe local Skill directories.
2. Parse, validate, deduplicate, and index them.
3. Retrieve and score applicable Skills for a prompt.
4. Keep all candidates above the relevance threshold.
5. Deliver them through the best mechanism supported by the host.
6. Abstain when no result is reliable.

### 1.2 Goals

- Treat the filesystem as the source of truth for Skill content.
- Detect changes made by editors, scripts, Git, and synchronization tools.
- Scale to approximately 10,000 deduplicated Skills on a developer laptop.
- Avoid loading irrelevant Skills.
- Support zero, one, or multiple applicable Skills for a prompt.
- Make routing decisions explainable and reproducible.
- Fail open so Winnow never prevents a normal Codex prompt from running.
- Keep the core independent of Codex-specific Hook and output formats.

### 1.3 Non-goals

- Remote Skill discovery, installation, or Git synchronization.
- A Skill marketplace or Web UI.
- Team or multi-user hosting.
- Automatic Skill script execution or a script sandbox.
- Management of non-Skill asset types.
- Indexing, deduplication, or conflict analysis of host-native Skills.
- Observation of which Skill Codex ultimately used.
- Strict, instantaneous consistency with every filesystem write.

## 2. Key decisions

- Files are authoritative; the database is derived and rebuildable.
- A persistent daemon is the fast path; the same application services also
  support deterministic one-shot CLI execution.
- Only one process may write the catalog at a time.
- Exact duplicates collapse; semantic similarity never causes automatic merge.
- Routing returns a set, not a single mandatory winner.
- Lexical candidate generation has no fixed Top-K limit in v0.1.
- Eligible-set membership is threshold-based, not fixed Top-K.
- The router uses a backend-neutral LexicalIndex; SQLite FTS5 is the v0.1
  implementation.
- Host-native discovery remains under host management; only explicitly
  configured Sources enter the v0.1 catalog.
- Delivery budgets may truncate output, but do not redefine relevance.
- Low-confidence routing abstains.
- Codex receives injected context, paths, or compact candidates; Winnow does
  not claim that Codex activated them.
- Adding a local Source authorizes its Skills for routing and delivery.
- User configuration contains only Source paths in v0.1.

## 3. Architecture

~~~~text
Filesystem Sources
       |
       v
Scanner / Watcher ---- Reconciler
       |                   |
       +--------+----------+
                v
       Catalog Repository
                |
                v
Retriever -> Scorer -> RoutingPlan
                           |
                           v
                    Host Adapter
                           |
                           v
                     DeliveryPlan
                           |
                           v
                          Host
~~~~

### 3.1 Core domain

The core contains host-neutral types and policies:

- Source and Skill location identity.
- Parsed Skill artifacts and validation results.
- Duplicate and conflict groups.
- Catalog generation and freshness.
- Retrieval, scoring, thresholds, and abstention.
- RoutingPlan and delivery-budget inputs.

It has no Codex Hook parsing, plugin layout, stdout rendering, daemon socket,
or filesystem watcher implementation.

### 3.2 Runtime

The runtime owns I/O and process behavior:

- Filesystem scanning and watching.
- Incremental reconciliation.
- SQLite schema and transactions.
- Full-text indexing.
- Writer lease and immutable reader snapshots.
- Daemon lifecycle and local IPC.
- One-shot CLI fallback.
- Local diagnostics and logs.

The daemon and CLI call the same application services. They must not implement
separate indexing or routing semantics.

### 3.3 Host adapters

A Host Adapter:

1. Converts host input into a RoutingRequest.
2. Declares request-scoped HostCapabilities.
3. Evaluates path access for candidate locations.
4. Converts a RoutingPlan into a DeliveryPlan.
5. Renders that plan using the host's supported integration.

Codex-specific logic remains in the Codex Adapter. A future adapter can reuse
the same catalog and router.

### 3.4 Deployment

Winnow ships as one user-facing CLI distribution with an optional persistent
per-user daemon. The daemon is the normal low-latency path.

- Normal CLI commands connect to the daemon when available.
- Explicit CLI operations may acquire the writer lease and reconcile in-process
  when the daemon is unavailable.
- A prompt Hook may read an existing snapshot as fallback, but never performs a
  complete rebuild inside the prompt latency budget.

## 4. Public contracts

The contracts are logical schemas; the implementation language may encode them
using native typed structures.

### 4.1 RoutingRequest

~~~~text
RoutingRequest
  request_id
  adapter_id
  adapter_version
  session_id
  cwd
  workspace_root
  prompt
  explicit_skill_refs[]
  host_managed_skill_refs[]
  prior_deliveries[]
  latency_budget_ms
~~~~

The host adapter supplies only available information. The core must not depend
on a Codex transcript format. explicit_skill_refs contains references Winnow
should resolve against its catalog. host_managed_skill_refs contains references
whose syntax and resolution belong to the host; each carries its prompt span so
the core can exclude that span from lexical analysis while still routing the
remaining prompt.

### 4.2 RoutingPlan

~~~~text
RoutingPlan
  request_id
  catalog_generation
  catalog_fingerprint
  catalog_status
  lexical_analyzer_version
  scorer_version
  calibrator_version (nullable)
  routing_policy_version
  retrieval_truncated
  eligible_candidates[]
  rejected_candidates[]
  abstained
  reasons[]
~~~~

Each candidate includes artifact identity, locations, relevance score, matched
evidence, conflict state, and content size. RoutingPlan means "relevant according
to the router"; it never means "loaded by the host."

### 4.3 HostCapabilities

~~~~text
HostCapabilities
  host_managed_native_selection
  programmatic_activation
  developer_context_injection
  activation_observable
  tool_load
  max_delivery_tokens
~~~~

host_managed_native_selection means the host may independently discover and
select its own native Skills. programmatic_activation means the adapter has a
documented operation that can request activation of a specific Skill. These are
different capabilities and must not be inferred from one another.

Path readability is not a global capability or persistent catalog fact. Before
placing a location in required_paths or a candidate manifest, the adapter
evaluates it for the current request:

~~~~text
PathAccessDecision
  status = readable | approval_required | unreadable | unknown
  reason
~~~~

readable means the host can access the path without a new approval.
approval_required means access may succeed only after a host approval flow.
unreadable means path delivery is unavailable. unknown means the adapter cannot
establish the host's access before delivery and is treated conservatively like
unreadable for implicit routing. The decision may depend on the host surface,
sandbox, workspace, execution mode, and concrete real path.

### 4.4 DeliveryPlan

Delivery is a composition rather than one global mode:

~~~~text
DeliveryPlan
  inline_instructions[]
  required_paths[]
  candidates[]
  delegated_to_host[]
  omitted[]
  truncated
  activation_observable
~~~~

This permits one prompt to receive several directly delivered Skills plus
additional candidates. delegated_to_host records host-managed references but
does not claim that the host activated them. Omitted candidates remain present
in RoutingPlan.

## 5. Catalog and identity

### 5.1 Source

A Source in v0.1 is a user-added local directory. Host-native visibility alone
does not make a directory a Source or cause Winnow to index it.

- User configuration stores only the path.
- Configured Sources have per-user global scope and apply to every routing
  request until removed.
- source_id is derived from the canonical Source URI.
- Moving a Source creates a new Source identity.
- Scanning is recursive until a directory containing SKILL.md is found. That
  directory becomes one Skill root and discovery does not recurse into its
  subtree, preventing overlapping parent and nested bundles.

### 5.2 Skill location

location_ref is the pair:

~~~~text
(source_id, normalized_relative_path)
~~~~

Location owns filesystem facts such as the real path, modification fingerprint,
and readability by the Winnow runtime. Host path access is evaluated per request
by the adapter and is not persisted as location metadata.

### 5.3 Skill artifact

artifact_id identifies a content revision, not a stable logical Skill:

~~~~text
artifact_id =
  hash(hash_policy_version,
       ordered relative file paths,
       file bytes)
~~~~

The bundle includes the Skill directory after applying versioned built-in
ignore rules for VCS metadata, editor files, caches, and OS artifacts. The hash
does not include its absolute Source path.

Changing any included file creates a new artifact_id. Multiple locations can
point to the same artifact.

### 5.4 Symlinks

- Paths are resolved to real paths before location deduplication.
- Two paths resolving to the same Skill directory collapse to one physical
  location with multiple aliases.
- Symlink cycles are invalid.
- Recursive scanning never follows a link outside the configured Source root.
- A broken or escaped link is reported and excluded from routing.

### 5.5 Duplicate and conflict rules

1. Same real path: one location.
2. Same whole-bundle artifact_id: one artifact with multiple locations.
3. Same Skill name with different artifact_id: conflict group; never merge.
4. Semantic or lexical near-duplicates, when detected: diagnostic only; never
   merge automatically. v0.1 requires exact deduplication and name-conflict
   detection, not semantic duplicate classification.

A bare explicit name that resolves to a conflict group is ambiguous. The user
must provide a qualified location or Winnow returns the variants without
silently picking one.

## 6. Storage and consistency

### 6.1 Source of truth

- Skill content: local filesystem.
- Source registration: the small user configuration file.
- index.db: disposable derived catalog and FTS data.
- Session delivery hints: in-memory TTL state; losing them is safe.

Deleting index.db and rebuilding from the same Sources must reproduce the same
artifact identities and catalog fingerprint.

index.db maintains its own internal schema version. Parsed records also carry a
parser version, lexical records carry lexical_analyzer_version, and future
vector records carry a separate embedding/index version. A version change
rebuilds only the affected derived representation; it does not change
artifact_id unless file content changed.

### 6.2 Generations

Every successful update publishes a complete immutable catalog_generation.
Readers bind to one generation for an entire routing request. They never
observe half-applied filesystem batches.

Catalog status is internal and observable:

- fresh
- stale_acceptable
- reconciling
- stale_rejected
- unavailable

Normal routing may use a last known complete snapshot within the internal
freshness window. Explicit CLI diagnostics can require a fresh reconciliation.

### 6.3 Update flow

1. Watcher receives create, edit, delete, rename, or directory events.
2. Events are debounced and coalesced.
3. Affected Skills are rescanned and parsed outside the active generation.
4. A transaction writes the new artifact/location state and FTS entries.
5. The runtime atomically publishes the next generation.

Periodic reconciliation compares the filesystem with the catalog and repairs
missed watcher events. Route-time delivery performs a lightweight existence
and fingerprint check only for the selected files.

### 6.4 Invalid edits

- While a new revision is still being parsed, readers use the previous complete
  generation.
- Once a changed Skill is known to be invalid, its previous content is not
  delivered as if it were current.
- The location remains in diagnostics with its parse error.
- When the file becomes valid again, it re-enters the next generation.

## 7. Retrieval and routing

### 7.1 Pipeline

~~~~text
Prompt
  -> explicit-reference resolution
  -> query normalization and lexical analysis
  -> complete lexical match set
  -> feature scoring
  -> score normalization/calibration
  -> threshold filtering
  -> conflict handling
  -> RoutingPlan
~~~~

The router depends on a backend-neutral LexicalIndex contract. Given a catalog
snapshot and analyzed query, LexicalIndex returns a lexical match set, backend
score evidence, and whether the set is complete; it does not decide threshold
eligibility or delivery. v0.1 requires a complete set and implements the
contract with SQLite FTS5/BM25.

For implicit routing, v0.1 scores every artifact returned by the FTS MATCH
expression; it does not apply a fixed Top-K limit before feature scoring. FTS
narrows the catalog to lexical matches, so this is not an unconditional scan of
every artifact.

If a future performance benchmark demonstrates that an operational safety cap
is necessary, the cap must be derived from the benchmark, frozen into the
routing policy, and exposed as retrieval_truncated=true whenever reached. A
truncated RoutingPlan must not claim that it contains the complete eligible
set. v0.1 does not define or silently apply such a cap.

FTS stores Skill name, description, headings, and SKILL.md body as separate
weighted fields. Name and description carry more weight than body text.
Referenced files, scripts, and assets are not indexed for retrieval in v0.1.
Field weights are part of scorer_version and are selected on the validation
split rather than exposed as configuration.

Retrieval terminology is precise:

- A lexical match is an artifact returned by FTS before feature scoring.
- A candidate is a valid lexical match or conflict group that has been scored.
- An eligible candidate is a candidate at or above candidate_threshold.

Scoring features include:

- Exact or qualified Skill-name match.
- Name-token and phrase match.
- Description BM25 score.
- Prompt/description token overlap.
- The score margin between nearby results.
- Duplicate and conflict evidence.

Embedding and reranker interfaces may be added later. Provider failure must
always fall back to the local lexical pipeline.

### 7.2 Lexical analysis

Winnow owns lexical normalization and tokenization instead of relying on
FTS5's default tokenizer as the retrieval contract. It materializes analyzer
output into derived FTS shadow fields. Indexed Skill text and prompt queries
must pass through the same versioned analyzer.

lexical_analyzer_version v1 performs:

1. Unicode NFKC normalization while retaining original text for display and
   evidence.
2. Unicode case folding for case-insensitive matching.
3. Unicode word tokenization for Latin letters, numbers, and other non-Han
   scripts.
4. Adjacent bigrams for each contiguous Han-character run of two or more
   characters.
5. Composition of those token streams for mixed Chinese, English, paths, and
   identifiers.

Normalized Skill names and phrases remain available to exact-reference and
exact-phrase scoring outside the Han bigram stream. General body text does not
produce Han unigrams: a one-character implicit prompt is too ambiguous for
reliable Skill routing and normally abstains, while an explicit one-character
Skill reference still uses exact-reference resolution. v0.1 does not require
an external language-specific dictionary or user configuration.

For implicit routing, the analyzer deduplicates and escapes query tokens, then
constructs an OR expression for FTS MATCH. Prompt text is never interpreted as
raw FTS query syntax. Matching any analyzed token admits an artifact to the
lexical match set; BM25 and later features determine its rank and eligibility.
An implicit prompt that produces no searchable token abstains.

Changing lexical_analyzer_version rebuilds only the derived FTS representation.
It does not change artifact_id. The analyzer version is recorded in benchmark
results so routing decisions can be reproduced.

### 7.3 Score terminology

BM25 and provider scores are not probabilities. Winnow v0.1 exposes a bounded,
versioned relevance_score from 0 to 1. It must not call the value confidence
until a calibrator has demonstrated probabilistic calibration on held-out data.

The policy uses candidate_threshold and auto_load_threshold. Their values are
internal versioned defaults, not user configuration, and are selected on the
validation split:

- candidate_threshold is chosen to maximize recall while satisfying the
  candidate precision and no-Skill abstention release gates.
- auto_load_threshold is the lowest threshold satisfying both the automatic
  precision and clear single-Skill coverage release gates.

The selected values are frozen into routing_policy_version for a release and
evaluated once on the held-out test split. If no threshold pair satisfies all
gates, the release is blocked rather than weakening the gates silently.

### 7.4 Candidate-set semantics

~~~~text
eligible =
  every valid candidate or conflict group in the complete lexical match set
  whose relevance_score >= candidate_threshold
~~~~

There is no semantic "Top 3-5" rule and no maximum-one rule.
"Every" refers to all lexical matches, not to artifacts that have no lexical
match with the prompt. Lexical-retrieval recall measures this boundary before
feature scoring and threshold filtering.

- No eligible result: abstain.
- One or more eligible results: retain all in RoutingPlan.
- Every eligible item at or above auto_load_threshold may be delivered directly
  if the adapter supports it and the delivery budget permits.
- Remaining eligible items are delivered as compact candidates.
- A conflict group can appear in the candidate manifest, but no member is
  directly loaded until a qualified source/location resolves the conflict.
- Exact explicit references bypass relevance thresholds after validation and
  conflict resolution.

A conflict group's relevance is the maximum member relevance. Its manifest
entry contains the distinct variants and their qualified locations so the host
does not mistake the group for one merged artifact.

### 7.5 Delivery budgets

Routing policy v1 uses:

- Manifest budget: 1,000 tokens.
- Inline-instruction budget: 3,000 tokens.
- Total delivery budget: 4,000 tokens.

The adapter emits candidates in descending relevance order until the applicable
budget is exhausted. It records omitted candidates and truncated=true. Budget
omission does not change which candidates were relevant.

The adapter uses the host tokenizer when available and a conservative estimator
otherwise. An estimation error may leave budget unused but must never exceed
the configured delivery budget.

### 7.6 Abstention

Implicit routing produces no delivery when:

- No result reaches candidate_threshold.
- The catalog is unusable.
- All relevant results are invalid or otherwise undeliverable.
- The latency budget expires before a reliable plan exists.

Winnow never substitutes a merely similar Skill for a missing explicit Skill.

## 8. Codex Adapter

This section reflects documented Codex behavior as of 2026-07-13.

Codex initially receives Skill name, description, and path metadata and loads a
Skill's full instructions only after selection. A very large native Skill set
therefore consumes initial context. Winnow keeps the large library outside
Codex-native roots and leaves only a small user-chosen native set visible.

Current Codex Hooks can add developer context during UserPromptSubmit, but do
not expose a documented activate_skill operation or reliable activation result.
The adapter capabilities are therefore:

~~~~text
host_managed_native_selection = true
programmatic_activation = false
developer_context_injection = true
activation_observable = false
tool_load = false
~~~~

Codex path access is evaluated for each candidate and request. The adapter does
not assume that an absolute path outside the workspace is readable merely
because the Winnow Hook process can read it.

References:

- https://developers.openai.com/codex/skills
- https://learn.chatgpt.com/docs/hooks

### 8.1 Packaging

The Codex integration is packaged as a Plugin containing:

- .codex-plugin/plugin.json
- hooks/hooks.json
- A small Codex Hook entrypoint.

The Plugin does not own the shared index. Plugin-local data contains only
adapter installation metadata and the Runtime connection information.
Installation cannot assume that Codex trusts or enables the Hook; doctor reports
an untrusted or disabled Hook and points to the host's trust flow.

### 8.2 SessionStart

SessionStart:

1. Sends session_id, cwd, workspace root, and adapter metadata to the runtime.
2. Connects to or ensures the per-user daemon.
3. Asks the daemon to schedule incremental reconciliation of configured
   Winnow Sources.
4. Normally writes no model-facing output.

Startup, resume, clear, and compaction can all re-establish the adapter state.
The design does not depend on a session-end event for cleanup; session hints
expire by TTL. Background reconciliation belongs to the daemon; the Hook itself
does not remain active asynchronously.

### 8.3 UserPromptSubmit

UserPromptSubmit:

1. Parses prompt, session_id, cwd, and explicit Skill references.
2. Adds prior deliveries as weak routing hints for continuation prompts.
3. Requests a RoutingPlan from the daemon.
4. Uses a short read-only snapshot fallback if the daemon is unavailable.
5. Renders a DeliveryPlan into additional developer context.
6. Exits successfully without stdout on abstention or implicit failure.

The daemon request has a 500 ms routing budget and is expected to meet the
200 ms warm-route P95 release gate. The Hook has a two-second hard timeout for
startup and fallback cases. It does not use asynchronous Hook execution and
does not rely on Hook matcher filtering. It also assumes no execution order
relative to other matching Hooks.

### 8.4 Explicit references

- A Codex-native reference such as $name is recorded as a host-managed
  reference and delegated without catalog resolution or duplicate injection.
  Its prompt span is excluded from Winnow lexical analysis, while the remaining
  prompt may still route additional catalog Skills.
- A unique catalog-only exact Skill is delivered inline or by required path.
- A bare conflicting name returns an ambiguity diagnostic.
- A missing explicit Skill returns a short error and no semantic substitute.

### 8.5 Codex delivery

For implicit routing:

- relevance_score >= auto_load_threshold and content fits: inline SKILL.md.
- relevance_score >= auto_load_threshold, content is too large, and path access
  is readable: required absolute SKILL.md path.
- relevance_score >= candidate_threshold: compact candidate manifest.
- lower score or error: no output.

For implicit routing, approval_required, unreadable, and unknown paths are never
emitted merely to trigger a new approval or a failed read. The adapter may use
inline delivery without a readable base path only for a self-contained artifact
whose bundle contains SKILL.md and no other included files. Otherwise it records
the candidate as omitted with the path-access reason. An explicit reference may
use an approval_required path with a concise notice, but an unreadable or
unknown path produces a concise explicit error.

Each compact candidate contains only its name, readable verified absolute
SKILL.md path, purpose, matched evidence, and conflict marker. The surrounding
instruction asks Codex to select all and only applicable entries and read the
complete SKILL.md before following one. Values are escaped and delimited as
data.

Inline delivery includes only SKILL.md plus the verified Skill base path.
References, scripts, and assets remain path-addressable and lazy.

The adapter never mutates Codex Skill directories or creates prompt-time
symlinks. It records delivered_artifacts, not activated_skills.

## 9. Configuration and user interaction

### 9.1 Configuration

The complete v0.1 user configuration is:

~~~~toml
[[sources]]
path = "/path/to/skills"

[[sources]]
path = "/another/path/to/skills"
~~~~

There is no user-visible schema version in v0.1. A future incompatible schema
can introduce schema_version=2; absence means the original schema. Parsers
strictly reject unknown fields rather than silently ignoring them.

Adding a Source is the authorization boundary: Winnow may route and deliver
instructions from that directory. The CLI states this before adding a Source
and requires confirmation unless the user supplies a non-interactive approval
flag. Manually adding a Source to config.toml is the equivalent authorization.

There are no indexed-but-disabled, trusted, explicit-only, or blocked Source
states in v0.1. Remove a Source to stop indexing and using it.

### 9.2 Host-native Skills

Codex-native Skill roots do not automatically become Winnow Sources in v0.1.
The adapter does not scan or index them merely because Codex can see them, and
Winnow does not deduplicate or form conflict groups between native and catalog
Skills. Codex remains responsible for discovering, selecting, and loading its
native Skills.

Source identity is determined by explicit Winnow configuration, not by an
immutable property of a filesystem path. If a user explicitly adds a directory
that Codex can also discover natively, it becomes an ordinary per-user global
Winnow Source. source add and doctor warn when the Codex Adapter can recognize
such an overlap, but v0.1 does not promise exhaustive overlap detection or
deduplication. The recommended layout keeps configured Winnow Sources outside
host-native roots.

Host-native reference syntax is delegated to Codex and can appear in explain
output as delegated_to_host, but Winnow does not claim that the reference
resolved or activated. Not automatically importing native Skills avoids
cross-workspace visibility leaks and removes any dependency on reproducing
Codex's evolving Skill-discovery rules.

### 9.3 CLI

The minimal interface is:

~~~~text
winnow init --adapter codex
winnow source add <path>
winnow source list
winnow source remove <path>
winnow route "<prompt>" --explain
winnow doctor
~~~~

After setup, ordinary operation is automatic. Users do not run sync or reindex
after editing or externally synchronizing Skill files.

### 9.4 Platform directories

Winnow uses the operating system's standard per-user config, data, and runtime
directories:

- Config: config.toml.
- Data: index.db and local logs.
- Runtime: owner-only socket and writer lease.

The shared runtime location is not nested under any host's plugin directory.

## 10. Failure, concurrency, and privacy

### 10.1 Fail-open behavior

~~~~text
Daemon available
  -> route using current snapshot

Daemon unavailable
  -> try existing read-only snapshot

Snapshot unavailable or timeout
  -> emit nothing
  -> allow Codex to continue normally
~~~~

Implicit errors never become model instructions. Explicit external Skill
failures may produce one concise diagnostic.

### 10.2 Component fallback

- Reranker failure: use pre-rerank ordering.
- Embedding failure: use BM25/FTS.
- BM25/FTS or catalog failure: abstain.
- Database corruption: rebuild from the filesystem.
- Missing Source: exclude it until it reappears; keep its configuration.

### 10.3 Concurrency

- Many sessions may read one immutable generation concurrently.
- One process owns the writer lease.
- Watcher, reconciliation, and one-shot CLI updates use the same write service.
- No routing path writes into a Source or native host Skill directory.

### 10.4 Privacy

v0.1 sends no remote telemetry. Local decision records contain:

- request_id
- hashed session identifier
- catalog_generation
- selected artifact IDs
- relevance scores
- delivery modes
- latency
- rejection or fallback reasons

Full prompts are not persisted by default. route --explain displays the prompt
only because the user explicitly supplied it for local diagnosis.

### 10.5 Doctor

doctor reports:

- Adapter and Hook installation state.
- Daemon and catalog availability.
- Catalog generation and freshness.
- Last successful reconciliation.
- Source and valid/invalid Skill counts.
- Exact duplicates and name conflicts.
- Configured Sources that overlap recognizable host-native roots.
- Recent timeouts and fallback behavior.

## 11. Evaluation

Routing quality is the project's primary differentiator. The repository ships
a public, repeatable, multi-label evaluation set containing:

- Prompts that need no Skill.
- Clear single-Skill prompts.
- Multi-Skill tasks.
- Similar names with different responsibilities.
- Ambiguous, short, and continuation prompts.
- Explicit references.
- Chinese and English prompts.
- Duplicate and conflicting artifacts.
- A generated pool of approximately 10,000 irrelevant distractor Skills.

Each example identifies required, acceptable, and forbidden Skills.

### 11.1 Release quality gates

| Metric | v0.1 gate |
|---|---:|
| Lexical-retrieval recall | >= 95% |
| Automatic-delivery precision | >= 98% |
| Candidate-set precision | >= 85% |
| Candidate-set recall | >= 90% |
| Correct abstention on no-Skill prompts | >= 95% |
| Multi-Skill recall | >= 90% |
| Automatic coverage of clear single-Skill prompts | >= 50% |

The benchmark also reports lexical-match-count and candidate-count
distributions so that recall cannot be inflated by returning an excessive set.

Lexical-retrieval recall is calculated on required Skills for implicit-routing
examples before feature scoring and threshold filtering; explicit references
are excluded. Its gate applies independently to the overall, Chinese, and
English slices. Candidate-set metrics are calculated from RoutingPlan before
delivery-budget truncation. Automatic-delivery metrics cover inline and
required-path entries. Budget omissions are reported separately and cannot
hide a routing false positive.

Host-managed Skill references are excluded from Winnow routing precision and
recall because Winnow neither resolves nor activates them. The benchmark tests
only that the adapter delegates them unchanged, excludes their marked spans
from lexical matching, and can still route additional catalog Skills from the
remaining prompt.

### 11.2 Performance gates

With approximately 10,000 deduplicated local Skills:

- Warm route P95: under 200 ms.
- Total added Codex Hook latency P95: under 500 ms.
- File change to published generation P95: under 2 seconds.
- Abstention delivery: exactly zero injected tokens.
- Every delivery stays within its policy budget.

The performance fixture includes high-frequency prompts whose lexical match set
approaches the full catalog. This verifies the no-Top-K design under its
worst-case scoring load rather than only on selective queries.

Results record scorer_version, calibrator_version when present,
routing_policy_version, lexical_analyzer_version, and benchmark_version.

## 12. Test strategy

### 12.1 Core unit tests

- Frontmatter and body parsing.
- Bundle hashing and ignore rules.
- Path normalization and symlink handling.
- Exact duplicate and conflict grouping.
- NFKC normalization, Unicode case folding, and index/query analyzer parity.
- English word tokens, Han bigrams, mixed-language text, full-width characters,
  identifiers, exact names and phrases, and one-character implicit abstention.
- FTS query escaping, token deduplication, OR semantics, and empty-token
  abstention.
- Exclusion of host-managed reference spans while routing the remaining prompt.
- Complete scoring of every lexical match without a hidden Top-K cutoff.
- Scoring, thresholds, multi-Skill sets, and abstention.
- Delivery-budget truncation.

### 12.2 Filesystem integration tests

- Add, edit, delete, move, and bulk synchronization.
- Editor-style atomic saves.
- Broken, cyclic, and escaping symlinks.
- Invalid SKILL.md revisions.
- Source disappearance and recovery.
- Reconciliation after simulated watcher loss.
- Configured Source applicability across different workspace roots.
- Presence of repository-native Skill roots without catalog ingestion.

### 12.3 Runtime tests

- Daemon and one-shot semantic equivalence.
- Concurrent readers and a single writer.
- Generation snapshot isolation.
- Daemon crash recovery.
- Database deletion and corruption recovery.
- Deterministic catalog fingerprint after rebuild.
- FTS-only rebuild after lexical_analyzer_version changes.

### 12.4 Adapter contract tests

- Codex Hook input conversion.
- Empty stdout for abstention and implicit failure.
- Concise explicit errors.
- Multiple delivered Skills.
- Host-managed native selection versus programmatic activation capabilities.
- Delegation of native references without catalog resolution or injection.
- SessionStart sends no host-native roots to the runtime.
- Warning for recognizable configured-Source and host-native-root overlap.
- Concurrent Codex sessions in different repositories do not exchange native
  Skill paths or metadata.
- Per-request readable, approval_required, unreadable, and unknown path
  decisions, including self-contained inline fallback.
- Additional-context escaping and token budgets.
- No Source or native-directory writes.

### 12.5 End-to-end tests

Automated tests verify Hook protocol and delivered content. A real Codex smoke
test verifies compatibility, but does not claim to observe the model's final
Skill activation because Codex does not expose that signal.

## 13. v0.1 scope and release

v0.1 supports macOS and Linux and includes:

- Local Sources.
- SKILL.md validation and incremental indexing.
- Exact deduplication and conflict detection.
- SQLite FTS5/BM25 routing with a versioned multilingual lexical analyzer.
- Daemon and one-shot runtime.
- Generic adapter contracts.
- Codex Plugin and Hooks.
- Explain and doctor commands.
- Public routing and performance benchmarks.

v0.1 excludes:

- Windows transport and watcher support.
- Remote synchronization and marketplaces.
- A Web UI.
- Team services.
- Cloud telemetry.
- Configurable thresholds and policy profiles.
- Built-in Embedding or reranker providers.
- Non-Skill asset management.
- Host-native Skill indexing, deduplication, and conflict analysis.
- Host activation feedback.

The release is complete only when:

1. init through automatic Codex delivery works end to end.
2. All quality and performance gates pass.
3. The catalog rebuilds completely from Sources.
4. Source directories remain read-only in every test.
5. Internal failures do not block Codex prompts.
6. doctor identifies Hook, daemon, Source, and index failures.
7. Installation and removal are verified on macOS and Linux.

## 14. Future evolution

The following extensions fit the approved boundaries without changing the core
meaning of existing contracts:

- Additional host adapters with native activation or observable activation.
- Optional host-native catalog integration when a host exposes a stable Skill
  inventory and visibility API and the adapter defines workspace scoping.
- Alternative LexicalIndex implementations such as Tantivy, admitted only when
  they pass the same routing-quality, latency, generation, and recovery tests.
- Optional embedding, reranking, and calibrated confidence providers.
- Windows watcher and IPC implementations.
- Remote Source providers and an explicit admission/trust workflow.
- Durable local usage feedback when a host can report activation.

Support for prompts, MCP servers, or other asset types is a separate future
design. The v0.1 core remains intentionally Skill-specific.
