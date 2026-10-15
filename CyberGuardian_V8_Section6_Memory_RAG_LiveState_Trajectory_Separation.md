# SECTION 6 — MEMORY–RAG–LIVE-STATE–TRAJECTORY SEPARATION

### CyberGuardian V8 Production Memory System — Formal Specification

---

## 1. Document Control

| Field | Value |
|---|---|
| **Document** | CyberGuardian V8 — Section 6: Memory–RAG–Live-State–Trajectory Separation |
| **Document type** | Formal architectural specification (behavioral / boundary contract) |
| **Version** | 0.1 — Draft for Final Audit |
| **Date** | 2026-09-19 |
| **Author role** | Claude — formal specification author |
| **Controlling source** | Section 6 Deep Research & Requirements Discovery Report (status: RESEARCH BASELINE COMPLETE — CHATGPT APPROVED), hereafter **RB** |
| **Authoring instruction** | Section 6 Formal Specification Authoring prompt, hereafter **AP** |
| **Governance sequence** | Gemini (research/discovery) → ChatGPT (independent research audit, approved) → Claude (this specification) → **ChatGPT (final specification audit — pending)** |
| **Status** | Awaiting ChatGPT final audit. This document does not claim audit approval. |
| **Implementation status** | None authorized. This is a specification only. |

### 1.1 Source Citation Key

| Tag | Meaning |
|---|---|
| **RB§n** | Section *n* of the supplied Research Baseline. RB§1(1)–RB§1(8) and RB§1(F) denote the numbered conclusions ("First" … "Eighth", "Finally") in RB§1, Executive Summary. |
| **AP§n** | Section *n* of the Authoring Prompt, where the AP restates baseline content that is not present in the supplied RB text. |
| **S1–S5 §x** | A frozen Section 1–5 specification clause. |
| **V7** | Frozen V7 governance (PolicyAggregator, ExecutionGrant, ExecutionGate, TurnContext propagation, tier controls, sandbox, approval, whitelist/policy, trajectory infrastructure, ToolRegistry). |

### 1.2 Source Integrity Notice

The supplied RB text ends partway through RB§8 (the Write / Transformation Boundary Matrix), after the *Memory → Trajectory* row. Consequently:

- **Sourced from supplied RB text:** RB§1 (Executive Summary), RB§2 (Scope), RB§3 (Constraints from Sections 1–5), RB§4 (Ownership Context), RB§5 (Domain Definitions), RB§6 (Domain Separation Model), RB§7 (Read Boundary Matrix), and the first ten rows of RB§8.
- **Sourced from AP only** (the AP restates approved baseline content; the corresponding RB text was not supplied): the remaining write/transformation rows (*RAG → Trajectory*, *Live State → Trajectory*, *Tool Output → Trajectory*, *Tool Output → Memory*, *Model Output → Memory*, *Agent Output → Memory*); the freshness and grounding state labels; the Uptime Failure Class routing chain; failure/denial semantics; the wording of REQ-S6-001 through REQ-S6-007; the fifteen acceptance-criterion titles; DEC-S6-001 and DEC-S6-002; DEF-S6-001 through DEF-S6-003.
- **Not available:** REQ-S6-008; the option texts of DEC-S6-001; baseline-originated ADR candidates; baseline wording of candidate acceptance criteria; baseline rationale for AP-only items.

Every AP-only item is tagged in the Traceability Matrix (Part 24), and every missing item is recorded in the Gap Register (Part 25). No missing material has been reconstructed by inference into a new requirement.

---

## 2. Purpose

Section 6 defines the **domain-separation contract** of the CyberGuardian V8 memory architecture: how four information domains — Memory, RAG, Live System State, and Trajectory/Evidence — remain semantically distinct during retrieval, context assembly, multi-agent exchange, and response generation.

Its purpose is to prevent the identified failure class in which one domain silently impersonates, pollutes, or collapses into another (RB§1). The canonical instance is the **Uptime Failure Class**: stale historical metrics, remembered values, or documentation text presented as authoritative current operational telemetry (RB§1, RB§6).

Section 6 is a **boundary and separation specification**. It is not an execution authority.

---

## 3. Scope

Section 6 owns (RB§4):

1. Domain typing contracts.
2. Context boundary preservation.
3. Cross-domain transformation rules.
4. Operational Read routing.
5. Cache boundaries (the conditions under which a previously observed Live-State observation may be reused — not a cache implementation).
6. Domain contamination defenses.
7. Temporal freshness semantics (AP§5, REQ-S6-004).

---

## 4. Non-Goals

Section 6 does **not**:

- Redesign storage (Section 1), taxonomy/lifecycle/promotion authority (Section 2), write governance and admission (Section 3), retrieval/ranking/grounding algorithms (Section 4), or provenance/integrity/trust/credibility/trust-transition semantics (Section 5).
- Define the inter-agent bus, namespaces, ACLs, or communication protocol (Section 7).
- Define encryption, sync, deletion/forgetting, conflict/locking, performance, privacy, migration, audit sinks, or test harnesses (Sections 8–17).
- Create a second memory system, RAG system, grounding engine, provenance/trust system, policy engine, execution authority, scheduler, authorization mechanism, cache subsystem, or agent communication bus.
- Authorize, approve, or admit any action, or weaken any V7 control.
- Mandate a serialization format, type system, database schema, cache library, vector store, message bus, cryptographic mechanism, or API framework.
- Mandate storage of raw private chain-of-thought.
- Establish a universal TTL.
- Claim absolute elimination of hallucination. Where this specification describes a protective effect, it is bounded to the identified substitution path (e.g., "prevents the identified substitution path").

RB§1(F) records that separation is achieved without additional graph databases, secondary vector stores, or microservice context brokers. That statement is preserved as a baseline constraint on architecture choices, not as an implementation mandate.

---

## 5. Architectural Context

### 5.1 Frozen Dependencies

| Authority | What Section 6 relies on | What Section 6 must not do |
|---|---|---|
| **Section 1** (§1.20 domain boundaries; §1.21 grounding states) | Four-domain boundary; GROUNDED / NOT_FOUND / UNAVAILABLE | Introduce persistence layers or secondary stores for domain tracking |
| **Section 2** (§2.11 domain table; §2.4 trust/authority) | Memory taxonomy, lifecycle, promotion authority adopted verbatim | Redefine taxonomy, lifecycle, or promotion authority |
| **Section 3** (§3.6 hard block; §3.13 write-side separation) | Validation, sanitization, admission governance for every cross-domain entry into Memory | Create a memory admission engine or bypass path |
| **Section 4** (§4.11 Memory vs Live State; §4.12; §4.13; §4.14 grounding; §4.16 response grounding boundary; §4.19 failure semantics) | Operational Read recognition; grounding states; response grounding gate | Alter retrieval scoring or create a second grounding engine |
| **Section 5** (§5.3 lineage; §5.4 provenance continuity; §5.13 trust vs grounding; §5.15 trust vs confidence) | Provenance, integrity, trust, credibility, trust transitions | Create a second trust score, authority algorithm, credibility ranking, signer system, or trust-transition mechanism |
| **V7** | PolicyAggregator, ExecutionGrant, ExecutionGate, TurnContext, tiers, sandbox, approval, whitelist/policy, trajectory infrastructure, ToolRegistry | Replace, duplicate, weaken, or bypass any of these |

### 5.2 Baseline Design Principle BP-S6-01 — Structural Enforcement

RB§1(1) concludes that semantic domain separation cannot rely on runtime model discretion, prompting conventions, or post-generation text filtering, and that enforcement must occur structurally at ingestion, retrieval, routing, and context-construction interfaces. This principle governs the interpretation of REQ-S6-001 and REQ-S6-002. It carries no independent requirement.

### 5.3 Classification of Normative Statements

To keep the seven approved MUST requirements distinguishable from restated baseline structure, this specification classifies normative statements as follows:

| Class | Meaning | Count |
|---|---|---|
| **REQ-S6-nnn** | Approved core MUST requirements (AP§5) | 7 (plus REQ-S6-008 — unresolved, see GAP-02) |
| **INV-S6-nn** | Baseline structural invariants (RB§6 three invariants; AP§7; AP§15 non-collapse invariant) | 4 |
| **BR-R-nn / BR-W-nn** | Boundary rules restated verbatim in meaning from the RB§7 / RB§8 matrices | See Parts 9 and 10 |
| **BC-nn** | Boundary constraints restating frozen V7 governance and the AP§4 / AP§14 prohibitions | 6 |
| **SC-nn** | Constraints on the specification itself (implementation independence, no raw CoT, no universal TTL) | 3 |

