# ConfidenceGuard CG7 and the NUMEK platform: final implementation explainer

**Purpose.** This document supports the CG7 implementation understanding gate. It teaches how the delivered CG7
system and the new NUMEK platform actually work: their architecture, data engineering, execution model, statistics,
governance, intelligence, operations, security, performance and limits. It explains; it does not accept, close the
gate, reopen the review or propose new work.

**Status.** Implementation, engineering verification, independent technical review and the review corrections are
complete. The understanding gate and founder acceptance are **not** closed by this document.

## 0. Source identity this explanation is bound to

| Item | Value |
|---|---|
| Final corrected CG7 commit | `1920a0b3` "Add CG7 S10 closure and independent review corrections" |
| Merged into `main` as | `116b58f2` (merge of `origin/main` into `cg7/s10-closure`) |
| Current `main` at writing | `0da4cfee` (a later DataTrust-only commit; **no CG7 path changed** after `116b58f2`) |
| Git tree of `116b58f2` | `7d4d6ab7e525bfeb721e0eeafc5757092f80328b` |
| `src/numek_platform` tree | `f0d79cf7af97cb77e6476565623f5dda6b3c0af9` |
| `src/confidenceguard/operations` tree | `7cd54f876a93d118b28428dbe76c465e4aac731c` |
| Schema | migrations `0001`–`0015` (`src/numek_platform/db/migrations/`) |

Authoritative records read for this explanation: the approved plan (sections A–Q plus Addendum R2), the closure
report [`validation/cg7/CG7_IMPLEMENTATION_REPORT.md`](CG7_IMPLEMENTATION_REPORT.md), the stage record
[`IMPLEMENTATION_STATUS.md`](IMPLEMENTATION_STATUS.md), the review corrections
[`docs/CG7_REVIEW_CORRECTIONS.md`](../../docs/CG7_REVIEW_CORRECTIONS.md), the method proofs
[`docs/CG7_SEQUENTIAL_METHODS.md`](../../docs/CG7_SEQUENTIAL_METHODS.md), the platform and CG7 docs, the
qualification results in `validation/cg7/results/`, and the source itself. Where plan and code differ, this document
describes the code.

**How to read the evidence labels.** "Teaching example" means numbers computed for this document to illustrate a
mechanism; they are not verification evidence. "Measured" and "qualified" refer only to the recorded runs named in
section 14 and the closure records.

---

## 1. Why CG7 exists

### 1.1 What CG1–CG6 already did

ConfidenceGuard is NUMEK's model-reliability product. Before CG7 it was a **workbench**: a person brought evidence,
ran an analysis, and read a report.

| Milestone | What it gave the user |
|---|---|
| CG1 | Evaluation of supplied predictions (binary, multiclass, regression): performance, calibration, abstention, distributions, with disclosed populations and refusals. No invented "reliability score". |
| CG2 | Calibration and uncertainty methods: fitting and applying calibrators and conformal predictors on declared fit / select / calibrate roles, with honest coverage claims. |
| CG3 | Longitudinal reliability: an append-only history of predictions, outcomes and corrections in a workspace catalog (catalog v2: SQLite index + JSONL objects), read "as of" a catalog sequence K and an availability time A; comparisons, mix/within decompositions and drift between periods. |
| CG4 | Failure discovery: finding regions where a model fails (discovery D, selection S), freezing them, and confirming them on independent data (C) under evidence-use accounting so a region is never "confirmed" on the data that found it. |
| CG5 | Decision policies: replaying a decision policy over history, model-implied expected costs, and policy assessments. |
| CG6 | Model execution, robustness and auxiliary failure predictors: running a registered predictor (`PredictorSpec`), perturbation studies, and a frozen auxiliary model that estimates failure risk. |

The common thread was **governed, reproducible evidence**: every number traces to a population, a K, a method
identity, and an evidence-use record that prevents reusing data in ways that would invalidate a claim.

### 1.2 What was missing

A deployed model does not wait for an analyst. Predictions arrive continuously, labels arrive days or months later,
upstream pipelines change, and someone has to notice, explain, respond and confirm recovery. CG1–CG6 could analyse
any of that *if someone ran them*, but:

- there was no way for production systems to **send** observations continuously and durably;
- nothing **watched** a deployment between analyses, and repeated looks at accumulating data would inflate false
  alarms if done naively;
- there was no **operational state**: conditions, incidents, owners, escalations, notifications;
- nothing connected an alarm to the CG2–CG6 investigations that could explain it, or to a response and a
  **recovery claim** that means something statistically;
- the storage underneath (one SQLite file plus a global file lock per workspace) serialized every writer and could
  not support a continuously running service with concurrent workers.

### 1.3 What CG7 adds

CG7 turns ConfidenceGuard into a **reliability operations service** that runs beside a customer's production models:

1. **Ingestion**: producers push batches over HTTP or a directory; a thin SDK buffers on disk; each batch is durably
   acknowledged, checked against a versioned contract, minimized, and published as CG3 evidence.
2. **Continuous monitoring**: event-time windows are evaluated as they close and as their outcomes mature, using the
   unchanged CG1–CG3 reducers, plus two **anytime-valid sequential methods**: SM1 detects changes with a bounded
   false-alarm rate; SM2 establishes recovery.
3. **Operations**: conditions with a lifecycle, incidents grouped by explicit rules, immutable detection dossiers,
   signed notifications.
4. **Intelligence**: typed hypotheses, a differential matrix of observations, information requirements, and a
   budgeted planner that selects CG2–CG6 investigations.
5. **Interventions**: evidence-backed response proposals, approval without side effects, a handoff the customer
   executes, separate execution-evidence standings, and R1/R2/R3 recovery verification.
6. **Product**: an API (66 routes), CLI, Python client, SDK, a web console, and HTML/PDF/JSON incident reports.

And underneath all of it, a new shared foundation: **`numek_platform`**.

### 1.4 Why this matters for NUMEK

