# Matchmaking algorithm specification

This document describes the matchmaking model and records corrections to its original research formulation. It is not a substitute for the implementation: the current code lives in `backend/src/core/`. The production batch path uses the priority-queue assignment engine followed by bounded repair; the stability pass and exact fairness-floor solver are optional evaluation/offline paths. See the [backend evaluation reports](backend/docs/benchmarks/) for measured behavior and limitations.

The equations below describe the intended scoring model. Where implementation details differ, the source code and dated evaluation reports are authoritative; update this specification when changing those details.

---

## 0. Notation

`s` = student, `t` = tutor. Top-level score:
```
M(s,t) = α·A(s,t) + β·P(s,t) + γ·S(s,t) + δ·F(t)
α + β + γ + δ = 1
```
`A` = academic, `P` = preference, `S` = schedule, `F` = fairness (depends only on `t`).

---

## 1. Algorithm 1 — Academic Compatibility

### 1.1 Subject Eligibility — **[correction: hard filter, not weighted term]**
Original draft scored `Sub(s,t)` as one of three weighted sub-terms inside `A(s,t)`.
That allows a tutor who doesn't teach the subject to still rank — other terms can
compensate for a 0 in one weighted component. A non-matching tutor must never appear at
all. Fix:
```
Eligible(s,t) requires: subject ∈ Subjects(t)
```
This is a pre-filter, applied before any scoring. It is not part of the weighted sum.

### 1.2 Subject Depth (research option)
If you want the freed-up weight to do something rather than vanish, grade *how well* the
tutor covers the subject instead of just *whether*:
```
SubDepth(s,t) = 1.0  if exact subject + specialization match
              = 0.7  if subject match, no specialization match
              = 0.5  if subject match only (no further data)
```
This term is a research option; confirm its implementation before treating it as an
active production feature. If omitted, renormalize the remaining academic terms.

### 1.3 Level Compatibility — **[correction: unbounded without clamping]**
Original: `Lvl(s,t) = 1 - |Ls - Lt| / Lmax`. The doc claims this is bounded to `[0,1]`,
but that's only true if `|Ls - Lt| ≤ Lmax`. If the level gap exceeds `Lmax`, the formula
goes negative and corrupts the weighted sum. Fix:
```
Lvl(s,t) = max(0, 1 - |Ls - Lt| / Lmax)
```

### 1.4 Experience & Quality — **[correction: same unbounded issue, plus missing cold start]**
Original: `Exp'(t) = θ·(Years_t/Years_max) + (1-θ)·Q_t`. `Years_t/Years_max` exceeds 1 for
any tutor with more experience than your chosen max, again corrupting the bound. Fix:
```
Exp'(t) = θ·min(Years_t / Years_max, 1) + (1-θ)·Q_t
```
`Q_t` (cumulative tutor rating, [0,1]) is defined later via feedback (§7) — but no
starting value exists for a tutor with zero sessions. **Cold start default:**
```
Q_t_initial = 0.5   (neutral midpoint — not 0, which would permanently bury new tutors)
```

### 1.5 Combined Academic Score
```
A(s,t) = w1·SubDepth(s,t) + w2·Lvl(s,t) + w3·Exp'(t)     [if using SubDepth]
A(s,t) = w1·Lvl(s,t) + w2·Exp'(t)                          [if dropping SubDepth]
w-terms sum to 1 in whichever variant you pick
```
Computed only for `t` where `Eligible(s,t)` is true.

---

## 2. Algorithm 2 — Preference Compatibility

### 2.1 Style Vector Encoding — **[gap: original never defines how ps, pt are built]**
`research.txt` names the categorical dimensions (online/in-person, interactive/lecture,
visual/auditory/kinesthetic). Encode each as one-hot, concatenate into a single vector.
A fourth dimension — **learning/teaching pace** (fast/moderate/steady) — is appended so
that pace becomes part of the same similarity term (no new weight; see the note below):
```
ps = concat(oneHot(deliveryPref), oneHot(formatPref), oneHot(learningStylePref), oneHot(learningPace))
pt = concat(oneHot(deliveryStyle), oneHot(formatStyle), oneHot(teachingStylePref), oneHot(teachingPace))
```
Both non-negative by construction, so cosine similarity lands in `[0,1]`, not `[-1,1]`.

