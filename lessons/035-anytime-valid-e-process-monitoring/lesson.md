# 2026-11-30 | AI Power Skill #35 | Anytime-Valid E-Process Monitoring

**Category:** Evaluation, verification, data analysis, and automation  
**Core principle:** When results may be inspected repeatedly, use time-uniform evidence designed for optional stopping instead of repeatedly applying a fixed-horizon test.

## What the capability is

An **e-value** is nonnegative evidence whose expected value under a null hypothesis is at most one. An **e-process** accumulates that evidence sequentially. If it begins at one, the rule

\[
E_t \ge 1/\alpha
\]

controls the probability of ever crossing the threshold under the null by `alpha`, subject to the method's assumptions. At `alpha = 0.05`, the threshold is 20.

For a simple Bernoulli viability test, define a non-viable-rate boundary `p0`, a precommitted worthwhile alternative `p1 > p0`, and independent outcomes `x_i` equal to 1 for success and 0 for completed non-success. The next evidence multiplier is:

\[
e_i=\left(\frac{p_1}{p_0}\right)^{x_i}
\left(\frac{1-p_1}{1-p_0}\right)^{1-x_i}
\]

The cumulative process is `E_n = product(e_i)`. At `p = p0`, the expected multiplier is one; below that boundary it is at most one. A compatible anytime p-value is `min(1, 1 / max(E_t))`.

## Why it matters

Real teams inspect results repeatedly. They refresh dashboards, discuss promising changes, and stop or extend experiments based on what they see. Ordinary fixed-horizon tests do not generally preserve their false-positive interpretation under unlimited peeking.

Anytime-valid monitoring enables:

- repeated review under one evidence contract;
- earlier valid review when evidence is strong;
- explicit threshold and first-crossing receipts;
- safer scheduled monitoring without treating every refresh as a new test.

## What makes it non-obvious

**An e-value is not a probability.** `E = 20` is not a 95% probability that the alternative is true.

**Optional stopping is not optional metric selection.** Choosing whichever of many metrics crosses first requires separate multiplicity control.

**The alternative affects evidence growth.** A poor `p1` can make a valid process slow; it does not make `p1` a forecast.

**Non-crossing does not prove failure.** A positive threshold that has not been crossed is not a futility decision.

**Delayed outcomes create bias.** Do not include units whose observation windows are incomplete.

**Independence must be operationally real.** Repeated actions by one buyer or account are not necessarily independent observations.

**Crossing history matters.** Terminal evidence may fall after an earlier crossing, so retain the running maximum and first-crossing index.

## How advanced users apply it differently

| Typical | Advanced |
|---|---|
| Recalculate a fixed-horizon p-value daily | Maintain one precommitted e-process |
| Select the best-looking metric | Freeze the primary outcome and multiplicity policy |
| Treat events as independent | Deduplicate by the real decision unit |
| Include unfinished outcomes inconsistently | Require completed observation windows |
| Adjust the baseline after viewing results | Version the null, alternative, and threshold first |
| Report only the latest value | Preserve current evidence, running maximum, and first crossing |
| Launch automatically on crossing | Require separate economic, safety, and approval gates |

## Where to use it immediately

- Lead-generation or signup viability monitoring.
- Sales workflow conversion rates across independent accounts.
- Agent task-success or human-review acceptance rates.
- Recommendation or retrieval acceptance monitoring.
- Automation reliability across independent scheduled runs.

Define the outcome so higher is better. Monitoring a harmful-event rate below a ceiling requires an appropriate lower-tail construction or complementary guardrail.

## Tool/Plugin Opportunity

**Option:** GitHub Actions plus ChatGPT Data Analysis.

**Unlocks:** deterministic policy and integrity checks, evidence-path visualization, and negative controls without purchasing an experimentation platform.

**Setup:** GitHub connection is required for repository automation. A sanitized outcome file is sufficient for analysis; never commit personal or customer records.

**Use case:** Monitor whether one acquisition message clears a precommitted viability floor while allowing repeated review. Threshold crossing opens human review—it does not launch the message automatically.

## Practice reps

### Rep 1 — Calculate multipliers

Using fictional `p0 = 0.10` and `p1 = 0.30`, calculate the success and failure multipliers. Verify their expected value at `p0` is one.

**Status:** PENDING.

### Rep 2 — Compare monitoring policies

Contrast daily fixed-horizon testing with one e-process stopped at `E_t >= 20`. Identify which offers time-uniform control and list its remaining assumptions.

**Status:** PENDING.

### Rep 3 — Draft a viability contract

Specify the primary Boolean outcome, independent unit, completed observation window, `p0`, `p1`, `alpha`, exclusions, and deviation procedure for one real workflow. Mark unsupported values `UNVERIFIED` rather than inventing them.

**Status:** PENDING.

## Retention check

This lesson combines precommitted evidence gates, as-of evaluation, and minimum-detectable-effect planning.

1. Why must the policy be frozen before observations?
2. Why must outcomes be known by the reporting cutoff?
3. Does anytime validity eliminate evidence-volume planning?

Answers: post-hoc selection invalidates the interpretation; future-known outcomes create leakage; anytime validity protects repeated review but does not guarantee useful power.

## Daily challenge

Write a five-line monitoring contract containing the independent unit, Boolean outcome, completed observation window, `p0`/`p1`/`alpha`, and permitted action at crossing. The action should be **review**, not automatic launch.

## Learning ledger

| Lesson | Practice | Project application | Evidence |
|---|---|---|---|
| #35 Anytime-Valid E-Process Monitoring | PENDING | PENDING | No learner evidence submitted |

## Safety note

Start analysis-only. A threshold does not prove business value, safety, causality, or superiority. Do not change traffic, contact users, publish content, spend money, or mutate production based solely on an e-value. Preserve privacy, policy versions, deviations, and first-crossing receipts.

**Sequence:** #34 Rank-Biased Retrieval Drift Gates → **#35 Anytime-Valid E-Process Monitoring**. Next: #36.
