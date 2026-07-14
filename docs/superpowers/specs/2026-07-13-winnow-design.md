# Winnow Design

Status: approved design
Date: 2026-07-13

## 1. Summary

Winnow is a local-first Skill catalog and routing layer for AI coding agents.
It mirrors the exact Skill-level native inventory reported for an observed host
visibility context and watches user-configured additional directories,
maintains a disposable local index, retrieves lexically matching Skills, scores
every match, retains every eligible Skill whose relevance exceeds a policy
threshold, and delivers only the useful instructions to the active host. An
inventory observation is not described as exact for a live host session unless
the host binds its inventory API to that same session.

The first host adapter targets Codex. Host-facing names and interfaces remain
generic so that later adapters can support other agents without changing the
catalog, routing, or storage core.

The first release manages only Skills. It does not attempt to manage MCP
servers, prompts, commands, agents, or general plugin assets.

### 1.1 Problem

Coding agents may receive a model-facing catalog containing metadata for their
natively visible Skills. Large collections waste context, may be truncated by
the host, weaken selection quality, and increase the chance that an irrelevant
Skill is chosen. Winnow needs to suppress that automatic catalog where the host
permits it, index the same native Skills itself, and deliver only the
instructions relevant to each prompt. Users may add further directories that
the host does not discover.

Winnow supplies that missing layer:

1. Discover host-native and user-configured Skill directories.
2. Parse, validate, deduplicate, and index them.
3. Retrieve and score applicable Skills for a prompt.
4. Keep all candidates above the relevance threshold.
5. Deliver them through the best mechanism supported by the host.
6. Abstain when no result is reliable.

### 1.2 Goals

- Treat the filesystem as the source of truth for Skill content.
- Detect changes made by editors, scripts, Git, and synchronization tools.
- Scale to approximately 10,000 deduplicated Skills on a developer laptop.
- Keep the host's full automatic Skill catalog out of model context when the
  adapter can do so safely.
- Avoid loading irrelevant Skill instructions.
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
- Modifying Skill source files to change host invocation policy.
- Observation of which Skill Codex ultimately used.
- Reconstruction of host profile or command-line state that the host does not
  expose to its Hook or inventory API.
- Strict, instantaneous consistency with every filesystem write.

## 2. Key decisions

- Files are authoritative; the database is derived and rebuildable.
- A persistent daemon is the fast path; the same application services also
  support deterministic one-shot CLI execution.
- Only one process may write the catalog or adapter operational state at a time.
- Exact duplicates collapse; semantic similarity never causes automatic merge.
- Routing returns a set, not a single mandatory winner.
- Lexical candidate generation has no fixed Top-K limit in v0.1.
- Eligible-set membership is threshold-based, not fixed Top-K.
- The router uses a backend-neutral LexicalIndex; SQLite FTS5 is the v0.1
  implementation.
- Exact host-native Skill entries reported for an observed visibility context
  and their supporting Sources enter the catalog automatically;
  user-configured Sources are additive.
- Host adapters keep native Skill eligibility and observed invocation policy
  scoped to an immutable inventory snapshot for one observed host context. A
  snapshot records whether it is session-bound or adapter-observed.
- Once enabled, the Codex Adapter requests suppression of Codex's automatic
  model-visible Skill catalog and activates Winnow takeover.
  Because current Hooks cannot observe every effective session override, v0.1
  defines a standard-launch support envelope instead of inventing an effective
  session inventory or exposure state. Explicit native invocation remains
  available.
- Delivery budgets may truncate output, but do not redefine relevance.
- Low-confidence routing abstains.
- Codex receives injected context, paths, or compact candidates; Winnow does
  not claim that Codex activated them.
- A host-native Skill in an eligible complete observation requires no second
  Winnow authorization. Adding an additional local Source authorizes its Skills
  for routing and delivery.
- User configuration contains only additional Source paths in v0.1.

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
- In-process execution for explicit one-shot CLI operations.
- Local diagnostics and logs.

The daemon and CLI call the same application services. They must not implement
separate indexing or routing semantics.

### 3.3 Host adapters

A Host Adapter:

1. Converts host input into a RoutingRequest.
2. Provides visibility-scoped snapshots of exact observed host-native Skill
   entries and their supporting Sources.
3. Declares request-scoped HostCapabilities and HostIntegrationState.
4. Controls automatic host-catalog exposure when supported.
5. Evaluates invocation policy and path access for candidate locations.
6. Converts a RoutingPlan into a DeliveryPlan.
7. Renders that plan using the host's supported integration.

HostInventoryProvider and CatalogExposureController are adapter interfaces.
The core never discovers Codex paths or edits Codex configuration directly.
An adapter may implement either interface using a stable host API or a
version-gated host-specific integration.

Codex-specific logic remains in the Codex Adapter. A future adapter can reuse
the same catalog and router.

### 3.4 Deployment

Winnow ships as one user-facing CLI distribution with an optional persistent
per-user daemon. The daemon is the normal low-latency path.

- Normal CLI commands connect to the daemon when available.
- Explicit CLI operations may acquire the writer lease and reconcile in-process
  when the daemon is unavailable.
- A prompt Hook never acquires the writer lease, performs an in-process rebuild,
  or routes from index.db. If the daemon is unavailable or exceeds the Hook
  deadline, the Hook emits no implicit delivery and allows the host prompt to
  continue.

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
  host_inventory_snapshot_id (nullable)
  source_authorization_fingerprint
  host_capabilities
  host_integration_state
  prior_deliveries[]
  latency_budget_ms
~~~~

The host adapter supplies only available information. The core must not depend
on a Codex transcript format. explicit_skill_refs contains references Winnow
should resolve against its catalog. host_managed_skill_refs contains references
whose syntax and resolution belong to the host; each carries its prompt span so
the core can exclude that span from lexical analysis while still routing the
remaining prompt. host_inventory_snapshot_id names one exact immutable
observation of native Skill membership and policy. It authorizes native routing
only when the adapter also establishes that the request is eligible for takeover
in that observed context; the identifier alone is not proof that the observation
came from the live host session. It is opaque to the adapter after the runtime
creates it. If the identifier is absent, expired, or unknown, no host-native
location is eligible; configured membership continues to work independently
while normal daemon routing has a current valid configuration.
The runtime never substitutes the latest snapshot from another context or
session. source_authorization_fingerprint is attached by the runtime after it
validates the current configuration; it names the immutable normalized
configured-Source set for this request and is never supplied by prompt text or
trusted from a Host Adapter.

### 4.2 RoutingPlan

~~~~text
RoutingPlan
  request_id
  catalog_generation
  catalog_fingerprint
  source_authorization_fingerprint
  host_inventory_snapshot_id (nullable)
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

