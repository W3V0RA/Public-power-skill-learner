# 2026-12-02 | AI Power Skill #36 | Content-Addressed Evaluation Receipts

**Category:** Evaluation, verification, agents, coding agents, and data provenance  
**Core principle:** Bind every evaluation result to the exact source, test bundle, request, response and prior receipt so later reviewers can detect substitution, mutation, deletion and reordering.

## What the capability is

A content-addressed receipt records cryptographic digests of the exact artifacts that produced an evaluation result. It can bind a source revision, harness, test bundle, request, response, result status, observation time and preceding receipt.

For deterministic canonical payload bytes `C(r)`:

\[
h_i=SHA256(C(r_i))
\]

Each later receipt includes `h_(i-1)`. Mutation changes the receipt digest; deletion or reordering breaks chain verification.

The JSON representation must be canonical before hashing. Teams should use a full canonicalization specification or an explicitly documented restricted schema that excludes ambiguous data types.

This is tamper-evident, not tamper-proof. A separately controlled chain-tip checkpoint or signature is needed when an attacker could rewrite the entire evidence store.

## Why it matters

An Artificial Intelligence evaluation normally combines a system revision, adapter, test bundle, execution environment and grader. A score without those bindings cannot distinguish real improvement from test drift or artifact substitution.

Receipts improve:

- reproducibility;
- dispute resolution;
- regression diagnosis;
- privacy-preserving proof;
- safe comparison across runs.

## What makes it non-obvious

- **Hashing only the result is insufficient.** Bind every material input.
- **Canonicalization precedes hashing.** Property order and serialization can change bytes.
- **A hash is not a signature.** It does not prove authorship or executor identity.
- **Integrity is not truth.** Fabricated evidence can also be hashed consistently.
- **Raw evidence may be sensitive.** Store digests in receipts and protect the originals.
- **Deletion detection needs an anchor.** Preserve the expected chain tip elsewhere.
- **Filenames are not content identities.** Identical names can contain different bytes.

## How advanced users apply it differently

| Typical | Advanced |
|---|---|
| Save a screenshot or score | Preserve a verifiable receipt and controlled artifacts |
| Hash only the output | Bind source, harness, test bundle, request and response |
| Use runtime-default JSON serialization | Use a specified canonical representation |
| Put sensitive evidence in the receipt | Store digests and protect raw evidence separately |
| Assume a hash proves authorship | Add authenticated storage or signatures when required |
| Keep unrelated result files | Chain receipts by predecessor, sequence and execution ID |
| Treat verification as proof of quality | Separate integrity, correctness, safety and value |

## Where to use it immediately

- Agent and model benchmark runs.
- Retrieval and recommendation evaluations.
- Sales-message and landing-page experiments.
- Capability-package verification.
- Automation reliability reports.
- Customer case-study evidence packets.

## Tool/Plugin Opportunity

**Option:** GitHub plus ChatGPT Data Analysis.

**Unlocks:** Immutable source revisions, hash calculation, manifest comparison and receipt-chain verification without buying a dedicated evaluation platform.

**Setup:** GitHub connection is required for repository history. SHA-256 is available in standard programming-language libraries. Signing requires a separately designed key-management process.

**Use case:** Bind an agent benchmark result to the exact code revision, adapter, test archive and request/response bytes before sharing a score.

## Practice reps

### Rep 1 — Canonical bytes

Hash two semantically identical JSON objects with different key order, then hash their canonical representations. Explain the difference.

**Status:** PENDING.

### Rep 2 — Privacy-safe schema

Design a receipt for a fictional acquisition experiment. Bind message, audience, query and result versions without including customer data.

**Status:** PENDING.

### Rep 3 — Chained agent receipts

Create three fictional agent-evaluation receipts. Mutate the second response digest and demonstrate the resulting chain failure.

**Status:** PENDING.

## Retention check

This lesson combines evidence-chain auditing, trace-conformance testing and protocol-pure harnesses.

1. Why is a valid receipt not proof of a correct answer?
2. Why bind exact wire bytes instead of a summary?
3. What does a valid chain prove if the test bundle itself was malicious?

Answers: integrity is not correctness; summaries lose protocol fidelity; the chain proves consistent binding, not test trustworthiness.

## Daily challenge

Choose one current experiment or automation claim. Write a seven-field receipt schema binding its source version, evaluator, inputs, outputs, observation time, execution ID and predecessor. Name one separate place where the expected chain tip would be preserved.

## Learning ledger

| Lesson | Practice | Project application | Evidence |
|---|---|---|---|
| #36 Content-Addressed Evaluation Receipts | PENDING | PENDING | No learner evidence submitted |

## Safety note

Receipts do not prove correctness, safety, causality, authorship or business value. Do not commit secrets, personal data or raw customer evidence. Use a trusted external checkpoint or signature when whole-store rewriting is part of the threat model.

**Sequence:** #35 Anytime-Valid E-Process Monitoring → **#36 Content-Addressed Evaluation Receipts**. Next: #37.
