# CyberGuardian — V8 Independent Architecture Design & Forensic Review

**Role:** Independent Senior Systems Architect / Architecture Auditor
**Scope of inputs:** Volume 0–7 design documents, `ARCHITECTURE_DECISIONS.md`, and the supplied V0–V7 current-state forensic audit report.
**Explicit limitation:** No live repository access was available for this review. Nothing below should be read as "I inspected the code" — every claim is tagged as one of:

- **[FACT]** — stated directly in the supplied documents
- **[INFERENCE]** — a reasonable conclusion drawn by combining stated facts
- **[RECOMMENDATION]** — an architectural proposal, not a claim about current state
- **[UNKNOWN]** — cannot be determined from the supplied materials; requires direct repository verification before V8 implementation begins

No code was written, no files were modified, no flags were changed, and no V8 implementation is authorized by this document. This is a design artifact for Owner review.

---

## 1. Executive Verdict

**REQUIRES ARCHITECTURAL REWORK — NOT YET READY FOR V8 IMPLEMENTATION, READY FOR V8 DESIGN.**

[FACT] The supplied audit reports a hardened, cryptographically-governed execution core (ExecutionGate, PolicyAggregator, TurnRegistry/TurnContext, ExecutionGrant) that failed closed with zero safety violations during the uptime incident, and a continual regression suite of 1,259 collected / 1,253 passed / 6 skipped / 0 failed.

[FACT] The same audit documents that natural-language operational requests do not converge on that execution core: they are misclassified by `core/intent_interpreter.py`, dead-ended by a legacy Phase 1A stub in `core/authority_pipeline.py`, excluded from multi-agent dispatch by `core/agent_selector.py`, and answered by `core/response_aggregator.py` without any live-result grounding — producing a fabricated uptime figure sourced from conversational memory.

[INFERENCE] This is not a security defect (the safety perimeter held), but it is a **functional integration defect** that blocks the stated long-term goal of a multi-agent AI-OS: if natural-language requests cannot reliably reach governed tools, no future agent (Coding, Browser, Research, Data Analysis) can be given natural-language tasks without inheriting the same failure mode.

**Verdict rationale:** The safety substrate is sound enough that V8 does not need to rebuild governance — it needs to *finish wiring the plumbing* between natural-language understanding, canonical tool execution, and response grounding, without touching the parts that are already proven. That is a scoped, well-defined integration project, not a rewrite. Hence "requires rework" applies specifically to the routing/grounding/tool layers, not to the system as a whole.

---

## 2. Independent Validation of Previous Audit

I cannot re-run tests or re-read source against the repository, so "confirmation" here means *internal consistency and plausibility against the rest of the supplied evidence*, not independent repository verification.

| Finding | My Assessment | Basis |
|---|---|---|
| A. Natural-language execution convergence gap (uptime incident) | **CONFIRMED (documentary)** | [FACT] The audit gives a specific reproducible trace (regex mismatch on "current uptime" → INFORMATIONAL → research/memory agents → fabricated "Day 1 of 120" answer) consistent with the described `_SPECIFIC_ACTION_PATTERNS` regex and `agent_selector.py` exclusion of `execution_agent`. Internally consistent; no contradicting evidence in the supplied materials. |
| B. Multiple independent routing/classification layers | **CONFIRMED (documentary)** | [FACT] `intent_interpreter.py`, `authority_pipeline.py`, `query_classifier.py`, `intelligence_router.py`, `agent_selector.py` are each independently described with distinct responsibilities and no shared state, matching AD entries and the Volume 6/7 component list. |
| C. System tools not canonical (uptime etc. not in ToolRegistry) | **CONFIRMED (documentary)** | [FACT] Group-A commands are stated to live only in `config/whitelist.json`, while ToolRegistry is described as holding only in-process Python capability tools (`rag_search`, `retrieve_context`, `score_importance`, etc.). |
| D. Response grounding missing | **CONFIRMED (documentary)** | [FACT] `core/response_aggregator.py` is explicitly classified MISSING for grounding, with no evidence validator or provenance checker described. |
| E. Memory/RAG/live-tool separation non-compliant | **CONFIRMED (documentary)** | [FACT] Explicitly classified NON-COMPLIANT in the capability matrix, with the uptime incident as the concrete instance. |
| F. Context architecture fragmentation | **PARTIALLY CONFIRMED** | [FACT] `TurnContext` is described as an immutable, well-governed carrier for tier/turn-id. [FACT] Conversational/task context is separately described as raw mutable dicts. [INFERENCE] "Fragmentation" is accurate for *conversational* context, but the *security/execution* context (the part that actually matters for the safety perimeter) is described as solid — so the severity is lower than "fragmentation" implies at the security layer, and higher at the semantic/task layer. |
| G. Multi-agent architecture gaps (no A2A messaging, no handoff) | **CONFIRMED (documentary)** | [FACT] Listed explicitly as MISSING capabilities #9 (agent-to-agent communication) and #23 (task handoff) in the 30-capability matrix, with no contradicting description elsewhere. |

