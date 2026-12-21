# 2026-12-20 | AI Power Skill #42 | Evidence-Bound Contract-Net Dispatch

**Category:** Multi-agent systems; agent routing; coding workflows; structured decisions

**Practice status:** PENDING / UNVERIFIED

## Core idea

When several agents could perform a task, do not automatically choose a favorite model or trust the most persuasive proposal. Announce one bounded task, collect comparable bids, eliminate unsafe or unsupported bids, and choose a winner with a decision rule declared in advance.

This pattern adapts the Contract Net Protocol for modern AI work:

`announce -> bid or refuse -> gate -> compare -> award -> verify`

An award gives one agent a bounded attempt. It does not prove the result is correct and does not grant permission for a consequential action.

## Why it matters

Different agents have different tools, context, cost, latency and reliability. A single default agent can become a hidden bottleneck. It also accumulates more work history simply because it is chosen more often, making future routing increasingly biased toward the same default.

A bid process makes the allocation decision explicit. It can reduce wasted attempts, expose missing requirements and produce a reusable explanation for why a provider was selected.

## The four contracts

| Contract | Purpose |
|---|---|
| Task announcement | Defines scope, acceptance, risk, time, cost and forbidden actions |
| Bid | Declares eligibility, evidence and estimates in a fixed schema |
| Award | Records the deterministic selection and rejection reasons |
| Acceptance | Tests the returned artifact independently |

Keeping these contracts separate prevents a common error: treating “selected” as “authorized” or “correct.”

## What is non-obvious

### Evidence is part of eligibility

A capability label is a claim. A bid should point to verifiable prior outcomes, supported tools, tests or reviewed artifacts relevant to the current task.

### Hard constraints are not preferences

Missing authority, missing capability, excessive risk, scope collision or an impossible deadline makes a bid infeasible. A low price cannot offset these failures.

### Avoid blended-score theater

A weighted sum can let one attractive dimension hide a critical weakness. Use this order instead:

1. reject infeasible bids;
2. remove a bid if another is no worse on every declared objective and better on at least one;
3. compare remaining bids by a written priority order; and
4. use a stable final tie-break.

This is called dominance-aware lexicographic selection. It makes policy visible.

### Input order must not pick the winner

If shuffling a list changes the award, the process is not deterministic. A final tie-break such as an immutable provider identifier prevents accidental order bias.

### No eligible bid is a valid result

If every bid fails, narrow the task, obtain missing evidence, change an explicit constraint or ask a qualified human. Never force an unsafe winner.

## A generic bid schema

```json
{
  "task": {
    "id": "repair-demo",
    "required_capabilities": ["python", "testing"],
    "required_paths": ["src/demo", "tests/demo"],
    "max_risk": 20,
    "max_duration_minutes": 90,
    "max_cost_units": 8
  },
  "bid": {
    "agent": "agent-a",
    "capabilities": ["python", "testing"],
    "capability_evidence": {
      "python": ["reviewed-artifact-7"],
      "testing": ["verified-run-12"]
    },
    "proposed_paths": ["src/demo", "tests/demo"],
    "verified_successes": 2,
    "risk": 8,
    "duration_minutes": 60,
    "cost_units": 4
  }
}
```

Evidence references are verified by the coordinator. Agents do not certify their own success records.

## Typical versus advanced use

| Typical | Advanced |
|---|---|
| Use one default model | Invite bids from currently eligible providers |
| Compare free-form prose | Require one bid schema |
| Trust reputation | Verify task-relevant evidence |
| Use a single weighted score | Gate, prune dominated bids, then rank priorities |
| Let the agent choose scope | Pin exact systems, paths and forbidden actions |
| Give tools immediately | Grant tools only after the award and policy check |
| Accept a completion message | Test the returned artifact independently |
| Retry without a limit | Bound attempts and rebid when facts change |

## Immediate applications

### Coding agents

Announce a small issue with exact files and tests. Require evidence of relevant work, reject overlapping workspace scopes, award one isolated branch and verify the exact returned commit.

### Research

Require source access, freshness, coverage and citation constraints. A fast agent without the required source access is not eligible.

### Sales operations

Separate research, drafting, approval and sending. An agent may bid on drafting without being eligible to execute communication.

### Browser automation

Require the correct authenticated surface, a state-change contract and a rollback path. Visual skill does not override authorization.

### Executive work

Allow a human bid when the task requires judgment or accountability that should not be delegated.

## Tool/Plugin Opportunity

**A connected code repository plus an agent orchestrator**

- **Unlocks:** current artifacts and test receipts can support bids; the winner can receive an isolated branch and bounded workspace; returned commits can be independently checked.
- **Setup:** connect only repositories and agent runners that the operator is authorized to use. No new paid product is required for the bid contract itself.
- **Concrete use case:** invite two coding agents to bid on the same repair, reject a scope collision, choose one deterministic attempt and test its returned branch before acceptance.

The bid selector should remain provider-neutral. Tools may change; the decision contract should not.

## Practice reps

### Rep 1 — Write one task announcement

Convert a vague request into one deliverable, exact scope, acceptance tests, forbidden actions, constraints and eligibility evidence.

**Pass:** independent reviewers can agree whether a bid is feasible.

### Rep 2 — Compare three bids

Create three fictional bids. Reject one by a hard gate. Identify dominated bids and choose among the frontier using a fixed priority order.

**Pass:** shuffling the bids does not change the award.

### Rep 3 — Run a bid-only real exercise

For one active project task, request the same structured bid from two eligible agents. Verify evidence and create an award receipt, but do not authorize execution.

**Pass:** every accepted claim has evidence and every rejection has a machine-readable reason.

### Rep 4 — End-to-end coding handoff

Award one coding task, issue an isolated path scope, collect the exact branch head and independently run the acceptance tests.

**Pass:** award, authorization and acceptance remain separate receipts.

## Retention check

How does this differ from a capability graph? The graph identifies relevant capabilities and dependencies; bidding chooses among available providers for one bounded task.

Why is an award not an approval? Comparative eligibility does not confer authority for an external or irreversible action.

How does it extend path-leased worktrees? Bidding chooses the agent; a path lease then protects its repository scope.

## Daily challenge

Run one bid-only dispatch today. Write a task contract, collect two structured bids, verify the references and produce an award or `no_eligible_bid` result.

Do not authorize execution during this first rep. Practice the allocation decision itself.

## Learning ledger

| Field | Status |
|---|---|
| Lesson read | PENDING |
| Bid contract written | PENDING |
| Two bids compared | PENDING |
| Evidence verified | PENDING |
| Real task dispatched | PENDING |
| Measured improvement | UNVERIFIED |

## Further reading

- [FIPA Contract Net Interaction Protocol Specification](https://www.eecis.udel.edu/~decker/courses/886f04/pubs/FIPA-ips.pdf#page=27)
- [The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver](https://www.reidgsmith.com/The_Contract_Net_Protocol_Dec-1980.pdf)
