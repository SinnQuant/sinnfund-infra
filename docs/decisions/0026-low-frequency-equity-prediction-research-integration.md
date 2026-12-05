# ADR-0026: Define a future interface for low-frequency long/short equity prediction research

- **Date:** 2026-10-26
- **Status:** Proposed — research integration concept; no end-to-end trade workflow confirmed

## Context

SINN Fund has a separate **prediction** project: quant-research students are expected to connect prediction engines producing **low-frequency long/short equity signals**. The model cadence, input and signal contracts, evaluation process, ownership, and whether signals become trade candidates remain design tasks.

This is related to the broader hedge-fund-like classroom goal, but it is **not** part of the operating read-only Flex/LSEG/Stage 1–4 risk pipeline, and should not be portrayed as automated brokerage execution.

## Alternatives being evaluated

- Researchers produce offline reports or files for human review.
- Researchers submit standardized prediction/signal artifacts to a restricted API or staging queue.
- Direct prediction-to-order submission (not selected; would introduce authorization and execution risk).

## Proposed direction

Define a **versioned, authenticated, non-executing research-signal contract** (instrument ID, long/short direction, generated-at time, intended horizon, model/version/provenance, optional confidence, and approval state). Let authorized reviewers decide whether a signal should be considered for the separate trade-staging process. Specific schema fields and technology remain proposals.

## Proposed addition (2026-12-05): recommendation records alongside price targets

The deployed signal ledger accepts one record shape: `ticker` plus a `price` target, with direction
derived at export time from target versus current price and a fixed per-signal weight. That shape
fits point forecasts. It does not fit **position-state models**, which recommend a target book
rather than a price: for each instrument, be long at some weight or be flat. Such a model needs to
express three things the current record cannot:

1. **Exit.** "Hold zero" has no representation. SHORT is wrong, and a consumed signal cannot be
   withdrawn. Without an exit verb, the ledger can only accumulate longs.
2. **Size.** A fixed weight ignores the model's own sizing; the reviewer loses information.
3. **Horizon.** A two-week rebalance and a six-month thesis look identical today.

Proposed: let a sender submit a **recommendation record** as an alternative to a price target. The
`price` field becomes optional when `action` is given. Suggested fields, all explicit and versioned:

| Field | Type | Meaning |
|---|---|---|
| `action` | `LONG` or `FLAT` | Desired state, not a trade instruction. `FLAT` means target weight zero. |
| `target_weight` | decimal in `[0, 1]` | Fraction of the model's allocation; `0` with `FLAT`. |
| `horizon_days` | integer | Expected holding period until the model re-evaluates. |
| `model_version` | string | Provenance, as the proposed contract above already asks for. |
| `generated_at` | unix time | When the recommendation was produced (the existing `timestamp`). |

Export would write the submitted weight (sign-adjusted) instead of deriving a direction from a
synthetic price, and a `FLAT` record for an instrument with an earlier exported `LONG` would carry
through to the reviewer as a proposed exit. Reviewer approval, trade staging and execution remain
separate and unchanged. A non-executing, synthetic demonstration from one biweekly ETF model is
available as a validation case for the decision gate below.

## Rationale

A common interface can support multiple student research teams without requiring direct brokerage credentials, while preserving reproducibility, accountability, and a boundary between research and trading.

## Risks and constraints

- Avoid conflating predictions, staged orders, accepted trades, and executed trades.
- Resolve researcher access permissions, strategy confidentiality, model evaluation, data licensing, and account-level trade authorization before deploying.
- Because this is low-frequency research, do not invent real-time latency requirements.

## Validation / decision gate

Agree on sample signal schema, ownership, review process, data retention and evaluation criteria; demonstrate one synthetic, non-executing model submission. Create a new accepted ADR only once an integration decision is made.

