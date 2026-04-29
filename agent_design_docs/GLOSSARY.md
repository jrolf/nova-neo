# Nova / Dream.dev — Glossary

A unified reference for the terminology used across the documents in this directory. Where a term has both a colloquial and a technical meaning, both are recorded. Cross-references point to the document that defines or develops the term most fully.

Listed alphabetically. Last updated 2026-04-25.

---

## A

**Action receipt.** A time-stamped record of every action a skill takes on the user's behalf, written to the activity log. Includes the skill version, the trigger, inputs, outputs, autonomy state, and reversibility. *See: `PRD_V1.md` §10.2; `SKILLS_V1.md` §6.4.*

**Activity log.** The complete, time-ordered, user-visible record of everything Nova did on the user's behalf. The trust surface. *See: `PRD_V1.md` §8.4, §10.2.*

**Active (skill).** A skill that has passed review and sandbox and is in production. *See: `SKILLS_V1.md` §5.4.*

**Agent's Inbox.** A dedicated email identity per user (e.g. `<user>@assist.nova.app`) through which external parties can email Nova directly to coordinate with the user. One of Nova's most distinctive surfaces. *See: `PRD_V1.md` §8.2.*

**Agent identity.** The record in Tier 1 of the Memory Atlas that defines Nova's persona, voice, hard constraints, and operational rules. Read-mostly; updated only by deliberate change. *See: `MEMORY_ATLAS_V1.md` §2.1.*

**Append-only.** A write rule applied to specific records (interaction logs, daily journals, message stream, victory log) that forbids in-place edits. Corrections are themselves appends. *See: `MEMORY_ATLAS_V1.md` §4.2, §6.*

**Architect (the).** One of the two primary user personas. A founder, researcher, writer, or strategist whose work is dominated by long-running projects and sustained thinking. The "second brain" persona. *See: `PRD_V1.md` §4.1.*

**Atlas. *See:* Memory Atlas.**

**Atlas index.** The record in Tier 1 of the Memory Atlas that maps the Atlas itself — pointers, conventions, schema versions. The first thing Nova reads. *See: `MEMORY_ATLAS_V1.md` §2.1.*

**Autonomy.** The user-controlled axis that determines how much human review each Nova action requires before it is taken. Settable globally and per domain / per relationship. Bounded below by the skill's risk level. *See: `PRD_V1.md` §10.1; `SKILLS_V1.md` §6.1.*

---

## B

**Beanie.** The Python ODM used to manage MongoDB documents on the `nova-neo` side. *See: `PROJECT_PLAN_V1.md`.*

**Bridge.** A provider-agnostic interface (e.g. `GmailBridge`, `CalendarBridge`) inside `nova-api` that abstracts a specific external service. Used by tools to call out to providers. *See: `PROJECT_PLAN_V1.md` §20; `nova-api/api/src/runtime-authority/bridges/`.*

**Buffer Effect (the).** The defining felt experience of using Nova: fewer pings, fewer threads to chase, fewer mental open loops. The product's quality is measured by *less*, not *more*. *See: `PRD_V1.md` §6.6; `VISION_V1.md` §II.*

---

## C

**Capability separation.** The structural rule that a module / specialist / skill cannot perform actions outside its declared scope. Enforced in code, not by guideline. The drafter cannot send. The reader cannot write. *See: `MEMORY_ATLAS_V1.md` §6; `SKILLS_V1.md` §6.3; `repo-analysis/nova-api/main-loop-spec.md`.*

**Catalog.** *See:* Tool catalog.

**Cognitive buffer.** The framing of Nova as a layer that absorbs digital friction so the user spends attention on what matters. The vision-language form of "second brain + executive assistant + dream partner." *See: `VISION_V1.md`.*

**Confidence.** A 0.0–1.0 score on every inferred memory record, expressing Nova's certainty. Required for `source: inferred` records. *See: `MEMORY_ATLAS_V1.md` §4.3.*

**Contact.** A person Nova has encountered in the user's life. Lives in Tier 3 of the Memory Atlas with an append-only interaction log. *See: `MEMORY_ATLAS_V1.md` §2.3, §3.*

