# 2026-12-12 | AI Power Skill #38 | State-Delta Contracts for Browser Agents

**Category:** Browser/computer-use workflows; verification and guardrails  
**Core principle:** A browser agent succeeds only when an independently verified, predeclared state transition occurred and forbidden state changes did not.

## What it is

A state-delta contract specifies one browser-mediated operation before the first click. It defines:

- exact account, workspace, record and environment;
- canonical before-state;
- preconditions;
- allowed field or object changes;
- forbidden changes;
- the external commit boundary;
- an independent verification channel;
- an idempotency rule for safe retries;
- rollback and evidence requirements.

The browser is the **action plane**. A fresh record read, audit log, application programming interface (API), second session or durable event is the **verification plane**.

## Why it matters

Browser automation can appear successful while it edits the wrong record, saves only client-side state, retries a committed action, changes dependent defaults or crosses a send, purchase, permission or deployment boundary. A success message proves that the interface reacted; it does not prove durable business state.

State-delta contracts separate three questions:

1. Did the interface respond?
2. Did the canonical system change?
3. Did only the authorized state change?

## What makes it non-obvious

- A “Saved” banner may reflect optimistic or queued state.
- Reading the same Document Object Model element after a click is weak verification.
- A completed network request can still carry an error response.
- Authentication context includes tenant, role and environment, not just a URL.
- Checking the intended field does not prove other high-risk fields stayed unchanged.
- A timeout requires canonical reconciliation before retrying.

Playwright supports network-event inspection and API-based validation of server-side postconditions after browser actions. Its retrying web assertions can wait for a real expected condition rather than relying on fixed sleeps.

## Advanced versus typical use

| Typical automation | Advanced state-delta workflow |
|---|---|
| Replay recorded clicks | Bind target, preconditions and commit boundary |
| Trust a success banner | Read canonical state independently |
| Retry after a timeout | Reconcile state before retrying |
| Verify one field | Assert forbidden fields and duplicates are absent |
| Reuse any signed-in session | Bind actor, tenant, role and environment |
| Store screenshots only | Store stable IDs and before/after values |
| Let the agent click Send or Buy | Stop unless that exact commitment is authorized |

## Immediate applications

- Draft a customer follow-up without sending it.
- Update a test CRM record and verify owner, stage, source and duplicate absence.
- Change a booking setting and verify the public schedule from a separate session.
- Run a marketplace search while proving no acquisition or payment occurred.
- Test an administration workflow while keeping permissions and production deployment unchanged.

## Tool/Plugin Opportunity

**Option:** A supervised browser-control connector or Playwright in an existing repository.

**Unlocks:** Real interface actions, causal network inspection, retrying user-interface assertions and server-side postcondition checks.

**Setup:** Browser control requires the relevant signed-in account. Playwright requires a safe test account or disposable environment. Neither grants authorization for messages, spending, permissions or production deployment.

**Example:** Click a test application’s “Update” control, bind the click to its response, then query the record through a read-only API and assert that unrelated fields did not change.

## Practice reps

1. Convert “change the notification setting” into a contract with one allowed and five forbidden deltas.
2. Design a follow-up workflow that can save a draft but fails if a sent timestamp exists.
3. For a test-only marketplace search, verify tenant, correlation, results and the absence of acquisition, entitlement, payment and execution records.

All practice remains **PENDING** until objective evidence is recorded.

## Retention check

Connect this lesson to evidence-bound approvals: which moment requires the approval?

**Answer:** The external commit boundary—the send, purchase, permission, deployment or other consequential state transition—not the earlier navigation or draft preparation.

## Daily challenge

Choose one repeated browser task. Before opening the interface, write a one-page state-delta contract with target, before-state, allowed delta, five forbidden deltas, verifier, retry rule and rollback. Run it only in dry-run or draft mode. Mark it VERIFIED only if someone else can determine the outcome from the receipt without watching the session.

## Public learner ledger

| Lesson | Practice | Project application |
|---|---|---|
| #38 State-Delta Contracts for Browser Agents | PENDING | PENDING / UNVERIFIED |

Publication does not prove practice, retention or business impact.

