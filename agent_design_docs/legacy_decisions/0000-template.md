# NNNN. <Short, declarative title>

- **Status:** proposed
- **Date:** YYYY-MM-DD
- **Deciders:** <names or roles>
- **Supersedes:** — (or `NNNN. <title>` if this replaces a prior ADR)
- **Superseded by:** — (filled in if/when this ADR is replaced)

---

## Context

What is the situation that requires a decision? Be specific. State what is true today, what is changing, and what constraint is forcing the choice.

A good context section is two or three short paragraphs. It should make a future reader nod and say "yes, I understand why a decision was needed here."

## Decision

State the decision in a single, plain sentence. Then expand into 2–6 bullets that describe what the decision *concretely* means — what changes, what stays, what the contract is.

> *Example:* We will use MongoDB (via Beanie ODM on the Python side) as the source of truth for all Python-owned Memory Atlas collections, with the filesystem export defined in `MEMORY_ATLAS_V1.md` §7.2 serving as a read-only mirror.
>
> - Python-owned collections in Tier 1, 2, and parts of 3/4 are stored in Mongo.
> - The filesystem mirror is rebuilt from Mongo, never written directly.
> - The search index is treated as cache; Mongo always wins on disagreement.

## Alternatives considered

List the options that were on the table. For each, say why it was *not* chosen. The point is not to bury other options — it is to record that they were genuinely considered.

- **Alternative A — <name>.** What it would have been. Why it was not chosen.
- **Alternative B — <name>.** What it would have been. Why it was not chosen.
- **Alternative C — Do nothing.** What that would mean. Why it was not chosen.

Always include "do nothing" as an alternative when there is a reasonable version of it. Sometimes the right decision is to defer.

## Consequences

What does this decision *cost* or *enable*? Be honest about both directions.

**Positive consequences.**
- ...
- ...

**Negative consequences / accepted tradeoffs.**
- ...
- ...

**Reversibility.** Is this decision easy or hard to reverse later? Note here.

## Affected documents

Which documents in the project need to be updated to reflect this decision? List them by path. (Update them in the same change as accepting the ADR.)

- [ ] `PROJECT_PLAN_V1.md` §X
- [ ] `MEMORY_ATLAS_V1.md` §Y
- [ ] `GLOSSARY.md` (new term, if any)
- [ ] ...

## Open questions

If the decision settles the main question but leaves smaller ones open, note them here so they don't get lost.

- ...
- ...

## References

- Links to relevant documents, prior ADRs, external specs, prior art, or discussions.
- ...

---

*To use this template: copy to `NNNN-<slug>.md` where NNNN is the next sequential number, fill in the sections, and submit for review. See `decisions/README.md` for details.*
