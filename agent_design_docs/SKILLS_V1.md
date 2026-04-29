# Nova — The Skill System

**Version:** 1.0 (concept · draft)
**Companion to:** `VISION_V1.md` · `PRD_V1.md` · `PROJECT_PLAN_V1.md` · `MEMORY_ATLAS_V1.md`
**Scope:** This document defines how Nova *grows* — how new capabilities enter the agent without code changes, how those capabilities are described, validated, and governed, and how they relate to the existing concepts of tools and specialist subagents. It is the design of Nova's plugin layer.

---

## 1. Why a Skill system

A useful agent is a moving target. The first month it needs to schedule meetings and triage inbox. The second month a user asks it to monitor a research feed, or draft a quarterly review, or watch a website for a price change. The agent's value is bounded by how quickly its capabilities can extend to meet what the user actually wants.

There are two ways to handle this. The cheap way is to hard-code each new capability into the agent — every new behavior is a code change, a deploy, and a restart. This works for the first ten capabilities and breaks at the eleventh. The honest way is to define a *named, packaged unit of capability* — a **skill** — that can be added to the system declaratively, validated automatically, and enabled per user without redeployment.

That is the role of the skill system. It is the layer at which Nova's surface area expands.

It is also a *safety surface*. When new behavior enters the agent, we want every new behavior to pass through the same gate — the same declaration, the same review, the same audit. A skill system that grows the agent without that gate is a liability. The system documented here grows the agent *through* the gate.

---

## 2. Skills vs. specialists vs. tools

Nova has three kinds of building blocks. They are easy to confuse and important to keep distinct.

| Layer | What it is | Example |
|---|---|---|
| **Tool** | An atomic, contract-bound primitive exposed through the Runtime Authority. The smallest unit Nova actually invokes. Defined by Tool Contract v2 (see `nova-api/docs/tool-contract-v2.md`). | `gmail.read_thread`, `calendar.find_free_slots`, `contacts.upsert` |
| **Specialist** | A focused LangGraph subagent with its own scoped tools, prompt, and reasoning. The advisor pattern (see `advisor-multi-agent`). Used inside a skill when reasoning is needed. | `email_drafter`, `scheduling_specialist`, `research_synthesizer` |
| **Skill** | A *user-recognizable capability* — a packaged combination of tools, specialists, prompts, and procedure that performs a named end-to-end task. The unit the product is sold and discussed in. | `meeting_coordination`, `inbox_distillation`, `morning_brief` |

A useful slogan:

> Tools are *what Nova can do*. Specialists are *who reasons about it*. Skills are *what the user sees*.

A skill is therefore neither a tool nor a specialist. A skill is the *manifest* — the declarative description — of an end-to-end capability that *uses* tools and specialists to fulfill itself. When Nova acquires a new skill, no new tool is necessarily registered and no new specialist is necessarily wired up. The skill may compose what already exists.

The skill system is, in this sense, the *product layer* over the technical primitives. It is how an engineer's work (a new tool) becomes a user-facing feature (a new skill). And it is how Nova's catalog of capabilities is described to the user, governed per-user, and tested as a whole.

---

## 3. The skill manifest

Every skill is described by a manifest — a structured, machine-readable declaration of *what the skill does, what it needs, how it behaves, and how it is governed*. The manifest is the unit that gets reviewed, registered, enabled, and audited.

### 3.1. Manifest shape

