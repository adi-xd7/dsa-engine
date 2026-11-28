# CounselDesk E3 — Merit-Based Seat Allocation Engine

![Node](https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Tests](https://img.shields.io/badge/tests-114%20passing-brightgreen)
![Language](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=black)

A pure, deterministic JavaScript engine that decides **KCET-style engineering seat allotments**:
who gets which seat, in strict merit order, honouring each candidate's preferences and
quota eligibility — including age tie-breaks, reserved and horizontal quotas, and upgrades.

**10,000 candidates × 25 preferences allocate in ~76 ms**, verified against an independent
reference allocator on 1,000+ randomized rounds.

> ⚠️ **Policy status.** Seat codes, roster order and quota rules in this repository are
> **fixtures** shaped like KCET codes. They are not confirmed KEA policy.
> Real rules plug in as data — see [`docs/policy-assumptions.md`](docs/policy-assumptions.md).

---

## Contents

- [Where E3 fits](#where-e3-fits)
- [Quick start](#quick-start)
- [How allocation works](#how-allocation-works)
- [Data structures & algorithms](#data-structures--algorithms)
- [Example](#example)
- [API](#api)
- [Testing strategy](#testing-strategy)
- [Performance](#performance)
- [Project structure](#project-structure)
- [Design decisions](#design-decisions)
- [Limitations & roadmap](#limitations--roadmap)

---

## Where E3 fits

CounselDesk is split into four engines. **E3 owns the allocation decision**; it never touches
a database.

| Engine | Responsibility |
|---|---|
| E1 — DBMS | Persistent records, transactions, final commit of allotments |
| E2 — OS | Worker pool and concurrency infrastructure |
| **E3 — DSA** | **Merit ordering, preference traversal, quota resolution, seat selection** |
| E4 — Web | Requests, forms and result display |

Keeping E3 pure (no I/O, no clock, no randomness) means the same input always produces the
same output, every decision is reproducible, and the core is fast and fully testable.

---

## Quick start

Requires **Node.js 22+**. No dependencies to install.

```bash
git clone https://github.com/adi-xd7/dsa-engine.git
cd dsa-engine

npm test                       # run all 114 tests
npm run demo                   # watch a small KCET-style round
npm run benchmark              # sort vs heap, 250 → 10,000 candidates
npm run benchmark -- --quick   # faster benchmark run
```

---

## How allocation works

```mermaid
flowchart TD
    A[Allocation context] --> B[validateContext<br/>check everything before any seat moves]
    B --> C[orderCandidates<br/>rank ↑, same rank → older first]
    C --> D[compileRoster<br/>quota rules → fast checks, once per run]
    D --> E{Next candidate<br/>in merit order}
    E -->|withdrawn| S[SKIPPED]
    E -->|holds a seat| H[Search only STRICTLY BETTER seats]
    E -->|fresh| F[resolveEligibility<br/>seat codes in roster priority]
    F --> G[selectBestSeat<br/>preference 1 → N, codes in roster order]
    H --> G
    G -->|found| K[consume seat<br/>upgrade: take new, then release old]
    G -->|none| U[UNALLOCATED / RETAINED]
    K --> E
    U --> E
    S --> E
    E -->|done| R[Decisions + final seat counts + counters]
```

**Two rules decide every allotment:**

1. **Merit first.** A better rank always chooses first — but only from seats they are eligible for.
   A reserved seat can go to a lower-ranked eligible candidate while a higher-ranked ineligible
   candidate goes unallocated.
2. **Preference before quota.** A reserved seat at choice 1 beats an open seat at choice 2.
   Within one choice, the **roster order** decides which quota is tried first.

**Upgrades** compare positions as `(preferenceIndex, rosterPosition)` — lexicographically, lower
is better. So moving to a better college counts, and so does a better quota at the same college
(e.g. `SCG → GM`). A seat released by an upgrade is immediately available to every
candidate processed after it.

---

## Data structures & algorithms

| Component | Structure | Why | Cost |
|---|---|---|---|
| Seat inventory | **Nested `Map`s** `college → branch → seatCode → pool` | O(1) lookup, collision-safe keys (no `"a|bc"` vs `"ab|c"` bugs) | O(1) avg get / consume / release |
| Merit order | Native **sort** (default) or **binary min-heap** | Comparator: rank, then date of birth | O(n log n); heap build O(n), pop O(log n) |
| Quota rules | Roster compiled into **`Set`-based checks** | Each requirement check is O(1) | O(R·K) once per candidate |
| Seat search | **Preference-major nested scan** with early exit | First free seat found is provably the best | O(P·E) per candidate |
| Upgrade bound | Lexicographic **position limit** | Stops at the held seat; never moves a candidate down | No extra cost |
| Age tie-break | **ISO date strings** (`YYYY-MM-DD`) | String order = calendar order; no `Date` parsing or timezone bugs | O(1) compare |

**Round complexity** — N candidates, P preferences each, R roster codes, E eligible codes:

```
O(N log N  +  N·R  +  N·P·E)      time
O(N + pools)                      space
```

Every step of seat selection is a single O(1) Map lookup, so in practice the linear
`N·P·E` term dominates — confirmed by near-linear benchmark scaling below.

---

## Example

`npm run demo` runs a small fixture round. Output:

| Candidate | Rank | Outcome | Seat | Choice | Previous seat |
|---|---|---|---|---|---|
| W1 | 5 | SKIPPED (withdrawn) | – | – | – |
| A1 | 10 | ALLOTTED | E001/CS GM | 1 | – |
| A3 | 25 (older) | ALLOTTED | E001/CS GM | 1 | – |
| A2 | 25 (younger) | ALLOTTED | E002/EC GM | 2 | – |
| K1 | 40 | ALLOTTED | E001/CS **GMK** (Kannada medium) | 1 | – |
| H1 | 55 | **UPGRADED** | E001/CS **SCG** | 1 | E002/CS GM |
| S1 | 70 | ALLOTTED | E001/CS **SCR** (SC rural) | 1 | – |
| G1 | 80 | ALLOTTED | E002/CS GM (seat freed by H1) | 1 | – |

What it shows: a withdrawn top-ranker is skipped · **age** breaks the rank-25 tie ·
**Kannada-medium** and **SC-rural** quotas · an **upgrade** to a reserved seat at a better
choice · the seat it **released** going to a later candidate.

---

## API

Import only from `src/index.js`.

```js
import { allocateRound, Outcomes, E3Error } from './src/index.js';

try {
  const result = allocateRound(context);   // { orderingMethod: 'heap' } is optional
  for (const d of result.decisions) {
    if (d.outcome === Outcomes.UPGRADED) console.log(d.candidateId, d.previousSeat, '→', d.seat);
  }
} catch (e) {
  if (e instanceof E3Error) console.error(e.code, e.details);   // nothing was allocated
}
```

### Input

```text
context
├─ roundId, academicYear          strings
├─ snapshotId?                    echoed back so E1 can detect stale decisions
├─ ruleSet
│  ├─ id, version
│  ├─ strategy: 'ORDERED_FIRST_FIT'
│  ├─ inventoryMode: 'DISJOINT_POOLS'
│  └─ roster: [{ code, requires }]       array order = quota priority
├─ seatPools: [{ id, collegeId, branchId, seatCode, totalSeats, availableSeats }]
└─ candidates: [{
     id, rank, dateOfBirth?, status: 'ACTIVE' | 'WITHDRAWN',
     facts: { verticalCategory, rural, kannadaMedium, govtEligible, region, specialClaims[] },
     preferencesLocked, preferences: [{ collegeId, branchId }],
     currentHolding: null | { poolId, upgradeRequested }
   }]
```

Quota rules are **data, not code**:

```js
{ code: 'SCR', requires: { verticalCategory: ['SC'], rural: true } }   // SC AND rural
{ code: 'GMH', requires: { region: ['KK'] } }                          // Kalyana-Karnataka region
{ code: 'GM',  requires: {} }                                          // open to all
```

Supported keys: `verticalCategory`, `region`, `specialClaims` (lists) and `rural`,
`kannadaMedium`, `govtEligible` (flags). Keys combine with **AND**. Anything else is rejected
with `UNSUPPORTED_POLICY` — the engine never guesses a rule.

### Output

```text
{ roundId, academicYear, ruleSetId, ruleSetVersion, snapshotId,
  decisions: [{ candidateId, rank, outcome, reason, seat, previousSeat }],   // merit order
  seatPools: [...final counts, input order],
  counters:  { candidates, byOutcome, seatsConsumed, seatsReleased } }
```

| Outcome | Reasons |
|---|---|
| `ALLOTTED` | `SEAT_ALLOTTED` |
| `UPGRADED` | `BETTER_SEAT_FOUND` |
| `RETAINED` | `UPGRADE_NOT_REQUESTED` · `NO_BETTER_SEAT` · `PREFERENCES_NOT_LOCKED` |
| `UNALLOCATED` | `NO_PREFERENCES` · `NO_ELIGIBLE_SEAT_CODE` · `NO_SEAT_AVAILABLE` |
| `SKIPPED` | `WITHDRAWN` · `WITHDRAWN_WITH_HOLDING` · `PREFERENCES_NOT_LOCKED` |

### Errors

All failures are `E3Error` with a stable `code` and structured `details`. The whole input is
validated **before** any seat moves, so an error never leaves a half-finished round.

<details>
<summary>All 17 error codes</summary>

`INVALID_CONTEXT` · `INVALID_RULESET` · `UNSUPPORTED_POLICY` · `INVALID_OPTION` ·
`INVALID_POOL` · `DUPLICATE_POOL` · `UNKNOWN_POOL` · `UNKNOWN_SEAT_CODE` ·
`POOL_UNDERFLOW` · `POOL_OVERFLOW` · `INVALID_CANDIDATE` · `DUPLICATE_CANDIDATE_ID` ·
`INVALID_DATE_OF_BIRTH` · `AMBIGUOUS_RANK_TIE` · `INVALID_PREFERENCES` ·
`INVALID_HOLDING` · `HOLDINGS_EXCEED_CAPACITY`

</details>

---

## Testing strategy

**114 tests** across 12 files, using Node's built-in runner — no test framework needed.

| Layer | What it proves |
|---|---|
| **Unit tests** | Every module in isolation, including **deep-frozen inputs** to prove nothing is ever mutated |
| **Brute-force checks** | The seat selector matches an exhaustive search on 2,000 random cases; the date validator is checked against every calendar day 2000–2012 |
| **Scenario fixtures** | Complete KCET-style rounds as JSON with hand-verified answers: SC/rural/Kannada quotas, KK region, upgrade chains, special claims |
| **Reference oracle** | A deliberately slow, independent allocator — no Maps, no heap, no early exits, no shared code. The engine must match it **exactly** on 1,000 random rounds + 20 rounds of 300 candidates |
| **Randomized invariants** | Merit order · counters add up · per-pool seat conservation · eligibility · every upgrade strictly better |

The oracle is itself validated against the hand-checked scenarios before it is trusted as a judge.
Planting a **one-character bug** in upgrade logic (`>=` → `>`) is caught automatically.

All randomness uses a fixed-seed PRNG (`mulberry32`), so every failure is reproducible.

---

## Performance

In-memory · Node 24 · Intel i7-11370H · median of 30 runs after 5 warm-ups

| Candidates (25 preferences each) | Full round (median) | p95 |
|---|---|---|
| 1,000 | 7.5 ms | 10.8 ms |
| 5,000 | 36.5 ms | 46.6 ms |
| **10,000** | **75.7 ms** | 96.2 ms |

**Ordering: sort vs heap (10,000 candidates)**

| Input order | Native sort | Binary min-heap |
|---|---|---|
| Shuffled | 1.72 ms | 1.46 ms |
| Already rank-ordered | **0.29 ms** | 1.25 ms |

**Findings**

- Scaling is **near-linear** (5× candidates → 4.9× time), matching the complexity analysis.
- Ordering is only **~2%** of round time; preference traversal dominates.
- Heap and sort tie on shuffled input, but sort is **2–5× faster on pre-ordered input** —
  which is what a database `ORDER BY rank` returns. So sort is the default; the heap stays
  available as `{ orderingMethod: 'heap' }`. Both produce identical decisions, asserted on every run.

> These figures exclude database and network time. They show E3 will not be the bottleneck —
> not that the full system meets its end-to-end targets.

---

## Project structure

```text
src/
├─ index.js                          public API
├─ errors.js                         E3Error + frozen ErrorCodes
├─ core/
│  ├─ allocate-round.js              round coordinator
│  ├─ order-candidates.js            merit order (sort | heap) + tie detection
│  └─ dates.js                       ISO date validation and age comparison
├─ structures/
│  ├─ seat-pool-index.js             nested-Map seat inventory
│  └─ min-priority-queue.js          binary min-heap
├─ validation/validate-context.js    input gatekeeper
├─ resolvers/eligibility-resolver.js quota rules → eligible seat codes
└─ algorithms/select-best-seat.js    preference-major search with upgrade limit

tests/                               12 test files + helpers + reference oracle
fixtures/scenarios/                  hand-checked rounds as JSON
scripts/demo-round.js                npm run demo
benchmarks/run-benchmark.js          npm run benchmark
docs/                                decision log · policy assumptions
```

---

## Design decisions

Full log with status and rejected alternatives: [`docs/decision-log.md`](docs/decision-log.md).
Highlights:

- **Pure, synchronous core** — atomic by construction; same input, same output.
- **Seat codes used exactly as published** — the engine never synthesizes vertical × horizontal combinations.
- **Validate everything first** — invalid input fails before a single seat moves.
- **Refuse to guess** — unknown rules, unsupported modes and unresolvable rank ties are explicit errors.
- **Upgrade = take new, then release old** — a failure can never leave a candidate without a seat.
- **Measured, not assumed** — sort vs heap was decided by benchmark, overturning the initial guess.

---

## Limitations & roadmap

**Current limitations (v0.1.0)**

- Quota codes and roster order are fixtures until confirmed from the official KEA booklet.
- One pass per round: seats released by upgrades reach later candidates only.
- A withdrawn candidate's seat is not released by E3 — E1 owns cancellation.
- Same-rank candidates that age cannot separate stop the run (KEA uses a draw of lots).

**Roadmap**

- [ ] Confirm seat codes, roster order and eligibility from official KEA documents
- [ ] Special-category phases and conversion of unfilled seats to GM
- [ ] Optional multi-pass rounds, if policy requires them
- [ ] E1 adapter: map database records to the E3 input, commit decisions transactionally, reject stale `snapshotId`s
