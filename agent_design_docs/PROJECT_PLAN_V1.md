# Nova Neo — V1 Project Plan

**Status:** Draft v1 — refactored to reflect the hybrid Python + TypeScript direction
**Target stack:** Python 3.13 · LangGraph · LangChain · FastAPI · MongoDB · Redis · plus the existing NestJS `nova-api` as the remote tool gateway
**Posture:** Reorganize foundations in Python around the multi-agent pattern from `advisor-multi-agent`. The agent brain and graph machinery move to Python; the battle-tested TypeScript bridges stay where they are and are consumed over Tool Contract v2.

---

## 1. North star

Nova is an action-completing assistant. It owns and finishes tasks end-to-end across email, calendar, contacts, and conversation. The user states an intent in natural language; Nova plans, executes, follows up, and reports back.

`nova-api` (NestJS) and `nova-agents` (Python/LangGraph) are converging on the same target architecture (Tool Contract v2, the 10-stage main loop in `repo-analysis/nova-api/main-loop-spec.md`, structural drafter/sender separation). **`nova-neo` is the version of Nova that takes that target architecture as its starting point**, written in Python so the agent layer, the graph, and the new state machinery share one runtime, one type system, and one debugger — while reusing the TypeScript bridges that already work.

The aspiration is **not** to replicate every feature of `nova-api`. It is to reorganize the foundations so that:

1. New domains (a new provider, a new channel, a new specialist) plug into the same elemental pattern.
2. The orchestrator's view of the world is always *capabilities expressed as tools* — never raw provider APIs, never bespoke RPC calls, regardless of where each tool's implementation actually lives.
3. Capability separation is a property of the import graph, not of prompts or runtime checks.
4. Determinism lives in code (the graph, the monitor, the guards). The LLM authors content inside well-shaped envelopes.

If V1 succeeds, adding the next domain (Outlook, Microsoft Calendar, a CRM, a payments provider) is a directory drop on whichever side of the boundary makes sense, with no orchestrator or graph changes.

---

## 2. The elemental pattern (the one we anchor on)

Borrowed straight from `advisor-multi-agent/`. Every specialist is a self-contained Python module that exports two things:

- An idempotent `async initialize()` that builds the inner agent + holds module-level state.
- A `@tool`-decorated `ask_<name>_agent(request: str, ...) -> str` that the orchestrator imports and includes in its tool list.

```python
# nova/agents/specialists/email_research.py  (sketch)

@tool
async def ask_email_research_agent(request: str, identity: Identity) -> str:
    """Find emails matching a request. Read-only. Returns a concise summary
    plus message_ids/thread_ids the orchestrator can cite or pass to a writer."""
    ...

async def initialize():
    global _agent
    if _agent is not None: return
    tools = [email_search, email_get, email_get_thread, email_list_threads]   # READ ONLY
    _agent = create_react_agent(llm, tools, prompt=EMAIL_RESEARCH_PROMPT)
```

The orchestrator only ever sees `ask_email_research_agent`, `ask_email_drafter_agent`, `ask_calendar_research_agent`, etc. It never sees the underlying `email_send` or `gmail.send()`. **The presence of a tool in the orchestrator's namespace is the capability grant.** Removing it is the capability denial.

This is the same pattern, applied across ten or so specialist domains, plus a deterministic write path (drafter → reviewer → sender) that *cannot* short-circuit because the drafter's module does not import the sender's tool.

The crucial property: **the inner tools the specialists wrap are uniform.** Each one is an async function `(args, identity) -> ToolResponse`. Whether the implementation is a local Python handler or a thin proxy that POSTs to nova-api makes no difference at the call site. That property is what makes the hybrid architecture in §3 transparent to the agent layer.

---

## 3. Hybrid architecture: Python brain, TypeScript limbs

The plan in one diagram:

```
       ┌──────────────────────────────────────────────────────────┐
       │  nova-neo  (Python, single library, 3 process roles)     │
       │                                                          │
       │  Channels (inbound) → Main-loop graph → Orchestrator     │
       │                                          │               │
       │                                  Specialists (per domain)│
       │                                          │               │
       │                       ┌──────────────────▼─────────────┐ │
       │                       │  nova/runtime/dispatcher.py    │ │
       │                       │     ToolRegistry: name → Handler│ │
       │                       │       ├─ LocalHandler  (Python)│ │
       │                       │       └─ RemoteHandler (HTTP)  │ │
       │                       └──────────────────┬─────────────┘ │
       └──────────────────────────────────────────┼───────────────┘
                                                  │  v2 envelope
                                                  ▼
       ┌──────────────────────────────────────────────────────────┐
       │  nova-api  (NestJS, mostly unchanged)                    │
       │     POST /v1/runtime-authority/tools/invoke              │
       │     GET  /v1/runtime-authority/tools/catalog             │
       │       ├─ Email handlers      ─► Gmail bridge            │
       │       ├─ Calendar handlers   ─► Google Calendar bridge  │
       │       ├─ Contact handlers    ─► Mongo + canonicalizer   │
       │       ├─ Life-graph / Tasks / Messages handlers          │
       │       └─ Bull workers (sync, RAG indexer, monitor)       │
       └──────────────────────────────────────────────────────────┘
                ▲                                          ▲
                │ shared MongoDB Atlas (per-collection ownership)
                │ shared Redis (prefix-separated key spaces)
                ▼                                          ▼
       ┌──────────────────────┐            ┌────────────────────────┐
       │  Mongo collections   │            │  Redis namespaces       │
       │  TS-owned: users,    │            │  bull:*       (TS)      │
       │  workspaces, contacts│            │  arq:nova-neo:* (Py)    │
       │  connections, ...    │            │  lock:turn:* (shared)   │
       │  Py-owned: turn_*,   │            └────────────────────────┘
       │  task_state_v2, ...  │
       └──────────────────────┘
```

Three load-bearing facts:

1. **Tool Contract v2 is the integration surface.** It already exists, is normative, has a stable envelope, idempotency, identity headers, schema discovery, and a contract-integrity check. It was *designed* for cross-language consumers. nova-neo is exactly that consumer.
2. **The dispatcher's registry holds two kinds of handler.** A `LocalHandler` is a Python `async` function. A `RemoteHandler` proxies to nova-api over HTTP. Specialists, the orchestrator, and the main-loop graph cannot tell which one they hit.
3. **Migration is purely additive.** Porting a bridge from TS to Python later is "register a `LocalHandler` for these names; remove the `RemoteHandler` for them." No call-site changes.

The default placement for V1 is **remote for everything that already exists in TS**, **local for everything new**. §10 lists the exact split.

---

## 4. Mapping nova-api → nova-neo

Per concept. "Local" means the implementation lives in `nova-neo` Python. "Remote" means nova-neo's dispatcher proxies to `nova-api` via Tool Contract v2 over HTTP.

