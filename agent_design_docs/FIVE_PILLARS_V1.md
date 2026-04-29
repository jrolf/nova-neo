# Nova — The Five Pillars

**Version:** 1.0
**Type:** Standalone reference. This document is self-contained; it does not require the rest of the `nova-neo/` documentation to be read first. Cross-references are provided where deeper material exists.
**Audience:** Anyone — engineer, designer, product person, collaborator, user — who wants a precise, comparable account of what Nova does.

---

## 1. What this document is

Nova's product surface is large enough that a flat list of features would obscure rather than reveal. The work has been organized instead into **five pillars** — five categories of capability that, together, account for everything the product offers.

The pillars are not modules in the engineering sense. They are *categories of human friction* that Nova is designed to absorb. Each pillar names a kind of weight the user is carrying; together, the five name the substantial portion of the digital weight that ambitious people carry today.

This document treats each pillar systematically, with the same structure, so they can be compared, reasoned about together, and used as a stable vocabulary across product, engineering, and external conversation.

The five pillars are:

1. **Intelligent Meeting Coordination** — eliminating the friction of scheduling.
2. **Inbox Distillation** — separating signal from noise in incoming communication.
3. **Adaptive Task Tracking** — maintaining visibility on commitments without manual bookkeeping.
4. **Permanent Memory** — preserving the user's life as a queryable, connected record.
5. **The Dream Partner** — holding long-horizon intentions and maintaining alignment.

Each is described below in the same form: *the promise, the friction, the capabilities, the moments, the voice, the boundaries, the signals, the interlocks*. The cross-cutting concerns (trust, voice consistency, surface coherence, dependency on memory) are addressed in §7.

---

## 2. How the pillars relate

The five pillars are not parallel in the same way. They form a system with structure.

```
                  ┌────────────────────────────┐
                  │   5.  THE DREAM PARTNER    │   intention
                  │     (alignment, drift,     │   ───────►
                  │      windows of            │
                  │      opportunity)          │
                  └─────────────▲──────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
       ┌──────┴──────┐  ┌───────┴───────┐  ┌──────┴──────┐
       │ 1. MEETING  │  │  2. INBOX     │  │ 3. ADAPTIVE │   action
       │ COORDINATION│  │ DISTILLATION  │  │ TASK        │   ───────►
       │             │  │               │  │ TRACKING    │
       └──────▲──────┘  └───────▲───────┘  └──────▲──────┘
              │                 │                 │
              └─────────────────┼─────────────────┘
                                │
                  ┌─────────────┴──────────────┐
                  │   4.  PERMANENT MEMORY     │   substrate
                  │     (names, decisions,     │   ───────►
                  │      relationships,        │
                  │      history)              │
                  └────────────────────────────┘
```

Reading from bottom to top:

- **Pillar 4 (Permanent Memory)** is the substrate. Every other pillar depends on it. Without memory, Nova cannot draft a reply that sounds like the user, propose a meeting time that respects the user's preferences, or notice that a task has been on the docket for three weeks.
- **Pillars 1, 2, 3 (Meetings, Inbox, Tasks)** are the operational pillars — Nova's "executive assistant" face. They are tightly coupled: an inbound email may produce a meeting proposal *and* a task; a meeting may produce notes that become a task; a task may produce an outbound email.
- **Pillar 5 (The Dream Partner)** is the synthesis. It reads from every other pillar and produces something none of them produce alone: alignment between *what is happening today* and *what the user said they care about*.

The pillars can be developed in different orders without losing coherence, but no pillar can be released into the world *without* Pillar 4. Memory is what makes the others trustworthy.

A second decomposition is useful: **the operational triad (1, 2, 3) primarily serves the Operator persona**, while **the substrate-and-synthesis pair (4, 5) primarily serves the Architect persona**. Most real users want both. The pillars are calibrated so that each persona finds its own gravity in the product without leaving the other behind.

---

## 3. The standardized form

Every pillar below is described in eight sections. The form is identical across pillars so they can be compared at a glance.

| Section | What it answers |
|---|---|
| **The promise** | The single sentence that names the pillar's value to the user. |
| **The friction it removes** | The specific kind of weight the user is carrying that this pillar absorbs. |
| **The capabilities** | The concrete behaviors Nova performs in service of the pillar. |
| **Where the user encounters it** | The surfaces, moments, and rhythms in which this pillar shows up. |
| **How Nova sounds in this pillar** | The voice register specific to this kind of work. |
| **The boundaries** | What this pillar deliberately does *not* try to do. |
| **Signals of working** | The metrics that indicate the pillar is delivering. |
| **Interlocks** | How this pillar depends on, and feeds, the others. |