**Core Dreams.** The user's stated long-horizon intentions, captured during onboarding (and revisited periodically). The lens through which Nova interprets day-to-day actions. Lives in Tier 2 user_knowledge. *See: `PRD_V1.md` §7.5; `MEMORY_ATLAS_V1.md` §2.2.*

---

## D

**Daily Briefing / Morning Brief.** Nova's once-a-day structured summary delivered to the user's preferred surface at the start of the day. Today's docket, what came in overnight, today's calendar, one alignment line. *See: `PRD_V1.md` §11.1.*

**Declared (preference).** A preference the user has explicitly stated. Carries no confidence score; the user has signed for it. Contrast: inferred. *See: `MEMORY_ATLAS_V1.md` §2.2.*

**Deprecated (skill).** A skill that has been removed from the active rotation but is preserved for audit because past actions reference it. *See: `SKILLS_V1.md` §5.5.*

**Deep work surface.** The desktop / web app — the "review and configure" surface for the Memory view, Threads view, Dreams view, Activity log, and Settings. *See: `PRD_V1.md` §8.4.*

**Dream.dev.** The company / platform-level project. The umbrella under which Nova is built. *See: `VISION_V1.md`.*

**Dream Partner.** The fifth pillar of Nova's capability set. The capacity to hold the user's long-horizon intentions and quietly maintain alignment between today's actions and tomorrow's goals. *See: `PRD_V1.md` §7.5.*

**Drafted (autonomy mode).** The medium-risk default — Nova prepares the action; the user approves it with one tap before it takes effect. *See: `SKILLS_V1.md` §6.1.*

---

## E

**Entity.** A non-human actor in the user's world: a company, place, product, or external project. Lives in Tier 3 of the Memory Atlas. *See: `MEMORY_ATLAS_V1.md` §2.3.*

**Event.** A forward-looking commitment — calendar event, deadline, recurring obligation, hold. Lives in Tier 4 of the Memory Atlas. *See: `MEMORY_ATLAS_V1.md` §2.4.*

---

## F

**Five pillars (the).** The five core capacities of Nova: meeting coordination, inbox distillation, adaptive task tracking, permanent memory, dream partner. The functional spine of the PRD. *See: `PRD_V1.md` §7.*

**Frontmatter.** The YAML header on every memory record (or the equivalent top-level fields on a Mongo document) — type, id, slug, tier, timestamps, source, confidence, provenance, tags, links, status, schema_version. The contract that makes records machine-readable. *See: `MEMORY_ATLAS_V1.md` §4.1.*

---

## G

**Glossary.** This document.

**Glob / grep.** Filesystem-style retrieval primitives. Used as a metaphor for how Nova traverses the Atlas — direct lookup, pattern scan, relational traversal. *See: `MEMORY_ATLAS_V1.md` §5.3.*

**GUARD.** Stage 9 of the main agent loop. Enforces autonomy, hard constraints, and capability separation before an action is allowed to take effect. *See: `repo-analysis/nova-api/main-loop-spec.md`; `SKILLS_V1.md` §7.*

---

## H

**Hard constraints.** Conditions declared in a skill manifest that *always* require user approval, regardless of autonomy level. Cannot be overridden by raising autonomy. *See: `SKILLS_V1.md` §6.2; `PRD_V1.md` §10.3.*

**Human-in-loop (autonomy mode).** The high-risk default — every action requires explicit human approval before it takes effect. *See: `SKILLS_V1.md` §6.1.*

**Hybrid architecture.** The V1 system shape: a Python LangGraph brain (in `nova-neo`) integrated with the existing TypeScript service surface (in `nova-api`). Tools cross the boundary via the Tool Contract v2. *See: `PROJECT_PLAN_V1.md` §3.*

---

## I

**Idempotency.** The property that multiple identical write requests produce the same effect as a single request. Required by Tool Contract v2. *See: `nova-api/docs/tool-contract-v2.md`.*

**Identity (in tool calls).** The acting principal — user, agent context, and (where applicable) connection — propagated through every tool invocation as headers. *See: `PROJECT_PLAN_V1.md` §10.*