| nova-api concept | nova-neo home | V1 placement |
|---|---|---|
| `RuntimeAuthorityController` (`POST /tools/invoke`) | Stays in nova-api as the integration surface; `nova/runtime/dispatcher.py` becomes the in-process gateway with `RemoteHandler` proxies | Remote (nova-api unchanged), Python wraps it |
| Tool Contract v2 envelope | `nova/contracts/envelope.py` (Pydantic, byte-compatible with TS JSON) | Local — shared schema |
| Catalog + ETag + contract check | `nova/contracts/catalog.py`, `nova/runtime/registry.py`, boot-time `enforce_contract()` mounted against the *remote* catalog | Local registry, remote catalog source |
| Tool handlers (email/calendar/contact/task/life/messages) | `nova/runtime/handlers/<domain>_handlers.py` for new things; existing handlers stay in nova-api | Remote (existing domains), Local (new ones, e.g. turn-summary tools) |
| Bridges (`bridges/email/gmail-bridge.ts` etc.) | Stay in nova-api for V1. `nova/bridges/` is scaffolded but mostly empty. | Remote |
| Connection resolver | Stays in nova-api (handlers resolve connections before dispatch returns) | Remote |
| `NovaAgentsClient` (TS → Python) | Inverted. `nova/runtime/nova_api_client.py` is Python → TS now. The TS-side client can be deprecated. | Local |
| Telegram / Twilio / Slack / Email channels | TS keeps webhook signature verification + dedupe. Forwards normalized `Trigger` to Python. | Hybrid — TS ingress, Python graph |
| BullMQ workers (sync, ingestion, RAG indexer) | Stay in nova-api (TS) for V1 | Remote |
| Monitor (6 phases) | Stays in nova-api (TS) for V1; emits triggers into Python via the same `/v1/inbound/trigger` path | Remote |
| Mongoose schemas | Beanie ODM mirrors for *Python-owned* collections only; TS-owned collections accessed via Motor read-only | Hybrid by collection |
| Tasks orchestration (durable TaskState v2) | LangGraph `StateGraph` in `nova/agents/graph/main_loop.py` + Beanie `TaskStateV2` | Local |
| Main-loop redesign spec (10 stages) | The actual code shape of `main_loop.py` | Local |
| Drafter / Reviewer / Sender separation | Three specialist modules; sender has no LLM, drafter doesn't import the sender | Local |
| Idempotency keys | Already implemented in nova-api Mongo with TTL. Python forwards `idempotency_key`; TS handles storage. | Remote |
| Email RAG (`email_index`) | Python reads the same Mongo collection for ORIENT retrieval; TS keeps writing it via the indexer worker | Hybrid (Python read, TS write) |
| Life graph + contact facts | Read via remote tools. Python's life-graph curator specialist composes proposed updates that go through `life_graph_set` (remote). | Remote |
| Dashboard (Next.js) | Out of scope for V1 core. Read-only "what is the agent doing" SSE viewer is a stretch goal in `apps/api/`. | N/A |

---

## 5. Repository layout

```
nova-neo/
├── PROJECT_PLAN_V1.md           ← this document
├── README.md                    Quick start + invariants
├── pyproject.toml               uv/hatch; Python 3.13
├── uv.lock
├── .env.example
├── .python-version
│
├── apps/                        Process entry points. Each is a thin shell.
│   ├── api/                     FastAPI: webhooks, dashboard back-end, admin
│   │   ├── main.py
│   │   ├── routes/
│   │   │   ├── inbound_trigger.py   POST /v1/inbound/trigger  (from TS ingress)
│   │   │   ├── inbound_email.py     POST /v1/inbound/email    (from TS SES adapter)
│   │   │   ├── dashboard_sse.py     GET  /v1/dashboard/runs/stream  (stretch goal)
│   │   │   ├── admin_runtime.py     GET  /v1/runtime/tools/catalog   (Python-side view)
│   │   │   └── health.py            GET  /v1/health  (also reports remote-catalog status)
│   │   └── middleware/
│   │       ├── identity.py          (x-user-id / x-workspace-id / x-service-token)
│   │       └── request_id.py
│   │
│   ├── worker/                  Arq workers (Redis-backed; Python-only jobs)
│   │   └── main.py
│   │
│   └── monitor/                 Reserved for V2; V1 keeps monitor in nova-api/TS
│       └── README.md            Notes on the migration path
│
├── nova/                        The single shared library. Everything imports from here.
│   ├── config/
│   │   └── settings.py          Pydantic-Settings; env-driven; one Settings object
│   │
│   ├── identity/
│   │   ├── context.py           Identity(workspace_id, user_id, request_id, actor_id)
│   │   └── auth.py              service-token validation, identity-collision check
│   │
│   ├── contracts/               Tool Contract v2, Pythonized — byte-compatible with TS
│   │   ├── envelope.py          ToolResponse, Status enum, ErrorCode enum, ToolMetadata
│   │   ├── catalog.py           CatalogToolEntry, CatalogResponse, ETag
│   │   ├── validate.py          JSON-Schema-driven arg validation (jsonschema lib)
│   │   └── idempotency.py       hash_args(); reuses TS-side idempotency store via remote
│   │
│   ├── runtime/                 In-process tool gateway (replaces direct RA calls)
│   │   ├── registry.py          @register_local + register_remote; ToolHandler protocol
│   │   ├── dispatcher.py        invoke(): validate → idempotency → execute → finalize
│   │   ├── nova_api_client.py   NovaApiClient: HTTP wrapper for nova-api's RA
│   │   ├── remote_handler.py    RemoteHandler: ToolHandler over NovaApiClient
│   │   ├── local_handler.py     LocalHandler: ToolHandler over a Python coroutine
│   │   ├── boot.py              register_remote_tools() + enforce_contract() at startup
│   │   └── handlers/            Local Python handlers (Python-owned tools only)
│   │       ├── turn_state_handlers.py     turn_state_get, turn_summary_index, ...
│   │       └── diagnostic_handlers.py
│   │
│   ├── bridges/                 Provider adapters. Mostly empty in V1.
│   │   ├── base.py              Bridge protocol (forward-compatible with TS)
│   │   └── README.md            "Why most of this is empty in V1"
│   │
│   ├── state/                   Beanie ODM documents (Mongo)
│   │   ├── client.py            Motor + Beanie init
│   │   │
│   │   ├── readonly/            Mirrors of TS-owned collections (read-only access)
│   │   │   ├── user.py
│   │   │   ├── workspace.py
│   │   │   ├── connection.py
│   │   │   ├── contact.py
│   │   │   └── email_index.py
│   │   │
│   │   └── owned/               Python-owned collections (read + write)
│   │       ├── turn_state.py            TurnState (per-turn working state)
│   │       ├── turn_summary.py          structured turn record (RAG-indexed)
│   │       ├── task_state_v2.py         New durable TaskState matching main-loop-spec
│   │       ├── pending_decision.py
│   │       ├── frozen_facts_archive.py  immutable history of frozen frames
│   │       ├── agent_run_v3.py          per-turn run trace (replaces nova-api AgentRunV2)
│   │       └── audit_event_v2.py        Python-side audit log
│   │
│   ├── knowledge/
│   │   ├── life_graph_client.py     Wraps remote life_graph_* tools for ergonomics
│   │   ├── contact_facts_client.py  Wraps remote contact_* tools
│   │   └── learner_v2.py            New extractor; emits proposed updates via remote tools
│   │
│   ├── rag/
│   │   ├── embedder.py          OpenAI text-embedding-3-small wrapper
│   │   ├── store.py             Atlas Vector Search (or Qdrant) abstraction
│   │   ├── retriever.py         top_k retrieval used by ORIENT (reads email_index)
│   │   └── turn_summary_indexer.py  Writes turn-summary embeddings (Python-owned)
│   │
│   ├── agents/                  THE multi-agent architecture
│   │   ├── llm.py               Provider-abstract LLM factory (Anthropic, OpenAI)
│   │   ├── orchestrator.py      The main agent; create_react_agent over specialists
│   │   │
│   │   ├── specialists/         The advisor-pattern unit. One file = one specialist.
│   │   │   ├── triage.py                ask_triage_agent (Haiku-class)
│   │   │   ├── plan_critic.py           ask_plan_critic_agent (Haiku)
│   │   │   ├── email_research.py        ask_email_research_agent (read-only)
│   │   │   ├── email_drafter.py         ask_email_drafter_agent (compose; no send)
│   │   │   ├── email_reviewer.py        ask_email_reviewer_agent (no side effects)
│   │   │   ├── calendar_research.py
│   │   │   ├── calendar_planner.py
│   │   │   ├── contact_research.py
│   │   │   ├── contact_writer.py
│   │   │   ├── task_planner.py
│   │   │   ├── life_graph_curator.py
│   │   │   └── responder.py             Plain chat replies; no side-effect tools
│   │   │
│   │   ├── senders/             Deterministic. No LLM. One tool each.
│   │   │   ├── email_sender.py          Calls remote email_send with SendEnvelope
│   │   │   ├── calendar_sender.py       Calls remote calendar_create_event
│   │   │   └── message_sender.py        Calls remote messages_send
│   │   │
│   │   ├── guards/              Pure code. Run on every outbound message.
│   │   │   ├── unbacked_promises.py
│   │   │   ├── hallucinated_entities.py
│   │   │   ├── json_leak.py
│   │   │   └── policy.py
│   │   │
│   │   └── graph/               The 10-stage main loop, assembled in LangGraph
│   │       ├── state_schema.py          TurnState, FrozenFacts, Plan, Step, ...
│   │       ├── ingress.py               stage 1
│   │       ├── triage.py                stage 2
│   │       ├── orient.py                stage 3
│   │       ├── plan.py                  stage 4
│   │       ├── critique.py              stage 5
│   │       ├── gather.py                stage 6 (calls research specialists)
│   │       ├── freeze.py                stage 7 (pure code)
│   │       ├── route.py                 stage 8 (chat → responder, write → spec. pipeline)
│   │       ├── guard.py                 stage 9
│   │       ├── persist.py               stage 10
│   │       ├── meta_monitor.py          parallel observer (budgets + circuit breakers)
│   │       ├── budgets.py
│   │       ├── circuit_breakers.py
│   │       ├── approval.py              risk × autonomy table
│   │       └── main_loop.py             StateGraph.assemble() — the entrypoint
│   │
│   ├── channels/                Inbound trigger normalization (Python side)
│   │   ├── base.py              Trigger model, normalize_inbound()
│   │   ├── from_ts_ingress.py   Accepts pre-normalized triggers from TS webhooks
│   │   └── from_monitor.py      Accepts triggers emitted by the TS monitor
│   │
│   ├── queue/
│   │   ├── arq.py               Arq config + WorkerSettings
│   │   └── jobs.py              Python-only background jobs (turn-summary index, learner v2)
│   │
│   └── observability/
│       ├── logging.py           structlog JSON logs; field names aligned with TS
│       ├── tracing.py           OTel exporters (optional)
│       ├── events.py            run_step events for streaming UI
│       └── audit.py             write to AuditEventV2 collection
│
├── tests/
│   ├── unit/
│   ├── integration/             real Mongo (testcontainers) + real Redis
│   ├── e2e/                     full graph turns; remote tools mocked or live
│   └── fixtures/
│
├── scripts/
│   ├── dev_up.sh                docker compose up + wait + health checks
│   ├── seed_fixtures.py
│   ├── catalog_diff.py          compare local + remote catalogs; flag drift
│   ├── contract_check.py        run enforce_contract() and print catalog
│   ├── eval_run.py              fixture-driven turn replay
│   └── deploy.sh
│
└── infra/
    ├── docker-compose.yml       mongo + redis + nova-api + nova-neo-api + nova-neo-worker
    ├── Dockerfile
    └── deploy/                  fly.toml / railway.json / ec2.tf (TBD; co-locate with nova-api)
```