---

## 4. Pillar I — Intelligent Meeting Coordination

### The promise

> *Eliminate the back-and-forth of scheduling, and the cognitive tax of calendar maintenance.*

### The friction it removes

A surprisingly large fraction of an Operator's week is spent on the *bureaucracy* of meetings — proposing times, negotiating slots, confirming, reshuffling under pressure, remembering who said what to whom. None of it requires the user's judgment. All of it consumes their attention. Meeting coordination is the most concrete form of cognitive friction the modern professional carries, and the easiest one to remove.

### The capabilities

- **Time negotiation.** Reading the calendar against the user's stated preferences, identifying viable slots, proposing them, and locking in the chosen slot when the counterparty replies.
- **Conflict resolution.** Detecting overlaps with existing commitments and proposing alternatives without escalating, except when the conflict involves a higher-priority commitment.
- **Reschedule cascades.** Handling the downstream effects of a single change — when a 3 p.m. moves to a 4 p.m., the events that depended on it shift coherently.
- **Travel and timezone math.** Inserting holds and buffers when a meeting requires travel; converting timezones silently; never producing an invite in the wrong zone.
- **Contextual prep.** A one-line note before each meeting: who the person is, what was last discussed, any open commitments either side made.
- **Pattern detection.** Recurring drift becomes visible. *"Your 1:1 with Maria has run over every time for six weeks. Want me to extend it to 45?"*
- **Counter-party negotiation through the Agent's Inbox.** External parties can email Nova directly (`<user>@assist.nova.app`) to coordinate; Nova handles the back-and-forth and loops the user in only at the moments that need them.

### Where the user encounters it

- **Passively** — in their existing Google Calendar, which simply gets cleaner.
- **In the morning brief** — meetings for the day, each with a one-line context note.
- **Just before each meeting** — a compressed prep surface (mobile or desktop) with the relevant prior context.
- **In approval prompts** — for the small subset of scheduling actions that require user signature (high-stakes invitees, sensitive cancellations).
- **In the Agent's Inbox threads** — visible in the activity log, where the user can see exactly how Nova represented them in the negotiation.

### How Nova sounds in this pillar

Practical, transactional, deferent to the user's stated preferences. The voice of an experienced executive assistant who has been in the role for a year:

> *"I offered Tuesday 2pm or Thursday 10am. Confirmed: Thursday 10am. Added to your calendar with a 15-minute buffer."*

> *"Andrei's flight got delayed. I rescheduled the four downstream meetings; the new times are in your calendar. Two attendees acknowledged; one hasn't replied yet."*

Short. Specific. No flourish. No solicitation of approval that wasn't asked for.

### The boundaries

- It does not handle scheduling for *other people in the user's organization*. It coordinates *the user's* time, not the team's.
- It does not invent attendee preferences. If it doesn't know whether someone prefers mornings, it asks (or proposes a default and discloses).
- It does not decline meetings on the user's behalf for *judgment-laden* reasons. It can decline for declared rules ("no calls before 10 a.m.") but escalates anything subjective.
- It does not try to be a meeting note-taker, transcription engine, or in-meeting participant. The work ends when the meeting starts.

### Signals of working

- **Average exchange count to schedule.** Drops from 4–6 messages to 1–2.
- **Calendar conflict rate.** Approaches zero.
- **External-party time-to-resolution** for delegated scheduling. Drops sharply.
- **User's time spent in calendar UI per week.** Drops; ideally toward zero.
- **Pre-meeting context retrieval rate.** A leading indicator that the prep surface is being used, not ignored.

### Interlocks

- **Depends on Memory (Pillar 4)** for the user's preferences, the user's tone with each contact, and the historical context attached to recurring meetings.
- **Feeds Tasks (Pillar 3)** when a meeting produces a commitment ("Andrei is sending the deck Tuesday").
- **Cooperates with Inbox (Pillar 2)** because most negotiation happens in email; the same threads that distillation processes are the ones meeting coordination acts within.
- **Feeds Dream Partner (Pillar 5)** when calendar patterns indicate drift from the user's stated priorities.

---

## 5. Pillar II — Inbox Distillation