source_authorization_fingerprint identifies the normalized configured-Source set
used for the whole decision; host_inventory_snapshot_id repeats the exact native
observation, if any. Each candidate includes artifact identity, eligible
locations, Source origins, effective InvocationPolicy, relevance score, matched
evidence, conflict state, and content size. RoutingPlan means "relevant according
to the router"; it never means "loaded by the host."

### 4.3 HostCapabilities

~~~~text
HostCapabilities
  host_skill_discovery
  explicit_skill_invocation
  implicit_skill_selection
  catalog_exposure_control = none | suppress_all | suppress_selected
  programmatic_activation
  developer_context_injection
  activation_observable
  tool_load
  max_delivery_tokens
~~~~

host_skill_discovery means the host maintains a native Skill inventory that the
adapter can mirror. explicit_skill_invocation means a user can request a native
Skill through host syntax. implicit_skill_selection means the host is capable
of choosing a native Skill when its automatic catalog is visible; integration
state determines whether that behavior is currently active.
catalog_exposure_control describes whether the adapter can suppress that
automatic model-visible catalog globally or per Skill.
programmatic_activation means the adapter has a documented operation that can
request activation of a specific Skill. These capabilities are independent and
must not be inferred from one another.

Request-scoped integration state is separate from capability:

~~~~text
HostIntegrationState
  takeover = active | degraded | inactive
  reasons[]
~~~~

active means the adapter is enabled, its Hook and inventory observation are
healthy, its supported catalog-suppression control has been applied, and the
session has a takeover enrollment for the adapter's current generation and the
request's exact visibility context; Winnow directly delivers implicitly matched
host-native Skills. Enabling an adapter selects active takeover by default for
newly enrolled sessions. There is no index-only active mode.

degraded means a detectable takeover precondition is broken, such as a disabled
Hook, a known suppression-config conflict, pending AdapterTransition, incomplete
native inventory, or a session that is not enrolled in the current takeover
generation and visibility context. Host-native candidates are not injected in
this state; configured-only candidates may still be delivered while the daemon
is healthy, except during an uninstall transition. inactive means the adapter is
not enabled and its Hook performs no implicit delivery.
HostIntegrationState describes Winnow's operational state, not an unobservable
claim about final model context.

Takeover generation and session enrollment are internal safety records, not
additional integration modes:

~~~~text
SessionTakeoverEnrollment
  adapter_id
  host_instance_id
  session_id_hash
  takeover_generation
  visibility_context_id
  established_at
  start_source
~~~~

For each adapter and host instance, the adapter advances takeover_generation
whenever takeover is enabled or re-enabled, its catalog-suppression edit changes,
an adapter upgrade changes takeover semantics, or recovery from a known exposure
conflict could leave an old model context with the native catalog. Advancing it
invalidates every older enrollment. A request is active only when its session
enrollment names both the current generation and the
visibility_context_id carried by its HostInventorySnapshot. Losing an
enrollment, or observing a different visibility context, narrows the request to
degraded; the runtime never infers enrollment from global adapter state or
silently rebinds a session to a new context. takeover_generation is an opaque
unique token rather than a counter that could be accidentally reused after state
loss.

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

### 4.5 HostInventorySnapshot

An adapter reports the exact native Skill entries returned for one observed
host context. Source entries support discovery, reconciliation, and watcher
leasing; they do not authorize every Skill below a root:

~~~~text
HostInventorySnapshot
  snapshot_id
  adapter_id
  adapter_version
  host_instance_id
  visibility_context_id
  observation_scope = session_exact | adapter_observed
  coverage = complete | partial
  observed_at
  host_inventory_revision (nullable)
  inventory_errors[]
    path
    kind = invalid_skill | inaccessible_scope | provider_failure | unknown
    message
  sources[]
    source_uri
    root_path
    scope_label
  skills[]
    host_skill_id
    canonical_skill_path
    source_uri
    normalized_relative_path
    scope_label
    explicit = allowed | denied
    implicit = allowed | denied
    reason
~~~~

host_instance_id identifies one resolved host installation and home/config
root. visibility_context_id is a deterministic fingerprint of the observation
inputs the adapter can actually reproduce, such as host version, cwd, observable
Skill-, policy-, catalog-, and plugin-affecting static configuration, and the
installed/enabled plugin set. It does not include live Skill content revisions,
which produce replacement snapshots within the same context. host_skill_id is
adapter-defined and unique within that context; the runtime maps each entry to a
canonical catalog location.

session_exact means the host inventory API is bound to the same live session as
the routing request and covers its effective Skill configuration.
adapter_observed means the adapter queried a separate, reproducible visibility
context; the entries are exact for that observation but are not claimed to be
the live session's exact inventory. An adapter_observed snapshot must never be
silently promoted to session_exact.

complete means the provider enumerated every applicable scope and any reported
errors are localized invalid Skills that the host itself excluded. partial means
a scope, root, provider operation, or unclassified error may have hidden Skill
entries. A partial snapshot may support diagnostics and background indexing but
never authorizes host-native routing. Error classification is version-gated and
conservative: an unknown error makes coverage partial.

snapshot_id is runtime-issued over the normalized immutable snapshot.
Publishing a new observation creates a new snapshot rather than mutating the old
one. A latest pointer may advance for the same adapter_id, host_instance_id, and
visibility_context_id, but concurrent requests bound to the previous snapshot
retain its exact semantics.

Snapshots expire by TTL and may be garbage-collected. Routing safety does not
depend on cleanup because a request names one exact snapshot and the runtime
never falls forward to a different one. Losing or expiring a snapshot makes
host-native Skills ineligible until the daemon publishes a fresh, complete
observation for the enrollment's same visibility context; it never broadens
eligibility. Configured Skills remain independently eligible only through a
healthy daemon using the current valid configuration.

## 5. Catalog and identity

### 5.1 Source

A Source in v0.1 is a local directory containing one or more Skills. It may
have either or both origin memberships:

~~~~text
SourceOrigin
  host(adapter_id, host_instance_id, scope_label)
  configured
~~~~

- Host Adapters discover host-native Sources automatically for cataloging and
  watcher management. A native location's routing eligibility comes only from
  an exact Skill entry in the request's HostInventorySnapshot together with an
  active session takeover enrollment; Source membership alone never grants
  eligibility.
- User configuration stores paths only for additional Sources. Configured
  membership has per-user global scope and applies to every routing request
  until removed.