```yaml
---
# === IDENTITY ===
id: skill.meeting_coordination
name: Meeting Coordination
version: 1.0.0
schema_version: 1.0
provider: nova_core | user | community | partner_<name>
description: >
  Coordinates the scheduling of meetings between the user and external parties,
  including initial proposals, conflict resolution, and confirmation.

# === CAPABILITY (THE "WHAT") ===
inputs:
  - name: counterparty
    type: contact_ref | email_address
    required: true
  - name: subject
    type: string
    required: false
  - name: duration_minutes
    type: integer
    required: false
    default: 30
outputs:
  - name: scheduled_event
    type: event_ref
    on: success
  - name: status_update
    type: enum [proposed, confirmed, declined, escalated]
    on: always

# === REQUIREMENTS (THE "HOW") ===
tools_required:                      # tools from Runtime Authority catalog
  - calendar.list_events
  - calendar.find_free_slots
  - calendar.create_event
  - email.draft
  - email.send
  - contacts.lookup
specialists_required:                # LangGraph subagents this skill invokes
  - scheduling_specialist
  - email_drafter
memory_access:                       # which Atlas tiers/collections this skill touches
  reads:
    - tier_2.user_preferences        # for "no meetings before 10am" etc.
    - tier_3.contacts
    - tier_4.events
  writes:
    - tier_3.streams.email           # the proposal/confirmation thread
    - tier_4.events                  # the resulting calendar event
    - tier_3.contacts.interactions   # the touchpoint log

# === GOVERNANCE (THE "WHO DECIDES") ===
risk_level: medium                   # low | medium | high
autonomy_required: human_in_loop | drafted | autonomous
hard_constraints:
  - never_send_without_review_when:
      counterparty_relationship: new
  - never_overlap_with:
      tags: [sacred, deep_work_block]
  - escalate_to_user_when:
      conflict_with: high_priority_meeting
      duration_outside_range: [15, 90]

# === LIFECYCLE ===
status: active | sandboxed | disabled | deprecated
introduced_at: 2026-04-21
last_validated_at: 2026-04-25
deprecates: null

# === DOCUMENTATION ===
user_visible: true                   # appears in user's "what Nova can do" view
user_description: >
  Lets Nova handle scheduling on your behalf — proposing times, negotiating
  with the other party, and putting it on your calendar. You can preview
  every reply before it sends, or let Nova handle it end-to-end for trusted
  contacts.
---
```

The body of the manifest (below the frontmatter) carries the **procedure** — the human-readable, step-by-step description of how the skill operates. This is both documentation and (where appropriate) a prompt template Nova reads to drive the skill's specialists.

### 3.2. The four required surfaces

Every manifest must declare four things:

1. **Capability surface** — what does this skill do, end-to-end? What does it accept, what does it produce?
2. **Requirements surface** — what tools, specialists, and memory access does it need?
3. **Governance surface** — what is its risk level? What autonomy is required? What hard constraints apply regardless of autonomy?
4. **Lifecycle surface** — what is its status, when was it introduced, when was it last validated, what does it deprecate?

A manifest missing any of these four is rejected at registration. They exist for different readers — the capability surface for the user, the requirements surface for the engineer, the governance surface for the trust system, and the lifecycle surface for operations.

### 3.3. Procedure

The procedure is *how the skill actually runs*. It can take one of three forms, by complexity:

- **Declarative procedure** — a sequence of named tool calls with parameter mapping. Used for skills whose logic is deterministic. *Example: a "weekly review export" skill.*
- **Specialist-delegated procedure** — the skill names a specialist to invoke and provides the inputs. Used for skills whose logic requires reasoning. *Example: meeting coordination delegating to the scheduling specialist.*
- **Composed procedure** — a small program (typically Python, sandboxed) that combines tool calls, specialist invocations, and conditional logic. Used for skills whose orchestration is too complex for declaration but too small to deserve a dedicated specialist.

In all three forms the procedure is **inspectable**, **testable**, and **bounded**. A skill cannot perform an action its manifest does not declare it will perform.

---

## 4. The Skill Registry

The Skill Registry is the catalog of every skill known to Nova. It lives at a known location in the Atlas (`tier_1_core/skill_registry/`) and is a Tier 1 (rare-write) artifact.

```
nova_memory/tier_1_core/skill_registry/
├── registry_index.md              # The atlas of skills. Every skill, its status, its version.
├── shipped/
│   ├── meeting_coordination.skill.yaml
│   ├── inbox_distillation.skill.yaml
│   ├── morning_brief.skill.yaml
│   ├── permanent_memory.skill.yaml
│   ├── dream_partner.skill.yaml
│   └── ...
├── user_installed/                # Skills the user explicitly added beyond the shipped set.
│   └── ...
├── proposed/                      # Manifests proposed but not yet promoted to active.
│   ├── price_monitor.proposed.yaml
│   └── ...
├── sandboxed/                     # Active for testing, not yet trusted in production.
│   └── ...
└── deprecated/                    # Removed from rotation, kept for audit.
    └── ...
```

The registry has four populations:

- **Shipped** — skills that come with Nova by default. These cover the five pillars from `PRD_V1.md` and a small set of operational skills (briefing, weekly review, memory ingestion).
- **User-installed** — skills the user explicitly added, either from a curated catalog or by writing/uploading a manifest themselves.
- **Proposed** — manifests that have been authored (by the user, by Nova, or by a partner) but have not yet been promoted to active.
- **Sandboxed / deprecated** — quarantine and graveyard. See §6.

The registry is queryable. The user, in the desktop app, can see *every skill Nova knows*, *every skill currently enabled for them*, and *what each skill is allowed to do*. There is no hidden capability.

