# 2026-12-22 | AI Power Skill #43 | Critical-Path Agent Wave Scheduling

**Category:** Multi-agent coordination; workflow automation; scheduling; structured decisions

**Practice status:** PENDING / UNVERIFIED

## Core idea

Having several agents does not automatically create useful parallelism. Once tasks have been assigned, a coordinator still needs to decide which ready tasks should start together.

Critical-Path Agent Wave Scheduling uses a task dependency graph, effort estimates and resource conflicts to make that decision. It prioritizes the ready task with the longest chain of remaining work, then fills unused worker capacity with tasks that can safely run at the same time.

`validate -> rank -> fill a safe wave -> observe completion -> re-plan`

The generated wave is a plan. It is not permission to send messages, edit production data, deploy code or take another consequential action.

## What the capability is

Represent work as a directed acyclic graph (DAG). Each task contains:

- dependencies that must finish first;
- an estimated duration;
- an assigned worker, when applicable; and
- resources that cannot overlap, such as file paths or one authenticated session.

For each task, calculate the length of its longest remaining successor chain. A ready task with 10 minutes of work followed by 60 minutes downstream is more schedule-critical than an independent 20-minute leaf task.

At each task-completion event, select the highest-criticality ready work that fits the capacity and conflict rules. Repeat until all work is complete.

This approach builds on classic list scheduling for precedence-constrained tasks and on rank-based scheduling research. Its purpose in agent work is not to prove an optimal solution; it is to produce a low-overhead, deterministic and auditable plan.

## Why it matters

Naive agent parallelism creates several recurring failures:

- quick but unimportant work occupies every worker;
- dependent tasks begin before their inputs exist;
- two coding agents modify overlapping directories;
- one specialist is assigned to two simultaneous tasks;
- a static plan remains in force after estimates become wrong; and
- high utilization hides a slow objective completion time.

The key distinction is **resource utilization versus makespan**. Keeping all agents busy can still delay the final result. The schedule should protect the longest chain to completion.

## What makes it non-obvious

### A dependency graph does not allocate capacity

A legal topological order says what may follow what. It does not decide concurrency under a worker limit.

### An assigned agent should not start automatically

Assignment answers who is eligible. Scheduling answers when the attempt belongs in the active wave. Authorization remains a separate decision.

### Shortest-first is not objective-first

Finishing many small tasks feels productive but may leave the bottleneck untouched. Rank work by downstream consequences, not only by local duration.

### Conflicts are broader than dependencies

Two independent tasks can still collide on a directory, an account, a browser session, a database lock or the same human approver. Model those constraints explicitly.

### Re-planning is normal

Duration estimates are hypotheses. Recompute the remaining schedule when a task finishes, fails or changes scope.

### Determinism improves trust

Use an explicit priority order and a stable tie-break. Shuffling input data should not change a schedule when the facts are unchanged.

## Typical versus advanced use

| Typical coordination | Advanced wave scheduling |
|---|---|
| Launch all ready tasks | Launch the highest-criticality safe subset |
| Optimize visible busyness | Optimize objective completion time |
| Ignore shared resources | Declare path, identity and tool conflicts |
| Follow array order | Use ranked priorities and stable tie-breaks |
| Keep one initial plan | Re-plan from observed completions |
| Treat a schedule as permission | Apply authorization and approval separately |
| Claim the best schedule | State that the result is a heuristic |

## A small example

Suppose two workers can execute four tasks:

| Task | Duration | Depends on | Resource |
|---|---:|---|---|
| Source check | 10 | — | `research` |
| Fixture | 20 | — | `tests/demo` |
| Implementation | 30 | Source check | `src/demo` |
| Verification | 15 | Implementation | `src/demo` |

The source check has 55 minutes of remaining chain length. The fixture has only 20. Start both with two workers, but when the source check completes, implementation can start only if its resource does not conflict with active work. Verification waits for implementation and also shares its resource, so it cannot overlap.

## Immediate applications

### Coding

Schedule independent repository work in parallel while serializing ancestor/descendant path scopes. Issue branch or path grants only when a task enters the active wave.

### Research

Prioritize source collection that unlocks analysis and review. Run independent collection tasks in spare capacity.

### Sales operations

Parallelize account research, but keep qualification, compliance review and sending approval in the required order. Treat one outbound identity as a scarce resource.

### Browser workflows

Do not let two tasks compete for one authenticated profile or mutate the same page state simultaneously.

### Founder workflows

Model tasks that require the founder as a constrained resource. This reveals where delegation is blocked by an approval, not by a lack of agents.

## Tool/Plugin Opportunity

**A coding agent with a connected source repository**

- **Unlocks:** current dependency and path evidence, isolated branches, dry-run schedule receipts and exact verification of returned commits.
- **Setup:** requires an authorized repository connection. The scheduling logic itself can be a local script and does not require a new paid service.
- **Concrete use case:** schedule three awarded coding tasks across two workers, prevent overlapping path scopes and test each returned branch independently.

An event or queue platform can later trigger re-planning when work finishes. Add that only after the dry-run contract is tested.

## Practice reps

### Rep 1 — Rank a task graph

Draw six tasks with dependencies and durations. Calculate each longest remaining path and identify the first two-worker wave.

**Pass:** all selected tasks are ready, and the most critical ready task starts.

### Rep 2 — Add conflicts

Give two ready tasks the same directory and two others the same worker. Produce a schedule without overlapping either resource.

**Pass:** the conflict rule—not a fake dependency—explains every delay.

### Rep 3 — Dry-run a real project

Use a current four-to-eight-task objective. Declare dependencies, estimates, assigned workers and resources. Generate the schedule twice with shuffled input.

**Pass:** both results match exactly, and no action is executed.

### Rep 4 — Re-plan from evidence

In an isolated environment, record actual completion times and rebuild the remaining plan after every event.

**Pass:** successors never start early, resources never overlap and the final report separates estimated from measured makespan.

## Retention check

1. How is wave scheduling different from provider bidding? Bidding selects an eligible worker; scheduling allocates start time and concurrent capacity.
2. When should a path lease be granted? When the task is about to start, not when it is merely added to the graph.
3. Why is a schedule not an approval? It describes order and resources, not authority for a consequential action.

## Daily challenge

Create one two-worker dry-run receipt for an active objective today. Include dependencies, duration estimates, longest-remaining-path ranks, resource claims, the first wave and a reason for every task that waits. Shuffle the inputs and confirm the first wave is unchanged.

Do not execute the schedule during this rep.

## Learning ledger

| Evidence | Status |
|---|---|
| Lesson read | PENDING |
| Six-task graph ranked | PENDING |
| Resource conflicts modeled | PENDING |
| Input-order test passed | PENDING |
| Real dry-run completed | PENDING |
| Measured cycle-time improvement | UNVERIFIED |

## Further reading

- [R. L. Graham, “Bounds for Certain Multiprocessing Anomalies,” 1966](https://doi.org/10.1002/j.1538-7305.1966.tb01709.x)
- [H. Topcuoglu, S. Hariri and M.-Y. Wu, “Performance-Effective and Low-Complexity Task Scheduling for Heterogeneous Computing,” 2002](https://doi.org/10.1109/71.993206)