- source_id is derived from the canonical Source URI.
- The same canonical directory observed through both origins has one source_id
  with both memberships; it is not scanned or delivered twice.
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
- A configured-only Source never follows a link outside its authorized root.
- A host-native out-of-root Skill-folder symlink is followed only when the
  HostInventoryProvider reports that exact Skill and its resolved target in the
  active HostInventorySnapshot. Winnow retains the alias, indexes the target as
  the same physical location, and never recursively follows other escaping
  links.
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

### 5.6 Invocation policy

InvocationPolicy is adapter-specific, request-effective derived state for a
Skill location, not part of artifact identity:

~~~~text
InvocationPolicy
  adapter_id
  location_ref
  host_inventory_snapshot_id (nullable)
  explicit = allowed | denied
  implicit = allowed | denied
  reason
~~~~

The HostInventorySnapshot supplies the policy observed for each native location
in that visibility context. It is not cached globally by Source or by canonical
path, and adapter_observed policy is not described as live-session-effective.
The adapter's policy evaluator applies recognized host metadata and
configuration to configured locations as well. For Codex, enabled=false denies
both modes; policy.allow_implicit_invocation=false denies only implicit routing.
Winnow never edits those per-Skill policies.

An unresolved native policy is conservatively denied for implicit routing. A
configured-only location defaults to allowed because adding its Source is an
explicit authorization, unless recognized Skill metadata or host configuration
denies it. When the same physical location has both memberships, a denial
applicable to the current request is not bypassed by configured membership.
Policy filtering happens before relevance scoring; explicit references bypass
thresholds but never a policy denial.

## 6. Storage and consistency

### 6.1 Source of truth

- Skill content: local filesystem.
- Additional Source registration: the small user configuration file. The
  normalized per-request authorization set is derived from that file, never from
  index.db.
- Observed host Skill visibility and native policy: immutable
  HostInventorySnapshots named by routing requests.
- index.db: disposable derived catalog, FTS data, and immutable
  HostInventorySnapshot records used by normal daemon routing, rebuild, and
  diagnostics. Prompt Hooks never use persisted catalog or inventory records for
  daemonless routing.
- Adapter installation/config-edit ownership, takeover generation, and
  SessionTakeoverEnrollment records: a small owner-only, atomically replaced
  adapter-state file keyed by adapter, host instance, and hashed session
  identifier. It also stores any prepared AdapterTransition needed to reconcile
  a host configuration edit after interruption. It is operational state, not
  user routing configuration. Generation changes invalidate old enrollments. A
  missing or corrupt state file is never reconstructed as active: doctor
  requires repair/re-init, which creates a new generation, and affected sessions
  remain degraded.
- Session delivery hints: in-memory TTL state; losing them affects ranking hints
  only.

HostInventorySnapshot rows are derived, TTL-scoped data rather than user
configuration. Persistence does not prove that a previously observed native
policy or configured Source authorization is still current. When the daemon is
unavailable, the Hook performs no implicit routing even if a complete catalog
generation or unexpired HostInventorySnapshot is stored. Losing the database or
an expired snapshot likewise narrows native eligibility to zero until the
adapter publishes a fresh observation through the daemon; it never falls
forward to another context.

Host configuration edits and adapter state cannot be committed in one filesystem
transaction, so every enable, disable, repair, and uninstall operation uses a
durable transition record:

~~~~text
AdapterTransition
  transition_id
  adapter_id
  host_instance_id
  operation = enable | disable | repair | uninstall
  phase = prepared | host_config_applied | adapter_state_applied |
          integration_removed
  host_write_required
  host_document_path
  host_key_path
  expected_host_value
  desired_host_value
  expected_host_document_fingerprint
  desired_host_document_fingerprint
  previous_takeover_generation (nullable)
  next_takeover_generation (nullable)
~~~~

The single writer first persists prepared with the exact compare value and
recovery intent plus the before/after document fingerprints. It then rechecks
the expected document fingerprint and, when host_write_required, performs the
structure-preserving edit by atomic file replacement. It records
host_config_applied, commits the intended adapter state together with
adapter_state_applied, and clears the transition for non-uninstall operations.
For uninstall, it idempotently removes the Plugin and Hook, records
integration_removed, and only then clears the transition. A failed compare is a
concurrent-edit conflict and performs no host write. While any transition is
pending, takeover is degraded and no host-native Skill is injected; a pending
uninstall suppresses configured-only delivery as well.

Every durable replacement writes a same-directory temporary file with preserved
permissions, flushes its contents, atomically renames it, and flushes the parent
directory. The prepared adapter-state record is durable before the host config
write; the host config replacement is durable before host_config_applied; and
the final adapter state is durable before integration removal. This ordering is
required on every supported platform rather than delegated to best-effort file
writes.

On writer startup, recovery before adapter_state_applied compares the actual host
document and target value with the durable transition. If host_write_required is
false, recovery completes the state-only operation. If both match the desired
result, recovery completes the intended state commit. If phase is prepared and
both match the expected input, recovery cancels an unapplied transition and
preserves the prior committed state. Any third document or value, including a
reversal after host_config_applied, is a concurrent user edit: Winnow does not
overwrite it, reports a configuration conflict, and requires explicit repair.
After adapter_state_applied, recovery never edits host configuration again; it
clears a non-uninstall transition or completes idempotent uninstall cleanup as
applicable. Recovery is idempotent at every phase.

Deleting index.db and rebuilding from the same filesystem, configured Sources,
and currently observed HostInventorySnapshots must reproduce the same artifact
identities and catalog fingerprint.

index.db maintains its own internal schema version. Parsed records also carry a
parser version, lexical records carry lexical_analyzer_version, and future
vector records carry a separate embedding/index version. A version change
rebuilds only the affected derived representation; it does not change
artifact_id unless file content changed.

### 6.2 Generations

Every successful update publishes a complete immutable catalog_generation.
Readers bind to one generation, one immutable configured-Source authorization
set, and one named host inventory snapshot for an entire routing request. They
never observe half-applied filesystem or authorization updates.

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

Before lexical lookup, the catalog derives request-eligible locations from the
union of currently authorized configured memberships and the exact Skill entries
in the RoutingRequest's HostInventorySnapshot, then applies request-effective
InvocationPolicy. LexicalIndex may return an artifact only when it has at least
one eligible location. A host-origin Source entry alone cannot make a native
location eligible; configured membership is itself the separate authorization.
Non-visible locations and denied variants never appear in matched evidence,
conflict variants, diagnostics for the request, or DeliveryPlan.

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

This section reflects Codex behavior verified as of 2026-07-13. Codex initially
receives a size-limited catalog of Skill name, description, and path metadata
and loads a Skill's full instructions only after selection. A large native Skill
set therefore consumes initial context and can cause catalog entries to be
omitted.