CG7 is a foundation change, not a feature. NUMEK now has a platform package, independent of any one product
(`src/numek_platform/__init__.py`: "Analytical semantics ... do not live here. This package only stores, orders,
protects and executes"). It provides transactional evidence identity and ordering, immutable verified storage,
governance-before-access, fenced durable jobs, identity and authorization, audit, secrets and backups. ConfidenceGuard
is its first consumer; DataTrust is deliberately unchanged (plan C.2). The platform is shaped so that hosted
operation, remote workers and an S3 object store can be added later without changing evidence identity or semantics.

The guiding principle of CG7 is a refusal to overclaim: **NUMEK never changes production**, an absent alarm is
never health, an approval is never an execution, and an estimate is never an observation.

---

## 2. The NUMEK platform architecture

### 2.1 Concepts first

- **Transactional authority.** One system must decide, atomically, what is true: which facts exist, in what order,
  who owns which job, who read what. Two systems that each hold part of the truth disagree after a crash.
- **Immutable, content-addressed objects.** Large bytes (evidence records, packets) are written once and named by
  their SHA-256. Bytes that never change can be cached, copied and verified without coordination.
- **Ordering (a sequence).** Analyses must be reproducible "as of" a point. A monotonically increasing sequence number
  K per evidence history gives every read a precise, replayable meaning.
- **Leases and fencing.** A worker that crashes or pauses must not later write stale results. A lease gives it
  temporary ownership; a fence token (a counter that increases each time ownership changes) lets the database reject
  writes from anyone who is no longer the owner.

### 2.2 Final architecture

```mermaid
flowchart TB
  subgraph Producers[Customer side]
    SDK[numek_monitor SDK<br/>disk buffer] -->|HTTPS batches| API
    DIR[Directory drop] -->|pull| CTRL
  end
  subgraph Install[One NUMEK installation]
    API[API + console<br/>gunicorn gthread<br/>confidenceguard.operations.api]
    CTRL[Controller<br/>single leader<br/>scheduler, escalation, outbox, GC]
    subgraph Workers[Worker hosts]
      WARM[Warm pool<br/>essential lane]
      ISO[Isolated processes<br/>investigations]
    end
    PG[(PostgreSQL<br/>schema numek<br/>identity, K, governance,<br/>jobs, ops state, audit)]
    OBJ[(Object store<br/>immutable, sha256-addressed)]
    SEC[(Secret store<br/>0600 files)]
  end
  API <--> PG
  CTRL <--> PG
  WARM <--> PG
  ISO <--> PG
  API --> OBJ
  WARM <--> OBJ
  ISO <--> OBJ
  API --> SEC
  WARM --> SEC
  CTRL -->|allowlisted egress| HOOK[Webhooks / SMTP]
```

| Component | Responsibility | Where |
|---|---|---|
| PostgreSQL (≥16) | The single transactional authority: fact identities and locators, publications and K, objects' lifecycle, governance (evidence uses, entity registry, reserves), jobs and leases, controller leadership, all operations state, audit chain | `src/numek_platform/db/`, migrations `0001`–`0015` |
| Object store | Immutable bytes: evidence records (JSONL and Parquet codecs), encrypted raw batches, membership objects, monitoring packets, reference relations | `src/numek_platform/objects.py`, `evidence/codecs.py` |
| Secret store | Data keys, reserve HMAC secrets, channel keys, order secrets; never in the database, never returned by the API | `src/numek_platform/secrets.py` |
| Evidence layer | Publication (`publish.py`), verified pinned reads (`reader.py`), purge and compaction (`maintenance.py`), GC (`gc.py`) | `src/numek_platform/evidence/` |
| Governance | Reservations before protected reads (`ledger.py`), the only reader of outcome facts (`governance/reader.py`), sealed reserves (`reserve.py`) | `src/numek_platform/governance/` |
| Execution | Durable fenced jobs (`jobs.py`), worker hosts (`host.py`), child processes (`_child.py`, `supervision.py`), single-leader controller (`controller.py`) | `src/numek_platform/execution/` |
| Identity | Principals, argon2id passwords, sessions, scoped tokens, roles, sign-in throttling | `src/numek_platform/identity/` |
| Installation | One database + one object store + one secret store + catalog directories; P-LOCAL cluster manager | `installation.py`, `local/` |
| ConfidenceGuard on the platform | `PlatformCatalog` (CG3 catalog semantics on PostgreSQL), execution contexts, migration | `src/confidenceguard/platform_catalog.py`, `execution_context.py`, `migration.py` |
| CG7 operations | Registry, ingestion, monitoring, incidents, intelligence, interventions, API, CLI, reports, console | `src/confidenceguard/operations/`, `frontend/src/ops/` |

### 2.3 Why the old infrastructure was replaced

Catalog v2 was a good single-user store: one SQLite index, JSONL objects, and one whole-workspace lock for every
write. A continuously running service breaks its assumptions:

- **Concurrency.** Ingestion, window evaluations, investigations and the console all write at once. A global file
  lock serializes them; PostgreSQL row locks and the K protocol let them proceed and still produce one total order.
- **Global identity.** With many concurrent writers, uniqueness of fact identities and refusal of conflicting
  corrections ("forks") must be enforced by the database, not by a single writer's discipline.
- **Ownership.** A crashed or paused worker must be fenced out; SQLite has no notion of a lease.
- **Governance as a transaction.** "Record exposure, then read" must be atomic with the result. That needs the same
  transactional authority that holds the results.
- **Operations state.** Incidents, jobs, sessions and notifications are classic transactional data.

The alternatives considered in the plan (C.1) included keeping SQLite with a service lock and adding a separate
operations database; both left two authorities. The approved design makes PostgreSQL the only authority and the
object store purely a byte store whose objects are only meaningful through PostgreSQL rows.

### 2.4 Internal boundaries

- `numek_platform` never imports ConfidenceGuard. Canonical digests are restated in `canonical.py` byte-for-byte and
  a test pins equivalence, because changing them would change every historical fact identity.
- Analytical kernels (CG1–CG6 reducers, method identities, refusals) stay in ConfidenceGuard and are unchanged.
- Every repository call carries an `OrgScope` (`scope.py`); there is no unscoped query API. Every table has
  `org_id`, and composite foreign keys `(org_id, id)` make cross-organisation references impossible by constraint.

### 2.5 How this positions NUMEK

Worker hosts need only a database URL and object-store access, so they can move to other machines once an S3
store exists (the `ObjectStore` interface is the seam). OIDC plugs into the `IdentityProvider` seam. Row-level
security and per-org keys are deferred but the ownership columns exist from the first row. These are **prepared
seams**, not implemented capabilities.

---

## 3. Evidence, storage and data architecture

### 3.1 What a fact is

CG3 already defined evidence as **facts** of kinds `opportunity` (an event where a prediction was made), `prediction`,
`outcome`, `context`, `sample`, plus metadata kinds. Each fact has:

- an **identity**: a JSON list, for example a prediction is `[opportunity key, variant, slot, attempt]`;
- a **key** = SHA-256 of the canonical identity (64 hex);
- a **revision** (`initial`, then corrections), with a **predecessor** digest naming the revision it corrects;
- a **fact digest** = SHA-256 of the canonical record;
- a **payload**, and an **availability** time (when it became known).

CG7 kept this model exactly (plan H.2). What changed is where identity is enforced and where bytes live.

### 3.2 The fact index in PostgreSQL

`fact_index` (migration `0014_fact_routing.sql`) holds one row per (catalog, kind, key, revision) with: the digest,
predecessor, the object and **locator** (byte range in a JSONL object, or row in a Parquet object), the publication
that introduced it, and **non-identity attributes** used for selection: `event_tick`, `available_tick`,
`opportunity_key`, `target_key`, `entity_hash`, `event_hash`, `namespace`, `protected`.

Two unique indexes make identity global:

```sql
CREATE UNIQUE INDEX fact_identity ON fact_index (catalog_id, kind, route, key, revision);
CREATE UNIQUE INDEX fact_no_fork  ON fact_index (catalog_id, kind, route, key, predecessor) WHERE predecessor IS NOT NULL;
```

- The first means the same logical fact can exist only once. A second copy with the same digest is a *duplicate
  occurrence* (recorded in `fact_occurrences`); a different digest for the same identity is a *conflict*.
- The second forbids **forks**: two different corrections of the same predecessor.

**Partitioning and `route`.** The table is hash-partitioned into 32 partitions. A partitioned unique index in
PostgreSQL is only globally unique if it includes the partition key, so the partition key must be a function of
identity. Originally it was the key itself. S10 found that window reads selected predictions by their *opportunity*
key, which was not the partition key, so every read probed all 32 partitions and cost grew with history (defect 9).
The founder-approved fix (migration 0014) introduced `route`:

- predictions and context: `route = opportunity_key` = identity[0];
- every other kind: `route = key`.

A CHECK constraint enforces the rule. Because a prediction's opportunity key is part of its identity, `route` is still
a function of identity, so uniqueness stays global, and a window's opportunities, predictions and context now sit in
the partitions of its opportunity keys. Outcomes route by their own key, which equals the opportunity's `target_key`.
After the review, `publish` also refuses a prediction or context fact that does not name its opportunity
(`route_undetermined`), so one identity can never be split across two partitions (section 15).

### 3.3 Objects and their lifecycle

An object row is `(id, org_id, sha256, generation, physical_key, state, job_id, fence, …)` with physical key
`objects/<org>/<sha[:2]>/<sha>.<generation>`. States: `pending → active → tombstoned → reclaiming → reclaimed`.

```mermaid
stateDiagram-v2
  [*] --> pending: W2 (fence-checked insert)
  pending --> active: W4 publication activates it
  pending --> reclaiming: GC (attempt dead and older than pending_ttl)
  active --> tombstoned: purge / compaction / retention
  tombstoned --> reclaiming: GC (grace passed, no holds, no older pins)
  reclaiming --> reclaimed: bytes unlinked (idempotent)
```

Deduplication reuses only **active** objects. If identical bytes exist only as a tombstoned row, the writer creates a
new **generation**, so reclaiming generation g can never delete bytes generation g+1 needs (R2.1).

### 3.4 The write protocol (W1–W4)

`src/numek_platform/evidence/publish.py`:

| Step | Action | Why |
|---|---|---|
| W1 | Write bytes to `staging/<job>.<fence>/<uuid>`, fsync, hash | Bytes are durable and hashed before anything references them |
| W2 | Short transaction: check fence, insert `objects(state='pending')` | A stale attempt fails here; the row records the owner |
| W3 | Link into the permanent key, fsync directories | The object now exists at its final name |
| W4 | One transaction: fence → [exposure lock] → catalog (share) → objects (sorted, `FOR UPDATE`) → tombstone epoch (share) → **head row (`FOR UPDATE`, last)**; activate pending objects, insert facts, check deletion, set K = head + 1, commit | The result, its objects and its K appear atomically |

**Why the head lock is last and held until commit.** Two publications both want K. If each locks the head only at the
end, the one that locks first commits first, so **K order equals commit order**. A reader that sees head = K knows
every publication ≤ K is committed and will never change. This is "K-prefix consistency" (plan C.3).

**Global lock order** (job → exposure → objects → tombstones → head) prevents deadlocks: every transaction takes
locks in the same order. The S1 test suite runs randomized interleavings of publish, purge, compaction, GC and backup
and checks for no deadlocks (M.1).

**Idempotency.** Every publication has a `request_id` and `request_digest`. Replaying the same request returns the
original receipt; the same id with different content is refused (`idempotency_conflict`). Retries are therefore safe.

### 3.5 Reading evidence

`src/numek_platform/evidence/reader.py`:

1. `pin` commits a **read pin** recording K, the tombstone epoch and the maintenance epoch, *before* any locator is
   resolved. GC will not reclaim objects this reader could still hold locators to.
2. `resolve` returns locators for facts with sequence ≤ K in one REPEATABLE READ transaction, so a concurrent
   compaction is seen wholly or not at all. Selected purged facts refuse with `historical_evidence_unavailable`.
3. `read` loads each object into memory, **hashes exactly the bytes read**, compares with the index, and only then
   decodes that same buffer. There is no time-of-check/time-of-use gap: a file swapped on disk fails the hash.
4. `release` ends protection.

**Access modes.** `plain` never returns protected (outcome-bearing) facts or rows of sealed-reserve entities;
`governed` is reachable only through the governance reader with a reservation; `maintenance` moves bytes for
compaction and identity-only reserve claims without exposing values to analysis.

**Reading by route.** `resolve(routes=…)` issues one LATERAL index probe per route, pruned at run time to that
route's partition. `OFFSET 0` stops the planner from flattening the probe into a join that scans the whole index —
a real failure mode found in S10 (defects 2 and 10).

### 3.6 Codecs

`evidence/codecs.py`: legacy `utf8_jsonl_v1` (byte ranges, per-record digest checks exactly as v2), and
`observation_facts_parquet_v1` (one row per record holding the same serialization). Measured: Parquet would be 20.5%
of JSONL size, but **ingestion still writes JSONL**; the Parquet codec is used by compaction only.

### 3.7 Deletion, compaction, retention

- **Purge** (`maintenance.py`) records tombstones at a new tombstone epoch and a new K. It takes the tombstone row
  `FOR UPDATE`, so it waits for in-flight publications holding it `FOR SHARE`. A publication whose read pin predates a
  tombstone that covers facts it read aborts with `evidence_deleted_during_analysis`. Deletion and analysis are
  therefore linearizable.
- **Purged identities stay in the index**, so they can never be re-imported silently.
- **Compaction** rewrites Parquet objects, re-verifies every logical digest, moves locators in one transaction at a
  new maintenance epoch and tombstones the old objects. K, identities and digests do not change; assessments bind
  logical evidence, not physical hashes, so they survive compaction.
- **Retention** (`operations/incidents/pins.py`, `operations/retention.py`): observation facts after 400 days, raw
  batches after 7, quarantine after 30; pins from open incidents, proposals, studies and analysts protect windows;
  windows that lose facts become `summary_only` (aggregates kept, "not recomputable" stated). Raw day keys are
  destroyed live after retention, reported `destroyed_live`, never "deleted", because backups may still hold them.

### 3.8 Window selection and its equivalence guarantee

The core analytical read is "everything a window needs". `history_selection.load_history(…, window_ticks=…)`:

1. find opportunity keys with **any** revision whose event tick is in `[a, b)` at K (index only);
2. load their complete revision chains, their predictions and context **by route**, samples by opportunity key, and
   outcomes by target;
3. run the **unchanged** CG3 `select_history`.

Because `select_history` resolves heads per key with no cross-opportunity dependence, the result equals full-history
selection restricted to the window. This is a mandatory gate (`tests/platform/test_monitoring_windows.py`), tested on
histories with corrections that move events across window boundaries, late and out-of-order outcomes, invalid
clocks, attempts and slots; a mutation test proves a naive pruning would be caught. Two whole-history quantities are
outside a window's scope and are handled elsewhere: untimed opportunities (counted by health) and tombstones outside
the window.

### 3.9 Historical as-of reconstruction

Every analytical read names K and an availability time A. Because publications ≤ K never change and corrections are
new revisions, re-running a selection at the same (K, A) reproduces the same population digest, even after compaction
(tested), unless evidence was purged, in which case the read refuses rather than silently changing.

---

## 4. Migration and CG1–CG6 integration

### 4.1 What changed and what did not

| Unchanged | Changed |
|---|---|
| CG1–CG6 analytical kernels, method identities, contracts, refusals, receipts, error codes | Where durable state lives: PostgreSQL + object store instead of SQLite + JSONL |
| Fact identities, keys, digests, revisions, K semantics | No whole-workspace file lock; concurrency comes from fenced publication and DB constraints |
| The capture protocol and every `commit_capture` validation (identities, correction rules, chronology, immutability, duplicates, purged re-import refusal, dependencies, assessments) | Outcome-bearing facts are readable only under a prior evidence-use reservation |
| The public Python API (`ReliabilityWorkspace`, CLI, web workspace endpoints) | Integrity is verified over the consumed bytes on every read |
| Supervised execution for the local workbench | Analytical phases call `ctx.run(...)`, which decides where they execute |

The bridge is `PlatformCatalog` (`src/confidenceguard/platform_catalog.py`): a `history_storage.Catalog` whose state
lives on the platform. `Catalog(root)` returns it automatically when the workspace holds a `platform.json` binding,
so every call site, including supervised worker children, opens the right implementation without code changes.
Identities map one-to-one: v2 object ids (32 hex) become platform object UUIDs, v2 operation ids become publication
UUIDs, and the v2 K becomes the platform K.

### 4.2 The migration state machine (R2.6)

```mermaid
stateDiagram-v2
  [*] --> planned
  planned --> frozen: v2 locked out (user_version = 9002), inventory recorded
  frozen --> copying: inventory re-checked
  copying --> validating: every v2 K replayed (one transaction per K)
  validating --> cutover_committed: passing validation report, ONE transaction
  planned --> abandoned
  frozen --> abandoned
  copying --> abandoned
  validating --> abandoned
```

`src/numek_platform/legacy/migration.py` and `src/confidenceguard/migration.py`:

- **Freeze.** Under both v2 locks, `PRAGMA user_version` is set to 9002. Every released ConfidenceGuard runtime
  accepts only 1 or 2, so every legacy writer and reader refuses the workspace from that moment, durably, across
  crashes. Only the read-only `legacy_catalog_v2_reader` accepts 9002.
- **Inventory.** Per-K operation ids and digests, object hashes and sizes, fact counts, evidence uses, deletion state,
  stored in PostgreSQL and in a marker file. Resuming recomputes it and aborts on any difference
  (`migration_source_changed`).
- **Replay.** Each v2 operation becomes the platform publication with the *same* K, publication id, request id,
  request digest and receipt; objects keep their ids and bytes and are re-verified; v2 deletions become deletion
  publications at their K; v2 evidence uses become durable governance records with their membership. The platform's
  last K must equal the v2 K exactly after each step.
- **Inaccessibility.** The platform catalog stays `migrating` until cutover; every reader, writer, API and job refuses
  it.
- **Validation** (`migration.validate`): structural equality of everything replayed, full verify-on-read of every
  migrated object, byte-equal logical reconstruction of every retained fact, equal assessments, equal deletion
  previews and evidence-use overlap answers, and deterministic re-execution of every retained CG3 analysis.
- **Cutover**: a single PostgreSQL transaction that requires a passing report, marks the migration
  `cutover_committed` and the catalog `active`. There is **no reverse migration**; v2 stays frozen read-only.
- **Completion** is reported only after a post-cutover platform backup is recorded. For workspaces bound to a shared
  installation that backup is not available (limitation D-1), so they report `cutover_committed` but not `complete`.
- **Abandon** (before cutover only) drops the platform copy and restores the original `user_version`.

Deviation from the plan, disclosed: R2.6 asked for a verified v2 backup *at freeze*. It is not taken; the freeze
changes only `user_version` and one settings row, and abandon restores them, so the v2 bytes remain the
pre-migration copy.

### 4.3 How compatibility was established

- Frozen v2 fixture workspaces generated by the pre-retirement runtime (CG3–CG6 features, deletions, restatements,
  evidence uses, CG6 blobs) pass validation; crash injection at every state and K boundary resumes correctly;
  abandon restores v2 byte-for-byte; a frozen catalog refuses the HEAD runtime (S3 closure, status file).
- The full CG1–CG6 suites run on platform fixtures. The only removed assertions were lock-contention checks, replaced
  by concurrency tests; the S3 port table in the status file lists each changed test and why.
- After the review corrections: CG1 38, CG2 43 (1 skip), CG3 67, CG4 312, CG5 109, CG6 104 (10 hardware skips) pass.

Known limit: migration validation re-executes retained CG3 analyses; CG4–CG6 results are validated by byte-equal
reconstruction of their inputs and identical reopening, with a CG4 re-execution in the tests but no CG5/CG6
re-execution in the report.

### 4.4 How CG1–CG6 now interact with CG7

- **CG1–CG3** compute every window measure: `monitoring/measures.py` calls CG3's `longitudinal._evaluate` on the
  window's `HistoryStore` (CG1 distributions, performance, calibration; CG2 losses) and CG3 `_drift` against the
  frozen reference (KS, W1, TV, JS with CG3's refusals).
- **CG4** regions are frozen membership artifacts that monitoring applies to each unit's covariates
  (`intelligence/regions.py`), and CG4 confirmation studies can be backed by the sealed reserve (section 8).
- **CG5** policy definitions are structural inputs for association; CG5's `model_implied` cost semantics define the
  outcome-free estimator family; a CG5 replay is a valid `hypothetical_replay` evidence basis for a proposal.
- **CG6** registered predictors drive the sampled output-consistency audit and the shadow-replay investigation.
- **CG2** recalibration and uncertainty studies are catalogued as investigation templates, but refuse to run
  automatically (restricted / not monitored).

---

## 5. Execution infrastructure and operational engineering

### 5.1 Concepts

- **Durable job queue.** Work is a row (`jobs`) in the same database as its results, so "the job exists" and "the
  result exists" are transactional facts, not messages that can be lost.
- **Lease.** A claim gives a worker ownership until `lease_expires_at`; it must renew.
- **Fence token.** Each claim increments `fence`. Every consequential write first locks the job row and checks
  `fence = mine`. A worker that paused for longer than its lease, then woke up, matches zero rows and aborts.
- **Leader election via a row.** One controller row with an `epoch` that increments on every change of holder; every
  controller write asserts `(holder, epoch)` in its own transaction.
- **Process-tree supervision.** A job may spawn threads and subprocesses (BLAS, DuckDB). Memory must be measured
  across the whole tree, and native thread pools must be capped *before* the libraries are imported.

### 5.2 How work moves

```mermaid
sequenceDiagram
  participant C as Controller (leader, epoch e)
  participant DB as PostgreSQL
  participant H as Worker host
  participant P as Job process
  C->>DB: enqueue ops_monitoring_cycle (assert leader e; idempotency key per deployment+slot)
  H->>DB: claim (FOR UPDATE SKIP LOCKED, fits budgets) → fence = f+1, lease 60 s
  H->>P: send job spec (fresh context, private 0700 scratch)
  loop every lease/3
    H->>DB: renew WHERE fence = f+1
  end
  P->>DB: reservation, publication (each checks fence f+1)
  P-->>H: result
  H->>DB: complete WHERE fence = f+1
```

`src/numek_platform/execution/`:

- **Lanes**: `essential` (ingestion, window evaluation, detectors), `investigation` (CG2–CG6 analyses, domain
  classifier), `maintenance` (GC, scrub, compaction, retention, backfill). Essential slots are reserved, so
  investigations cannot starve monitoring.
- **Classes**: `warm` (long-lived processes reused for short jobs), `isolated` (a fresh process per heavy job),
  `inline` (an API request that needs a fence, such as receiving a batch).
- **Admission**: each job declares `rss_bytes`, `threads`, `seconds`, `scratch` and an optional `device`
  (`cpu|mps|cuda:N`); a host claims only what fits its budgets.
- **Supervision** (`host.py`): the host polls the child, renews the lease every third of the lease period, and kills
  the process tree on fence loss, on the whole-job deadline, or when tree RSS (via `psutil`) exceeds the budget.
- **Native thread caps** (`_child.py`): `OMP/MKL/OPENBLAS/VECLIB/NUMEXPR_NUM_THREADS` are set in the environment before
  the child imports NumPy or DuckDB, and `threadpoolctl` applies the cap again.
- **Warm isolation**: pools are keyed by (organisation, thread cap); each job gets a fresh context and scratch
  directory; after a job, registered module-state probes must be unchanged and the job's objects unreachable, or the
  process is recycled. Processes also recycle after 100 jobs or on high RSS.
- **Retry**: retryable failures go back to `queued` with `not_before = now + base·2^(attempts−1)`; analytical refusals
  are terminal; after `max_attempts` a job is `dead`. Retries reuse the job's idempotency key and publication request
  id, so they cannot duplicate results.
- **Cancellation**: a database flag, read at renewal; the host marks the job cancelled and kills the tree.
- **Lease expiry**: the controller's `expire_leases` requeues running jobs whose lease passed, with `fence + 1`.
- **Leadership**: `controller.py` holds a lease on database time (`now()`), so host clock skew cannot steal
  leadership or expire a live job lease (tested at ±1 h).
- **Database outages**: worker and controller loops treat a dropped or unavailable database as transient; attempts
  that lose their connection are retried under a new fence (tested with a real restart).

### 5.3 Execution-agnostic services

ConfidenceGuard previously spawned a supervised process at 35 call sites. Each now calls `ctx.run(operation, args,
config)` (`src/confidenceguard/execution_context.py`):

- `SpawnContext` (default; the local workbench) spawns a supervised interpreter exactly as before;
- `InProcessContext` (platform jobs, already isolated by their host; migration validation) calls the phase directly,
  pickling arguments and results so caller and phase never share mutable state, checking cancellation and deadline
  at phase boundaries, and isolating process-local governance per phase.

The analytical functions are unchanged; only where they run differs.

### 5.4 What the resilience tests established (M.3)

`tests/platform/test_resilience.py` and focused tests: a crash at each of five processing boundaries then retry
(published once, K contiguous, no duplicate fact, funnel reconciled); a full object store (`storage_full`, HTTP 507,
no partial file, nothing acknowledged); SIGKILL of a worker host mid-job at two points; SIGKILL of an API worker and
of the whole server (acknowledged batches kept, ready within 60 s); SIGKILL of the controller (successor at
epoch + 1, old epoch refused); clock skew; a database restart; webhooks answering 500 and hanging, through to the
dead letter. These found three real defects, which were fixed in S10 (section 14).

---

## 6. Production ingestion and continuous monitoring

### 6.1 Registration

`operations/registry.py`: a **system** owns one evidence catalog (one K sequence) and a namespace; a **deployment**
belongs to a system, has a tier and optionally a registered identity (model id, version, artifact digest, CG6
`PredictorSpec`, customer Ed25519 public key); a **source** belongs to a deployment and has a versioned **contract**
(`operations/contracts.py`): format (CSV or JSONL), permitted fields with types, vocabularies, ranges,
probability checks, identity fields, probability-sum groups, the event-time field, and a CG3 `PredictionBatchSpec`
template that maps rows to CG3 identities. Ingest tokens are service tokens scoped to one source.

### 6.2 The path of one batch

```mermaid
sequenceDiagram
  participant App as Producer app
  participant SDK as numek_monitor
  participant API as Ingestion API
  participant DB as PostgreSQL
  participant OS as Object store
  participant W as Worker (essential lane)
  App->>SDK: log(row)  (never blocks, never raises)
  SDK->>SDK: append to disk segment; fsync group commit ≤ 200 ms
  SDK->>API: POST /sources/s/batches (Numek-Batch-Id, token)
  API->>DB: same (source, batch id)? same bytes → same receipt; different → 409
  API->>OS: AES-256-GCM encrypt with day key; W1–W3 (fsync)
  API->>DB: one txn: activate raw object, insert batch 'received', enqueue job
  API-->>SDK: 202 receipt  (exact bytes durable and will be processed)
  W->>DB: claim ops_ingest_batch
  W->>OS: decrypt; parse; drop undeclared fields (counted); check rows
  W->>DB: publish accepted rows via CG3 capture at one K; quarantine failed rows; final counts
```

What each acknowledgment state means (plan H.5, `numek_monitor`):

| State | Guarantee |
|---|---|
| `buffered_memory` | none; lost if the process dies |
| `buffered_disk` | survives a process crash, not disk loss |
| `sent` | in flight |
| `acknowledged` (202) | the exact bytes are durable and encrypted at the installation and will be processed |
| `validated` / `published` / `quarantined` | parsed against the contract; facts visible at K; or failed with recorded reasons |
| `dropped` | the SDK buffer was full; counted and reported in the next batch's `Numek-Dropped-Rows` header |

Delivery is **at least once** with batch and fact idempotency. There is no exactly-once claim: what NUMEK
guarantees is that redelivery never duplicates a fact.

**Processing** (`ingest.process_batch`) keeps only contract fields (values of undeclared fields never reach storage),
runs deterministic row checks (standing D), quarantines failing rows encrypted and minimized with reasons and field
names (never values), and publishes the accepted rows through the CG3 capture path, so CG3's identity, correction
and dedup rules apply unchanged. Facts that conflict with retained evidence are quarantined per fact instead of
refusing the whole batch. The funnel reconciles per batch: `rows_received = rows_accepted + rows_quarantined`, and
`facts_published = facts_new + facts_duplicate`.

**Backpressure**: above a pending-batch count or raw-byte budget, receive answers 429 (`backpressure`) with
`Retry-After`; a full disk answers 507; a database outage answers 503.

**Backfill** batches (`Numek-Mode: backfill`) run in the maintenance lane and create window *revisions*; they never
enter running detectors.

**Directory pull** fingerprints files (path, size, mtime, sha256) into batches and never deletes customer files.

### 6.3 Watermarks and window closure

A producer may declare a watermark ("everything through time t has been sent"). A window `[a, b)` closes when:

- every source's watermark ≥ b → standing `producer_declared_complete`; or
- `now − b ≥ allowed_lateness` (default 6 h) → `assumed_complete_after_lateness`.

Rows arriving at or before the watermark current at receipt are counted as late. Closure standing is recorded with
every evaluation.

### 6.4 Deployment identity standings

`operations/identity.py` records each standing separately with its evidence:

| Standing | Established when |
|---|---|
| `declared` | the producer states model id/version/digest |
| `registered` | the declared identity equals the deployment's registered identity |
| `spec_compatible` | the contract's task (kind, classes, positive class) matches the registered predictor's |
| `sampled_output_consistent` | a keyed-random sample of logged inputs replayed through the registered CG6 predictor reproduces the logged outputs within tolerance; the mismatch rate carries a one-sided Clopper–Pearson upper bound; unreplayable rows are counted, never assumed consistent |
| `customer_signed_statement_verified` | an Ed25519 signature over a canonical statement verifies against the registered customer key |

Agreement on samples is never attestation; runtime (TEE) attestation is not implemented and never inferred.

### 6.5 Monitoring definitions: inspect, then confirm

A **monitoring definition** (`monitoring/definitions.py`) declares: the variant, window length and start, maturity
(`equal_followup` with a follow-up horizon, or `mature_as_of`), allowed lateness, unit design (`entity_first` or
`event` with an independence declaration), the reference period and `alpha_ref`, detectors (statistic, δ, target
false alarms per 30 days or α, target shift, maximum useful delay), regions, cohorts, estimators, rules and
tolerances.

`inspect` records a new version and computes, before anything runs:

- the frozen reference (once per rule and K);
- per detector: admission or refusal, the null level m₀ = U_ref + δ, α, the planner's expected delay in units and days
  including maturity and window lag, power status, formal or descriptive standing with reasons;
- estimators and rules.

`confirm` requires the exact **inspection digest** the operator saw, so nobody can confirm a definition different
from the one inspected. Confirmation supersedes the previous version; detectors never carry state across versions.
A definition confirmed after its monitoring start is flagged `added_after_observation`, and its detectors consume
only windows starting after confirmation.

### 6.6 The monitoring cycle

`monitoring/runtime.py`. Each confirmed definition has two phases per window:

- **close** (after closure): outcome-free measures, drift against the frozen reference, the original estimator
  records, rules, and outcome-free detectors (abstention, failure, missing field, region membership);
- **maturity** (after window end + maturity horizon + lateness): matured measures, matched estimator accountability,
  rules, and outcome detectors (error, high-confidence error, Brier).

**One window phase is one transaction**, holding in order: the fence; the exposure lock; the packet object; the
consumption of the window's reservation; the evaluation row; for every detector a unique segment row and a state
update guarded by the previous state version and by **window contiguity** (`cursor_window = index − 1`); the admitted
unit hashes; signals and estimates. Consequences:

- a replay never applies a window twice (unique segment) and never skips one (contiguity check → `detector_conflict`,
  the cycle retries);
- a result can never exist without the evidence-use record that authorized its reads.

```mermaid
flowchart LR
  A[Window closed] --> R[Reserve window<br/>purpose monitoring_outcome<br/>committed first]
  R --> S[Select by route at K<br/>CG3 select_history]
  S --> M[CG1/CG2/CG3 measures<br/>CG3 drift vs frozen reference]
  S --> U[Unit stream<br/>predictable inclusion<br/>HMAC order]
  U --> D[SM1 / SM2 kernels]
  M --> Rl[Rules → D/P signals]
  D --> Sg[Alarms / claims → F or P signals]
  M --> E[Estimators → E records]
  Rl & Sg & E --> T[One transaction: packet, evaluation,<br/>segments, states, signals, consume reservation]
  T --> C[Conditions → incidents → notifications]
```

**Late publications.** A cursor-based scan (`ops_revision_cursors`, migration 0013) finds facts published since the
last scan, links them by index probes to the opportunities of already-evaluated windows, and gives each affected
window a new evaluation **revision** (a new measurement version; the old one kept). Late units never enter a running
detector; they are counted as `late_excluded`. Facts for windows not yet evaluated are first evaluations, not
revisions. Close-phase scans do not link outcomes, because outcome arrivals are maturation, not lateness, for
outcome-free measures.

### 6.7 Health and the coverage map

`monitoring/health.py` reports source freshness, volume, quarantine and failed batches, known producer loss,
processing backlog, failed jobs, untimed opportunities, closure and maturity backlog, and per-detector standing,
power, cursor lag and late exclusions. Health conditions are D signals (for example `monitoring_stale`,
`empty_window`, `notification_dead_letter`).

The **coverage map** says, per monitoring dimension (integrity, behavior, matured performance, calibration and
uncertainty, regions, longitudinal, execution and identity, policy), whether a formal detector with adequate power
covers it, or only a descriptive or underpowered one, or nothing, or whether it is stale. Policy is reported as not
implemented. **Absence of conditions is never shown as health.**

---

## 7. Statistical methodology and reliability science

### 7.1 The standing taxonomy (read every claim through it)

| Code | Standing | What it means | Example in CG7 |
|---|---|---|---|
| D | deterministic violation | A rule was broken; no inference involved | a contract check failed; a window closed empty; a dead-lettered notification |
| F | formally admitted claim | A probability statement whose assumptions are declared and whose admission rules passed | an SM1 alarm; an R2/R3 recovery claim |
| P | practical / descriptive | An effect beyond a declared threshold, no probability statement | a drift distance above threshold; a descriptive SM1 alarm |
| E | estimated | A model-implied quantity under a named assumption | implied issued error from predicted probabilities |
| X | experimental | CG6 execution evidence | a perturbation study |
| A | association | Things co-occur or share inputs | a structural link between two conditions |
| H | hypothesis | An explanation under consideration | H-COMP "composition shifted" |

Nothing moves up this ladder by repetition: many P signals never make an F claim; an E estimate that has matched
outcomes well historically is still E.

### 7.2 Why naive monitoring fails

Suppose each day you test "has the error rate risen?" at 5%. After 100 days, even if nothing changed, you expect
about five false alarms, and the probability of at least one is near 1. Classical tests are designed for one look at
a fixed sample. Monitoring is an unbounded sequence of looks at a growing sample. CG7 therefore uses
**anytime-valid** methods: statistics whose error guarantees hold no matter how often, or when, you look.

The tool is a **nonnegative supermartingale**: a process Mₙ ≥ 0 with M₀ = 1 whose expected next value, given the past,
is at most its current value. Think of it as the wealth of a gambler betting against the null hypothesis in a game
that is fair or unfavourable to the gambler when the null is true. **Ville's inequality** says
P(supₙ Mₙ ≥ 1/α) ≤ α: under the null, the chance that wealth *ever* reaches 1/α is at most α. Because the bound is
over all n at once, looking every day costs nothing.

### 7.3 The unit stream (what the detectors see)

`monitoring/units.py`. A **statistic** maps a selected window row to X ∈ [0, 1], rescaled by declared true bounds:

| Statistic | Phase | X |
|---|---|---|
| `error` | maturity | 1 if the issued decision ≠ the matured label, else 0 |
| `high_confidence_error` | maturity | error among issued decisions with confidence ≥ the declared level |
| `brier` | maturity | Brier score ÷ its bound (1 binary, 2 multiclass) |
| `abstention`, `failure`, `missing_field` | close | indicators (outcome-free) |
| `region_membership` | close | 1 if the unit is in a frozen CG4 region (exposure; covariates only) |

Unbounded losses (log loss, squared error) are refused: the methods need X ∈ [0, 1].

**Predictable inclusion.** Which units enter the stream may depend only on information available before the outcome
value: selected state, outcome availability and maturity, unit design, covariate-only region membership. Units with
invalid outcome values are excluded and counted; nothing is ever filtered *by value*. This matters because the proofs
require that the decision to include unit i is made before Xᵢ is revealed.

**Unit design.** `entity_first` (default): the first eligible unit of each entity in a definition version, so repeated
entities do not create the positive dependence that breaks the null. `event`: every unit, which requires an
independence declaration.

**Order.** Units enter in window order, then by HMAC(secret, event key). The order is deterministic, reproducible,
and independent of X.

### 7.4 SM1: change detection with a bounded false-alarm rate

**Problem.** Alarm when the conditional risk of included units rises above an acceptable level, with a guaranteed
bound on false alarms however long the detector runs.

**Null hypothesis.** H₀: E[Xᵢ | past] ≤ m₀ for every unit i, where m₀ = U_ref + δ: the reference's finite one-sided
upper bound plus a declared practical tolerance δ.

**The statistic** (`monitoring/eprocess.py`, `EDetector`). For a grid of K = 12 bet sizes
λ_k = (0.5/m₀)·2^(−k), each component is a CUSUM e-detector

  C_t^(k) = max(C_{t−1}^(k), 1) · (1 + λ_k (X_t − m₀)),  C_0 = 0,

and the detector statistic is the average D_t = (1/K) Σ_k C_t^(k). It alarms when D_t ≥ 1/α, then resets every
component to 0. Everything is computed in log space.

**Intuition.** Each factor 1 + λ(X − m₀) is a bet: if X = 1 (an error), wealth multiplies by 1 + λ(1 − m₀); if X = 0
it multiplies by 1 − λm₀. Under the null the expected factor is ≤ 1, so wealth does not grow on average. The
`max(·, 1)` is the CUSUM restart: if wealth has fallen below 1, start afresh, so evidence accumulated before a change
does not mask it. Mixing several λ covers both large and small shifts without choosing in advance.

**Why the grid has that range.** For X = 0 the factor is 1 − λm₀; it must stay positive, so λ < 1/m₀. The largest
grid value is 0.5/m₀, giving factor 0.5 for a success: wealth can halve but never hit zero.

**Guarantee (R2.4; full proof in `docs/CG7_SEQUENTIAL_METHODS.md`).** For every unit s define the mixture martingale
started at s, M^(s)_t = Σ_k w_k Π_{i=s}^{t} (1 + λ_k(X_i − m₀)), a nonnegative supermartingale equal to 1 just before
s. CUSUM is dominated by the Shiryaev–Roberts sum, so within a segment (between resets) D_t ≤ Σ_{s in segment}
M^(s)_t. An alarm at τ needs D_τ ≥ 1/α, so 1{alarm at τ} ≤ α Σ_{s∈seg(τ)} M^(s)_τ. Each start s lies in exactly one
segment, which ends at a stopping time σ_s. Summing over alarms up to a horizon U that is a stopping time and applying
optional stopping to each M^(s):

  **E[N_U] ≤ α · E[U]**,

the expected number of false alarms is at most α per included unit, with resets, for deterministic or random
horizons. For a deterministic n, P(any false alarm in n units) ≤ nα.

What this gives operationally: choose α = target false alarms per month ÷ expected included units per month. The
console shows α·U(t) labelled "bound evaluated at observed volume (an estimate of the right-hand side, not a
realized-period guarantee)". Expected counts add by linearity across detectors and deployments, so a fleet's bound is
Σ α_d E[U_d], with no independence assumption.

**Reference uncertainty.** m₀ uses U_ref, which is itself estimated. Each reference r defines the event
B_r = {μ_ref ≤ U_ref} with P(not B_r) ≤ α_ref. The guarantee is stated *conditionally*: with probability ≥ 1 − Σ_r α_ref,r
over the distinct references in use, every detector satisfies E[N] ≤ αE[U]. It also assumes the reference sample is
independent of the monitored stream; the measured reference/stream entity overlap is shown with every alarm.

**Teaching example (computed for this document, not verification).** A reference of 10,000 units with 500 errors
gives a Clopper–Pearson 99% upper bound U_ref = 0.0553. With δ = 0.01, m₀ = 0.0653. The largest bet is
λ₀ = 7.66: an error multiplies that component by 8.16, a success by 0.5. Targeting one false alarm per 30 days at
10,000 units/day gives α = 1/300,000 = 3.3×10⁻⁶, so the alarm threshold is log(1/α) = 12.6 in log space. The planner
predicts an expected delay of about 3,445 units (0.34 days) for a shift to 9% error; at 500 units/day it would be
6.9 days. Simulating 20,000 units at 5% followed by 20,000 at 9%, the detector alarmed at unit 22,538 with descriptive
onset 20,031 (true change at 20,001), then reset and alarmed again at 24,011, which attaches to the same condition.

**What an SM1 alarm says** (fixed wording, `runtime._alarm_signal`): the matured observed-label sequence is
inconsistent with per-unit conditional risk never exceeding m₀; risk exceeded that level at some point after
approximately the onset. **What it does not say**: the average risk over the period, the cause, a probability that
degradation occurred, or anything about unlabelled, immature, reserve-held or late-excluded units. The post-onset
mean shown after an alarm is descriptive (selection-biased).

**Admission (when an SM1 detector is formal).** The reference statistic has a registered finite design
(Clopper–Pearson for Bernoulli statistics with independent units, Hoeffding for bounded means, or the CG6
bounded-cluster ratio when entities repeat under `event` design with a declared maximum per entity); outcome
detectors use `equal_followup` maturity; `event` design has an independence declaration; and the planner says the
expected delay plus maturity and window lag is within the declared maximum useful delay. Otherwise the detector is
`descriptive` (m₀ = reference mean + δ, no probability statement) or `insufficient_power` (it runs but does not count
as coverage).

**Comparability.** Every alarm compares, per detector and window: label availability among units whose follow-up
elapsed and the invalid-outcome rate (outcome detectors; tolerance 0.1), and the late-exclusion rate (tolerance 0.01;
the reference has none). Beyond tolerance the alarm reads "formal for the included population; population definition
has shifted relative to reference (rates…)". This is an interpretation flag, not a validity downgrade: informative
lateness or selective labelling changes *what population the claim is about*, not the false-alarm guarantee for that
population. Entity-first thinning is recorded but deliberately not compared (the stream accumulates repeat entities
over months; the reference covers one period).

**Dependence.** Positive dependence (repeated entities, common shocks) can make conditional risk exceed m₀ while
marginal risk is fine, which inflates alarms. `entity_first` mitigates repeated entities; common shocks are a declared
assumption on every alarm. Q-E4 measures the inflation when these assumptions fail.

### 7.5 The detection planner

For a sustained shift from m₀ to m₁, the expected log growth per unit of a component with bet λ is
g(λ) = E[log(1 + λ(X − m₀))]. For a fixed mean m₁ on [0, 1], log is concave, so the chord inequality gives
log(1 + λ(x − m₀)) ≥ (1 − x)·log(1 − λm₀) + x·log(1 + λ(1 − m₀)): the Bernoulli law minimizes g. So

  g(λ) ≥ m₁ log(1 + λ(1 − m₀)) + (1 − m₁) log(1 − λm₀),

and the planner's expected delay ≈ (log(1/α) + log K) / max_k g(λ_k) is conservative for any [0, 1] statistic. It is
shown at inspection with days (using the reference's included-unit rate) plus maturity and window lag. Q-E5 checks it
empirically (section 7.10).

### 7.6 SM2: anytime-valid recovery

**Problem.** After an intervention, claim "risk is now acceptable" with an error guarantee that survives daily looks.

**A flaw found and corrected during planning (R2.5).** A betting product Π(1 + λ(θ − Xᵢ)) is a supermartingale only
if *every* unit's conditional risk is ≥ θ. Rejecting that only shows risk dipped below θ *at some point*, which is not
recovery. SM2 instead bounds the **running average of conditional means**, μ̄ₙ = (1/n) Σ μᵢ with μᵢ = E[Xᵢ | past].

**Derivation.** Let Sₙ = Σ (μᵢ − Xᵢ). Each increment has conditional mean 0 and lies in an interval of length 1, so by
the conditional Hoeffding lemma E[e^{λ(μᵢ − Xᵢ)} | past] ≤ e^{λ²/8}. Hence Lₙ(λ) = exp(λSₙ − λ²n/8) is a nonnegative
supermartingale. Mixing over λ ~ N(0, 1/ρ) (Robbins' normal mixture) gives, in closed form,

  Lₙ = √(ρ / (ρ + n/4)) · exp( Sₙ² / (2(ρ + n/4)) ),

still a nonnegative supermartingale. Ville gives P(∃n: Lₙ ≥ 1/α) ≤ α. Inverting:

  **μ̄ₙ ≤ X̄ₙ + (1/n)·√( 2(n/4 + ρ) · log( √((n/4 + ρ)/ρ) / α ) )  for all n simultaneously, w.p. ≥ 1 − α.**

ρ > 0 is fixed before verification starts (default planned support / 4); any fixed ρ is valid, and ρ only moves where
the sequence is tightest.

**Claims.** R2 (fixed threshold θ): claim when the upper sequence is below θ with ≥ 30 units; error ≤ α. R3
(non-inferiority): θ = L_ref + Δ, with L_ref the reference's finite *lower* bound; error ≤ α + α_ref; a wide reference
makes R3 harder, which is the right direction.

**Teaching example.** With α = 0.05, ρ = 100 and an observed mean of 0.10, the upper sequence is 0.951 at n = 30, 0.379
at n = 100, 0.191 at n = 400 and 0.150 at n = 1,000. An R2 claim with θ = 0.20 would be made at about n = 400.

**Interpretation.** R2/R3 concern the *average conditional risk of included units since the verification start*, not
instantaneous risk. SM1 keeps running; an SM1 alarm after a claim is a recurrence. Reaching the plan horizon without
a claim is `recovery_not_established`.

**Admission (review correction B1).** An SM2 test is formal only under the same rules as SM1: `equal_followup` for
outcome statistics, independence for `event` units, and a registered reference design for R3. Otherwise it runs as
`descriptive`; a crossing is a `descriptive_recovery_indication` (P) and never recovers a condition or verifies a plan.

### 7.7 Finite reference bounds

`references.bounds`: at least 30 included units; Clopper–Pearson (exact binomial, via Beta quantiles) for 0/1
statistics with independent units; Hoeffding (width (b − a)√(log(1/α)/(2n))) for bounded means; the CG6
bounded-cluster ratio (Hoeffding over entities with a declared per-entity maximum) when entities repeat under
`event` design. Teaching example: 500/10,000 errors gives a 99% CP interval of [0.0451, 0.0553]; a Hoeffding bound at
the same n would add ±0.0152, much wider, which is why CP is used for indicators.

### 7.8 Outcome-free estimators and accountability (standing E)

`monitoring/estimators.py`. Labels lag; estimates fill the gap honestly.

- **Implied issued error** = mean over *issued* units of 1 − p_d(x), where d is the issued decision (abstentions
  excluded). If the model is calibrated, this is the expected error rate of the issued decisions. Assumption:
  `calibration_transfer`.
- **Implied Brier**: binary p(1 − p); multiclass 1 − Σ_c p_c², matching CG1's Brier definition.
- **Composition projection** Π = Σ_g ŵ_g^cur · r_g^ref: current group shares times the reference's within-group risks
  (CG3's mix-only term). Assumption: `unchanged_within_group_risk`. Formal bounds only when every group has a finite
  reference bound (Bonferroni-split α); otherwise descriptive.
- Regression and score-only outputs get **no** model-implied estimate (refused).

**Matched-population accountability.** The original estimate on window population P_W is immutable. When outcomes
mature on O ⊆ P_W, the system adds the same formula restricted to O, the realized value on O with a CP or Hoeffding
interval, the coverage |O|/|P_W| and exclusions by reason. The ledger reports signed bias, mean absolute error,
exceedances, bias trend and applicability. Two cautions are stated everywhere: a matched comparison tests the
assumption on O, not on P_W; and historical accuracy does not establish that the assumptions hold now.

**Poisson-binomial diagnostic.** Under the calibrated-model assumption with conditionally independent `entity_first`
units, the error count on O follows a Poisson-binomial distribution with the matched probabilities; the exact
two-sided tail probability is reported as a **diagnostic** (no multiplicity control, never formal). It requires
individual-level calibration, which marginal calibration does not establish, and says so.

### 7.9 Investigation statistics

- **Domain classifier** (`intelligence/domain.py`): is the current population distinguishable from the reference?
  One row per entity per arm; entities in both arms excluded; keyed 50/50 split; HistGradientBoosting fit on half A,
  scored on half B. Outputs are descriptive: held-out AUC (no interval claimed), permutation importance (association),
  calibration of the domain probability. An **optional exploratory test** permutes arm labels among half-B entities
  10,000 times conditional on the fitted classifier, valid under exchangeability of reference and current entities
  under H₀, refused below 300 entities per arm, and labelled an exploratory single look, never formal. Seasonality is
  itself a difference, stated.
- **Neyman allocation** (`intelligence/guidance.py`): to estimate current-population risk Π = Σ w_g r_g with a fixed
  labelling budget, allocate n_g ∝ w_g √(r_g(1 − r_g)) (reference risks; 0.5 when unsupported). This minimizes the
  stratified estimator's variance **only if labels are obtained by random sampling within strata**, which the guidance
  states, with the expected 95% half-width versus proportional allocation. The separate "priority list" (exposure ×
  projected excess risk) is labelled a heuristic for impact, not an uncertainty-reduction claim.

### 7.10 Qualification (M.2): what was run and what it shows

Locked protocol `validation/cg7/sequential_protocol.json` (SHA-256 `584746bb…`, matching the results file); results
`validation/cg7/results/sequential_qualification.json`; kernel `eprocess.py` unchanged since the run.

| ID | What | Result |
|---|---|---|
| Q-E1a | Exact enumeration of all 2²⁰ Bernoulli paths, 3 values of m₀, 2 values of α, with resets: exact E[N₂₀] and P(N₂₀ ≥ 1) against nα | worst ratio to the bound 0.020 (pass) |
| Q-E1b | Recursion equals brute-force CUSUM, CUSUM ≤ Shiryaev–Roberts | 362 alarms compared, 0 mismatches |
| Q-E1c | Log-space stability over 10⁸ units | finite state; prefix equal to the detector |
| Q-E1d | SM2 closed form against numerical integration; exact false-claim probabilities | equal; far below α |
| Q-E2 | SM1 boundary-null simulation, n = 20,000, 2,000 trials per panel: Bernoulli 0.005/0.05/0.2, Beta-bounded, Markov-modulated martingale null, entity-thinned repeated entities | 0–4 first alarms per panel against an allowance of nα·trials = 100 |
| Q-E3 | SM2 null: constant μ = θ, alternating and drifting μᵢ whose running average equals θ | 0 false claims in 2,000 trials per panel |
| Q-E4 | Violations: unthinned repeated entities, common shock, unrepresentative reference | first-alarm rates 0.99, 0.99, 0.33: **expected inflation, documented as limits** |
| Q-E5 | Planner: two effects × two volumes, 400 trials | observed median delay 0.87–0.93× the prediction (within [0.5, 1.5]) |
| Q-DC | Domain-classifier exploratory test, 500 null runs | 4.2% rejections at 0.05, binomial p = 0.82 |

One harness rerun is disclosed (a JSON serialization fault after Q-E2 had computed; same seed and code). What these
establish: the implementation matches the mathematics and the bounds hold, very conservatively, under the null and
under the declared dependence structures. They do **not** establish detection power on customer data, or validity
when the declared assumptions fail (Q-E4 shows they matter).

---

## 8. Evidence governance and scientific integrity

### 8.1 Why governance exists

A claim like "this region fails" or "this policy is better" is only valid if it was not tested on the data that
suggested it. CG2–CG6 already tracked **evidence use**: which populations were used to fit, select, discover or
confirm. In a continuously running system the danger multiplies: monitoring, references, investigations and the
console all read outcomes. If any of them silently read the data a later confirmation needs, that confirmation is
no longer independent.

### 8.2 Governance before access (R2.3)

The contract: **no protected evidence without a prior committed reservation**. Protected means outcome values or
outcome-derived fields, development-role rows, sealed-reserve rows, or protected export bytes.

`numek_platform/governance/ledger.py`:

1. Stage an immutable **membership object** (event, unit and target hashes) computed from non-outcome fields only:
   keys, clocks, maturity and the *existence* of an outcome at K. It never reads outcome values.
2. One transaction (lock order: job, exposure lock, catalog, objects, governance rows): check the fence, apply the
   purpose's **reserve mode**, run the ported ConfidenceGuard rules (overlap refusal, confirmation reuse, continuity
   gaps, scheduled looks, study α budgets), insert the `evidence_uses` row, activate the membership object, and
   update the exposure and entity registries.
3. Only then may the governed reader (`governance/reader.py`) return protected facts, and only those whose event or
   target is in the membership, for a reservation bound to a live attempt (current fence) and made for a K ≥ the
   read pin's K. Withheld rows are counted for disclosure; `strict=True` refuses instead of filtering.
4. The reservation becomes `consumed` atomically with the result's publication. **Failure, cancellation, a crash or
   fence loss leave it `reserved` forever**: it still counts as exposure, and freshness is never restored.

Purposes include `monitoring_outcome` (close windows), `detector` (maturity windows), `reference`, development roles
(`fit_F`, `select_S`, `calibrate_C`, `discover_D`, `select_S4`, `policy_S`, `aux_F|aux_S`), `confirmation` /
`assessment`, `outcome_disclosure` (workbench and CG3 analyses), `covariate_inspection` and `export`.
`selection_access` authorizes a read without recording outcome exposure where v2 did so, the governed exposure being
recorded separately by the caller's own evidence use, as in v2.

Every path uses this reader: monitoring windows, references, CG2–CG6 fitting and discovery, investigations,
workbench analyses, exports. The only other access modes are `plain` (never protected facts, never reserve rows) and
`maintenance` (compaction, identity-only reserve claims, migration).

### 8.3 The sealed confirmation reserve (G.8, R2)

`numek_platform/governance/reserve.py`. Founder decisions: 10% of entities, namespace-level, covariate policy
`exclude` by default.

- **Assignment at first sight.** When an entity is first published in a namespace with a reserve,
  HMAC-SHA256(secret, namespace ‖ 0x00 ‖ entity) read as a 64-bit fraction is compared with the reserve fraction in
  effect at that K. The result (`reserve` / `non_reserve`) is stored permanently in `entity_registry`. Entities seen
  before the reserve existed are `pre_reserve` and never reserved (this includes every migrated legacy entity).
- **Stability.** Rotation and fraction changes apply to *new* entities only. Existing assignments change only through
  two explicit, ledgered operations: `reallocate_into_reserve` (only unexposed, undeveloped, and under `exclude`
  uninspected entities) and `release` (released entities keep their exposure history). Changing a monitoring
  definition, version or deployment cannot touch any of this: **independence is never regained by reconfiguration**.
- **Purpose rules.** Monitoring and analysis purposes **withhold** reserve units (counted); development roles
  **refuse** (`reserve_access_refused`); confirmation and assessment **consume** only with the `reserve:consume`
  permission, and consumed entities become `spent_by` that study at entity level; covariate purposes follow the
  covariate policy. Under the default `exclude`, reserve entities are invisible to every automated read, including
  outcome-free monitoring (about 90% of units are monitored; the power planner accounts for it).

### 8.4 Reserve-backed CG4/CG5 assessments

The required order is **freeze → identify → reserve and consume → inspect and assess**:

1. the study freezes its confirmation family (CG4/CG5 rules, unchanged);
2. `reserve_identities` returns the fresh reserve entities eligible for it from **identity fields only** (hashes,
   keys, ticks, never covariates or outcomes);
3. a `reserve_claim` reservation consumes them in one transaction before anything inspects them;
4. the assessment's later reads inherit **scoped study authority**: only for `selection_access` reads, only for units
   in the authority's own membership that were spent by the *same* study family, and never beyond its snapshot
   (unless the family has predeclared scheduled looks).

Retries reuse the same family; cancellation leaves the units spent; scheduled looks are allowed only if predeclared.
Previously exposed or consumed entities never regain freshness.

### 8.5 What governance cannot do (declared trust limits)

A database superuser or OS administrator can bypass the reader; NUMEK cannot know about undeclared external use of
data. Both are declared assumptions, as in CG2–CG6. Exposure history is never deleted, even when facts are purged.

---

## 9. Proactive reliability intelligence

### 9.1 What it is, and what it is not

Conventional monitoring stops at "a threshold was crossed". CG7's intelligence layer goes further, but every step is
a **deterministic rule over recorded evidence**. It does not learn, infer causes, or generate text. Its value is that
it organizes evidence the way a careful reliability engineer would, keeps every claim at its true standing, says what
is missing, and selects the CG2–CG6 analysis that would discriminate between explanations, within a budget.

```mermaid
flowchart LR
  Sig[Signals & conditions] --> Assoc[Association<br/>typed links]
  Assoc --> Inc[Incident<br/>anchor grouping]
  Inc --> Obs[Observations<br/>True / False / None + standing]
  Obs --> Hyp[Hypothesis states<br/>supported / contradicted / contested / unresolved / ...]
  Hyp --> Mat[Differential matrix]
  Hyp --> Req[Information requirements<br/>ETA or action]
  Req --> Trig[Deferred triggers]
  Hyp --> Plan[Planner<br/>value / cost, budgets, tiers, reuse]
  Trig --> Plan
  Plan --> Runs[CG2–CG6 investigations]
  Runs --> Obs
  Inc --> Pat[Recurring patterns<br/>Jaccard ≥ 0.6]
```

### 9.2 Evidence association

`intelligence/association.py` types the link between two conditions:

| Strength | Meaning | Can it group? |
|---|---|---|
| `exact` | both follow the same recorded deployment event | yes |
| `structural` | they depend on a shared frozen input: CG4 gate features, CG5 policy predicate inputs, CG6 predictor inputs, fields of missing-field detectors, drift rules and cohort rules | yes |
| `population_overlap` | Jaccard similarity of their evaluated window populations (event hashes) ≥ 0.5 | yes |
| `temporal` | overlapping time only | never; a suggestion |

Every link records the inputs it shares. A structural dependency is not a common cause; it says only that two
conditions read the same input.

### 9.3 Region-anchored emerging risk

Frozen CG4 regions (`intelligence/regions.py`) are applied as **structured** gates (data-only predicates over declared
features) with CG4's own `apply`: member, nonmember or unavailable. Because membership uses covariates only,
restricting a detector to a region is predictable inclusion. Regions enable `region_membership` exposure detectors
(outcome-free: is more traffic flowing into a known failure region?), `params.region` restrictions on any statistic
(matured error *inside* the region), and region shares in every window packet. Each region carries its source standing
(`H-confirmed`, `S-selected`, `exploratory`), and the priority table refuses to let S-selected or exploratory regions
alone produce P1. Diagnostic (CatBoost) and geometric gates need retained models and are refused in monitoring
(`region_kind_unsupported_in_monitoring`).

### 9.4 Observations

`intelligence/observations.py` computes 15 machine-checkable observations over an incident's span:
`O-error-alarm`, `O-integrity`, `O-drift-feature`, `O-composition-shift`, `O-within-group-change`,
`O-domain-shift`, `O-calibration`, `O-uncertainty`, `O-label-availability-shift`, `O-deploy-event`,
`O-identity-change`, `O-policy-change`, `O-region-exposure`, `O-multiple-deployments`, `O-monitoring-health`.

Each is `True`, `False` or `None` (not evaluable), carries a standing (D, F, P, E or H) and the evidence it used, and
when `None`, a reason plus an ETA or action that would make it evaluable. Observations read conditions, window packets,
estimates and accountability records, identity standings, deployment events, and **completed investigation results**,
which override monitoring-only observations while keeping the investigation's id and standing. They never read new
outcome values. Thresholds (for example projection deltas of 0.005/0.002, AUC 0.6/0.55) are documented constants,
not qualified decision rules.

### 9.5 Hypotheses and competing explanations

The catalog (`intelligence/hypotheses.py`) is data. Ten entries:

| Id | Explanation |
|---|---|
| H-COMP | population composition shifted toward riskier groups |
| H-WITHIN | risk degraded within groups |
| H-INTEG | input data integrity or pipeline change |
| H-DEPLOY | the deployed model or its configuration changed |
| H-CALIB | calibration drifted |
| H-UNC | uncertainty outputs lost coverage |
| H-POLICY | the decision policy or thresholds changed |
| H-LABEL | the labelling process changed |
| H-MULTI | a shared upstream cause affects several deployments |
| H-MON | a monitoring artifact, not a model problem |

Each entry declares which observation values *support* it, which *contradict* it, what it *requires*, and its
discriminating investigation templates. States are recomputed at every knowledge revision:

| State | When |
|---|---|
| `unresolved` | a required observation is not evaluable → information requirement + deferred trigger |
| `supported` | at least one prediction holds and none is contradicted |
| `contradicted` | a contradiction holds and nothing supports it |
| `contested` | both; both shown, a tie-break investigation suggested |
| `proposed` | everything evaluable, nothing decided |
| `untestable` | a requirement can never be evaluated by monitoring (for example H-UNC, since coverage statistics are not monitored) |

The **differential matrix** crosses hypotheses with observations (✓ consistent, ✗ inconsistent, ? not evaluable,
blank not predicted), each cell showing the observation's standing. It is the reasoning surface the console shows. A
supported hypothesis is association, never an established cause.

**Worked example (teaching).** An F error alarm opens an incident. O-composition-shift is `None` (needs a CG3 mix
decomposition), O-deploy-event `False`, O-integrity `False`, O-label-availability-shift `False`. Then H-DEPLOY and
H-INTEG are contradicted, H-LABEL contradicted, H-COMP and H-WITHIN unresolved with a requirement "run
cg3_mix_decomposition". The planner selects it. Its result (mix 0.8 of the aggregate change) sets O-composition-shift
`True` (P) and O-within-group-change `False`, so H-COMP becomes supported and H-WITHIN contradicted. The console shows
"supported (association, P)", not "the cause is composition".

### 9.6 Information requirements and deferred triggers

When a hypothesis needs an observation that is not evaluable yet, the system records a **requirement** with an ETA
(for example "outcomes for window 41 mature on 2026-12-03") or an action ("declare cohorts"). When the ETA passes and
the evidence becomes evaluable, a **deferred trigger** queues the discriminating template. This is how the system
"waits for evidence" without polling a person.

### 9.7 The investigation planner

`intelligence/planner.py`. Candidates are the templates of non-terminal hypotheses. For each:

- **Eligibility**: the template's own data check (with a reason), the tier rule, budgets, and deduplication by
  logical fingerprint (templates running the same analysis share one fingerprint since the review).
- **Value**: v = Σ_h movable(h)·weight(h), weight 2 if the hypothesis's support includes F or D evidence, else 1.
- **Selection**: greedy by v / cost (compute minutes), ties by incident priority, cost class, template order.
- **Budgets** (`auto` tier): 30 compute-minutes per deployment per day, 5 runs per incident, 24 h cooldown per
  template and incident.
- **Tiers**: `auto` runs now; `confirm` waits for an approver; `restricted` needs an approver with `reserve:consume`.
- **Reuse (R2.7)**: a prior run with the same logical fingerprint is reused only if the only change since its K is
  *additional units* (no new revisions, outcome revisions or tombstones in the span); under 20% new support it is
  reused and marked stale by that fraction, otherwise rerun.
- It returns its reasoning for **every** candidate, including the ineligible and duplicate ones.

Templates actually executed (`intelligence/templates.py`): `contract_diff`, `label_availability_audit`,
`monitoring_health_review` (operational checks); `cg3_mix_decomposition` / `cg3_cohort_contrast` (a real CG3
longitudinal analysis through `ws.analyze`); `domain_classifier`; `label_acquisition_guidance`; `cg6_shadow_replay`
(`confirm` tier; the sampled output-consistency audit against the registered CG6 predictor). Templates that refuse
with an explicit reason: `cg5_policy_replay` (needs an operator-authored replay specification),
`cg2_recalibration_study` (restricted reserve study), `cg2_uncertainty_study` (coverage not monitored). Investigations
run as worker jobs in the investigation lane under their own reservations (the domain classifier under
`covariate_inspection`, which cannot read outcomes).

### 9.8 Recurring patterns and previous mitigations

`intelligence/patterns.py`: an incident's signature is a token set (deployment, member condition keys, structural
inputs, supported hypotheses, deployment-event kinds). Past incidents with Jaccard ≥ 0.6 are shown with their
resolution, their R1/R2/R3 verification evidence and their proposals. Similarity is deterministic; there is no
learned similarity.

### 9.9 What makes this more than monitoring, precisely

It is: typed evidence links with recorded rationale; hypotheses with machine-checkable predictions and
contradictions; explicit "what we don't know yet and when we will"; a budgeted, explainable choice of real CG2–CG6
analyses whose results feed back into the matrix; region-anchored surveillance of known failure modes; and memory of
past incidents and what fixed them. It is not: causal inference, root-cause certainty, or autonomous action.

---

## 10. Incidents, interventions and recovery

### 10.1 From signal to incident

```mermaid
stateDiagram-v2
  [*] --> emerging
  emerging --> active: k=2 of n=3 windows, an F alarm, or a high/critical D
  emerging --> lapsed: no repeat within n windows
  active --> quiescent: no signals for 2 windows
  quiescent --> active: recurs
  quiescent --> recovered: R1 (operational) or a formal R2/R3 claim
  active --> suppressed: operator, reason, expiry
  suppressed --> active: expiry
```

`incidents/conditions.py`: signals fold into **conditions** keyed by source; every transition is an append-only event
in the same transaction as the state change. Transitions chain within one tick (review fix), so a recovery claim that
arrived while the condition was active is applied in the same pass that makes it quiet. **An absent alarm is never
recovery**: a detector condition that goes quiet stays quiescent until a formal SM2 claim; health and rule conditions
recover by R1 after a further hold period.

**Priority** (`incidents/priority.py`, table `cg7_priority_v2`): the first matching row wins, and the incident
records the table version, rule and "why". Formal on tier 1 → P1; formal → P2 (P2 also when the region is S-selected
or exploratory, or holds under 1% of traffic); critical D on tier 1 → P1; high D → P2; P or medium D → P3; else P4.
Invariants: E evidence alone never produces P1/P2; S-selected or exploratory regions alone never produce P1. Operator
overrides are events and are notified.

**Grouping** (`incidents/incidents.py`): a P1/P2 condition joins an open incident only if it has a **direct** link
(exact, structural or population overlap ≥ 0.5) to that incident's **anchor**, same deployment, overlapping time.
Links to other members never count, so grouping is **never transitive** (A–B and B–C do not put C with A). Otherwise it
opens its own incident with a `related_incident` suggestion. Every grouping decision is an event with rule, link and
rationale. Operators can split (never the anchor) and merge (same deployment, both open), audited and reversible.

**Detection dossier**: an immutable packet of the knowledge state at K_open (signals, window evaluations with
digests and evidence uses, detector plans and states, the reference, health, identity standings, deployment events).
**Knowledge revisions** are appended, never rewritten, so the console toggles "as known at detection" / "now".

**Incident lifecycle**: `open → acknowledged → investigating → response_proposed → response_executing → verifying →
resolved`, then `reopened` (within 30 days a recurrence reopens). Operator edits use optimistic revisions. Resolutions:
`operational_recovery_observed` (needs R1 on a member condition), `threshold_recovery_established` (R2),
`reference_noninferiority_established` (R3), and operator outcomes `accepted_risk` (never recovery),
`operator_false_positive`, `monitoring_artifact`, `closed_without_recovery_evidence`.

**Notifications** (`incidents/notify.py`): an outbox row is written in the same transaction as the incident event, only
for state or priority changes. Delivery is at least once with an idempotency key; payloads carry ids, priority, state
and a link, never evidence. Webhooks are signed `Numek-Signature: sha256=HMAC(secret, timestamp.body)`; SMTP uses TLS.
All egress goes through the allowlist. Retries back off 30 s, doubling, capped at 1 h; after the maximum attempts the row
is a dead letter and a D health condition. Rules set minimum priority, digests and quiet windows (P1 is never held).

### 10.2 Interventions: proposal, approval, handoff

`interventions/proposals.py`. A proposal states the change the **customer** would make (data only), the identity the
deployment should show afterwards, its evidence (each item with a validated basis: `hypothetical_replay`,
`independent_assessment` — accepted only if its read consumed a confirmation-class reservation — or `descriptive`),
expected effects, machine-checked prerequisites (registered identity, expected identity, predictor registered, signing
key, verification feasible, evidence independent), risks, the required approver role and a verification plan.

Lifecycle: `draft → submitted → approved | rejected → handed_off → executing → verifying → verified | not_verified`,
`withdrawn` before execution. **Approval has no side effect**: it needs `intervention:approve`, a principal different
from the author (separation of duties), and records a row, an event and an audit entry, nothing else. There is
deliberately **no permission that executes a production change** (`numek_platform/identity`).

The **handoff** (`interventions/execution.py`) is an immutable packet the customer acts on: the change, expected
identity, verification plan, approvals, evidence references, and a statement template the customer may sign.

### 10.3 Execution evidence (each standing separate; none implies another)

| Standing | Kind | Established when |
|---|---|---|
| `execution_declared` | declaration | an operator or the customer records the change was executed, and when |
| `identity_consistent_with_handoff` | production | identities declared by batches received after execution equal the expected identity |
| `behavior_change_observed` | production, descriptive | outcome-free measures moved toward the declared expectation |
| `sampled_behavior_consistent` | production | post-change logged outputs replay through the expected predictor, with a CP bound |
| `execution_attested` | signature | an Ed25519 signature verifies against the customer's registered key |

Production evidence is never merged with hypothetical replay.

### 10.4 Recovery verification

`interventions/verification.py`: each R2/R3 claim starts an SM2 test at the first window that begins at or after the
declared execution time and has not been evaluated, so the start is fixed before its units are seen. The test is bound
to the member condition with the same statistic; its **formal** claim recovers that condition, which is what an
outcome-supported resolution requires. A descriptive test (outside admission) never establishes a claim. All claims
established → `verified`; a horizon passed without a claim → `not_verified` and the incident returns to
`investigating`. `resolve` uses the strongest established claim (R3 > R2 > R1). R4 (causal effect) is never claimed;
the proposal has a `causal_evidence` slot for future randomized or staggered rollout evidence.

**What NUMEK can establish here**: that a declared change was followed by declared/observed identities, descriptive
behaviour change, and (R2/R3) that average conditional risk since the start is below θ with error ≤ α. **What it
cannot**: that the change *caused* the recovery, or that the customer executed it (only that they declared or signed
that they did).

---

## 11. Security, durability and deployment

### 11.1 Trust model

Customer-managed deployment: the operator runs the installation; database superusers and OS administrators are
trusted; NUMEK protects against unauthorized API users, other organisations' principals, stale workers, tampered
bytes, and outbound abuse. Not claimed: hard multi-tenancy, HA, compliance, isolation from superusers.

### 11.2 Authentication and authorization

- **Passwords**: argon2id, constant-ish timing for unknown names. **Sign-in throttling** (review fix, migration 0015):
  10 failures per name in 15 minutes → 429 with `Retry-After`.
- **Sessions**: server-side in PostgreSQL; cookie `numek_session` HttpOnly, SameSite=Strict, Secure under TLS; new id and
  secret at every login (no fixation); idle (30 min) and absolute lifetimes; revocation; **CSRF** token on every
  mutation, compared as a hash.
- **Tokens**: `nmk_<id>_<secret>`, stored as SHA-256 only, shown once, expiry and revocation; they **narrow** a
  principal's roles, never widen them; ingest scopes only for service principals; ingest and approval separated.
- **Roles**: viewer, operator, analyst, approver, admin, bound at org, system or deployment scope. Permissions:
  `read`, `operate`, `analyze`, `intervention:approve`, `reserve:consume`, `admin`.
- **Every route declares** a permission and resource scope (`api.ROUTES`, also the OpenAPI document). Incidents,
  proposals and runs resolve to their deployment for authorization; org-level checks never inherit deployment
  bindings; list endpoints check read on every deployment they return. An authorization-matrix test covers every
  route × role.
- **Organisation boundary**: `org_id` on every row, composite foreign keys, principals of another org refused.

### 11.3 Protecting evidence and secrets

- Raw batch bodies: AES-256-GCM with per-day data keys, random object ids (names reveal nothing), 7-day retention,
  never logged; quarantine rows encrypted and minimized; a log-scanner test checks raw values never reach logs.
- Secrets: owner-only file store (0600 files, 0700 dirs); loosened, hard-linked and symlinked files refused; never in
  the database, never returned by the API.
- Crypto-shredding: destroying a day key is `destroyed_live`; deletion is complete only after every backup keyring
  holding it expires, which the platform does not track, so it never reports "deleted".
- **Audit**: a hash chain in PostgreSQL appended in the same transaction as the audited change; anchors exported to an
  operator sink; `audit verify` detects tampering. Tamper-evident against anyone who cannot rewrite both the database
  and the anchors; not tamper-proof against a superuser before the next anchor.
- **Egress** (`numek_platform/egress.py`): allowlist of scheme/host/port (optional CIDR); resolve once and check every
  address (loopback, link-local/metadata, private, shared, multicast, reserved refused unless the entry's CIDR covers
  them); connect to the *checked* address (defeats DNS rebinding) with TLS verification and SNI; never follow
  redirects; bounded timeouts and size. This is the SSRF protection.
- **Reports**: `shareable` audience removes actor names, internal ids and evidence-use references; neither audience
  contains unit-level evidence.
- **Network**: serving beyond loopback requires TLS (in gunicorn) or a declared trusted proxy whose forwarded headers
  are honoured only from listed IPs; `/metrics` is open to loopback only, otherwise needs a principal with read.

### 11.4 Durability

- Acknowledged batches are durable before 202 (fsync of bytes and directories, then commit).
- Facts and results commit atomically with their objects, K and evidence uses.
- **Backup** (`numek_platform/backup.py`, `confidenceguard ops backup create`): a recoverable cut at one PostgreSQL
  snapshot S (`pg_dump --snapshot`), every object active at S (raw batches not yet processed always included), the
  installation configuration with its digest, and a passphrase-wrapped (scrypt + AES-GCM) keyring holding every data
  key an included object needs (refusing if one is missing), every other live data key, and every operational secret:
  reserve secrets, channel secrets, unit-order and audit-sampling secrets (review fix). A `gc_holds` row keeps objects
  on disk during the copy. **Recovery point**: S; batches acknowledged after S are not covered, and producers may
  resend (unknown batch ids are accepted as new).
- **Restore** (offline): new installation identity; running jobs requeued with fence + 1; pending objects reclaimed;
  read pins cleared; evidence continuity `restore_unreconciled`; it refuses a backup missing any evidence object other
  than the processed raw batches the cut leaves out (review fix).
- PITR (base backup + WAL) is documented as an advanced procedure, **not qualified**.

### 11.5 Deployment profiles

| Profile | What it is | Status |
|---|---|---|
| P-LOCAL | A managed local PostgreSQL cluster (Unix socket only, 0700, sized from the host), local object store, loopback API. `confidenceguard ops init` | Used for every test and measurement on the development Mac |
| P-SERVER | Linux x86_64: OCI image (digest-pinned base, hash-locked dependencies, non-root uid 10001), compose example (postgres 17, read-only containers, `cap_drop: ALL`), systemd units (hardened) | **Intended, not qualified**. OCI and compose smoke-tested under emulation; systemd units unverified |

Processes: `ops serve` (API + console under gunicorn `gthread`, app not preloaded, workers recycled), `ops controller`,
`ops worker`. The object store is a local filesystem, so all processes must share one host or volume until the S3
store exists. The installed wheel (`[operations]` extra) was tested in a fresh environment outside the source tree.

---

## 12. End-to-end workflows

### 12.1 Workflow A: onboarding a deployment and confirming monitoring

1. `ops init` creates the installation (database, object store, secrets, migrations to schema 15).
2. `ops system register credit-default --namespace credit` creates the system's evidence catalog (one K sequence;
   exposure tracking on from the first publication). An admin may create the namespace's sealed reserve (10%,
   `exclude`); from then on every new entity is assigned at first sight.
