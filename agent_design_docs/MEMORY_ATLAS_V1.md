# Nova — The Memory Atlas

**Version:** 1.0 (concept · draft)
**Companion to:** `VISION_V1.md` · `PRD_V1.md` · `PROJECT_PLAN_V1.md`
**Scope:** This document defines *what Nova holds about a user's life* — the conceptual taxonomy of memory, the schemas that give it shape, and the operations that read, write, and maintain it. It is storage-agnostic. The taxonomy here is the contract; the V1 implementation is documented separately in `PROJECT_PLAN_V1.md`.

---

## 1. Why a Memory Atlas

Nova's defining promise — *the preservation of thought, the second brain, the cognitive buffer* — collapses if memory is implemented as a flat blob. A useful memory has *structure*. Not because the user must see the structure, but because Nova must traverse it. The same way a programmer's effectiveness depends on a well-named codebase, Nova's effectiveness depends on a well-named, well-shaped memory.

The Memory Atlas is that shape. It is the answer to four questions:

1. **What kinds of things does Nova remember?** (the taxonomy)
2. **What does each kind look like?** (the schema)
3. **How does information get in, get refined, and get retrieved?** (the operations)
4. **What is sacred about each kind, and what is mutable?** (the invariants)

The Atlas is a *contract* — a stable, versioned agreement about how memory is organized. It is the layer beneath every capability, every surface, and every interaction Nova has with the user.

---

## 2. The four tiers

Memory in Nova is organized into **four tiers**. Each tier has a distinct relationship to time, mutability, and the agent's loop.

```
Tier 1 — The Immutable Core      (the DNA)
Tier 2 — The Personal Context     (the Self)
Tier 3 — The Environmental Context (the World)
Tier 4 — The Temporal & Cognitive Stream (the Flow)
```

The tiers are not folders. They are a *layering* of memory by character. A given record (a person, an event, a journal entry) lives in exactly one tier, and the tier tells Nova how to treat it.

### 2.1. Tier 1 — The Immutable Core

The DNA. Read-mostly. Write-rarely. Defines who Nova is and the rules under which it operates.

| What it holds | Description |
|---|---|
| **Agent identity** | Nova's persona, voice, hard constraints, and operational rules. Updated only by deliberate change, never by inference. |
| **Atlas index** | The map of the Atlas itself — pointers, conventions, schema versions. The thing Nova reads first to know how to read everything else. |
| **Message stream** | The complete, append-only log of every interaction between Nova and the user across every surface. The truth source from which much of Tier 2 is derived. |

This tier is **append-only or change-by-deliberate-edit**. Nova does not rewrite Tier 1 from inference. Tier 1 is the floor under everything.

### 2.2. Tier 2 — The Personal Context (the Self)

What Nova knows *about the user*. High-fidelity, high-trust. Calibrates everything Nova does.

| What it holds | Description |
|---|---|
| **User Knowledge** | Persistent facts about the user that change slowly: identity, biography, life stage, role, location, areas of expertise, intellectual topics, Core Dreams. |
| **User Preferences (declared)** | Explicit, user-stated rules: "no meetings before 10am," "always preview before sending to clients," "I prefer concise replies." |
| **User Preferences (inferred)** | Patterns Nova has observed and tagged with confidence: "user tends to decline Friday afternoon meetings," "user replies to family within hours, to vendors within days." Always inspectable, always editable, always promotable to declared. |

This tier is **read often, write deliberately**. New entries originate from explicit user input or from Nova's own inference loop, and inferred entries carry confidence scores and provenance.

### 2.3. Tier 3 — The Environmental Context (the World)

What Nova knows about the *world the user moves through*. The people, organizations, places, and external streams that exist outside the user's direct control.

| What it holds | Description |
|---|---|
| **Contacts** | Every person Nova has encountered in the user's life — relationship, last contact, voice/tone the user uses with them, and an append-only interaction log. |
| **Entities** | Non-human actors: companies, products, projects-from-others, places. What Nova knows about them and why they matter to the user. |
| **External streams** | Mirrored, processed views of inbound surfaces: email (deduped, categorized, with attachments preserved), chat, voice captures. The "digital shadow" the user produces. |