---

## 6. Architectural invariants

The following are non-negotiable. Every PR is checked against them.

1. **The orchestrator's tools are specialists, never raw providers.** No `gmail.send`, no `slack.post_message`, no direct HTTP calls to nova-api in the orchestrator's tool list — only `ask_email_drafter_agent`, `send_email_envelope`, `ask_messages_agent`, etc.
2. **Tool callers cannot tell local from remote.** All tool invocations go through `nova/runtime/dispatcher.py`. Specialists never instantiate `NovaApiClient` themselves.
3. **Capability separation is structural.** A drafter module must not `import` a sender module. A reviewer module must not import any module that does I/O outside read-only bridges. Senders must not import an LLM client. Enforced by `import-linter` contracts in CI.
4. **Every inter-stage and inter-agent payload is a Pydantic model.** No `dict[str, Any]` shuttled across boundaries. Validation aborts the turn loudly.
5. **The graph owns transitions.** Stage order in `nova/agents/graph/main_loop.py` is enforced in code; the LLM never picks the next stage.
6. **`TaskState` is the source of truth.** Chat history is supporting evidence. When they disagree, state wins.
7. **One tool, one name.** Tool names follow the v2 vocabulary (`<domain>_<verb>[_<qualifier>]`). The boot-time contract check rejects drift in the merged (local + remote) catalog.
8. **All enums are lowercase.** Enums in Pydantic models, in catalog `inputSchema`, and in Mongo documents. No `'NORMAL'` vs `'normal'` mismatches.
9. **Identity is in headers.** Bodies never carry `user_id`/`workspace_id`. The middleware lifts them into an `Identity` context object that flows through every call, including the HTTP call to nova-api.
10. **Idempotency on every write.** Every write tool accepts `idempotency_key`; replays return the original response with `metadata.idempotent_replay = true`. For remote tools, the TS-side store handles this transparently.
11. **Per-collection ownership.** Every Mongo collection has exactly one writer service. Cross-domain reads are fine; cross-domain writes are forbidden.
12. **No fake tests.** Every test result either runs against the real system (or testcontainers) or is marked `UNVERIFIED`.

---

## 7. The 10-stage main loop (Python/LangGraph)

The graph is the spine. Stages 1–3 always run (cheap). Stage 2 short-circuits 30–50% of turns. Stages 4–9 form the deep path. Stage 10 closes out.

```python
async def build_main_loop() -> CompiledGraph:
    g = StateGraph(TurnState)

    g.add_node("ingress", ingress_node)
    g.add_node("triage", triage_node)
    g.add_node("orient", orient_node)
    g.add_node("plan", plan_node)
    g.add_node("critique", critique_node)
    g.add_node("gather", gather_node)         # ReAct over read-only specialists
    g.add_node("freeze", freeze_node)         # pure code
    g.add_node("route", route_node)           # chat → responder, write → spec. pipeline
    g.add_node("guard", guard_node)           # post-hoc validators
    g.add_node("persist", persist_node)

    g.set_entry_point("ingress")
    g.add_edge("ingress", "triage")
    g.add_conditional_edges("triage", triage_router, {
        "exit": END,
        "fast_reply": "persist",
        "full_loop": "orient",
    })
    g.add_edge("orient", "plan")
    g.add_edge("plan", "critique")
    g.add_conditional_edges("critique", critique_router, {
        "approve": "gather",
        "revise":  "plan",
        "abort":   "persist",
    })
    g.add_edge("gather", "freeze")
    g.add_edge("freeze", "route")
    g.add_edge("route",  "guard")
    g.add_conditional_edges("guard", guard_router, {
        "ok":     "persist",
        "regen":  "route",
        "reject": "persist",
    })
    g.add_edge("persist", END)

    return g.compile(checkpointer=MongoDBSaver(...))
```

| # | Stage | Owner | Output | Budget |
|---|---|---|---|---|
| 1 | INGRESS | code | `Trigger`, locks, `TaskState` loaded | ~100 ms |
| 2 | TRIAGE | rules + Haiku | `{route, hint}` | ~100 ms, <$0.0001 |
| 3 | ORIENT | code + RAG (reads `email_index` + `turn_summary`) | `ContextPacket` | ~300 ms |
| 4 | PLAN | Sonnet (structured) | `Plan(steps=[Step,...])` | 1.5 s, ~1500 tok |
| 5 | CRITIQUE | Haiku | `{approve | revise | abort}` | ~300 ms |
| 6 | GATHER | ReAct over **research specialists** (which call remote read tools) | `FactBundle` | 8 s, 5 tool calls |
| 7 | FREEZE | code | `FrozenFacts` (validated) | ~50 ms |
| 8 | ROUTE | code dispatch | `DraftArtifact` or `UserReply` | 2 s for chat |
| 9 | GUARD | code | `{ok | regen | reject}` | ~200 ms |
| 10 | PERSIST | code | TaskState write + RAG index + follow-ups scheduled | ~500 ms |

`meta_monitor.py` runs in parallel, ticking every 2 s, force-aborting on stall, circular tool use, budget breach, or sustained provider failure (including a sustained nova-api outage).

---

## 8. The advisor pattern, applied across domains

Every specialist file looks structurally identical. This is the elemental unit.

### 8.1 Read specialists (one per domain)

Pure ReAct subagent. Gets a question, returns a string. Read-only tools — all of which are remote in V1.