Codex CLI 0.144.1 and the referenced upstream implementation support
skills.include_instructions=false. This suppresses the automatic model-visible
Skill catalog while preserving internal discovery and explicit Skill
resolution. The setting is not yet present in the public configuration
reference, so the adapter treats it as a version-gated capability and probes
behavior instead of relying on a version string alone.

Current Codex Hooks can add developer context during UserPromptSubmit, but do
not expose a documented activate_skill operation or reliable activation result.
The adapter capabilities are therefore:

~~~~text
host_skill_discovery = true
explicit_skill_invocation = true
implicit_skill_selection = true
catalog_exposure_control = suppress_all
programmatic_activation = false
developer_context_injection = true
activation_observable = false
tool_load = false
~~~~

Ordinary Codex Hooks cannot observe the active CLI profile, arbitrary -c
overrides, or the final effective value after every configuration layer. The
Codex App Server skills/list method is a separate inventory observation: it
accepts cwd but is not bound to the Hook's live session. Winnow therefore does
not model or claim an exact per-session inventory, invocation policy, or catalog
exposure value for Codex 0.144.1.

Codex snapshots use observation_scope=adapter_observed. host_instance_id binds
the resolved Codex binary identity and version to CODEX_HOME.
visibility_context_id fingerprints that instance, cwd, relevant static
configuration layers visible to the version-matched App Server, and the observed
installed/enabled plugin set. Live Skill revisions do not change it. The snapshot
is exact for those inputs, not for unobservable state in the triggering Codex
process.

The v0.1 supported standard-launch envelope requires the same resolved Codex
instance and CODEX_HOME, with no -p profile or Skill-, plugin-, policy-, or
catalog-affecting -c/session override beyond the static layers visible to the
adapter. Within that envelope, a healthy newly enrolled session reports the
operational state Winnow controls:

~~~~text
HostIntegrationState
  takeover = active
  reasons = []
~~~~

Enabling the Codex integration means enabling takeover: there is no separate
"index only" or passive enabled mode. If a takeover precondition is positively
known to be broken, including a missing current-generation, current-context
session enrollment, the integration reports degraded rather than silently
remaining active.
Arbitrary overridden launches outside the standard-launch envelope are
unsupported in v0.1 because the Hook cannot detect them reliably. They may
produce duplicate delivery, omit a session-only Skill, or route a Skill that the
live session disabled; Winnow makes no session-exact claim for such launches.
This support boundary is not an additional integration state.

Codex path access is evaluated for each candidate and request. The adapter does
not assume that an absolute path outside the workspace is readable merely
because the Winnow Hook process can read it.

References:

- https://developers.openai.com/codex/skills
- https://developers.openai.com/codex/config-reference
- https://learn.chatgpt.com/docs/hooks
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/config/src/skills_config.rs
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/app-server-protocol/schema/json/v2/SkillsListParams.json
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/app-server-protocol/schema/json/v2/SkillsListResponse.json
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/app-server-protocol/schema/json/ServerNotification.json
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/app-server/src/request_processors/catalog_processor.rs
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/hooks/schema/generated/session-start.command.input.schema.json
- https://github.com/openai/codex/blob/rust-v0.144.1/codex-rs/hooks/schema/generated/user-prompt-submit.command.input.schema.json

### 8.1 Packaging

The Codex integration is packaged as a Plugin containing:

- .codex-plugin/plugin.json
- hooks/hooks.json
- A small Codex Hook entrypoint.

The Plugin does not own the shared index. Plugin-local data contains only
adapter installation metadata and the Runtime connection information.
Installation cannot assume that Codex trusts or enables the Hook; doctor reports
an untrusted or disabled Hook and points to the host's trust flow.

### 8.2 Catalog takeover and capability probe

Enabling the Codex Adapter starts takeover and sets this Codex user
configuration value:

~~~~toml
[skills]
include_instructions = false
~~~~

winnow init --adapter codex uses the following order:

1. Detects the Codex installation and obtains an exact native Skill observation
   for a controlled, adapter-observed visibility context. For Codex CLI 0.144.1
   the primary version-gated integration is the App Server skills/list method.
   Winnow records the host instance and visibility-context inputs and never
   reconstructs native eligibility from Source roots or from the possibly
   truncated model-facing catalog.
2. Probes skills.include_instructions=false with synthetic local input and
   verifies that the automatic catalog disappears while explicit Skill
   resolution remains available.
3. Verifies that Winnow can map every returned Skill to a canonical path,
   Source, scope, and observed per-Skill invocation policy, including
   repository, user, admin, system, and installed-plugin Skills. Host fields not
   returned by the inventory method may be derived only from the exact reported
   Skill path with version-gated parity tests.
4. Installs the Plugin and Hook without changing Skill Sources, then verifies
   that the Hook is enabled and persistently trusted. It stops before the Codex
   config edit if either condition is false.
5. Explains that Winnow will own implicit Skill routing, states the
   standard-launch support envelope, and asks once for permission to update the
   Codex user configuration.
6. Asks the single writer to persist an enable AdapterTransition containing the
   exact previous value, desired false value, and a fresh next generation. The
   writer then applies an atomic, structure-preserving Codex config edit.
7. Completes or recovers the transition according to section 6.1. Only the final
   committed state marks the adapter enabled, records edit ownership, publishes
   the fresh takeover_generation, and invalidates older enrollments. Init then
   reports that a new Codex startup session is required because existing model
   context cannot be retracted.

If the behavioral or inventory-observation probe fails, init leaves Codex
configuration unchanged and does not enable the adapter. The standalone catalog
and route CLI may still be used. Winnow never falls back to Source-wide native
eligibility, editing every Skill, or setting allow_implicit_invocation in Skill
source files.

Adapter state records the exact config edit it owns. If the value was already
false, the committed enable transition records no ownership and uninstall does
not restore it. Every later disable, repair, or uninstall uses the same durable
compare-before-write protocol; a later user edit is never overwritten.

A user-file value alone is not proof of final model context because profiles,
project configuration, or session flags may override catalog exposure, native
inventory, or invocation policy. In a supported standard-launch session, the
adapter verifies its owned value and every static override layer it can inspect,
then reports takeover=active only after current-generation, current-context
enrollment with complete inventory. If a known override re-enables the catalog
or changes the observed context, the adapter reports takeover=degraded and stops
native injection. A healthy daemon may still route independently configured
Sources. An unobservable command-line override places the launch outside the
v0.1 support envelope; the limitation covers duplicate delivery, missing Skills,
and routing against policy that differs from the live session, not only catalog
exposure.

#### App Server inventory lifecycle

