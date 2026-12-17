# 2026-12-16 | AI Power Skill #40 | Path-Leased Worktrees for Multi-Agent Coding

**Category:** Coding agents; multi-agent systems; verification and guardrails

**Practice status:** PENDING / UNVERIFIED until the learner supplies evidence.

## The capability

Path-Leased Worktrees let several coding agents work on one repository without sharing a mutable folder or silently claiming the same code.

The coordinator pins one base commit, creates one branch and one Git worktree per agent, and grants each agent a time-bounded claim over explicit repository paths. Before dispatch, a validator compares those claims with Git's actual worktree inventory and rejects duplicate branches, duplicate worktrees, expired claims, wrong branch bindings, unlocked worktrees and overlapping path scopes.

```json
{
  "agent": "backend-agent",
  "branch": "refs/heads/agent/backend",
  "worktree": "/home/operator/worktrees/backend",
  "paths": ["src/backend"],
  "expires_at": "2026-12-17T02:00:00Z"
}
```

The principle is: **delegate ownership of bounded repository state, not merely tasks described in prose.**

Git supports multiple linked worktrees and provides stable `--porcelain -z` output for machine parsing. A worktree lock protects its administrative record from pruning, movement or deletion; it is not a filesystem security boundary. [Git worktree documentation](https://git-scm.com/docs/git-worktree)

## Why it matters

Several agents in one terminal are not automatically a team. Without state isolation, they can edit the same files, combine unrelated commits, test different revisions or overwrite uncommitted work.

Worktrees isolate physical directories. Path leases add logical ownership. Exact base commits make results comparable. Expiration prevents abandoned claims from blocking work forever.

## What makes it non-obvious

A branch alone does not isolate the working directory or index. A worktree alone does not prove logical ownership. A Git worktree lock does not prevent another authorized process from editing files.

Reliable coordination uses four layers:

1. One worktree per agent.
2. One branch per agent from one exact commit.
3. Explicit, non-overlapping path claims with expiry.
4. Ordered integration and combined testing on the current target head.

Git's `merge-tree --write-tree` can simulate a three-way merge without touching the index or working tree, but conflict-free merging still does not prove behavioral compatibility. [Git merge-tree documentation](https://git-scm.com/docs/git-merge-tree)

## How advanced users apply it differently

| Typical use | Advanced use |
|---|---|
| Several agents share one checkout | Each agent gets a linked worktree |
| Agents are told not to collide | Path claims are validated before dispatch |
| Work begins from “latest” | The dispatch wave records one full base commit |
| Worktrees are left unlocked | Lock reasons bind each worktree to an agent and run |
| Assignments stay open indefinitely | Claims carry timezone-aware expiry |
| First finisher merges first | Integration order is chosen from current evidence |
| A clean merge is considered complete | Combined tests and policy checks run on the exact integrated head |

Dependency locks, migrations, generated clients, shared schemas and continuous-integration configuration are choke points. Keep them coordinator-owned unless a task explicitly leases them.

## Practical coordination contract

Before dispatch, record:

- exact base commit;
- unique agent, branch and absolute worktree path;
- normalized repository-relative path scopes;
- expiration with timezone;
- lock reason naming the agent;
- acceptance tests and return evidence; and
- coordinator ownership of merge, approval and rollback.

After return, require:

- exact branch head;
- changed paths;
- tests actually run;
- failures and skipped checks;
- evidence produced; and
- any uncommitted changes.

## Immediate applications

### Multi-agent command-line session

Use one coordinator terminal and separate linked worktrees for backend implementation, frontend work and test or documentation work. Select roles from the actual task rather than permanently ranking models.

### Product repository

Lease narrow feature paths while keeping lockfiles, migrations and cross-service contracts with one integration owner.

### Small company operations

Use the pattern when application code, automation configuration and evaluation fixtures are naturally separable. Do not add multi-agent overhead to a tiny edit.

## Tool/Plugin Opportunity

**Git worktrees** require no paid software. They share one repository's object database while providing isolated working directories.

**GitHub integration** can provide remote branch, pull-request, workflow and commit evidence after workers finish. It cannot observe uncommitted local changes.

**Setup:** install Git and each coding agent's command-line interface. Containers are optional and unrelated to worktree isolation.

## Practice reps

### Rep 1 — Two isolated worktrees

Create two branches and worktrees from the same commit. Lock both with reasons naming their agents.

**Pass:** the NUL-delimited porcelain inventory shows distinct paths and branches with the same base.

### Rep 2 — Collision rejection

Claim `src/backend` for one agent and `src/backend/api.py` for another.

**Pass:** validation rejects dispatch before edits begin.

### Rep 3 — Real small change

Split one low-risk repository change between two agents. Keep shared lockfiles coordinator-owned.

**Pass:** both returns remain in scope and independently reviewable.

### Rep 4 — Integration capstone

Combine schema-first assignments, quarantined worker returns and state-delta evidence. After integrating one branch, revalidate every remaining candidate against the new target head.

**Pass:** every accepted result has an owner, exact source, tests and rollback path.

## Retention check

Why quarantine a worker return? Because an agent's completion statement does not prove scope compliance, evidence quality or integration authority.

Where does idempotency apply? A retry must detect existing branches, worktrees and claims before creating duplicates.

## Today's challenge

Create two locked worktrees from one exact commit in a disposable repository. Validate non-overlapping claims, then introduce an ancestor/descendant collision and capture the expected rejection. Do not permit edits until the negative control fails closed.

## Learning ledger

| Date | Capability | Practice | Evidence | Status |
|---|---|---|---|---|
| 2026-12-16 | Path-Leased Worktrees | Not yet performed | None supplied | PENDING |

## Sources

- [Git worktree documentation](https://git-scm.com/docs/git-worktree)
- [Git merge-tree documentation](https://git-scm.com/docs/git-merge-tree)