3. `ops deployment register … --tier 1` with a registered identity; `ops source register … --contract contract.json`;
   `ops token issue … --scope ingest:source:scorecard-events` for a service principal.
4. The producer starts the SDK; history arrives (section 6.2).
5. `ops definition inspect` builds the reference: a `reference` reservation is committed, the reference period is
   selected at K with CG3 `select_history`, reserve units withheld, and the packet (statistics, CP/Hoeffding bounds,
   inclusion rates, per-day unit rate, cohort composition, entity digests, frozen relation) is published with its
   evidence use consumed. The inspection lists each detector's m₀, α, planner delay, power and standing.
6. The operator reads it in the console ("Inspect, then confirm") and confirms with the inspection digest. Detectors
   are created with empty state.

### 12.2 Workflow B: a degradation is detected and investigated

```mermaid
sequenceDiagram
  participant Ctl as Controller
  participant W as Worker (essential)
  participant DB as PostgreSQL
  participant Eng as Conditions/incidents engine
  participant Int as Intelligence
  participant N as Notifier
  Ctl->>DB: enqueue monitoring cycle (leader epoch)
  W->>DB: maturity window 41: reserve (purpose detector), commit
  W->>DB: select by route at K; CG1/CG3 measures; unit stream
  W->>W: SM1 update → D_t ≥ 1/α → alarm (F), comparability + overlap attached
  W->>DB: ONE txn: packet, evaluation, segment, state v→v+1 (cursor 40→41), signals, consume reservation
  Eng->>DB: signal → condition active (F) → priority P1 (formal_tier1) → incident opens, dossier at K_open
  Eng->>DB: outbox row in same txn
  N->>N: signed webhook via allowlisted egress
  Int->>DB: observations → hypotheses → matrix → requirements
  Int->>DB: planner selects cg3_mix_decomposition (auto) → investigation job
  W->>DB: CG3 analysis under its own reservation → result settles O-composition-shift
  Int->>DB: knowledge revision appended; H-COMP supported (P), H-WITHIN contradicted
```