The per-user daemon is the sole owner of Codex App Server inventory clients. It
keeps one initialized, long-lived, version-matched client per host_instance_id
and tracks the visibility-context inputs and cwd values queried through that
client. Hooks never spawn an App Server or call skills/list directly on the
prompt path.

The first observation for a context uses skills/list with forceReload=true.
Warm reads reuse a complete snapshot published and validated by the current
daemon/client lifetime; persisted snapshots never become warm authorization
after either process restarts. On daemon startup, persisted context inputs and
cwd sets for current-generation enrollments may seed a deduplicated,
bounded-concurrency background refresh queue only: the daemon recomputes each
current context and force reloads it before restoring eligibility. The daemon treats
skills/changed as an invalidation signal. Because the notification carries no
context identifier, the daemon immediately makes all snapshots from that client
ineligible for new native routing and re-runs skills/list for every tracked
current parameter set before publishing replacements. It also watches the
observable Codex configuration and plugin-state inputs that contribute to
visibility_context_id and periodically performs a force-reload reconciliation
to repair missed notifications. A restart-required input change produces a new
visibility_context_id; the daemon invalidates the old context immediately,
restarts and initializes the App Server client off the prompt path, and never
mutates an existing enrollment's context.

App Server exit, protocol failure, version mismatch, or an inventory timeout
invalidates affected native snapshots and reports takeover=degraded. The daemon
may restart the client with bounded backoff, but UserPromptSubmit never waits for
a process launch or full rescan. A later successful complete observation
restores eligibility only for sessions whose enrollment already names that
visibility_context_id; other sessions require a new startup enrollment.

For each skills/list response, the adapter records returned errors[] in
inventory_errors and classifies them with version-gated rules. A localized
invalid Skill that Codex itself excludes does not make the remaining enumeration
partial. A scope/root failure, provider failure, or unclassified error sets
coverage=partial and stops all native injection for that snapshot.
Configured-only routing may continue through the healthy daemon because its
authorization is independent.

Snapshot TTLs, inventory deadlines, restart backoff, and reconciliation cadence
are versioned internal adapter policy in v0.1, not additional user configuration.

### 8.3 SessionStart

SessionStart:

1. Connects to or starts the per-user daemon within the bounded SessionStart
   deadline. If no daemon is available, it exits successfully with no enrollment
   and no model-facing output.
2. Sends session_id, SessionStart source, cwd, workspace root, adapter metadata,
   and capabilities to the daemon.
3. The daemon resolves the host instance and visibility context and supplies a
   current immutable App Server observation for that context, performing the
   bounded initial force reload during SessionStart when necessary. The snapshot
   records coverage and may therefore be present but partial. If no context and
   snapshot can be established within the deadline, no enrollment is written.
4. The daemon reads the committed takeover_generation. A startup event creates
   a SessionTakeoverEnrollment only when the adapter is
   committed enabled, no transition is pending, and it can name both the current
   generation and the snapshot's visibility_context_id. A resume, clear, or
   compact event may retain an enrollment only when both values already match;
   it cannot create or silently rebind one. The daemon serializes this validation
   and enrollment write with adapter-state transitions.
5. The daemon returns integration state and the runtime-issued
   host_inventory_snapshot_id. State is active only when the adapter has no
   pending transition, the snapshot is complete, and enrollment, current
   generation, and visibility context all match exactly.
6. The daemon schedules incremental reconciliation of native and
   configured Sources.
7. The Hook normally writes no model-facing output.

The adapter uses Codex's version-negotiated inventory surface as the authority
for membership in the adapter-observed context. Source discovery is used only to
reconcile files and manage watchers. It never promotes every directory below a
native root, parses the initial model-facing Skill list as an inventory API, or
describes the separate App Server result as session_exact.

For Codex 0.144.1, only startup establishes a new takeover enrollment because it
is the only supported event known to construct a new session after the current
generation was enabled. Resume, clear, and compact preserve an existing
enrollment only for the current generation and exact visibility context. Without
one they report takeover=degraded/session_not_enrolled; a context mismatch
reports takeover=degraded/visibility_context_changed. Both make native
eligibility zero until a new startup session. A future host guarantee that an
event fully reconstructs model context under current configuration may admit
that event explicitly.

A live-reloadable Skill-content or inventory change publishes a replacement
snapshot under the same visibility_context_id and does not re-enroll the
session. A cwd, relevant restart-required static configuration, installed plugin
set, or other reproducible input change that alters visibility_context_id never
reuses the old enrollment, even when takeover_generation is unchanged.

The design does not depend on a session-end event for cleanup. Enrollment
records remain valid only for their generation and are removed when that
generation is replaced. An adapter may remove one earlier only when the host can
prove that the session is no longer resumable; accidental loss narrows the
session to degraded. Session delivery hints expire independently by TTL.
Background reconciliation belongs to the daemon; the Hook itself does not
remain active asynchronously.

### 8.4 UserPromptSubmit

UserPromptSubmit:

1. Parses prompt, session_id, cwd, and explicit Skill references.
2. Sends one bounded request to the already-running daemon. If the daemon is
   unavailable or times out, the Hook does not read index.db or adapter state,
   produces no RoutingPlan or additional context, and exits successfully.
3. The daemon loads the current committed adapter state and validates the
   session enrollment. A pending transition, missing or older generation, host
   instance mismatch, or visibility-context mismatch sets takeover=degraded and
   native eligibility to zero; it never rewrites the enrollment.
4. The daemon selects a complete, unexpired HostInventorySnapshot whose host
   instance and visibility_context_id exactly match both the enrollment and the
   request's currently reproducible context. It may use a replacement published
   after a live inventory change only when that context identifier is unchanged.
   A missing, partial, expired, or different-context snapshot makes every native
   location ineligible for the request.
5. Adds prior deliveries as weak routing hints, applies the current valid
   configured-Source authorization, and requests a RoutingPlan from the daemon.
6. Renders the resulting DeliveryPlan into additional developer context.
7. Exits successfully without stdout on abstention or implicit failure.

Every request also carries the current takeover state and reasons. A successfully
enabled startup session in the supported launch envelope is active by default
only while its generation and visibility context still match and its inventory
is complete. A detectable broken precondition, missing enrollment, or changed
context degrades it. Global adapter enablement alone never enrolls an existing
session.

The daemon request has a 500 ms routing budget and is expected to meet the
200 ms warm-route P95 release gate. The Hook entrypoint has a two-second outer
hard timeout for bounded startup, IPC, and cleanup. SessionStart may start the
daemon; UserPromptSubmit never starts the daemon, an App Server, or a one-shot
router. The adapter does not use asynchronous Hook execution, rely on Hook
matcher filtering, or assume an execution order relative to other matching
Hooks.

