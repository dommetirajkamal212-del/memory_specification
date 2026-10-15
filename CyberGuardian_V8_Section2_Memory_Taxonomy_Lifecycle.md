# SECTION 2 — MEMORY TAXONOMY & LIFECYCLE
### CyberGuardian V8 Production Memory System — Requirements Specification

---

## 2.0 Preface — Audit Basis and Scope Note

This section was drafted against the **Section 1 decision list** supplied in the drafting instruction (the enumerated "Important Section 1 decisions" block), since the full Section 1 document body was not attached separately from that instruction. Section 2 treats that list as the authoritative Section 1 baseline. If the full Section 1 text differs from the summarized decisions in any material way, that difference must be reconciled before Section 2 is treated as final — this is flagged as an open dependency in §2.17.

This is a **requirements-design** section. No code, feature flags, or frozen V7 safety infrastructure (ExecutionGate, PolicyAggregator, ExecutionGrant, TurnContext, TurnRegistry, AgentSandboxV2, CgroupManager, ToolRegistry) is modified, implemented, or activated by this document.

---

## 2.1 Section 1 Ownership Map (Audit)

Before defining new taxonomy, the following table records what Section 1 already owns, so Section 2 does not redefine it.

| Section 1 Requirement | Status | Section 2 Treatment |
|---|---|---|
| One logical Memory System, hybrid local+cloud, local-first | REQUIREMENTS-ONLY | Referenced, not redefined |
| Durable Memory ≠ RAG ≠ Live State ≠ Trajectory | REQUIREMENTS-ONLY | Reused as the domain boundary in §2.11 |
| `cloud_memory_sync_enabled = false` default, governed egress | REQUIREMENTS-ONLY | Referenced only; Section 2 does not touch activation |
| Secret/Sensitive Scan #1 (pre-durable) and #2 (pre-cloud) | REQUIREMENTS-ONLY | Section 2 references these as the formation-boundary security gate; does not redefine scan logic |
| Global versioning, writer epoch, single active writer, lease/fencing, bootstrap/handoff/takeover | REQUIREMENTS-ONLY | Explicitly out of scope for Section 2; noted in §2.8 as *not* the mechanism for semantic conflict resolution |
| Synchronization audit trail, outbox | REQUIREMENTS-ONLY | Referenced for durability mechanics only |
| Deletion authorization, tombstones, expiration ≠ deletion, logical/cryptographic/physical deletion | REQUIREMENTS-ONLY | Section 2 defines *when* a lifecycle state should trigger these; Section 1 owns *how* they're enforced |
| Operational-read separation, GROUNDED/NOT_FOUND/UNAVAILABLE | REQUIREMENTS-ONLY | Reused directly in §2.10 and §2.12 |
| Encryption, keys, rotation, destination pinning, egress controls, quarantine, provider retention | REQUIREMENTS-ONLY | Out of scope; referenced only where a lifecycle state (e.g. QUARANTINED) intersects |
| Owner activation consent, data portability, endpoint-compromise residual risk, multi-device boundary | REQUIREMENTS-ONLY | Referenced only |

**Finding:** No gaps requiring a change to Section 1 were identified. One open dependency is flagged in §2.17 (verbatim Section 1 text not independently audited).

### 2.1.1 Existing Architecture-Context Audit

The brief requires auditing against "the available CyberGuardian architecture context," not Section 1 alone. Volume 6 (Steps 1–21) already delivered runtime components that intersect this taxonomy:

| Existing Component | Relation to Section 2 | Status |
|---|---|---|
| `memory_service.py` (Step 20 façade) | Likely the intended enforcement point for the class/lifecycle/trust model defined here | PARTIALLY IMPLEMENTED — façade exists; taxonomy, lifecycle states, and trust levels defined in this section are not yet known to be reflected in it |
| `cache_manager.py` (Step 20) | Corresponds to Working/Session Memory (§2.2) | PARTIALLY IMPLEMENTED — a cache layer exists; whether it maps cleanly to the non-durable, discard-on-session-end semantics defined in §2.2/§2.6 is unverified |
| `state_manager.py` / `task_schema.py` (Steps 1–13) | Likely overlaps Episodic/Task Memory (§2.2) | PARTIALLY IMPLEMENTED — task state tracking exists; alignment with CANDIDATE→ACTIVE→SUPERSEDED/EXPIRED lifecycle (§2.5) is unverified |
| `routing_trainer.py` / `source_ranker.py` (Steps 13, 21) | Adjacent to, but distinct from, memory retrieval (§2.10) — these govern routing/ranking, not memory trust or lifecycle | NOT APPLICABLE — no overlap identified; flagged only to record it was checked |
| Global versioning / writer epoch (Section 1, Volume 6 IPC layer) | Confirmed distinct from semantic supersession (§2.7) | NON-OVERLAPPING BY DESIGN — verified, not a gap |

