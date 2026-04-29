# Decisions (ADRs)

This folder holds **Architecture Decision Records** for `nova-neo`. Every meaningful architectural decision is recorded here as a small, dated, versioned document so the project's reasoning is recoverable months and years later.

Decisions belong here when they:

- Change the contract between two parts of the system (e.g. how Python talks to TypeScript).
- Change a memory or skill schema.
- Cross an invariant from `PROJECT_PLAN_V1.md` §6 or `MEMORY_ATLAS_V1.md` §6 (or argue for relaxing one).
- Settle a question listed as open in `PROJECT_PLAN_V1.md` §24.
- Introduce a new dependency, language, or storage layer.
- Choose between two approaches with meaningful long-term consequences.

Decisions do *not* belong here when they:

- Are routine implementation choices that any reasonable engineer would make the same way.
- Are tactical and short-lived (e.g. "we'll use this library for now and revisit").
- Belong in a code comment instead.

The bar is roughly: *"would a person joining the project six months from now want to know why this was done?"* If yes, write an ADR.

## How to write one

1. Copy `0000-template.md` to a new file with the next available number and a short kebab-case slug. Examples:
   - `0001-python-langgraph-as-agent-core.md`
   - `0002-skill-manifest-schema-v1.md`
   - `0003-mongo-as-source-of-truth-for-atlas.md`
2. Fill in the sections.
3. Set status to **`proposed`**.
4. Open it for discussion. (PR, comment thread, or in-person — whatever the team uses; the document is the record either way.)
5. Once accepted, change status to **`accepted`** and date the acceptance.
6. If a later decision overturns this one, change status to **`superseded`** and link forward to the replacement. Do not delete the file.

## Numbering and naming

- ADRs are numbered sequentially, starting at `0001`. Numbers are never reused.
- File names use the form `NNNN-short-kebab-slug.md`.
- An ADR's number is permanent. Its slug should not change once accepted.

## Status values

| Status | Meaning |
|---|---|
| `proposed` | Drafted; under discussion. Not yet authoritative. |
| `accepted` | Decided. Authoritative until superseded. |
| `rejected` | Considered and not adopted. Kept for the record so the option is not re-opened without new information. |
| `superseded` | Was once authoritative; replaced by a later ADR. Links forward. |
| `deprecated` | No longer applies (the underlying context has changed) but is kept for history. |

## Index

A running index lives in `index.md` (auto-maintained or hand-edited; the canonical list of ADRs by number, status, and title). The folder listing itself also serves as an index for now.

## What an ADR is *not*

- It is not a design doc. Design docs describe *what we're building*; ADRs describe *the choice we made between alternatives*.
- It is not a tutorial. ADRs assume the reader knows the project; they explain *why this and not that*.
- It is not a place to vent. ADRs are calm, specific, and forward-useful. The voice in `VISION_V1.md` and `PRD_V1.md` applies here too.

## A note on changing accepted decisions

An accepted ADR is not immutable, but it has earned weight. To change it:

1. Write a new ADR that supersedes it.
2. Reference the prior ADR by number.
3. Explain *what new information or context* makes the change correct.
4. Mark the old ADR as `superseded` and link forward.

This pattern keeps the project's reasoning honest. Decisions can be revised, but the revision must show its work.

— last updated: 2026-04-25