---

## 5. The skill lifecycle

A skill moves through phases. The lifecycle is deliberately slow on the path from *proposed* to *active*, because the cost of an active skill that is wrong is very high.

```
   proposed  ──►  reviewed  ──►  sandboxed  ──►  active  ──►  deprecated
       │             │              │              │
       │             │              │              └── (user disables) ──► disabled
       │             │              └── (fails validation) ──► rejected
       │             └── (rejected at review) ──► rejected
       └── (auto-rejected for malformed manifest) ──► rejected
```

### 5.1. Proposed

A new manifest enters the registry as **proposed**. Three sources can propose a skill:

- **Built-in** — Nova ships with a curated set of proposed-then-active manifests. These pass review at build time.
- **User-authored** — the user (or a developer integrating with Nova) writes a manifest and submits it through the desktop app or API.
- **Agent-suggested** — Nova itself, observing a repeated user need, drafts a manifest and queues it for review. (See §8.3.)

A proposed skill is *visible but inactive*. Nova will not run it. The user will not see it offered.

### 5.2. Reviewed

A proposed skill must pass three checks:

1. **Schema validation.** Manifest is well-formed against the schema described in §3. Required fields present. Tool and specialist references resolve in the catalog.
2. **Capability audit.** The declared `tools_required`, `memory_access`, and `risk_level` are consistent with the procedure. A skill that asks for `email.send` access and claims `risk_level: low` is auto-flagged for human review.
3. **Identity check.** The skill's `provider` is verified. A `provider: nova_core` skill must be signed by the Nova distribution. A `provider: user` skill must be authored under the user's authenticated session.

User-authored and agent-suggested skills also pass through **explicit user review** in the desktop app — a one-screen summary of what the skill will be allowed to do, with a single decision: approve, reject, or modify.

A reviewed skill is ready for sandbox.

### 5.3. Sandboxed

A reviewed skill enters **sandbox** before it ever runs against the real world. In sandbox:

- The skill executes against a *replay* or *simulation* of recent inputs from the user's actual streams.
- Outputs are *captured but not delivered*. Drafts are not sent. Calendar events are not created. Memory writes go to a sandbox collection, not the live Atlas.
- The user can review the sandbox runs in the desktop app before promoting.

Sandbox is the moment the user sees, in concrete terms, what this skill will *do*. It is not a description; it is a behavior.

A skill that runs cleanly in sandbox for a defined period (or, with user override, immediately) gets promoted to active.

### 5.4. Active

An **active** skill is in production. Nova will:

- Offer it to the user (where appropriate to its `user_visible` flag).
- Invoke it from the main agent loop when the loop's planner selects it.
- Subject every invocation to the governance surface — the autonomy level, the hard constraints, the activity log.
- Continuously monitor for behavioral drift; if the skill starts producing outputs the user repeatedly rejects, the skill is auto-flagged for re-review.

Active skills are versioned. A new version of an active skill goes through the same lifecycle (proposed → reviewed → sandboxed → active) before replacing its predecessor.

### 5.5. Disabled, deprecated, rejected

- **Disabled** — the skill is registered but turned off by the user. Reversible at any time.
- **Deprecated** — the skill is no longer in the active rotation but is preserved for audit (because past actions reference it).
- **Rejected** — the skill failed review or sandbox. The manifest is preserved with the rejection reason; nothing about it executes.

The lifecycle is one-way except for `active ↔ disabled`. A deprecated skill must be re-proposed as a new version to come back; this prevents drift.

---

## 6. Safety, trust, and capability separation

The skill system is a power amplifier. It can also be a damage amplifier. The safety properties below are non-negotiable.

### 6.1. Risk-tiered execution

Every skill carries a `risk_level`. The risk level determines the autonomy level required to invoke the skill *without* user approval:

| Risk level | Examples | Default autonomy |
|---|---|---|
| **Low** | Memory queries, read-only summarization, classification, internal reflection | Autonomous |
| **Medium** | Drafting (email, replies, notes), proposing calendar holds, capturing tasks | Drafted (preview before send) |
| **High** | Sending external email, modifying others' calendars, anything involving money/contracts/legal/medical/family | Human-in-loop (always) |

The user can raise autonomy on a per-skill basis (within the limits the skill itself declares). The user *cannot* lower the safety floor. A `risk_level: high` skill always escalates, even if the user has set their global autonomy to "high."

### 6.2. Hard constraints