**New finding (not flagged as prominently in the source audit):** [INFERENCE] The audit lists *three separate classification/routing passes* (intent_interpreter, query_classifier, agent_selector) as sequential and non-communicating, but does not explicitly flag that this also means **policy/tier context is not visibly threaded through query_classifier or agent_selector** — i.e., by the time a request reaches an agent, it's unclear whether that agent call still carries `TurnContext.execution_tier`. This is listed in the matrix as capability #29 "PARTIALLY IMPLEMENTED," which supports the inference, but it deserves explicit call-out as a V8 blocking concern (see §8) because any future execution-capable agent needs a *provable* tier-carrying path, not an inferred one.

---

## 3. V0–V7 Current Architecture Status

Reproduced and organized from the supplied Volume Origin table — no new claims added here beyond re-grouping.

| Volume | Status [FACT] | Active / Reusable [FACT] | Historical / Superseded [FACT] | Architectural Concern [INFERENCE] |
|---|---|---|---|---|
| V0 | CLOSED AND CURRENT | Whitelist/policy engine, command classification, safety bounds | — | None identified; foundation for V8 tool schemas. |
| V1 | CLOSED BUT EVOLVED | Conversation memory concept | JSON persistence (migrated to SQLite in V5) | None; superseded cleanly. |
| V2 | HISTORICAL / RETAINED | Voice I/O loop | `AgentEngine` (superseded by MultiAgentController) | Retain voice I/O; treat AgentEngine as dead weight unless test-only. |
| V3 | CLOSED AND CURRENT | Security monitoring, Telegram alerting | — | Reusable as an "Automation/Alerting Agent" surface for V8. |
| V4 | CLOSED BUT PARTIALLY SUPERSEDED | Threat intel feeds, honeypots | Direct nmap calls (converged into ExecutionGate in V7) | Confirms precedent: side-effecting host operations *have* been successfully migrated into ExecutionGate before (nmap). This is the template V8 should reuse for uptime/system tools. |
| V5 | CLOSED BUT EVOLVED | FAISS RAG, HackerGuardian, unified SQLite DB | V5 sandbox (augmented, not replaced, by Cgroup V2); ML ranker deferred | RAG/memory substrate is solid and reusable; do not rebuild. |
| V6 | CLOSED BUT PARTIALLY SUPERSEDED | Intelligence router, multi-agent dispatch, workflow engine | `ExecutionAgent` role converged into ExecutionGate; autonomous execution frozen | This is the layer with the most V8 work: classifier, selector, aggregator all need extension, not replacement. |
| V7 | CLOSED / GOVERNANCE CLOSED | ExecutionGate, PolicyAggregator, TurnRegistry/TurnContext, TrajectoryStore, ToolRegistry, Cgroup/Sandbox V2, F-01 tier scoping | Phase 1A natural-language deny-only stub (legacy, described as obsolete even within V7) | **V7 must stay closed.** The Phase 1A stub is the one piece of V7 that is itself flagged as a dead-end artifact — V8 replaces its behavior via a new component, not by reopening V7's governed core. |

---

## 4. Complete Component Audit

Reproduced verdicts from the supplied audit, organized by subsystem, with my independent classification agreement noted.

### A. Core / Orchestration & Authority
- `core/execution_gate.py` — **IMPLEMENTED**, fully compliant [FACT]. **Do-not-touch.**
- `core/policy_aggregator.py` — **IMPLEMENTED** [FACT]. **Do-not-touch.**
- `core/turn_registry.py` / `core/turn_context.py` — **IMPLEMENTED** [FACT]. **Do-not-touch.**
- `core/execution_grant.py` — **IMPLEMENTED** [FACT]. **Do-not-touch.**
- `core/explicit_execution_pipeline.py`, `core/shadow_logger.py`, `core/rollout_governance.py` — **IMPLEMENTED** [FACT]. Reusable as-is.
- `core/authority_pipeline.py` — **PARTIALLY IMPLEMENTED** [FACT]: ingress classification sound, natural-language ACTION_REQUEST path dead-ended by legacy Phase 1A stub.
- `core/intent_interpreter.py` — **PARTIALLY IMPLEMENTED** [FACT]: regex-based, brittle on paraphrase.
- `core/operation_resolver.py` — **IMPLEMENTED**, fully compliant [FACT].

### B. Routing, Intelligence & Multi-Agent
- `core/query_classifier.py` — **PARTIALLY IMPLEMENTED** [FACT]: lacks execution/operational-state intent class.
- `core/agent_selector.py` — **PARTIALLY IMPLEMENTED** [FACT]: explicitly excludes `execution_agent` from automated selection.
- `core/multi_agent_controller.py`, `core/agent_registry.py` — **IMPLEMENTED** [FACT].
- `core/response_aggregator.py` — **PARTIALLY IMPLEMENTED**, but functionally **NON-COMPLIANT** for grounding [FACT].
- `core/intelligence_router.py`, `core/source_ranker.py`, `core/token_allocator.py` — **IMPLEMENTED** [FACT]. Static ranker is authoritative; ML ranker correctly disabled per AD-10.