### The promise

> *Transform a chaotic inbox into a structured stream of intelligence — and reduce the inbox itself to a place the user visits when needed, not a place they live.*

### The friction it removes

The modern professional inbox is a low-grade, all-day attention drain. Most messages do not require the user's response. Most of the rest do not require the user's *original thinking*. The friction is not that mail exists; it is that the inbox does not distinguish what matters from what doesn't, and so the user must do the distinguishing — repeatedly, without help, all day.

### The capabilities

- **Categorization.** Sorting incoming mail into a small set of meaningful classes: *Action required*, *FYI*, *Handled*, *Low priority*. Class is determined by content and by relationship — a casual note from a close colleague is treated differently from a casual note from a vendor.
- **Summarization.** Producing a compressed view of any thread without forcing the user to read the original. Threads where the user need not respond are summarized to a single line and archived.
- **Drafting.** For threads that warrant a response, preparing a reply in the user's voice — not in some generic AI register, but in the user's *actual* voice with that specific contact, citing what is known so the user can verify intent without re-reading.
- **Triage by relationship.** Family threads, client threads, and vendor threads each get the appropriate tone, urgency, and autonomy treatment.
- **Sensitive-thread flagging.** Mail that touches money, legal, medical, family relationships, or strong emotion is flagged and *not drafted against*. It surfaces with a brief note about why it stands out.
- **Routine sequestration.** Newsletters, automated notifications, and low-signal threads move to a separate stream the user can scan once a day or never.
- **Daily Briefing.** The morning surface that aggregates the night's mail into a structured summary: *three need you, four FYI, eleven handled.*
- **Inbox state tracking.** Nova knows which threads are pending its action, awaiting external reply, drafted but not yet sent, etc. The user can view the queue at any time.

### Where the user encounters it

- **In their existing Gmail** — which simply becomes calmer; structure is additive, never destructive.
- **In the Daily Briefing** — the canonical morning compression.
- **In approval prompts** — for drafted replies, with one-tap send / two-second edit / reject.
- **In the Threads view** (desktop / web app) — the queue of threads Nova is currently handling, with state.
- **In end-of-day close-out** — *"two drafted replies still awaiting your review."*

### How Nova sounds in this pillar

Concise, structured, ranked. The voice of a chief of staff giving a morning report:

> *"Three need you, four FYI, eleven handled. Two of the three are drafted; the third (re: Cole's contract) I've left alone — too sensitive."*

For drafted replies *to* contacts, the voice changes: it becomes the user's voice with that contact, faithfully. Nova's own voice disappears in those moments. The user sees a draft that reads as though they wrote it themselves, because it was written to.

### The boundaries

- It does not delete mail. Categorization is sortation, not destruction. Everything is recoverable.
- It does not write *content* — newsletters, articles, marketing copy. It drafts *correspondence* in the user's voice.
- It does not impersonate the user in identity-bearing exchanges. New external recipients always require the user's explicit signature.
- It does not silently change the inbox the user has built over years. Existing labels, filters, and folders are respected; Nova's structure overlays, does not replace.

### Signals of working

- **Inbox latency.** Average time from arrival to user-action drops substantially.
- **Average open inbox count.** Drops and stays low.
- **Inbox decisions per day.** Number of decisions touching email that *the user* must make, drops as Nova absorbs the routine.
- **One-tap approval rate on drafts.** Fraction of drafts the user approves without edit, rises as Nova learns.
- **Reduction in re-reading.** A leading indicator: user opens the same thread fewer times before deciding what to do with it.

### Interlocks

- **Depends on Memory (Pillar 4)** — heavily. The voice of any draft, the relationship-aware tone, the citation of "as we discussed last week" all draw from the user's stored context.
- **Feeds Tasks (Pillar 3)** when an email contains a commitment.
- **Feeds Meeting Coordination (Pillar 1)** when a thread is a scheduling request.
- **Feeds Dream Partner (Pillar 5)** when communication patterns reveal drift (e.g. *"you've taken on three new client threads in the last month while your stated priority was the book"*).

---

## 6. Pillar III — Adaptive Task Tracking

### The promise

> *Maintain visibility on the user's commitments without making the user do the bookkeeping.*

### The friction it removes

Every productivity tool to date has asked the same thing of its user: *please type your tasks into me, please curate them, please update them, please mark them done.* The result is well-known — a tool that, after two weeks of conscientious use, becomes a graveyard of stale optimism. The friction is not that tasks exist; it is that *capturing and maintaining the list of them* is itself a task.