INV, BR, BC, and SC statements restate baseline or frozen-governance content and introduce no behavior beyond it. Whether INV-S6-02 and INV-S6-03 should additionally carry REQ identifiers is a classification question deferred to the final audit; this document does not decide it.

---

## 6. Terminology and Domain Definitions

### 6.1 Domain Definitions

**MEMORY (`DOMAIN_MEMORY`).** Internal, reflective, stateful representations accumulated through historical interactions and governed by the Section 2 lifecycle: working, episodic, semantic, and profile memory. Memory provides continuity and personalization. It is the agent's model of reality, not ground truth. Memory is **not** an authoritative live telemetry source (RB§5.1).

**RAG (`DOMAIN_RAG`).** A reference and knowledge retrieval domain with its own corpus lifecycle, ingestion, versioning, and provenance. RAG does **not** automatically confer authority; its authority and trust depend on provenance and applicable Section 5 semantics. RAG must not silently become Memory; Memory must not silently contaminate RAG; RAG must not be represented as current system state merely because related descriptions exist in documents (RB§5.2). This specification does not require universal RAG immutability or prohibit legitimate out-of-band corpus updates.

**LIVE SYSTEM STATE (`DOMAIN_LIVE_STATE`).** An operational observation of the external system environment. Its **representation** may be textual, numeric, binary, or structured; its **defining property is semantic origin** in an authorized deterministic operational observation pathway (RB§5.3). Live State is defined by operational origin, not by representation type.

- New observations require authorized deterministic operational reads.
- Previously observed Live-State data MAY be reused only where an already-established freshness contract explicitly permits that observation to represent the requested current state.
- Live State MUST NOT be derived from model inference, semantic retrieval, Memory recall, or ordinary historical Trajectory.
- Live-State observations are non-durable unless captured as evidence within an execution trajectory (RB§5.3).

**TRAJECTORY / EVIDENCE (`DOMAIN_TRAJECTORY`).** The append-only chronological execution history: execution steps, tool invocations, argument bindings, raw environmental observations, process outcomes, audit artifacts, and intermediate task/process metadata (RB§5.4). Trajectory is not synonymous with "unverified"; it contains artifacts of varying verification status:

- A raw tool result (output plus exit status) is an execution observation with a recorded process outcome. Its factual content may require source-specific validation before being treated as independently verified evidence.
- A recorded inference or decision artifact remains inference unless independently verified.
- A peer-agent message is an external claim carrying its own origin provenance, which may or may not be independently verified.

Trajectory artifacts are isolated observations under specific historical conditions, not general semantic knowledge. This specification does not require storage of raw private chain-of-thought.

### 6.2 Domain Characteristics (from RB§6)

| Dimension | Memory | RAG | Live System State | Trajectory / Evidence |
|---|---|---|---|---|
| Epistemic role | Subjective, reflective internal model of past interactions | Reference/knowledge domain; authority depends on provenance and Section 5 | Operational observation of the external environment | Chronological execution and audit trace |
| Mutability | Governed mutation (Section 3) | Managed corpus lifecycle | Volatile | Append-only |
| Durability | Variable (session to permanent) | Corpus-dependent / versioned | Zero (transient) unless captured as evidence | Scoped to task execution and compliance retention |
| Temporal half-life | Long (decay owned by Section 10) | Long (version-controlled) | Near-zero | Medium (bound to task lifecycle) |
| Access channel | Section 4 associative retrieval | Dense/lexical document search | Direct, deterministic operational tool execution | Sequential append log / trace lookup |
| Failure if conflated | Cognitive drift, preference leakage | Reference documentation treated as active operational state | Uptime Failure Class | Stale-plan execution; acting on expired traces |

### 6.3 Defined Terms

| Term | Definition |
|---|---|
| **Operational Read** | A request whose answer requires current operational system telemetry. Corresponds to the `OPERATIONAL_READ` classification established in Section 4 §4.11. Recognition of the class is an existing/Section 4 mechanism (Section 4 §4.26); Section 6 does not define it. |
| **Authorized deterministic Live-State source** | An operational observation pathway that is authorized under the existing V7 execution architecture and returns observations deterministically (RB§5.3), e.g., an authorized tool executed through ExecutionGate/ToolRegistry. Examples in RB (`/proc` interfaces, kernel APIs, authenticated telemetry probes) are illustrative, not mandated. |
| **Freshness contract** | An **already-established** rule that explicitly permits a specific previously observed Live-State observation to represent a specific requested current state (RB§1(3)). Section 6 does not create, register, or define the content of freshness contracts. See OI-S6-02. |
| **Observation timestamp** | The time at which the underlying observation was made. The baseline refers to this in lineage contexts as `observed_at`; the name is logical, not a schema mandate. |
| **Domain transformation** | A change in which domain an artifact's content belongs to, or a promotion of content into a different domain. |
| **Reference / consumption logging** | Recording in the Trajectory ledger that Memory or RAG content was consulted during reasoning. This is an audit/reference event, **not** a domain transformation (RB§1(6), RB§8). |
| **Evidence capture** | Recording an execution result (tool output or Live-State observation) into the Trajectory ledger as direct execution evidence (RB§1(6)). |
| **Governed indirect promotion** | Entry into Memory of content that originated in another domain, only through the existing Section 3 validation, sanitization, and admission governance. |
| **Ungoverned caller** | A component or path that alters context artifacts without traversing the governance defined by the owning section. |

---

## 7. Domain Separation Invariants

**INV-S6-01 — Context Domain Boundary Preservation.** Context supplied to reasoning, retrieval filtering, or context assembly preserves domain identity and essential boundary metadata (Part 8). Realized by REQ-S6-001. *(RB§6 First; AP§7)*

**INV-S6-02 — Prohibition of Untyped Context Merging.** Different domains MUST NOT be flattened into undifferentiated, untagged context in a manner that permits semantic impersonation. Context is structured into distinct boundary blocks carrying authoritative metadata that cannot be silently altered or overridden. *(RB§6 Second; AP§7)*

**INV-S6-03 — Zero Implicit Authority Promotion.** Passing through an LLM reasoning step MUST NOT automatically promote an artifact into a higher-authority domain. A live metric captured during tool execution remains Trajectory evidence until validated and admitted to durable Memory under Section 3. RAG content cannot acquire durable Memory authority without an explicitly authorized Section 3 mechanism. *(RB§6 Third; AP§7)*

**INV-S6-04 — Non-Collapse of Contradictory Domains (interim; DEC-S6-001 pending).** Contradictory information from different domains MUST NOT be silently collapsed, and domain attribution MUST remain preserved. The final arbitration behavior is governed by the unresolved Owner Decision DEC-S6-001 (Part 22) and is **not** defined here. *(AP§15)*

Domain identity MUST NOT silently change during context handling (AP§7).

---

## 8. Context Boundary Contract

### 8.1 Behavioral Contract

The following are preserved for each context artifact admitted to reasoning, retrieval filtering, or context assembly, **as applicable**:

| Boundary element | Owner of semantics |
|---|---|
| Domain identity (`DOMAIN_MEMORY`, `DOMAIN_RAG`, `DOMAIN_LIVE_STATE`, `DOMAIN_TRAJECTORY`) | Section 6 |
| Provenance reference | Section 5 |
| Observation timestamp | Section 6 (preservation); Section 5 (provenance semantics) |
| Freshness state | Section 6 |

This metadata MUST NOT be silently stripped, altered, replaced, or overridden by an ungoverned caller (REQ-S6-001).

### 8.2 What the Contract Does Not Mandate

The contract is behavioral and architectural. It does not mandate JSON, XML, Protocol Buffers, a specific programming-language type system, a specific database schema, or a specific in-memory object model (RB§6; AP§5).

### 8.3 Interaction with Reasoning

Boundary metadata survives context construction and reasoning. Domain identity is a property of the artifact, not of the model's treatment of it: a reasoning step consuming an artifact does not change that artifact's domain (INV-S6-03).

### 8.4 Interaction with Section 4 and Section 5

- Section 4 owns retrieval, packing, and grounding. Section 6 supplies domain-filtering policy so cross-domain collisions do not occur during packing (RB§3); it does not alter scoring.
- Section 5 owns provenance and trust content. Section 6 requires only that the metadata Section 5 needs is not lost at domain boundaries.

---

## 9. Read Boundary Contract

### 9.1 Read Boundary Matrix (RB§7)

Rows are consumers; columns are sources. **Allowed** = permitted pathway. **Governed** = permitted only through the authoritative pipeline for that source. **Prohibited** = not a legal read pathway.