### C. Agents & Execution Engines
- `security/execution_agent.py` — **IMPLEMENTED**, active but supervised, callable only when explicitly requested in context [FACT]. Architecturally isolated from automatic dispatch [FACT].
- `rag/research_agent.py`, `memory/memory_agent.py`, `security/security_agent.py`, `security/exploit_agent.py` — **IMPLEMENTED** [FACT]. ExploitAgent correctly planning-only [FACT] — consistent with AD-15 §8 "Offensive Containment."
- `core/workflow_engine.py`, `core/autonomous_executor.py`, `core/task_scheduler.py` — **IMPLEMENTED but DISABLED** [FACT], correctly gated by feature flags per AD-10/AD-11.

### D. Sandboxing & Isolation
- `security/sandbox_manager.py` — **IMPLEMENTED, ACTIVE** (current execution backend) [FACT].
- `security/cgroup_manager.py`, `security/agent_sandbox_v2.py` — **IMPLEMENTED, DISABLED (canary-tested)**, fail safe to V5 sandbox [FACT]. **Do-not-touch** pending explicit production-activation decision (out of scope for V8 per governance rules).

### E. Memory & Knowledge (RAG)
- `memory/memory_db.py`, `memory/memory_manager.py`, `memory/memory_coordinator.py`, `memory/memory_router.py` — **IMPLEMENTED** [FACT], but memory_coordinator/router are flagged **NON-COMPLIANT at the operational boundary** — they run indiscriminately on operational queries [FACT].
- `rag/rag_engine.py`, `rag/vector_store.py`, `rag/embedding_engine.py`, `rag/taxonomy_registry.py` — **IMPLEMENTED** [FACT]. Consistent with AD-02/AD-04/AD-05/AD-14.

### F. Tools, Telemetry & Observability
- `core/tool_registry.py` — **PARTIALLY IMPLEMENTED** [FACT]: schema/permission engine implemented, but Group-A OS tools are absent from it.
- `core/trajectory_store.py` — **IMPLEMENTED** [FACT], but lacks a read/retrieval API — flagged **PARTIALLY IMPLEMENTED** for capability #3 (episodic memory) specifically because writes exist without reads.
- `core/performance_baseline_store.py`, `core/performance_regression_detector.py`, `core/audit_logger.py`, `runtime/startup_validator.py` — **IMPLEMENTED** [FACT].

[UNKNOWN] Whether any of these modules have been modified, refactored, or renamed since the audit date (2026-09-05) cannot be determined without direct repository access at V8 kickoff time. **V8 Phase 0 must re-verify this table against the live repository before any component work begins** (see §12, Phase V8-A).

---

## 5. AI-OS Capability Matrix

Reproducing the audit's 30-capability assessment as the baseline [FACT], since it is already evidence-cited in the source document. I have not altered any classification — doing so without repository access would be speculation. Where I have an independent observation, it is marked separately.

| # | Capability | Classification [FACT, per audit] | Independent Note |
|---|---|---|---|
| 1 | Shared Long-Term Memory | PARTIALLY IMPLEMENTED | [INFERENCE] Needs agent namespacing before multi-agent write access is safe. |
| 2 | Short-Term/Conversation Memory | IMPLEMENTED | Reusable. |
| 3 | Episodic/Task Memory | PARTIALLY IMPLEMENTED | Write-only trajectory log; needs read API. |
| 4 | Semantic Knowledge | IMPLEMENTED | Domain-limited to cybersecurity taxonomy; fine for V8 scope. |
| 5 | RAG | IMPLEMENTED | Reusable unchanged. |
| 6 | Context Builder | PARTIALLY IMPLEMENTED | Fragmented between `rag/context_builder.py` and `token_allocator.py`. Key V8 target. |
| 7 | Agent State | PARTIALLY IMPLEMENTED | No checkpoint/resume. |
| 8 | Task State | IMPLEMENTED (disabled) | Workflow engine states exist but system is off. |
| 9 | Agent-to-Agent Communication | MISSING | Key V8 target. |
| 10 | Agent Delegation | PARTIALLY IMPLEMENTED | Hub-and-spoke only. |
| 11 | Multi-Agent Orchestration | IMPLEMENTED | Reusable. |
| 12 | Tool Discovery | PARTIALLY IMPLEMENTED | APIs exist, unused at runtime. |
| 13 | Tool Registration | IMPLEMENTED | Reusable. |
| 14 | Tool Schemas | IMPLEMENTED | Reusable — extend, don't replace. |
| 15 | Tool Permissions | IMPLEMENTED | Reusable. |
| 16 | Agent-to-Tool Authorization | PARTIALLY IMPLEMENTED | No ExecutionGate bridge for side-effecting tools. Key V8 target. |
| 17 | Tool Execution Governance | IMPLEMENTED | **Do-not-touch.** |
| 18 | Live System-State Retrieval | PARTIALLY IMPLEMENTED | No canonical registered tool. Key V8 target. |
| 19 | Evidence/Provenance | IMPLEMENTED | Reusable. |
| 20 | Response Grounding | MISSING | Key V8 target. |
| 21 | Memory/RAG/Live-Tool Separation | NON-COMPLIANT | Key V8 target. |
| 22 | Shared Context Management | PARTIALLY IMPLEMENTED | Security context solid; conversational context is not. |
| 23 | Task Handoff | MISSING | V8-should, not V8-must (no evidence current single-turn use cases need it yet). |
| 24 | Failure/Recovery State | IMPLEMENTED | Reusable. |
| 25 | Agent Trajectory/History | IMPLEMENTED | Reusable; add read API. |
| 26 | Human Approval Boundaries | IMPLEMENTED | **Do-not-touch.** |
| 27 | Policy Propagation Across Agents | PARTIALLY IMPLEMENTED | Gate-level only; agents don't carry scoped policy during planning. |
| 28 | Tier Propagation Across Agents | IMPLEMENTED | **Do-not-touch.** |
| 29 | Security Context Propagation | PARTIALLY IMPLEMENTED | Carries turn_id/tier, not agent identity/quota. |
| 30 | Future Extensibility | PARTIALLY IMPLEMENTED | Requires manual wiring per new agent/tool today — the core V8 pain point. |