Behind the scenes at each transition: the reservation is committed before any outcome is read; the window phase is
atomic, so a crash anywhere replays the whole phase without double-applying the detector; the dossier freezes what was
known at detection; the planner's reasoning for every candidate is stored; the investigation's result becomes evidence
with its own K and evidence use. The engineer sees an incident with "formal alarm (F)", the differential matrix, and a
completed CG3 decomposition, each item labelled with its standing.

### 12.3 Workflow C: response, handoff and recovery

1. An analyst creates a proposal (`policy_guard` or `recalibration`, for example) with evidence (the CG3 investigation as
   `descriptive`, a saved CG5 replay as `hypothetical_replay`, a reserve-backed CG4 assessment as
   `independent_assessment`, validated against the ledger), and a plan: R2 θ = 0.07 on `error`, R1 on health.
2. Submit re-checks prerequisites, including `verification_feasible` (since the review, an R2/R3 claim that could only
   be descriptive fails here). The incident moves to `response_proposed`.
3. An approver (not the author) approves: a row, an event and an audit entry; nothing else happens.
4. The handoff packet is produced; the customer changes their system and declares execution (`execution_declared`),
   optionally signs the statement (`execution_attested`).
5. Verification starts SM2 at the first unevaluated window after the execution time. New batches declare the new model
   version → `identity_consistent_with_handoff`. Outcome-free measures move → `behavior_change_observed` (descriptive).