The honest design is one that knows what the user has committed to *because it has been watching*, and surfaces those commitments at the right moments, *without requiring the user to be the system of record*.

### The capabilities

- **Passive capture.** Extracting commitments from emails, chat messages, meeting context, and the user's own voice memos. *"I'll send you the draft by Friday"* becomes a tracked commitment with the right deadline and counterparty, without the user typing anything.
- **Counterparty tracking.** Tasks know who else is involved. A commitment to David has David's name on it; a commitment to oneself is marked as such.
- **Prioritization against intent.** Tasks are weighted not just by urgency but by alignment with the user's stated Core Dreams (see Pillar 5). The morning docket reflects both.
- **The Today docket.** Each morning, a short, honest list of 3–7 things the user has actually committed to. Not 47 inbox items. Not yesterday's leftovers padded with optimism.
- **Auto-completion.** When the user does the thing — sends the email they promised, ships the deliverable — the task closes itself without the user marking anything off.
- **External nudging.** When *another party* is the bottleneck on the user's task ("waiting on David's contract draft"), Nova follows up with David at the appropriate cadence, without the user having to remember.
- **Aging triage.** Tasks that have lingered surface for clean-decision review. *"This has been on your list for three weeks. Still relevant, or should I drop it?"* No moralization.
- **Victory log.** Completed tasks accumulate as evidence of progress. The Dream Partner reads from it.

### Where the user encounters it

- **In the morning brief.** The Today docket is the canonical surface.
- **In the desktop app's Today view.** A higher-density version with state and counterparties.
- **In Telegram on demand.** *"What did I commit to about the conference?"* returns the answer.
- **In end-of-day close-out.** Unfinished tasks roll forward; the user may drop any in one tap.
- **In the activity log.** When Nova nudges David on the user's behalf, the receipt appears.

### How Nova sounds in this pillar

Clear-eyed, non-judgmental, decisional:

> *"You've committed to nine things this week. Six are on track. Two need your attention. One looks stuck."*

> *"This deadline has slipped twice. Want me to send Sara a heads-up, or are you holding for a reason?"*

The register avoids the productivity-tool tone of *encouragement* or *guilt*. Tasks are accounting, not character. The voice respects the user as someone who can make their own calls and just needs an accurate ledger.

### The boundaries

- It does not become a project management tool. It tracks the user's *commitments*, not a team's sprint or a multi-person workflow.
- It does not enforce. Tasks are surfaced; consequences are the user's. Nova does not lecture, escalate to others, or apply pressure.
- It does not introduce streaks, badges, scoring, or any other gamification. Progress is its own reward; manufactured progress signals corrupt the metric.
- It does not capture commitments the user has explicitly declined. The user's "no" is final.

### Signals of working

- **Task completion velocity.** Ratio of committed-to-completed tasks per period, rises.
- **Manual task entry rate.** The fraction of tasks that came from explicit user typing, drops as passive capture earns trust.
- **Aged-task discharge rate.** When Nova surfaces an aged task, the user resolves it (do, drop, defer) at high rate.
- **Surprise-rate on commitments.** Times the user is surprised by something they committed to, drops to near zero.

### Interlocks

- **Depends on Memory (Pillar 4)** for the resolution of who is being committed to and which past commitments relate.
- **Receives from Inbox (Pillar 2) and Meeting Coordination (Pillar 1)** — most commitments originate in those streams.
- **Feeds Dream Partner (Pillar 5)** — the docket is the substrate for alignment observation.
- **Reads back into Inbox** — when the task is "send David the contract," the closure is detected by watching the outbound thread.

---

## 7. Pillar IV — Permanent Memory

### The promise

> *Hold a lossless, retrievable, connected record of the user's life — names, decisions, ideas, threads — across years.*

### The friction it removes

The modern professional accumulates a vast and consequential amount of personal context — people met, decisions made, projects started, quotes remembered, half-formed ideas, the early shape of beliefs that took years to solidify. Almost none of it is captured durably. Email holds some; calendar holds some; notes apps hold some; the user's own memory holds the rest. It is fragile, fragmented, and lossy.

The friction is not that the user forgets — it is that the *infrastructure for not forgetting* does not exist. Pillar IV is that infrastructure.

### The capabilities