**Finding:** This taxonomy is REQUIREMENTS-ONLY relative to existing code — no implementation currently claims conformance with it. Before implementation, `memory_service.py` and `cache_manager.py` require a conformance review against §2.2–§2.6 (recorded as an open dependency in §2.17).

---

## 2.2 Memory Taxonomy — Class Definitions

Each candidate class from the drafting brief was audited for architectural distinctness. Two are merged, one is deferred, and the rest are retained as follows.

**Audit outcome:**
- *Working Memory* and *Short-Term/Conversational Memory* are **merged** — in practice a single agent turn/session buffer with no durable identity of its own; splitting them would create two lifecycle engines for the same non-durable state. Merged as **Working/Session Memory**.
- *Agent-Scoped Memory* is **retained** but modeled as a namespace attribute (§2.8) applied to the other classes, not a seventh independent class — an agent-scoped fact is still Episodic, Semantic, or Project memory, just narrower in namespace.
- *RAG / Knowledge Domain*, *Trajectory/Evidence*, and *Live System State* are **retained as boundaries, not memory classes** (per Section 1) — they are addressed in §2.11, not taxonomized here as memory.

This yields five durable-eligible memory classes plus one non-durable class:

| Class | Purpose | Owner | Durable? | Cloud-Eligible? | Searchable (FTS5) | Vector/Semantic Retrieval | Provenance Required | Can Be Authoritative | Can Be Superseded | Can Expire | Can Be Deleted | Can Be Quarantined | Cross-Agent Share | Cross-Namespace | Owner Approval to Write | Can Influence Answer | Can Influence Execution |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Working/Session Memory | Active turn/session scratch state | Session/Agent | No | No | No | No | No | No | N/A (discarded, not superseded) | Yes (session end) | Yes (discard) | No | No | No | No | Yes, as context only | Never |
| Episodic/Task Memory | Record of a specific completed or in-progress task/interaction | Owner + originating Agent | Yes | Conditional | Yes | Optional | Yes | Yes (as historical fact) | Yes | Yes | Yes | Yes | Read: yes, with policy; Write: no | No | No (auto on validation) | Yes | Never |
| Long-Term Semantic Memory | Durable facts, preferences, stable knowledge about the owner's world | Owner | Yes | Conditional | Yes | Yes | Yes | Yes | Yes | Rarely (permanent-until-corrected) | Yes | Yes | Read: yes; Write: no | No | No (auto on validation) | Yes | Never |
| User/Owner Profile Memory | Stable identity/preference facts about the Owner | Owner | Yes | Conditional | Yes | Optional | Yes | Yes (highest default trust) | Yes | Rarely | Yes | Yes | Read: yes | No | Recommended for identity-class facts | Yes | Never |
| Project Memory | State/decisions/context scoped to a named project or workstream | Owner (project-scoped) | Yes | Conditional | Yes | Yes | Yes | Yes | Yes | Yes (project close) | Yes | Yes | Read: yes, project-scoped | No, unless promoted | No (auto on validation) | Yes | Never |

"Conditional" cloud-eligibility, encryption, egress, and scan enforcement are all governed entirely by Section 1 — Section 2 does not restate or alter those mechanics.

### 2.2.1 Extended Per-Class Attributes

The brief's attribute list includes several axes not captured in the table above; recorded here to keep §2.2 complete.

| Class | Scope | Access Policy | Typical Lifetime | Verification Mandatory? |
|---|---|---|---|---|
| Working/Session Memory | Single session/turn | Implicit — session-bound, no persistence beyond process lifetime | Seconds–minutes | No |
| Episodic/Task Memory | One task/interaction | Owner + originating agent write; policy-gated read (§2.8) | Task duration → Task-Bound retention (§2.6) | No — AGENT_OBSERVED trust is valid without external verification |
| Long-Term Semantic Memory | Owner's durable world-model | Owner-namespace access policy (§2.8) | Indefinite (permanent-until-corrected) | No — OWNER_STATED trust is sufficient; SYSTEM_VERIFIED is an upgrade, not a requirement |
| User/Owner Profile Memory | Owner identity/preferences | Owner-namespace, elevated-sensitivity access policy | Indefinite | Recommended for identity-class facts, not mandatory for preference-class facts |
| Project Memory | Named project/workstream | Project-namespace access policy (§2.8) | Project lifetime → EXPIRED on close | No |