This tier is **write-heavy** and grows continuously. The interaction log of any contact is append-only by rule.

### 2.4. Tier 4 — The Temporal & Cognitive Stream (the Flow)

The most active tier. The work Nova is *doing right now*, and the chronicle of what it has done. This is the tier most closely coupled to the agent's main loop.

| What it holds | Description |
|---|---|
| **Events** | Forward-looking commitments: calendar events, deadlines, recurring obligations, holds, soft commitments to follow up. |
| **Tasks** | The user's active docket — captured passively, prioritized against Core Dreams, surfaced in the morning brief. Includes a victory log of what was completed. |
| **Journal** | Nova's own append-only chronicle: daily reflections, observations, friction noticed, alignment wins, "aha" moments derived from the streams. |
| **Research** | Long-form, structured intelligence Nova produces in response to user questions or proactive curiosity. Each piece has a hypothesis, a process trail, and synthesized findings. |

This tier is **append-only or short-lived**. Daily journals never overwrite. Completed tasks move to the victory log; they do not vanish. Research artifacts are versioned.

---

## 3. The taxonomy as a tree

The four tiers, named in full, organized as the user might imagine them. This is illustrative — the V1 implementation may use Mongo collections that mirror this shape, files that match it literally, or some combination. The shape is the contract. (See §7 for the V1 storage mapping.)

```
nova_memory/
│
├── atlas.md                              # The map. Schema versions, conventions, index.
│
├── tier_1_core/                          # The Immutable Core (the DNA)
│   ├── identity.md                       # Persona, voice, hard constraints.
│   ├── operational_rules.md              # How memory is read, written, pruned.
│   └── message_stream/                   # Every interaction across every surface.
│       ├── 2026/
│       │   ├── 04/
│       │   │   ├── session_2026-04-25_t01.log
│       │   │   └── ...
│       │   └── ...
│       └── stream_index.md               # Lightweight index for quick scan.
│
├── tier_2_personal/                      # The Personal Context (the Self)
│   ├── user_knowledge/
│   │   ├── identity.md                   # Who the user is — slow-changing facts.
│   │   ├── core_dreams.md                # The user's stated long-horizon intentions.
│   │   ├── biography.md                  # Life history relevant to context.
│   │   └── topics/
│   │       ├── [topic_slug].md
│   │       └── ...
│   └── user_preferences/
│       ├── declared.md                   # Explicit rules the user stated.
│       ├── inferred.md                   # Observed patterns with confidence + provenance.
│       └── domains/                      # Per-domain preference overrides.
│           ├── email.md
│           ├── calendar.md
│           ├── communication_style.md
│           └── ...
│
├── tier_3_environmental/                 # The Environmental Context (the World)
│   ├── contacts/
│   │   ├── family/
│   │   │   ├── [name].md                 # Profile, relationship notes.
│   │   │   └── [name].interactions.log   # Append-only touchpoint log.
│   │   ├── friends/
│   │   ├── professional/
│   │   │   ├── coworkers/
│   │   │   ├── clients/
│   │   │   ├── leads/
│   │   │   └── advisors/
│   │   └── unstructured/                 # Transient contacts not yet categorized.
│   ├── entities/
│   │   ├── companies/
│   │   │   └── [company_slug].md
│   │   ├── places/
│   │   │   └── [place_slug].md
│   │   └── projects_external/            # Projects owned by others that touch the user.
│   │       └── [project_slug].md
│   └── streams/
│       ├── email/
│       │   ├── inbox_primary/            # Mirror of the user's main inbox.
│       │   │   └── [yyyy-mm]/
│       │   │       └── [thread_id].md    # Processed thread: parties, summary, history.
│       │   ├── inbox_secondary/
│       │   └── agents_inbox/             # Mail to nova@... — Nova's own address.
│       ├── chat/
│       │   └── telegram/
│       │       └── [yyyy-mm]/
│       └── captures/                     # Voice memos, ad-hoc notes, scraps.
│           └── [yyyy-mm]/
│
└── tier_4_flow/                          # The Temporal & Cognitive Stream
    ├── events/
    │   ├── calendar_master.md            # Forward-looking schedule, current state.
    │   ├── recurring.md                  # Patterns and rules for recurring events.
    │   └── holds/                        # Soft commitments not yet on the calendar.
    │       └── [hold_id].md
    ├── tasks/
    │   ├── active_docket.md              # Today / this-week. The honest list.
    │   ├── backlog.md                    # Captured but not yet on the docket.
    │   ├── waiting_on/                   # Things Nova or the user is awaiting.
    │   │   └── [task_id].md
    │   └── victory_log.md                # Completed. Append-only. The progress evidence.
    ├── journal/
    │   ├── daily/
    │   │   └── [yyyy-mm-dd].md           # One file per day. Append-only.
    │   ├── weekly/
    │   │   └── [yyyy-Www].md
    │   └── observations/
    │       ├── friction.md               # Recurring obstacles, named.
    │       ├── patterns.md               # Behavioral patterns Nova has noticed.
    │       └── alignment_wins.md         # Earned, not invented.
    └── research/
        └── [topic_slug]/
            ├── hypothesis.md             # The question or framing.
            ├── sources.md                # What was consulted.
            ├── findings.md               # Synthesized result.
            └── changelog.md              # Versioning of the artifact.
```