**Identity (user's, in memory).** The Tier 2 record holding slow-changing biographical and life-stage facts. *See: `MEMORY_ATLAS_V1.md` §2.2.*

**Immutable Core (Tier 1).** The DNA tier of the Memory Atlas. Holds agent identity, atlas index, and the message stream. Read-mostly. *See: `MEMORY_ATLAS_V1.md` §2.1.*

**Inbox distillation.** The second pillar. The capacity to transform a chaotic inbox into a structured stream of intelligence (categorized, summarized, drafted-against). *See: `PRD_V1.md` §7.2.*

**Inferred (preference / record).** A pattern Nova has observed and tagged with confidence and provenance, not declared by the user. Always inspectable, editable, and promotable to declared. *See: `MEMORY_ATLAS_V1.md` §2.2, §4.3.*

**INGRESS.** Stage 1 of the main agent loop. The intake of a fresh signal from a surface. *See: `repo-analysis/nova-api/main-loop-spec.md`.*

**Intention alignment.** The internal name for what the Dream Partner pillar provides — quiet observation of drift between current actions and stated Core Dreams, with surfaced opportunity windows and pattern friction. *See: `PRD_V1.md` §7.5.*

**Interaction log.** An append-only record per contact in Tier 3 capturing every touchpoint. *See: `MEMORY_ATLAS_V1.md` §2.3, §4.2.*

---

## J

**Journal.** Nova's own append-only chronicle in Tier 4 — daily reflections, observations, friction noticed, alignment wins. The agent's "internal monologue," made visible. *See: `MEMORY_ATLAS_V1.md` §2.4.*

---

## L

**LangGraph.** The Python library used to build the agent core in `nova-neo`. State graphs for the main loop and specialist subagents. *See: `PROJECT_PLAN_V1.md`.*

**Link.** An explicit, typed reference between memory records. Memory is a graph; links are its edges. *See: `MEMORY_ATLAS_V1.md` §4.5.*

**Local handler.** A tool implementation that runs inside the Python runtime (as opposed to a Remote handler that proxies to `nova-api`). *See: `PROJECT_PLAN_V1.md` §10.*

---

## M

**Main loop.** Nova's ten-stage agent loop: INGRESS → TRIAGE → ORIENT → PLAN → CRITIQUE → GATHER → FREEZE → ROUTE → GUARD → PERSIST. Code-owned transitions, LLM-owned content. *See: `repo-analysis/nova-api/main-loop-spec.md`; `PROJECT_PLAN_V1.md` §6.*

**Manifest. *See:* Skill manifest.**

**Memory Atlas.** The conceptual taxonomy of what Nova holds about a user's life — four tiers, with schemas and operations. The contract beneath every memory implementation. *See: `MEMORY_ATLAS_V1.md`.*

**Memory view.** The user-facing surface (in the desktop app) that exposes a structured, browsable, editable projection of Tier 2 and Tier 3 of the Atlas. *See: `PRD_V1.md` §8.4.*

**Message stream.** The append-only Tier 1 record of every interaction between Nova and the user across every surface. *See: `MEMORY_ATLAS_V1.md` §2.1.*

**Morning Brief. *See:* Daily Briefing.**

---

## N

**`nova-api`.** The existing TypeScript / NestJS production codebase. The system of record, OAuth provider, queue manager, tool gateway, and bridges. *See: `nova-api/README.md`; `PROJECT_PLAN_V1.md` §3.*

**`nova-neo`.** The Python / LangGraph runtime currently being designed and re-platformed. The agent core for Nova's next iteration. *See: `PROJECT_PLAN_V1.md`.*

**`NovaApiClient`.** The Python async HTTP client (in `nova-neo`) that talks to `nova-api`'s Runtime Authority. Used by `RemoteHandler` to invoke remote tools. *See: `PROJECT_PLAN_V1.md` §10.*

**Nova.** The flagship product / agent. The thing the user interacts with. *See: `VISION_V1.md`; `PRD_V1.md`.*

---

## O

**Operator (the).** One of the two primary user personas. An executive, manager, producer, or chief of staff whose work is dominated by communication and high-frequency coordination. The "executive assistant" persona. *See: `PRD_V1.md` §4.2.*

---

## P

**Passive layer.** The set of surfaces where Nova lives invisibly — Gmail, Google Calendar, the Agent's Inbox. Nova works as the background organizer; the user need not adopt a new app. *See: `PRD_V1.md` §8.1, §8.2.*

**Pattern friction.** A recurring obstacle Nova has observed and quietly named. Surfaced gently and infrequently. *See: `PRD_V1.md` §7.5.*

**Permanent Memory.** The fourth pillar. The capacity to recall and connect ideas — names, decisions, ideas, threads — across time. The product expression of the Memory Atlas. *See: `PRD_V1.md` §7.4.*

**Personal Context (Tier 2).** The Self tier of the Memory Atlas. User Knowledge and User Preferences (declared and inferred). *See: `MEMORY_ATLAS_V1.md` §2.2.*

**Personal Operating System.** The high-level framing of Nova / Dream.dev — a layer above the user's existing tools that holds intent and absorbs digital friction. *See: `VISION_V1.md`; `PRD_V1.md` §1.*

**PERSIST.** Stage 10 of the main agent loop. Where state is committed and action receipts are written. *See: `repo-analysis/nova-api/main-loop-spec.md`.*

**Pillars. *See:* Five pillars.**

**PLAN.** Stage 4 of the main agent loop. Where the planner selects a skill from the registry. *See: `repo-analysis/nova-api/main-loop-spec.md`; `SKILLS_V1.md` §7.1.*

**Proposed (skill).** A manifest authored but not yet promoted past the proposal stage of the lifecycle. Cannot run. *See: `SKILLS_V1.md` §5.1.*

**Provenance.** The trail of source records pointing back from any inferred memory entry to the evidence that produced it. Required for `source: inferred`. Always inspectable. *See: `MEMORY_ATLAS_V1.md` §4.3, §6.*

**Pruning.** The Atlas's soft-delete and archive operation. Move, don't forget. Hard delete only on explicit user instruction. *See: `MEMORY_ATLAS_V1.md` §5.5.*

---

## Q

**Quarantine.** The state to which a misbehaving skill is moved automatically — preserved but not runnable, pending re-review. *See: `SKILLS_V1.md` §6.5.*

---

## R

**`RemoteHandler`.** The Python tool handler (in `nova-neo`) that implements the same contract as a local handler but proxies the call to `nova-api` via `NovaApiClient`. Lets Python invoke TypeScript-owned tools transparently. *See: `PROJECT_PLAN_V1.md` §10.*

**Research.** Long-form, structured intelligence Nova produces in response to user questions or proactive curiosity. Lives in Tier 4 of the Memory Atlas. *See: `MEMORY_ATLAS_V1.md` §2.4.*

**Risk level.** The product's per-skill assessment of how reversible / consequential its actions are. Drives the autonomy floor. Low / medium / high. *See: `SKILLS_V1.md` §6.1; `PRD_V1.md` §10.1.*

**Runtime Authority.** The tool invocation gateway in `nova-api`. Owns the catalog, dispatches tool calls, validates inputs, enforces idempotency. *See: `nova-api/api/src/runtime-authority/`; `PROJECT_PLAN_V1.md` §3.*

---

## S

**Sandbox.** The lifecycle stage where a reviewed skill executes against captured / simulated inputs without producing live external effects, so the user can review behavior before promotion. *See: `SKILLS_V1.md` §5.3.*

**Schema version.** A version field on every memory record (and every skill manifest) that allows lazy migration when schemas change. *See: `MEMORY_ATLAS_V1.md` §10; `SKILLS_V1.md` §11.*

**Second brain.** The colloquial / vision-language name for the user-facing experience of the Memory Atlas. *See: `VISION_V1.md`; `PRD_V1.md` §7.4.*

**Shadow assistant.** Nova's default posture: present but unobtrusive, working in the background, surfacing rarely. *See: `VISION_V1.md`; `PRD_V1.md` §1.*

**Signal-to-Noise filter.** The colloquial name for the inbox distillation pillar. *See: `PRD_V1.md` §7.2.*

**Skill.** A user-recognizable end-to-end capability, packaged as a declarative manifest. The unit at which Nova's surface area expands. *See: `SKILLS_V1.md`.*

**Skill manifest.** The structured declaration of a skill — capability, requirements, governance, lifecycle, procedure. *See: `SKILLS_V1.md` §3.*

**Skill registry.** The Tier 1 catalog of every skill known to Nova: shipped, user-installed, proposed, sandboxed, deprecated. *See: `SKILLS_V1.md` §4.*

**Soul (of the product).** The conviction set defined in `VISION_V1.md` §II. The standards every later decision is measured against.

**Source (of a record).** The provenance kind on every memory record: declared, inferred, imported, or derived. *See: `MEMORY_ATLAS_V1.md` §4.1.*

**Specialist.** A focused LangGraph subagent with its own scoped tools and prompt. The advisor pattern. Used inside skills when reasoning is needed. *See: `SKILLS_V1.md` §2; `advisor-multi-agent/`.*

**Stewardship.** The posture beneath all of Nova's design decisions. Contrasted with conquest (disrupt, scale, capture). *See: `VISION_V1.md` §II.*

**Subtle Power.** The voice / tone framework adopted across these documents — calm, restrained, specific, never breathless. *See: `VISION_V1.md`.*

**Surface.** Any place Nova lives — Gmail, Calendar, the Agent's Inbox, Telegram, desktop app, mobile app. *See: `PRD_V1.md` §8.*

---

## T

**Tag.** A flat, unhierarchical indexing label on a memory record. Cuts across the tier tree. *See: `MEMORY_ATLAS_V1.md` §4.4.*

**Task.** The user's active commitments tracked passively. Lives in Tier 4 of the Memory Atlas. Adaptive task tracking is the third pillar. *See: `PRD_V1.md` §7.3; `MEMORY_ATLAS_V1.md` §2.4.*

**Temporal & Cognitive Stream (Tier 4).** The Flow tier of the Memory Atlas. Events, tasks, journal, research. Most actively written. *See: `MEMORY_ATLAS_V1.md` §2.4.*

**Tier (in the Memory Atlas).** One of four conceptual layers — Immutable Core, Personal Context, Environmental Context, Temporal & Cognitive Stream — into which all memory records fall. *See: `MEMORY_ATLAS_V1.md` §2.*

**Tool.** An atomic, contract-bound primitive exposed through the Runtime Authority. The smallest unit Nova invokes. *See: `nova-api/docs/tool-contract-v2.md`; `SKILLS_V1.md` §2.*

**Tool catalog.** The registry of all tools available to Nova at a given moment. Dynamically populated on the TS side; mirrored to Python via `NovaApiClient.fetch_catalog()`. *See: `nova-api/api/src/runtime-authority/catalog.ts`; `PROJECT_PLAN_V1.md` §10.*

**Tool Contract v2.** The normative specification for Nova's tools — naming, identity model, request / response envelopes, status enum, error codes. Designed for cross-language consumption. *See: `nova-api/docs/tool-contract-v2.md`.*

**Today docket.** The honest, prioritized list of 3–7 things the user is actually committed to today. *See: `PRD_V1.md` §11.1.*

**Trust ramp.** The deliberate, slow path by which the user grants Nova more autonomy as the product earns it. The first week is fully gated; later weeks open up domain by domain. *See: `PRD_V1.md` §10.4.*

**Trust Metric (the).** The KPI capturing the rate of one-tap approvals (vs. manual edits). Rises as Nova learns the user's voice. *See: `PRD_V1.md` §17.4.*

---

## U

**User Knowledge.** Persistent facts about the user — identity, biography, life stage, role, location, expertise, topics, Core Dreams. Lives in Tier 2. *See: `MEMORY_ATLAS_V1.md` §2.2.*

**User Preferences.** Declared and inferred rules and patterns about how the user wants the world to work. Lives in Tier 2. *See: `MEMORY_ATLAS_V1.md` §2.2.*

---

## V

**Victory log.** The append-only Tier 4 record of completed tasks. Source of evidence for progress and the Dream Partner's alignment observations. *See: `MEMORY_ATLAS_V1.md` §2.4.*

**Voice (Nova's).** The single, calibrated voice across all surfaces. Same tone, same posture, same standards — adapts to *who Nova is talking to*, not to *which app it is in*. *See: `PRD_V1.md` §8.6, §9.*

---

## W

**Window of opportunity.** A moment Nova surfaces in which the user has time and conditions to make progress on a Core Dream. Quiet, infrequent, never twice. *See: `PRD_V1.md` §7.5.*

---

## Z

**Zero-friction interaction.** The design ideal for surfaces — meeting the user where they already are, never asking them to adopt a new place. *See: `PRD_V1.md` §8; `raw_notes.md`.*

— end of glossary —