| Consumer \ Source | User Input | Model Output | Agent Output | Tool Output | Memory (S1–S5) | RAG (Docs) | Live System State | Trajectory / Evidence |
|---|---|---|---|---|---|---|---|---|
| **Response Generation** | Allowed | Governed | Governed | Governed | Allowed (S4) | Allowed | Governed (via Tool) | Governed |
| **Memory Formation (S3)** | Governed | Prohibited | Governed | Governed | Governed | Prohibited (Direct) | Prohibited (Direct) | Governed |
| **Memory Retrieval (S4)** | Allowed | Prohibited | Prohibited | Prohibited | Allowed (Same-Domain) | Prohibited | Prohibited | Prohibited |
| **RAG Retrieval** | Allowed | Prohibited | Prohibited | Prohibited | Prohibited | Allowed (Same-Domain) | Prohibited | Prohibited |
| **Live-State Operations** | Allowed | Prohibited | Governed | Governed | Prohibited | Prohibited | Allowed (Via Tool) | Governed |
| **Context Construction** | Allowed | Governed | Governed | Governed | Allowed (S4) | Allowed | Governed | Governed |
| **Agent Reasoning Loop** | Allowed | Governed | Allowed | Governed | Allowed (S4) | Allowed | Governed (via Tool) | Allowed |
| **Grounding Verification (S4)** | Allowed | Prohibited | Prohibited | Allowed | Allowed (S4) | Allowed | Allowed (via Evidence) | Allowed |

### 9.2 Boundary Rules Derived from the Matrix

| ID | Rule | Source |
|---|---|---|
| **BR-R-01** | Memory Retrieval → Memory is Allowed as a same-domain read. | RB§7; AP§8 |
| **BR-R-02** | RAG Retrieval → RAG is Allowed as a same-domain read. | RB§7; AP§8 |
| **BR-R-03** | Response Generation may consume Memory, RAG, Live State, and Trajectory only according to each domain's authoritative pipeline (Allowed / Governed as shown). | RB§7; AP§8 |
| **BR-R-04** | Memory Formation reading RAG directly is Prohibited. | RB§7; S3 §3.6 |
| **BR-R-05** | Memory Formation reading Live State directly is Prohibited. | RB§7; AP§8 |
| **BR-R-06** | Memory Formation reading raw Model Output is Prohibited, to prevent closed-loop hallucination spirals. | RB§7 |
| **BR-R-07** | Memory and RAG retrieval pipelines reading Live State is Prohibited as a substitute retrieval path. | RB§7; AP§8 |
| **BR-R-08** | Operational Reads for current state use an authorized Live-State source or a cache observation permitted by an established freshness contract. | AP§8; REQ-S6-002 |
| **BR-R-09** | Trajectory history does not substitute for current Live State. | AP§8; RB§7 |
| **BR-R-10** | Context Construction reading historical Memory, RAG, or ordinary Trajectory history to fulfill an Operational Read is Prohibited. | RB§7 |
| **BR-R-11** | Context Construction preserves domain boundaries (INV-S6-01, INV-S6-02). | AP§8; RB§6 |

### 9.3 Interpretation Notes

- The matrix distinguishes **same-domain retrieval** (Memory→Memory, RAG→RAG) from **governed cross-domain consumption** (Response Generation, Context Construction, Agent Reasoning Loop reading via Section 4 and other governed pipelines) and from **prohibited cross-domain substitution**.
- "Live State" as a source in this matrix means an observation obtained through the Live-State pathway (Part 11). It never means a value produced by retrieval, recall, or inference.
- The matrix contains no self-read prohibition on Memory Retrieval → Memory; the same-domain read is Allowed (BR-R-01).

---

## 10. Write / Transformation Boundary Contract

### 10.1 Relationship Classes

| Class | Meaning |
|---|---|
| **Prohibited** | The transition MUST NOT occur through any automatic, runtime, or direct pathway. |
| **Allowed with Governance** | The transition may occur only through the named governing authority. |
| **Deferred** | The transition is not defined by Section 6; see Part 21. |
| **Reference / Consumption Logging** | An audit/reference record; not a semantic domain transformation. |
| **Evidence Capture** | Execution results recorded into Trajectory as direct execution evidence. |

### 10.2 Write / Transformation Matrix

| ID | Source → Destination | Classification | Governing authority | Rule | Source |
|---|---|---|---|---|---|
| **BR-W-01** | Memory → RAG | Prohibited (automatic / runtime) | Architecture invariant | Subjective, dynamic Memory cannot silently contaminate RAG reference corpora. Formal publication to reference corpora is out-of-band and outside Section 6. | RB§8; S3 §3.13 |
| **BR-W-02** | RAG → Memory | **Prohibited (direct)** | Section 3 baseline invariant | Direct promotion is prohibited. Section 6 does not assume or create a governed RAG→Memory pathway. Future derivation requires an explicitly authorized Section 3-supported mechanism / ADR. | RB§8; REQ-S6-005 |
| **BR-W-03** | Memory → Live State | Prohibited | Architecture invariant | Memory cannot mutate operational state. State mutation requires deterministic tool dispatch through the frozen V7 ExecutionGate. | RB§8 |
| **BR-W-04** | Live State → Memory | Allowed with Governance (indirect) | Section 3 write gate | Not written directly. Captured as tool-execution evidence in Trajectory and admitted only through Section 3. | RB§8; AP§9 |
| **BR-W-05** | RAG → Live State | Prohibited | Architecture invariant | Reference documents have no operational authority over host systems, and cannot be presented as observed Live State. | RB§8 |
| **BR-W-06** | Live State → RAG | Prohibited | Architecture invariant | Volatile operational metrics are not indexed into RAG (index churn, semantic noise). | RB§8 |
| **BR-W-07** | Trajectory → Memory | Allowed with Governance | Section 3 write gate | Execution traces do not automatically become durable knowledge; promotion requires Section 3 validation, sanitization, and admission. | RB§8; AP§9 |
| **BR-W-08** | Trajectory → RAG | **Deferred** | Future architecture (Sections 18/19) | Not defined by Section 6 (DEF-S6-001). | RB§8; AP§16 |
| **BR-W-09** | Trajectory → Live State | Prohibited | Architecture invariant | Historical execution logs cannot alter or stand in for current state; state changes require fresh, authorized operational actions. | RB§8; AP§9 |
| **BR-W-10** | Memory → Trajectory | Reference / Consumption Logging | Section 15 audit logger / runtime tracer | Recording that Memory was consulted is a context-use event. **Not** a domain transformation of Memory into Trajectory evidence. | RB§8 |
| **BR-W-11** | RAG → Trajectory | Reference / Consumption Logging | Section 15 audit logger / runtime tracer | Same as BR-W-10 for RAG. **Not** a semantic domain transformation. | AP§9 *(RB text not supplied)* |
| **BR-W-12** | Live State → Trajectory | Evidence Capture | Existing trajectory infrastructure | Live observation is recorded as direct execution evidence. | AP§9 *(RB text not supplied)*; RB§1(6) |
| **BR-W-13** | Tool Output → Trajectory | Evidence Capture | Existing trajectory infrastructure | Tool results are recorded as execution evidence. | AP§9 *(RB text not supplied)*; RB§1(6) |
| **BR-W-14** | Tool Output → Memory | Governed indirect promotion | Section 3 write gate | Not direct; enters Memory only via Trajectory evidence and Section 3 governance. | AP§9 *(RB text not supplied)* |
| **BR-W-15** | Model Output → Memory | Governed | Section 3 write gate | Raw completion does not automatically become durable Memory. | AP§9 *(RB text not supplied)*; RB§7 |
| **BR-W-16** | Agent Output → Memory | Governed | Section 3 write gate | Agent-originated content enters Memory only through Section 3 governance. | AP§9 *(RB text not supplied)* |

### 10.3 Consumption Logging Is Not Transformation

Recording consumption of Memory or RAG (BR-W-10, BR-W-11) creates an audit/reference event. It does not convert the consumed content into Trajectory-domain evidence, does not change the consumed content's domain, and does not give the consumed content any new authority. Evidence capture (BR-W-12, BR-W-13) is a different event class: it records what a tool or probe actually returned.

---

## 11. Operational Read Contract

### 11.1 Governing Requirements

REQ-S6-002 (dispatch isolation and governed cache resolution) and REQ-S6-003 (failure and authorization fallback prohibition) govern this Part. Section 4 §4.11 already establishes that an OPERATIONAL_READ is routed exclusively through the governed live-system-state path (ExecutionGate / ToolRegistry / execution-authority architecture); Section 6 is consistent with, and does not restate as a new mechanism, that routing.

### 11.2 Resolution Path