6. As windows mature, SM2 updates. When the upper confidence sequence drops below θ with ≥ 30 units, a formal claim
   recovers the bound condition (applied in the same tick even if the condition had just gone quiet). SM1 keeps running.
7. All claims established → proposal `verified`; `resolve` closes the incident as `threshold_recovery_established`,
   pins its evidence for 90 days, and the report states: "Post-start risk on matured observed labels is below 0.07
   (error ≤ 0.05) … average conditional risk since the verification start, not current risk. R4 (causal) not claimed."

### 12.4 Workflow D: a confirmation study on the sealed reserve (CG4 integration)

1. A CG4 discovery runs on development windows (`discover_D`, `select_S4`); reserve entities are **refused** to it.
2. The analyst freezes the region family.
3. `reserve_identities` lists fresh reserve entities in the target period from identity fields only; a `reserve_claim`
   consumes them (needs `reserve:consume`), marking them `spent_by` this family, before anything inspects them.
4. The CG4 confirmation reads under inherited study authority: only its own spent units, only `selection_access`.
5. The saved assessment becomes an `independent_assessment` evidence item for proposals. If the job crashed after step
   3, the units remain spent: freshness is never regained.

### 12.5 Workflow E: a late correction and a database restart

A producer resends a corrected outcome for an already-matured window. Ingestion publishes it as a new revision at a new
K. The cursor scan links it to window 38, which gets evaluation revision 2 (a new measurement version); the detector
state is untouched and the unit counts as late-excluded; the late-exclusion rate feeds comparability. If PostgreSQL
restarts mid-cycle, the worker host and controller loops treat it as transient; the attempt that lost its connection is
retried under a new fence; `readyz` reports 503 and then 200; receive answers 503 with `Retry-After` meanwhile.