**Note on "Scope":** distinct from *namespace* (§2.8, which is an access-control boundary) — "Scope" here means the natural extent of what the memory describes (a session, a task, the Owner's whole world-model, a project). **"Access Policy"** is a pointer to the existing Section-1/§2.8 access-policy mechanism, not a new authorization scheme.

---

## 2.3 Memory Formation Boundary

```
Raw Input (conversation/observation)
        │
        ▼
  MEMORY CANDIDATE  ── discarded if never validated ──▶ (gone)
        │  (meets eligibility criteria below)
        ▼
   VALIDATION        ── fails Scan #1 (Section 1) ──▶ (rejected, not stored)
        │
        ▼
   DURABLE MEMORY (ACTIVE, class-assigned, trust-leveled)
```

**Candidate eligibility criteria** (a raw input becomes a candidate, not yet durable, when it exhibits):
- A discrete, atomic claim or fact (not a whole raw transcript)
- Attributable provenance (who/what asserted it, and when)
- Apparent durability intent (a stated preference, decision, or fact — not a passing remark or hypothetical)

**Candidate → durable promotion criteria:**
- Passes Section 1 Secret/Sensitive Scan #1
- Is assigned exactly one memory class (§2.2) and namespace (§2.8)
- Is assigned an initial trust level (§2.4)
- Does not directly contradict an existing ACTIVE memory in the same class/namespace without triggering supersession (§2.7) rather than silent duplication

**Key distinctions (semantic, not mechanical):**
- *Conversation* is transient dialogue; *memory* is what has been deliberately promoted out of it.
- *User assertion* is a claim carrying the Owner's provenance and default elevated trust; *verified fact* additionally carries external or system confirmation. An assertion does not require external verification to become durable — it becomes durable at OWNER trust, not necessarily VERIFIED trust (see §2.4).
- *Hypothesis* is model-generated inference and is **never** eligible for direct promotion to durable memory (see §2.12); it may only inform generation of a candidate that a human or an explicit confirmation step then promotes.

No confidence thresholds (e.g., numeric scores) are prescribed here; if a numeric confidence model is desired, that is a distinct architecture decision requiring its own ADR and owner approval — it is not assumed by this section.

---

## 2.4 Trust / Authority Semantics

Four trust levels are defined, replacing the ungrounded "AUTHORITATIVE/GROUNDED/CONVERSATIONAL/HYPOTHESIS" draft naming (renamed to avoid collision with Section 1's GROUNDED/NOT_FOUND/UNAVAILABLE *retrieval-grounding* states, which describe a different concept — answer-grounding vs. memory-trust):

| Trust Level | Meaning | Typical Source |
|---|---|---|
| **OWNER_STATED** | Directly asserted by the Owner | User conversation |
| **SYSTEM_VERIFIED** | Confirmed against an external or system source | Verified lookups, cross-checked observations |
| **AGENT_OBSERVED** | Recorded by an agent from its own task execution, unconfirmed by the Owner | Episodic/task memory |
| **PROVISIONAL** | Candidate-stage or low-confidence; not yet eligible to be treated as current truth | Pre-validation candidates only |

**Invariants (non-negotiable):**
- **Trust ≠ truth guarantee.** OWNER_STATED and SYSTEM_VERIFIED both describe how a memory was formed, not a certification that it is currently or permanently correct — a SYSTEM_VERIFIED fact can still become false and require correction (§2.7).
- **Confidence ≠ authorization.** A high-trust memory grants no permission to act; trust is purely an input to retrieval ranking and presentation, never to `PolicyAggregator` or `ExecutionGate` decisions.
- Trust level is a statement about *epistemic confidence*, never about *permission*.
- No trust level, including OWNER_STATED or SYSTEM_VERIFIED, confers execution authority.
- A memory, at any trust level, **cannot** create, imply, or substitute for an `ExecutionGrant`.
- A memory **cannot** bypass `PolicyAggregator` or `ExecutionGate`.
- Retrieval components that assemble an answer from memory must be able to state the trust level alongside the content; trust level does not disappear at read time.

---

## 2.5 Lifecycle Model

### 2.5.1 States

```
 CANDIDATE ──► VALIDATED ──► ACTIVE ──┬──► SUPERSEDED
                                       ├──► EXPIRED
                                       ├──► SOFT_DELETED
                                       └──► QUARANTINED
```

| State | Meaning | Retrievable? | Cloud-Eligible? |
|---|---|---|---|
| CANDIDATE | Formed but not yet passed formation-boundary checks | No | No |
| VALIDATED | Passed formation checks, awaiting class/trust assignment or (where required) owner confirmation | No (internal only) | No |
| ACTIVE | Current, retrievable, may be treated as current truth for its class | Yes | Yes, per Section 1 rules |
| SUPERSEDED | Replaced by a newer ACTIVE memory of the same fact | Yes, as history only, never as current | No (unless already synced; new state, not re-promoted) |
| EXPIRED | Passed its retention class's natural end without being corrected | Historical only, where policy allows | No |
| SOFT_DELETED | Owner or policy-directed removal from normal operation | No (tombstoned per Section 1) | No — triggers Section 1 deletion mechanics |
| QUARANTINED | Flagged by a security or integrity concern | No | No — triggers Section 1 quarantine mechanics |

### 2.5.1a Entry / Exit Conditions Per State

| State | Entry Condition | Exit Condition |
|---|---|---|
| CANDIDATE | Raw input meets candidate eligibility criteria (§2.3) | Passes Scan #1 and class/trust assignment (→VALIDATED), or is never promoted (discarded) |
| VALIDATED | Passed Scan #1 | Class + trust + namespace fully assigned (→ACTIVE) |
| ACTIVE | Validation complete; no unresolved conflict | Superseded by a new fact, retention boundary reached, owner deletion, or integrity flag |
| SUPERSEDED | A newer ACTIVE memory replaced it on the same subject | Terminal for retrieval-as-current; may still move to SOFT_DELETED under retention/owner policy |
| EXPIRED | Retention-class boundary reached without renewal | Owner reconfirmation (→ACTIVE) or eventual SOFT_DELETED under policy |
| SOFT_DELETED | Owner request or policy-directed deletion from any prior state | Terminal, except explicit owner-approved restoration (re-enters as a new CANDIDATE) |
| QUARANTINED | Integrity/security concern detected from any prior state | Cleared review (returns to prior state) or converts to SOFT_DELETED if concern is confirmed |

### 2.5.2 Transition Rules

| Transition | Who/What May Cause It | Owner Approval | Reversible? | Audited? | Affects Sync? |
|---|---|---|---|---|---|
| CANDIDATE → VALIDATED | Formation-boundary check (§2.3) | No, unless identity-class (see §2.2) | N/A (candidate discarded, not reverted) | Yes | No (pre-durable) |
| VALIDATED → ACTIVE | Class/trust assignment completes | Per §2.2 per-class column | No | Yes | Triggers Section 1 promotion eligibility |
| ACTIVE → SUPERSEDED | New conflicting ACTIVE memory validated (§2.7) | No (automatic); owner escalation only on unresolved conflict | No (history preserved instead) | Yes | Yes — old value stops being sync-current |
| ACTIVE → EXPIRED | Retention class boundary reached (§2.6) without renewal/reconfirmation | No | Yes, on reconfirmation (re-activates) | Yes | Yes |
| ACTIVE/SUPERSEDED/EXPIRED → SOFT_DELETED | Owner request, or policy-directed deletion | Yes, always | No | Yes | Yes — invokes Section 1 tombstone/deletion |
| Any state → QUARANTINED | Integrity/security concern detected | No (automatic); owner notified | Yes, on cleared review | Yes | Yes — invokes Section 1 quarantine/egress controls |

**Forbidden transitions:** CANDIDATE or VALIDATED may never sync to cloud; SOFT_DELETED may never silently return to ACTIVE (only explicit owner-approved restoration, itself a new CANDIDATE flow); QUARANTINED may never be read normally while quarantined.

---

## 2.6 Retention Semantics

Per instruction, **no fixed numeric retention periods (e.g., 30/90/365 days) are adopted here** as architecture requirements. Instead, retention is defined as **classes**, with actual durations left as configurable policy:

| Retention Class | Applies To (typical) | Semantic Meaning |
|---|---|---|
| Ephemeral | Working/Session Memory | Discarded at session end; never durable |
| Short-Term | Episodic/Task Memory (in-progress) | Useful only while the task is active |
| Task-Bound | Episodic/Task Memory (completed) | Retained for the task's own defined window, then eligible for EXPIRED |
| Long-Term | Semantic, Profile Memory | Permanent-until-corrected; no natural expiry, only supersession |
| Project-Bound | Project Memory | Retained through project lifetime; EXPIRED (not deleted) on project close, restorable |

Section 1's "six months and beyond retrievable" requirement governs *storage durability*, not a mandated retention *duration* — a memory can be technically retrievable per Section 1's durability guarantee while still being semantically EXPIRED per Section 2's lifecycle (i.e., stored but marked historical). The two are independent axes.

Whether V8 ultimately assigns exact numeric values to each retention class is deferred to a configuration decision, made by the Owner, outside this document.

---

## 2.7 Supersession and Correction

Semantic conflict resolution is explicitly **not** last-write-wins, and is explicitly **not** the same mechanism as Section 1's writer-epoch/versioning (which orders *synchronization writes*, not *competing facts*).

**Model:**
1. When a new CANDIDATE conflicts with an existing ACTIVE memory in the same class + namespace + subject, it is evaluated as a potential **correction**, not a duplicate.
2. If the new memory carries trust level ≥ the existing ACTIVE memory's trust level, and the conflict is unambiguous (same subject, mutually exclusive values), the existing memory transitions ACTIVE → SUPERSEDED and the new one becomes ACTIVE.
3. If trust levels are ambiguous, or the conflict is not clearly mutually exclusive (e.g., could be two valid facts, like two addresses for different purposes), the system does **not** auto-resolve — it escalates to the Owner.
4. SUPERSEDED memories are preserved with full temporal validity metadata (when it was ACTIVE, when/why it was superseded, what replaced it) — never deleted as part of supersession.
5. Retrieval always prefers ACTIVE over SUPERSEDED for "current truth" queries, but SUPERSEDED remains available for "what did I previously say" / historical queries.

---

## 2.8 Namespace and Ownership Model

Reuses Section 1's existing access-policy architecture; no second authorization system is introduced.

| Namespace | Write Authority | Read Authority | Cross-Namespace? |
|---|---|---|---|
| Owner (global) | Owner directly, or agent on Owner's behalf with validation | Any agent, per access policy | N/A (root) |
| Project | Agents/Owner scoped to that project | Agents assigned to that project; Owner always | No, unless explicitly promoted to Owner namespace |
| Agent-scoped | The owning agent only | The owning agent; others per explicit share (§2.9) | No, by default |
| Task/Episodic | The executing agent, at task time | Owner; originating agent; others per read policy | No |
| Private/Local-Only | Owner only, on the originating device | Owner only; no agent read/write without explicit per-fact grant | No — this is the one namespace excluded from cross-device sync by definition, not just by current `cloud_memory_sync_enabled` setting |

**Audit of Private/Local-Only:** evaluated as appropriate to retain, distinct from `cloud_memory_sync_enabled=false` (a global, reversible Section-1 setting). Private/Local-Only is a **per-memory namespace choice** that stays local even if the Owner later enables cloud sync globally — e.g., a note the Owner never wants leaving the device regardless of future sync settings. This is a namespace-level (Section 2) decision layered on top of, not a replacement for, Section 1's sync-activation gate.

Deletion, cross-device, and cross-owner sharing mechanics remain governed entirely by Section 1's deletion-authorization boundary; Section 2 defines only which namespace a memory *belongs to*, not how its deletion is enforced.

---

## 2.9 Multi-Agent Memory

CyberGuardian remains single-owner. Multi-agent memory is **shared governed infrastructure**, not per-agent isolated databases.

- **Shared memory** = Owner or Project namespace memory, readable by any agent with policy access.
- **Agent-scoped memory** = namespace restriction (§2.8), not a separate memory engine.
- **Promotion to shared:** an agent may propose promoting an agent-scoped memory to Project or Owner namespace; this always requires explicit Owner confirmation (never automatic) — treated as a new CANDIDATE in the target namespace, not an in-place move.
- **Provenance:** every memory records which agent (or the Owner) originated it, regardless of namespace, for audit and trust evaluation.
- No new inter-agent bus, protocol, or per-agent database is introduced by this requirement; multi-agent access is an access-policy concern layered on the single existing memory system.

---

## 2.10 Retrieval Semantics and Lifecycle Interaction

| Lifecycle State | Retrievable for "current truth"? | Retrievable for "history"? |
|---|---|---|
| CANDIDATE | No | No |
| VALIDATED | No | No |
| ACTIVE | Yes | Yes |
| SUPERSEDED | No | Yes |
| EXPIRED | No (unless query is explicitly historical) | Yes, where policy allows |
| SOFT_DELETED | No | No (tombstoned per Section 1) |
| QUARANTINED | No | No |

Retrieval must combine lifecycle state with namespace access, trust level, and (where applicable) semantic/FTS5 relevance. A query for current state always filters to ACTIVE only; a query that is explicitly historical may also surface SUPERSEDED/EXPIRED with clear labeling of their non-current status.

This section reuses, and does not redefine, Section 1's OPERATIONAL_READ boundary: memory retrieval never substitutes for a live-system-state read.

---

## 2.11 Memory vs. RAG vs. Live State vs. Trajectory

| Domain | What it holds | Eligible as answer source when… |
|---|---|---|
| **Memory** (this section) | Owner/task/project/episodic/semantic state | The question is about the Owner's own facts, preferences, project state, or history |
| **RAG / Knowledge Domain** | External knowledge/document corpus | The question is a general knowledge or reference lookup |
| **Live System State** | Current external/system status | The question asks "what is happening right now" / current operational state — memory is never an acceptable substitute here |
| **Trajectory/Evidence** | Execution/audit history of actions taken | The question is about what CyberGuardian itself did and why |

These four domains are Section 1 boundaries; Section 2 does not redefine them, only clarifies which memory classes map into the "Memory" domain (§2.2) and confirms none of the other three domains are memory classes.

---

## 2.12 Anti-Hallucination Requirements

- Model-generated claims are **never** auto-promoted to durable memory; they may only produce a CANDIDATE requiring formation-boundary validation (§2.3), and hypothesis-trust content (PROVISIONAL) is never treated as ACTIVE.
- EXPIRED or SUPERSEDED memory must never be presented to the Owner as current fact; retrieval must carry lifecycle-state labeling through to generation.
- A SUPERSEDED memory must never be preferred over its replacing ACTIVE memory in a current-truth query, even if the SUPERSEDED record has higher raw relevance score, more detail, or an older/more-familiar phrasing — lifecycle state outranks relevance ranking for current-truth queries (§2.10).
- Missing memory must be reported as NOT_FOUND (Section 1 grounding state), never invented.
- Inaccessible memory (namespace-denied, quarantined) must be reported as UNAVAILABLE, never silently omitted as if it didn't exist, and never fabricated.
- This reuses, rather than redefines, Section 1's three grounding states (GROUNDED/NOT_FOUND/UNAVAILABLE).

---

## 2.13 No-Duplicate-Architecture Compliance

| Check | Result |
|---|---|
| Second lifecycle engine introduced? | No — one lifecycle model defined here, applies uniformly across classes |
| Second memory service introduced? | No |
| Second authorization system introduced? | No — reuses Section 1 access-policy/namespace model |
| Second synchronization mechanism introduced? | No — sync mechanics remain entirely Section 1's |
| Second deletion system introduced? | No — Section 2 only triggers Section 1's existing deletion/tombstone mechanics |
| Second provenance system introduced? | No — provenance is a field on the existing memory record, not a new subsystem |
| Second grounding system introduced? | No — reuses Section 1's GROUNDED/NOT_FOUND/UNAVAILABLE |
| Execution authority granted to memory? | No — explicitly forbidden in §2.4 and §2.14 |

---

## 2.14 Security and Execution-Authority Invariants

- No memory type, trust level, or lifecycle state may create, imply, or substitute for an `ExecutionGrant`.
- No memory may bypass `PolicyAggregator` or `ExecutionGate`.
- Memory is informational/stateful infrastructure only; it cannot become an authority mechanism.
- QUARANTINED memory must never be surfaced to any retrieval path, including agent-internal reasoning, until explicitly cleared.
- Formation-boundary Scan #1 and promotion-boundary Scan #2 (both Section 1) remain the sole security gates for durability and cloud eligibility; Section 2 introduces no parallel scan.

---

## 2.15 ADRs

**ADR-S2-01: Working Memory and Short-Term/Conversational Memory are merged into a single "Working/Session Memory" class.**
Rationale: both are non-durable, session-scoped, and share identical lifecycle (exist → discarded); maintaining them as separate classes would create two non-durable engines with no architectural distinction.

**ADR-S2-02: Semantic trust levels are renamed from the draft AUTHORITATIVE/GROUNDED/CONVERSATIONAL/HYPOTHESIS to OWNER_STATED/SYSTEM_VERIFIED/AGENT_OBSERVED/PROVISIONAL.**
Rationale: "GROUNDED" collides with Section 1's retrieval-grounding state of the same name, which describes a different concept (answer-grounding, not memory-trust); reusing the term would conflate two distinct semantics.

**ADR-S2-03: Retention is defined as classes, not fixed numeric periods.**
Rationale: per instruction, prior externally-sourced numeric values (7–30 days, 90 days, 1 year) are not independently justified in this document and must not be adopted as fixed policy; exact durations are deferred to Owner-approved configuration.

**ADR-S2-04: Agent-Scoped Memory is modeled as a namespace attribute, not an independent memory class.**
Rationale: an agent-scoped fact is still semantically an Episodic, Semantic, or Project memory; treating "agent-scoped" as a seventh class would duplicate the taxonomy across an orthogonal axis (namespace) rather than a distinct purpose axis (class).

---

## 2.16 Section 2 Acceptance / Testing Requirements

Acceptance tests must verify, at minimum:
1. A CANDIDATE that fails Scan #1 never reaches ACTIVE or is retrievable.
2. No PROVISIONAL-trust or CANDIDATE/VALIDATED-state memory is ever returned as "current truth" in retrieval.
3. A conflicting new fact triggers SUPERSEDED transition on the old fact, with both states preserved and queryable by history-scoped retrieval.
4. An ambiguous conflict (per §2.7 rule 3) escalates to the Owner rather than auto-resolving.
5. SOFT_DELETED and QUARANTINED memory are unreachable through every retrieval path, including agent-internal reasoning paths.
6. No test path allows a memory record, at any trust level or lifecycle state, to produce or substitute for an `ExecutionGrant`.
7. Cross-namespace read attempts without policy grant are denied and logged, not silently filtered.
8. EXPIRED memory is retrievable only via explicitly historical queries, never presented as current.
9. Promotion of agent-scoped memory to a shared namespace never occurs without an explicit, logged Owner confirmation.
10. Cloud-sync eligibility for any memory strictly follows Section 1's promotion gate; no lifecycle transition in Section 2 bypasses it.

---

## 2.17 Open Dependencies for Owner Review

- **Not independently changed, flagged only:** The full Section 1 document body was not separately available to audit verbatim; this section was built against the summarized decision list. Recommend a follow-up verbatim cross-check of Section 2 against the full Section 1 text before final sign-off.
- **Conformance review needed:** `memory_service.py` and `cache_manager.py` (Volume 6, Steps 18–21) predate this taxonomy and are not yet confirmed to implement the class/lifecycle/trust model defined here (§2.1.1). This is a requirements-to-code gap check, not a Section 2 authoring gap, but must be closed before implementation begins.
- Whether V8 assigns exact numeric retention durations per class (§2.6) is an open Owner decision, deferred by design.
- Whether a numeric confidence-scoring model is wanted for candidate promotion (§2.3) is an open Owner decision, not assumed here.
- Whether Private/Local-Only (§2.8) needs its own distinct enforcement flag beyond namespace tagging, or can be enforced purely through existing access-policy + `cloud_memory_sync_enabled` interaction, is an open implementation-design question, not resolved by this requirements section.

---

## 2.18 Final Section 2 Decision

Section 2 defines a single, coherent memory taxonomy (5 durable classes + 1 non-durable), a single lifecycle model (7 states), explicit trust semantics distinct from Section 1's grounding states, class-based (not fixed-duration) retention, a non-last-write-wins supersession model, a reused namespace/ownership model, and a compliance mapping confirming no second architecture, service, or authority system is introduced. No execution authority is granted to any memory type at any state or trust level.

**SECTION 2 STATUS: REQUIREMENTS COMPLETE**, subject to the two open Owner decisions and one verbatim cross-check noted in §2.17.
