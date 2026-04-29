# nova-neo

This is the working repository for the next iteration of Nova — a personal operating system for human ambition, currently being designed and re-platformed onto a Python / LangGraph core integrated with the existing TypeScript service surface in `nova-api/`.

The code is not yet in this directory. The thinking is. The documents below define what is being built, why, and how the build will proceed. They are meant to be read together; each one stands on the shoulders of the others.

## The documents

| Document | Layer | What it answers |
|---|---|---|
| [`VISION_V1.md`](./VISION_V1.md) | **Soul** | Why this work exists. The convictions and standards beneath every later decision. |
| [`PRD_V1.md`](./PRD_V1.md) | **Product** | What Nova is, who it serves, what it does, and how it feels. The user-facing definition. |
| [`FIVE_PILLARS_V1.md`](./FIVE_PILLARS_V1.md) | **Product** | A standalone, refined treatment of Nova's five core capabilities and how they relate. |
| [`MEMORY_ATLAS_V1.md`](./MEMORY_ATLAS_V1.md) | **Architecture** | What Nova holds about a user's life. The four-tier taxonomy of memory, schemas, and operations. |
| [`SKILLS_V1.md`](./SKILLS_V1.md) | **Architecture** | How Nova grows. The manifest-based skill system, lifecycle, and safety boundaries. |
| [`PROJECT_PLAN_V1.md`](./PROJECT_PLAN_V1.md) | **Engineering** | How V1 is built — Python brain, TypeScript limbs, integration layer, phases, invariants. |
| [`GLOSSARY.md`](./GLOSSARY.md) | **Reference** | Unified terminology used across the documents. |
| [`decisions/`](./decisions/) | **Reference** | Architecture decision records. Major decisions get recorded here as they are made. |
| [`raw_notes.md`](./raw_notes.md) | **Source** | Raw brainstorming notes from the early sessions. Source material; not authoritative. |

## How to read this

The documents form a stack. Each one assumes the ones above it.

```
   VISION_V1            ← the standards
        │
   PRD_V1               ← what the user gets
   FIVE_PILLARS_V1      ← what the five capabilities are, in depth
        │
   MEMORY_ATLAS_V1      ← what the agent holds
   SKILLS_V1            ← how the agent grows
        │
   PROJECT_PLAN_V1      ← how it gets built
        │
   decisions/           ← what gets decided along the way
```

### If you have 10 minutes

Read `VISION_V1.md` (5 min) and either the executive summary plus the five pillars in `PRD_V1.md` (§1, §7) or — for a deeper treatment of just the capabilities — `FIVE_PILLARS_V1.md`.

### If you have 30 minutes

Read all of `VISION_V1.md` and `PRD_V1.md`. Skim `PROJECT_PLAN_V1.md` §1–§4 (the hybrid architecture).

### If you are joining as an engineer

Read in order: `VISION_V1.md`, `PRD_V1.md`, `MEMORY_ATLAS_V1.md`, `SKILLS_V1.md`, `PROJECT_PLAN_V1.md`. Then look at the existing TypeScript codebase in `../nova-api/` and the LangGraph reference pattern in `../advisor-multi-agent/`. Then read the decisions in `decisions/` to understand what has already been resolved.

### If you are joining as a designer or product person

Read `VISION_V1.md` and `PRD_V1.md` carefully. Skim the *user-facing* sections of `MEMORY_ATLAS_V1.md` (§9, §12) and `SKILLS_V1.md` (§5, §6). The engineering plan can wait.

### If you are reviewing a proposed change

Cross-check the change against the convictions in `VISION_V1.md` §II and the invariants in `PROJECT_PLAN_V1.md` §6 and `MEMORY_ATLAS_V1.md` §6. If a change conflicts with either, it requires a recorded decision in `decisions/`.

## How these documents relate to the existing codebase

The current production system lives in `../nova-api/` (TypeScript / NestJS). It is the system of record, the OAuth provider, and the source of the existing Tool Contract v2.

`nova-neo/` is the next iteration: a Python / LangGraph runtime that will eventually host the agent core, with the existing TypeScript layer continuing to serve as the tool gateway and bridges to external providers (Gmail, Calendar, etc.) during a deliberate, phased migration.

The full integration strategy — including the `NovaApiClient`, the `RemoteHandler`, identity propagation, state coherence rules, and migration phases — is documented in `PROJECT_PLAN_V1.md` §3, §10, §16, and §21.

## Status

Every document in this directory is versioned (`_V1` suffix where appropriate). V1 is the *concept-and-architecture* version — substantive enough to drive engineering decisions, but explicit about open questions (`PROJECT_PLAN_V1.md` §24) and deliberate non-goals (`PRD_V1.md` §15).

Code in this repository will follow. The order is deliberate: we name what we are building, then we build it.

## Conventions

- **No comments narrating obvious code.** Comments explain non-obvious intent; they do not paraphrase the line below them.
- **No hype language in documentation.** The voice across these documents is calm, restrained, and specific. New documents follow the same standard.
- **No silent decisions.** Anything that meaningfully changes the architecture is recorded in `decisions/`. The activity log on the build is as important as the activity log on the product.
- **No private documents.** Everything that informs how Nova is built lives here, openly. Raw notes are kept (`raw_notes.md`) so the trail is recoverable.

## Where to ask questions

Open an entry under `decisions/` as a *proposal* (status: proposed) and let the discussion happen there. Decisions are how this project remembers its own thinking.

— last updated: 2026-04-25