---

## 13. Product experience

**Interfaces.** The REST API `/api/ops/v1` (66 routes, OpenAPI at `/openapi.json`); the `confidenceguard ops` CLI; the
standard-library `OpsClient`; the `numek_monitor` SDK; the console at `/ops/` (a React app served by the API, strict
CSP, no external hosts); incident reports as HTML, PDF and JSON for `local` or `shareable` audiences. The console calls
only the real API; it duplicates no analytics.

**Console pages** (`frontend/src/ops/`): sign-in; **Setup** (registration and the "Inspect, then confirm" flow with
versions); **Fleet** (deployments); **Deployment** ("What is monitored, and how well": coverage map; "Standing, power and
lag" per detector; "Selected units per closed window"; "Outcomes still to arrive"; estimators and the accountability
ledger; definitions); **Sources** ("What arrived, and what happened to it": the funnel, quarantine, watermarks);
**Incidents** list; the **Incident workspace** (evidence ladder by standing, "As known at detection" toggle,
differential matrix, requirements, investigations, response proposals, recovery claims, timeline); cross-incident
investigation and response lists; **Admin** (principals, tokens, channels and rules, egress allowlist, retention and
pins, audit chain).

**How a practitioner uses it.** An ML engineer registers a deployment and points their service's logging at the SDK.
They inspect a definition and see, before committing, whether each detector can actually detect the shift they care
about in a useful time ("insufficient_power" means: this will not protect you; it is shown and excluded from
coverage). When paged, they open the incident and read the evidence ladder top-down: D and F items are the facts; P, E,
A and H items are context. The matrix tells them which explanations are still alive and what evidence is pending. They
approve or schedule investigations; they write a proposal whose evidence is validated; after their own team ships the
change, NUMEK tells them whether recovery is *established*, *not established* or only *indicated*.

