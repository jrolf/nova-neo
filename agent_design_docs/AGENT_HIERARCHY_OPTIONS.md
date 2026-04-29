# Nova — Sub-Agent Hierarchy Options

Three candidate topologies for organizing Nova as a supervisor-with-subagents system. Each follows the **advisor-multi-agent** pattern: a central orchestrator delegates to a small set of specialist sub-agents, each wrapped as a tool from the orchestrator's perspective. Sub-agents may have their own sub-agents or tools, but at every node there are at most ~12 children.

This document is a thinking artifact, not a final pick. Read all three; the goal is to understand the trade-offs of three **organizing principles**, not to converge prematurely on one tree.

---

## 1. Constraints (recap)

1. **Top-level fanout ≤ 10.** Nova-the-orchestrator delegates to no more than 10 specialist sub-agents.
2. **Per-node fanout ≤ 12.** Every sub-agent has at most 12 children (sub-agents + direct tools combined).
3. **Multi-parent allowed.** A sub-agent (e.g. a Memory specialist) may be called by many parents.
4. **Acyclic dependency graph.** No cycles. If A can call B, B must not be able to call A — directly or transitively.
5. **Cover the full behavioral surface.** Every capability in the Five Pillars and the cross-cutting concerns must land somewhere in the tree.

The advisor pattern means each sub-agent is reached by the parent calling a single typed tool (`ask_<specialist>(request) -> result`). The parent does not see the specialist's internal tools or sub-agents. Context isolation is preserved by default.

---

## 2. The capability surface to cover

Below is the full universe of Nova capabilities each topology must accommodate, grouped for cross-checking against each proposal.

| Group | Capabilities |
|---|---|
| **Meetings** (Pillar 1) | calendar read; slot proposal; conflict detect; reschedule cascade; travel + tz math; prep notes; pattern detection; counter-party negotiation in agent's inbox |
| **Inbox** (Pillar 2) | categorize; summarize threads; draft replies in user's voice; triage by relationship; sensitive-thread flag; routine sequestration; thread state tracking |
| **Tasks** (Pillar 3) | passive commitment capture; counter-party tracking; priority weighting against dreams; today docket; auto-completion; external nudging; aging triage; victory log |
| **Memory** (Pillar 4) | continuous ingestion; relational graph retrieval; vector recall; cross-context recall; inferred connections; decision preservation; inspectable / editable; provenance trails; forget-on-demand |
| **Dreams** (Pillar 5) | hold dreams; window-of-opportunity surfacing; pattern-friction observation; alignment-win acknowledgment; direct dream-partner conversation; dream evolution; weekly review |
| **Surfaces** | morning brief; end-of-day close-out; pre-meeting prep card; threads view; memory view; activity log |
| **Channels** | Telegram, SMS, Slack, dashboard, email-to-user, agent's inbox (`<user>@assist.nova.app`) |
| **Cross-cutting** | one voice (calibrated by audience); trust ramp + autonomy levels; capability separation (drafter ≠ sender); approval/preview composition; outbound Guardian; onboarding; settings |
| **Time** | cron + scheduled triggers; follow-up scheduling; TTL expirations |

Notation used in the trees below:

- `agent/` — a sub-agent (its own LLM context; reached via `ask_<name>`)
- `tool` — a leaf capability (function call, no LLM)
- `↗ shared:<name>` — multi-parent reference; the same sub-agent reachable from multiple places. The shared sub-agent is defined once and listed in **Multi-parent shared agents** for each strategy.

---

## 3. Strategy A — Pillar-Native (organize by user-visible domain)

**Organizing principle.** Each top-level sub-agent maps directly to a user-visible kind of work — close to the five pillars themselves, plus the surfaces and channels that cross all five.

**The theory.** Users, designers, and product people already think in pillars. If the tree mirrors the product mental model, debugging a user-reported bug ("Nova messed up scheduling with Andrei") localizes immediately to one sub-agent. Cross-pillar synthesis (the morning brief) becomes its own specialist that *reads from* the pillar agents.

### 3.1 Topology

```
nova/                                                     [orchestrator]
├── meetings-agent/                                       Pillar 1
│   ├── calendar_read
│   ├── slot_propose
│   ├── conflict_detect
│   ├── timezone_math
│   ├── reschedule_cascade
│   ├── prep_compose
│   ├── pattern_detect
│   ├── agent-inbox-negotiator/         [child sub-agent]
│   │   ├── thread_track
│   │   ├── draft_external_reply
│   │   └── ↗ shared:communication-agent
│   ├── ↗ shared:memory-agent
│   └── ↗ shared:communication-agent
│
├── inbox-agent/                                          Pillar 2
│   ├── thread_read
│   ├── thread_search
│   ├── thread_label
│   ├── thread_summarize
│   ├── relationship_classify
│   ├── sensitive_detect
│   ├── reply_draft
│   ├── routine_sequester
│   ├── ↗ shared:memory-agent
│   ├── ↗ shared:tasks-agent (write commitments only)
│   └── ↗ shared:communication-agent
│
├── tasks-agent/                                          Pillar 3
│   ├── commitment_extract
│   ├── task_create / task_update / task_close
│   ├── docket_compose
│   ├── nudge_compose
│   ├── aging_triage
│   ├── victory_log_write
│   ├── auto_complete_detect
│   ├── ↗ shared:memory-agent
│   └── ↗ shared:communication-agent (for nudges)
│
├── memory-agent/             [SHARED LEAF — multi-parent] Pillar 4
│   ├── graph_query
│   ├── graph_write
│   ├── vector_search
│   ├── vector_index_write
│   ├── decision_record
│   ├── memory_edit
│   ├── memory_forget
│   └── provenance_render
│
├── dream-partner-agent/                                  Pillar 5
│   ├── dream_read / dream_write / dream_evolve
│   ├── window_of_opportunity_find
│   ├── pattern_friction_observe
│   ├── alignment_win_detect
│   ├── weekly_review_compose
│   ├── ↗ shared:memory-agent
│   ├── ↗ shared:tasks-agent (read-only)
│   └── ↗ shared:meetings-agent (read-only)
│
├── briefing-agent/                                       Surfaces
│   ├── morning_brief_compose
│   ├── eod_closeout_compose
│   ├── prep_card_compose
│   ├── ↗ shared:meetings-agent
│   ├── ↗ shared:inbox-agent
│   ├── ↗ shared:tasks-agent
│   ├── ↗ shared:dream-partner-agent
│   └── ↗ shared:memory-agent
│
├── onboarding-agent/                                     Onboarding + settings
│   ├── dream_capture_dialog
│   ├── autonomy_set
│   ├── contact_import
│   ├── channel_link
│   ├── preference_set
│   └── ↗ shared:memory-agent
│
└── communication-agent/      [SHARED LEAF — multi-parent] Channels + voice
    ├── telegram_send
    ├── sms_send
    ├── slack_send
    ├── email_send_to_user
    ├── email_send_external
    ├── agent_inbox_post
    ├── voice_calibrate
    ├── approval_preview_render
    └── outbound_guardian (regex/NER validators)
```

**Top-level fanout: 8.** Within budget.

### 3.2 Multi-parent shared agents (all leaves; no cycles)

| Shared agent | Called by | Why this is acyclic |
|---|---|---|
| `memory-agent/` | meetings, inbox, tasks, dream-partner, briefing, onboarding | Has tools only — no outbound calls to any other sub-agent. Pure leaf. |
| `communication-agent/` | meetings, inbox, tasks, dream-partner, briefing, agent-inbox-negotiator | Same: leaf. Holds channel-send tools and the outbound Guardian. |
| `tasks-agent/` (write-commitment only) | inbox, dream-partner | Inbox writes new commitments to tasks. Tasks does **not** call inbox (its nudges go through `communication-agent` directly), so no `inbox→tasks→inbox` loop. |

**Cycle avoidance rule for this topology.** The pillar agents never call each other directly *except* through one well-defined direction: Inbox → Tasks (commitment write), Briefing → all four operational pillars (read), Dream Partner → Tasks/Meetings (read). There is no path that ever lands back at the caller.

### 3.3 Capability coverage

Every capability in §2 maps to a node in the tree:

| Group | Lives in |
|---|---|
| Meetings | `meetings-agent/` and `agent-inbox-negotiator/` |
| Inbox | `inbox-agent/` |
| Tasks | `tasks-agent/` |
| Memory | `memory-agent/` (single source of truth) |
| Dreams | `dream-partner-agent/` |
| Surfaces | `briefing-agent/` |
| Channels | `communication-agent/` |
| Voice + Guardian | `communication-agent/` (outbound is the only place text leaves the system) |
| Onboarding + settings | `onboarding-agent/` |
| Time + scheduling | folded into each pillar (each owns its own follow-ups via `communication-agent` + a generic scheduler tool, or could be split out as its own 9th agent if cron logic grows) |

### 3.4 Example request flow

User: *"Set up a 30-min intro between me and Andrei next week, and also remind me to send the deck on Friday."*

1. Nova-orchestrator receives the message; the loop's PLAN stage emits two steps.
2. Step 1 → `ask_meetings_agent("30-min intro with Andrei next week")`.
   Meetings agent: `calendar_read` → `slot_propose` → drafts hold; calls `↗ communication-agent` to send invite email; writes commitment back through `↗ tasks-agent`.
3. Step 2 → `ask_tasks_agent("remind me to send the deck on Friday")`.
   Tasks agent: `task_create` → schedules a Friday-morning surfacing.
4. Nova synthesizes a single confirmation and replies via the channel the user came in on.

