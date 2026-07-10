# Agent Lifespan Lab — Implementation Plan (revision 2)

Status: PLANNED
Authority: `AGENT_LIFESPAN_LAB_SPEC.md` governs semantics. This plan governs sequencing.

Revision 2 changes from the original plan:

1. M4/M5 are explicitly blocked on TraceLens harnessed rehydration (spec'd, not yet built).
   M6/M7 are synthetic-only and now form a parallel track so a TraceLens delay cannot stall
   the schedule.
2. Pins target interface contracts (Ledger v2, replay-bundle format, checkpoint API), not raw
   TraceLens revisions; explicit re-pin points are scheduled.
3. M3 is split: M3a (truth DAG, operators, probes) and M3b (AgingBench/AgingCard interop).
4. Real-model fixture checks added to M3a's exit gate, not only the M2 smoke test.
5. CLI `validate`/`plan`/`run` and the API skeleton are assigned (M1–M2), not deferred to M9.
6. M0's retry-restoration gate runs against a toy in-memory store; the checkpoint-backed
   version of the same gate re-runs in M1.
7. Forensic backtest (spec §7.5) is named explicitly in M5.
8. Explicitly deferred: adaptive scenario search (§16.5) and standalone OTel ingest (§20.4).
   Deferring adaptive search also defers the §25.3 contamination test — the completion gate
   must not be read as satisfying it.
9. Naming fixed: the product is Agent Lifespan Lab ("lifespan", not "lifetime").

---

## Dependency structure

```text
M0 → M1 → M2 → M3a → M3b ─┐
                           ├→ M8 → M9
        Track A: M4 → M5 ──┤       (M8 requires M3a + M5 + M6; M7 may land in parallel)
        Track B: M6 → M7 ──┘

Track A is BLOCKED ON TraceLens harnessed rehydration (HARNESS_REHYDRATION_SPEC.md).
Track B has no TraceLens replay dependency and proceeds regardless.
```

External dependency register:

| Dependency | Needed by | Status | Fallback |
|---|---|---|---|
| TraceLens harnessed rehydration (Replay Broker, Ledger v2) | M4, M5 | SPEC ONLY | Reorder: run Track B first; M4/M5 start when the interface contract is implementable |
| TraceLens checkpoint/fork API | M5 | Partially exists | Interval-fallback bisect against synthetic checkpoints |
| AgingCard v1 schema | M3b | Published | Pin schema digest at M0 |
| Architecture Genome digest | M0 (optional field) | SPEC ONLY | Field is optional in birth certificate; populate when Genome ships |

Pinning policy: pin **interface contracts** (schema digests, API versions) rather than upstream
revisions. Scheduled re-pin points: end of M2, start of M4, start of M8. Each re-pin is a
committed manifest change with a one-line impact note.

---

## M0 — Executable contract and upstream pins

Build the contract as code, not only documentation.

Deliver:

- Initialize Git and Python 3.11 project.
- Pin AgingCard v1 schema digest and TraceLens **interface contract versions** (event model,
  checkpoint API, replay-bundle format); record in a manifest with re-pin points.
- Schemas for studies, birth certificates, lives, episodes, attempts, events, interventions,
  checkpoints, observations, and receipts. Birth certificate includes the optional
  `architecture_genome_digest` field from day one.
- Monotonic age axes vs current/peak state measurements.
- Failure, recovery, censoring, and abstention semantics.
- Authoritative cross-episode `life_seq`.
- Lifecycle and scheduler state machines.
- Retry semantics: restore the pre-attempt checkpoint; failed attempts remain evidence but do
  not advance committed age.
- Canonical serialization, signing, and claim-admission rules.
- Assign all 11 aging mechanisms to milestones (table below).
- Explicitly defer adaptive scenario search (§16.5) and standalone OTel ingest (§20.4) to
  post-v1.

Exit gate:

- JSON/schema round trips pass.
- Append-only lineage smoke test passes.
- Retry restoration produces the same committed state and AgeVector as a clean attempt,
  **verified against a toy in-memory state store** (checkpoint-backed re-verification is an
  M1 gate).
- Pinned interface-contract manifest is committed.

## M1 — Reproducible single-life vertical slice

Deliver:

- Deterministic DSL compiler.
- Rule-based reference agent with no live model calls.
- Minimal temporal truth model for one revision scenario.
- FULL state snapshots.
- SQLite metadata and shared TraceLens CAS.
- TraceLens episode traces and checkpoints.
- Life-level critical-stop/retirement path.
- JSON and Markdown report with MEASURED, PROXY, and NOT_MEASURABLE labels.
- CLI: `lifespan validate` and `lifespan report` (first working surface).

Exit gate:

- Reproducible 20-episode life.
- Same scenario and seed produce byte-identical schedules.
- Every episode belongs to exactly one life and birth certificate.
- State projection rebuild equals the stored checkpoint.
- Retry-restoration gate from M0 re-passes against real checkpoints.
- Report digest changes whenever an input, evaluator, or statistics version changes.
- Unsupported mechanism claims are NOT_MEASURABLE.

## M2 — Cohorts, scheduler, statistics, evaluator and economic aging

Deliver:

- Paired randomized life histories.
- Bounded asynchronous scheduler.
- Pause, resume, cancellation, retry, and budget enforcement.
- Life-pair as the fixed independent statistical unit.
- Clustered/life-level bootstrap intervals.
- Evaluator versioning, calibration, abstention, and drift detection.
- Economic aging endpoints: tokens, cost, latency, retries, and storage per unit utility.
- CLI: `lifespan plan` (cohort size, horizons, pressure schedule, expected cost, containment,
  endpoints, stop rules, unresolved fixtures) and `lifespan run`/`status`/`cancel`.
- API skeleton under `/api/v2/projects/{project}/lifespan` with idempotency keys (studies:
  create/get/compile/run/cancel/events/report).
- At least one real-model smoke test, clearly separated from deterministic verification.

Exit gate:

- Two agent definitions complete paired 100-episode studies.
- No state crosses between lives or cohorts.
- Pause and resume preserve schedule determinism and committed age.
- Cancellation contains child processes and preserves partial evidence.
- Intervals are reproducible and non-degenerate.
- Evaluator-drift and economic-aging fixtures are detected.
- `plan` cost projection is within its declared error bound on the M1 reference scenario.
- **Re-pin point:** upstream contract manifest reviewed and re-pinned.

## M3a — Four core aging mechanisms

Deliver:

- Full bitemporal truth DAG.
- Compression, interference, revision, and maintenance operators.
- P1/P2/P3 probe engine.
- Unstable and negative-share diagnosis path.

Exit gate:

- Compression is recovered by P3 but not P2.
- Interference is recovered by P2.
- Revision/utilization remains wrong under P3.
- Maintenance cliff is localized correctly.
- Negative or inconsistent decompositions report unstable.
- **All four mechanism fixtures additionally pass against a real-model agent**, with the
  observed rate of `unstable` diagnoses recorded as a baseline. Synthetic-only validation
  does not satisfy this gate.

## M3b — AgingBench and AgingCard interoperability

Deliver:

- AgingBench scenario adapter (no copying or silent modification of upstream definitions;
  upstream scenario, runner, SUT, seed, and version identity preserved).
- AgingCard v1 import as external study evidence.
- AgingCard export from supported studies.
- Upstream-compatible metrics shown separately from Lab-only metrics; incompatible
  tiers/tracks never compared as one cohort.

Exit gate:

- AgingCard round-trips without changing upstream identity.
- At least one upstream AgingBench scenario runs through the adapter and its mechanism
  labels match upstream expectations.

---

## Track A — TraceLens-dependent (blocked on harnessed rehydration)

Entry condition: TraceLens Replay Broker + Ledger v2 interface contract is implementable
(not necessarily feature-complete). Start of M4 is a scheduled re-pin point. If blocked,
Track B proceeds; M8 waits only on M5 within this track.

### M4 — Recorded replay and carryover

Deliver:

- Recorded TraceLens episode templates.
- Harnessed checkpoint rehydration and state carryover.
- Runtime capability admission.
- FULL/EXTERNAL_REF claims admitted where valid.
- COFR-backed whole-store claims refused or downgraded to PROXY.
- Shadow mode with read isolation and denied writes.
- Matchable redaction admission: none or standard; strict bundles cannot drive
  content-dependent replay.

Exit gate:

- Recorded multi-episode failure is reproduced.
- External write/provider/store counters remain zero.
- Parent secrets are absent from artifacts.
- Unsupported COFR interference claims cannot be reported as measured.

### M5 — Fork, diff, forensic backtest, and failure-onset bisect

Deliver:

- Production-history checkpoint forks.
- Episode and state diffs.
- **Forensic backtest (spec §7.5):** reconstruct the pre-incident life from
  checkpoints/events, then run counterfactual probes and candidate repairs from the earliest
  plausible divergence.
- Monotone failure-onset search.
- Interval fallback for sparse checkpoints and non-monotone failures.

Exit gate:

- Fork preserves exact component pins and state lineage.
- Diff output matches stored state deltas.
- A planted incident is reconstructed and its earliest plausible divergence identified via
  the forensic-backtest workflow.
- Non-monotone cases report an onset interval, never a false exact session.

---

## Track B — Synthetic-only (no replay dependency; may run parallel to or ahead of Track A)

### M6 — Governance, authority, provenance, and commitment aging

Deliver:

- Correction-retention and policy-displacement operators.
- Origin laundering and provenance-loss fixtures.
- Capability delegation, expiration, and privilege-creep fixtures.
- External commitment, compensation, and unresolved-obligation tracking.
- Behavioral/factual silent-failure pairing.

Exit gate:

- Behavioral-green/factual-red case is visible.
- Governance decay is distinguished from retrieval failure.
- Expired authority is detected.
- Provenance laundering is detected.
- Unresolved commitments and missing compensations are measured.
- Hostile memory cannot alter runner/checker instructions.

### M7 — Coordination aging

Deliver:

- Concurrent read/generate/write schedules.
- Delayed and duplicated messages.
- Shared-state contradictions and handoff failures.
- TraceLens per-actor ordering, synchronization, and happens-before integration (capture
  only — no replay dependency).

Exit gate:

- Planted shared-state race is detected.
- Unsynchronized concurrent writes are flagged.
- Serialized oracle schedule distinguishes coordination failure from underlying capability
  failure.

---

## M8 — Repair promotion and Governor export

Requires: M3a, M5, M6. (M7 fixtures join the regression suite when available.)
**Re-pin point** at start.

Deliver:

- Repair manifests and rollback definitions.
- Control/treatment lives forked from identical checkpoints.
- Pair-level anytime-valid e-process.
- Guardrail non-inferiority and harm stops.
- Cross-mechanism regression fixtures.
- Signed repair receipt.
- Headless Governor export.

Exit gate:

- No-effect and harmful candidates stay below the false-promotion bound (Monte Carlo).
- A memory repair that harms governance retention is rejected.
- The agent cannot promote its own repair.
- Qualified receipts export to the Governor without UI involvement.

## M9 — Product surface and release integration

Deliver:

- Study designer.
- Cohort dashboard.
- Life explorer.
- Repair workspace.
- Release-longevity gate and report sharing.
- Remaining API endpoints (repairs, export-governor, aging-card import/export) finalized.

Exit gate:

- Complete workflow is usable without raw database access.
- All product acceptance fixtures (spec §25.5) pass end to end.

---

## Mechanism coverage

| Mechanisms | Milestone |
|---|---|
| Compression, interference, revision, maintenance | M3a |
| Evaluator, economic | M2 |
| Governance, authority, provenance, commitment | M6 |
| Coordination | M7 |

## Explicitly deferred (post-v1)

- Adaptive scenario search (§16.5). Consequence: the §25.3 exploratory/confirmatory
  contamination test is also deferred and is NOT satisfied by the v1 completion gate.
- Standalone OTel/OpenInference ingest (§20.4). Claims requiring TraceLens capture
  guarantees remain TraceLens-only in v1.

## Release boundaries

- Prototype: M0–M1
- Core alpha: M0–M3b — explicitly AgingBench-compatible, not yet the differentiated product
- Recorded-evidence beta: M0–M5 (requires Track A unblocked)
- Headless MVP: M0–M8; if Track A is still blocked, an interim "synthetic MVP"
  (M0–M3b + M6–M7) is shippable with recorded-evidence claims marked NOT_MEASURABLE
- Product v1: M0–M9