**Pace is matched directly** — unlike `teachingStyle`, which is translated to a learning
style before comparison, both parties choose from the *same* pace set (fast/moderate/steady),
so the blocks align positionally and a shared pace (fast↔fast) raises the score while a
mismatch lowers it. When **both** parties leave pace unset, both blocks are all-zero and the
cosine reduces exactly to the pre-pace three-block form, so existing profiles score unchanged.
A one-sided pace (declared by one party, unset by the other) contributes 0 to the dot product
but lengthens the declaring party's vector, so it lowers similarity — the same way any other
declared-but-unmatched style dimension does. Pace introduces **no new weight** — it rides the
existing `w4·Style` term in §2.6, so `α/β/γ/δ` and `w4/w5/w6` are untouched.

### 2.2 Style Similarity — **[correction: zero-vector division]**
```
Style(s,t) = (ps · pt) / (||ps|| · ||pt||)
```
If either party specified no preferences at all, `||ps||` or `||pt||` is 0 — undefined
division. Fix:
```
Style(s,t) = 0.5 (neutral)   if ||ps|| = 0 OR ||pt|| = 0
```

### 2.3 Budget Compatibility — **[correction: division by zero when Bs = 0]**
```
Budget(s,t) = 1                              if Rt ≤ Bs
            = max(0, 1 - (Rt - Bs)/Bs)        if Rt > Bs and Bs > 0
            = 0                               if Bs = 0 and Rt > 0
```

### 2.4 Region/Proximity (not implemented)
If verified location data becomes available, this could be added as an optional term
for in-person mode. It is not part of the current scorer:
```
Region(s,t) = 1               if same region/zone
            = decay(distance) if within max radius
            = 0               if outside max radius, or session is remote (term excluded entirely)
```

### 2.5 Deliberately excluded — **[scope decision, not an oversight]**
`research.txt` §2.8 lists "gender preference" as a possible criterion. **Recommend
excluding this from v1 scoring entirely.** Encoding a protected attribute as a weighted
matching criterion is a discrimination-risk decision that deserves explicit justification
you likely don't want to take on for a seminar project. State this as a deliberate scope
exclusion in your limitations chapter, not as something you forgot.

### 2.6 Combined Preference Score
```
P(s,t) = w4·Style(s,t) + w5·Budget(s,t)                         [remote mode]
P(s,t) = w4·Style(s,t) + w5·Budget(s,t) + w6·Region(s,t)         [in-person mode, w4+w5+w6=1]
```

---

## 3. Algorithm 3 — Schedule Compatibility

```
S(s,t) = |Hs ∩ Ht| / |Hs|
```
**[correction: guard against |Hs| = 0]** — a student with no availability submitted isn't
a 0/0 scoring edge case, it's an incomplete profile. Treat it as a precondition failure:
exclude the student from matching entirely and surface "set your availability" rather
than silently producing `S=0` or crashing.

If `Hs ∩ Ht = ∅`, `S(s,t) = 0` (this part of the original was already correct).

---

## 4. Algorithm 4 — Fairness

The draft's linear form was well-formed, but two behaviours showed up once the engine ran
against realistic supply distributions, so the implemented term refines it:

```
LoadRatio(t)   = CurrentLoad(t) / Capacity(t)
Remaining(t)   = 1 - LoadRatio(t)
ColdStart(t)   = 0.05  if CurrentLoad(t) = 0, else 0

F(t) = min(1, Remaining(t)^1.15 + ColdStart(t))
F(t) = 0   if Capacity(t) ≤ 0 or CurrentLoad(t) ≥ Capacity(t)
```

Two deviations from the linear `F(t) = 1 - LoadRatio(t)`, both deliberate:

**Convex exponent (1.15).** Under the linear form, the marginal fairness penalty for taking
one more student is constant across the whole load range, so a tutor at 1/4 capacity and a
tutor at 3/4 capacity are separated by exactly the load difference and nothing more. Raising
`Remaining(t)` to 1.15 makes the penalty grow as a tutor fills up — the gap between lightly
and heavily loaded tutors widens near saturation, which is where spreading load actually
matters. The exponent is deliberately close to 1: it reshapes the curve without letting
fairness dominate the academic, preference, and schedule terms it is weighted against.

**Cold-start boost (0.05).** A tutor with zero assignments is indistinguishable from any
other unloaded tutor under the linear form, so tie-breaks fall to heap order and some tutors
can go permanently unused across a batch. The additive nudge puts never-assigned tutors
marginally ahead of otherwise-equivalent ones, pulling them into circulation. It applies only
at exactly zero load and disappears after the first assignment. The `min(1, …)` clamp keeps
`F(t) ∈ [0, 1]` so the composite score stays bounded — without it, an unassigned tutor would
score `1.05`.

Both refinements preserve the property the greedy correctness argument depends on: `F(t)` is
still monotonically non-increasing in `CurrentLoad(t)`, so the lazy recompute in §6.3 remains
valid. See §4.1 for the empirical effect.