This tree is **a model**, not a literal directory commitment for V1. It exists primarily as the *shared mental model* the team and the agent use to talk about memory. The V1 implementation lives behind it.

---

## 4. The DNA — file and record schemas

A taxonomy is only as useful as the predictability of its records. Nova must be able to read any file (or document) in the Atlas and immediately know what it is, when it changed, and what it relates to. This is the role of the schema.

### 4.1. The frontmatter contract (V1)

Every memory record carries a header — a small, machine-readable block. In the filesystem illustration this is YAML frontmatter; in the Mongo implementation it is the document's top-level fields. Same contract either way.

```yaml
---
type: contact | event | task | journal_entry | research | preference | knowledge | ...
id: <stable_uuid>
slug: <human_readable_handle>          # for grep/glob; matches the filename when on disk
tier: 1 | 2 | 3 | 4
created_at: <ISO 8601>
updated_at: <ISO 8601>
source: declared | inferred | imported | derived
confidence: 0.0 - 1.0                  # required when source is inferred or derived
provenance:                            # required when source is inferred or derived
  - kind: message | email | event | observation
    ref: <id_or_path>
    at: <ISO 8601>
tags: [<tag>, <tag>, ...]
links:                                 # explicit relations into the Atlas
  - <type>:<id>                        # e.g., contact:abc123, event:def456
status: active | archived | deleted    # soft-deletion only; nothing is lost
schema_version: 1.0
---
```

The body of the record (below the frontmatter) is structured Markdown — sections, headers, prose. Nova reads the frontmatter for indexing and the body for context.

### 4.2. Append-only logs

Some records — interaction logs, daily journals, the message stream, the victory log — are *strictly append-only*. They have a slightly different shape:

```markdown
---
type: interaction_log
contact_id: abc123
schema_version: 1.0
---

## 2026-04-21T09:14Z — email inbound
- thread: <thread_id>
- summary: Andrei asked about the Q2 plan deck. You owe him a reply.
- next: drafted a reply (ref: draft:xyz)

## 2026-04-23T15:02Z — email outbound (sent by user, not Nova)
- thread: <thread_id>
- summary: Sent the deck.

## 2026-04-25T11:48Z — meeting (calendar)
- event: event:def
- attendees: user, andrei
- notes: <ref to research:<id>>
```

Appends are always timestamped, always typed, always reference-bearing. New observations *add to the bottom*. Old observations *do not get edited*. If something needs correction, a correction event is appended that points back to the entry being corrected.