### 8.5 Explicit references

- A Codex-native reference such as $name is recorded as a host-managed
  reference and delegated without catalog resolution or duplicate injection.
  Its prompt span is excluded from Winnow lexical analysis, while the remaining
  prompt may still route additional catalog Skills.
- A unique catalog-only exact Skill is delivered inline or by required path.
- A bare conflicting name returns an ambiguity diagnostic.
- A missing explicit Skill returns a short error and no semantic substitute.

### 8.6 Codex delivery

With takeover=active, native and configured Skills use the same implicit
delivery policy:

- relevance_score >= auto_load_threshold and content fits: inline SKILL.md.
- relevance_score >= auto_load_threshold, content is too large, and path access
  is readable: required absolute SKILL.md path.
- relevance_score >= candidate_threshold: compact candidate manifest.
- lower score or error: no output.

Takeover performs this delivery by default after init. With takeover=degraded,
native locations are not injected; configured-only locations may still use
direct delivery while the daemon is healthy and has loaded the current valid
configuration, except during uninstall. With takeover=inactive, the Hook emits
no implicit Winnow delivery.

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

The complete v0.1 Winnow configuration contains only optional additional
Sources:

~~~~toml
[[sources]]
path = "/path/to/skills"

[[sources]]
path = "/another/path/to/skills"
~~~~

An absent or empty file is valid and means that there are no additional
configured Sources; deleting the file therefore revokes all configured
memberships.

There is no user-visible schema version in v0.1. A future incompatible schema
can introduce schema_version=2; absence means the original schema. Parsers
strictly reject unknown fields rather than silently ignoring them.

Adding an additional Source is the authorization boundary: Winnow may route and
deliver instructions from that directory. The CLI states this before adding a
Source and requires confirmation unless the user supplies a non-interactive
approval flag. Manually adding an additional Source to config.toml is the
equivalent authorization.

Host-native Skills require no Winnow configuration or second authorization:
the host already treats their reported locations as executable instructions.
The Codex catalog-exposure edit and its restoration record are adapter state,
not Winnow routing configuration.

Configured memberships have no indexed-but-disabled, trusted, explicit-only,
or blocked states in v0.1. Remove a configured path to remove that membership.
Configured authorization comes only from the current valid config loaded by the
daemon. Native request eligibility instead requires a complete named adapter
inventory snapshot plus a matching session enrollment; a discovered host Source
root is not authorization by itself.

The daemon watches config.toml and performs a lightweight file fingerprint check
before accepting each routing request, so a missed watcher event cannot preserve
a removed Source authorization. A valid changed file atomically replaces the
in-memory authorization set before routing: removed paths are immediately
ineligible even if their derived records remain, while added paths become
eligible only after a complete catalog generation indexes them. If a changed
file cannot be fingerprinted or read, or if its current contents are invalid,
doctor reports the error and all configured-only implicit routing fails closed
until a valid configuration is loaded; indexed records from the previous file
do not retain authorization.

Each accepted request binds to an immutable normalized authorization set and
records its source_authorization_fingerprint in RoutingPlan. Config formatting
changes that preserve the same canonical path set do not change that
fingerprint.

### 9.2 Host-native Skill lifecycle

The Codex Adapter automatically obtains every native Skill class supported by
its adapter-observed inventory probe. System, admin, and user Skills normally
appear in every observed Codex visibility context. Repository and plugin Skills
appear only in contexts where Codex reports them. Observed enabled and
implicit-invocation policies are refreshed per Skill with the inventory and
enforced by Winnow routing within the standard-launch support envelope.

The catalog may retain indexed records after a context expires, but a routing
request can use only the exact Skill entries in its named
HostInventorySnapshot. Consequently, a repository Skill observed by one
session cannot leak into a session in another repository, even when both
sessions share the same parent Source. Removing one Skill from a new snapshot
does not alter immutable snapshots still used by concurrent requests.

The runtime watches a host-only Source while at least one unexpired inventory
snapshot contains a Skill from it. When the final such snapshot expires, all
host-only Skills from that Source become ineligible, its watcher may stop, and
derived records may be garbage-collected later. Configured membership keeps the
Source watched and its valid Skills eligible through normal daemon routing
independently of host-context leases.

If a user additionally configures a directory that is already native, the same
canonical source_id gains configured membership. Its valid Skills become
eligible in every request handled by a healthy daemon with that current
authorization, but scanning, artifacts, locations, duplicate groups, and
conflict groups remain unified. source list and explain show both origins.

Host-native reference syntax remains delegated to Codex and can appear in
explain output as delegated_to_host. Winnow does not claim that the reference
resolved or activated. Implicit native matches, by contrast, are ordinary
Winnow routing candidates whenever takeover=active. Enabling the adapter selects
takeover by default and requests suppression of Codex's automatic model-visible
catalog; only sessions enrolled in the resulting generation and exact visibility
context, with complete inventory, become active.

### 9.3 CLI

The minimal interface is:

~~~~text
winnow init --adapter codex
winnow uninstall --adapter codex
winnow source add <path>
winnow source list
winnow source remove <path>
winnow route "<prompt>" --explain
winnow doctor
~~~~

After setup, ordinary operation is automatic. Users do not run sync or reindex
after editing or externally synchronizing Skill files.

uninstall asks the single writer to persist an uninstall AdapterTransition before
changing host configuration. A pending uninstall immediately suppresses every
implicit Winnow delivery. The writer compare-restores only a value Winnow owns,
commits the adapter disabled with a fresh invalidating generation, and then
idempotently removes the Plugin and Hook before clearing the transition. If
interrupted, startup recovery completes or cancels the transition from its
durable phase and the observed host document; a concurrent third document or
value is never overwritten, blocks integration removal, and requires explicit
repair. When Winnow owns the suppression edit, this ordering lets newly started
Codex sessions regain the native catalog. An already running session may still
require restart because its model context cannot be rewritten. Winnow never
deletes or edits Skill directories or additional Source configuration. source
remove deletes only configured membership; a directory that remains
host-visible stays cataloged under its native membership.

### 9.4 Platform directories

Winnow uses the operating system's standard per-user config, data, and runtime
directories:

- Config: config.toml.
- Data: index.db, the owner-only adapter-state file, and local logs.
- Runtime: owner-only socket and writer lease.

The shared runtime location is not nested under any host's plugin directory.

## 10. Failure, concurrency, and privacy

### 10.1 Fail-open behavior

Prompt Hook failure behavior is:

