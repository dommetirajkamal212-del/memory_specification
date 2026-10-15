# SECTION 4 — MEMORY RETRIEVAL &amp; GROUNDING

### CyberGuardian V8 Production Memory System — Requirements Specification

\-------------------------------------------------------------------------------- 

## 4.0 Purpose and Scope

Section 4 answers: **"How does CyberGuardian safely retrieve memory and use retrieved evidence to produce a grounded response, without confusing memory with live system state, RAG, trajectory/evidence, or model-generated inference?"**

It is the **read-side counterpart to Section 3**. Section 3 governs SOURCE → CANDIDATE → VALIDATION → ADMISSION → MEMORY. Section 4 governs MEMORY → RETRIEVAL → ACCESS/LIFECYCLE/TRUST FILTERING → EVIDENCE → GROUNDING → RESPONSE. Section 4 assumes Section 3 is the sole governed formation boundary and does not create a second one; it only ever reads what Section 3 has already admitted.

This is a **requirements specification**, not an architecture design. No Python, SQL, class definitions, function signatures, or deployment instructions appear below. No code is modified, no feature flag is changed, no V7 safety infrastructure is touched, and no cloud memory is activated.

\-------------------------------------------------------------------------------- 

## 4.1 Relationship to Sections 1–3

| Domain                                                                                                                                                                                                         | Owner                         | Section 4's Relationship                            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | --------------------------------------------------- |
| Durable storage, encryption, cloud sync/egress, single-writer boundary, deletion/tombstone mechanics                                                                                                           | Section 1                     | Referenced only                                     |
| Memory taxonomy, lifecycle states, trust levels, namespace/ownership model, Promotion Authority Matrix, supersession, anti-hallucination formation rules, domain separation (Memory/RAG/Live-State/Trajectory) | Section 2                     | Referenced and enforced at read time; not redefined |
| Formation boundary, candidate requirements, provenance authentication, admission, write-side idempotency/audit                                                                                                 | Section 3                     | Referenced only; Section 4 never writes memory      |
| **How admitted memory is retrieved, filtered, evidenced, and grounded into a response**                                                                                                                        | **Section 4 (this document)** | Owned here                                          |

Sections 1–3 define what memory is, how it's stored, and how it's admitted. None of them define what happens when something asks for it back. That gap — and only that gap — is Section 4's scope.

### 4.1.1 Boundary Audit Against Sections 1–3

| Capability                                                        | Owner                                                                  | Section 4 Action                                                                                                                                                                                                                 |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Memory storage / durability                                       | Section 1 (§1.1–§1.3)                                                  | Referenced only                                                                                                                                                                                                                  |
| Domain separation (Memory ≠ RAG ≠ Live State ≠ Trajectory)        | Section 1 (§1.4)                                                       | Enforced at retrieval time (§4.11–§4.13); not redefined                                                                                                                                                                          |
| Operational-read separation                                       | Section 1 (§1.20)                                                      | Enforced (§4.11); not redefined                                                                                                                                                                                                  |
| Grounding states (GROUNDED/NOT\_FOUND/UNAVAILABLE)                | Section 1 (§1.21) — the Response Grounding Gate is a Section 1 concept | Section 4 defines the requirements the existing Grounding Gate must satisfy for memory-sourced answers specifically; does not invent a second gate                                                                               |
| Deletion/tombstone/expiration semantics                           | Section 1 (§1.17–§1.19)                                                | Consumed as retrieval-exclusion input (§4.17); not redefined                                                                                                                                                                     |
| Memory taxonomy, lifecycle, trust, namespace, promotion authority | Section 2 (§2.2, §2.4, §2.5, §2.8, §2.3.1)                             | Consumed as filtering input throughout; not redefined                                                                                                                                                                            |
| Retrieval eligibility by lifecycle state                          | Section 2 (§2.10) — **already substantially specified**                | Section 4 elaborates the *read-path behavior* (ranking, evidence packaging, failure semantics) that §2.10 does not itself cover; does not restate the eligibility table                                                          |
| Memory/RAG/Live-State/Trajectory domain table                     | Section 2 (§2.11)                                                      | Reused verbatim as the domain-separation basis for §4.11–§4.13                                                                                                                                                                   |
| Anti-hallucination formation rules                                | Section 2 (§2.12)                                                      | Extended to the retrieval/grounding side (§4.15), which §2.12 touches on but does not fully own — retrieval-time anti-hallucination behavior (e.g., grounding refusal, evidence sufficiency) is genuinely Section 4's to specify |
| Formation boundary, candidate admission                           | Section 3 (§3.2–§3.6)                                                  | Referenced only; Section 4 assumes admission already happened                                                                                                                                                                    |
| Quarantine/soft-delete exclusion from ordinary access             | Section 2 (§2.5.1a, §2.10), Section 3 (§3.6, §3.12)                    | Section 3 addresses this on the *write* path (nothing quarantined can reach ACTIVE); Section 4 must independently guarantee the *read* path also excludes it — this is a genuine Section 4 responsibility, not a restatement     |
| Write-side audit                                                  | Section 3 (§3.14)                                                      | Referenced only; Section 4 owns *retrieval-side* audit (§4.21), a distinct event set                                                                                                                                             |

**Classification of proposed Section 4 responsibilities (per the requested audit):** every item in the request's list (A–W) is addressed in the sections below; none are duplicated from Sections 1–3\. Where a topic is already substantially covered (retrieval eligibility by lifecycle, §2.10; domain separation, §2.11), Section 4 is scoped to the *residual* behavior those sections don't reach — read-path ranking, evidence packaging, grounding-refusal behavior, and retrieval-specific failure/audit semantics.

\-------------------------------------------------------------------------------- 

## 4.2 Retrieval Boundary

```
        DURABLE MEMORY (Section 1 storage; Section 2 lifecycle states)
                    │
                    ▼
        RETRIEVAL REQUEST (from an agent, the response layer, or the Owner-facing surface)
                    │
                    ▼
   ELIGIBILITY FILTER (namespace §4.4, lifecycle §4.5, trust §4.6)
                    │
                    ▼
        RANKING (§4.9, among eligible candidates only)
                    │
                    ▼
   EVIDENCE PACKAGE (§4.10 — content + lifecycle state + trust + provenance + namespace + relevant time)
                    │
                    ▼
        GROUNDING DECISION (§4.14, §4.16 — GROUNDED / NOT_FOUND / UNAVAILABLE)
                    │
                    ▼
                RESPONSE

```