**Consistency of wording.** Fixed sentences for alarms and claims, "what this does not establish" lists, standings on
every item, "absence of conditions is not evidence of health" on every health view, and no overall reliability score
or production approval anywhere.

**Errors and empty states.** Every error carries a stable code (`forbidden`, `reservation_required`,
`reserve_access_refused`, `stale_revision`, `login_throttled`, `storage_full`…); unavailable evidence is shown as such
(`summary_only`, withheld counts, "not measured"); cancellation of investigations leaves exposure recorded.

---

## 14. Performance, scalability and engineering decisions

### 14.1 Concepts

- **Incrementality.** A daily window has the same volume whether history is 30 or 90 days. If its evaluation cost
  grows with history, something scans history. The R2.8 gate: cost at the longest admitted history ÷ shortest ≤ 1.3.
- **Index probe vs scan.** Looking up 10,000 keys by index is ~10,000 small reads; a hash join over the whole index is
  proportional to all facts ever stored. PostgreSQL's planner chooses based on estimates and can choose badly.
- **Partition pruning.** If rows are partitioned by the column you filter on, the database reads only the matching
  partition; filtering on another column visits all of them.
- **Admission by preflight.** Measure bytes per fact on a short calibration, project the workload, admit only if it
  fits with a 20% reserve. A workload that does not fit keeps its identity and is reported `not_admitted_on_host`;
  a smaller workload gets its own name. Workloads are never quietly shrunk.

### 14.2 What the workload runs found (S10) and what changed

Each of these was invisible at CI scale:

1. a late-revision check that rescanned all history every cycle → cursor table (0013);
2. the revision catch-up query that never finished (an OR of IN lists; then a hash join; then a quadratic plan on the
   routed layout) → LATERAL index probes with `OFFSET 0`;
3. quadratic duplicate and locator scans in capture (a 10k-row batch went from 74.7 s to 9.8 s);
4. whole-index merge and hash joins in prefetch and publication → `db.point_lookups`, which plans a block as index probes;
5. double population resolution in governed reads → a count query;
6. a full fact count per window to read K → read the head row;
7. P-LOCAL running PostgreSQL defaults (128 MB `shared_buffers`, checkpoints every 13 s) → host-sized tuning;
8. **window reads scanning every partition** (the first gate failure, 1.47) → the routed layout (0014, founder approved);
9. a full disk surfacing as a raw OS error → `storage_full` (507);
10. worker and controller loops dying on a database restart → transient handling;
11. ingestion database errors returning 500 → 503 with `Retry-After`.

### 14.3 Measurements (development Mac, labelled as such)

Final, after the review corrections, one complete routed **W-DEV-S1** run (`validation/cg7/results/review_corrections/`):
1 deployment, 10,000 predictions/day, 30 features, 30- and 90-day histories, 4 workers, 1-day reference.

| Measure | Result | Objective | Class |
|---|---|---|---|
| Incrementality, close (median of last 7 windows) | 7.43 ÷ 6.60 s = **1.126** | ≤ 1.3 | mandatory gate: **passes** |
| Incrementality, maturity | 6.73 ÷ 5.95 s = **1.131** | ≤ 1.3 | mandatory gate: **passes** |
| Durable ack p95 (10k rows) | 0.18 s | < 2 s | objective: met |
| Live publish lag | 18–19 s | p95 < 5 min | objective: met |
| Daily window p50 / p95 | close 7.3 / 9.7 s; maturity 6.7 / 8.2 s | < 2 min at W-REF size | not measured at that size |
| Restart to ready | 0.91 s | < 60 s | objective: met |
| Database bytes per indexed fact | ~1,420 | ≤ 150 | objective: **not met** (~10×) |
| Parquet vs JSONL | 20.5% (re-encoding) | ≤ 40% | met by the codec; ingestion still writes JSONL |
| Essential-lane latency under backfill + CG6 job | not measured | ≤ 2× idle | objective: unmeasured |

### 14.4 Qualification status of workloads and hardware

| Profile | Status |
|---|---|
| W-DEV-S1 (separately named, deviations listed) | admitted and measured on the development Mac |
| W-DEV (200k/day, 90 days) | `not_admitted_on_host` (needs ~389 GiB) **and** software-limited by the ~20k-units-per-phase result budget |
| W-REF (2M/day, 20 deployments) | `not_admitted_on_host` (~3.9 TiB) and software-limited |
| Tier C stress | not run (dedicated hardware) |
| P-SERVER Linux x86_64 | intended, not qualified |
| NVIDIA / CUDA | not part of CG7 qualification (CG6 status unchanged) |

### 14.5 What the numbers establish

On this host and workload, window cost is essentially independent of history (the remaining ~0.9 s growth is mostly
the exposure-registry upsert), ingestion acknowledgment is fast, and restart is quick. They do **not** establish W-REF
capacity, server behaviour, or storage efficiency: storage is ~10× the objective, mostly `fact_index` and
`fact_occurrences` rows and indexes, and that is a founder decision.