A skill manifest can declare `hard_constraints` — conditions that escalate to the user *regardless* of autonomy. These are the equivalent of "always require approval for X" and are never overridden by global settings.

Examples from the meeting coordination manifest in §3.1:

- *never_send_without_review when counterparty_relationship: new* — the first time Nova writes to a new person, the user always sees it first.
- *escalate_to_user when conflict_with: high_priority_meeting* — even with full autonomy, certain calendar events cannot be moved silently.

Hard constraints are part of the manifest, part of the review surface, and visible to the user in the skill's documentation. They cannot be hidden or quietly weakened.

### 6.3. Capability separation

A skill cannot do what it does not declare. The runtime enforces this structurally — the skill's procedure runs in a context where:

- Only the tools listed in `tools_required` are callable.
- Only the specialists listed in `specialists_required` are reachable.
- Memory access is limited to the collections listed in `memory_access`.

A skill that *attempts* to use an unlisted tool fails immediately and is logged as a violation. The drafter cannot send. The reader cannot write. The triage skill cannot author a contract. Capability separation is not a guideline; it is a runtime contract.

This is the structural form of the principle from `repo-analysis/nova-api/main-loop-spec.md`: *what an LLM cannot reach, it cannot misuse*.

### 6.4. Provenance for actions

Every action a skill takes generates an **action receipt** in the activity log. The receipt includes:

- The skill (id and version) that took the action.
- The trigger (what part of the loop invoked it, and from what input).
- The inputs the skill received.
- The action it produced (drafted, sent, created, modified).
- Whether the user approved it, edited it, or it was autonomous.
- Reversibility — is there an undo path?

The activity log is the user's window into what skills are doing. It is the empirical answer to *"what has Nova been up to."* No skill can act invisibly.

### 6.5. Quarantine and rollback

If a skill misbehaves — produces a result the user rejects N times in a window, or violates capability separation, or its sandbox simulation diverges from production — it is automatically moved to **quarantine**: a state in which the skill is preserved (manifest, history) but cannot run. Quarantine triggers a notice to the user and a re-review.

Rollback is always available. A skill version that turns out to be wrong gets rolled back to its last-known-good version. Older versions remain in `deprecated/` for that reason.

### 6.6. Self-authored skills are *proposals, not actions*

A subtle but critical point: when Nova drafts a new skill manifest in response to observing a user need (see §8.3), the draft is a **proposal**, not a deployment. It enters the registry as `proposed`. It cannot run. It will not run until the user reviews it. Nova does not extend its own active capabilities without the user's signature.

This is the line. Self-improving agents are exciting and dangerous; we keep the excitement and remove the danger by separating *authoring* (which Nova may do freely) from *enabling* (which only the user does).

---

## 7. How a skill executes

A skill invocation is a well-defined event with an audit trail. The flow:

```
[trigger]
   │
   ▼
[main loop selects a skill]
   │   (during PLAN — the planner picks the skill whose capability
   │    surface matches the intent and whose autonomy/risk budget allows it)
   ▼
[runtime resolves the skill]
   │   (loads manifest from registry, prepares the bounded execution
   │    context: tools, specialists, memory access, constraints)
   ▼
[procedure runs]
   │   (declarative / specialist-delegated / composed — see §3.3)
   │
   │   (every tool call passes through the Runtime Authority and is
   │    bounded by the skill's declared `tools_required`)
   ▼
[outputs produced]
   │   (drafts, proposed events, queued sends, memory writes — all
   │    routed through the appropriate guard, depending on risk level)
   ▼
[GUARD checks]
   │   (autonomy level, hard constraints, capability separation;
   │    high-risk outputs escalate to user; low-risk go through;
   │    medium-risk get drafted for one-tap approval)
   ▼
[PERSIST]
   │   (action receipt to activity log; memory writes committed;
   │    skill version + trigger context recorded with the result)
   ▼
[result delivered to the loop]
```

This is the same flow whether the skill is a 3-step memory query or a multi-day meeting coordination. The shape does not change with complexity. That uniformity is what makes the system auditable.

### 7.1. Where this lives in the agent loop

A skill is *selected* during the **PLAN** stage of the main loop and *executed* during **ROUTE**. The GUARD stage enforces the skill's governance surface. The PERSIST stage writes the action receipt.

In other words: the skill system *is the planner's vocabulary*. Without the registry, the planner has nothing to choose from. With the registry, the planner picks from a catalog of well-described, well-bounded capabilities — exactly the way a senior person picks the next move from a known set of options, never improvising what the move *is*.