[INFERENCE] Ten of thirty capabilities are directly implicated in the uptime incident (#6, #9, #16, #18, #20, #21, #22, #27, #29, #30). This is a useful triage signal: V8 does not need to touch twenty of the thirty capability areas at all.

---

## 6. Architectural Fragmentation

Reproducing the audit's duplication findings [FACT] with severity added [INFERENCE/RECOMMENDATION]:

| Duplication | Component A | Component B | Severity | Recommendation |
|---|---|---|---|---|
| Lexical/intent parsing | `authority_pipeline.py` (`looks_conversational`, `is_explicit_shell_command`) | `intent_interpreter.py` (`_SPECIFIC_ACTION_PATTERNS`) + `policy_engine.py` (`evaluate_command`) | **HIGH** — this is the root cause of the uptime incident | Converge into one canonical request-interpretation stage (§9, §11). |
| Query classification | `intent_interpreter.py` (ACTION_REQUEST/INFORMATIONAL/UNCERTAIN) | `query_classifier.py` (research/security/exploit/memory/general) | **HIGH** — second classifier has zero awareness of the first's output | Layer, don't merge: one canonical intent model feeding a downstream capability selector (§9). |
| Command execution mechanisms | `explicit_execution_pipeline.py` | `execution_agent.py` | **MEDIUM** — both correctly terminate at ExecutionGate, so no safety risk, but duplicate approval-polling logic is maintenance burden | Unify into one execution-invocation interface both call through; do not change ExecutionGate itself. |
| Context construction | `rag/context_builder.py` | `intelligence_router.py`'s token allocation | **MEDIUM** | Fold into the unified Context Core (§9-F). |

[INFERENCE] All flagged duplications sit *above* the ExecutionGate/PolicyAggregator boundary — none of them touch the safety perimeter itself. This materially lowers the risk profile of V8: the fragmentation is a UX/reliability problem, not a security one.

---

## 7. Legacy / Superseded Components

[FACT, reproduced] with classification:

| Component | Classification | Treatment |
|---|---|---|
| `core/agent_engine.py` (V2) | LEGACY — superseded by MultiAgentController/AgentRegistry, retained for legacy unit-test compatibility | DEFERRED — leave in place; do not delete per governance rule 7 |
| `security/sandbox_manager.py::run_command(shell=True)` (V5, item F-02) | LEGACY — dead code, zero callers in active production path | DEFERRED — non-blocking cleanup, out of V8 scope |
| `core/authority_pipeline.py::route_natural_language()` Phase 1A stub | SUPERSEDED IN INTENT (still active in code) — described in-audit as "obsolete deny-only pattern" | **ACTIVE but targeted for V8 replacement** — this is the one legacy component V8 must functionally replace (not delete; redirect its call sites) |

[UNKNOWN] Exact line ranges, current callers, and whether any external test suite depends on the Phase 1A stub's specific `ACTION_DENIED` behavior — must be verified in repository before the stub's call sites are touched.

---

## 8. Critical V8 Problems

**BLOCKING** (must be solved for V8 to deliver its stated purpose):
1. Natural-language → governed-execution convergence (the uptime incident's root cause).
2. Absence of a canonical, ToolRegistry-registered Live System-State tool layer.
3. Absence of a response-grounding boundary that can refuse to answer live-state questions without verified tool evidence.

**MAJOR** (block safe multi-agent extensibility, not the immediate incident):
4. Memory/RAG contamination of operational queries (query_classifier and memory_coordinator run indiscriminately).
5. Fragmented context model (conversational context as mutable dicts vs. immutable TurnContext).
6. No agent-to-agent communication or task handoff — blocks future Coding/Browser/Research agents from cooperating.

**MEDIUM:**
7. Duplicate classification layers with no shared state (maintenance/drift risk, not correctness risk per se, though it *caused* the uptime bug).
8. Policy/tier context not demonstrably threaded through every agent call (capability #27, #29 partial).
9. Trajectory store has no read API — blocks agent "reflection" patterns.

**MINOR:**
10. Tokenizer stderr noise (`TOKENIZERS_PARALLELISM`).
11. F-02 dead `shell=True` branch cleanup.

---

## 9. V8 Architectural Vision

[RECOMMENDATION] Reframe V8 from "CyberGuardian AI-OS Core" (a name that implies new infrastructure) to:

**V8 = Convergence Layer: Canonical Request → Governed Tool → Grounded Response**

The audit's own evidence shows CyberGuardian does not need a *new* core — it needs the existing V0–V7 components connected through one canonical spine, with two genuinely new pieces (a system-tool adapter layer and a grounding boundary) and one extended piece (a shared, typed context object). Everything else in the "AI-OS Core" vocabulary from the brief (agent-to-agent messaging, task handoff, delegation contracts) is real but **not required to fix the documented incident**, so it is classified SHOULD/OPTIONAL rather than MUST (see §11–§12).

```
                         USER INPUT (any surface: CLI/Telegram/voice)
                                        │
                                        ▼
                         ┌───────────────────────────┐
                         │   CANONICAL REQUEST MODEL   │   (new, thin — replaces
                         │  (single interpretation      │   the 3-layer lexical
                         │   pass: intent + tier hint)  │   parsing duplication)
                         └──────────────┬────────────┘
                                        ▼
                         ┌───────────────────────────┐
                         │     OPERATION RESOLVER      │  (EXISTING, reused as-is —
                         │   (already canonical, V7)    │   already the correct shape)
                         └──────────────┬────────────┘
                       ┌────────────────┼────────────────┐
                       ▼                                 ▼
         OPERATIONAL / TOOL REQUEST              CONVERSATIONAL / KNOWLEDGE REQUEST
                       │                                 │
                       ▼                                 ▼
        ┌───────────────────────────┐      ┌───────────────────────────┐
        │   SYSTEM TOOL ADAPTER       │      │  RAG / Memory / Agents      │
        │   (new — wraps Group-A OS   │      │  (EXISTING — research_agent,│
        │    reads as ToolRegistry    │      │   memory_agent, security_   │
        │    tools with schemas)      │      │   agent — reused as-is)     │
        └──────────────┬────────────┘      └──────────────┬────────────┘
                       ▼                                 │
        ┌───────────────────────────┐                    │
        │  PolicyAggregator → Grant  │  (EXISTING, do-not-touch)
        │  → ExecutionGate           │
        └──────────────┬────────────┘                    │
                       ▼                                 │
              LIVE HOST RESULT + provenance                │
                       │                                 │
                       └────────────────┬────────────────┘
                                        ▼
                         ┌───────────────────────────┐
                         │   RESPONSE GROUNDING GATE   │  (new — refuses to answer
                         │  (checks: does this claim    │   live-state questions
                         │   require live evidence? is   │   without verified evidence)
                         │   evidence present?)          │
                         └──────────────┬────────────┘
                                        ▼
                                RESPONSE AGGREGATOR
                              (EXISTING, extended with
                               a grounding-check hook)
                                        ▼
                                  USER DISPLAY
```

[RECOMMENDATION] Everything below the "PolicyAggregator → Grant → ExecutionGate" line is explicitly **unchanged** from V7. V8's new surface area is limited to: (a) a canonical request/intent model that replaces three overlapping parsers with one, (b) a System Tool Adapter that gives Group-A read commands a ToolRegistry identity, and (c) a Response Grounding Gate that sits in front of the existing aggregator.

[RECOMMENDATION] Agent-to-agent communication, task handoff, and a fully unified context object are real gaps (§8, items 6/8) but are architected here as a **V8-B "should"** extension building on the same spine, not a prerequisite — see §12.

---

## 10. Canonical Data / Control Flows

All flows below are [RECOMMENDATION] — designed flows for V8, not descriptions of current behavior (current behavior is described in §5 of the source audit's architecture map).

**A. Conversational question** ("What's the CVE for Log4Shell?")
Canonical Request Model → classified KNOWLEDGE → Operation Resolver passes through → RAG/research_agent (existing) → Response Aggregator → Response Grounding Gate confirms no live-state claim is made → display. *No change from today's working path.*

**B. Live system-state question** ("What is the current uptime?")
Canonical Request Model → classified OPERATIONAL_READ (this is the new intent class that did not exist before) → Operation Resolver → System Tool Adapter resolves to registered `system.uptime` tool → PolicyAggregator (Group-A, Tier-B, SAFE — already-allowed scope) → ExecutionGrant → ExecutionGate → live result + provenance → Response Grounding Gate attaches evidence → Response Aggregator emits grounded answer.

**C. Read-only tool call** (agent requests `rag_search` or `system.disk_free`)
Agent → ToolRegistry lookup (existing schema/permission check) → if side-effecting-adjacent (host read), route through ExecutionGate for provenance even though Group-A reads are auto-allowed in SAFE mode → result returned to calling agent with a provenance tag.

**D. Side-effecting operation** (explicit shell command, e.g. `df -h` typed directly)
*Unchanged from today* — `evaluate_command()` → `process_secure_command()` → `explicit_execution_pipeline.py` → ExecutionGrant → ExecutionGate → sandboxed execution. V8 does not touch this path; it already works per the audit.

**E. Multi-agent task** (hypothetical future: "audit my home network")
Canonical Request Model → task_decomposer (existing, per `pentest_template.json`) → MultiAgentController dispatches sub-agents with a shared, typed context object (new in V8, carrying TurnContext.execution_tier by reference, not copy) → each agent's tool calls route through the same System Tool Adapter / ExecutionGate path as (B)/(D).

**F. Agent-to-agent handoff** [RECOMMENDATION — V8-should, not required by the incident]
Producer agent writes a structured result object into a shared TaskContext slot (extension of TrajectoryStore's write model, with a read API added) → consumer agent reads via TrajectoryStore query API rather than raw dict-passing.

**G. Failure/recovery**
*Unchanged* — `runtime/safe_recovery.py`, `performance_regression_detector.py`, sandbox try/finally rollback all already documented as IMPLEMENTED; V8 adds nothing here except ensuring the new System Tool Adapter also participates in the existing shadow-logging/audit path.

**H. Response generation**
Any response citing operational/system-state facts must pass the Response Grounding Gate before reaching Response Aggregator. Any response that is pure knowledge/conversation bypasses the gate (no live claim to verify) and flows as today.

---

## 11. V8 Component Model

| Component | Responsibility | Existing component reused | New code required | Security boundary |
|---|---|---|---|---|
| **Canonical Request Model** | Single interpretation pass producing `{intent_class, confidence, raw_text}`; replaces overlapping regex/keyword logic in `intent_interpreter.py`, `authority_pipeline.py`'s lexical helpers, and the front end of `query_classifier.py` | `operation_resolver.py` (downstream consumer, unchanged) | Yes — new intent taxonomy including `OPERATIONAL_READ` | None (pre-authorization stage; makes no execution decisions) |
| **System Tool Adapter** | Wraps Group-A read commands (`uptime`, `whoami`, `df`, `free`, `ip`) as `ToolRegistry` entries with schemas, permissions, and provenance tags | `tool_registry.py` (schema/permission engine, unchanged), `config/whitelist.json` (source of truth for Group-A membership, unchanged) | Yes — adapter/wrapper only; no new execution mechanism | Reads still transit ExecutionGate for provenance; no new grant type |
| **Response Grounding Gate** | Before emitting any answer with an operational/system-state claim, verifies a verified tool result with provenance is present in context; refuses/flags if absent | `response_aggregator.py` (extended with a pre-emit hook), `shadow_logger.py` (provenance source) | Yes — new gate logic + claim classifier | None (read-only check; fails closed to "insufficient evidence" message, never fails open to an ungrounded claim) |
| **Operational Intent Class in query_classifier** | Adds `operational_system_state` as a 6th classification so `agent_selector.py` can route to the System Tool Adapter instead of only research/memory agents | `query_classifier.py` (extended) | Small — one new class + routing rule | None |
| **Shared Context Core (extension, V8-should)** | Typed, immutable-by-default context object carrying turn identity, agent identity, tier, and evidence references across multi-agent calls, replacing raw dict-passing | `turn_context.py` (immutability pattern reused), `token_allocator.py` + `rag/context_builder.py` (folded in) | Moderate — new dataclass/schema + call-site migration | Must preserve `execution_tier` immutability guarantees already proven in `turn_context.py` |
| **Trajectory Read API (V8-should)** | Query interface over the existing append-only trajectory log, enabling agent reflection and grounding-evidence lookups | `trajectory_store.py` (write path unchanged) | Small — read-only query methods | Read-only; cannot mutate trajectory log |

[RECOMMENDATION] No component in this table introduces a second execution authority, a second policy engine, or a second memory store. Every new component either wraps an existing capability in a canonical interface or adds a pre/post check around the existing pipeline.

---

## 12. V8 Phases and Tasks

Dependency-ordered; each phase gated on the previous.

**V8-A — Repository Re-Verification (prerequisite, not optional)**
Objective: confirm §4's component table against the live repository (line numbers, current flag states, any drift since 2026-09-05).
Why required: [UNKNOWN] items throughout this document depend on it. No V8 code should be written against a stale mental model.
Gate: written confirmation of current component state before V8-B begins.

**V8-B — Canonical Request/Intent Model**
Objective: replace the three-way lexical duplication (§6) with one interpretation pass producing a typed intent, including the new `OPERATIONAL_READ` class.
Reused: `operation_resolver.py` unchanged as downstream consumer.
Tests: regression suite must cover every phrasing that previously failed the "current uptime" pattern, plus the full existing regex test corpus (must not regress ACTION_REQUEST/INFORMATIONAL cases that already worked).
Acceptance: "What is the current system uptime?" and equivalent paraphrases classify as `OPERATIONAL_READ`, not `INFORMATIONAL`.

**V8-C — System Tool Adapter**
Objective: register Group-A read commands in ToolRegistry with schemas/provenance.
Reused: `tool_registry.py`, `config/whitelist.json`, `execution_gate.py` (read calls still transit the gate).
Risk: must not create a bypass around ExecutionGate for "just reads" — reads still get a grant, just an auto-approved Tier-B/Group-A one, consistent with existing SAFE-mode behavior.
Acceptance: `system.uptime` tool callable by an agent, produces a live result with provenance, zero new flags enabled.

**V8-D — Routing Convergence**
Objective: wire `query_classifier.py`'s new `operational_system_state` class and `agent_selector.py`'s routing so operational intents reach the System Tool Adapter instead of research/memory agents.
Reused: `agent_selector.py`, `multi_agent_controller.py`.
Explicit non-goal: do not remove `execution_agent`'s exclusion from *automatic* dispatch for anything beyond read-only Group-A tools — side-effecting actions still require the existing supervised path.
Acceptance: uptime incident scenario, replayed, produces a real value, not a fabricated one.

**V8-E — Response Grounding Gate**
Objective: insert the grounding check between agent results and `response_aggregator.py`'s output.
Reused: `shadow_logger.py`/`trajectory_store.py` as evidence sources.
Acceptance: a request requiring live state, with no tool evidence in context, produces an explicit "cannot verify" response rather than a generated guess — tested against at least one deliberately-starved scenario.

**V8-F — Memory/Operational Separation**
Objective: prevent `memory_coordinator.py`/`memory_router.py` from being consulted for `OPERATIONAL_READ` intents.
Reused: existing memory modules, gated by the new intent class from V8-B.
Acceptance: uptime-style query, with a poisoned/misleading memory record present, still returns the live value, not the memory record.

**V8-G — Context Core (should, not blocking)**
Objective: introduce the shared typed context object; migrate call sites incrementally.
Risk: highest-touch phase (most call sites). Recommend deferring past initial V8 release unless multi-agent workloads are imminent.

**V8-H — Agent Communication / Task Handoff (should/optional)**
Objective: trajectory read API + structured handoff object for future Coding/Browser/Research agents.
Explicit non-goal for this phase: do not build this speculatively if no second agent is imminent — YAGNI applies per governance rule 16 (no overengineering).

**V8-I — Integration Validation**
Objective: full regression pass (must equal or exceed the existing 1,259-test baseline, zero new failures), replay of the uptime incident, and a walkthrough of flows A–H in §10 against the live system.
Gate: Owner sign-off before any flag changes.

---

## 13. Safety / Governance Impact

**Remains frozen (explicitly untouched by every phase above):**
- ExecutionGate as sole execution authority
- PolicyAggregator as sole policy authority
- TurnRegistry/TurnContext immutability and anti-elevation guarantees
- ExecutionGrant single-use/cryptographic binding
- Static rule-based ranker as authoritative (ML ranker stays disabled)
- Existing whitelist boundaries (`config/whitelist.json`, `config/rules.json`)
- SAFE/NORMAL/STRICT mode semantics (AD-15)
- Tier-B / Tier-C separation (AD-16, F-01)
- Group-A-only production scope; Group-B/C remain terminally denied
- Supervised execution requirement for anything beyond Group-A reads
- Fail-closed behavior, replay protection, trajectory/evidence capture
- All governed feature flags: `authority_pipeline_execution_enabled`, `autonomous_execution_enabled`, `worker_pool_enabled`, `ml_ranker_enabled`, `ml_ranker_force_enabled`, `cgroup_sandbox_v2_enabled`, `workflow_scheduler_enabled`, `allow_controlled_commands` — **no phase in §12 changes any of these**

**What changes:**
- New tool identities in ToolRegistry for Group-A reads (no new *authority*, only new *discoverability*)
- New intent classification path (pre-authorization; cannot grant or deny anything itself)
- New response-side check (can only make the system *more* conservative — it adds a refusal path, never a new permission)

[RECOMMENDATION] Because every new component in §11 sits either before authorization (request/intent) or after execution (grounding), V8 as designed cannot itself introduce a privilege-escalation surface. The one component that touches the execution-adjacent path (System Tool Adapter, V8-C) explicitly still transits ExecutionGate — it does not create a parallel execution mechanism.

---

## 14. Migration Strategy

[RECOMMENDATION]
1. V8-A verification runs against production without any code change — pure audit.
2. V8-B/C/D/E/F are additive: new intent class and new tool registrations do not remove or rename existing classes/tools, so any code path relying on old behavior keeps working during rollout.
3. The Phase 1A deny-only stub in `authority_pipeline.py` (§7) is the only place where *old* behavior is intentionally replaced. Recommend a feature-flagged cutover: introduce the new `OPERATIONAL_READ` routing behind a new flag (e.g., `operational_routing_v8_enabled`, default `false`), validate in shadow/canary mode (reusing the existing `rollout_governance.py` soak/canary machinery from V7 Stage 4.7), then flip on after acceptance gates pass — mirroring exactly how Cgroup Sandbox V2 was canary-tested and left at `false` pending a separate activation decision.
4. No production ingest, no mass data migration, no schema changes to `memory_db.py` or FAISS are required by any V8-A through V8-F phase.

---

## 15. Test / Acceptance Strategy

[RECOMMENDATION] — architectural acceptance tests, not test code:

- **Functional correctness:** uptime incident scenario and N paraphrases return live, correct values.
- **Routing correctness:** every existing `intent_interpreter.py` test case that currently passes must still pass (no regression on ACTION_REQUEST/INFORMATIONAL classification); new OPERATIONAL_READ cases must be added.
- **Live-state grounding:** deliberately starve context of tool evidence for an operational query; system must refuse/flag rather than answer.
- **Memory contamination prevention:** inject a misleading memory record (as in the incident) and confirm it is not used for an OPERATIONAL_READ answer.
- **Provenance:** every OPERATIONAL_READ answer must carry a traceable trajectory/shadow-log entry.
- **Policy propagation:** confirm `execution_tier` is present and correct at every new call site introduced (System Tool Adapter, grounding gate).
- **Tier propagation:** re-run the existing 11/11 shadow call-site tier-propagation check (per the audit's capability #28 evidence) and confirm the count doesn't drop after V8-C adds new call sites — it should only grow.
- **Agent isolation:** confirm no new agent gains implicit Group-B/C or Tier-C capability as a side effect of tool registration.
- **Task handoff:** only relevant if V8-H is implemented; otherwise N/A for initial release.
- **Failure recovery:** confirm the new components fail closed (grounding gate refuses rather than guesses; tool adapter denies rather than executes) under induced fault conditions.
- **Regression protection:** full suite must equal-or-exceed the 1,259-test / 0-failed baseline.
- **Security invariants:** re-confirm all eight frozen flags in §13 remain `false`/unchanged after full V8-A–I rollout.

---

## 16. Rollback Strategy

[RECOMMENDATION]
- Every new V8 behavior is flag-gated (`operational_routing_v8_enabled` or equivalent), so rollback is a single flag flip back to `false`, restoring the exact V7 request flow (including the Phase 1A stub's original behavior) with zero code reversion required.
- New ToolRegistry entries (System Tool Adapter) can be deregistered independently without affecting `config/whitelist.json` or any other subsystem.
- The Response Grounding Gate is additive-only (it can only add refusals, never remove existing successful responses), so disabling it simply reverts to current (ungrounded) behavior — no data loss risk.
- No schema or data-store migrations are proposed in V8-A through V8-F, so there is no database rollback concern for the initial release scope.

---

## 17. Do-Not-Touch Components

[FACT, reproduced from audit, unchanged]:
- `core/execution_gate.py`
- `core/policy_aggregator.py`
- `core/turn_registry.py` / `core/turn_context.py`
- `core/execution_grant.py`
- `security/cgroup_manager.py` / `security/agent_sandbox_v2.py` (activation is a separate decision, out of V8 scope)
- `config/rules.json` / `config/whitelist.json` (source-of-truth content; V8-C only *references* this file, never edits it)
- `core/source_ranker.py`

---

## 18. Final V8 Recommendation

[RECOMMENDATION] Adopt the **Convergence Layer** design in §9 as the single V8 architecture: one canonical request-interpretation stage, one new System Tool Adapter that gives Group-A reads a ToolRegistry identity, and one Response Grounding Gate in front of the existing aggregator — all built on top of the untouched V7 execution core. Treat multi-agent communication, task handoff, and the fully unified context object (§12, V8-G/V8-H) as a real but *separate*, lower-priority follow-on (call it V8.1 or V9) that should only be scheduled once a second operational agent (e.g., a Coding Agent) is actually being built — building that infrastructure speculatively now would violate the project's own "do not overengineer" governance rule (§16 of the brief) since nothing in the current evidence shows an immediate second-agent need.

---

## 19. Owner Decision Gate

```
V8 DESIGN STATUS:
    READY FOR OWNER REVIEW
```

Decisions the Owner must approve before any implementation begins:

1. Confirm scope: V8-A through V8-F (Convergence Layer) as the *initial* V8 release; V8-G/V8-H deferred to a future volume.
2. Approve the new intent taxonomy addition (`OPERATIONAL_READ` / `operational_system_state`) and its exact name.
3. Approve the System Tool Adapter design: Group-A reads become ToolRegistry entries but continue to transit ExecutionGate for every invocation (no new grant type, no bypass).
4. Approve the flag-gated rollout strategy (new flag, default `false`, canary via existing `rollout_governance.py`) rather than a direct cutover.
5. Approve that the Phase 1A deny-only stub in `core/authority_pipeline.py` will be superseded (call sites redirected) rather than deleted, consistent with the "do not delete" governance rule.
6. Confirm whether V8-A (repository re-verification against this document's §4 table) should be scheduled immediately, since several claims in this design are marked [UNKNOWN] pending that check.
7. Confirm that Cgroup Sandbox V2 / ML ranker / autonomous execution / workflow scheduler activation remain explicitly **out of scope** for V8 (unchanged from current `false` state).

---

*This document was produced without repository access, from the supplied Volume 0–7 documents, `ARCHITECTURE_DECISIONS.md`, and the V0–V7 current-state audit report only. Every UNKNOWN item listed above must be resolved against the live repository before V8-B implementation work begins.*