- `ask_email_research_agent` → tools: `email_search`, `email_get`, `email_get_thread`, `email_list_threads`
- `ask_calendar_research_agent` → `calendar_list_events`, `calendar_get_event`, `calendar_list_attendees`
- `ask_contact_research_agent` → `contact_search`, `contact_get`, `contact_list_facts`
- `ask_life_graph_agent` → `life_graph_search`, `life_graph_get`
- `ask_task_research_agent` → `task_search`, `task_get`, `task_list_open`
- `ask_messages_research_agent` → `messages_search`, `messages_get_thread`

These are what the GATHER stage's ReAct loop calls.

### 8.2 Write specialists (drafter + reviewer)

Compose content. Cannot send.

- `ask_email_drafter_agent` → tools: read tools above + `email_get_thread` + `contact_get`. **Does not import the email sender.** Returns a `DraftArtifact`.
- `ask_email_reviewer_agent` → tools: `email_get_thread`, `contact_get`, `life_graph_search`. Returns a `ReviewResult(decision: approve_send | revise_draft | abort, reasons: [...])`.
- Same shape for calendar (`calendar_drafter`, `calendar_reviewer`) and tasks (`task_planner`).

### 8.3 Senders (deterministic, no LLM)

Single-tool wrappers. Take an immutable `SendEnvelope` built from `(DraftArtifact, ReviewResult.approve_send)`. Call exactly one *remote* tool via the dispatcher. Write a receipt.

- `send_email_envelope(envelope: EmailSendEnvelope, identity)` → `dispatcher.invoke("email_send", envelope.to_args(), identity, idempotency_key=envelope.idempotency_key)`
- `create_calendar_event(envelope: CalendarCreateEnvelope, identity)` → `dispatcher.invoke("calendar_create_event", ...)`
- `send_message_envelope(envelope: MessageSendEnvelope, identity)` → `dispatcher.invoke("messages_send", ...)`

These are NOT inside the orchestrator's tool list during GATHER. They are wired only into the ROUTE stage's write path, after a `ReviewResult.approve_send`.

### 8.4 The orchestrator agent

Lives in `nova/agents/orchestrator.py`. It is a `create_react_agent` whose tools are exactly the *research* and *drafter* specialists, plus `ask_responder_agent` for plain-chat answers. It never sees senders directly.

Outside of GATHER, the graph itself decides the next stage. The orchestrator is the brain of GATHER + ROUTE-chat; the graph is the brain of everything else.

---

## 9. Tool Contract v2, in Python

Every tool — local or remote — passes through `nova/runtime/dispatcher.py`. The contract mirrors `docs/tool-contract-v2.md` byte-for-byte:

```python
class ToolStatus(str, Enum):
    completed = "completed"
    partial_failure = "partial_failure"
    pending_confirmation = "pending_confirmation"
    rejected_by_provider = "rejected_by_provider"
    unauthorized = "unauthorized"
    validation_error = "validation_error"
    not_found = "not_found"

class ToolError(BaseModel):
    code: str
    message: str
    field: str | None = None
    details: dict | None = None

class ToolMetadata(BaseModel):
    request_id: str
    contract_version: str = "2.0.0"
    tool_name: str
    provider: str | None = None
    connection_id: str | None = None
    latency_ms: int
    idempotent_replay: bool = False
    next_hint: str | None = None

class ToolResponse(BaseModel):
    status: ToolStatus
    data: dict = Field(default_factory=dict)
    warnings: list[str] = Field(default_factory=list)
    errors: list[ToolError] = Field(default_factory=list)
    metadata: ToolMetadata
```

Catalog entries are Pydantic models with `input_schema` (JSON Schema) and `supports_idempotency: bool`. The registry collects them at import time (for local handlers) and at boot time (for remote handlers fetched from nova-api). `enforce_contract()` runs over the merged catalog and aborts startup on drift, missing schemas, or naming-rule violations.

The Python tool decorator for a *local* handler:

```python
@register_local(
    name="turn_summary_index",
    domain="diagnostic",
    verb="index",
    supports_idempotency=False,
    input_schema=TurnSummaryArgs.model_json_schema(),
    description="Index a structured per-turn summary for cross-turn recall.",
)
async def turn_summary_index(args: TurnSummaryArgs, identity: Identity) -> PartialEnvelope:
    await rag.turn_summary_indexer.index(identity, args)
    return ok(data={"indexed": True})
```

Remote handlers are not decorated — they're registered programmatically at boot (see §10).

---

## 10. The integration layer, in detail

This is the one piece that makes the hybrid architecture work. It lives in `nova/runtime/`.

### 10.1 `NovaApiClient`

```python
class NovaApiClient:
    """Async HTTP client for nova-api's RuntimeAuthority."""

    def __init__(
        self,
        *,
        base_url: str,                       # e.g. http://localhost:3000/v1
        service_token: str,                  # NOVA_AGENTS_SERVICE_TOKEN
        timeout_s: float = 30.0,
        max_retries: int = 3,
        retry_backoff_ms: int = 250,
    ):
        self.base_url = base_url.rstrip("/")
        self.service_token = service_token
        self._http = httpx.AsyncClient(timeout=timeout_s, http2=True)
        self._max_retries = max_retries
        self._backoff_ms = retry_backoff_ms

    async def fetch_catalog(self) -> CatalogResponse:
        r = await self._http.get(
            f"{self.base_url}/runtime-authority/tools/catalog",
            headers={"x-service-token": self.service_token},
        )
        r.raise_for_status()
        return CatalogResponse.model_validate(r.json())

    async def invoke(
        self,
        *,
        tool_name: str,
        args: dict,
        identity: Identity,
        idempotency_key: str | None = None,
    ) -> ToolResponse:
        body = {"tool_name": tool_name, "args": args}
        if idempotency_key is not None:
            body["idempotency_key"] = idempotency_key

        last_exc: Exception | None = None
        for attempt in range(self._max_retries):
            try:
                r = await self._http.post(
                    f"{self.base_url}/runtime-authority/tools/invoke",
                    headers=self._headers_for(identity),
                    json=body,
                )
                # v2 always returns 200 + envelope (even validation_error / unauthorized).
                # 4xx/5xx are transport errors — log and retry on 5xx, raise on 4xx.
                if r.status_code >= 500:
                    last_exc = TransportError(f"5xx from nova-api: {r.status_code}")
                elif r.status_code >= 400:
                    raise TransportError(f"4xx from nova-api: {r.status_code} {r.text}")
                else:
                    return ToolResponse.model_validate(r.json())
            except httpx.TimeoutException as e:
                last_exc = e
            except httpx.NetworkError as e:
                last_exc = e

            await asyncio.sleep((self._backoff_ms / 1000) * (attempt + 1))

        raise TransportError(f"nova-api unreachable for {tool_name}: {last_exc}")

    def _headers_for(self, identity: Identity) -> dict[str, str]:
        return {
            "x-service-token": self.service_token,
            "x-user-id": identity.user_id,
            "x-workspace-id": identity.workspace_id,
            "x-request-id": identity.request_id,
            "x-actor-id": identity.actor_id or "nova-neo",
            "content-type": "application/json",
        }
```

### 10.2 `RemoteHandler`

```python
class RemoteHandler(ToolHandler):
    """Implements the same protocol as LocalHandler, over HTTP."""

    def __init__(self, entry: CatalogToolEntry, client: NovaApiClient):
        self.name = entry.name
        self.entry = entry
        self._client = client

    async def execute(self, args: dict, identity: Identity) -> ToolResponse:
        idem = args.pop("idempotency_key", None)
        # Validation already happened in dispatcher.invoke(); we just pass through.
        return await self._client.invoke(
            tool_name=self.name,
            args=args,
            identity=identity,
            idempotency_key=idem,
        )
```

### 10.3 Boot sequence