~~~~text
Daemon available
  -> validate current config, adapter state, enrollment, and inventory context
  -> route using one immutable catalog generation and eligible named snapshot

Daemon unavailable or Hook deadline exceeded
  -> do not read persisted catalog, adapter state, or inventory snapshots
  -> emit nothing
  -> allow Codex to continue without implicit Skill delivery
  -> preserve explicit native Skill invocation
~~~~

Implicit errors never become model instructions. Explicit external Skill
failures may produce one concise diagnostic. Fail-open means Winnow never
blocks the user's prompt; it does not promise implicit Skill fallback after the
host's automatic catalog suppression has been requested.

### 10.2 Component fallback

- Reranker failure: use pre-rerank ordering.
- Embedding failure: use BM25/FTS.
- BM25/FTS or catalog failure: abstain.
- Database corruption: the daemon abstains while rebuilding from the filesystem;
  no prompt Hook performs the rebuild.
- Missing configured Source: exclude it until it reappears; keep its
  configuration.
- Changed, unreadable, or invalid configuration: fail closed for configured-only
  implicit routing until the daemon loads a valid current authorization set.
- Missing or expired HostInventorySnapshot: exclude all host-native locations
  for that request; configured membership and other contexts remain unchanged.
- Partial HostInventorySnapshot or App Server inventory failure: report
  takeover=degraded and exclude every host-native location for that context.
- Prompt Hook with daemon unavailable: perform no implicit routing, including
  configured-only routing, regardless of persisted state.
- Missing, stale, or different-context SessionTakeoverEnrollment: report
  takeover=degraded and exclude host-native locations until a new startup
  session enrolls in the current generation and visibility context.
- Pending or conflicted AdapterTransition: report takeover=degraded and exclude
  host-native locations until recovery or explicit repair completes; a pending
  uninstall excludes configured-only delivery too.
- Known suppression-config conflict or other takeover-precondition failure:
  report takeover=degraded, stop host-native injection, and continue direct
  delivery only for configured-only candidates through a healthy daemon.

### 10.3 Concurrency

- Many sessions may read one immutable generation concurrently.
- The daemon is the sole normal writer for catalog generations, adapter state,
  enrollments, and transitions. An explicit CLI operation may use the same write
  service only after proving the daemon unavailable and acquiring the one writer
  lease.
- Prompt Hooks never write persistent state directly. SessionStart sends an
  enrollment request to the daemon, which serializes it with adapter transitions
  and atomically replaces the owner-only state file.
- Watcher, configuration reload, reconciliation, transition recovery, and
  one-shot CLI updates use the same write service and lease.
- The daemon alone owns initialized App Server clients and publishes their
  immutable observations; Hooks are only bounded IPC clients.
- Concurrent visibility contexts share artifacts but not host Skill
  eligibility or effective invocation policy.
- No routing path writes into a Source or native host Skill directory.

### 10.4 Privacy

v0.1 sends no remote telemetry. Local decision records contain:

- request_id
- adapter_id and host_instance_id
- hashed session identifier
- takeover_generation, takeover state, and reasons
- visibility_context_id, host_inventory_snapshot_id, and coverage
- source_authorization_fingerprint, not config contents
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
- Current takeover generation and state, pending or conflicted transition,
  session enrollment's generation and visibility context, mismatch reasons,
  known suppression-config conflicts, and whether a new startup session is
  required.
- Native inventory coverage, observation scope, active visibility contexts, and
  inventory errors by classification.
- App Server client version, lifecycle state, last successful list, last
  skills/changed invalidation, restart/backoff state, and force-reload
  reconciliation result.
- Current config fingerprint and parse state, including whether configured-only
  routing is conservatively disabled.
- The Codex standard-launch boundary: arbitrary profile and command-line
  overrides are not observable from the Hook and may affect inventory, policy,
  and catalog exposure.
- Daemon and catalog availability.
- Catalog generation and freshness.
- Last successful reconciliation.
- Source and valid/invalid Skill counts by origin and visibility scope.
- Skills excluded by effective explicit or implicit InvocationPolicy.
- Exact duplicates and name conflicts.
- Sources with both native and configured origin memberships.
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
remaining prompt. Implicit examples may require host-native Skills; those are
included in normal Winnow precision and recall because native artifacts are
part of the catalog.

### 11.2 Performance gates

With approximately 10,000 deduplicated local Skills:

- Automatic host Skill catalog in the controlled Codex takeover fixture: zero
  entries and zero tokens. This gate validates the supported configuration and
  capability probe; the corresponding inventory is labeled adapter_observed and
  does not claim visibility into arbitrary unobservable profile or command-line
  overrides in a live Hook session.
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
- Adapter-specific explicit and implicit InvocationPolicy filtering.
- Request-visible location filtering before lexical candidate generation.
- Canonical configured-Source authorization fingerprints: formatting-only
  changes are stable, while path additions and removals change the fingerprint.
- Exact Skill-level filtering when one native Source contains a mixture of
  visible, absent, implicit-denied, and explicit-denied Skills.
- Missing or expired HostInventorySnapshot narrows native eligibility to zero
  without falling forward to another context's latest snapshot.
- SessionTakeoverEnrollment authorizes native routing only when host instance,
  takeover generation, and visibility_context_id all match the request's
  complete snapshot; no code path silently rebinds an enrollment.
- Inventory error classification: localized invalid Skills can leave coverage
  complete, while inaccessible scopes, provider failures, and unknown errors
  force coverage partial and native abstention.
- An adapter_observed HostInventorySnapshot is never promoted to session_exact,
  and its visibility_context_id changes when any reproducible observation input
  changes.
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
- Broken and cyclic symlinks, configured-root escapes, and host-reported native
  Skill-folder symlinks.
- Invalid SKILL.md revisions.
- Source disappearance and recovery.
- Reconciliation after simulated watcher loss.
- Config watcher loss followed by route-time fingerprint detection, immediate
  Source-removal and config-deletion revocation, delayed authorization of
  additions until indexing, and fail-closed behavior for unreadable or invalid
  current config.
- Configured Source applicability across different workspace roots.
- Automatic ingestion of system, admin, user, repository, and installed-plugin
  native Skill fixtures and their supporting Sources.
- Collapse of one canonical directory with native and configured memberships.
- Visibility-context filtering and expiry without cross-workspace leakage.
- Native inventory and policy refresh after an adapter_version change.

### 12.3 Runtime tests

- Daemon and explicit one-shot CLI application-service equivalence.
- Concurrent readers and one writer shared by catalog, adapter-state,
  enrollment, and transition updates.
- Catalog-generation, configured-authorization, and inventory-snapshot isolation
  across concurrent routing requests.