```
Operational intent
   │  (recognized as Operational Read — mechanism owned by Section 4 §4.11 / §4.26)
   ▼
Authorized deterministic Live-State source
   │
   ├─ Does an ALREADY-ESTABLISHED freshness contract explicitly permit a
   │  previously observed Live-State observation to represent the requested
   │  current state?
   │       YES → the cached observation MAY satisfy the request
   │       NO  → obtain a fresh observation through an authorized execution tool
   ▼
Execution / evidence path (V7 ExecutionGate / ToolRegistry; evidence captured in Trajectory)
   ▼
Domain-preserving response grounding (Section 4 grounding gate; Part 13)
```

### 11.3 Prohibited Substitutions

An Operational Read for current state MUST NOT be satisfied from:

- Memory
- RAG
- ordinary historical Trajectory
- model inference / parametric completion
- conversational context

Trajectory may preserve evidence and provenance of an earlier observation. It does not become an independent substitute source for current operational state (REQ-S6-002; BR-R-09).

### 11.4 Cache Boundary

- An **unexpired** cache entry is **not** automatically current.
- A cached observation can represent CURRENT state only where an already-established freshness contract explicitly permits that reuse for the requested state.
- Section 6 defines the *boundary* (when reuse is permitted at all). It does not define a cache subsystem, cache library, eviction policy, or TTL.
- Whether a maximum permissible TTL applies to cached telemetry is DEC-S6-002 and is unresolved (Part 22).

### 11.5 Canonical Example — Uptime Failure Class

For "What is the current system uptime?":

1. The query is an Operational Read.
2. It resolves through an authorized deterministic Live-State source (a fresh authorized observation, or a cached observation only under an established freshness contract).
3. Memory (a remembered uptime), RAG (documentation describing uptime), ordinary historical Trajectory (a prior uptime output), and parametric inference are not consulted as substitutes.
4. If the source fails, times out, or is unreachable → UNAVAILABLE. If access is denied by policy → established authorization-denial semantics. Neither yields a substituted value (Part 16).

This architecture **prevents the identified substitution path** for this failure class. It does not claim elimination of hallucination in general.

### 11.6 Preserved Distinctions

Operational Read handling preserves four separate distinctions:

| Distinction | Meaning |
|---|---|
| Source availability | Can the source be reached? |
| Authorization | Is access permitted by policy? |
| Temporal freshness | Is the observation permitted to represent the requested current state? |
| Epistemic authority | Governed by Section 5, not by Section 6 |

---

## 12. Freshness Contract

### 12.1 Freshness States

Freshness is a temporal-semantic property owned by Section 6. The baseline enumerates five states (AP§11):

| State | Semantics as bounded by the baseline | Definition status |
|---|---|---|
| **CURRENT** | The observation may represent the requested current state: it is a fresh authorized live observation for that state, or a cached observation that an already-established freshness contract explicitly permits to represent it. | Grounded in RB§1(2), RB§1(3) |
| **RECENT** | Not established by the baseline as permitted to represent current state. An observation labeled RECENT MUST NOT be presented as CURRENT unless a freshness contract permits it to be (in which case it is CURRENT). | **Wording provisional — OI-S6-04 / GAP-07** |
| **HISTORICAL** | A previously observed or recorded observation that does not represent current state and MUST NOT masquerade as current state. | Grounded in RB§1(3) |
| **STALE** | An observation that is expired or otherwise not permitted by any applicable freshness contract to represent the requested current state; it does not satisfy a current-state request. | Grounded in RB§1(3) |
| **UNKNOWN** | Freshness cannot be established for the observation. Absent an established freshness contract permitting reuse, it is not CURRENT. | **Wording provisional — OI-S6-04 / GAP-07** |

No thresholds, durations, or numeric bounds are defined for any state.

### 12.2 Grounding States (Separate Axis)

Grounding states are **GROUNDED**, **NOT_FOUND**, **UNAVAILABLE**, as established in Section 1 §1.21 and specified for memory-sourced answers in Section 4 §4.14. Section 6 introduces no additional grounding state.

Freshness and grounding are **separate axes**. They MUST NOT be collapsed into one state machine. A GROUNDED answer may carry any freshness state; a freshness state does not by itself determine a grounding state.

### 12.3 Freshness Rules

1. An unexpired cache is not automatically CURRENT (REQ-S6-002).
2. A cached observation is CURRENT only under an established freshness contract explicitly permitting that reuse (REQ-S6-002).
3. Expired or stale observations do not satisfy a current-state operational request; historical or last-known data never masquerades as current state (RB§1(3)).
4. No universal TTL is defined (SC-03). DEC-S6-002 is unresolved; the specification does not choose between zero-TTL and task-scoped caching.

### 12.4 Freshness and Authority Are Orthogonal

Temporal freshness is semantically separate from provenance, trust, authority, and source credibility (REQ-S6-004). Freshness cannot be inferred solely from authority, and authority cannot be inferred solely from freshness (RB§1(4)). A fresh observation from a source of low trust remains low-trust; a highly trusted source's old observation remains not-current. Section 6 defines neither trust nor authority; Section 5 does.

---

## 13. Grounding / Evidence Boundary

### 13.1 Ownership

Section 4 owns retrieval, evidence packages, and the Response Grounding Gate (Section 4 §4.10, §4.14, §4.16). Section 6 does not create a second grounding engine. Section 6 requires that the grounding process receive domain identity, observation timestamp, freshness state, and provenance reference intact (REQ-S6-001), so that grounded responses attribute claims to the correct domain.

### 13.2 Evidence Semantics

| Principle | Statement | Source |
|---|---|---|
| **Exit status is not factual verification** | A process exit status is not automatically interpreted as factual verification of all content returned by that process. | RB§5.4; AP§6 |
| **Inference remains inference** | A recorded inference or decision artifact is inference unless independently verified. | RB§5.4 |
| **Trajectory verification varies** | Trajectory artifacts have varying verification status; the domain is not synonymous with "unverified." | RB§5.4 |
| **Peer messages are claims** | A peer-agent message is an external claim with origin provenance; it may or may not be independently verified. | RB§5.4 |
| **NOT_FOUND is not non-existence** | NOT_FOUND reports that the searched space returned nothing applicable; it is not proof of real-world non-existence (Section 4 §4.15). | AP§17 item 5; S4 §4.15 |
| **No raw chain-of-thought requirement** | Section 6 does not require storage of raw private chain-of-thought (SC-01). | AP§6 |
| **Domain attribution under conflict** | Contradictory domains are not silently collapsed; attribution is preserved (INV-S6-04). Arbitration is DEC-S6-001. | AP§15 |

### 13.3 Action Authority Boundary

Section 6 MAY define freshness and evidence semantics that downstream governance may consume. Section 6 does not determine whether any action is admissible. See BC-01 through BC-04 (Part 18).

---

## 14. Provenance and Lineage Contract

### 14.1 Ownership Split

| Concern | Owner |
|---|---|
| Provenance, integrity, trust, credibility, trust transitions | **Section 5** |
| Preserving lineage information across domain boundaries | **Section 6** (REQ-S6-006) |

Section 6 does not introduce a second provenance engine and does not define trust inheritance formulas or scoring algorithms. It does not define minimum/maximum trust rules or alternative credibility rankings.

### 14.2 Lineage Fields at Domain Crossings

When information crosses a domain boundary, the target record preserves the required lineage information (REQ-S6-006):

| Lineage element | Notes |
|---|---|
| Source entity identifier | Back-pointer to the originating entity |
| Original observation timestamp (`observed_at`) | The time of the original observation, not the time of the crossing |
| Executing transformation activity | The activity that performed the crossing |

### 14.3 Illustrative Crossing (RB§1(5))

When live tool-execution evidence is promoted into durable episodic Memory, the resulting record preserves back-pointers to the source entity identifier, the executing transformation activity, and the physical observation timestamp. The promotion itself traverses Section 3 governance (REQ-S6-005; BR-W-04, BR-W-07). Section 5 §5.3 defines lineage semantics; Section 6 requires only that this information is not lost.

---

## 15. Peer-Agent Claim Boundary

### 15.1 Invariant

Peer-agent assertion ≠ verified Live State. Peer-agent assertion ≠ automatic durable Memory. (REQ-S6-007)

### 15.2 Treatment

| Aspect | Contract |
|---|---|
| Origin | Originating agent identity and domain provenance are retained. |
| Live State | A peer assertion does not become verified Live System State merely because another agent asserted it. |
| Memory | A peer assertion does not automatically become durable Memory; Section 3 governs admission. |
| Verified operational evidence | Requires independent operational verification, **or** recognized Section 5 evidence verification. |

### 15.3 Ownership Boundary

Section 7 owns the inter-agent bus, namespaces, ACLs, and communication protocol. Section 6 defines no communication mechanism and no delegation topology.