```python
# nova/runtime/boot.py

async def bootstrap_runtime(settings: Settings) -> ToolRegistry:
    registry = ToolRegistry()

    # 1. Local handlers register themselves at import time via @register_local.
    import nova.runtime.handlers          # noqa: F401  (triggers registration)

    # 2. Connect to nova-api and pull the remote catalog.
    client = NovaApiClient(
        base_url=settings.nova_api_base_url,
        service_token=settings.nova_api_service_token,
    )
    remote_catalog = await client.fetch_catalog()

    # 3. Register a RemoteHandler for every remote entry that doesn't already
    #    have a local handler. Local always wins (used during migration).
    for entry in remote_catalog.tools:
        if registry.has_local(entry.name):
            log.info("skipping_remote_handler_for_local", tool=entry.name)
            continue
        registry.register_remote(entry, RemoteHandler(entry, client))

    # 4. Run the boot-time contract check on the merged catalog.
    enforce_contract(registry.catalog(), registry.handlers())

    # 5. Pin the remote catalog ETag so we can detect drift on hot reload.
    registry.pin_remote_etag(remote_catalog.etag)

    log.info(
        "runtime_ready",
        local_tools=registry.local_count(),
        remote_tools=registry.remote_count(),
        contract_version=remote_catalog.contract_version,
        catalog_version=remote_catalog.catalog_version,
        etag=remote_catalog.etag,
    )
    return registry
```

### 10.4 Identity propagation

The `Identity` object is built once per inbound request (in FastAPI middleware) and threaded through every layer:

1. FastAPI middleware reads `x-user-id`, `x-workspace-id`, `x-request-id` from the inbound request, validates the service token, and attaches `Identity` to the request scope.
2. The graph entrypoint copies `Identity` into `TurnState.identity`.
3. Every stage receives `TurnState`; every specialist gets `identity` as an explicit argument.
4. The dispatcher places `identity` on the wire when invoking a remote tool, exactly matching the headers nova-api expects.
5. nova-api enforces workspace scoping and identity-collision rejection — same rules already in place.

### 10.5 Validation, idempotency, errors

- **Validation:** the dispatcher validates `args` against the tool's `input_schema` *before* dispatch (local or remote). For remote tools, this means a malformed call never reaches the network — it returns a `validation_error` envelope from Python directly.
- **Idempotency:** keys are passed through. The TS side stores them; replays come back as `metadata.idempotent_replay=true`. Python's local handlers reuse the same Mongo `IdempotencyKey` collection (TS-owned writer) for read-checks, which is safe; for writes, Python's local handlers store under a Python-prefixed key namespace to avoid colliding.
- **Errors:** the seven `status` values map cleanly. The agent treats them uniformly. `validation_error` is a programming bug (loud log, abort step). `rejected_by_provider` is feedback for the drafter/reviewer loop. `unauthorized` and `not_found` propagate to the user with friendly framing. `partial_failure` carries `data.results[]` for per-item handling.
- **Transport errors** (network/5xx after retry): Python raises a `TransportError`, the meta-monitor's circuit breaker opens for the affected provider class, and the graph aborts the step with a `provider_unavailable` reason.

### 10.6 Catalog drift + hot reload

A small `apps/api/routes/admin_runtime.py` endpoint (`POST /v1/runtime/catalog/refresh`) re-fetches the remote catalog. If the new ETag matches the pinned one, no-op. If not, it diff-logs the changes; an operator decides whether to swap. The Python service does not auto-update live — catalog changes require a deliberate refresh to keep deploys auditable.

---

## 11. Inbound webhooks

Inbound is the other direction across the boundary. Two flows; we pick per channel.

### 11.1 Default for V1 — Option A: TS verifies, Python runs the graph

```
Telegram / Twilio / Slack / SES SNS
       │
       ▼
TS webhook handler (signature verify, dedupe, lock)
       │
       ▼  POST /v1/inbound/trigger
       ▼  body: { trigger: NormalizedTrigger, identity: { user_id, workspace_id } }
nova-neo `apps/api/routes/inbound_trigger.py`
       │
       ▼
nova/agents/graph/main_loop.ainvoke({"trigger": trigger}, config={...})
```

Why this is V1 default:

- Signature verification, dedupe, and per-user lock already work in TS; not worth reimplementing.
- The inbound shape is *one* — `NormalizedTrigger` — regardless of channel. Python sees uniform input.
- TS can keep emitting the trigger to either Python or its own legacy pipeline during migration, behind a feature flag.

The `NormalizedTrigger` model:

```python
class NormalizedTrigger(BaseModel):
    workspace_id: str
    user_id: str
    channel: Literal["telegram", "twilio", "slack", "email", "dashboard", "monitor"]
    message_id: str
    text: str
    attachments: list[AttachmentRef] = []
    metadata: dict = {}                # channel-specific bag
    received_at: datetime
```

The endpoint's job is bounded:

```python
@router.post("/v1/inbound/trigger", status_code=202)
async def inbound_trigger(trigger: NormalizedTrigger, identity: Identity = Depends(...)):
    thread_id = f"{identity.workspace_id}:{identity.user_id}:{trigger.channel}"
    config = {"configurable": {"thread_id": thread_id, "identity": identity.model_dump()}}
    asyncio.create_task(main_loop.ainvoke({"trigger": trigger}, config=config))
    return {"accepted": True, "thread_id": thread_id}
```

The graph runs in the background; the response is immediate so the TS webhook can ack the upstream provider.

### 11.2 V2 — Option B: Python receives directly