### 4.1 Measured effect

The evaluation harness reports Jain's fairness index across tutor loads
(`pnpm run eval`, `pnpm run eval:baselines`). The load-factor weight `δ` is swept at
`0.05` and `0` in every scenario, isolating this term's contribution. The fairness term has
the most room to act in the moderate band (1.5:1 to 4:1 student:tutor), where supply is
neither trivially abundant nor fully capacity-bound; at 1:1 the assignment self-saturates and
at 10:1 every tutor fills regardless, so the index converges in both extremes.

---

## 5. Algorithm 5 — Dynamic Weight Adaptation

**[correction: original breaks its own normalization constraint]** — the draft updates
only `α` and `γ` (`γ' = γ + η`, `α' = α(1-η)`) and leaves `β`, `δ` untouched, then asserts
`α'+β'+γ'+δ'=1` without showing how. That's only true by coincidence. Fix: bump the
target weight, then proportionally rescale *everything else* so the total is exactly 1.

```
ALGORITHM AdaptWeights(γ, α, β, δ, η):
    γ' ← min(γ + η, γ_max)         // cap to avoid runaway after repeated adaptation
    remaining ← 1 - γ'
    scale ← remaining / (α + β + δ)
    α' ← α · scale
    β' ← β · scale
    δ' ← δ · scale
    RETURN (α', β', γ', δ')        // sums to exactly 1, always
```
This generalizes cleanly to adapting *any* one of the four weights, not just γ — same
pattern, swap which term gets `+ η` and which three get rescaled.

---

## 6. Algorithm 6 — Conflict Resolution / Assignment

### 6.1 Formulation (unchanged from your draft — this part was correct)
```
x(s,t) ∈ {0,1}                                    decision variable
Σ_s x(s,t) ≤ Capacity(t)                          tutor capacity
Σ_t x(s,t) ≤ 1                                    one tutor per student
x(s,t) = 0  if Hs ∩ Ht = ∅                        schedule feasibility
maximize  Σ_s Σ_t M(s,t)·x(s,t)
```

### 6.2 Exact assignment and evaluation oracle
With capacity on the tutor side and at most one tutor per student, the static assignment
problem is a **bipartite b-matching / transportation problem**, solvable in polynomial
time by min-cost max-flow. The repository includes an exact min-cost max-flow oracle and
an exact fairness-floor evaluation solver under `backend/src/core/evaluation/`; the floor
solver is not wired into the production request path. Evaluation reports describe where
exact solving becomes too costly for interactive use.

### 6.3 Deployed assignment pipeline
The engine runs priority-queue greedy assignment with lazy fairness recomputation, then
applies bounded repair to recover placements and improve the load-independent score. A
stability pass can optionally reduce blocking pairs, but it changes fairness and tail
outcomes and is disabled by default. See the implementation and stage reports for exact
limits and objective definitions.

The pseudocode below describes the heap phase only; bounded repair follows it in the
default batch path.

```
ALGORITHM AssignWithLazyGreedy(students[], tutors[]):
    heap ← empty max-heap, keyed by score

    FOR EACH student s:
        FOR EACH tutor t WHERE Eligible(s,t):
            static ← α·A(s,t) + β·P(s,t) + γ·S(s,t)     // doesn't change during the run
            key ← static + δ·F(t)                          // F(t) uses CURRENT load
            heap.push((s, t, static), key)

    WHILE heap is not empty:
        (s, t, static), key ← heap.pop()                 // highest key

        IF s already assigned OR t at capacity:
            DISCARD, continue

        freshKey ← static + δ·F(t)                        // recompute with current F(t)
        IF freshKey < key:
            heap.push((s, t, static), freshKey)            // stale — re-push, don't assign yet
            continue

        // key was valid — F(t) hasn't changed since this entry was pushed
        ASSIGN s to t
        t.CurrentLoad += 1
        // F(t) is implicitly recomputed next time it's read — no global re-sort needed
```

The lazy re-push is valid while the fairness and load tie-break components are monotone
non-increasing as a tutor fills. This property concerns the heap pass; it does not establish
an approximation guarantee for the complete deployed pipeline.

### 6.4 Complexity
The heap pass processes eligible student–tutor pairs and may reinsert stale priorities as
loads change. Its cost depends on the eligible graph, capacity changes, and heap operations;
the bounded repair pass adds its own capped neighborhood/path work. Use the scale benchmark
(`pnpm run eval:scale`) for measured runtime and memory instead of treating a simplified
heap-only bound as a bound for the full pipeline.