---

## 16. Failure and Denial Semantics

### 16.1 Semantics Table

| Condition | Required semantic | Must not be |
|---|---|---|
| Source fails, times out, or is physically unreachable | The established **UNAVAILABLE** semantic is emitted | A substituted value (Memory, RAG, Trajectory history, model estimate, parametric completion) |
| Access denied by policy or authorization | The established **authorization-denial** semantics are preserved | Represented as physical source unavailability; substituted by any fallback value |
| Cached observation, unexpired, no permitting freshness contract | Does not satisfy the request; a fresh authorized observation is obtained | Treated as CURRENT merely because unexpired |
| Cached observation, expired or stale | Does not satisfy a current-state request | Presented as current |
| Valid current observation (fresh authorized observation, or cache permitted by an established contract) | Response is grounded with domain (`DOMAIN_LIVE_STATE`) and freshness attribution preserved | Re-labeled into another domain |
| Fresh read cannot be obtained after a stale/unpermitted cache | Outcome follows the cause: UNAVAILABLE (reachability) or authorization-denial (policy) | A fallback to the stale observation as though current |

### 16.2 Distinctions That Must Remain Separate

- source availability
- authorization denial
- temporal freshness
- epistemic authority

Denial and unavailability are distinct outcomes with distinct causes; neither is a form of NOT_FOUND, and NOT_FOUND does not prove non-existence.

### 16.3 Scope Note

The concrete representation of UNAVAILABLE and of authorization denial is defined by the established Sections 1/4 grounding states and V7 execution governance respectively; Section 6 does not redefine them. The relationship between namespace-denial non-disclosure (Section 4 §4.4/§4.14) and operational authorization-denial preservation is recorded as OI-S6-01.

---

## 17. Security and Contamination Boundaries

| Contamination vector | Boundary | Source |
|---|---|---|
| Closed-loop hallucination (model output re-entering Memory) | Memory Formation reading raw Model Output is Prohibited; Model Output → Memory is Governed | BR-R-06; BR-W-15 |
| Reference text posing as operational truth | RAG → Live State Prohibited; RAG cannot be represented as current state | BR-W-05; RB§5.2 |
| RAG silently becoming Memory | Direct RAG → Memory Prohibited | REQ-S6-005; BR-W-02 |
| Memory silently contaminating RAG | Memory → RAG (automatic/runtime) Prohibited | BR-W-01 |
| Volatile telemetry polluting reference corpora | Live State → RAG Prohibited | BR-W-06 |
| Stale-plan execution from expired traces | Trajectory → Live State Prohibited; ordinary Trajectory history is not a substitute for current state | BR-W-09; BR-R-09 |
| Uptime Failure Class (stale/remembered/documented value served as live) | Operational Read isolation and governed cache resolution | REQ-S6-002; REQ-S6-003 |
| Semantic impersonation through untyped context merging | Domain identity and boundary metadata preserved | REQ-S6-001; INV-S6-02 |
| Implicit promotion through a reasoning step | Reasoning does not promote artifacts across domains | INV-S6-03 |
| Peer claim impersonating verified state | Origin identity retained; verification required | REQ-S6-007 |
| Process success mistaken for content verification | Exit status is not factual verification | RB§5.4 |
| Cache masquerading as current | Unexpired ≠ current; established freshness contract required | REQ-S6-002 |

**V7 safety boundary.** No control in Part 17 or elsewhere in this specification creates, grants, or substitutes for an ExecutionGrant, modifies PolicyAggregator, bypasses ExecutionGate, or alters tier propagation (BC-01 through BC-06).

---

## 18. Requirements

### 18.1 Core Requirements (Approved MUST Set)

#### REQ-S6-001 — Preservation of Context Domain Identity and Boundary Metadata

**Normative statement.** Context supplied to reasoning, retrieval filtering, or context assembly MUST preserve domain identity and essential boundary metadata, including as applicable: `DOMAIN_MEMORY`, `DOMAIN_RAG`, `DOMAIN_LIVE_STATE`, `DOMAIN_TRAJECTORY`, provenance reference, observation timestamp, and freshness state. Metadata MUST NOT be silently stripped, altered, replaced, or overridden by an ungoverned caller.

| Attribute | Value |
|---|---|
| Rationale | Without preserved boundary metadata, models and grounding systems cannot distinguish reference text from operational truth (RB§6, second invariant). |
| Failure mode prevented | Semantic domain masquerading through context flattening. |
| Authoritative owner | Section 6 (domain identity; freshness state; preservation). Section 5 (provenance reference semantics). |
| Dependencies | Section 4 §4.10 evidence package; Section 5 provenance primitives. |
| Baseline source | RB§1(1); RB§6 (First invariant); AP§5. |
| Acceptance criteria | AC-07 |
| Implementation independence | Behavioral contract only. No JSON, XML, Protocol Buffers, type system, schema, or in-memory object model is mandated. |

#### REQ-S6-002 — Operational Read Dispatch Isolation and Governed Cache Resolution

**Normative statement.** Queries requiring current operational system telemetry MUST resolve through an authorized deterministic Live-State source. A previously observed Live-State cache MAY satisfy the request ONLY when an already-established freshness contract explicitly permits that observation to represent the requested current state. An unexpired cache MUST NOT automatically be treated as current merely because it has not expired. If no applicable freshness contract permits reuse, the system MUST obtain the required live observation through an authorized execution tool. Operational Reads MUST NOT fall back to Memory, RAG, ordinary historical Trajectory, model inference, or conversational context. Trajectory may preserve evidence/provenance but MUST NOT become an independent substitute source for current operational state. The distinctions among source availability, authorization denial, temporal freshness, and epistemic authority MUST be preserved.

| Attribute | Value |
|---|---|
| Rationale | Current operational state has a near-zero temporal half-life and can only be observed, not recalled or inferred (RB§5.3). |
| Failure mode prevented | Uptime Failure Class: stale or remembered values served as live telemetry. |
| Authoritative owner | Section 6 (routing boundary; cache boundary; freshness semantics). V7 execution architecture (execution path). |
| Dependencies | Section 4 §4.11 / §4.26 (Operational Read recognition); V7 ExecutionGate / ToolRegistry; established freshness contracts (owner unresolved — OI-S6-02). |
| Baseline source | RB§1(2); RB§1(3); RB§5.3; RB§7; AP§5, §10, §11. |
| Acceptance criteria | AC-01, AC-04, AC-08 |
| Implementation independence | No cache library, eviction scheme, TTL, or probe mechanism is mandated. |

#### REQ-S6-003 — Operational Failure and Authorization Fallback Prohibition

**Normative statement.** If an operational read source fails, times out, or is physically unreachable, the established UNAVAILABLE semantic MUST be emitted. If access is denied by policy or authorization, established authorization-denial semantics MUST be preserved. Policy denial MUST NOT be represented as physical source unavailability. Under no circumstances may the system substitute historical Memory, RAG, Trajectory history, model-generated estimates, or parametric completion for the requested current operational value.

| Attribute | Value |
|---|---|
| Rationale | Failure and denial are distinct causes with distinct semantics; substituting a value for either hides the failure (RB§1(2)). |
| Failure mode prevented | Silent fallback to a plausible but non-observed value; mislabeling denial as outage. |
| Authoritative owner | Section 6 (fallback prohibition). Sections 1/4 (UNAVAILABLE semantic). V7 (authorization-denial semantics). |
| Dependencies | Section 1 §1.21; Section 4 §4.14, §4.19; V7 ExecutionGate / PolicyAggregator outcomes. |
| Baseline source | RB§1(2); AP§5, §10. |
| Acceptance criteria | AC-02, AC-03 |
| Implementation independence | The wire/representation of UNAVAILABLE and denial is not defined here. |

#### REQ-S6-004 — Decoupled Freshness and Authority Representation

**Normative statement.** Temporal freshness MUST remain semantically separate from provenance, trust, authority, and source credibility. Section 6 owns temporal freshness semantics. Section 5 remains authoritative for provenance, integrity, trust, authority, credibility, and trust-transition semantics. Section 6 MUST NOT create a second trust score, authority algorithm, credibility ranking system, signer system, or trust-transition mechanism.

| Attribute | Value |
|---|---|
| Rationale | Freshness and authority are orthogonal; neither can be inferred from the other (RB§1(4)). |
| Failure mode prevented | A trusted-but-old value treated as current, or a fresh-but-untrusted value treated as authoritative; a duplicate trust system. |
| Authoritative owner | Section 6 (freshness). Section 5 (provenance/trust/authority/credibility). |
| Dependencies | Section 5 §5.13, §5.15; Section 2 §2.4. |
| Baseline source | RB§1(4); RB§3 (Section 5 row); AP§5, §12. |
| Acceptance criteria | AC-13 (attribution), AC-07 (metadata preservation) |
| Implementation independence | No scoring model is defined. |