### 7.2. How specialists fit in

A skill that needs reasoning delegates to a specialist (the advisor pattern). The skill manifest names the specialist; the specialist is wired up at boot from `nova_neo` Python code. Specialists are *engineering artifacts* — they live in the codebase. Skills are *declarative manifests* — they live in the registry. The skill says "talk to the scheduling specialist." The specialist is the code that actually reasons.

A specialist can be reused across skills. The `email_drafter` specialist is invoked by `meeting_coordination`, `inbox_distillation`, and `morning_brief` — three skills, one specialist.

### 7.3. How tools fit in

Tools are reachable to a skill *only if* listed in `tools_required`. The Runtime Authority enforces this at dispatch time. The skill's procedure (or its specialist) calls the tool through the standard Tool Contract v2 invocation — the skill system does not introduce a parallel tool path. Skills *use* the tool layer; they do not replace it.

This is intentional. The tool layer is where transactional safety, idempotency, and contract validation live. The skill layer rides on top of it.

---

## 8. Acquiring new skills

There are three pathways for new skills to enter the registry.

### 8.1. Shipped (built-in)

Nova ships with a curated set of skills. These cover the five pillars (`PRD_V1.md` §7) and a small set of operational skills:

- `meeting_coordination` — Pillar 1
- `inbox_distillation` — Pillar 2
- `task_capture` and `morning_brief` — Pillar 3
- `memory_query`, `memory_ingest`, and `memory_correct` — Pillar 4
- `intention_check` and `weekly_review` — Pillar 5
- `daily_close_out`, `agent_inbox_handler`, `escalation_handler` — operational

Shipped skills are versioned in the codebase. Their manifests live in `nova_neo/skills/manifests/` and are loaded into the registry on boot.

### 8.2. User-installed

A user (or an integrator) can write or upload a manifest. The manifest passes the same review pipeline as any other skill (schema validation → capability audit → user review → sandbox → active). User-installed skills are scoped to that user; they do not affect anyone else.

A small example: a user who wants Nova to monitor a subreddit for mentions of their company writes (or has Nova draft) a manifest declaring:
- a `web_fetch` tool requirement,
- a `text_classifier` specialist requirement,
- read-only memory access,
- daily run frequency,
- output format: a single line into the morning brief.

That manifest goes through review and sandbox like any other. After two weeks of clean sandbox runs, it is promoted to active. From the user's perspective, "monitor that subreddit" became a skill.

### 8.3. Agent-suggested

This is the most powerful and most carefully bounded pathway. When Nova observes a *repeated user need* that no current skill addresses, it drafts a candidate manifest and **proposes** it.

A concrete example of how this might unfold:

1. **Observation.** Over three weeks, the user repeatedly asks Nova in chat: *"can you check the price of [stock] today?"* / *"what about now?"* / *"alert me if it drops below $X."* Nova has logged each of these in the message stream.
2. **Pattern detection.** A periodic reflection loop (the `pattern_observer` specialist) notices the recurrence and tags it as a candidate for skill formalization.
3. **Drafting.** Nova generates a manifest — `price_monitor.proposed.yaml` — declaring the tools it would need (`web_fetch`, `notification_send`), the memory access (read user_preferences for thresholds, write to journal observations), the risk level (low), and the procedure.
4. **Proposal.** The manifest enters `proposed/` in the registry. A line appears in the next morning brief: *"I noticed you've asked me to check stock prices five times this month. I drafted a skill called Price Monitor that would handle this on a schedule. Want to review it?"*
5. **User review.** The user opens the desktop app, sees the manifest in the same one-screen review surface that all proposed skills go through, and approves it (or edits, or rejects).
6. **Sandbox and promotion.** Standard pipeline.

Nova does not skip any step of the lifecycle for skills it authored itself. The proposal is the most it can do unilaterally. Everything past `proposed` requires the user.

Agent-suggested skills are also rate-limited. Nova may propose at most one per week, and proposals must clear a threshold of observed need (defined in operational settings). The system does not flood the user with speculative manifests.

---

## 9. Skills and the Memory Atlas

Skills and memory are tightly coupled. A skill's `memory_access` declaration is the *only way* it touches the Atlas. Read access is bounded; write access is bounded; cross-tier access is explicit.

The most valuable consequence: when the user reviews what a skill *is*, they are simultaneously reviewing what part of their memory it *touches*. This is the privacy surface, made structural. A skill that "drafts replies to family contacts" can only reach the family contacts subtree; if it tries to reach `professional/clients/`, the runtime refuses and logs the violation.