When a channel needs to migrate (e.g. Slack adds a feature that's natural to handle Python-side), we add a route to `apps/api/routes/<channel>.py` with the same signature verification logic and point the provider at it. The TS webhook for that channel is then deprecated.

V1 does not pursue this path. It is documented so the migration is one cleanly-scoped task per channel.

### 11.3 Monitor-emitted triggers

The TS monitor's 6 phases occasionally need to *initiate* a turn (e.g. "send the follow-up email for task X"). They do that by POSTing a `NormalizedTrigger` with `channel: "monitor"` to the same `/v1/inbound/trigger` endpoint. Python treats it identically — the graph runs end-to-end, the drafter/sender pipeline produces the user-visible message, the response goes back through the appropriate outbound channel.

---

## 12. State coherence

Both services share **one MongoDB**. Two simple rules keep this safe:

### 12.1 Per-collection ownership

Every collection has exactly one writer service. During V1:

| Owner | Collections |
|---|---|
| **TS (nova-api)** | `users`, `workspaces`, `members`, `connections`, `senders`, `assistants`, `contacts`, `contact_facts`, `global_profiles`, `conversations`, `normalized_messages`, `tasks` (legacy), `email_threads`, `email_index` (RAG), `calendar_events`, `life_entries`, `notification_queue_items`, `notification_logs`, `idempotency_keys`, `audit_event` (TS), telegram/twilio user links, channel link sessions |
| **Python (nova-neo)** | `turn_states`, `turn_summaries`, `task_states_v2`, `pending_decisions`, `frozen_facts_archive`, `agent_runs_v3`, `audit_event_v2`, `langgraph_checkpoints` |

The Python `state/readonly/` package has Beanie documents that mirror TS-owned schemas for read-only access. They explicitly do not expose `save()` or `insert()`. Anything that would mutate a TS-owned collection goes through a remote tool call instead — that's how the TS service stays the single writer and gets to apply its validation.

### 12.2 Cross-domain reads are encouraged

Python reading TS-owned collections directly is cheap and we encourage it for ORIENT (`email_index` for RAG, `contacts` for resolution, `life_entries` for context). The latency and load on nova-api are both reduced. The only rule is *don't write*.

### 12.3 Schema drift

Both sides version their own schemas. When TS changes a TS-owned schema, the change is communicated as a `state-schema-change` ADR; Python's mirror is updated in the same release. CI enforces a check that Python's read-only Beanie schema fields are a subset of the TS Mongoose schema (a small script that compares both).

---

## 13. Background work

Both services use **the same Redis** with separate key prefixes:

- `bull:*` — TS BullMQ workers (sync, ingestion, RAG indexer, monitor).
- `arq:nova-neo:*` — Python Arq workers (turn-summary indexer, learner v2, anything new the graph schedules).

V1 does **not** consolidate these. Each side runs the workers it needs against its own queue. Cross-process locks (per-user turn lock, 30 s TTL) live under `lock:turn:{workspace_id}:{user_id}` and are used by both sides via the same Redis primitive (a simple `SET NX EX 30`). The TS side is the canonical implementer; Python's lock helper calls `SET NX EX` against the same key.

A future V2 task is to converge the queue runtimes (likely Arq-only, with TS publishing jobs into Arq via a shim). Out of scope here.

---

## 14. Observability and correlation

One rule: every action is tagged with `request_id`. Python uses structlog with field names aligned with the TS logger (`event`, `request_id`, `tool_name`, `latency_ms`, `outcome`, `workspace_id`, `user_id`). When Python invokes a remote tool, it forwards `x-request-id`; the TS side echoes it in `metadata.request_id`. End-to-end traces work without new infra — `grep request_id=req_...` across both log streams gives you the full turn.

Concrete events:

- `inbound_trigger_received` (Python)
- `graph_stage_started` / `graph_stage_completed` with `stage` and `latency_ms` (Python)
- `tool_invocation_started` / `tool_invocation_completed` (Python dispatcher)
- `nova_api_bridge_request` (TS, already exists; correlates by `request_id`)
- `runtime_authority_invoke` (TS, already exists)
- `external_provider_call` (TS bridges)

Optional but recommended: OpenTelemetry. Both sides export traces with the same `trace_id` (W3C trace context propagated via `traceparent` header). Stretch goal for V1; mandatory for V2.

The streaming dashboard (stretch) consumes `graph_stage_*` events via SSE for a "what is the agent doing right now" view, similar to `advisor-multi-agent`'s web UI.

---

## 15. Failure handling

Three failure classes, each with a defined behavior.

### 15.1 nova-api transport errors (network, 5xx, timeout)

- `NovaApiClient` retries with exponential backoff (250 ms × n, max 3 attempts).
- After exhaustion, raises `TransportError`.
- Meta-monitor's circuit breaker for the provider class opens; subsequent calls in the same turn fast-fail.
- The graph's GATHER stage marks the step `insufficient_facts` with reason `provider_unavailable` and either aborts the turn or replies "I'm having trouble reaching that system right now — I'll try again shortly."
- A background recovery task pings `/v1/runtime/tools/catalog` every 30 s and closes the breaker on success.

### 15.2 v2 envelope error statuses

- `validation_error` — programming bug. Loud log, abort step, surface a generic apology.
- `unauthorized` — identity mismatch or missing capability. Surface a clarifying message; do not retry.
- `not_found` — surface naturally ("I couldn't find that contact").
- `rejected_by_provider` — feedback for the drafter/reviewer loop. The reviewer can revise and the drafter can retry within the revision cap (2). After cap exhaustion, abort with `max_revisions_exhausted`.
- `partial_failure` — `data.results[]` carries per-item outcomes; the agent reports successes and the failed items separately.
- `pending_confirmation` — write was staged but needs `confirmed=true` on a follow-up call. The graph creates a `pending_decision`, sends the user a preview, and exits the turn.
- `completed` — happy path.

### 15.3 LLM provider failures

- Anthropic 5xx or rate limit: circuit breaker per model. Triage's Haiku can fall through to OpenAI's `gpt-4.1-mini` with a `model_fallback=true` flag in the run trace. Sonnet plan calls don't fall back automatically (different reasoning quality); they retry once with backoff and abort on second failure.
- A single `nova/agents/llm.py` factory exposes `get_llm(role)` with role-keyed fallback rules.

---

## 16. Migration path: porting a bridge to Python

When we eventually want to port a bridge to Python, the architecture lets us do it without changing any call sites.

### 16.1 The mechanics

1. Implement `nova/bridges/<domain>/<provider>.py` — the Python adapter with the same method shapes as the TS bridge.
2. Implement `nova/runtime/handlers/<domain>_handlers.py` — register `LocalHandler`s for the tool names you want to move, decorated with `@register_local`.
3. The boot sequence (§10.3) sees a local handler exists for those names and skips the remote registration. `enforce_contract()` verifies the local input schema matches the v2 spec.
4. Specialists, the orchestrator, and the graph see no change.

### 16.2 The soak

Run with a feature flag (`PORTED_TOOLS=email_search,email_get`) that gates which names use the local path. For each tool under the flag:

- Run a sample (e.g. 5%) of calls through both implementations in shadow mode (Python invokes both, returns the local response, asserts envelopes match byte-wise except for `metadata.latency_ms` and `metadata.request_id`).
- After a green soak period (say, one week with zero diffs), flip the flag to 100%.
- Keep the TS handler around for one release as a fallback.
- Remove the TS handler in the following release.

### 16.3 The order

When and what to port is a product decision, not an architecture one. Likely candidates, prioritized:

1. Things that benefit from Python type sharing with the agent (`task_create`, `task_update`, `task_close`).
2. Things being rewritten anyway for Contract v2 (most write tools, currently in progress).
3. Things where Python has a strictly better library (e.g. an Outlook bridge using `msgraph-sdk`).
4. **Not** things that are working and stable (Gmail bridge with verify-after-write).

V1 ports nothing. V2 starts with Tasks (#1).

---

## 17. State and persistence (Python side)

For the collections nova-neo *owns*:

| Document | Purpose |
|---|---|
| `TurnState` | Per-turn working state — orchestrator memory, plan, gathered facts (within a turn) |
| `TurnSummary` | Cheap structured turn record `{user_message, intents, facts, outcome, entities}`; RAG-indexed |
| `TaskStateV2` | Durable, monitor-driven; the structured state the spec calls "TaskState" |
| `PendingDecision` | User-prompted decisions awaiting reply |
| `FrozenFactsArchive` | Immutable history of frozen frames per step (for replay + eval) |
| `AgentRunV3` | Per-turn run trace with stage-by-stage timings, tool calls, model usage |
| `AuditEventV2` | Python-side audit log (mirrors TS's `audit_event`, separate collection) |
| `langgraph_checkpoints` | LangGraph `MongoDBSaver` checkpointer collection, keyed by `thread_id` |

Beanie + Motor. Indexes declared on each document. Migrations tracked in `nova/state/owned/migrations/` (small Python scripts; no heavy framework).

Read-only mirrors in `nova/state/readonly/` for TS-owned collections used during ORIENT and GATHER. They expose only `find()` / `find_one()` / `aggregate()` — no write methods.

---

## 18. Channels and ingress (full picture)

### 18.1 Inbound flow per channel (V1)

| Channel | Verifier | Trigger emitter | Notes |
|---|---|---|---|
| Telegram | TS `telegram-app/` | TS posts to Python `/v1/inbound/trigger` | Existing webhook stays |
| Twilio (SMS/WhatsApp) | TS `twilio-app/` | Same | |
| Slack | TS `slack-app/` | Same | |
| Email (SES managed) | TS `managed-email-worker` | Same with `channel="email"` | The SES → S3 → SNS pipeline stays TS-owned |
| Email (Gmail user mailbox) | TS Gmail sync worker (Bull) | TS posts a `channel="email"` trigger when a relevant message is detected | |
| Dashboard | Python (no signature verification needed; cookie auth) | Direct to graph | The one channel where Python receives directly |
| Monitor (synthetic) | TS monitor cycle | TS posts with `channel="monitor"` | |

### 18.2 Outbound flow per channel (V1)

All outbound goes through the sender pipeline → remote tool → TS bridge → provider:

| Channel | Sender | Remote tool | TS bridge |
|---|---|---|---|
| Email | `email_sender` | `email_send`, `email_reply`, `email_forward` | Gmail bridge / SES |
| Calendar | `calendar_sender` | `calendar_create_event`, `calendar_update_event`, `calendar_cancel_event` | Google Calendar |
| Telegram | `message_sender` | `messages_send` (provider=telegram) | Telegram provider |
| Slack | `message_sender` | `messages_send` (provider=slack) | Slack provider |
| SMS | `message_sender` | `messages_send` (provider=twilio) | Twilio provider |

The orchestrator never knows which channel an outbound message will hit — it composes a `MessageSendEnvelope` whose `provider` field is determined by the originating `Trigger.channel` plus the user's settings.

---

## 19. Monitor (V1 stays in TS)

`MonitorCycleService` in nova-api keeps running on its 5-minute BullMQ tick. The 6 phases (`email_reply_detection`, `orphaned_thread`, `rsvp_polling`, `task_expiration`, `followup_cadence`, `event_alerts`) are unchanged.

When a phase needs to *initiate* a user-visible action — send a follow-up email, prompt the user about a missed RSVP, escalate an expiring task — it does so by POSTing a `NormalizedTrigger` to Python's `/v1/inbound/trigger` with `channel="monitor"`. Python runs the full graph from there, including drafter/reviewer/sender. The user-visible behavior comes out of nova-neo's pipeline; the trigger origin came from TS.

V2 ports the monitor to Python (`apps/monitor/main.py`), but only after the new TaskStateV2 has soaked.

---

## 20. Bridges (where they live in V1)

| Domain | Provider | Lives in | Tools exposed |
|---|---|---|---|
| Email read/write | Gmail | nova-api (TS) | `email_search`, `email_get`, `email_get_thread`, `email_list_threads`, `email_draft`, `email_send`, `email_send_draft`, `email_reply`, `email_forward`, plus 7 per-message actions and 4 account-level rules |
| Email outbound | SES (managed) | nova-api (TS) | Same `email_send` etc., dispatched to SES when the user is on managed email |
| Email inbound | SES + S3 + SNS | nova-api (TS) | n/a (inbound, not a tool) |
| Calendar | Google | nova-api (TS) | `calendar_list_events`, `calendar_get_event`, `calendar_create_event`, `calendar_update_event`, `calendar_cancel_event`, `calendar_list_attendees` |
| Messages | Telegram, Slack, Twilio | nova-api (TS) | `messages_send`, `messages_reply`, `messages_search`, `messages_get_thread` |
| Contacts | Mongo + canonicalizer | nova-api (TS) | `contact_search`, `contact_get`, `contact_create`, `contact_update`, `contact_delete`, `contact_set_fact`, `contact_list_facts` |
| Life graph | Mongo | nova-api (TS) | `life_graph_search`, `life_graph_get`, `life_graph_set` |
| Tasks (durable) | Mongo | TaskStateV2 in nova-neo (Python); legacy task tools temporarily remote | `task_create`, `task_update`, `task_close`, `task_cancel`, `task_search`, `task_get`, `task_list_open` — V1: remote; V2: local |
| Diagnostics | n/a | nova-neo (Python) | `diagnostic_ping`, `turn_summary_index`, `turn_state_get` |

The verify-after-write helpers (`verify.ts`) on the TS side stay where they are. When `email_send` returns to Python, the envelope already represents a message that has been read back from Gmail and confirmed.

---

## 21. Implementation phases

Each phase ends with a runnable system, demoable on a fresh `docker compose up`. The hybrid integration is on the critical path — it's done in Phase 2, before any agent code, and most subsequent phases consume it as-is.

### Phase 0 — Bootstrap (1–2 days)
- `pyproject.toml` (uv), `.env.example`, `.python-version`, `pre-commit`, `ruff`, `mypy --strict`, `import-linter` config (with stub contracts).
- `nova/config/settings.py` reading `MONGODB_URI`, `REDIS_URL`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `NOVA_API_BASE_URL`, `NOVA_API_SERVICE_TOKEN`.
- `infra/docker-compose.yml`: mongo + redis + nova-api (built from sibling repo) + nova-neo-api + nova-neo-worker.
- `apps/api/main.py` minimal FastAPI with `/v1/health` reporting both Python and remote-catalog status.
- `nova/observability/logging.py` structlog with field names aligned to TS.
- CI: ruff + mypy + pytest skeleton.

**Exit:** `curl localhost:8000/v1/health` returns `{ "status": "ok", "remote_catalog": null, "version": "..." }`.

### Phase 1 — Contracts and dispatcher skeleton (2–3 days)
- `nova/contracts/envelope.py`, `catalog.py`, `validate.py`, `idempotency.py`.
- `nova/runtime/registry.py` + `dispatcher.py` + `local_handler.py`.
- `nova/runtime/handlers/diagnostic_handlers.py` with one tool (`diagnostic_ping`).
- `enforce_contract()` running over the local-only registry.
- Unit tests: validation, idempotency hashing, envelope shape.

**Exit:** Python-only `dispatcher.invoke("diagnostic_ping", ...)` returns a v2 envelope. Boot fails if naming rules are violated.

### Phase 2 — nova-api integration (3–4 days) **[critical path]**
- `nova/runtime/nova_api_client.py`: `fetch_catalog()`, `invoke()`, retry, identity headers.
- `nova/runtime/remote_handler.py`: implements the same protocol as `LocalHandler`.
- `nova/runtime/boot.py`: `bootstrap_runtime()` registers all remote tools and runs `enforce_contract()` over the merged catalog.
- `apps/api/routes/admin_runtime.py`: `GET /v1/runtime/tools/catalog` (Python view of merged catalog), `POST /v1/runtime/catalog/refresh`.
- `apps/api/routes/health.py` reports remote-catalog ETag + tool count.
- Integration tests: spin up nova-api in docker-compose; confirm Python sees every TS tool; invoke `email_search` end-to-end against a seeded Gmail connection in dev; confirm idempotency replay works.
- `scripts/catalog_diff.py`: prints diff between local and remote catalogs.

**Exit:** From a Python REPL, `await dispatcher.invoke("email_search", {"query": "from:maria"}, identity)` returns a real v2 envelope with real Gmail data. Boot logs `runtime_ready local_tools=1 remote_tools=N`.

### Phase 3 — State + Identity (2–3 days)
- Beanie for owned collections: `TurnState`, `TaskStateV2`, `AgentRunV3`, `AuditEventV2`, `langgraph_checkpoints` (handled by the saver).
- Read-only mirrors: `User`, `Workspace`, `Connection`, `Contact`, `EmailIndex`.
- Identity middleware + `Identity` context object + identity-collision rejection on inbound.
- Audit-event writer wired to the dispatcher (every invoke → one audit row).

**Exit:** Two seeded users in Mongo (one read from TS-owned `users`, one Python-owned record). Identity headers carry through every tool invocation. Dispatcher writes audit rows.

### Phase 4 — First specialists (the elemental pattern lands) (3–4 days)
- `nova/agents/llm.py` factory.
- `nova/agents/specialists/email_research.py` (advisor pattern, read-only; tools = remote `email_search`, `email_get`, `email_get_thread`).
- `nova/agents/specialists/responder.py` (chat replies; no side-effect tools).
- `nova/agents/orchestrator.py` builds a `create_react_agent` with `[ask_email_research_agent, ask_responder_agent]` and a `MemorySaver` (LangGraph checkpoint backend stays in-memory for this phase).
- `scripts/chat.py` CLI smoke test.
- Streaming-friendly invocation (`astream` with `stream_mode="updates"`) tested.

**Exit:** From a CLI, `chat("show me my last 3 emails from Acme")` works end-to-end against real Gmail through the orchestrator → research specialist → remote tool → nova-api → Gmail.

### Phase 5 — Drafter / Reviewer / Sender (4–5 days)
- `email_drafter.py`, `email_reviewer.py`, `senders/email_sender.py`.
- Pydantic envelopes: `DraftArtifact`, `ReviewResult`, `EmailSendEnvelope`.
- Approval policy table (`graph/approval.py`) — `risk_level × autonomy_level`.
- `import-linter` contracts: drafter cannot import sender; reviewer cannot import any I/O module; sender has no LLM dependency.
- The sender's `send_email_envelope` calls `dispatcher.invoke("email_send", ...)` (remote).
- Verify-after-write happens TS-side; Python receives a confirmed envelope.

**Exit:** A user-initiated draft → reviewer-approved → sender-emitted email, all wired through Pydantic envelopes. CI fails if the import contract is violated. Idempotency-key replays return the original envelope.

### Phase 6 — Main loop skeleton (5–6 days)
- All 10 stage nodes scaffolded in `nova/agents/graph/`.
- `TurnState` schema, `Plan`, `Step`, `FrozenFacts`.
- INGRESS with per-user lock + dedupe.
- Triage rules + Haiku fallback (cheap path that exits 30–50% of turns).
- Plan critic (Haiku).
- Gather node calling the research specialists.
- Freeze node, Guard node (with the four code validators in `nova/agents/guards/`).
- Persist node writing TaskStateV2 + scheduling follow-ups (initially synchronous; async via Arq comes in Phase 9).
- LangGraph `MongoDBSaver` keyed by `thread_id`.
- Meta-monitor with budgets and circuit breakers.

**Exit:** A scripted turn (`"please draft a reply to Maria's last email and send it"`) walks all 10 stages with stage-by-stage logs, triage exits work, and a chat-only turn (`"hi"`) exits at TRIAGE in <300 ms.

### Phase 7 — Specialist breadth (4–6 days)
- Read specialists: `calendar_research`, `contact_research`, `life_graph`, `task_research`, `messages_research`.
- Write specialists: `calendar_planner`, `calendar_drafter`, `calendar_reviewer`, `contact_writer`, `task_planner`, `life_graph_curator`.
- Senders: `calendar_sender`, `message_sender`.
- Approval policy entries for each domain.
- Each specialist's tools resolve to remote v2 tools — no new bridge work.

**Exit:** "Schedule a 30-min call with Maria next Tuesday afternoon" runs end-to-end; the resulting event is real and the user gets a confirmation Telegram message.

### Phase 8 — Inbound channels (3–4 days)
- `apps/api/routes/inbound_trigger.py` POST endpoint.
- `apps/api/routes/inbound_email.py` POST endpoint.
- Trigger normalization (`nova/channels/from_ts_ingress.py`) + dedupe by `(workspace_id, channel, message_id)`.
- TS-side change: telegram/twilio/slack/email handlers in nova-api forward to Python (behind a `FORWARD_TO_NOVA_NEO=true` flag) instead of (or alongside) their existing pipeline.
- Per-user turn lock honored across both sides via shared Redis key.

**Exit:** A real Telegram message reaches Python's graph and produces a real reply that goes back through the TS Telegram bridge. Same for an inbound email.

### Phase 9 — Workers + RAG + monitor integration (4–5 days)
- Arq worker process running `turn_summary_indexer` and `learner_v2`.
- `nova/rag/retriever.py` reads `email_index` (TS-owned, Python-read) and `turn_summary` (Python-owned) for ORIENT.
- TS monitor's 6 phases updated to POST `/v1/inbound/trigger` with `channel="monitor"` for any phase that needs to initiate a user-visible action.
- Async follow-up scheduler in PERSIST (Arq-backed) for tasks with deadlines.

**Exit:** A deadline passes; the TS monitor posts a synthetic trigger; Python's graph drafts and sends the follow-up; the user receives a real follow-up message generated through the same drafter/sender pipeline.

### Phase 10 — Eval, observability, deploy (3–5 days)
- `scripts/eval_run.py` — fixture-driven turn replay; emits per-stage timings, model usage, budget compliance.
- Structured `graph_stage_*` events streamed via SSE on `apps/api/routes/dashboard_sse.py`.
- `infra/Dockerfile`, deploy target chosen (likely co-located with nova-api on the same EC2).
- Production smoke tests: real-system curl batch + Mongo verification on both Python-owned and TS-owned collections.
- Catalog drift alarm wired to logs.

**Exit:** Production deploy, real users on Telegram, eval suite green, monitor cycle running on schedule, end-to-end SSE viewer showing live turns.

**Total wall-clock estimate:** 7–9 weeks for one engineer working full-time. Faster than the pure-Python plan because Phases 3 and 4 of the previous draft (build Gmail/calendar bridges) collapsed into "talk to nova-api over HTTP."

---

## 22. What V1 explicitly does *not* try to do

- **No bridge ports.** Gmail, Calendar, Slack, Twilio, SES — all stay in nova-api. Migration is V2.
- **No web dashboard parity.** A read-only "what is the agent doing" SSE viewer is the maximum scope. Account management UI, connections UI, settings UI all live in V1.5.
- **No multi-tenant billing / usage / quotas** in nova-neo. The TS side already has these; Python passes through.
- **No Outlook / Microsoft Calendar / WhatsApp Cloud.** Same reason — bridges live in TS, none of these are scheduled there for V1.
- **No customer BYO SMTP path.** SES-managed only.
- **No Mailcow.** Period.
- **No replicated v5 quality eval system.** A minimal fixture replay covers V1; the full golden-eval system is V2.
- **No queue-runtime consolidation.** BullMQ on TS, Arq on Python, separate prefixes. Convergence is V2.
- **No Python monitor.** TS keeps its 6-phase monitor; it just emits triggers into Python.
- **No catalog mutation from Python.** Python only *consumes* the remote catalog. Adding a new email tool means changes in nova-api first.

---

## 23. Why this is the right shape

Three properties make extension cheap, which is the actual point of V1.

**One.** Adding a new domain — say, a CRM — has two clean paths:
- **TS-side bridge** (most likely for a provider integration): add the CRM bridge in nova-api, register handlers in the v2 catalog, hot-refresh Python's remote catalog. The Python orchestrator gets a new specialist file (`crm_research.py`, `crm_writer.py`) plus one line in the orchestrator's tool list. No graph rewiring.
- **Python-side bridge** (most likely for graph-internal tools): drop a `LocalHandler` in `nova/runtime/handlers/`. Same Python specialist + orchestrator changes.

In both cases: no graph rewiring, no database migration, no orchestrator brain surgery.

**Two.** Adding a new channel has the same two-path symmetry. TS-side keeps verifying signatures and posting normalized triggers; Python receives them through one stable endpoint. If we want Python to take over a channel, it's a localized swap.

**Three.** Adding a new agent shape — say, a "research collator" subagent that reads multiple specialists and synthesizes — is one new file in `nova/agents/specialists/` plus one line in the orchestrator's tool list. The advisor pattern is the elemental unit; you compose by adding files, not by editing the spine.

The cost of getting V1 right is paid once, in the integration layer (§10), the contract enforcement, the import boundaries, and the graph topology. The benefit compounds every time we add a new capability after that, regardless of which side of the boundary it lands on.

---

## 24. Open questions for V1 kickoff

These need a decision before Phase 0 starts. None of them block the plan; they shape concrete choices inside it.

1. **Hosting target.** Co-locate Python + TS on the same EC2 box (simpler, lower latency, current default), or split (cleaner ops, more cost). Recommendation: co-locate for V1.
2. **LangGraph checkpointer backend.** MongoDB is the natural choice (already a dependency). Confirm `langgraph-checkpoint-mongodb` is mature; if not, fall back to Redis checkpointer.
3. **Vector store.** Atlas Vector Search (single-DB story) vs. Qdrant (purpose-built; better filtering). Lean toward Atlas for V1 simplicity, especially since `email_index` is already an Atlas collection.
4. **LLM defaults.** Anthropic Claude as primary (Sonnet for plan/draft/respond, Haiku for triage/critique/classify). OpenAI for embeddings and circuit-breaker fallback. Confirm.
5. **Service token scope.** One token shared across all Python → TS calls (current default), or rotate per service role. Recommendation: one token for V1, rotate in V2.
6. **Catalog refresh policy.** Manual (`POST /v1/runtime/catalog/refresh` on deploy) vs. periodic (every 5 minutes) vs. on-demand-with-ETag-check. Recommendation: manual on deploy + a once-per-hour ETag check that logs (does not auto-update) on drift.
7. **TS-side feature flag for forwarding to Python.** Per-channel (`FORWARD_TELEGRAM_TO_NOVA_NEO=true`) vs. per-user (rollout to specific workspaceIds first). Recommendation: per-user — it lets the team dogfood without breaking production users on day one.
8. **Where the Linear-style pipeline protocol lives.** Either keep the agents/ pipeline conventions from nova-api, or simplify to a lightweight ADR + smoke-test discipline. Lean toward simplification for V1.

A short kickoff doc settling these eight points is the only prerequisite for starting Phase 0.