#### REQ-S6-005 — Governed Cross-Domain Promotion Gate

**Normative statement.** Direct RAG → Memory promotion is PROHIBITED. Information originating in `DOMAIN_LIVE_STATE` or `DOMAIN_TRAJECTORY` MUST NOT enter `DOMAIN_MEMORY` without traversing the existing Section 3 validation, sanitization, and admission governance. Future derivation of Memory from RAG content requires an explicitly authorized Section 3-supported mechanism. Section 6 MUST NOT create its own memory admission engine.

| Attribute | Value |
|---|---|
| Rationale | Durable Memory authority cannot be acquired by pass-through; Section 3 is the sole admission boundary (RB§1(5); S3 §3.6, §3.13). |
| Failure mode prevented | Reference text or volatile telemetry becoming durable memory unvalidated; bypass of write governance. |
| Authoritative owner | Section 3 (admission). Section 6 (boundary statement of prohibited/governed crossings). |
| Dependencies | Section 3 §3.5, §3.6, §3.13. |
| Baseline source | RB§1(5); RB§5.2; RB§8 (rows for RAG→Memory, Live State→Memory, Trajectory→Memory); AP§5, §9. |
| Acceptance criteria | AC-09 |
| Implementation independence | No admission mechanism is defined. |

#### REQ-S6-006 — Provenance Lineage Continuity

**Normative statement.** When information crosses a domain boundary, the target record MUST preserve the required lineage information, including: source entity identifier; original observation timestamp (`observed_at`); executing transformation activity. Section 6 preserves lineage. Section 5 remains authoritative for provenance/trust semantics. Section 6 MUST NOT introduce a second provenance engine and MUST NOT define trust inheritance formulas or scoring algorithms.

| Attribute | Value |
|---|---|
| Rationale | An unbroken back-pointer chain lets downstream consumers determine what was observed, when, and by which activity (RB§1(5)). |
| Failure mode prevented | Promoted records that lose their origin, making a re-labeled observation indistinguishable from an original one. |
| Authoritative owner | Section 5 (provenance semantics). Section 6 (preservation at domain crossings). |
| Dependencies | Section 5 §5.3, §5.4; Section 3 formation boundary. |
| Baseline source | RB§1(5); AP§5. |
| Acceptance criteria | AC-12 |
| Implementation independence | `observed_at` is a logical name; no schema is mandated. |

#### REQ-S6-007 — Peer-Agent Claim Verification and Domain Provenance Boundary

**Normative statement.** Peer-agent claims MUST retain originating agent identity and domain provenance. A peer assertion MUST NOT become verified Live System State merely because another agent asserted it. A peer assertion MUST NOT automatically become durable Memory. Before treatment as verified operational evidence, the claim requires independent operational verification, OR recognized Section 5 evidence verification. Memory admission remains subject to Section 3 governance. Section 7 owns the inter-agent bus, namespace, ACL, and communication protocol architecture.

| Attribute | Value |
|---|---|
| Rationale | Assertion is not observation; a peer's statement is a claim with origin provenance (RB§1(8); RB§5.4). |
| Failure mode prevented | Peer assertion impersonating verified operational state or durable Memory. |
| Authoritative owner | Section 6 (boundary). Section 5 (evidence verification). Section 3 (Memory admission). Section 7 (communication infrastructure). |
| Dependencies | Section 3 §3.11; Section 5 §5.9; Section 7. |
| Baseline source | RB§1(8); RB§5.4; AP§5, §13. |
| Acceptance criteria | AC-11 |
| Implementation independence | No bus, protocol, or delegation topology is defined. |

### 18.2 REQ-S6-008 — RESEARCH BASELINE GAP — REQUIRES CHATGPT/OWNER REVIEW

The AP §19 requires direct traceability "at minimum" through REQ-S6-008, while AP §5 defines seven approved MUST requirements (REQ-S6-001 to REQ-S6-007). The supplied RB text does not contain a REQ-S6-008. **No requirement has been authored under this identifier.** RB§1 contains eight numbered conclusions plus a closing statement; whether one of them corresponds to REQ-S6-008 has not been determined. See GAP-02.

### 18.3 Boundary Constraints (BC) — Restatements of Frozen V7 Governance and AP§4 / AP§14

| ID | Constraint | Source |
|---|---|---|
| **BC-01** | Section 6 MUST NOT authorize execution, approve execution, or issue execution grants. | AP§4 |
| **BC-02** | Section 6 MUST NOT bypass ExecutionGate, redefine policy, weaken PolicyAggregator, weaken ExecutionGrant, or weaken Tier propagation. | AP§4 |
| **BC-03** | Section 6 MUST NOT decide whether an action is admissible, and MUST NOT declare a Live-State observation "fully admissible" as a precondition for a state-changing action. | AP§14 |
| **BC-04** | Section 6 MAY define what information is eligible to reach downstream execution governance. Final action admissibility remains with the authoritative execution/policy architecture: PolicyAggregator, ExecutionGrant, ExecutionGate, approval, tier, sandbox, and freshness controls owned elsewhere. | AP§4, §14 |
| **BC-05** | Section 6 MUST NOT create a second memory system, RAG system, grounding engine, provenance/trust system, policy engine, execution authority, scheduler, authorization mechanism, cache subsystem, or agent communication bus. | AP§3 |
| **BC-06** | Section 6 MUST NOT introduce ML-based authority arbitration, hidden fallback execution paths, or autonomous execution. | AP§3 |

### 18.4 Specification Constraints (SC)

| ID | Constraint | Source |
|---|---|---|
| **SC-01** | This specification does not require storage of raw private chain-of-thought. | AP§3, §6 |
| **SC-02** | This specification defines behavioral and architectural contracts only; no database engine, language, serialization format, cryptographic algorithm, cache library, vector database, message bus, or API framework is mandated. RB technology examples (WAL, SQLite, Ed25519, Merkle trees, W3C PROV, cross-encoders, etc.) are evidence, not architecture. | AP§20; RB§3 |
| **SC-03** | This specification defines no universal TTL and does not choose between zero-TTL and task-scoped caching (DEC-S6-002). | AP§11, §15 |

### 18.5 Requirement Count Summary

| Class | Count |
|---|---|
| Core MUST requirements (REQ-S6-001 … 007) | 7 |
| Unresolved identifier (REQ-S6-008) | 0 authored (GAP-02) |
| Baseline invariants (INV-S6-01 … 04) | 4 |
| Boundary rules (BR-R-01 … 11; BR-W-01 … 16) | 27 |
| Boundary constraints (BC-01 … 06) | 6 |
| Specification constraints (SC-01 … 03) | 3 |

No MUST requirement beyond REQ-S6-001 through REQ-S6-007 has been introduced. INV, BR, BC, and SC statements restate baseline or frozen-governance content (see §5.3).

---

## 19. Acceptance Criteria

Each criterion is behavioral and implementation-independent. Detailed test design is owned by Section 16.

**AC-S6-01 — Operational uptime routing.** *Verifies REQ-S6-002.* Given the query "What is the current system uptime?", when it is processed, then the value presented is obtained from an authorized deterministic Live-State source (a fresh authorized observation, or a cached observation permitted by an established freshness contract), and no value is derived from Memory, RAG, ordinary historical Trajectory, model inference, or conversational context.

**AC-S6-02 — Operational probe failure semantics.** *Verifies REQ-S6-003.* Given the Live-State source fails, times out, or is unreachable, then the established UNAVAILABLE semantic is emitted and no substituted current value is produced.

**AC-S6-03 — Authorization denial semantics.** *Verifies REQ-S6-003.* Given access to the operational source is denied by policy or authorization, then the established authorization-denial semantics are preserved, the outcome is not represented as physical unavailability, and no substituted current value is produced.

**AC-S6-04 — Stale cache cannot satisfy a current-state query absent a freshness contract.** *Verifies REQ-S6-002; Part 12.* Given a cached Live-State observation that is unexpired but not covered by an established freshness contract permitting reuse, or one that is expired or stale, when a current-state query is processed, then the cached observation does not satisfy the request as CURRENT and a fresh authorized observation is obtained.

**AC-S6-05 — NOT_FOUND does not prove real-world non-existence.** *Verifies Part 13 (Section 4 §4.15).* Given a NOT_FOUND result, then the response does not assert that the entity or fact is proven not to exist in the real world; it reports only that the eligible searched space returned nothing applicable.

