# 2026-12-04 | AI Power Skill #37 | Blast-Radius-Constrained Dependency Remediation

**Category:** Coding agents; verification and guardrails  
**Core principle:** Do not ask an AI coding agent to “fix every vulnerability.” Give it a contract that permits one known dependency movement and rejects unrelated package churn.

## What it is

Blast-radius-constrained dependency remediation removes a known vulnerable package version while preserving the rest of the dependency graph.

The contract names:

- advisory;
- vulnerable and first fixed versions;
- direct or transitive parent;
- every affected lockfile;
- files the agent may change;
- forbidden changes;
- package-scoped solver command;
- audit, compatibility and regression gates;
- rollback and merge policy.

A patch is eligible only when the target reaches the fixed version, changed files stay within the allowed set, unrelated packages do not move and exact-head validation passes.

## Why it matters

Broad dependency-refresh prompts can make a scanner green while introducing dozens of unreviewed changes. A narrow patch is easier to inspect, test and reverse. It also prevents an AI agent from suppressing an audit, changing constraints or refreshing unrelated packages merely to satisfy the visible check.

## What makes it non-obvious

- The newest version is not always necessary; prefer the smallest compatible fixed release.
- A transitive package may exist in several runtime lockfiles.
- Official solver output and registry metadata are stronger evidence than hand-edited hashes.
- A clean audit does not prove runtime compatibility.
- Ignoring an advisory is a reviewed risk decision, not a coding shortcut.
- Remote exact-head checks matter because local and reviewed bytes can differ.

## Advanced versus typical use

| Typical | Advanced |
|---|---|
| Upgrade everything | Move one package to the fixed floor |
| Edit the first lockfile found | Enumerate all runtime boundaries |
| Trust a suggested command | Verify constraints, registry metadata and solver output |
| Accept large generated diffs | Precommit a file and package-change budget |
| Suppress the warning | Require separate, expiring exception evidence |
| Stop after the audit passes | Run compatibility and regression checks |
| Merge after local tests | Require exact-head remote validation |

## Immediate applications

- Secure agent runtimes without broad SDK movement.
- Keep marketplace services and application locks aligned.
- Upgrade provider SDKs while preserving tool-call behavior.
- Repair website dependencies without changing production behavior.
- Keep automation connectors pinned and schema-compatible.

## Tool/Plugin Opportunity

**Option:** GitHub, uv and pip-audit.

**Unlocks:** Immutable diffs and CI evidence, package-scoped lock updates and known-vulnerability checking.

**Setup:** Requires a connected GitHub repository and the two command-line tools. No paid service is inherently required.

**Example:** Open a two-lockfile patch that moves one transitive package to its first fixed version and rejects unrelated dependency movement.

## Practice reps

1. Write a ten-line remediation contract for a fictional vulnerable package.
2. Compare a one-package lock diff with a 20-package refresh and classify their evidence requirements.
3. Trace one transitive package across two services, then define audit, compatibility and rollback checks.

All practice remains **PENDING** until objective evidence is supplied.

## Retention check

Connect this to content-addressed receipts: why hash both the updated lockfile and audit output?

**Answer:** The hashes bind the security claim to the exact dependency graph and audit evidence that were reviewed.

## Daily challenge

Choose one real dependency alert. Record its advisory, fixed floor, parent, affected locks, allowed files, forbidden changes, solver command, negative control and exact-head merge gate before editing anything.

## Public learner ledger

| Lesson | Practice | Project application |
|---|---|---|
| #37 | PENDING | PENDING |

The public lesson is educational. It does not claim that any learner completed the exercise or repaired a production system.

**Sequence:** #36 Content-Addressed Evaluation Receipts → **#37 Blast-Radius-Constrained Dependency Remediation**. Next is #38 unless a newer verified lesson exists.