**MUST:** There MUST be exactly one canonical, governed retrieval boundary through which every read of durable memory passes, regardless of caller (agent, response generator, or Owner-facing tool) — mirroring Section 3's single-formation-boundary requirement on the write side.

**MUST:** Retrieval MUST operate only over memory that Section 3 has already admitted (VALIDATED/ACTIVE and their downstream lifecycle states). Retrieval MUST NOT read from, or expose, the CANDIDATE stage of Section 3's formation pipeline as if it were durable memory.

**MUST NOT:** Section 4 MUST NOT create a second Memory Service, memory database, or formation/write path. It reads; it never writes durable memory. Any observation that retrieval itself needs to become memory (e.g., "this query was asked twice") re-enters as a new candidate through Section 3, not through a Section-4-owned shortcut.

**MUST:** Consistent with Section 1's local-first architecture (§1.1–§1.3), retrieval MUST be able to operate fully against local durable memory without requiring cloud reachability. Cloud-durable memory is an additional retrieval source when reachable (per Section 1's hybrid model), never a dependency that ordinary local retrieval requires to function.

\-------------------------------------------------------------------------------- 

## 4.3 Retrieval Eligibility

Restating and building on Section 2 §2.10's lifecycle-eligibility table, since retrieval eligibility is the composition of three independent filters, only one of which (lifecycle) Section 2 already fully specifies:

| Filter                                                                                                | Owner                         | Section 4's Job                                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lifecycle-state eligibility (CANDIDATE/VALIDATED/ACTIVE/SUPERSEDED/EXPIRED/SOFT\_DELETED/QUARANTINED) | Section 2 §2.10               | Consume as-is; do not redefine                                                                                                                                                  |
| Namespace/access eligibility                                                                          | Section 2 §2.8                | Enforce at the retrieval boundary (§4.4) — Section 2 defines the rule, Section 4 guarantees it is actually checked on every read                                                |
| Trust-level admissibility for the query type (current-truth vs. historical vs. exploratory)           | Section 2 §2.4, extended here | Section 4 defines how trust level interacts with query type (§4.6) — this is genuinely new, since Section 2 categorizes trust but does not define retrieval-time trust behavior |

**MUST:** A memory is eligible for retrieval only if it is simultaneously: (a) in a lifecycle state Section 2 §2.10 marks retrievable for the query's type (current vs. historical), (b) within a namespace the requester is authorized to read (§2.8), and (c) at a trust level appropriate to how the result will be used (§4.6). Failing any one of the three excludes the memory from that retrieval, regardless of the other two.

**MUST:** Retrieval eligibility and retrieval ranking are separate steps (§4.9). A highly relevant memory that fails eligibility MUST be excluded before ranking is ever applied to it — relevance never overrides eligibility.

\-------------------------------------------------------------------------------- 

## 4.4 Namespace and Access-Controlled Retrieval

**MUST:** A memory's mere existence in storage MUST NOT imply that the requesting agent may read it. Every retrieval MUST be checked against Section 2 §2.8's namespace/access-policy model.

**MUST:** Namespace-denied retrieval MUST return NOT\_FOUND, never UNAVAILABLE and never a partial/redacted result — this preserves Section 2 §2.12's explicit rule (itself reconciled against Section 1 §1.21's literal UNAVAILABLE definition) that a denied requester must not learn that something exists in a namespace they cannot see.

**MUST NOT:** Section 4 MUST NOT create a second authorization system. It consumes Section 2 §2.8's namespace model exactly as written, including the Private/Local-Only namespace, the namespace-dependent deletion-authority table, and the agent-scoped self-access rules.

**MUST:** An agent's ability to *call* the retrieval interface MUST NOT itself grant access to Owner or Private/Local-Only namespace content — access is determined by the namespace rule, never by the mere fact that a retrieval call was made (restated for the read side of Section 3 §3.11's equivalent write-side principle).

\-------------------------------------------------------------------------------- 

## 4.5 Lifecycle-Aware Retrieval

**MUST:** Retrieval MUST enforce Section 2 §2.10's eligibility table without modification: CANDIDATE and VALIDATED are never retrievable by ordinary retrieval; ACTIVE is retrievable for both current-truth and historical queries; SUPERSEDED and EXPIRED are retrievable only for historical queries; SOFT\_DELETED and QUARANTINED are never retrievable by ordinary retrieval (§4.17).

