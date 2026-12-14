# TRUST Engine — Payroll-to-GL Reference Implementation (Showcase)

**This repository shows results and architecture only. No implementation source code is published here.** It exists so the system's behavior can be inspected and verified by a third party without exposing the underlying codebase.

## One-line pitch

An independent six-primitive reasoning pipeline that checks whether a business transaction's *meaning* survived a system-to-system transformation — not just whether the numbers still add up — and does it the same way whether the reasoning is done by hardcoded rules or by a live Claude model.

## Architecture at a glance

Every evaluation runs through the same fixed sequence of six primitives, coordinated by one Manager:

```mermaid
flowchart LR
    T[Trigger Event] --> MU[Meaning Unit]
    MU --> CA[Context Anchor]
    CA --> TE[Transformation Event]
    TE --> IS[Integrity Signal]
    IS --> EC[Evidence Chain]
    EC --> DT[Decision Trust]
```

- **Meaning Unit** — classifies what kind of business event this is.
- **Context Anchor** — resolves the identifiers (WorkOrder, Location, etc.) this event concerns.
- **Transformation Event** — compares the same fact across the systems it passed through, looking for drift.
- **Integrity Signal** — scores what Transformation Event found.
- **Evidence Chain** — applies the domain's governance rules to those signals.
- **Decision Trust** — the final, single verdict: **Trusted**, **Risky**, **Broken**, or **Unverifiable**.

None of these six primitives contain any domain logic. Every business rule — what counts as a contradiction, which fields matter, what's routine vs. suspicious — is supplied as external configuration, not code.

## Two reasoning mediums, one unmodified architecture

The same six primitives and the same Manager were run against two completely different ways of doing the reasoning step, with **zero changes to the architecture itself** between them:

| | Rule-based medium | Real-model medium |
|---|---|---|
| How it reasons | Hardcoded Python conditionals | Claude Sonnet 5, reasoning over policy text in plain English |
| Where business rules live | In code | In a configuration document, outside the architecture |
| Changing a rule | Requires a code change and redeploy | Requires editing a policy sentence |
| Determinism | Fully deterministic | Reasoning-based; not bit-for-bit reproducible |

This is the architecture's central claim — **Medium-Agnosticism**: the reasoning engine underneath can be swapped without touching the pipeline that calls it.

## Results

### Rule-based medium — 400/400

Run against the full synthetic dataset (100 employees × 4 pay periods = 400 employee-periods), scored against an independently-derived structural ground truth that the detection logic never sees.

| Metric | Value |
|---|---|
| Precision | 1.000 |
| Recall | 1.000 |
| True positives | 62 |
| False positives | 0 |
| False negatives | 0 |
| True negatives | 338 |

Full per-record results: [`rule_based_results.csv`](rule_based_results.csv)

### Real-model medium (Claude Sonnet 5) — 16 live evaluations

Validated across two independent samples: an initial 6-case set spanning each engineered break pattern plus two clean cases, and a separate, non-overlapping 10-case holdout set — chosen specifically to exclude every case used in the first sample, with the policy text frozen before the holdout run.

| Ground truth | Hit rate |
|---|---|
| Payroll_to_GL_Variance (cross-system amount mismatch) | 3/3 |
| WorkOrder_Linkage_Missing (the flagship break) | 2/3 |
| Allocation_Drift (incentive pay with no WorkOrder allocation) | 2/3 |
| Semantic_Mismatch (posting location vs. WorkOrder location) | 1/3 |
| Trusted (clean records) | 0/4 |
| **Overall** | **8/16** |
| **False positives** | **0** |

- **Zero false positives across all 16 evaluations** — the engine never issued a confident "Broken" or "Risky" verdict on a clean case, and every "Broken" verdict it did issue was on a genuinely broken case. This is the property that matters most for a trust/integrity engine: every miss was conservative (the model holding back with "Unverifiable" rather than asserting a wrong verdict), never confidently wrong.
- Results vary by run — these are live, reasoning-based outputs, not deterministic code, so a repeat run on the same cases will not necessarily reproduce the same per-case verdicts. The table above is this specific pair of runs, not a guaranteed rate.
- The "Trusted" (clean-record) case is the hardest for this medium: it has not yet reached a Trusted verdict in any evaluation run to date, defaulting instead to a cautious "Unverifiable" even when no rule is triggered.

Full per-record results and rationale: [`real_model_tuned_results.csv`](real_model_tuned_results.csv) · [`real_model_holdout_results.csv`](real_model_holdout_results.csv)

## What this demonstrates

A trust/integrity engine is only useful if its failure mode is safe. Across every evaluation run — 400 deterministic cases and 16 live-model cases — this system has never once declared a clean record broken, or a broken record clean. Where it isn't certain, it says so, rather than guessing with confidence.

## Data

All data used in evaluation is synthetic, modeled on real-world manufacturing payroll-to-GL operations. No real company, employee, or transaction data appears anywhere in this repository.