- Daemon outage or Hook timeout produces zero implicit delivery for native and
  configured-only locations even when complete catalog and inventory snapshots
  remain on disk.
- Removing a configured Source while the daemon is unavailable cannot authorize
  it through old persisted state; daemon restart loads the current config before
  accepting a route.
- Crash injection before and after every AdapterTransition phase: an unapplied
  compare value cancels safely, an applied desired value completes safely, a
  third-party document or value is never overwritten, and repeated recovery is
  idempotent. The matrix includes state-only operations where
  host_write_required=false and crashes between durable file flushes, renames,
  phase updates, adapter-state commit, and integration removal.
- Pending and conflicted transitions keep takeover degraded; simultaneous
  SessionStart events are serialized without lost enrollments or enrollment
  across a transition boundary.
- Missing or corrupt adapter state never recreates active takeover or reuses a
  generation; repair creates a new generation and requires a new startup
  session.
- Database deletion and corruption recovery.
- Deterministic catalog fingerprint after rebuild.
- FTS-only rebuild after lexical_analyzer_version changes.

### 12.4 Adapter contract tests

- Codex Hook input conversion.
- Empty stdout for abstention and implicit failure.
- Concise explicit errors.
- Multiple delivered Skills.
- Host discovery, explicit invocation, implicit selection, catalog-exposure
  control, and programmatic activation as independent capabilities.
- Delegation of native references without catalog resolution or injection.
- Behavioral probe for automatic-catalog suppression and native inventory
  coverage.
- Codex App Server inventory is labeled adapter_observed, keyed by the resolved
  host instance and reproducible context inputs, and never claimed to be the
  Hook session's exact inventory.
- One long-lived, initialized App Server client per host instance serves daemon
  inventory; UserPromptSubmit never spawns a process or invokes skills/list.
- Daemon or App Server restart treats persisted inventory as cold and requires a
  fresh force-reloaded observation before native routing resumes; persisted
  context parameters may seed background refresh but never authorize the first
  post-restart prompt.
- skills/changed immediately invalidates every snapshot from that client,
  re-lists each tracked current parameter set, and publishes replacements only
  after complete enumeration.
- App Server exit, timeout, protocol/version failure, and bounded restart backoff
  degrade native routing without delaying or blocking the user's prompt.
- Codex inventory errors are preserved and conservatively classified: localized
  invalid Skills may be excluded individually, while scope/root/provider or
  unknown failures make coverage partial.
- Standard launches match the controlled App Server fixture; -p and relevant -c
  overrides are documented as outside the v0.1 envelope and are not reduced to
  a catalog-only duplicate-risk claim.
- Codex enabled and allow_implicit_invocation policy parity without modifying
  Skill files.
- Durable Codex config/adapter-state transitions, ownership recording,
  compare-before-restore, takeover-generation advance, older-enrollment
  invalidation, crash recovery, concurrent-user-edit preservation, and
  new-startup-session notice.
- Refusal to suppress the host catalog while the Hook is disabled or untrusted,
  plus transition-backed restore-before-removal uninstall ordering and recovery.
- Automatic catalog absent while explicit native Skill invocation remains
  available.
- SessionStart publishes immutable, visibility-scoped HostInventorySnapshots
  containing exact observed Skill entries, observed policies, coverage, errors,
  and the correct observation scope, then enrolls startup in that exact context.
- Concurrent Codex sessions in different repositories do not exchange native
  Skill paths or metadata.
- A startup session enrolled in the current takeover generation and exact
  visibility context defaults to takeover=active only with complete inventory
  and routes host-native Skills without a second mode switch.
- A pre-takeover session and an unenrolled resume, clear, or compact event report
  session_not_enrolled and never inject host-native Skills; a resume, clear, or
  compact event preserves an enrollment only when its current generation and
  visibility context both match.
- Live-reloadable Skill changes replace the snapshot under the same visibility
  context, while cwd, restart-required configuration, or plugin-state changes
  create a new context, degrade the old session, and never rebind it silently.
- Re-enable, suppression-conflict recovery, and takeover-affecting adapter
  upgrades advance the generation and invalidate older sessions.
- A known suppression-config conflict reports takeover=degraded and stops
  host-native injection.
- The adapter never claims to observe effective per-session catalog exposure
  when the Hook does not provide that signal.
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

- Exact Skill-level observations for adapter visibility contexts plus
  user-configured additional local Sources; session-exact inventory is claimed
  only when a host binds its inventory API to that session.
- SKILL.md validation and incremental indexing.
- Exact deduplication and conflict detection.
- SQLite FTS5/BM25 routing with a versioned multilingual lexical analyzer.
- Daemon runtime plus deterministic one-shot CLI operations.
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
- Host activation feedback.

The release is complete only when:

1. init requests suppression of the Codex automatic Skill catalog, activates
   Winnow takeover by default, and automatic delivery works end to end while
   explicit native invocation remains usable.
2. All quality and performance gates pass.
3. The catalog rebuilds completely from configured Sources and current
   HostInventorySnapshots.
4. Source directories remain read-only in every test.
5. Internal failures do not block Codex prompts.
6. doctor identifies Hook, daemon, App Server, inventory, transition, config,
   Source, and index failures.
7. Installation and removal are verified on macOS and Linux.
8. No daemonless prompt-Hook path performs implicit routing for either native or
   configured-only Skills from persisted state.
9. Only sessions enrolled in the current takeover generation and exact
   visibility context, with a complete eligible snapshot, receive implicit
   host-native delivery.
10. Every enable, disable, repair, and uninstall config/state transition recovers
    idempotently from each crash point and never overwrites a concurrent user
    edit.
11. App Server notification, error, exit, version-mismatch, and restart behavior
    pass lifecycle tests without starting inventory work on UserPromptSubmit.
12. Route-time config verification and source_authorization_fingerprint tests
    prove that Source removal, config deletion, unreadable/invalid config, and a
    missed watcher event never retain authorization from index.db.

## 14. Future evolution

The following extensions fit the approved boundaries without changing the core
meaning of existing contracts:

- Additional host adapters with programmatic or observable activation.
- Replacement of version-gated native discovery with stable host inventory and
  effective catalog-exposure APIs when hosts provide them.
- Alternative LexicalIndex implementations such as Tantivy, admitted only when
  they pass the same routing-quality, latency, generation, and recovery tests.
- Optional embedding, reranking, and calibrated confidence providers.
- Windows watcher and IPC implementations.
- Remote Source providers and an explicit admission/trust workflow.
- Durable local usage feedback when a host can report activation.

Support for prompts, MCP servers, or other asset types is a separate future
design. The v0.1 core remains intentionally Skill-specific.