### 3.5 Strengths

- **Mental-model match.** The tree reads like the product spec. Onboarding a new engineer takes minutes.
- **Localized debugging.** A bug in scheduling has one suspect.
- **Pillar-by-pillar evolution.** You can ship and harden one pillar at a time without disturbing the others.

### 3.6 Weaknesses

- **Drafter / sender separation is per-pillar.** Each pillar agent does its own drafting internally and reaches `communication-agent` only at send. Capability separation is enforced *across the boundary* (only `communication-agent` holds send tools) but the drafter and sender are not separate agents — they are stages inside one agent.
- **Cross-pillar work duplicates code.** Both `inbox-agent` and `tasks-agent` need a "voice in user's tone" composer; both end up implementing similar logic.
- **Briefing agent is a god-reader.** It reaches into every pillar, which makes it easy to bloat.

---

## 4. Strategy B — Cognitive-Roles (organize by what kind of thinking)

**Organizing principle.** Each top-level sub-agent owns a *cognitive role* — a kind of thinking — not a domain. Domain knowledge lives in *shared reader tools* that any role can pull from, and in *channel-specific sender tools* that only the Sender role holds.

**The theory.** From `cogitive_roles.md`: agency is more reliable when distinct cognitive capacities (planning, drafting, reviewing, sending) are separate roles with separate tools. The five pillars are then *behaviors* that emerge from how the roles compose, not nodes themselves.

### 4.1 Topology

```
nova/                                                     [orchestrator]
├── triager/                  fast cheap classification (Haiku)
│   └── (no tools — single LLM call only)
│
├── planner/                  decomposes the turn into Steps
│   └── (no tools — structured-output LLM only)
│
├── researcher/               read-only fact gathering (ReAct)
│   ├── ↗ shared:calendar-reader
│   ├── ↗ shared:email-reader
│   ├── ↗ shared:contacts-reader
│   ├── ↗ shared:tasks-reader
│   ├── ↗ shared:web-and-date-reader
│   ├── ↗ shared:memory-agent
│   └── ask_user (clarifying question)
│
├── drafter/                  composes any outbound prose
│   ├── voice_calibrate
│   ├── tone_for_relationship
│   ├── format_for_channel (telegram vs. email vs. dashboard)
│   └── ↗ shared:memory-agent (voice samples; relationship history)
│
├── reviewer/                 validates drafts vs frozen facts + policy
│   ├── policy_lookup
│   ├── entity_verifier
│   └── ↗ shared:memory-agent
│
├── guardian/                 post-hoc validators on every outbound msg
│   ├── unbacked_promise_detect
│   ├── hallucinated_entity_detect
│   ├── json_leak_detect
│   ├── policy_violation_detect
│   └── safe_fallback_compose
│
├── sender/                   the only node with side-effect channel tools
│   ├── email_send
│   ├── calendar_write
│   ├── task_write
│   ├── telegram_send
│   ├── sms_send
│   ├── slack_send
│   ├── agent_inbox_post
│   ├── memory_writer  (records the send in memory)
│   └── activity_log_append
│
├── reflector/                alignment, drift, dream observations
│   ├── pattern_detect
│   ├── window_of_opportunity_find
│   ├── alignment_score
│   ├── dream_read / dream_write / dream_evolve
│   ├── ↗ shared:tasks-reader
│   ├── ↗ shared:calendar-reader
│   ├── ↗ shared:email-reader
│   └── ↗ shared:memory-agent
│
├── scheduler/                cron + follow-ups + TTL
│   ├── cron_register
│   ├── followup_enqueue
│   └── ttl_expirer
│
└── memory-agent/             [SHARED LEAF — multi-parent]
    ├── graph_query / graph_write
    ├── vector_search / vector_index_write
    ├── decision_record
    ├── memory_edit / memory_forget
    └── provenance_render
```

Plus a small **shared reader layer** that lives outside the role tree, used by `researcher/` and `reflector/`:

```
shared-readers/                 (not sub-agents — leaf tool bundles)
├── calendar-reader            [calendar_read, conflict_detect, tz_math]
├── email-reader                [thread_read, thread_search, thread_summarize, sensitive_detect]
├── contacts-reader             [contact_lookup, relationship_classify]
├── tasks-reader                [task_search, docket_read, victory_read]
└── web-and-date-reader         [web_search, get_date_info]
```

**Top-level fanout: 9 sub-agents + memory-agent = 10.** At the limit but compliant.

### 4.2 Multi-parent shared agents (no cycles)

| Shared | Called by | Acyclic because |
|---|---|---|
| `memory-agent/` | researcher, drafter, reviewer, reflector, sender (write only) | Pure leaf. |
| `calendar-reader`, `email-reader`, `contacts-reader`, `tasks-reader`, `web-and-date-reader` | researcher, reflector | Tool bundles, no LLM, no outbound calls. |

