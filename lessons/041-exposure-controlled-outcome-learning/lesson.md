# 2026-12-18 | AI Power Skill #41 | Exposure-Controlled Outcome Learning

**Category:** Evaluation; operational analytics; recommendation systems; organizational learning

**Practice status:** PENDING / UNVERIFIED

## Core idea

An AI recommendation should not receive credit or blame for an outcome unless the system knows whether the recommendation was shown, chosen, changed, and executed.

Exposure-Controlled Outcome Learning records the sequence:

`recommendation -> exposure -> decision -> execution -> outcome`

The record is useful even before you train a model. It gives operators an honest picture of where recommendations succeed or fail and creates reliable material for later evaluation.

## Why ordinary feedback logs mislead

Suppose a system creates 200 recommendations. An interface displays 40, users approve 15, and 10 are executed. Four executed actions are followed by a desired result.

Reporting “four successes” hides the operating funnel. Reporting 4/15 hides the difference between approval and execution. Reporting 4/10 may still overstate causality.

The missing states matter:

- A recommendation never displayed was not rejected.
- A displayed recommendation without a decision is pending.
- An approved recommendation that never ran is not an executed treatment.
- A materially edited recommendation is not identical to the original.
- An outcome after execution may still have another cause.

When outcomes are observed only for cases selected by earlier decisions, the data has selective labels. When some options are displayed more often than others, naive learning can reinforce exposure bias.

## The five-part record

### 1. Recommendation

Store an immutable identifier, the subject, the proposed action, source evidence, creation time, and a declared outcome window.

### 2. Exposure

Record when a person or downstream system actually received the recommendation. Generation alone is not exposure.

### 3. Decision

Use explicit states such as:

- pending;
- accepted;
- edited;
- rejected; and
- deferred.

Do not infer these from missing activity.

### 4. Execution

Record whether the accepted or edited action occurred. Preserve the executed version if the action changed.

### 5. Outcome

Append a sourced receipt with observation time, outcome type, relevant metric, and bounded attribution confidence. Include `no_observed_change` when a mature observation window closes without the target outcome.

## Three denominators

Advanced operators report at least three distinct rates:

| Question | Denominator |
|---|---|
| Do users find the recommendations useful? | Recommendations actually exposed |
| Do accepted recommendations become real work? | Accepted or edited recommendations |
| Do executed actions correlate with results? | Executed actions with mature observation windows |

Never publish a percentage without naming its denominator and window.

## A practical schema

```json
{
  "recommendation_id": "rec_demo_17",
  "subject": {"type": "account", "id": "account_demo_4"},
  "generated_at": "2026-12-18T15:00:00Z",
  "evaluation_window_ends_at": "2027-01-18T15:00:00Z",
  "proposed_action": "prepare a short workflow assessment",
  "evidence": ["source_receipt_demo_2"]
}
```

After exposure:

```json
{
  "recommendation_id": "rec_demo_17",
  "exposed_at": "2026-12-18T16:00:00Z",
  "decision": "edited",
  "decided_at": "2026-12-18T16:05:00Z",
  "executed_at": "2026-12-18T16:20:00Z",
  "executed_action": "research the workflow before preparing an assessment"
}
```

Outcome receipt:

```json
{
  "recommendation_id": "rec_demo_17",
  "idempotency_key": "calendar:demo_event_8",
  "outcome": "meeting_booked",
  "observed_at": "2026-12-22T14:00:00Z",
  "attribution_confidence": 0.55,
  "evidence": [{"system": "calendar", "event": "demo_event_8"}]
}
```

Attribution confidence is an operating judgment, not proof that the recommendation caused the result.

## Typical versus advanced operation

| Typical | Advanced |
|---|---|
| Save generated answers | Preserve immutable recommendations and evidence |
| Assume generation equals exposure | Record exposure separately |
| Treat missing activity as rejection | Preserve pending and unexposed states |
| Track approvals | Track edits and actual execution |
| Save only wins | Close mature windows with explicit non-events |
| Credit the nearest prior action | Attach evidence and cautious attribution |
| Pool every customer | Enforce tenant-scoped references and policies |
| Overwrite corrected outcomes | Append idempotent correction receipts |
| Retrain immediately | Audit coverage and selection bias first |

## Immediate applications

### Sales recommendations

Track which suggested accounts and next actions were displayed, selected, executed, and followed by replies, meetings, opportunities, or revenue.

### Support and operations

Separate recommended resolutions from those the operator actually used. Record whether the issue resolved inside the declared window.

### Coding agents

Treat proposed fixes as recommendations. Exposure is review, decision is approval or edit, execution is merge or deployment, and outcome is the verified change in system behavior.

### Executive decisions

Record the recommendation, evidence, decision, review date, and eventual result before hindsight changes the narrative.

## Tool/Plugin Opportunity

**Existing operational database plus authorized connectors**

- **Unlocks:** recommendation records can be joined to verified events from a work tracker, calendar, communication system, payment platform, or code repository.
- **Setup:** the database needs stable identifiers, tenant boundaries, idempotency rules, and explicit connector authorization. A new paid analytics product is not required.
- **Concrete use case:** connect an exposed and edited account recommendation to a verified calendar booking while preserving that the relationship is attribution—not proven causation.

Do not ingest unrestricted connector activity. Convert relevant events into typed, source-stamped receipts.

## Practice reps

### Rep 1 — Label historical recommendations

Select ten past recommendations and classify each as unexposed, pending, accepted, edited, rejected, deferred, executed, or outcome observed.

**Pass:** missing activity is never automatically called rejection.

### Rep 2 — Calculate three funnels

For one workflow, calculate exposure rate, execution rate among accepted/edited actions, and mature-window outcome rate.

**Pass:** every rate names its denominator and observation window.

### Rep 3 — Run a real five-record ledger

Before acting on five current recommendations, assign identifiers and outcome windows. Record every state transition and append a sourced outcome or explicit non-event when each window matures.

**Pass:** the final record distinguishes the original recommendation from any edited and executed action.

### Rep 4 — Compare two policies carefully

Compare two recommendation strategies using only exposed cases and mature windows. Identify where exposure or execution differs before interpreting outcome rates.

**Pass:** raw success totals alone cannot determine the winner.

## Retention check

How does this extend counterfactual testing? A successful executed action still does not reveal what would have happened under another action or no action.

How does it extend evidence-chain auditing? The outcome receipt must identify the external observation that supports the label.

How does it extend path-scoped ownership? A recommendation must be explicitly eligible to influence an outcome before it enters the learning denominator.

## Daily challenge

Build a five-row exposure-controlled ledger for one active workflow today. Declare each outcome window before observing results. Record exposure and execution separately.

Do not calculate a success rate until you can identify the exposure, execution, and mature-window denominators.

## Learning ledger

| Field | Status |
|---|---|
| Lesson read | PENDING |
| Practice completed | PENDING |
| Real workflow used | PENDING |
| Evidence reviewed | PENDING |
| Measured improvement | UNVERIFIED |

## Further reading

- [The Selective Labels Problem](https://www.cs.cornell.edu/home/kleinber/kdd17-selective.pdf)
- [Correcting Exposure Bias for Link Recommendation](https://proceedings.mlr.press/v139/gupta21c.html)
- [Optimal and Adaptive Off-policy Evaluation in Contextual Bandits](https://proceedings.mlr.press/v70/wang17a.html)
