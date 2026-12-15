# 2026-12-14 | AI Power Skill #39 | Atomic Memory Distillation with Expiry

**Category:** Memory and knowledge systems; context engineering

**Learning status:** PENDING until a learner completes the exercises with evidence.

## What the capability is

Atomic Memory Distillation with Expiry converts long conversations or project logs into small, independently maintainable memory records. Each record contains one claim, the scope where it applies, a source, a validity or review date, a status, and a way to supersede or delete it.

The goal is not to remember everything. It is to preserve raw evidence and promote only the few claims that will improve later decisions.

```json
{
  "subject_scope": "product:fictional-app/offer:starter",
  "kind": "semantic",
  "claim": "The starter offer includes diagnosis but not implementation.",
  "source_refs": ["decision:2026-12-14"],
  "valid_from": "2026-12-14",
  "review_on": "2027-01-15",
  "confidence": "confirmed",
  "status": "active",
  "supersedes": null,
  "access_class": "internal"
}
```

Three memory types should remain distinct:

- **Episodic:** what happened in a particular event or run.
- **Semantic:** a reusable fact distilled from evidence.
- **Procedural:** an instruction or rule for future behavior.

The core principle is: **keep the evidence, store one claim per memory, and make forgetting explicit.**

## Why it matters

Narrative summaries grow stale as projects change. They can mix facts, guesses, instructions, and sensitive details into one blob. Similarity search may retrieve that blob even when only one sentence is current.

Atomic records improve correction, retrieval, privacy review, and evaluation. An expired price can be retired without deleting a stable product boundary. A contradictory decision can supersede one claim without rewriting an entire profile. A failed automation run can remain episodic evidence without becoming a permanent rule.

The current LangGraph memory guide distinguishes short-term, thread-scoped state from long-term memory across threads. It also separates semantic facts, episodic experiences, and procedural instructions, and notes that long histories can distract models while increasing latency and cost. [LangGraph Memory Overview](https://docs.langchain.com/oss/python/concepts/memory)

## What makes it non-obvious

Memory quality is mostly a **write-policy** problem, not an embedding problem.

A vector store can retrieve similar text. It does not know whether the text is authorized, current, correctly scoped, user-confirmed, or contradicted by a later decision. The advanced step is to govern promotion from raw evidence to durable memory.

Use this flow:

1. Retain the raw event as evidence.
2. Extract candidate claims.
3. Split combined claims into atomic records.
4. Reject secrets, one-off chatter, and data that can be safely recomputed.
5. Add scope, source, validity, review timing, and access class.
6. Compare with active memories in the same scope.
7. Activate, quarantine, supersede, or expire; never silently overwrite.

## How advanced users work differently

| Typical approach | Advanced approach |
|---|---|
| Save a full summary | Save atomic claims linked to raw evidence |
| Retrieve by similarity only | Filter by scope, status, access, and validity first |
| Overwrite an old statement | Record explicit supersession and retain both sources |
| Keep preferences forever | Add review timing based on how quickly the fact changes |
| Mix facts and instructions | Separate semantic, episodic, and procedural records |
| Optimize for recall alone | Track stale, conflicting, and false-memory rates |

## A promotion contract

A candidate becomes active only if it is:

- reusable in a later task;
- atomic, with one truth condition;
- grounded in an inspectable source;
- scoped to the correct user, project, account, or workflow;
- time-bounded by a review date or a documented stability reason;
- free of secrets and unnecessary personal data;
- checked against active memories in the same scope; and
- authorized for storage and future retrieval.

A useful decision rule is:

\[
\text{promotion value} = \text{future reuse} \times \text{decision impact} - \text{staleness risk} - \text{privacy cost}
\]

When the negative terms cannot be controlled, leave the item as evidence or discard the candidate.

## Where to use it immediately

- **Sales:** keep qualification rules and offer boundaries separate from volatile budget or timing claims.
- **Product work:** remember approved decisions while preserving the experiments that produced them.
- **Research:** store a conclusion separately from its sources and review it when the source becomes stale.
- **Automation:** treat run results as episodic evidence; promote a procedural rule only after review.
- **Personal productivity:** end a work session with at most five candidate memories rather than another long recap.

## Tool/Plugin Opportunity

A structured notes database such as Notion can hold fields for scope, claim, source, status, review date, and supersession. It requires an account connection and permission to the selected workspace or page. A concrete generic use case is an approved-offer ledger that lets a sales assistant retrieve current boundaries while excluding expired pricing.

A searchable file library can retain the source decision records. It is an evidence layer, not an automatic truth engine; expiry and contradiction handling still require an explicit policy.

## Practice reps

### Rep 1 — Atomize one summary

Take a fictional meeting summary and extract no more than five claims. Give each a subject scope, source, kind, review date, and status. Split any claim containing two independent facts.

**Pass condition:** one claim can be invalidated without editing another.

### Rep 2 — Process a contradiction

Start with an active memory: “The starter plan includes setup.” Add a later approved decision: “The starter plan is advisory only.” Preserve both sources, supersede the first memory, and activate the second.

**Pass condition:** current retrieval returns only the active claim, while an audit reconstructs the change.

### Rep 3 — Apply it to a real project

Extract ten candidate memories from a project you are authorized to use. Promote at most four. Include one stable boundary, one volatile fact with a near review date, one quarantined inference, and one rejected candidate with a reason.

**Pass condition:** every active record is sourced, scoped, non-secret, and reviewable.

### Rep 4 — Retrieval capstone

Create a test set containing a current memory, an expired memory, a contradiction, and an unrelated cross-project record. Ask four operational questions.

**Pass condition:** the system answers from current in-scope records, abstains when evidence is insufficient, and cites a source for every answer.

## Retention check

Why is a single `updated_at` timestamp insufficient? It does not distinguish when a fact was true from when the system learned or recorded it. Use validity, review timing, and supersession to preserve that difference.

After an external action, should an agent write “done” into permanent memory? No. First retain the observed state change and receipt as episodic evidence. Promote a durable claim only through the memory policy.

## Today’s challenge

In 30 minutes, build a seven-row ledger for one project: three active atomic memories, one volatile memory with a review date, one quarantined inference, one superseded claim, and one rejected candidate. Link each non-rejected row to evidence. Keep project-specific records private.

## Project Application Template

Record the following in your own private workspace:

- **Baseline:** what memory source exists today and what errors it causes.
- **Smallest change:** one promotion schema and one retrieval filter.
- **Negative controls:** expired, contradictory, unrelated-scope, and secret-bearing candidates.
- **Verification:** current in-scope retrieval succeeds; all four negative controls fail closed.
- **Outcome:** measured result or UNVERIFIED; do not substitute publication for use.
- **Next step:** one dependency-safe improvement and the evidence that will mark it complete.

## Learning Ledger

| Date | Skill | Practice | Evidence | Status | Next step |
|---|---|---|---|---|---|
| 2026-12-14 | Atomic Memory Distillation with Expiry | Not yet completed | None supplied | PENDING | Complete Rep 1 with fictional data |

## Sources

- [LangGraph Memory Overview](https://docs.langchain.com/oss/python/concepts/memory)
- [mypy Type Narrowing](https://mypy.readthedocs.io/en/latest/type_narrowing.html)
- [SQLAlchemy Class Mapping API](https://docs.sqlalchemy.org/en/20/orm/mapping_api.html)

## License note

This lesson is original reusable educational material intended for the repository's MIT-licensed public edition. It includes no private learner record or private project history.