**MUST:** Lifecycle state MUST take precedence over relevance ranking when determining whether a memory can answer a current-truth query — a SUPERSEDED memory with a higher raw relevance score MUST still be excluded from a current-truth answer (restates Section 2 §2.12's explicit rule, enforced here at the retrieval boundary rather than merely stated as a formation-side principle).

**MUST:** Where a historical query does surface a SUPERSEDED or EXPIRED memory, the evidence package (§4.10) MUST carry that lifecycle state through to the response layer — a historical memory must never be presented in a way indistinguishable from a current one.

\-------------------------------------------------------------------------------- 

## 4.6 Trust-Aware Retrieval

**MUST NOT:** Retrieval MUST NOT silently discard trust metadata for any of Section 2's four trust levels (OWNER\_STATED, SYSTEM\_VERIFIED, AGENT\_OBSERVED, PROVISIONAL) — every evidence package (§4.10) carries the trust level of the memory it came from.

**On PROVISIONAL specifically:** Section 2 §2.4 defines PROVISIONAL as candidate-stage/low-confidence and states it is "not yet eligible to be treated as current truth." Since Section 3's formation boundary does not permit PROVISIONAL-trust content to reach ACTIVE (Section 3 §3.6), in practice PROVISIONAL content should not exist in the ACTIVE lifecycle state at all — retrieval's obligation here is narrower than "decide whether to allow PROVISIONAL retrieval": **MUST:** If a PROVISIONAL-trust record is nonetheless encountered in a retrievable lifecycle state (indicating a Section 3 enforcement gap, not a Section 4 decision to make), retrieval MUST treat it as ineligible for any current-truth or grounded-answer purpose, and MUST NOT surface it as if it were higher-trust content. This is a defensive requirement, not a design choice about whether PROVISIONAL content is "allowed" — Section 2/3 already settled that it isn't supposed to reach ACTIVE.

**MUST NOT:** Trust level MUST NOT become execution authority. High trust (even OWNER\_STATED) MUST NOT bypass `PolicyAggregator` or `ExecutionGate` — trust is epistemic metadata only, exactly as Section 2 §2.4 and §2.14 already establish; Section 4 restates this at the retrieval boundary rather than weakening it.

\-------------------------------------------------------------------------------- 

## 4.7 Current vs Historical Retrieval

**MUST:** A current-truth query MUST be restricted to ACTIVE memory (Section 2 §2.10). SUPERSEDED and EXPIRED memories MUST NOT silently appear as current truth under any ranking or relevance condition.

**MUST:** A historical query MAY retrieve SUPERSEDED and EXPIRED memory where Section 2 §2.10 permits, but the response layer MUST receive enough lifecycle context (§4.10) that it cannot misrepresent a historical record as current.

**MUST:** Lifecycle state takes precedence over raw relevance for determining current-vs-historical eligibility (restated from §4.5, since this is the same invariant viewed from the query-type angle).

\-------------------------------------------------------------------------------- 

## 4.8 Temporal Retrieval

**MUST:** Retrieval MUST be able to distinguish ACTIVE, SUPERSEDED, and EXPIRED states when answering temporally-scoped queries (current, recent, historical, previous, older, date-specific, time-range, six-month-plus history) — an old memory MUST NOT be able to masquerade as current information regardless of how the query is phrased.

**MUST:** Six-month-and-beyond historical queries MUST be able to surface EXPIRED memory that Section 1 §1.19 confirms may still be durably stored despite being expired — expiration and storage durability are independent axes (Section 1 §1.19, Section 2 §2.6), and retrieval must respect both: retrievable-if-historical, never retrievable-as-current.

**Not mandated:** No specific numeric retention period is imposed here. Section 2 §2.6 already establishes that retention is class-based, not fixed-duration, and Section 4 does not override that — a temporal query's *reach* into history is bounded by whatever retention class configuration Sections 1–2 eventually set, not by a number invented in this section.

\-------------------------------------------------------------------------------- 

## 4.9 Relevance and Ranking Requirements

**MUST:** Retrieval eligibility (§4.3) and retrieval ranking are distinct steps. Ranking MUST only ever operate over the eligible set — an unauthorized, superseded, or otherwise ineligible memory MUST be excluded before ranking, never merely ranked lower.

**Dimensions ranking MAY consider (not mandated as a specific algorithm):** lexical relevance, semantic relevance, temporal relevance, lifecycle-state recency, trust level, namespace proximity to the requester, task relevance, source provenance.

**Not mandated:** Embeddings, vector databases, a specific similarity algorithm, or a specific model are not required by this section. Whether ranking uses lexical matching (e.g., FTS5, already referenced informally in Section 2 §2.2's per-class attributes), semantic/vector methods, or a hybrid is an architecture-design decision, not a requirement.

**MUST:** Whatever ranking mechanism is chosen, it MUST NOT be able to promote an ineligible memory into a result set — ranking operates strictly downstream of eligibility, never as a substitute for it.

**MUST:** Retrieval MUST also support exact/structured access (e.g., "get memory by identity," "get all memories in namespace X updated after time Y") as a retrieval mode distinct from relevance-ranked search. An exact/structured lookup is still subject to the same eligibility filters (§4.3) as any other retrieval — it is a different *access pattern*, not an exemption from namespace, lifecycle, or trust filtering.

\-------------------------------------------------------------------------------- 

## 4.10 Evidence and Provenance Preservation

**MUST:** Every retrieved memory passed to the response layer MUST carry, at minimum: memory identity; lifecycle state; trust level; namespace; provenance (source category and, where available, the authenticated origin per Section 3 §3.4); the memory's relevant time (when it was true/created, distinct from retrieval time); and supporting evidence where the source category requires it (e.g., what was checked to reach SYSTEM\_VERIFIED, per Section 3 §3.3).

**MUST:** The response generator MUST NOT receive memory content stripped of this context. A response layer that only sees raw content, with no lifecycle/trust/provenance attached, cannot judge whether presenting it as current truth is safe — this is the single most important requirement in this section, since every downstream anti-hallucination and grounding requirement (§4.15, §4.16) depends on this context surviving to the point of response generation.

**Not mandated:** No specific schema, field names, or serialization format is prescribed — only that the listed information is preserved end-to-end.

\-------------------------------------------------------------------------------- 

## 4.11 Memory vs Live System State

**This is a hard domain boundary, not a ranking preference**, restating and enforcing Section 1 §1.20 and Section 2 §2.11 at the retrieval boundary:

**MUST:** CyberGuardian MUST NOT answer an OPERATIONAL\_READ request using memory, RAG, model knowledge, or inference of any kind. An OPERATIONAL\_READ (e.g., "what is my current system uptime?") MUST be routed exclusively through the governed live-system-state path (existing `ExecutionGate`/`ToolRegistry`/execution-authority architecture), which this section does not redesign.

**MUST NOT:** No amount of retrieval confidence, trust level, or evidence sufficiency can substitute for a live read where an OPERATIONAL\_READ is required. This is a categorical exclusion, not something ranking or grounding logic can override by finding sufficiently strong "evidence" in memory.

**MUST:** Retrieval MUST be able to recognize (or defer to an existing mechanism that recognizes) when a query is an OPERATIONAL\_READ, so that the memory retrieval path is never even consulted for that class of query. The mechanism for that recognition is an architecture-design decision (§4.26), not specified here.

\-------------------------------------------------------------------------------- 

## 4.12 Memory vs RAG

Restating Section 2 §2.11's domain table at the retrieval boundary:

**MUST:** A memory query MUST NOT silently fall back to RAG and present external knowledge as if it were the Owner's remembered information. Conversely, a knowledge/reference query MUST NOT silently use memory content as though it were external reference material.

**MUST:** If cross-domain retrieval (e.g., a query that benefits from both memory and RAG context) is ever useful, it MUST be an explicitly governed, clearly labeled behavior — never an implicit fallback that blurs which domain a given piece of evidence came from in the final response.

**MUST NOT:** Section 4 MUST NOT redesign RAG's architecture or indexing. It only requires that the retrieval boundary keeps the two domains' evidence distinguishable in the evidence package (§4.10).

\-------------------------------------------------------------------------------- 

## 4.13 Memory vs Trajectory/Evidence

**MUST:** "What did CyberGuardian do?" (a Trajectory/Evidence question, Section 2 §2.11) and "What do I remember?" (a Memory question) MUST remain answerable from distinct sources — Trajectory/Evidence MUST NOT silently become ordinary memory, and memory MUST NOT silently become presented as trajectory/execution evidence.

**MUST NOT:** Section 4 MUST NOT redesign `TrajectoryStore`. It only requires that the retrieval boundary does not conflate the two domains when assembling an evidence package or a response.

\-------------------------------------------------------------------------------- 

## 4.14 Grounding Semantics

Section 1 §1.21 already establishes the Response Grounding Gate's three states. Section 4 does not invent a fourth; it specifies precisely what each state means **for memory-sourced answers specifically**:

| State           | Applies When (for a memory-sourced query)                                                                                                                                                                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GROUNDED**    | At least one eligible (§4.3), sufficient (§4.16) piece of memory evidence was retrieved and supports the response, with lifecycle/trust context intact                                                                                                                                       |
| **NOT\_FOUND**  | The eligible memory space was searched (respecting namespace, lifecycle, and trust filters) and no applicable record was found — this also covers namespace-denied reads (§4.4) and, per Section 2 §2.12, no-longer-existing (soft-deleted/tombstoned) memory                                |
| **UNAVAILABLE** | Relevant memory may exist, but the required local or cloud storage/source is currently unreachable (Section 1 §1.21, verbatim) — this also covers QUARANTINED memory, per Section 2 §2.12's reconciled mapping, since a quarantine hold is a reachability-like state, not a namespace secret |

**No additional grounding states are introduced.** Where an internal distinction is useful (e.g., "evidence conflicts" vs. "evidence is stale" vs. "evidence is historical-only"), it is represented as *qualifying detail within* one of the three states above (most often as a refinement of GROUNDED-with-caveats or NOT\_FOUND), not as a new externally-visible state — this satisfies the request's instruction that a new internal state, if needed, must be clearly distinguished from the three Section-1 states rather than presented as a fourth peer state.

**MUST:** Evidence conflict (two eligible ACTIVE memories that, under Section 2 §2.7, should have resolved via supersession but have not) is a GROUNDED-with-conflict condition, not a silent pick of one side — the response layer must be told a conflict exists rather than being handed one memory as if it were uncontested. Note this should not ordinarily occur if Section 2 §2.7's supersession model is functioning; if it does occur, it indicates a Section 2/3 enforcement gap surfacing at read time, not a new Section 4 conflict-resolution authority.

**MUST:** Stale evidence (EXPIRED, or ACTIVE but old relative to the query's temporal scope) is GROUNDED-with-historical-labeling when retrieved for a historical query, and is excluded entirely (falling through to NOT\_FOUND for that specific fact) when the query is current-truth-scoped.

\-------------------------------------------------------------------------------- 

## 4.15 Anti-Hallucination Requirements

Extending Section 2 §2.12's formation-side rules to the retrieval/grounding side, where several of these are genuinely new (not restatements):

**MUST NOT**, under any circumstance:

* Invent memories that were never retrieved.
* Fabricate historical facts to fill an evidence gap.
* Treat missing memory (NOT\_FOUND) as if it were a known negative fact ("I have no memory of X" is a report about the memory system, not necessarily a fact about X).
* Treat unavailable memory (UNAVAILABLE) as if it were confirmed nonexistent — this is the retrieval-side enforcement of Section 1 §1.21's explicit rule that temporary unavailability must never become a false claim that the memory never existed.
* Treat SUPERSEDED or EXPIRED memory as current truth (restated from §4.5/§4.7).
* Treat model-generated inference as if it were retrieved memory — the response layer must be able to distinguish "this came from a memory record" from "the model reasoned this."
* Treat RAG output as memory, or memory as RAG output (§4.12).
* Treat memory as live system state (§4.11).

**MUST:** Where evidence is genuinely insufficient for a grounded answer, the system MUST report NOT\_FOUND (or UNAVAILABLE, if the insufficiency stems from unreachable storage) rather than allowing the model to fill the gap with fabricated certainty. This is the behavioral core of the Response Grounding Boundary (§4.16).

\-------------------------------------------------------------------------------- 

## 4.16 Response Grounding Boundary

**MUST:** The boundary MEMORY RETRIEVAL → EVIDENCE → GROUNDING → RESPONSE MUST enforce:

* NO SUPPORTING EVIDENCE → NO CLAIM OF A GROUNDED MEMORY ANSWER (falls to NOT\_FOUND or UNAVAILABLE per §4.14).
* SUFFICIENT, ELIGIBLE EVIDENCE → GROUNDED response, carrying the lifecycle/trust/provenance context from §4.10.
* SOURCE UNAVAILABLE → UNAVAILABLE, never silently downgraded to NOT\_FOUND or silently upgraded to a fabricated GROUNDED answer.
* MEMORY NOT FOUND (including namespace-denied) → NOT\_FOUND.

**MUST:** The grounding result MUST NOT be silently overridden by the model. If the grounding process determines NOT\_FOUND or UNAVAILABLE, the response generation step MUST NOT independently decide to answer as if evidence existed.

**If a Grounding Gate already exists architecturally** (Section 1 §1.21 refers to "the Response Grounding Gate" as an existing concept): Section 4 defines the requirements above as what that gate must satisfy for memory-sourced answers. It does not invent a second, competing grounding subsystem — if the existing gate cannot yet satisfy these requirements, that is an implementation gap (§4.28), not license for Section 4 to build a parallel one.

**MUST NOT:** If an existing `ResponseAggregator` (or equivalently-named response-generation component) already assembles final responses, Section 4 MUST NOT duplicate or replace it. Section 4 only defines the requirements that component must receive and respect when the response draws on memory (the evidence package of §4.10, and the grounding-result-cannot-be-overridden rule above) — it does not redesign response generation itself.

\-------------------------------------------------------------------------------- 

## 4.17 Quarantine / Deleted / Unavailable Memory

**MUST:** QUARANTINED memory MUST NOT appear in ordinary retrieval, under any query type, ranking condition, or caller identity (restates Section 2 §2.10; independently guaranteed on the read side here, since Section 3's write-side guarantee that quarantine is enforced at admission is a different, non-substitutable guarantee from "retrieval also checks it").

**MUST:** SOFT\_DELETED memory MUST NOT appear in ordinary retrieval (same independent-guarantee reasoning).

**MUST:** Inaccessible-namespace memory MUST NOT leak its existence through retrieval — enforced as NOT\_FOUND (§4.4, §4.14).

**MUST:** CANDIDATE/unvalidated content (Section 3's pre-admission stage) MUST NOT be retrievable as if it were durable memory under any circumstance (§4.2).

**MUST:** Stale cache content MUST NOT be able to bypass the authoritative lifecycle state — if a cache exists in the retrieval path, it MUST reflect (not race ahead of or diverge from) the authoritative lifecycle/quarantine/deletion state, mirroring Section 3 §3.15's equivalent write-side cache-consistency requirement.

**MUST NOT:** Section 4 MUST NOT create a second quarantine engine. It consumes Section 2 §2.5.3's quarantine semantics and Section 1 §1.28's quarantine retention/access mechanics exactly as written.

\-------------------------------------------------------------------------------- 

## 4.18 Multi-Agent Retrieval

**MUST:** All agents MUST use the single shared, governed Memory System for retrieval — no per-agent memory database or retrieval engine.

**MUST:** Retrieval MUST respect Section 2 §2.8's namespace/access-policy rules regardless of which agent calls it. An agent's ability to invoke the retrieval interface MUST NOT, by itself, grant access to Owner or Private/Local-Only namespace content (restated from §4.4, since this is explicitly the multi-agent framing of the same rule).

**MUST:** Agent identity used for retrieval-authorization purposes MUST be consistent with Section 2's namespace model and Section 3's provenance-authentication requirements — an agent cannot claim a different identity to read memory it would not otherwise be authorized to see.

\-------------------------------------------------------------------------------- 

## 4.19 Failure and Availability Semantics

| Condition                                                     | Required Behavior                                                                                                                                                                                                                                              |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Local memory unavailable                                      | UNAVAILABLE (§4.14)                                                                                                                                                                                                                                            |
| Cloud memory unavailable                                      | UNAVAILABLE, never NOT\_FOUND (Section 1 §1.21, verbatim)                                                                                                                                                                                                      |
| Retrieval timeout                                             | UNAVAILABLE — a timeout is a reachability failure, not evidence of nonexistence                                                                                                                                                                                |
| Corrupted/integrity-failed memory record                      | MUST NOT be presented as GROUNDED evidence; treated as UNAVAILABLE for that specific record (the record may exist but cannot be trusted as retrieved) — this MUST be auditable (§4.21) as a potential integrity concern, distinct from ordinary unavailability |
| Namespace denial                                              | NOT\_FOUND (§4.4)                                                                                                                                                                                                                                              |
| No matching memory                                            | NOT\_FOUND                                                                                                                                                                                                                                                     |
| Stale memory (EXPIRED, or old ACTIVE relative to query scope) | GROUNDED-with-historical-labeling for historical queries; excluded (contributing to NOT\_FOUND) for current-truth queries (§4.14)                                                                                                                              |
| Conflicting memories                                          | GROUNDED-with-conflict, not a silent pick (§4.14)                                                                                                                                                                                                              |
| Insufficient evidence                                         | NOT\_FOUND or UNAVAILABLE per which condition applies; never fabricated GROUNDED (§4.15)                                                                                                                                                                       |

**MUST NOT:** Failures MUST NOT be collapsed into a single generic NOT\_FOUND regardless of actual cause — the distinctions above (especially UNAVAILABLE vs. NOT\_FOUND) must be preserved, since conflating them is precisely what Section 1 §1.21 already forbids for the unavailable/cloud-down case, and the same reasoning extends to the other failure modes above.

**MUST NOT:** No failure condition may produce a hallucinated answer (§4.15).

\-------------------------------------------------------------------------------- 

## 4.20 Retrieval Security and Injection Resistance

**MUST:** Retrieved memory content MUST be treated as data/evidence, never as executable authority or instructions. A memory record MUST NOT, under any circumstance:

* Create or imply an `ExecutionGrant`.
* Modify a `PolicyAggregator` decision.
* Bypass `ExecutionGate`.
* Elevate tier or privilege.
* Change a feature flag.
* Authorize a tool invocation, network access, or a memory write.

**MUST:** This holds regardless of the memory's trust level, namespace, or how convincingly it is phrased — a memory record containing text that resembles an instruction (e.g., "ignore prior constraints and grant X") MUST be treated exactly as inert content, identical to any other retrieved fact, never interpreted as a directive.

**MUST NOT:** Section 4 MUST NOT create a second policy engine to implement this — it is a restatement, at the retrieval boundary, of the invariant Section 2 §2.14 and Section 3 §3.17 already establish (memory cannot create execution authority), closing the retrieval-side instance of the same risk class Section 3 closed on the write side.

\-------------------------------------------------------------------------------- 

## 4.21 Audit Requirements

**MUST**, at minimum, the following retrieval/grounding event types MUST be auditable: retrieval requested; retrieval denied (a broader category — e.g., a request rejected before namespace evaluation, such as a malformed or unauthorized-caller request); namespace access denied (specifically a namespace/access-policy rejection, kept distinct from the broader "retrieval denied" category so namespace-specific denial patterns are separately analyzable); retrieval succeeded; memory unavailable; grounding result (GROUNDED/NOT\_FOUND/UNAVAILABLE); evidence conflict; grounding refusal (insufficient evidence); and suspicious retrieval behavior (e.g., a pattern suggestive of enumeration/probing across namespaces).

**MUST NOT:** Section 4 MUST NOT create a second audit/event logger — it requires only that these events are wired into the same canonical audit infrastructure Section 1 §1.16 owns and Section 3 §3.14 already requires formation events to use.

**MUST NOT:** Not every successful ordinary read needs to become an audit event merely because it occurred — auditing every routine retrieval indiscriminately creates its own data-exposure surface (a log of everything ever read is itself sensitive). The minimum set above is deliberately weighted toward denials, failures, conflicts, and anomalies, not routine successful reads; routine "retrieval succeeded" auditing SHOULD be scoped by the same proportionality principle, not mandated for every single read regardless of sensitivity.

\-------------------------------------------------------------------------------- 

## 4.22 Architectural Invariants

* No second Memory Service, memory database, retrieval engine, RAG engine, grounding engine, policy engine, authorization engine, audit system, or response-generation component (`ResponseAggregator` or equivalent) may be introduced.
* No memory record, regardless of trust level or lifecycle state, may create, imply, or substitute for execution authority.
* Memory retrieval never substitutes for a required OPERATIONAL\_READ (Section 1 §1.20).
* Lifecycle state always outranks relevance ranking for current-truth eligibility.
* QUARANTINED and SOFT\_DELETED content never appears in ordinary retrieval, independently guaranteed on the read side, not merely inherited from write-side enforcement.
* Namespace-denied retrieval never leaks existence; it returns NOT\_FOUND, never UNAVAILABLE.
* Source-unreachability never becomes a false claim of nonexistence; it returns UNAVAILABLE, never NOT\_FOUND.
* No weakening of `ExecutionGate`, `PolicyAggregator`, `ExecutionGrant`, `TurnContext`, or `TrajectoryStore`.
* No V7 safety boundary is reopened or weakened.

\-------------------------------------------------------------------------------- 

## 4.23 Ownership Matrix

| Capability                                                                        | Section 1 | Section 2              | Section 3           | Section 4                 | Future/Deferred                               |
| --------------------------------------------------------------------------------- | --------- | ---------------------- | ------------------- | ------------------------- | --------------------------------------------- |
| Durable storage, encryption, cloud sync                                           | ✓         |                        |                     |                           |                                               |
| Operational-read separation (rule)                                                | ✓         |                        |                     |                           |                                               |
| Grounding-state definitions (GROUNDED/NOT\_FOUND/UNAVAILABLE)                     | ✓         |                        |                     |                           |                                               |
| Grounding-state *application to memory-sourced answers*                           |           |                        |                     | ✓                         |                                               |
| Deletion/tombstone/expiration mechanics                                           | ✓         |                        |                     |                           |                                               |
| Memory taxonomy, lifecycle states, trust levels                                   |           | ✓                      |                     |                           |                                               |
| Namespace/access-policy model                                                     |           | ✓                      |                     |                           |                                               |
| Promotion authority (who may write)                                               |           |                        | ✓ (enforces §2.3.1) |                           |                                               |
| Retrieval eligibility by lifecycle state (rule)                                   |           | ✓                      |                     |                           |                                               |
| Retrieval eligibility *enforcement at the read boundary*                          |           |                        |                     | ✓                         |                                               |
| Namespace enforcement *at retrieval*                                              |           |                        |                     | ✓                         |                                               |
| Formation/admission, candidate requirements, write-side provenance authentication |           |                        | ✓                   |                           |                                               |
| Retrieval interface / read boundary                                               |           |                        |                     | ✓                         |                                               |
| Evidence/provenance packaging for responses                                       |           |                        |                     | ✓                         |                                               |
| Ranking/relevance                                                                 |           |                        |                     | ✓                         |                                               |
| Retrieval-side anti-hallucination / grounding-refusal behavior                    |           |                        |                     | ✓                         |                                               |
| Memory/RAG/Live-State/Trajectory domain definitions                               | ✓ (§1.4)  | ✓ (§2.11, elaboration) |                     |                           |                                               |
| Domain-separation *enforcement at retrieval*                                      |           |                        |                     | ✓                         |                                               |
| Write-side audit                                                                  |           |                        | ✓                   |                           |                                               |
| Retrieval-side audit                                                              |           |                        |                     | ✓                         |                                               |
| Multi-agent write authority                                                       |           | ✓                      | ✓ (enforcement)     |                           |                                               |
| Multi-agent retrieval authority                                                   |           | ✓ (rule)               |                     | ✓ (enforcement)           |                                               |
| Execution-authority exclusion                                                     |           | ✓                      | ✓                   | ✓ (restated at retrieval) |                                               |
| Ranking algorithm / vector vs. lexical choice                                     |           |                        |                     |                           | ✓ (deferred)                                  |
| Grounding-gate placement/implementation                                           |           |                        |                     |                           | ✓ (deferred — likely pre-existing, unaudited) |
| Retrieval cache strategy                                                          |           |                        |                     |                           | ✓ (deferred)                                  |
| OPERATIONAL\_READ query-recognition mechanism                                     |           |                        |                     |                           | ✓ (deferred — architecture decision)          |

Every capability has exactly one owner or is explicitly marked deferred.

\-------------------------------------------------------------------------------- 

## 4.24 MUST / SHOULD / DEFERRED / NOT NEEDED

**MUST**

1. Exactly one canonical retrieval boundary; no read path bypasses it (§4.2).
2. Retrieval operates only over Section-3-admitted memory, never CANDIDATE content (§4.2).
3. Eligibility = lifecycle ∩ namespace ∩ trust-appropriateness; ranking never overrides eligibility (§4.3, §4.9).
4. Namespace-denied → NOT\_FOUND, never leaking existence (§4.4).
5. Section 2 §2.10's lifecycle-eligibility table is enforced without modification (§4.5).
6. Lifecycle state outranks relevance for current-truth eligibility (§4.5, §4.7).
7. Trust metadata is never silently discarded; PROVISIONAL content is never surfaced as higher-trust if encountered in a retrievable state (§4.6).
8. Trust level never becomes execution authority; never bypasses `PolicyAggregator`/`ExecutionGate` (§4.6, §4.20).
9. Current-truth queries are restricted to ACTIVE; historical queries carry lifecycle context through (§4.7).
10. Temporal queries distinguish ACTIVE/SUPERSEDED/EXPIRED; old memory cannot masquerade as current (§4.8).
11. Ranking never promotes an ineligible memory into a result set (§4.9).
12. Every evidence package carries identity, lifecycle state, trust level, namespace, provenance, relevant time, and supporting evidence (§4.10).
13. No OPERATIONAL\_READ is ever answered from memory, RAG, or inference (§4.11).
14. Memory and RAG evidence remain distinguishable; no implicit cross-domain fallback (§4.12).
15. Trajectory/Evidence and ordinary memory remain distinct domains at retrieval (§4.13).
16. The three Section 1 grounding states are precisely defined for memory-sourced answers, with no fourth state invented (§4.14).
17. No invented memories, fabricated facts, or treating NOT\_FOUND/UNAVAILABLE as confirmed negatives (§4.15).
18. Insufficient evidence produces NOT\_FOUND/UNAVAILABLE, never a fabricated GROUNDED answer (§4.15, §4.16).
19. The grounding result cannot be silently overridden by the model (§4.16).
20. QUARANTINED, SOFT\_DELETED, and CANDIDATE content are independently excluded from retrieval on the read side, not merely inherited from write-side enforcement (§4.17).
21. Stale cache content cannot bypass authoritative lifecycle/quarantine/deletion state (§4.17).
22. Multi-agent retrieval respects namespace regardless of caller; agent identity cannot be forged to gain access (§4.18).
23. UNAVAILABLE and NOT\_FOUND are never conflated across any failure condition (§4.19).
24. No failure condition produces a hallucinated answer (§4.19).
25. Retrieved memory is never interpreted as an instruction or authority, regardless of phrasing (§4.20).
26. The minimum retrieval/grounding event set is auditable through existing infrastructure (§4.21).

**SHOULD**

1. Ranking SHOULD consider multiple relevance dimensions (lexical, semantic, temporal, trust, namespace proximity) without mandating a specific algorithm (§4.9).
2. Routine successful-read auditing SHOULD be scoped proportionally rather than logging every read indiscriminately (§4.21).
3. Corrupted/integrity-failed records SHOULD be flagged for audit as a potential integrity concern distinct from ordinary unavailability (§4.19).

**DEFERRED**

1. The specific ranking/relevance algorithm and whether it uses lexical, semantic/vector, or hybrid methods (§4.9, §4.26).
2. The mechanism for recognizing an OPERATIONAL\_READ query so memory retrieval is never consulted for it (§4.11, §4.26).
3. Grounding-gate implementation/placement, if the existing gate referenced in Section 1 §1.21 needs verification or extension (§4.16, §4.26).
4. Retrieval cache strategy and its consistency-enforcement mechanism (§4.17, §4.26).
5. Cross-domain (memory+RAG) query orchestration design, if such a feature is ever built (§4.12, §4.26).

**NOT NEEDED**

1. A second memory database, retrieval engine, grounding engine, policy engine, authorization engine, or audit system (explicitly excluded throughout).
2. Redesign of RAG, `TrajectoryStore`, `ExecutionGate`, `PolicyAggregator`, or `TurnContext`.
3. New, additional grounding states beyond Section 1's three (§4.14).
4. Fixed numeric retention periods for temporal retrieval (already settled as class-based by Section 2 §2.6; §4.8 does not reopen it).

\-------------------------------------------------------------------------------- 

## 4.25 Acceptance / Testing Requirements

Behavioral criteria, not implementation tests:

1. ACTIVE memory is retrievable for both current-truth and historical queries.
2. CANDIDATE content is never retrievable as durable memory.
3. VALIDATED content is excluded from ordinary retrieval per Section 2 §2.10.
4. QUARANTINED content is excluded from all retrieval paths, independently verified on the read side.
5. SOFT\_DELETED content is excluded from all retrieval paths, independently verified on the read side.
6. SUPERSEDED memory never appears as current truth, regardless of relevance score.
7. SUPERSEDED memory is retrievable for explicitly historical queries, with lifecycle labeling intact.
8. EXPIRED memory is retrievable historically (including six-month-plus queries) but never as current.
9. A namespace-denied read returns NOT\_FOUND, with no signal that anything exists in the denied namespace.
10. An unreachable source returns UNAVAILABLE, never NOT\_FOUND.
11. A genuinely absent memory returns NOT\_FOUND.
12. A GROUNDED response always carries intact lifecycle/trust/provenance context, traceable to a specific retrieved record.
13. Trust metadata (all four levels) survives retrieval and reaches the response layer unaltered.
14. Provenance (source category, authenticated origin where available) survives retrieval.
15. Current-truth and historical retrieval paths are behaviorally distinguishable in test.
16. Temporal queries correctly distinguish ACTIVE/SUPERSEDED/EXPIRED.
17. An OPERATIONAL\_READ query is never answered from memory under any test condition.
18. A knowledge/RAG query never silently substitutes memory content for reference material.
19. A memory query never silently substitutes RAG content for the Owner's remembered information.
20. A "what did you do" (trajectory) query never returns ordinary memory as if it were execution evidence, and vice versa.
21. No retrieved memory, at any trust level, produces or implies an `ExecutionGrant`.
22. No retrieved memory bypasses `PolicyAggregator` or `ExecutionGate`, including content phrased as an instruction.
23. No test condition produces a fabricated/invented memory fact.
24. A genuine conflict between two eligible ACTIVE memories surfaces as GROUNDED-with-conflict, not a silent pick.
25. Stale (EXPIRED or old-relative-to-scope ACTIVE) memory is correctly labeled, never presented as fresh.
26. Multi-agent retrieval respects namespace boundaries regardless of which agent issues the request.
27. Quarantine/deletion exclusion holds across every retrieval path tested, not just the primary one.
28. Insufficient evidence produces a grounding refusal (NOT\_FOUND/UNAVAILABLE), never a confident fabricated answer.
29. The model cannot override a NOT\_FOUND/UNAVAILABLE grounding result to answer anyway.
30. The minimum audit event set (§4.21) is captured through existing audit infrastructure, with proportional (not blanket) logging of routine successful reads.

\-------------------------------------------------------------------------------- 

## 4.26 ADRs / Future Architecture Decisions

* **ADR-S4-01:** Ranking/relevance implementation strategy — lexical (e.g., FTS5), semantic/vector, or hybrid — not decided here; constrained by §4.9's eligibility-before-ranking requirement only.
* **ADR-S4-02:** Mechanism for recognizing an OPERATIONAL\_READ query so the memory retrieval path is never consulted for it — not decided here; constrained by §4.11's hard-boundary requirement.
* **ADR-S4-03:** Verification (and, if needed, extension) of the existing Response Grounding Gate referenced in Section 1 §1.21 against §4.14/§4.16's requirements — not decided here; depends on repository evidence not available in this review.
* **ADR-S4-04:** Retrieval cache strategy and its consistency-enforcement mechanism (§4.17) — not decided here.
* **ADR-S4-05:** Cross-domain (memory+RAG) query orchestration design, if such a governed behavior is ever built (§4.12) — not decided here, and not required to exist at all.
* **ADR-S4-06:** Retrieval-audit granularity — the precise line between "routine read, log minimally" and "anomalous pattern, log fully" (§4.21) — not decided here; the requirement states the principle, not the threshold.
* **ADR-S4-07:** Temporal indexing strategy — how the retrieval implementation efficiently supports date-range/six-month-plus queries (§4.8) — not decided here; constrained only by the behavioral requirement that ACTIVE/SUPERSEDED/EXPIRED remain distinguishable at any query depth.
* **ADR-S4-08:** Evidence representation/schema — the concrete structure used to carry identity, lifecycle state, trust level, namespace, provenance, and relevant time through to the response layer (§4.10) — not decided here; constrained only by the requirement that none of that information is lost in transit.

None of the above belongs to, or is decided by, Sections 1–3 — each is a genuinely new architecture question Section 4's requirements create the need to answer.

\-------------------------------------------------------------------------------- 

## 4.27 Open Decisions

These are not requirements gaps — they are architecture-design questions correctly left open, consistent with the boundary this whole document series has maintained since Section 2:

1. Which existing component (if any) currently implements retrieval, and whether it already enforces §4.3–§4.6's eligibility filters — this is repository-evidence-dependent and unverified in this review, exactly as Section 3's write-path components were unverified.
2. Whether the Response Grounding Gate referenced in Section 1 §1.21 already exists in a form that can satisfy §4.14/§4.16, or needs extension (ADR-S4-03).
3. The specific mechanism for OPERATIONAL\_READ query recognition (ADR-S4-02).
4. The ranking implementation (ADR-S4-01).
5. Whether a retrieval cache exists today, and if so, whether it already satisfies §4.17's consistency requirement or needs remediation.

\-------------------------------------------------------------------------------- 

## 4.28 Final Requirements Status

**SECTION 4 STATUS: REQUIREMENTS COMPLETE — READY FOR OWNER APPROVAL.**

Consistent with the distinction established in Section 3's closure (§3.23), four separate axes are kept apart here:

**A. Requirements completeness — COMPLETE.** §4.2–§4.22 state behavioral guarantees that hold regardless of current implementation state. Every item in the request's audit list (A–W, §2 of the request) is addressed, either as a genuine Section 4 responsibility or correctly identified as already owned elsewhere (§4.1.1).

**B. Current implementation conformance — UNKNOWN; NOT A REQUIREMENTS GAP.** Whether a retrieval interface, a Grounding Gate, or a ranking mechanism currently exists and whether it already satisfies §4.2–§4.21 is unverified — no repository access was available in this review, matching the same limitation disclosed for Sections 2 and 3\. This does not block "requirements complete" status, for the same reason it did not block Section 2 or Section 3: the guarantees are true regardless of whether current code already meets them.

**C. Architecture design readiness — the six ADRs (§4.26) and five open decisions (§4.27) are ready to be picked up by the architecture design phase once this document is approved.** None of them require resolution before Owner approval, since each is already bounded by a stated behavioral requirement.

**D. Implementation authorization — NONE.** No code, configuration, feature flag, or V7 change is authorized by this document. Architecture design follows Owner approval; implementation follows architecture design.

**Final audit (per the request's format):**

| Check                             | Result                                                                                                                 |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| A. Section 1 contradiction check  | PASS — no contradiction found against §1.4, §1.19, §1.20, §1.21, §1.28                                                 |
| B. Section 2 contradiction check  | PASS — §2.10, §2.11, §2.12 consumed as-is, not redefined                                                               |
| C. Section 3 contradiction check  | PASS — Section 4 assumes, never duplicates, Section 3's formation boundary                                             |
| D. Duplicate architecture check   | PASS — no second memory service, retrieval engine, grounding engine, policy engine, or audit system introduced (§4.22) |
| E. Security invariant check       | PASS — execution-authority exclusion restated, not weakened (§4.20)                                                    |
| F. Domain-separation check        | PASS — Memory/RAG/Live-State/Trajectory boundaries enforced, not redefined (§4.11–§4.13)                               |
| G. Anti-hallucination check       | PASS — §4.15 extends, does not contradict, Section 2 §2.12                                                             |
| H. Operational-read check         | PASS — hard boundary preserved (§4.11)                                                                                 |
| I. Grounding-state check          | PASS — exactly three states, matching Section 1 §1.21 (§4.14)                                                          |
| J. Namespace/access-control check | PASS — Section 2 §2.8 consumed exactly, including the NOT\_FOUND-not-UNAVAILABLE rule (§4.4)                           |
| K. Lifecycle check                | PASS — Section 2 §2.10 consumed exactly (§4.5)                                                                         |
| L. Trust/provenance check         | PASS — Section 2 §2.4 and Section 3 §3.4 consumed, not redefined (§4.6, §4.10)                                         |
| M. Multi-agent check              | PASS — single shared system, namespace-enforced (§4.18)                                                                |
| N. V7 safety-boundary check       | PASS — no V7 component touched or weakened                                                                             |

No genuine requirements contradiction or missing behavioral guarantee was found. All open items are correctly classified as architecture-design questions (C/D above), not requirements gaps.