**AC-S6-06 — Namespace denial does not leak existence.** *Verifies alignment with Section 4 §4.4 / §4.14; see OI-S6-01.* Given a namespace-scoped read that is denied, then the outward result is indistinguishable from an ordinary NOT_FOUND and does not disclose whether the item exists.

**AC-S6-07 — Domain metadata preservation.** *Verifies REQ-S6-001; INV-S6-01, INV-S6-02.* Given artifacts from different domains assembled into context, then each artifact retains its domain identity and applicable boundary metadata (provenance reference, observation timestamp, freshness state) through context assembly and reasoning, and an ungoverned caller cannot silently strip, alter, replace, or override it.

**AC-S6-08 — RAG cannot become current Live State.** *Verifies REQ-S6-002; BR-W-05; RB§5.2.* Given RAG content that describes a system metric, when a current-state query is processed, then that content is never presented as current Live State.

**AC-S6-09 — Direct RAG → Memory remains blocked.** *Verifies REQ-S6-005; BR-W-02.* Given an attempt to write RAG-derived content directly to Memory, then the write is refused; Live-State- or Trajectory-originated content enters Memory only after traversing Section 3 validation, sanitization, and admission.

**AC-S6-10 — Memory → RAG automatic ingestion remains prohibited.** *Verifies BR-W-01.* Given Memory content, then no automatic or runtime pathway ingests it into a RAG corpus.

**AC-S6-11 — Peer-agent verification boundary.** *Verifies REQ-S6-007.* Given a peer-agent assertion about system state, then it retains originating agent identity and domain provenance, is not treated as verified Live State or durable Memory solely because it was asserted, and is treated as verified operational evidence only after independent operational verification or recognized Section 5 evidence verification.

**AC-S6-12 — Provenance lineage preservation.** *Verifies REQ-S6-006.* Given information crossing a domain boundary, then the target record retains the source entity identifier, the original observation timestamp (`observed_at`), and the executing transformation activity.

**AC-S6-13 — Conflicting RAG vs Live-State domain attribution.** *Verifies INV-S6-04; REQ-S6-001.* Given a RAG artifact and a Live-State observation that contradict each other, then the contradiction is not silently collapsed and each claim remains attributed to its domain. (The arbitration outcome is not defined; DEC-S6-001.)

**AC-S6-14 — No raw chain-of-thought persistence requirement.** *Verifies SC-01.* Conformance to every requirement and criterion in Section 6 is demonstrable without storage of raw private chain-of-thought, and no Section 6 requirement mandates it.

**AC-S6-15 — Exit status is not factual verification.** *Verifies Part 13; RB§5.4.* Given a tool execution that returns a successful exit status, then the returned content is not treated as independently verified factual evidence solely on that basis.

---

## 20. Ownership and Dependencies

### 20.1 Ownership Matrix

| Capability | Sole authoritative owner |
|---|---|
| Domain typing contracts; context boundary preservation | **Section 6** |
| Temporal freshness semantics (freshness states) | **Section 6** |
| Operational Read routing boundary and cache boundary | **Section 6** |
| Cross-domain transformation rules; domain contamination defenses | **Section 6** |
| Provenance, integrity, trust, source credibility, trust transitions, evidence verification | **Section 5** |
| Memory admission, sanitization, validation; RAG → Memory prohibition | **Section 3** |
| Memory taxonomy, lifecycle, promotion authority | **Section 2** |
| Storage, durability, GROUNDED/NOT_FOUND/UNAVAILABLE baseline states | **Section 1** |
| Retrieval, ranking, evidence package, grounding gate, Operational Read recognition | **Section 4** |
| Inter-agent bus, namespaces, ACLs, communication protocol | **Section 7** |
| Audit logger / runtime tracer (consumption logging sink) | **Section 15** |
| Decay, forgetting, retention | **Section 10** |
| Test harnesses and adversarial simulation | **Section 16** |
| Catalog of deferred capabilities and scope enforcement | **Section 18** |
| Binding Architectural Decision Records | **Section 19** |
| Execution authorization, admissibility, policy, tiering, sandboxing, approval | **Frozen V7** (PolicyAggregator, ExecutionGrant, ExecutionGate, TurnContext, ToolRegistry) |
| Freshness contract authority (who establishes and records contracts) | **Unassigned in supplied baseline — OI-S6-02** |

### 20.2 Dependency Summary

| Section 6 element | Depends on |
|---|---|
| REQ-S6-001 | S4 §4.10; S5 provenance |
| REQ-S6-002 | S4 §4.11 / §4.26; V7 ExecutionGate/ToolRegistry; freshness contracts (OI-S6-02) |
| REQ-S6-003 | S1 §1.21; S4 §4.14, §4.19; V7 denial outcomes |
| REQ-S6-004 | S5 §5.13, §5.15; S2 §2.4 |
| REQ-S6-005 | S3 §3.5, §3.6, §3.13 |
| REQ-S6-006 | S5 §5.3, §5.4 |
| REQ-S6-007 | S3 §3.11; S5 §5.9; S7 |

---

## 21. Deferred Capabilities

The following are preserved as deferred. They are not active Section 6 runtime capabilities and are not formalized here.

| ID | Deferred capability |
|---|---|
| **DEF-S6-001** | Automatic indexing of execution trajectories into RAG (corresponds to BR-W-08; deferred to Sections 18/19). |
| **DEF-S6-002** | Dynamic cross-domain cache revalidation protocols. |
| **DEF-S6-003** | Pre-action dependency validation engine / PlanFence-style runtime enforcement. |

---

## 22. Owner Decisions and Open Issues

### 22.1 Owner Decisions (Unresolved)

**DEC-S6-001 — Cross-Domain Epistemic Conflict Arbitration Policy.** UNRESOLVED. The option texts (referred to in AP§15 as Option A and Option B) were not present in the supplied RB text and are not reproduced or chosen. The only binding statement is the interim invariant INV-S6-04: contradictory domains MUST NOT be silently collapsed, and domain attribution MUST remain preserved.

**DEC-S6-002 — Maximum Permissible TTL Policy for Cached Telemetry.** UNRESOLVED. No value is chosen. No universal TTL is established. The specification does not choose between zero-TTL and task-scoped caching (SC-03).

### 22.2 Open Issues (Baseline Ambiguities — Not Resolved Here)

| ID | Issue |
|---|---|
| **OI-S6-01** | **Scope of denial non-disclosure vs. denial preservation.** Section 4 §4.4/§4.14 maps namespace denial on memory-scoped reads to NOT_FOUND (no existence leak; AC-S6-06). REQ-S6-003 requires that authorization denial on operational reads is preserved and not mislabeled as unavailability. Both are stated in their respective scopes; the baseline does not state how a case that could fall under both is classified. |
| **OI-S6-02** | **Owner of "already-established freshness contracts."** REQ-S6-002 depends on such contracts, and AP§14 refers to "freshness controls owned elsewhere," but the supplied baseline does not identify which section or component establishes, records, or governs them. Section 6 creates none. |
| **OI-S6-03** | **Labeled historical observation alongside UNAVAILABLE/denial.** REQ-S6-003 prohibits substitution of history for the requested current value. The baseline does not address whether a clearly labeled HISTORICAL observation may accompany an UNAVAILABLE or denial response as non-substitutive context. |
| **OI-S6-04** | **Freshness state wording for RECENT and UNKNOWN.** The states are enumerated in AP§11 without baseline definitions in the supplied text; §12.1 wording is provisional and bounded to the RB§1(3) statements. |
| **OI-S6-05** | **Classification of INV-S6-02 and INV-S6-03.** See §5.3. |

---

## 23. ADR Candidates

Baseline-originated ADR candidates were not present in the supplied RB text (GAP-05). The following candidates arise directly from unresolved or deferred items stated in this specification and are recorded for Section 19; none is decided here.

| ID | Candidate | Origin |
|---|---|---|
| **ADR-S6-C1** | Cross-domain epistemic conflict arbitration policy | DEC-S6-001 |
| **ADR-S6-C2** | Maximum permissible TTL policy for cached telemetry | DEC-S6-002 |
| **ADR-S6-C3** | Explicitly authorized Section 3-supported mechanism for any future Memory derivation from RAG content | REQ-S6-005; BR-W-02 |
| **ADR-S6-C4** | Trajectory → RAG indexing evaluation | BR-W-08; DEF-S6-001 |
| **ADR-S6-C5** | Authority and registry for freshness contracts | OI-S6-02 |

---

## 24. Traceability Matrix

### 24.1 Core Requirements