This also makes pruning safer. When a user removes a contact, the skills that referenced that contact see the removal as a clean data event, not a special-case outage.

---

## 10. Examples — three skills walked through

To make the abstractions concrete, three short walkthroughs.

### 10.1. `meeting_coordination` (shipped, high impact)

A user receives an email asking for a 30-minute meeting next week.

- The main loop's INGRESS stage lands the email in `tier_3.streams.email.inbox_primary/`.
- TRIAGE classifies it as a scheduling request.
- PLAN selects `meeting_coordination` (the skill whose capability surface matches "scheduling request").
- The skill resolves: tools (`calendar.find_free_slots`, `contacts.lookup`, `email.draft`), specialist (`scheduling_specialist`), memory access (preferences, calendar, contacts).
- The procedure runs:
  1. Specialist reads user preferences and calendar.
  2. Specialist proposes three candidate slots.
  3. Specialist drafts a polite reply.
- GUARD: counterparty is a known professional contact, autonomy is "drafted" for medium-risk. Output goes to the drafted-replies queue with one-tap approval.
- The user approves on Telegram. The skill, on approval, sends the email and updates `tier_4.events` (a tentative event) and `tier_3.contacts.interactions` (a touchpoint).
- Action receipt lands in the activity log: *skill `meeting_coordination@1.0.0`, triggered by inbound email, drafted reply, sent on approval at 15:42*.

### 10.2. `morning_brief` (shipped, scheduled)

Every morning at the user's preferred time:

- A scheduled trigger fires.
- The main loop selects `morning_brief`.
- The skill reads: today's events (Tier 4), today's docket (Tier 4), overnight inbox (Tier 3), recent journal observations (Tier 4), Core Dreams (Tier 2), inferred preferences for brief format (Tier 2).
- The skill assembles a structured summary using the `briefing_specialist`.
- GUARD: low risk, autonomous.
- Output: rendered as Telegram message + desktop card + iOS widget. Action receipt logged.

The user opens Telegram, reads 90 seconds, gets on with their day.

### 10.3. `price_monitor` (agent-suggested, user-installed)

The walkthrough from §8.3. The user approved it; it ran in sandbox for a week (using fake price data and observing what the user would have wanted alerted on); it was promoted; now it runs daily and surfaces a line in the morning brief if any tracked threshold is crossed.

The same skill, three months later, the user no longer cares about — they disable it from the desktop app's skills view in two clicks. The manifest stays in `user_installed/`, in `disabled` state, ready to re-enable if the need returns.

---

## 11. Versioning the skill system

Two layers of versioning matter:

- **Schema version** — the version of the manifest format itself. This document describes schema 1.0. A new schema version is a versioned ADR; old manifests are migrated lazily.
- **Skill version** — every skill has a semantic version. Patch versions for bug fixes, minor for additive changes, major for behavior changes. Major-version upgrades go through the full lifecycle again.

A user is always running a *specific version* of a *specific skill*. The activity log records which version was used. Reproducibility is a property the system provides, not an aspiration.

---

## 12. What this document does not cover

Deliberate omissions for V1, recorded so they are not forgotten:

- **A marketplace of community skills.** V1 only handles shipped, user-installed (private), and agent-suggested skills. A curated marketplace where users browse skills authored by other users or partners is a future concern. The manifest schema is designed to support it, but the trust, signing, and review infrastructure for it is not part of V1.
- **Cross-user skills.** A skill defined for one user does not affect any other user. Future *household* or *team* contexts will need rules for shared skills.
- **Skill composition.** A skill that bundles other skills (e.g., a "weekly review" skill that orchestrates `journal_query`, `task_summary`, `event_summary`) is supported in principle but not formalized in the manifest schema until V1.1.
- **Pricing / metering.** A skill that calls expensive external services may need usage controls. V1 enforces nothing automatic; this is operational and reportable.
- **Capability discovery from tools.** When a new tool is added to the Runtime Authority, the skill system does not automatically generate skill manifests around it. A human (or Nova as a proposer) authors the manifest. Auto-skill-generation from tools is a future possibility, gated on safety review.

---

## 13. The line the skill system holds

The skill system is the layer where Nova's surface area expands. That makes it also the layer where its risk surface expands. The single sentence that governs it:

> **No new behavior runs against the user's life until it has been declared, reviewed, sandboxed, and approved.**

Capability is cheap. Trust is what we are building. The skill system is how we expand the first without spending the second.

— end of document —