### 6.5 Quality guarantee
The familiar 1/2 bound applies to static-weight greedy matching when every eligible edge
participates and the algorithm optimizes the same objective as the oracle under compatible
cardinality handling. The deployed engine includes load-dependent fairness, finite `topK`
configurations, and repair; the general claim does **not** automatically apply to that full
configuration. Treat reported deployed ratios as empirical results for the measured
scenarios. The static, untruncated variant is the appropriate scope for the classical
bound; see `backend/docs/benchmarks/EVALUATION_FINDINGS.md` and `STAGE1_REPORT.md`.

### 6.6 Waitlist release

A student who cannot be placed is waitlisted rather than dropped. Seats are released back
to the waitlist by **two** events, not just the batch:

1. **A batch re-run** — waitlisted students are reconsidered against current capacity.
2. **A completion or cancellation** — the freed seat is offered immediately to the
   longest-waiting eligible student for that tutor (FCFS by booking timestamp, consistent
   with §6.1's arrival ordering).

Exactly one student is promoted per freed seat, and the promotion is re-checked against
live capacity at the moment of writing, so a seat cannot be handed to two students if a
manual selection claims it concurrently.

---

## 7. Algorithm 7 — Feedback Update

```
FB(s,t) = Feedback(s,t) / 5                    normalize a 0–5 rating to [0,1]
Q_t_new = (1-λ)·Q_t_old + λ·FB(s,t)             λ ∈ (0,1), exponential moving average
```
Cold start: `Q_t_initial = 0.5` (see §1.4 — same default, applied consistently).

---

## 8. Algorithm 8 — Ranking & Top-K Retrieval

Distinct from §6 — this is for *displaying* ranked suggestions to a student, not for
running the global assignment.
```
Rank(s) = argsort(M(s, t₁), M(s, t₂), ..., M(s, tₘ))  descending
```
For top-K display, use a size-K max-heap rather than a full sort:
```
Complexity: O(M log K)     vs.  O(M log M) for a full sort
```
Use the full sort only where you genuinely need the entire ranked list (e.g. an admin
view); use the heap for any "show top 5 tutors" student-facing feature.

---

## 9. Complexity Summary

| Operation | Complexity |
|---|---|
| Score one (s,t) pair (A, P, S, F) | O(1) — fixed number of criteria |
| Score all pairs | O(N·M) |
| Global assignment heap pass (§6) | Heap operations over eligible pairs; re-evaluations depend on load changes |
| Per-student Top-K display (§8) | O(M log K) |
| Full per-student ranking | O(M log M) |
| Dynamic weight adaptation (§5) | O(1) per event |
| Feedback update (§7) | O(1) per session |
| Exact assignment oracle | Polynomial min-cost max-flow; evaluation/offline use |

---

## 10. Corrections Log — what was fixed and why

| Issue in original draft | Correction applied |
|---|---|
| Level compatibility goes negative if gap > Lmax | Clamped: `max(0, ...)` |
| Experience term exceeds 1 if Years_t > Years_max | Capped: `min(..., 1)` |
| No cold-start value for Q_t | Defined `Q_t_initial = 0.5` |
| Subject match was a soft weighted term — non-matching tutors could still rank | Promoted to hard eligibility filter; freed weight reused as optional graded SubDepth |
| Cosine similarity undefined for zero-norm vectors | Defined neutral fallback `Style = 0.5` |
| No defined encoding for style/learning preference vectors | Defined one-hot concatenation scheme |
| Learning/teaching pace not modelled — no signal for how fast a learner assimilates | Added as a direct-match (same enum both sides) one-hot block inside the Style vector (§2.1); unset = neutral zero block; no weight-scheme change |
| Budget formula divides by Bs with no zero guard | Explicit `Bs = 0` case defined |
| Schedule score divides by \|Hs\| with no guard | Treated as incomplete-profile precondition, not 0/0 |
| Dynamic weight adaptation breaks Σw=1 (only 2 of 4 weights updated) | Proportional renormalization of all remaining weights |
| Greedy assignment sorts once and never updates fairness mid-run | Priority-Queue Greedy with lazy fairness recompute — same complexity class, fairness-correct |
| Linear fairness applies a constant marginal penalty and leaves never-assigned tutors indistinguishable | Convex exponent (1.15) plus a 0.05 cold-start boost, clamped to `[0, 1]` — still monotone in load, so lazy recompute stays valid |
| Region/proximity named in research.txt, absent from formal model | Added as optional term, in-person mode only |
| "Other preferences" (gender) named in research.txt | Recommended explicit exclusion — flagged as a scope decision, not an omission |