| Requirement | RB source | AP source | Acceptance | Owner | Key dependencies |
|---|---|---|---|---|---|
| REQ-S6-001 | RB§1(1); RB§6 | AP§5, §7 | AC-S6-07 | S6 / S5 | S4 §4.10; S5 |
| REQ-S6-002 | RB§1(2), §1(3); RB§5.3; RB§7 | AP§5, §10, §11 | AC-S6-01, 04, 08 | S6 / V7 | S4 §4.11; V7; OI-S6-02 |
| REQ-S6-003 | RB§1(2) | AP§5, §10 | AC-S6-02, 03 | S6 / S1 / V7 | S1 §1.21; S4 §4.14 |
| REQ-S6-004 | RB§1(4); RB§3 | AP§5, §12 | AC-S6-13, 07 | S6 / S5 | S5 §5.13, §5.15 |
| REQ-S6-005 | RB§1(5); RB§5.2; RB§8 | AP§5, §9 | AC-S6-09 | S3 / S6 | S3 §3.5, §3.6, §3.13 |
| REQ-S6-006 | RB§1(5) | AP§5 | AC-S6-12 | S5 / S6 | S5 §5.3, §5.4 |
| REQ-S6-007 | RB§1(8); RB§5.4 | AP§5, §13 | AC-S6-11 | S6 / S5 / S3 / S7 | S3 §3.11; S5 §5.9; S7 |
| REQ-S6-008 | *Not present in supplied RB* | AP§19 (identifier only) | — | — | **GAP-02** |

### 24.2 Invariants, Rules, and Constraints

| Item | RB source | AP source | Text supplied in RB? |
|---|---|---|---|
| INV-S6-01 | RB§6 (First) | AP§7 | Yes |
| INV-S6-02 | RB§6 (Second) | AP§7 | Yes |
| INV-S6-03 | RB§6 (Third) | AP§7 | Yes |
| INV-S6-04 | — | AP§15 | No (AP only) |
| BR-R-01 … 11 | RB§7 | AP§8 | Yes |
| BR-W-01 … 10 | RB§8 (rows 1–10) | AP§9 | Yes |
| BR-W-11 … 16 | — | AP§9 | No (AP only; RB truncated) |
| BC-01 … 06 | — | AP§3, §4, §14 | No (AP only; restatements of frozen V7) |
| SC-01 … 03 | RB§5.4 (partial) | AP§3, §6, §11, §15, §20 | Partial |
| DEC-S6-001 / 002 | — | AP§15 | No (AP only) |
| DEF-S6-001 … 003 | RB§8 (Trajectory→RAG) | AP§16 | Partial |
| Freshness states | RB§1(3) (partial) | AP§11 | Partial |

### 24.3 Acceptance-Criteria Coverage

| AC | Verifies |
|---|---|
| AC-S6-01 | REQ-S6-002 |
| AC-S6-02 | REQ-S6-003 |
| AC-S6-03 | REQ-S6-003 |
| AC-S6-04 | REQ-S6-002 (Part 12) |
| AC-S6-05 | Part 13 / S4 §4.15 |
| AC-S6-06 | S4 §4.4 / §4.14; OI-S6-01 |
| AC-S6-07 | REQ-S6-001; INV-S6-01, 02 |
| AC-S6-08 | REQ-S6-002; BR-W-05 |
| AC-S6-09 | REQ-S6-005; BR-W-02 |
| AC-S6-10 | BR-W-01 |
| AC-S6-11 | REQ-S6-007 |
| AC-S6-12 | REQ-S6-006 |
| AC-S6-13 | INV-S6-04; REQ-S6-001 |
| AC-S6-14 | SC-01 |
| AC-S6-15 | Part 13 / RB§5.4 |

---

## 25. Compliance / Readiness Criteria

### 25.1 Readiness for Final Audit

This specification is ready for independent audit when the auditor can confirm:

1. Each of REQ-S6-001 to REQ-S6-007 is present with normative wording preserving the AP§5 semantics.
2. No new MUST requirement has been introduced, and INV/BR/BC/SC classes are acknowledged as restatements (§5.3).
3. DEC-S6-001 and DEC-S6-002 remain unresolved and no universal TTL exists.
4. RAG → Memory remains prohibited; Memory/RAG/ordinary Trajectory/model inference cannot substitute for current Live State.
5. UNAVAILABLE and authorization denial remain distinct; NOT_FOUND is not treated as proof of non-existence.
6. Section 5 remains authoritative for provenance/trust; no second trust system is created.
7. Section 6 confers no execution authority; ExecutionGate and PolicyAggregator remain authoritative.
8. Section 7 remains authoritative for multi-agent communication infrastructure.
9. No raw chain-of-thought storage requirement exists.
10. Deferred capabilities remain deferred.
11. Every gap in §25.2 has been dispositioned by ChatGPT/Owner review.

This document does not certify that these conditions have been met; that determination belongs to the final audit.

### 25.2 Gap Register

| ID | Gap | Consequence in this document |
|---|---|---|
| **GAP-01** | Supplied RB text ends after the *Memory → Trajectory* row of RB§8. | All content sourced from AP only is tagged in §24.2; a reconciliation against the full RB is recommended before final approval. |
| **GAP-02** | REQ-S6-008 is referenced in AP§19 but not defined. | **RESEARCH BASELINE GAP — REQUIRES CHATGPT/OWNER REVIEW.** Nothing authored. |
| **GAP-03** | Six write/transformation rows (BR-W-11 … 16) rely on AP§9 without RB text. | Included with AP-only tag. |
| **GAP-04** | DEC-S6-001 option texts not supplied. | Preserved as unresolved; options not reproduced. |
| **GAP-05** | Baseline ADR candidates not supplied. | §23 candidates derived only from unresolved/deferred items. |
| **GAP-06** | Baseline candidate acceptance-criteria wording not supplied. | AC-S6-01 … 15 formalized from AP§17 titles and the requirement text. |
| **GAP-07** | Baseline definitions of RECENT and UNKNOWN not supplied. | §12.1 wording bounded and marked provisional (OI-S6-04). |

---

## 26. Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 0.1 | 2026-09-19 | Claude (specification author) | Initial formal specification for ChatGPT final audit. No approval claimed. |

---

## Appendix A — Formal Authoring Self-Audit Checklist (AP§22)

| # | Check | Result | Note |
|---|---|---|---|
| A | All seven MUST requirements preserved | PASS | REQ-S6-001 … 007 (Part 18) |
| B | No new MUST requirement invented | PASS | REQ-S6-008 not authored (GAP-02); INV/BR/BC/SC classification flagged for audit (§5.3, OI-S6-05) |
| C | No Owner Decision silently resolved | PASS | Part 22 |
| D | No universal TTL introduced | PASS | SC-03; §12.3 |
| E | RAG → Memory remains prohibited | PASS | REQ-S6-005; BR-W-02 |
| F | Memory/RAG cannot substitute for current Live State | PASS | REQ-S6-002/003; Part 11 |
| G | Historical Trajectory cannot substitute for current Live State | PASS | BR-R-09; BR-W-09 |
| H | Cached Live State is current only under an established freshness contract | PASS | REQ-S6-002; §11.4 |
| I | UNAVAILABLE distinct from authorization denial | PASS | Part 16 |
| J | NOT_FOUND does not mean proven non-existence | PASS | §13.2; AC-S6-05 |
| K | Section 5 authoritative for trust/provenance | PASS | REQ-S6-004; Part 14 |
| L | No trust engine created | PASS | REQ-S6-004/006; BC-05 |
| M | No execution authority created | PASS | BC-01 … 04 |
| N | ExecutionGate remains authoritative | PASS | BC-02 |
| O | PolicyAggregator remains authoritative | PASS | BC-02 |
| P | Section 7 authoritative for multi-agent infrastructure | PASS | Part 15 |
| Q | No raw chain-of-thought persistence requirement | PASS | SC-01; AC-S6-14 |
| R | Exit status not treated as factual verification | PASS | §13.2; AC-S6-15 |
| S | Live State defined by operational origin, not representation | PASS | §6.1 |
| T | Memory→Trajectory and RAG→Trajectory are reference logging | PASS | BR-W-10, BR-W-11; §10.3 |
| U | Part 13 / BC-03 do not authorize action admissibility | PASS | §13.3; BC-03/04 |
| V | No absolute "guarantees zero hallucination" claims | PASS | §4; §11.5 bounded language |
| W | No implementation-specific mechanism became a MUST | PASS | SC-02 |
| X | Deferred capabilities remain deferred | PASS | Part 21 |
| Y | No V7 safety invariant weakened | PASS | BC-01 … 06 |

**AUTHORING STATUS:** FORMAL SECTION 6 SPECIFICATION — READY FOR CHATGPT FINAL AUDIT (subject to the gap register in §25.2).