The role agents never call each other. The orchestrator threads outputs of one role into the input of the next: `triager → planner → researcher → drafter → reviewer → guardian → sender`. The graph (i.e. the orchestrator's loop) owns transitions; lateral calls between roles are forbidden.

### 4.3 Capability coverage

| Group | Realized as |
|---|---|
| Meetings | `researcher` reads calendar; `drafter` composes invite text; `sender` calls `calendar_write` + `email_send`; `reflector` finds drift in scheduling patterns. |
| Inbox | `researcher` reads/searches threads; `drafter` composes replies; `reviewer` validates; `sender` sends; `reflector` notices "you've taken on three new client threads". |
| Tasks | `researcher.tasks-reader` for queries; `sender.task_write` for mutation; `reflector` does priority weighting against dreams; `scheduler` handles aging surfacing. |
| Memory | `memory-agent/` directly (and `sender.memory_writer` for committed writes). |
| Dreams | `reflector/` is where Dream-Partner lives in this topology. Voice is `drafter.voice_calibrate`. |
| Surfaces (briefing, prep card, EOD) | `researcher` gathers material; `drafter` composes; `sender` delivers. The briefing isn't its own agent — it's a planner-template that exercises the standard pipeline with a "compose-brief" step. |
| Channels | `sender/` exclusively. |
| Voice + Guardian | `drafter` writes in voice; `guardian` validates outbound. |
| Onboarding + settings | A planner template that orchestrates `researcher` (read existing) → `drafter` (compose dialog) → `sender` (write settings to memory). |
| Time | `scheduler/` exclusively. |

### 4.4 Example request flow

User: *"Set up a 30-min intro between me and Andrei next week."*

1. Nova-orchestrator → `triager` → not exit, full loop.
2. → `planner` → Step 1: `intent=meeting_setup, required_facts=[contact:andrei, calendar:next_week]`.
3. → `researcher` → calls `contacts-reader` and `calendar-reader` and `memory-agent`. Returns frozen facts.
4. → `drafter` → composes invite email body.
5. → `reviewer` → validates against frozen facts. Approves.
6. → `guardian` → no unbacked promises, entities all backed. Pass.
7. → `sender` → `calendar_write` (tentative hold) + `email_send` + `memory_writer`.
8. → `scheduler` → enqueue follow-up if no reply within 48h.
9. Nova synthesizes confirmation; replies via inbound channel.

### 4.5 Strengths

- **Capability separation is structural.** The drafter literally cannot send (no send tool in its tool list). The sender has no LLM-of-its-own to interpret intent. This is the strongest realization of "safety = property of the import graph".
- **Reuse.** A "compose in user's voice" primitive lives in one place (`drafter`) and serves email, telegram, prep cards, dream-partner messages, and morning briefs.
- **Clean memory ownership.** One `memory-agent`, called by everyone, written by exactly one place (`sender`).
- **Maps directly onto the loop spec.** The roles ≈ the stages.

### 4.6 Weaknesses

- **Less natural for product/UX folks.** "Where does the email logic live?" doesn't have a single answer; it's distributed across researcher.email-reader + drafter + sender.email_send.
- **Pillars are *emergent*, not nodes.** A new pillar feature ("inbox sensitive-flag UX") requires changes to several role agents. There's no single "inbox agent" to extend.
- **Orchestrator works harder.** Nova's loop is responsible for sequencing role-to-role. In Strategy A, the meetings-agent owns its own internal flow; here the orchestrator owns all flows.

---

## 5. Strategy C — Trust-Gradient (organize by what the agent is allowed to do)

**Organizing principle.** Sub-agents are partitioned by *capability tier* — what category of effect they're permitted. Inner tiers are read-only; outer tiers can mutate. The orchestrator threads work outward: read first, compose, validate, then mutate. Domain expertise lives in tools attached to whichever tier needs that domain at that moment.

**The theory.** The hardest correctness property in an autonomous system is "the agent didn't do something it wasn't supposed to". If the *only* agent that can write is the Mutators agent, and the Mutators agent has no LLM creativity (it executes typed envelopes), then the safety property is graph-enforced regardless of how clever the model gets.

### 5.1 Topology

```
nova/                                                     [orchestrator]
│
├── senses-agent/                READ-ONLY  ─────────────┐
│   ├── calendar_read            (Pillar 1 reads)        │
│   ├── thread_read                                      │
│   ├── thread_search                                    │
│   ├── thread_summarize          (Pillar 2 reads)       │
│   ├── contact_lookup                                   │
│   ├── task_search                                      │
│   ├── docket_read               (Pillar 3 reads)       │
│   ├── dream_read                (Pillar 5 reads)       │
│   ├── web_search                                       │
│   ├── get_date_info                                    │
│   ├── ↗ shared:memory-agent (read paths only)          │
│   └── ask_user                                         │
│                                                        │
├── composers-agent/             PURE COMPUTE; NO I/O ◀──┘
│   ├── reply_drafter            (composes email replies)
│   ├── invite_drafter           (composes meeting invites)
│   ├── nudge_drafter            (composes follow-up emails)
│   ├── prep_card_composer       (pre-meeting context)
│   ├── brief_composer           (morning + EOD briefings)
│   ├── alignment_observer       (Dream-Partner phrasings)
│   ├── memory_summarizer        (turn-summary for RAG)
│   ├── voice_calibrator
│   ├── tone_for_relationship
│   └── ↗ shared:memory-agent (read only)
│
├── reviewers-agent/             NO I/O
│   ├── plan_critic              (cheap Haiku gate on Plan)
│   ├── draft_reviewer           (validates a draft vs frozen facts)
│   ├── outbound_guardian        (regex/NER + policy check on every outbound)
│   ├── policy_lookup
│   └── ↗ shared:memory-agent (read only)
│
├── mutators-agent/              WRITE-AUTHORIZED
│   ├── email_send
│   ├── calendar_write           (create / update / cancel events)
│   ├── task_writer              (create / update / close tasks)
│   ├── telegram_send
│   ├── sms_send
│   ├── slack_send
│   ├── agent_inbox_post
│   ├── settings_write
│   ├── activity_log_append
│   ├── scheduler_enqueue        (cron + follow-ups + TTL)
│   └── ↗ shared:memory-agent (write paths only)
│
└── memory-agent/                [SHARED LEAF — multi-parent]
    ├── graph_query / graph_write
    ├── vector_search / vector_index_write
    ├── decision_record
    ├── memory_edit / memory_forget
    └── provenance_render
```

**Top-level fanout: 5.** Comfortably within budget.

### 5.2 Multi-parent shared agents (no cycles)

| Shared | Called by | Acyclic because |
|---|---|---|
| `memory-agent/` | senses, composers, reviewers, mutators (write paths) | Leaf. The only sub-agent that bridges read and write — but it does so *over its own substrate only*. It cannot trigger an email or a calendar event. |

The four tier agents do not call each other. Tier-to-tier transitions are owned exclusively by Nova-the-orchestrator: the orchestrator runs `senses → composers → reviewers → mutators` and threads outputs through. Lateral calls between tiers are forbidden — this is the entire point of the partition.

### 5.3 Capability coverage

| Group | Realized as |
|---|---|
| Meetings | `senses.calendar_read` + `senses.contact_lookup` → `composers.invite_drafter` → `reviewers.draft_reviewer` → `mutators.calendar_write` + `mutators.email_send`. |
| Inbox | `senses.thread_read/search/summarize` + `senses.contact_lookup` → `composers.reply_drafter` → `reviewers.draft_reviewer` → `mutators.email_send`. Sensitive-flag is `reviewers.policy_lookup`. |
| Tasks | `senses.task_search` → `composers.nudge_drafter` (for outbound nudges only — most task ops are direct mutations) → `reviewers.draft_reviewer` (for nudges) → `mutators.task_writer` / `mutators.email_send`. |
| Memory | `memory-agent/` exclusively. |
| Dreams | `senses.dream_read` + `senses.task_search` + `senses.calendar_read` → `composers.alignment_observer` → `reviewers.draft_reviewer` (on the observation text) → `mutators.telegram_send`. Dream evolution is `mutators.settings_write`. |
| Surfaces (briefing, prep) | `senses.*` (gather) → `composers.brief_composer` / `composers.prep_card_composer` → `mutators.telegram_send`. No reviewer needed for read-back of own state. |
| Channels | `mutators/` exclusively. |
| Voice | `composers.voice_calibrator` + `composers.tone_for_relationship`. |
| Guardian | `reviewers.outbound_guardian`. |
| Onboarding + settings | `composers.*` (compose dialog) → `mutators.settings_write` + `mutators.task_writer` for any setup tasks. |
| Time | `mutators.scheduler_enqueue`. |

### 5.4 Example request flow

User: *"Set up a 30-min intro between me and Andrei next week."*

1. Nova-orchestrator runs PLAN; emits step `intent=meeting_setup`.
2. → `senses-agent` ("find Andrei's contact, my next-week availability, last interaction context"). Returns frozen facts.
3. → `composers-agent` (`invite_drafter` with frozen facts). Returns `DraftArtifact`.
4. → `reviewers-agent` (`draft_reviewer` on the artifact). Returns `approve_send`.
5. → `reviewers-agent` (`outbound_guardian` on the body). Returns `pass`.
6. → `mutators-agent` (build `SendEnvelope` from the artifact; call `calendar_write` + `email_send` + `activity_log_append` + `scheduler_enqueue` for follow-up).
7. Nova synthesizes confirmation and replies via inbound channel.

### 5.5 Strengths

- **Strongest capability-separation guarantee.** A composer cannot send. A sender has no LLM. A reviewer cannot write. The four tiers are firewalled from each other; only the orchestrator threads data across.
- **Easiest to audit for safety.** "Who can write to the user's calendar?" answer: exactly one node (`mutators.calendar_write`) in the entire system.
- **Smallest top-level fanout.** Five sub-agents at the top is manageable for the orchestrator's prompt and routing.
- **Aligns one-to-one with the loop spec.** Stages 6–7 (gather, freeze) ≈ senses; stage 8 chat/draft ≈ composers; stages 5+9 ≈ reviewers; stage 8 write/sender + stage 10 ≈ mutators.

### 5.6 Weaknesses

- **Domain knowledge is diffuse.** "Calendar logic" is split across `senses.calendar_read`, `composers.invite_drafter`, and `mutators.calendar_write`. There's no calendar-agent whose owner is the calendar expert.
- **Composers risks bloat.** All drafting prose in the system lives in one sub-agent's tool list. As Nova grows new composing tasks, composers grows. (Rule: when it hits 12 tools, split into `composers/external` and `composers/internal`.)
- **Less intuitive for product folks.** Discussions like "let's improve the meeting prep" don't map to a single agent.
- **Operationally smaller agents are fatter.** Senses is the only place the orchestrator does any "gathering" — so any new read source goes there until you start splitting.

---

## 6. Comparative summary

| Dimension | Strategy A (Pillar-Native) | Strategy B (Cognitive-Roles) | Strategy C (Trust-Gradient) |
|---|---|---|---|
| **Top-level fanout** | 8 | 9 + memory = 10 | 5 |
| **Mental-model match for product** | Highest — mirrors the pillars | Low — pillars are emergent | Low — tiers are mechanical |
| **Capability separation guarantee** | Medium (per-pillar boundary) | Strong (role-by-role) | Strongest (graph-firewalled tiers) |
| **Code reuse for drafting/sending** | Low — each pillar reimplements | High — one drafter, one sender | High — one composers tier, one mutators tier |
| **Localized debugging of pillar bugs** | Best — bug → one agent | Worst — bug spans roles | Middle — bug spans tiers |
| **Onboarding new engineer** | Easy | Medium | Medium |
| **Risk of agent bloat** | Briefing-agent bloats (god-reader) | Sender bloats (every channel + write) | Composers bloats (every drafting task) |
| **Memory architecture** | One leaf; multi-parent | One leaf; multi-parent | One leaf; multi-parent |
| **Maps onto the loop spec** | Loosely (loop runs *inside* each pillar) | Tightly (roles ≈ stages) | Tightly (tiers ≈ stage classes) |
| **Where Dream Partner lives** | Its own pillar agent | Folded into `reflector` | Composer (alignment_observer) + sense (dream_read) + mutator (settings_write) |

### 6.1 Where each strategy leaks

- **Strategy A leaks at cross-pillar handoffs.** The morning brief pulls from five pillar agents; debugging "why did the brief say X" walks through five contexts.
- **Strategy B leaks at the orchestrator.** Nova's prompt and routing logic carry all the cross-role sequencing; the orchestrator becomes the centerpiece of complexity.
- **Strategy C leaks at domain expertise.** "Where does the calendar specialist live" has no answer — the calendar specialist is *distributed* across three tiers.

### 6.2 Where each strategy is strongest

- **A is strongest when the team thinks pillar-first**, when most evolution is *within* a pillar (most bugs are scoped), and when product/UX coupling is the binding constraint.
- **B is strongest when correctness-by-construction is the binding constraint**, when you have many channels and many drafting flavors, and when you want a single composer for "user voice" that all surfaces share.
- **C is strongest when safety auditability is the binding constraint** — when you must be able to prove, mechanically, that no creative agent can mutate without passing through a reviewer, and when "who's allowed to send?" must be answerable in seconds.

---

## 7. Hybrid worth considering

The three are not mutually exclusive. A defensible production design is a hybrid:

- **Top-level shape from C** (Trust-Gradient — strongest safety story).
- **Composers internally organized by A** (Pillar-Native — composers contains `meetings-composer/`, `inbox-composer/`, `dream-composer/` etc., so domain expertise is preserved).
- **Senses internally organized by domain readers** (per Strategy B's shared-reader layer — one calendar-reader, one email-reader, etc.).
- **Memory and Mutators stay flat** (no further sub-trees; both are leaf service tiers).

This gives the safety guarantee of C, the domain locality of A, and the reader reuse of B. The cost is one more level of nesting in Composers — five composer sub-agents, one per pillar, all sharing voice + tone tools. The total node count is higher, but each level still respects ≤12 fanout.

If the team picks one of A / B / C as a clean starting point, the hybrid is the natural evolution as the codebase matures.

---

## 8. The questions to ask before picking

Three decisions determine which topology fits Nova:

1. **What is the binding constraint right now?**
   - Product velocity → A.
   - Correctness-by-construction → B.
   - Audit/safety → C.

2. **Who is going to read the agent tree most often?**
   - Product + design folks → A.
   - Engineers maintaining the loop → B.
   - Security + compliance reviewers → C.

3. **How do you expect the system to grow over the next 12 months?**
   - More pillars or new user-visible behaviors → A scales by adding sibling pillar agents.
   - More channels or more composition contexts → B scales by adding tools to existing roles.
   - More irreversible actions or stricter regulatory boundaries → C scales by tightening the mutators boundary.

The honest read of Nova today: the binding constraint is **correctness-by-construction** (the existing failure modes are all "the system did the wrong thing because the boundaries were fuzzy"), the readers will mostly be **engineers**, and the growth axis is **more channels and richer composition contexts** (telegram, sms, slack, agent's inbox, dashboard previews, briefings). That points at **B**, with the safety floor of **C** as the long-term target.

But a team that values product clarity above all may legitimately pick **A** and accept the boundary leakage as the cost of a tree that mirrors the product. There is no wrong answer; there is only a right answer for a stated constraint.

---

## 9. Extensions from raw notes — alternate patterns to explore

A second pass over the design notes ("Ingredients for Modern AGI", the primitives/catalog page, and the product-agent list) surfaces four framings the A/B/C analysis above does **not** treat as first-class. Each is worth pulling into the comparison before locking a topology, because each implies either a fourth strategy or a refinement that any of the existing three should adopt.

### 9.1 Four framings the existing strategies do not treat as first-class

1. **Cognitive primitives are finer-grained than cognitive roles.**
   Strategy B has ~9 roles (triager, planner, researcher, drafter, reviewer, guardian, sender, reflector, scheduler). The notes decompose the same surface into ~18 primitives — Listener/Responder split from Planner/Router, Recorder split from Retriever, Researcher split from Searcher, Coder split from Writer, Critic split from Reflector, Learner split out as its own thing, Manager pulled out for tasks, Explorer pulled out for filesystem traversal, and an **Improver** that mutates the system itself. This is not just "B with more nodes" — several of these primitives have **no home** in any of A/B/C as written.
2. **Thoughts vs Actions is an explicit type, not a tier.**
   The notes draw a line that A/B/C only imply: a **Thought** returns a finite decision label (Decide → label, Plan → list-of-dicts with end-seq defined), and an **Action** has a side effect (Respond, Search, Calculate, Scrape, MCP-call). This cuts orthogonally to Strategy C's read/compute/review/mutate tiers — a Thought is closer to "structured-output LLM with no I/O" and an Action is anything that touches the world (read or write). Make this a typed boundary in the system and several of the harder questions in §6.1 dissolve.
3. **A first-class CATALOG / registry.**
   None of A/B/C names a sub-agent or tool whose **only job** is to be the registry of available actions, tools, thoughts, and MCP connections — read by the Planner so it knows what it can do. In the existing strategies the planner's "menu" is implicit in the orchestrator prompt. The notes argue, correctly, that the menu should be **a typed object** the Planner queries; otherwise capability discovery is hard-coded into prompt templates.
4. **Memory is a typed substrate, not a single leaf.**
   In all three strategies above, `memory-agent/` is one shared leaf with eight tools. The notes split memory into two distinct substrates with very different access patterns:
   - **Identity-class memory:** messages, identity, "soul", user info, user prefs, thoughts. Mostly slow-changing; written rarely; read on almost every turn.
   - **Workspace-class memory:** plans, tasks, threads, knowledge, code, variables, directories, maps, atlas, database, research logs, schedule, files, features. Fast-changing; written constantly; read selectively.
   These are two different stores with different consistency, retention, and provenance requirements; collapsing them into one leaf makes the leaf carry every contradiction.

### 9.2 Strategy D — Primitives + Catalog (sketch)

A fourth topology becomes natural once the notes' framings are taken seriously. It is **finer-grained than B** (cognitive primitives, not cognitive roles) and **driven by a typed registry** (the Planner reads the Catalog before emitting Steps).

```
nova/                                                     [orchestrator]
│
├── catalog-agent/             [SHARED READ-ONLY REGISTRY]
│   ├── list_thoughts          (Decide, Plan, Reflect, Critique, …)
│   ├── list_actions           (Respond, Search, Calculate, Scrape, …)
│   ├── list_tools             (per-action concrete tools)
│   ├── list_mcp_servers       (live MCP capability discovery)
│   ├── list_skills            (learned procedures from learner-agent)
│   └── describe(name)         (typed schema of any of the above)
│
├── listener-agent/            ingress: messages, events, signals
│   ├── parse_inbound          (telegram/sms/slack/email/agent-inbox)
│   ├── classify_event         (msg vs cron tick vs external nudge)
│   └── deliver_to_orchestrator
│
├── planner-agent/             produces a Plan (sequential event plan)
│   ├── ↗ shared:catalog-agent (so the plan only references real ops)
│   └── (LLM-only; emits List[Dict] with end-seq defined)
│
├── router-agent/              launches processes from a Plan
│   ├── spawn_subprocess
│   ├── wait_for
│   └── join_results
│
├── reflector-agent/           operates on thoughts
│   ├── reflect_on_turn
│   ├── summarize_decision
│   └── ↗ shared:identity-memory (read), ↗ shared:workspace-memory (read)
│
├── critic-agent/              operates on thoughts (separate from reflector)
│   ├── plan_critique
│   ├── draft_critique
│   └── outbound_guardian
│
├── retriever-agent/           pulls from KB / memory / web
│   ├── ↗ shared:identity-memory (read)
│   ├── ↗ shared:workspace-memory (read)
│   ├── web_search
│   └── scrape_url
│
├── recorder-agent/            writes to KB / memory
│   ├── ↗ shared:identity-memory (write)
│   ├── ↗ shared:workspace-memory (write)
│   └── decision_record
│
├── responder-agent/           the only node that emits to the user
│   ├── format_for_channel
│   ├── voice_calibrate
│   └── send (telegram/sms/slack/email/agent-inbox)
│
├── executor-agent/            sandboxed python / shell side-effects
│   ├── run_python
│   ├── run_shell
│   └── filesystem_explorer
│
├── learner-agent/             distills skills from successful traces
│   ├── induce_skill
│   ├── name_skill
│   └── register_skill_in_catalog (write to ↗ catalog-agent)
│
├── improver-agent/            feature requests on the system itself
│   ├── observe_failure_mode
│   ├── propose_change
│   └── route_to_human (no autonomy to self-modify yet)
│
├── identity-memory/           [SHARED LEAF — slow store]
│   └── messages, identity, soul, user info, prefs, persistent thoughts
│
└── workspace-memory/          [SHARED LEAF — fast store]
    └── plans, tasks, threads, knowledge, code, vars, files, schedule
```

**Top-level fanout: 12.** At the limit (catalog + 9 primitive agents + 2 memory leaves), but compliant.

**What's structurally new vs A/B/C:**

- **Catalog as a sub-agent.** The Planner only proposes Steps that name entries in the Catalog. New tools become available by registration, not by prompt edits. This is the mechanism that lets MCP and Learner/Improver feed back into the planner without retraining or re-prompting.
- **Listener and Responder as separate primary nodes.** In B, ingress and egress are folded into the orchestrator and the Sender. Splitting them out matches the "agent loop = listen → think → act → respond" framing that the notes use, and makes multi-channel ingress a property of one specialist instead of the orchestrator.
- **Recorder and Retriever as separate agents over a shared substrate.** Memory is still leaves, but read and write are separate **agent contexts** (different prompts, different invariants, different abuse surface). This turns "drafter ≠ sender" into "retriever ≠ recorder", which generalizes the safety property to memory itself.
- **Reflector and Critic separated.** A is silent on this. B fuses critique into `reviewer/`. The notes treat them as different cognitive operations — Reflector summarizes/learns from a turn; Critic adversarially gates a draft before it leaves. Different prompts, different LLMs, different temperatures.
- **Improver is a real node.** None of A/B/C has an agent whose *job* is to notice that the system itself is mis-shaped and propose a change. With an Improver, drift telemetry and feature-request capture are no longer engineering rituals; they are a sub-agent.

**What it costs.** Strategy D has the highest node count and the highest orchestrator complexity. The Catalog is a new piece of infrastructure (typed registry, MCP introspection, skill registration). The Improver is essentially a meta-agent whose value compounds slowly — wrong investment at MVP, right one at scale.

**When to pick D.** When the binding constraint is **capability evolution** rather than product clarity (A), correctness (B/C), or audit (C). If Nova is going to grow its own skills, integrate many MCP servers, and learn new procedures from successful traces, then a topology where the Planner reads from a registry — instead of a hard-coded prompt — is the only one that scales.

### 9.3 Alternate primary sub-agents to consider

The product-agent page introduces several primary nodes that A/B/C either dissolve into other agents or omit entirely. They deserve explicit consideration:

| Candidate primary | What it owns | Notes from raw notes | Where it should live |
|---|---|---|---|
| **Relationship Intelligence Agent** | identity ↔ relationship graph, prior contact history, counterparty model | "~3 tools — identity, relationship, previous contacts/events" | Promote it. In A this is buried inside `inbox-agent.relationship_classify` and `meetings-agent.contact_lookup`. The notes argue the social graph is its **own** primary — used by Inbox, Meetings, Tasks, Reflector, Brief, Onboarding. Treat it as a shared multi-parent leaf parallel to `memory-agent`. |
| **Monitor Agent** | incoming-event management, inbox monitoring, trigger detection | "Incoming Event Management / Inbox Monitoring / triggers" | This is **not** the same as the Listener primitive. Listener parses an inbound message; Monitor watches *for* events that warrant proactive action ("they replied", "deadline approaches", "calendar slot opened"). Strategy B's `scheduler/` only handles cron + TTL. Add Monitor as the *event-driven* counterpart. |
| **Heartbeat Trigger Agent** | the cron/timer side, but as a cognitive node, not a tool | Listed last on the agent page | Currently this is `scheduler/` in B and `mutators.scheduler_enqueue` in C. The notes propose making it a *triggering* agent that owns the question "what should fire now?" — selecting between heartbeat tick → daily brief, follow-up tick → nudge compose, etc. Worth promoting if Nova has many time-driven flows. |
| **Strategic Communications Agent** | drafts and writes **calibrated** outbound — a step above general drafting | "~3 tools — Drafts/Writes calibrated Comms" | Distinct from a generic drafter: this is **high-stakes** outbound (founder-to-investor mail, sensitive replies, public statements) that warrants its own context, voice library, and escalation rules. In all three current strategies it is silently folded into Drafter / Composers / Inbox. Splitting it out is a safety move, not a product move. |
| **Memory Recorder Agent** | the **write-side** of memory, alone | Standalone agent on the page | This corroborates the §9.1 split: read and write are different agents over the same substrate. In Strategy D this is `recorder-agent`. Even in A/B/C it's worth at minimum splitting the leaf into read-tools and write-tools and naming them. |
| **Admin Management Agent** | user preferences, settings, autonomy levels, channel links | "Updating user preferences, etc." | A is the only strategy with an `onboarding-agent` that does some of this; B/C distribute it. Promote to its own primary if settings are mutated by the user often (autonomy ramp, voice calibration, dream evolution all live here). |
| **Search Management Agent** | meta-agent over multiple search backends | "Google search ~4 tools / Google maps ~5 tools" | Argues that **search is a domain, not a tool** — Google search, Google maps, web scrape, internal vector search are different backends with different rate limits, caches, and trust levels. Worth its own sub-agent in any topology that uses more than two search modalities. |
| **Improver / Context Engineer** | observes failure modes, proposes changes; curates the context bundle a planner sees | Bottom-right of page 1 | The closest A/B/C have is no agent at all. Strategy D promotes both. Even if you don't put them in production at MVP, design the topology such that they can be added without restructuring — i.e. the Improver reads the Catalog and writes feature requests; the Context Engineer is the agent that prepares context bundles for other agents. |
| **Learner Agent (skills)** | distills repeated successful traces into named skills, registers them in the Catalog | Page 1, paired with Searcher | Same logic as Improver: the long-run value is enormous; the short-run cost is real. Reserve a slot for it. |

### 9.4 Thoughts vs Actions as an orthogonal axis

The Strategy C tiers (senses, composers, reviewers, mutators) approximate this distinction but conflate two different things:

- **Mode of effect:** read vs compute vs write.
- **Type of return:** a label/decision (Thought) vs a side effect (Action).

The raw notes pull these apart cleanly:

| Class | Returns | Has side effects | Examples |
|---|---|---|---|
| **Thought** | a finite decision label or a typed plan | no | `Decide(label)`, `Plan(steps)`, `Critique(verdict)`, `Reflect(summary)`, `Classify(category)` |
| **Action** | structured result of touching the world | yes | `Respond`, `Search`, `Calculate`, `Scrape`, `MCP_call`, `email_send`, `calendar_write` |

Two consequences worth importing into any of A/B/C:

1. **Plans should reference Thoughts and Actions by name, not free-text intent.** Today the planner emits prose Steps. If Steps are typed `{"op": "Plan" | "Decide" | "Respond" | "Search" | …, "args": …}`, the Catalog can validate them before execution and the Critic can gate them mechanically. This works in any strategy; it costs only a Step schema.
2. **Thoughts can be cheap and parallel; Actions must be sequential and audited.** A Thought is pure(ish) over the available context; many can run concurrently with no coordination. An Action mutates state; even reads usually want sequence (cache invalidation, freshness). Treating them differently in the orchestrator's loop is a correctness and latency win.

### 9.5 Memory as a typed substrate

Replace the single shared leaf in any of A/B/C with two leaves and one extractor:

```
identity-memory/        [slow]   messages, identity, soul, user info, prefs, persistent-thoughts
workspace-memory/       [fast]   plans, tasks, threads, knowledge, code, vars, schedule, files, features
memory-extractor        [tool]   reads workspace-memory deltas; promotes durable items into identity-memory
```

**Why two stores:**
- **Different write rates.** Workspace mutates on every turn; identity mutates rarely (a new dream, a changed preference, a new long-term thought).
- **Different retention.** Workspace can be rolled forward / rolled up. Identity should be append-only with provenance.
- **Different blast radius on bugs.** A bad workspace write loses today's plan. A bad identity write corrupts the user model.
- **Different authorization.** The Critic / Reviewer / Outbound Guardian only ever reads identity; only the Recorder ever writes it; the workspace is touched by many.

This refinement is **strategy-agnostic** — it is a better implementation of the leaf in any of A, B, C, or D.

### 9.6 What this does to the recommendation in §8

The honest read of §8 said: binding constraint = correctness-by-construction, readers = engineers, growth axis = more channels and more composition contexts → pick **B**, evolve toward the safety floor of **C**.

After the notes:

- **The growth axis is broader than "channels and composition".** It is also **skills, MCP servers, and self-improvement** (Learner, Improver, Catalog). That tilts toward **D**.
- **There are at least three primary sub-agents the existing strategies omit** (Relationship Intelligence, Monitor, Strategic Communications). These should appear in *whichever* strategy is chosen, not be deferred.
- **Two cross-cutting refinements should land regardless of strategy:** typed Thought/Action operations + a Catalog the Planner reads, and a memory split into identity vs workspace substrates with separate read/write agents.

Updated recommendation:

1. **Start from B's role decomposition** for the safety story (drafter ≠ sender; reviewer/guardian present).
2. **Adopt D's Catalog and Listener/Responder split** as the orchestration-layer changes — small marginal cost, large compounding value when MCP servers and learned skills land.
3. **Promote Relationship Intelligence and Monitor to primary sub-agents** in any chosen tree.
4. **Split Memory into identity-memory and workspace-memory** behind separate Recorder (write) and Retriever (read) agents.
5. **Reserve slots for Learner and Improver** even if they ship empty at MVP — the topology is harder to retrofit than the implementation.

If a single label is needed for the resulting design, it is **Strategy E — Roles + Catalog + Typed Memory**: B's role decomposition as the spine, D's Catalog and ingress/egress split as the orchestration substrate, and the typed memory + relationship leaves underneath. None of A/B/C/D individually is wrong; the notes argue, correctly, that the production tree is a **layered composition** of the four.

---

## 10. Strategy E — Roles + Catalog + Typed Memory + Triggers (the synthesis)

> Scope of this section: Strategy E is committed as the production design. It is the **functional superset of B and D**. Strategies A and C are out of scope for §10 (kept in §3 and §5 only as historical alternatives). E does not borrow from them.

### 10.1 Premise

Five priorities, in order:

1. **One foundation: triggers.** Every cognitive activation of any sub-agent begins with a typed trigger arriving on a single bus. There is no privileged "user message handler" path. An inbound message is *one kind of trigger* — peer to a cron tick, a webhook, a TTL expiry, a monitor fire, a self-emit, an approval click.
2. **First-class skills.** Skills are named, parameterized, reusable plan-fragments — acquired by a Learner, registered in a Skill Registry, surfaced through the Catalog, discoverable by the Planner, executable by the Executor, observed by the Reflector. The full lifecycle is owned by named nodes, not implicit in prompts.
3. **First-class MCP integration (close follow).** MCP servers are connected and introspected by a broker; their tools are published into the Catalog and invoked by the Executor through a typed RPC. The Catalog does not distinguish "native tool" from "MCP tool" except by provenance metadata.
4. **Strict separation of concerns.** Read ≠ write. Compute ≠ effect. Drafting ≠ sending. Memory-read ≠ memory-write. Registry ≠ runtime. Each is a different node with a different LLM context (where applicable) and a different tool surface.
5. **Acyclic dependency, hierarchy and intra-agent dependency permitted.** Sub-agents may call deeper or shared leaves freely — provided the global call graph remains a DAG. The orchestrator threads transitions where lateral coordination would be ambiguous; one explicit lateral (`planner → researcher`) is permitted because the direction is unambiguously safe.

This is a deliberate **superset** of B and D, not a compromise between them. Every primary node from either survives in E, in some form.

### 10.2 The trigger spine — everything starts with a trigger

E is fundamentally a **trigger-driven loop**. The orchestrator has no concept of "default turn"; it runs only in response to a trigger.

**Trigger taxonomy:**

| Class | Source | Example |
|---|---|---|
| **Inbound message** | channel webhook | user sends Telegram msg |
| **Cron** | recurring schedule | "every weekday 7 AM → morning brief" |
| **One-shot scheduled** | future single fire | "in 48 h, check if Andrei replied" |
| **TTL expiry** | deadline | "draft expires in 4 h if not approved" |
| **Webhook** | external push | calendar event, OAuth callback, email arrived |
| **Monitor / watch** | condition met | "when X has Y status, fire" |
| **Self-emit** | agent enqueued its own follow-up | any agent → scheduler-agent |
| **Approval** | user verdict on a preview | user clicked "send" in dashboard |

The **trigger-bus** is the infrastructure substrate (not an LLM agent) that:

- accepts trigger registrations from `scheduler-agent` and its `monitor-agent` child,
- ticks cron / one-shot / TTL on its own clock,
- accepts inbound from channel webhooks,
- evaluates registered watches on heartbeat,
- delivers fired triggers to `listener-agent` via a typed envelope.

The bus is the outermost edge of Nova; nothing happens unless it arrives on the bus.

```
                       ┌──────────────────────┐
   external pushes ───▶│                      │
   channel webhooks ──▶│                      │
   cron daemon ───────▶│      trigger-bus     │──▶ listener-agent ──▶ … turn begins …
   monitor evals ─────▶│      (substrate)     │
   self-emits ────────▶│                      │
   approvals ─────────▶│                      │
                       └──────────────────────┘
```

Why this matters:

- **Uniformity of entry.** A morning brief is not a special case; it is a cron trigger that wakes the listener with `{kind: cron, schedule: morning_brief}`, triages as `respond_directly`, runs a templated plan.
- **Self-emission is the same as external emission.** When `mutator.task_writer` creates a task with a deadline, it asks `scheduler-agent` to enqueue a TTL trigger. When the TTL fires, the listener wakes the system again. There is no separate "deadline reminder" subsystem.
- **Auditing collapses.** Every turn has exactly one trigger as its causal root. Activity log + memory provenance are keyed by trigger id.
- **Multi-trigger composition is implicit.** A user message can register a watch, a watch can fire a one-shot, a one-shot can register a follow-up cron. The DAG of *trigger lineage* is the system's history.

### 10.3 Topology

```
nova/                                                     [orchestrator]
│
├── listener-agent/              ingress: trigger → typed Event
│   ├── parse_inbound_msg          (telegram | sms | slack | email | agent-inbox | dashboard)
│   ├── parse_trigger_payload      (cron | one-shot | ttl | webhook | monitor | approval)
│   ├── triager                    (cheap Haiku: exit | plan | respond_direct | defer)
│   ├── enrich_minimum_context     (recent thread, sender identity)
│   ├── ↗ shared:catalog-agent
│   ├── ↗ shared:identity-memory   (read user prefs for ingress filtering)
│   └── ↗ shared:relationship-intelligence
│
├── planner-agent/               typed Plan emission
│   ├── emit_plan                  (structured List[Step] referencing only catalog ops)
│   ├── plan_template_pick         (skill or template chosen for known intents)
│   ├── ↗ researcher-agent         (pre-plan fact gathering for ambiguous turns)
│   ├── ↗ shared:catalog-agent
│   ├── ↗ shared:skill-registry
│   ├── ↗ shared:identity-memory   (read goals + autonomy level)
│   ├── ↗ shared:workspace-memory  (read open tasks, threads, plans-in-flight)
│   └── ↗ shared:relationship-intelligence
│
├── researcher-agent/            read-only fact gathering
│   ├── retriever-agent/           [child]
│   │   ├── graph_query
│   │   ├── vector_search
│   │   ├── ↗ shared:identity-memory  (read)
│   │   └── ↗ shared:workspace-memory (read)
│   ├── calendar-reader            [tool bundle]
│   ├── email-reader               [tool bundle]
│   ├── contacts-reader            [tool bundle]
│   ├── tasks-reader               [tool bundle]
│   ├── web-and-date-reader        [tool bundle]
│   ├── ↗ shared:relationship-intelligence
│   └── ask_user                   (clarifying question hand-back via responder)
│
├── drafter-agent/               outbound prose composition
│   ├── voice_calibrate
│   ├── tone_for_relationship
│   ├── format_for_channel
│   ├── compose_chat_msg
│   ├── compose_email_body
│   ├── compose_invite
│   ├── compose_brief              (morning + EOD)
│   ├── compose_prep_card
│   ├── ↗ shared:identity-memory   (read voice samples)
│   └── ↗ shared:relationship-intelligence (read tone profile)
│
├── reviewer-agent/              gate plans + drafts; outbound guardian
│   ├── plan_critic                (gate Plan before execute)
│   ├── draft_critic               (gate Draft before responder/mutator)
│   ├── outbound_guardian          (post-hoc: regex/NER/policy)
│   ├── entity_verifier
│   ├── unbacked_promise_detect
│   ├── policy_lookup
│   ├── safe_fallback_compose
│   ├── ↗ shared:identity-memory
│   └── ↗ shared:relationship-intelligence (read sensitive markers)
│
├── responder-agent/             egress: the only path to the user
│   ├── format_envelope
│   ├── send_via_channel(channel, envelope)
│   ├── approval_preview_render    (dashboard preview before send)
│   ├── activity_log_append
│   ├── ↗ shared:catalog-agent     (channel registry)
│   └── ↗ shared:identity-memory   (read channel prefs)
│
├── mutator-agent/               state mutation (non-channel side effects)
│   ├── recorder-agent/            [child] — memory writes
│   │   ├── decision_record
│   │   ├── memory_edit
│   │   ├── memory_forget
│   │   ├── ↗ shared:identity-memory  (write)
│   │   └── ↗ shared:workspace-memory (write)
│   ├── calendar_write
│   ├── task_writer
│   ├── settings_write
│   ├── relationship_write         (writes signals to relationship-intelligence)
│   ├── typed_envelope_executor    (runs pre-validated typed mutation envelopes)
│   └── ↗ shared:catalog-agent     (verify op authorization)
│
├── executor-agent/              code + external tool execution
│   ├── run_python_sandbox
│   ├── run_shell_sandbox
│   ├── filesystem_explore         (read paths only; writes go through mutator)
│   ├── mcp-invoker/               [child] — MCP tool calls
│   │   ├── invoke_tool(server, name, args)
│   │   ├── stream_tool_result
│   │   └── ↗ shared:mcp-broker
│   ├── skill-runner/              [child] — execute named skills
│   │   ├── load_skill
│   │   ├── bind_args
│   │   ├── instantiate_steps      (skill → typed Steps the orchestrator threads)
│   │   ├── run_inline             (atomic skills with no external I/O)
│   │   └── ↗ shared:skill-registry
│   ├── ↗ shared:catalog-agent
│   └── ↗ shared:workspace-memory  (read/write scratch state)
│
├── scheduler-agent/             future triggers (time-based + conditional)
│   ├── enqueue_cron(spec, payload)
│   ├── enqueue_oneshot(at, payload)
│   ├── enqueue_ttl(expires_at, hook)
│   ├── cancel_trigger(trigger_id)
│   ├── reschedule_trigger(trigger_id, new_at)
│   ├── list_pending(filter)
│   ├── monitor-agent/             [child] — conditional triggers
│   │   ├── register_watch(condition_spec, hook)
│   │   ├── evaluate_watches       (run on heartbeat by trigger-bus)
│   │   ├── fire_when_condition_met
│   │   └── deregister_watch
│   └── ↗ shared:trigger-bus
│
└── evolution-agent/             learning loop (reflect, learn, improve)
    ├── reflector-agent/           [child] — per-turn observation
    │   ├── reflect_on_turn
    │   ├── pattern_detect
    │   ├── alignment_score
    │   ├── window_of_opportunity_find
    │   ├── ↗ shared:workspace-memory (read traces)
    │   └── ↗ shared:identity-memory  (read values)
    ├── learner-agent/             [child] — skill acquisition
    │   ├── observe_trace
    │   ├── induce_skill
    │   ├── validate_skill_in_sandbox
    │   ├── register_skill         (writes to ↗ shared:skill-registry + ↗ shared:catalog-agent)
    │   ├── update_skill_stats
    │   └── deprecate_skill
    └── improver-agent/            [child] — system feedback
        ├── observe_failure_mode
        ├── propose_change
        ├── route_to_human
        └── log_friction_point
```

**Top-level fanout: 10.** Exactly at the budget. Every internal node fits within ≤12 children with headroom.

### 10.4 Shared leaves and infrastructure

These do not occupy top-level slots. They are reached by multi-parent reference (`↗ shared:<name>`) from the role agents. None calls back into a role agent — they are pure data + tool services.

```
shared:catalog-agent/             [REGISTRY — single source of truth]
├── list_thoughts                  (Decide, Plan, Reflect, Critique, …)
├── list_actions                   (Respond, Search, Calculate, Scrape, MCP_call, …)
├── list_tools
├── list_mcp_servers
├── list_skills
├── list_channels
├── list_event_types
├── describe(name) → typed schema
├── search(query)
├── register(spec)                 (write — only from listener-init, mcp-broker, evolution.learner)
└── deprecate(name)

shared:skill-registry/             [REGISTRY — first-class for skills]
├── list / search
├── get(name) → SkillSpec          (typed: args schema, body, side-effect class, autonomy required)
├── get_stats(name) → success_rate, mean_cost, last_used, last_failure
├── register(spec)                 (write — only from evolution.learner, init seeding)
├── update_stats(name, run)
└── deprecate(name)

shared:mcp-broker/                 [INFRA SERVICE — manages MCP servers]
├── list_servers
├── connect(server_url, auth)
├── disconnect(server)
├── introspect_capabilities(server)
├── publish_to_catalog(server)
└── invoke_tool(server, tool, args)

shared:identity-memory/            [SHARED LEAF — slow store]
└── messages, identity, soul, user info, prefs, persistent thoughts

shared:workspace-memory/           [SHARED LEAF — fast store]
└── plans, tasks, threads, knowledge, code, vars, schedule, files, features

shared:relationship-intelligence/  [SHARED LEAF — relationship graph]
├── list_relationships
├── get_relationship(person)
├── get_recent_interactions(person)
├── counterparty_model(person)
└── update_relationship_signal     (write — only via mutator.relationship_write)

shared:trigger-bus/                [INFRASTRUCTURE — not an LLM agent]
├── deliver_inbound(channel, raw)
├── tick_cron / tick_ttl
├── deliver_oneshot(trigger_id)
├── deliver_webhook(source, payload)
├── deliver_monitor_fire(watch_id)
└── deliver_approval(approval_id, verdict)
```

### 10.5 Skills as a first-class citizen

Strategy E elevates skills from "templates the planner happens to know" to a typed substrate with its own registry, lifecycle, runner, and audit trail.

**SkillSpec — what is stored:**

```
SkillSpec {
    name:           "schedule_intro_meeting"
    args_schema:    { person: PersonRef, window: TimeWindow, length_min: int }
    body:           List[Step]               # references catalog ops; can include nested skill calls
    side_effects:   ["calendar_write", "email_send"]
    autonomy:       1                        # 0=preview-only, 1=auto-with-approval, 2=auto
    provenance:     { author: "evolution.learner" | "user" | "init",
                      derived_from_traces: [trace_id, …],
                      created_at, last_validated_at }
    stats:          { success_rate, mean_cost_usd, last_used_at, last_failure }
}
```

**Lifecycle:**

| Phase | Owner | Action |
|---|---|---|
| Acquire | `evolution.learner` (or admin/user authoring) | observe successful traces; abstract; emit a candidate SkillSpec |
| Validate | `evolution.learner` → `executor.skill-runner` (sandbox mode) | run candidate against canned scenarios; verify expected effects; check policy |
| Register | `evolution.learner` | write to `shared:skill-registry`; cross-publish a thin entry into `shared:catalog-agent` |
| Discover | `planner-agent` | at plan time, read `shared:skill-registry` plus `shared:catalog-agent`; pick a skill if intent matches |
| Invoke | `planner-agent` emits `Step{op: invoke_skill, name, args}` | orchestrator routes the step to `executor.skill-runner` |
| Execute | `executor.skill-runner` | `load_skill` → `bind_args` → either `run_inline` (atomic) or `instantiate_steps` (orchestrator threads them through the normal pipeline) |
| Reflect | `evolution.reflector` then `evolution.learner` | observe success / failure; `learner.update_skill_stats` updates the registry |
| Evolve | `evolution.learner` / `evolution.improver` | refine, version, or deprecate |

**Why a separate skill-registry instead of folding into catalog.** Skills carry richer typing (args schema, body, side-effect class, autonomy bound, derivation provenance, run statistics). The Catalog publishes a thin reference (name + description + signature) so the Planner sees skills uniformly with native ops, but the deep representation lives in the dedicated registry. Skills are also subject to their own write-protection and audit policy distinct from native catalog entries.

**Why skill-runner under executor (not planner).** Invocation is an *effect*, not a *plan*. Plans reference skills by name; the act of running a skill — binding args, instantiating steps, executing them — is execution. Keeping skill-runner inside the executor means the existing safety boundary (executor is the only place external execution happens) generalizes to skills automatically. A skill cannot do anything its enclosing executor is not authorized to do.

**Why two execution modes (`run_inline` vs `instantiate_steps`).** Atomic skills with no external I/O (e.g. a memoized formatting macro) can run inline for latency. Skills with side effects must be expanded into typed Steps so each effect passes through reviewer / mutator / responder gates — preserving the per-Step audit trail.

### 10.6 MCP integration

MCP is the second first-class citizen. Its lifecycle mirrors skills, intentionally — both end up in the Catalog, both flow through the same Plan → Reviewer → Executor → Recorder pipeline.

| Phase | Owner | Action |
|---|---|---|
| Connect | `shared:mcp-broker` | open authenticated session to an MCP server |
| Introspect | `shared:mcp-broker` | pull tool manifest |
| Publish | `shared:mcp-broker.publish_to_catalog` | register each tool as a catalog entry, tagged `provenance: mcp:<server>`, with a trust class set per server policy |
| Discover | `planner-agent` | reads catalog; MCP tools appear alongside native ops |
| Invoke | `planner-agent` emits `Step{op: mcp_call, server, tool, args}` | orchestrator routes to `executor.mcp-invoker` |
| Execute | `executor.mcp-invoker.invoke_tool` | calls `shared:mcp-broker.invoke_tool`; returns typed result |
| Audit | `reviewer.outbound_guardian` (if effect leaks externally), `mutator.recorder.decision_record` | standard audit path — no MCP-specific policy needed |

**Trust gradient on MCP tools.** Every published MCP tool inherits a trust class from its server: `read`, `compute`, or `effect`. The planner is allowed to emit `mcp_call` Steps to `read` tools without preview; `effect` calls require an `approval` trigger through the standard pipeline. This is the same gate as native effect ops; nothing about MCP is special.

**Hot-pluggable, runtime-discoverable.** Because the planner reads the catalog and the catalog is mutated by `mcp-broker.publish_to_catalog`, connecting a new MCP server makes its tools visible to the planner on the next turn — no prompt edits, no redeploy. At boot, mcp-broker re-introspects and re-publishes; on disconnect, it deprecates the corresponding catalog entries so stale tools cannot be invoked.

**MCP and skills compose.** A learned skill body may contain `mcp_call` Steps. When the Learner induces such a skill, it records the MCP server dependency in the SkillSpec; if the server is later disconnected, the registry can mark the skill as `degraded` until the server is reconnected.

### 10.7 Cycle avoidance and call-direction rules

The full call graph is a DAG. Three rules encode the discipline:

**Rule 1 — Orchestrator owns transitions between role agents.** With one explicit exception (Rule 3), no role agent calls another role agent. The orchestrator threads outputs forward: `listener → planner → researcher → drafter → reviewer → (responder | mutator | executor) → recorder → reflector`. Multi-Step plans iterate this loop.

**Rule 2 — Role agents may freely call shared leaves and their own children.** Shared leaves never call back into role agents. Children call only their own descendants and shared leaves.

**Rule 3 — Sole permitted lateral: `planner → researcher`.** Plan emission frequently needs facts (calendar availability, contact identity) before a coherent Plan exists. The Planner is allowed to call the Researcher inline; the Researcher does not call back. Researcher's dependency closure is itself + retriever + shared readers + shared memory (read-only); no cycle is constructible.

**The forbidden arrows:**

| From | To | Why forbidden |
|---|---|---|
| responder | drafter | drafter writes; lateral call would let drafter re-emit and cycle |
| mutator | reviewer | reviewer gates *before* mutate; lateral inverts the gate |
| executor | planner | recursive planning; orchestrator owns loop iteration |
| evolution | any role agent | evolution observes after the fact only — it writes registries, never invokes the live pipeline |
| any (except scheduler) | trigger-bus write-direct | scheduler-agent is the only authorized writer; everyone else asks scheduler |

### 10.8 Capability coverage

| Capability | Where it lives in E |
|---|---|
| **Meetings** | researcher (calendar-reader, contacts-reader) → drafter (compose_invite) → reviewer (entity_verifier, draft_critic) → mutator (calendar_write) + responder (send_via_channel) |
| **Inbox** | researcher (email-reader) → drafter (compose_chat_msg, compose_email_body) → reviewer → responder; sensitive-flag is `reviewer.policy_lookup`; routine sequestration is a planner template |
| **Tasks** | researcher (tasks-reader); mutator.task_writer for direct ops; nudges go through drafter → reviewer → responder; aging surfacing is fired by `scheduler.enqueue_oneshot` |
| **Memory** | shared:identity-memory + shared:workspace-memory; reads via researcher.retriever; writes via mutator.recorder |
| **Dreams** | shared:identity-memory holds dreams; planner reads them as goals; evolution.reflector finds windows-of-opportunity and alignment events; drafter composes Dream-Partner messages; responder delivers |
| **Surfaces** (briefing, prep card, EOD) | cron trigger → planner emits brief-template → researcher gathers → drafter (compose_brief, compose_prep_card) → responder |
| **Channels** | responder.send_via_channel exclusively |
| **One voice** | drafter.voice_calibrate + drafter.tone_for_relationship; calibrated by audience via shared:relationship-intelligence |
| **Trust ramp / autonomy** | identity-memory (autonomy level) + reviewer (gates per autonomy) + skill-registry.autonomy + catalog tool.trust |
| **Capability separation** | drafter has no send tool; responder has no creative LLM; mutator has no channel tool; executor has no draft compositor |
| **Outbound Guardian** | reviewer.outbound_guardian |
| **Approval / preview** | responder.approval_preview_render → dashboard → user click → approval trigger → trigger-bus → listener → continue |
| **Scheduling (cron + future + TTL)** | scheduler-agent (registers); trigger-bus (delivers) |
| **Conditional triggers** | scheduler.monitor-agent (registers watches); trigger-bus (evaluates) |
| **MCP tools** | mcp-broker (lifecycle) + executor.mcp-invoker (call) + catalog (discovery) |
| **Skills** | skill-registry + evolution.learner (acquire) + executor.skill-runner (run) + catalog (discover) |
| **Self-improvement** | evolution.reflector + evolution.learner + evolution.improver |
| **Onboarding + settings** | planner template → drafter (compose dialog) → responder + mutator.settings_write |

### 10.9 Example flows

#### 10.9.1 Inbound user message

*"Set up a 30-min intro between me and Andrei next week."*

```
trigger-bus.deliver_inbound(telegram, raw_msg)
  → listener.parse_inbound_msg → typed Event{kind: msg, ch: telegram, body: …}
  → listener.triager → label: plan
  → orchestrator hands Event to planner
planner.emit_plan (reads catalog + skill-registry; calls researcher inline for Andrei's contact)
  → Plan = [
      Step{op: invoke_skill, name: "schedule_intro_meeting",
           args: {person: Andrei, window: next_week, length: 30}}
    ]
orchestrator threads Plan through:
  → executor.skill-runner.load_skill("schedule_intro_meeting")
       .bind_args({…})
       .instantiate_steps → [
         Step{op: read_calendar, …},
         Step{op: lookup_contact, …},
         Step{op: compose_invite, …},
         Step{op: review_draft, …},
         Step{op: calendar_write, …},
         Step{op: send_email, …},
         Step{op: enqueue_followup, …},
         Step{op: record_decision, …}
       ]
   → researcher (read_calendar, lookup_contact)
   → drafter (compose_invite)
   → reviewer (plan_critic, draft_critic, outbound_guardian)
   → mutator.calendar_write
   → responder.send_via_channel(email, envelope)
   → scheduler.enqueue_oneshot(at=T+48h, payload="follow up if no reply")
   → mutator.recorder.decision_record
   → responder.send_via_channel(telegram, "✓ Meeting requested with Andrei for …")
evolution.reflector observes the trace
evolution.learner.update_skill_stats(name="schedule_intro_meeting", success=true)
```

#### 10.9.2 Cron-fired morning brief

```
trigger-bus.tick_cron → fires registered cron(spec="weekday 7am", payload={kind: brief})
  → listener.parse_trigger_payload → Event{kind: cron, payload: brief}
  → listener.triager → label: respond_directly
  → planner emits a brief-template Plan
  → researcher (gather: today calendar, open threads, top tasks, alignment_score)
  → drafter.compose_brief
  → reviewer.draft_critic
  → responder.send_via_channel(telegram | dashboard, envelope)
  → mutator.recorder.decision_record
  → evolution.reflector observes
```

#### 10.9.3 Skill induction → later invocation

```
[Day 1, turn N]
  user repeatedly schedules 1:1s the same way (skill not yet known)
  evolution.reflector.pattern_detect → "user has run a similar 4-step sequence 5×"
  evolution.learner.observe_trace → induce_skill → SkillSpec("schedule_intro_meeting")
       .validate_skill_in_sandbox (canned scenario passes)
       .register_skill → writes shared:skill-registry; publishes thin entry to shared:catalog-agent

[Day 5, turn M]
  user: "Can you set up an intro with Maya next week?"
  planner reads shared:skill-registry; finds "schedule_intro_meeting"; emits invoke_skill Step
  → executor.skill-runner runs the skill (per 10.9.1)
  → on success, evolution.learner.update_skill_stats (success_rate ↑)
```

#### 10.9.4 MCP tool registration → invocation

```
[At connect time, manually or on init]
  shared:mcp-broker.connect("notion-mcp://…", auth)
  shared:mcp-broker.introspect_capabilities → [search_notion, create_notion_page, …]
  shared:mcp-broker.publish_to_catalog → catalog-agent.register(
      spec={name: "notion.search", op: mcp_call, server: notion-mcp, trust: read})
  shared:mcp-broker.publish_to_catalog → catalog-agent.register(
      spec={name: "notion.create_page", op: mcp_call, server: notion-mcp, trust: effect})

[Later turn]
  user: "save a note about the Andrei meeting in Notion"
  planner reads catalog; finds notion.create_page; emits
      Step{op: mcp_call, server: notion-mcp, tool: create_page, args: {…}}
  reviewer.plan_critic checks autonomy gate (effect tier → require approval if autonomy < 2)
  responder.approval_preview_render → user approves → trigger-bus.deliver_approval
  → executor.mcp-invoker.invoke_tool(notion-mcp, create_page, args)
  → mutator.recorder.decision_record
  → responder confirms
```

#### 10.9.5 Monitor fires conditional trigger

```
[At plan time, last week]
  scheduler.monitor.register_watch(
      condition_spec="thread:andrei-intro:last_inbound_age > 48h",
      hook={kind: monitor_fire, payload: {context: andrei-intro, action: nudge}})

[Now, on heartbeat]
  trigger-bus.tick_cron → calls scheduler.monitor.evaluate_watches
  condition met → trigger-bus.deliver_monitor_fire(watch_id, payload)
  → listener.parse_trigger_payload → Event{kind: monitor, …}
  → planner → researcher (re-check) → drafter (nudge) → reviewer → responder
```

#### 10.9.6 Self-emitted follow-up chain

```
turn 1: user creates task "send proposal to Maya by Friday"
  → mutator.task_writer (writes to workspace-memory)
  → mutator.task_writer asks scheduler.enqueue_ttl(expires_at=Friday-noon, hook="nudge_if_open")

[Friday noon]
  trigger-bus.tick_ttl → fires the hook
  → listener → planner → researcher (is task still open? yes)
  → drafter (nudge) → reviewer → responder
  → mutator (no state change) → recorder

[If still open Sunday]
  scheduler.monitor (from last turn) was registered with watch "task open > 48h post-deadline"
  → trigger-bus.deliver_monitor_fire → escalate via dream-partner phrasing
```

### 10.10 Separation of concerns by class of node

| Class | Members | What it does | What it must NOT do |
|---|---|---|---|
| **Ingress** | listener | turn raw triggers into typed Events | emit Plans, send messages, mutate state |
| **Cognition (Thoughts)** | planner, researcher, drafter, reviewer, evolution.reflector | produce labels / plans / drafts / critiques / observations | side-effects on the world (no sends, no writes outside its sub-agent boundary) |
| **Effect (Actions)** | responder (egress), mutator (state), executor (code+MCP+skill) | touch the world | reason creatively without a Plan instructing them |
| **Future-trigger emission** | scheduler (and monitor child) | register cron / one-shot / TTL / watch | deliver triggers (the bus does that) |
| **Memory** | identity-memory, workspace-memory, relationship-intelligence | persist | call agents |
| **Registries** | catalog-agent, skill-registry, mcp-broker | typed indexes + lifecycle | call agents (read by agents only) |
| **Learning loop** | evolution (reflector, learner, improver) | observe traces, acquire skills, log friction | invoke the live pipeline; only writes registries and issue logs |
| **Infrastructure** | trigger-bus | deliver triggers to listener; tick clocks | hold business logic, hold prompts |

Each node has one job; cross-class coordination requires the orchestrator's threading.

### 10.11 What E preserves vs. extends from B and D

**Preserved from B:**

- The role decomposition (planner, researcher, drafter, reviewer, sender → responder).
- The "drafter ≠ sender" structural safety property.
- Reviewer + Guardian as the gating layer.
- The orchestrator owns role transitions.
- Scheduler as a top-level agent (now extended with monitor).

**Preserved from D:**

- Listener and Responder as separate primary nodes; Triager folded inside Listener.
- Catalog as a real component the Planner reads.
- Recorder ≠ Retriever (read and write specialists over the same substrate).
- Reflector and Critic as separate cognitive operations (Reflector inside evolution; Critic inside reviewer).
- Improver and Learner as reserved primary slots (now nested inside `evolution-agent`).

**Net additions in E (beyond either):**

- **Trigger spine.** Trigger-bus + the discipline that every turn begins with a typed trigger. Inbound message, cron, one-shot, TTL, webhook, monitor fire, self-emit, approval — all peer.
- **First-class skills.** Dedicated skill-registry, skill-runner inside executor, skill-acquisition pipeline inside evolution.learner, skill discovery via catalog.
- **First-class MCP integration.** mcp-broker shared infra service; mcp-invoker as executor child; MCP tools published into catalog uniformly with native ops.
- **Three memory substrates** (identity, workspace, relationship-intelligence) as specialized leaves, not one.
- **Evolution agent** as the umbrella for the entire learning loop, keeping reflector / learner / improver inside one bounded sub-tree.
- **Scheduler + monitor as a single sub-tree.** Time-driven and condition-driven future-triggers share an agent; the trigger-bus is the substrate both feed into.

**What stays deliberately small:**

- Every top-level agent fits within ≤12 children with headroom.
- The orchestrator's own prompt is small: it routes between 10 named children, threads typed Steps, and holds no domain knowledge.
- New capability (a new tool, a new MCP server, a new skill, a new channel) lands in one named place: a registry write. No cross-cutting prompt edits.
- The forbidden-arrows table fits in a paragraph.

### 10.12 What this commits us to

Picking E means accepting four disciplines as code-review gates, not just design ideals:

1. **No hidden ingress.** Every turn must trace to a trigger that arrived on the bus. Code paths that bypass the bus are bugs.
2. **No free-text plans.** Plan Steps must reference catalog ops by name; the planner cannot invent operations. Prompt-time hallucinations of tools fail at plan-critic.
3. **No write outside a designated writer.** Channel sends only through responder. State mutation only through mutator. Memory writes only through mutator.recorder. Registry writes only from their named owners. Anything else fails at design review.
4. **No agent has more than one job.** When a node grows a second job, it splits. Drafter does not start sending; reviewer does not start drafting; planner does not start executing.

These four are the operational expression of the five priorities in §10.1. If any of them weakens, E has degraded into something else.

— end of document —