---

## 15. Independent review findings and corrections

The review (2026-11-27) returned CORRECTIONS REQUIRED. Full record: `docs/CG7_REVIEW_CORRECTIONS.md`.

| ID | What was wrong | Why it mattered | Correction | Behaviour now |
|---|---|---|---|---|
| B1 | SM2 recovery tests were always formal, skipping the SM1 admission rules | A formal recovery resolution could close an incident where the contract allows only descriptive standing | `recovery_admission` shared with SM1; descriptive claims emit `descriptive_recovery_indication` (P); conditions, verification and feasibility ignore them for recovery | Formal R2/R3 only with equal_followup, independent units, and (R3) a registered reference design |
| R2.4 | Comparability used label availability only; reference/stream overlap not measured (yet documented as measured) | Alarms could look comparable to the reference when invalid or late rates had shifted | Invalid-outcome and late-exclusion rates compared; reference entity digests stored; overlap measured and shown | Every alarm and claim carries comparability rates and measured overlap |
| B2 | Backups carried only object data keys | After restore, ingestion into a reserved namespace failed (`secret_missing`), webhooks could not sign, order secret silently regenerated | Keyring wraps all live data keys and operational secrets; config included; `ops backup create`; restore refuses incomplete backups | A restored installation needs nothing from the old secrets directory |
| B3 | Incrementality gate measured on the close phase only | The outcome-detector path had no passing growth evidence (last 1.44) | Runner gates both phases; fresh routed run | close 1.126, maturity 1.131 |
| B4 | Closure report said all of plan F.1 was implemented | The acceptance document overstated completeness | Report §1/§5 and CG7 doc list what is not implemented | Policy monitoring, coverage-miss/deferral statistics, CG5/CG2 investigation executors, pre-freeze v2 backup listed |
| P | Gate ran on an uncommitted tree | No source identity for the gated code | Committed `1920a0b3`; suites rerun | Platform 224, CG1–CG6 pass |
| N2 | Route integrity relied on producers | One identity could occupy two partitions | `route_undetermined` | Routed facts must name their opportunity |
| N5 | No sign-in throttling; `/metrics` open | Brute-force bounded only by argon2 cost; metadata exposure | Migration 0015; loopback-or-auth metrics | 429 after 10 failures / 15 min |
| N7 | Restore marked missing objects reclaimed | A damaged backup could silently drop evidence | Refuse unless an excluded processed raw batch | `backup_invalid` |
| N8 | Two templates ran the same CG3 analysis | Duplicate compute | Shared logical fingerprint | Second is a duplicate or reuse |
| N9 | New object directories not fsynced in parents | Durability nit | Parent fsync on creation | — |
| Map | Coverage map always showed regions not configured | Understated coverage, stale note | Regions from real detectors | Policy shown as not implemented |
| L | Found while verifying: a recovery claim recorded while a condition was active waited a second tick after quiescence; outcome depended on random unit order | Nondeterministic resolution timing; an intermittent test failure | Transitions chain within one tick | Deterministic |

Not changed (founder decisions or out of scope): storage per fact, the phase-result budget, Linux/P-SERVER/W-REF/W-DEV
qualification, close windows recording outcome exposure conservatively, D-1.

---

## 16. NUMEK's current state after CG7

NUMEK now has two layers. **The platform** (`numek_platform`) is a general evidence-and-execution foundation:
PostgreSQL as the single authority for identity, order (K), governance, jobs and operations state; an immutable,
hash-verified object store; governance before access; fenced durable jobs with supervised workers and a single-leader
controller; identity, authorization, audit, secrets, egress control and consistent backups. **ConfidenceGuard** sits
on it: CG1–CG6 analytics unchanged, their persistence migrated, and CG7 operations built on top: continuous
ingestion, monitoring with formally admitted sequential methods, operational incidents, evidence-driven intelligence,
human-approved interventions the customer executes, and statistically meaningful recovery verification.

| Capability | Status |
|---|---|
| Platform core, K publication, verified reads, purge, compaction, GC, backup/restore | implemented and tested (M.1, M.3) |
| Catalog v2 → platform migration; v2 writer retired | implemented and validated |
| Governance before access; sealed reserve; reserve-backed CG4/CG5 assessments | implemented and tested |
| Ingestion (HTTP, directory, SDK), contracts, quarantine, watermarks, identity standings, signed statements | implemented |
| Monitoring: windows, references, measures, SM1, SM2, estimators, accountability, health, coverage | implemented; SM1/SM2/planner/domain test qualified (M.2) |
| Regions in monitoring (structured gates) | implemented |
| Conditions, incidents, dossiers, notifications, retention and pins | implemented |
| Intelligence: association, observations, hypotheses, matrix, requirements, planner, patterns | implemented; thresholds are documented constants |
| Interventions: proposals, approvals, handoff, execution standings, R1–R3 verification | implemented; R4 never |
| API, CLI, client, SDK, console, reports | implemented; J1–J5 run in a real browser with recorded partial journeys |
| Security (sessions, CSRF, tokens, RBAC, org scoping, egress, audit, throttling) | implemented; focused ASVS L1-area review, no compliance claim |
| Performance on W-DEV-S1 (development Mac) | measured; incrementality gate passes |
| P-SERVER, W-DEV, W-REF, tier C | intended or not admitted; unqualified |
| Policy monitoring; coverage-miss and deferral statistics; CG5/CG2 investigation executors | not implemented |
| S3 store, OIDC, remote workers, RLS and per-org keys, DB/S3 connectors, intervention executors, Iceberg export | prepared seams only |
| HA, hosted multi-tenancy, streaming, autonomous remediation | deferred / out of scope |

What the product can do today: watch deployed models continuously and honestly, tell an operator what is wrong at its
true standing, what might explain it, what is still unknown, which analysis to run, and, after their team acts,
whether recovery is established. What it cannot do: change production, establish causes, guarantee detection power
it has not planned, or claim capacity and server qualification it has not measured.

---

## Glossary

| Term | Meaning |
|---|---|
| Anytime-valid | An error guarantee that holds however often and whenever you look |
| Catalog / K | One ordered evidence history; K is its publication sequence, equal to commit order |
| Comparability | Whether the included population's rates (labels, invalid outcomes, lateness) match the reference |
| Condition | A persistent state built from signals, with a lifecycle |
| Contract | A source's versioned schema, checks and mapping to CG3 identities |
| CUSUM / Shiryaev–Roberts | Change-detection statistics that restart (CUSUM) or sum over all start points (SR) |
| Detection dossier | Immutable snapshot of the knowledge state when an incident opened |
| Differential matrix | Hypotheses × observations with consistency marks and standings |
| e-process / supermartingale | A nonnegative process whose expected next value under the null is ≤ its current value |
| entity_first | Unit design keeping only the first eligible unit of each entity |
| Evidence use / reservation | A committed record of which population a purpose may read, made before reading |
| Fence | A counter incremented on every job claim; writes from older fences are rejected |
| Governed reader | The only path to outcome-bearing facts, restricted to a reservation's membership |
| Lease | Temporary ownership of a job, renewed periodically |
| Locator | Where a fact's bytes are: object + byte range or row |
| m₀, δ, U_ref | SM1 null level = reference upper bound + practical tolerance |
| Membership object | Immutable list of event/unit/target hashes a reservation covers |
| Predictable inclusion | Including a unit only on information available before its outcome value |
| Read pin | A committed record protecting objects a reader may still need |
| Route | The partition key: opportunity key for predictions/context, own key otherwise |
| Sealed reserve | A fixed fraction of entities kept unread for independent confirmation |
| SM1 / SM2 | The change detector (false alarms ≤ α per unit) and the recovery confidence sequence |
| Standing (D/F/P/E/X/A/H) | The epistemic status of a claim |
| Tombstone | A record that a fact was purged; its identity stays reserved |
| Ville's inequality | P(sup Mₙ ≥ 1/α) ≤ α for a nonnegative supermartingale starting at 1 |
| W1–W4 | The object-write and publication protocol |
| Window revision | A new measurement version after late publications; detectors unchanged |

---

## Anticipated review and architecture questions

1. **Why PostgreSQL and an object store instead of one or the other?** PostgreSQL gives transactions, constraints and
   locks for identity, order, governance and jobs; bulk bytes would bloat it and are immutable anyway. Objects are only
   meaningful through their rows, so there is still one authority.
2. **How can two concurrent publications not get the same K, or commit out of order?** K is assigned under the head-row
   lock, taken last and held until commit, so the first to lock commits first; K order is commit order.
3. **What stops a paused worker from writing stale results?** Its fence. Every claim increments it, and every write
   checks it inside the same transaction; a superseded attempt matches zero rows and aborts. The host also kills it on
   failed renewal.
4. **Is window-pruned selection really equal to full-history selection?** Yes by construction (all revision chains of
   any key with a revision in the window, and a per-key `select_history`), and by a mandatory equivalence test with a
   mutation test proving a naive pruning would fail.
5. **What exactly does an SM1 alarm guarantee?** Expected false alarms ≤ α per included unit, with resets, for any
   stopping-time horizon, conditional on the reference bounds holding (probability ≥ 1 − Σα_ref) and on the declared
   independence. It says risk exceeded m₀ at some point; not average risk, not cause.
6. **Why not a fixed-sample test each day?** Repeated looks inflate false alarms without bound; SM1/SM2 are valid
   under any looking schedule by Ville's inequality.
7. **Why is SM2 a confidence sequence rather than a betting test?** A betting test under the pointwise null only shows
   risk dipped below θ at some point; the normal-mixture CS bounds the running average of conditional means, which is
   a recovery statement.
8. **What happens when assumptions fail?** Q-E4 shows false alarms inflate sharply under unthinned repeated entities
   or common shocks. That is why `entity_first` is the default, common shocks are a declared assumption on every alarm,
   and `event` design without an independence declaration is descriptive.
9. **Can monitoring contaminate a later confirmation?** No for the sealed reserve: monitoring withholds reserve units,
   development purposes refuse them, and confirmation consumes them only with `reserve:consume`, after the family is
   frozen. Outside the reserve, every outcome read is recorded as exposure before it happens.
10. **What if a job crashes after reserving evidence?** The reservation stays `reserved` forever and counts as exposure;
    freshness is never restored.
11. **Can approving a proposal change production?** No. Approval records a row, an event and an audit entry; there is no
    permission or code path that executes a change.
12. **Is the intelligence layer AI?** No. It is deterministic rules over recorded evidence: typed links, a hypothesis
    catalog with machine-checkable predictions, a greedy budgeted planner, Jaccard similarity. Supported hypotheses are
    associations.
13. **What does a restore recover, and what is lost?** Exactly the state at the backup snapshot S, including unprocessed
    acknowledged batches and every secret needed to keep operating; batches acknowledged after S must be resent.
14. **Is NUMEK production-ready on servers?** Not claimed. P-SERVER is intended, not qualified; W-DEV and W-REF are not
    measured; D-1 (shared-installation workspace backups) remains.
15. **Why is storage 10× over target, and does it break anything?** Each fact is an indexed row plus an occurrence row
    with several indexes. It does not affect correctness or the incrementality gate, but it limits scale and is a
    founder decision (narrower rows, fewer indexes, moving occurrences to objects, or accepting it).

---

## Remaining known limitations

**Scientific**
- No causal claims (R4 never); alarms say nothing about average risk or cause.
- Formal guarantees assume predictable inclusion, conditional independence (entity_first), no unmodelled common shocks,
  and a reference independent of the stream; Q-E4 documents inflation when these fail.
- Claims cover included units only: not unlabelled, immature, reserve-held or late-excluded units.
- Comparability compares label availability, invalid-outcome and late rates, not entity-first thinning.
- Estimators are E (assumption-bound); historical accuracy does not establish current validity.
- Policy monitoring, coverage-miss and deferral statistics are not implemented; H-UNC is untestable by monitoring.
- Intelligence thresholds are documented constants, not qualified rules; CG5 replay and CG2 studies do not run
  automatically.
- The domain-classifier test is exploratory, single look.

**Architectural**
- Local filesystem object store: all processes on one host or volume; S3 store, remote workers, OIDC, RLS and per-org
  keys are seams only.
- 32 fixed partitions; repartitioning is an offline rewrite.
- Route integrity relies on producers deriving the opportunity key from identity (the database cannot hash identities).
- No reverse migration after cutover; no verified v2 backup at freeze.
- D-1: workspaces bound to a shared installation have no installation-wide backup.

**Operational**
- Delivery is at least once with idempotency; no exactly-once.
- Recovery point is the backup snapshot; PITR not qualified.
- No scheduled object scrubber (rehash primitive only); no per-token rate limits beyond ingestion backpressure.
- Crypto-shredding completion is not tracked across backups.
- systemd units unverified.

**Performance**
- ~1,420 database bytes per fact against ≤ 150.
- ~20k units per window phase (phase-result budget): W-DEV and W-REF window sizes cannot run.
- Parquet ingestion unused; essential-lane latency under backfill not measured; daily-window target not measured at
  W-REF size.

**Security**
- Customer-managed trust model; database superusers and OS administrators are trusted.
- Audit is tamper-evident, not tamper-proof, between anchors.
- Focused ASVS L1-area review only; no compliance claim; no hard multi-tenancy.

**Hardware and qualification**
- Measured only on the development Mac (P-LOCAL); P-SERVER Linux, W-DEV, W-REF and tier C unqualified.
- No production-readiness claim (D-1).

*End of explainer. The understanding gate and founder acceptance remain open.*