- **Continuous ingestion.** Nova captures, in the background, the names, dates, ideas, and project details that pass through the user's communication and calendar streams. It does not ask permission for each capture; it asks permission once, at onboarding, for the *category* of capture.
- **Relational retrieval.** Memory is a graph. The user can ask *"Who was that person I met in London who mentioned sustainable architecture?"* and receive a precise answer with provenance, not a search-results page.
- **Cross-context recall.** A question can span years, surfaces, and contexts. *"What was the budget number we agreed with the contractor?"* / *"Who introduced me to that fund partner?"*
- **Inferred connection.** When a new person enters the user's life and connects to old context, Nova quietly notes it. Once. Not three times.
- **Decision preservation.** Decisions are kept *with their context*. Not just "you decided X" but "you decided X on date Y after Z conversation, and the alternative you rejected was W."
- **Inspectable, editable memory.** Everything Nova "knows" about the user is visible in the desktop app's Memory view. Errors, stale facts, and outdated preferences can be corrected. Nova does not hold an autonomous worldview; it holds the user's worldview, on the user's behalf.
- **Provenance trails.** Every claim Nova makes from memory carries a reference to the source records that support it.
- **Forgetting on demand.** *"Forget Hannah Pereira."* / *"Forget what I said about the move."* The instruction is honored, recorded (as an event, not as content), and irreversible.

### Where the user encounters it

- **In conversation with Nova** — *"who said what to me last March about the venue?"* Direct query, direct answer.
- **In drafted replies** — when a draft cites *"per our last call on Monday,"* memory is the source.
- **In the prep notes before each meeting** — memory is what makes the prep specific.
- **In the Memory view** (desktop / web) — the editable, browsable surface where the user can audit and shape what Nova holds.
- **In the inferred-insight surface** — the rare moment Nova quietly notes a connection. *"Worth flagging — she's working on the same area you explored last year."*

### How Nova sounds in this pillar

Specific, evidence-citing, never speculative:

> *"Hannah Pereira. You met at the Foundry dinner on March 14. She's the head of urbanism at Atelier Verde. You exchanged contact details and she sent you her firm's white paper, which is in the May 3 thread."*

> *"I have three places you've mentioned this. Want a summary, or do you want to read the originals?"*

> *"I'm not sure if 'the contractor budget' refers to the kitchen renovation or the office build-out. Can you clarify?"*

The voice prefers precise honesty over confident guess. *"I don't know"* is a complete sentence in this pillar, and the cost of a fabricated memory is months of trust.

### The boundaries

- It is not a search engine for the world. Memory holds the user's life, not the internet.
- It does not flow outward. What Nova learns about the user is *the user's*; it does not feed a shared model.
- It does not pretend to remember what it has not been given. If a question requires data Nova has never seen, it says so.
- It is not surveillance-shaped. Even when Nova has correctly inferred something, it surfaces the inference as an offered observation, not as evidence of having watched.
- It does not retain anything the user has marked private from the cross-context retrieval graph.

### Signals of working

- **Retrieval precision.** When the user asks Nova about their own life, the answer is right.
- **User-correction rate.** When the user reviews the Memory view, the rate of corrections needed is low and falling.
- **Cross-context recall events.** Number of times Nova surfaces a connection that the user signals was useful.
- **Time-to-answer.** The user's question gets a precise answer in seconds, not minutes of search.
- **Memory ownership signals.** The user exports, edits, or prunes their memory at least once early in their tenure — proof that the ownership is real.

### Interlocks

- **Foundation for all other pillars.** Memory is the substrate. Without it, drafts have no voice, schedules have no context, tasks have no relationships, alignment has no comparison ground.
- **Refined by every other pillar.** Each interaction the other pillars produce becomes a record memory holds. Memory grows as the agent works.
- **The most consequential pillar.** Errors in scheduling are recoverable; errors in drafting are recoverable; errors in memory poison everything downstream. Memory is held to the highest correctness bar in the product.

---

## 8. Pillar V — The Dream Partner

### The promise

> *Hold the user's long-horizon intentions and quietly maintain alignment between today's actions and tomorrow's goals.*

### The friction it removes

Almost everyone with serious ambition lives with a small, persistent ache: the suspicion that today's effort is not, in aggregate, building tomorrow's outcome. The ache is real. The day is full of legitimate-seeming work, and yet the *specific* work that matters most — the book, the company, the relationship, the change — does not always get its share of the day.