### 4.3. Confidence and provenance

Anything in Nova's memory that was *inferred rather than told* must carry:

- a **confidence score** (0.0 — 1.0) representing Nova's certainty,
- a **provenance trail** pointing to the records that produced the inference, and
- a **status** that distinguishes proposed-inferences (awaiting confirmation) from accepted ones.

The user can review any inferred entry, see the evidence trail, edit the conclusion, and either keep it as inferred (with their correction) or *promote* it to declared. Promotion is a one-way trust ramp: declared entries no longer carry confidence, because the user has signed for them.

### 4.4. Tags as a parallel index

Tags are a flat, unhierarchical indexing layer that cuts across the tier tree. A `contact` can be tagged `mentor`, `tech`, `bay_area`. A `journal_entry` can be tagged `book_project`, `friction`. A `task` can be tagged `core_dream:book`. Tags are how Nova answers questions that don't fit the tree — *"all my mentors who work in climate"* — without forcing a deep nested structure for every cross-cut.

### 4.5. Links

Memory is a graph, not a tree. Records *link* to other records by stable id. A journal entry can link to a contact, an event, and a task. A research artifact can link to the topic in user_knowledge it was generated against. These links are the substrate of *relational retrieval* — the ability to answer "who was that person who mentioned sustainable architecture?" by traversing edges.

---

## 5. Operations — how memory moves

The Atlas is not static. Information enters, gets refined, and gets retrieved. There are five canonical operations that touch memory.

### 5.1. Ingest

A new piece of information enters the Atlas from a surface — an inbound email, a chat message, a voice memo, a calendar invite, a user statement, a webhook from an external service.

The ingestion path is always the same shape:

1. **Land** in a *streams* record under Tier 3 (or, for messages, under Tier 1's message stream). This is the raw, untouched form. It is preserved.
2. **Classify** the record — what kind of artifact is this? Whose? About what?
3. **Extract** any *derived* records — does this email mention a person not yet in contacts? A task not yet on the docket? An event Nova should track?
4. **Link** the new derived records back to the source so provenance is preserved.
5. **Notify** any downstream loops that should care (e.g., the agent's main loop, if this is a trigger-worthy event).

Ingestion is always **non-destructive**. The raw record is preserved. Derivations sit alongside it, linked.

### 5.2. Append

A new observation joins an existing append-only log. New touchpoint with a contact. New journal entry for today. New entry in the victory log when a task closes.

Appends never overwrite. They timestamp, they type, they link. They are the primary way Nova accumulates a chronicle.

### 5.3. Retrieve

Nova answers a question — from the user, from itself, or as part of an agent loop — by traversing the Atlas. Retrieval is the operation most often invoked, and the one most shaped by the schema.

Retrieval has three layers:

1. **Direct lookup** — by id, by slug, by exact tag. Fast, deterministic. *"contact:abc123"*, *"event:def456"*.
2. **Pattern scan** — glob over names, scan recent records, regex over bodies. The "grep" layer. Finds candidates when the question is approximate.
3. **Relational traversal** — follow links and tags from a starting node to assemble context. Answers questions like *"what's everything I know about Hannah Pereira?"* by collecting her contact record, every interaction log entry, every email thread linked to her, every journal mention.

Retrieval always returns *evidence*, not just answers. When Nova tells the user *"Hannah is the head of urbanism at Atelier Verde,"* the response carries the references the claim came from. The user can always inspect the trail.

### 5.4. Refine

Inferred entries get updated as new evidence arrives. *"User tends to decline Friday afternoon meetings"* might start at confidence 0.4 after three observations, climb to 0.8 after twelve, and get promoted by the user to declared after the user reviews it and says "yes, leave Fridays clear."

Refinement is **observational, never silent**. Every confidence change leaves a trail. The user can always see *"this preference was inferred from these N observations on these dates."*

### 5.5. Prune

Memory is not infinite, but the Atlas is **soft-delete only**. Pruning is about *moving*, not *forgetting*:

- Old message_stream sessions move from hot storage to cold archive after a defined age.
- Closed tasks remain in the victory log forever; they leave the active docket.
- Stale inferred preferences (confidence dropping over time, or contradicted by new evidence) get marked `archived`, not deleted, so the trail remains.

The only path to actual deletion is an explicit user instruction — *"forget Hannah Pereira"*, *"forget what I told you about the move"* — and even then, the deletion is recorded (without the content) so an audit trail exists.

---

## 6. Invariants — the rules that hold

These are the rules the Atlas enforces. They are not aspirations. They are constraints checked at write-time and read-time.

1. **Append-only logs are append-only.** No edits in place. Corrections are themselves appends.
2. **Soft delete only.** Nothing leaves the Atlas without a recorded deletion event. Hard delete requires an explicit user-issued *forget* instruction.
3. **Inferred entries carry confidence and provenance.** A record marked `source: inferred` without those fields is malformed and rejected.
4. **Identity references are stable.** Once a contact is `contact:abc123`, that id never gets reassigned. If the contact is merged with another, both ids redirect to the canonical id; the old id is preserved.
5. **The user is the authority.** Any record the user has marked as declared, corrected, or promoted is *not overwritten by inference*. Inference can propose; declaration decides.
6. **Provenance is always recoverable.** Any answer Nova gives that is grounded in memory must be backable by at least one source record.
7. **Tier 1 is rare-write.** Identity, operational rules, and the atlas index do not change from inference. They change from deliberate edit only — by the user or by an explicit code-owned migration.
8. **Cross-tier links are typed.** A link from a journal entry to a contact says it is a contact link. Untyped links are forbidden.

These invariants are what make memory *trustworthy* over time. Without them, the Atlas drifts; with them, the Atlas accumulates value as it ages.

---

## 7. Mapping to V1 storage

The Atlas as described is storage-agnostic. The V1 implementation chooses a concrete substrate, documented in `PROJECT_PLAN_V1.md`. Here is how the conceptual tiers map to the V1 stack.

### 7.1. Primary: MongoDB collections (Python-owned)

Most of the Atlas lives as **typed Mongo documents** managed by Beanie ODM on the Python side, with per-collection ownership rules from the project plan.

| Conceptual location | V1 collection (illustrative) |
|---|---|
| Tier 1 / identity | `agent_identity` |
| Tier 1 / operational_rules | `operational_rules` |
| Tier 1 / message_stream | `message_events` (append-only) |
| Tier 2 / user_knowledge | `user_knowledge` |
| Tier 2 / user_preferences | `user_preferences` |
| Tier 3 / contacts | `contacts` + `contact_interactions` (append-only) |
| Tier 3 / entities | `entities` |
| Tier 3 / streams / email | mirrored from `nova-api` (TS-owned), read-only on Python side |
| Tier 4 / events | mirrored from `nova-api` calendar bridge |
| Tier 4 / tasks | `tasks` + `task_events` (append-only) |
| Tier 4 / journal | `journal_entries` (append-only) |
| Tier 4 / research | `research_artifacts` + GridFS for long-form bodies |

### 7.2. Filesystem export (read-only mirror)

A periodic export job materializes a **read-only filesystem mirror** of the Atlas, in exactly the tree shape illustrated in §3. This serves three purposes:

- **Inspectability.** The user can browse their own memory with normal file tools.
- **Portability.** The user can export, take with them, and own their data.
- **Backup.** A second representation of the same content provides a recovery surface.

The filesystem is *not* the source of truth. Mongo is. The filesystem reflects Mongo.

### 7.3. Search index

A retrieval layer (vector + lexical) sits *over* the Mongo collections, not inside them. It is rebuilt from the source records and is treated as cache: if it is wrong, it can be rebuilt; if it disagrees with Mongo, Mongo wins. The Atlas itself does not depend on the search index for correctness.

### 7.4. Long-form bodies

Research artifacts, large captures, and any record whose body exceeds Mongo document size limits live in object storage (S3 / GridFS), with the Mongo record holding the pointer, metadata, and frontmatter. From the Atlas's perspective, the record is unitary; the storage layer handles the split.

---

## 8. How memory serves the loop

The Memory Atlas is not decorative. It is *consumed by* every stage of Nova's main agent loop (see `repo-analysis/nova-api/main-loop-spec.md` and `PROJECT_PLAN_V1.md` §6 for the loop). A short tour of how:

| Loop stage | What it reads | What it writes |
|---|---|---|
| **INGRESS** | nothing | a fresh record in Tier 1 message_stream or Tier 3 streams |
| **TRIAGE** | Tier 1 identity, Tier 2 preferences | a classification on the inbound record |
| **ORIENT** | Tier 2 user_knowledge, Tier 3 contacts/entities, recent Tier 4 journal | nothing yet |
| **PLAN** | Tier 1 operational_rules, Tier 2 preferences, Tier 4 active_docket | a draft plan |
| **CRITIQUE** | Tier 1 operational_rules | revisions to the plan |
| **GATHER** | Tier 3 (linked records), Tier 4 (events, prior research) | nothing |
| **FREEZE** | the assembled context | a frozen prompt artifact |
| **ROUTE** | the plan | nothing |
| **GUARD** | Tier 1 operational_rules | nothing |
| **PERSIST** | nothing | appends to Tier 4 journal, Tier 4 tasks, Tier 3 interactions, Tier 1 message_stream |

The loop is the Atlas in motion. The Atlas is the loop at rest.

---

## 9. The user's view of the Atlas

The user does not see the tier structure as such. They see four product surfaces over the Atlas, defined in `PRD_V1.md`:

- **The Memory view** (desktop app) — a structured, browsable, *editable* projection of Tier 2 and the contact/entity dimensions of Tier 3.
- **The Today view** — a projection of Tier 4 (today's events, today's docket, today's brief).
- **The Activity log** — a projection of recent Tier 4 journal entries together with the action receipts.
- **The Threads view** — a projection of Tier 3 streams (active threads Nova is handling).

The Atlas is the substrate; these are the windows. The user can correct anything they see in a window and the correction propagates back to the underlying record with full provenance preserved.

---

## 10. Versioning the Atlas

The Atlas itself is versioned. The schema described here is **v1.0**. As the schema evolves, every record carries `schema_version` so older records can be read correctly and migrated lazily.

Schema changes are governed by ADRs (`decisions/`). Breaking changes require a recorded decision, a migration plan, and an owner. The Atlas does not silently shapeshift.

---

## 11. What this document does not yet cover

These are deliberate omissions for V1, named so they are not forgotten:

- **Multi-user / shared memory.** The Atlas as defined is single-user. A future *household* or *team* version will require disambiguation rules (whose journal? whose task? whose contacts?).
- **External knowledge graph integration.** Nova's contacts and entities are *the user's slice*; richer external data (LinkedIn, company databases, web research) is fetched on demand by skills, not stored persistently in the Atlas, except where the user has chosen to capture it.
- **Memory consolidation cadence.** The exact rhythm of inferred-pattern promotion, daily journal compaction, and stale-record archival is left to operational tuning.
- **Embeddings versioning.** When the underlying retrieval model changes, the index must be rebuilt. The orchestration of that rebuild is implementation detail, not Atlas contract.
- **Cross-device caching.** A user with the desktop app and the iPhone app benefits from a smart cache strategy. That is an engineering question, not an Atlas one.

These belong in future versions of this document or in their own design docs.

---

## 12. The line the Atlas holds

Memory is the part of Nova the user can least afford to be wrong about. Every other capability can falter and recover; if the Atlas fabricates, contradicts, or silently mutates, the product loses its meaning.

The Atlas is therefore engineered to a single standard, beneath all others:

> **Nothing about the user's life enters the Atlas without provenance, leaves the Atlas without a recorded reason, or gets revised without an audit trail.**

Everything else in this document is in service of that line.

— end of document —