There exist many tools to *track goals* and many systems to *plan progress*. They share a common failure: they live separately from the user's actual life, and so they require the user to consciously visit them — which means they get visited mostly by the *not-busy*, who need them least. The friction is not that goals are unmeasured; it is that goal-tracking itself is a separate context the user must remember to enter.

Pillar V is the *inversion*. The Dream Partner sits inside the user's normal flow, holds the user's stated intentions as background context, and surfaces alignment observations *as part of the day*, not as a separate practice.

### The capabilities

- **Holding the dreams.** During onboarding (and revisited periodically), the user articulates a small set of **Core Dreams** — long-horizon ambitions, projects, values, relationships, health goals. Nova holds them. They are not "tasks." They are the lens through which Nova interprets everything else.
- **Window-of-opportunity surfacing.** *"You have 90 minutes free this afternoon and your last book-writing session was nine days ago. Block it?"* Quietly, once, never twice.
- **Pattern-friction observation.** *"You've said morning deep work matters most, but seven of the last ten weeks you've taken meetings before 10 a.m. Want me to start declining them?"* Observation paired with offered remedy. No moralizing.
- **Alignment-win acknowledgment.** When a stretch of consistency happens, it is named. Briefly, infrequently, and only when earned. *"That's three weeks running you've kept Friday afternoons clear for the book. Worth noticing."*
- **Direct dream-partner conversation.** The user can ask the partner question outright. *"Am I drifting on the book?"* / *"Am I spending enough time with Sara?"* / *"What have I been avoiding?"* Nova answers honestly, with evidence, and without therapy-speak.
- **Dream evolution.** Dreams change. The user updates them. Nova adjusts without lecturing about consistency.
- **Long-arc reflection.** In the weekly review, Nova surfaces the alignment view across the week — not to score, but to inform.

### Where the user encounters it

- **In the morning brief** — at most one alignment line per day. Often zero.
- **In window-of-opportunity surfaces** — the rare proactive nudge.
- **In the weekly review** — the dedicated alignment surface.
- **In on-demand chat** — when the user asks the partner question.
- **Across all other pillars, invisibly** — when prioritization weighting, calendar protection, or task sequencing is influenced by the dreams, the user feels the effect without seeing the mechanism.

### How Nova sounds in this pillar

Warm but unsentimental. Honest. Earned, never preachy:

> *"You haven't touched the book in nine days. There's an open window now. Up to you."*

> *"You've said the company comes first this quarter. Nothing on this week's calendar contradicts that."*

> *"Three of the last four times you set a Friday afternoon block for deep work, you took a meeting instead. Worth checking in on?"*

The voice in this pillar is the most distinctive in the product. It is not the executive assistant of the operational pillars. It is closer to a senior friend who has watched the user's last six months and is allowed to say one true thing at a time.

### The boundaries

- It is not a goal-tracker with streaks, badges, or scoring. Manufactured progress signals corrupt the only metric that matters here, which is honesty.
- It is not a coach. It does not prescribe routines, doctrines, or frameworks. The user's life, the user's calls.
- It is not therapeutic. It does not interpret, diagnose, or hold space for emotional work. It operates in the practical register; emotional work belongs to humans.
- It does not lecture about consistency. Dreams change; the user gets to change them; Nova adjusts.
- It does not surface drift more than once per signal. If the user dismisses a pattern observation, Nova learns the dismissal and stops.
- It does not make the user *feel watched*. Even though Nova has all the evidence it needs to make any number of observations, restraint is the design constraint. Most observations stay un-said.

### Signals of working

- **Time-on-stated-Core-Dream-activities.** Measured against a baseline week pre-Nova; rises.
- **Dismissal rate of partner observations.** If most are dismissed, the partner is too aggressive; calibrate down.
- **Alignment-question usage.** The user voluntarily asks the partner question (*"am I drifting?"*) — a leading indicator the relationship has formed.
- **Dream evolution rate.** Healthy partnership produces some dream updates over time; static dreams are a signal, not a virtue.
- **Felt-quality reports.** The optional weekly *"how was the week"* check-in trends positively.
- **The negative-signal that matters most.** The user does *not* describe the partner as nagging, preachy, or off. If they do, the calibration is wrong.

### Interlocks

- **Reads from every other pillar.** Calendar (Meetings), communication patterns (Inbox), commitment patterns (Tasks), historical context (Memory) — all of them feed the partner's observations.
- **Writes back into Tasks (Pillar 3)** by contributing to the priority weighting of the docket.
- **Writes back into Meetings (Pillar 1)** by suggesting that certain blocks be protected.
- **The most fragile pillar.** This pillar fails first if voice, calibration, or trust are wrong. It is also the one that most distinguishes Nova from every other tool the user has tried. Both are true.

---

## 9. The pillars together — cross-cutting concerns

The five pillars share several properties that are not features of any one pillar but rather of *the system that holds them*. These are the constraints under which all five operate; they are what makes the five feel like one product rather than five.

### 9.1. One voice, calibrated by audience

Nova has a single voice (see `PRD_V1.md` §9 for the full treatment). The voice does not change between pillars; the *register* does. The same Nova that says *"three need you, four FYI, eleven handled"* in Pillar II says *"you haven't touched the book in nine days"* in Pillar V. Both are recognizably the same colleague speaking. What changes is the kind of work being done, not the personality doing it.

### 9.2. Trust ramp, applied uniformly

No pillar gets to skip the trust ramp. In the first week of a user's tenure, none of the pillars perform any externally-visible action without explicit per-action approval. Over time, autonomy is granted *per domain* — the user may trust calendar coordination at high autonomy long before they trust outbound email at high autonomy. Each pillar respects the autonomy floor set by its risk level (see `SKILLS_V1.md` §6).

### 9.3. Unified activity log

Every action any pillar takes generates an action receipt in a single, time-ordered activity log. The user does not consult five different pillar-specific histories; they consult one. The log is the trust surface, regardless of which pillar produced the action.

### 9.4. Memory as common substrate

Pillars 1, 2, 3, and 5 all read from and write into Pillar 4. There is no parallel memory store per pillar. There is one Memory Atlas (`MEMORY_ATLAS_V1.md`) and the other pillars use it. This is what makes the prep note before a meeting (Pillar 1) consistent with the relationship-aware drafting in inbox (Pillar 2): both are reading the same record of who that person is to the user.

### 9.5. Surface coherence

The five pillars do not own different surfaces. The same surface (Telegram, the Daily Briefing, the desktop app, the morning brief) carries output from multiple pillars simultaneously. The Daily Briefing in particular is a *cross-pillar artifact*: today's docket (Pillar 3), what came in overnight (Pillar 2), today's calendar with prep (Pillar 1), the alignment line (Pillar 5), all woven into 90 seconds of reading.

### 9.6. The five share the line

Every pillar is governed by the same single sentence (`VISION_V1.md` §VIII):

> *Does this protect the user's attention, memory, and intention — or does it draw on them?*

A capability that would draw — even if it would be impressive, even if it would be in pillar — is rejected. A capability that would protect — even if it is small, even if it is unfashionable — is welcomed. The pillars are bound together by this test.

---

## 10. What the five pillars are not

The clarity of the pillar set is sharpened by what it deliberately excludes. The list below is partial; the full set of non-goals is in `PRD_V1.md` §15.

- The pillars do not include **a sixth, "communication generation."** Nova drafts on the user's behalf in the user's voice. It does not write essays, marketing, art, or anything where the user's voice is the *output* rather than the *medium*.
- The pillars do not include **autonomous decision-making in matters of human relationships.** No version of Pillar 5 ever extends to "have the hard conversation for the user." That line stays with the user always.
- The pillars do not include **a productivity engine in the gamification sense.** Streaks, badges, scoring, "you're on fire" mechanics — none of them appear, in any pillar.
- The pillars do not include **a platform for sharing the user's data.** Memory is the user's, full stop. No pillar extends to a shared-knowledge layer that crosses users.

---

## 11. Closing — the five together

The five pillars are not a feature list. They are a **decomposition of friction**. Each pillar names a kind of weight a high-agency person carries today; together, the five name a substantial portion of that weight. When all five are working — when memory is preserved, the inbox is calm, the calendar is honest, the docket is true, and intention is held alongside the day's execution — the cumulative effect is the experience the rest of the documentation calls *the buffer*: a felt absence of digital noise where there used to be a wall of it.

The pillars are not the product. They are the *promise*. The product is what happens after a user has been living with all five for a few weeks and finds that the noise is quieter, the work is sharper, the memory is whole, and the dreams are closer.

That is what the five pillars are for.

— end of document —
