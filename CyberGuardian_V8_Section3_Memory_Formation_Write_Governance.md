# SECTION 3 — MEMORY FORMATION / WRITE GOVERNANCE
### CyberGuardian V8 Production Memory System — Requirements Specification

---

## 3.0 Purpose and Scope

Section 3 answers one question: **"How does information become eligible to enter CyberGuardian's memory system, and what controls must govern that admission?"**

It defines the **write-side enforcement interface** required to make Section 1's storage/security mechanics and Section 2's taxonomy/lifecycle/trust semantics actually reachable and unbypassable in practice. It does not redefine either.

**Evidence basis and a caveat on its reliability.** This section was produced by reconciling three inputs, per the requested priority order: (1) Section 1 and Section 2, both authoritative and independently verified in prior rounds; (2) a reported repository audit attributed to "Gemini/Antigravity," supplied as text in this conversation; (3) architectural reasoning to reconcile the two. **The Gemini findings have not been independently verified by this review** — no repository access was available in this session. They are treated here as claimed evidence, weighted below Sections 1–2, and used only to identify *candidate* requirements, never to establish a requirement's necessity by itself: each requirement below is stated as a behavioral guarantee that holds regardless of whether the specific Gemini finding motivating it turns out to be accurate. This caveat is an **implementation-evidence and future architecture-design consideration** — it flags what a subsequent, evidence-based implementation-conformance audit will need to check — and is not a qualifier on the completeness of the requirements themselves (see §3.23).

This is a **requirements specification**, not an architecture design or implementation plan. No Python, SQL, class definitions, function signatures, or deployment steps appear below. No code is modified, no feature flag is changed, and no V7 safety infrastructure is touched.

---

## 3.1 Relationship to Section 1 and Section 2

| Domain | Owner | Section 3's Relationship |
|---|---|---|
| Durable storage, encryption, cloud sync/egress, recovery, deletion propagation, tombstones, durable outbox, single-writer boundary | Section 1 | Referenced only; Section 3 defines the point at which a formation decision *hands off* to these mechanics, never the mechanics themselves |
| Memory taxonomy, lifecycle semantics, trust semantics, promotion semantics, namespace semantics, supersession semantics, retrieval semantics, quarantine semantics, memory-domain separation | Section 2 | Referenced and enforced; Section 3 defines the write-side interface that makes these rules unbypassable, never new semantics |
| **How information is admitted; how admission is authenticated, authorized, deduplicated, and audited** | **Section 3 (this document)** | Owned here |

Section 3 exists because Sections 1–2 define *what must be true* of durable memory, but neither defines *the interface through which that truth is enforced at write time*. That gap — and only that gap — is this section's scope.

---

## 3.2 Memory Formation Boundary

Restating Section 2 §2.3's formation boundary at the interface level (not redefining it):

```
        SOURCE
          │
          ▼
      CANDIDATE  ──────────────► REJECTED (never stored)
          │
          ▼
  VALIDATION / GOVERNANCE ─────► QUARANTINED (Section 1 §1.7/§1.9, Section 2 §2.5.3)
          │
          ▼
   ADMISSION DECISION
          │
          ▼
  MEMORY STORAGE (Section 1 mechanics; Section 2 lifecycle states)
```

**Core requirement (MUST):** There MUST be exactly one canonical, governed memory-formation boundary through which *every* path from a source to durable memory storage passes — regardless of source type (Owner, agent, system-verified, compression/consolidation, or any other future source) and regardless of which internal component originates the write.

**Explicit distinctions required (MUST):**
- *Raw conversation* (a turn in a conversational/session history) is not itself memory and is not restricted by this section — Section 1/Section 2's session/history mechanisms may retain it as they already permit (§2.2's Working/Session Memory class).
- *Candidate memory* is a discrete, provenance-carrying claim that has entered the formation boundary but has not yet passed validation (Section 2 §2.3).
- *Validated/Active durable memory* is admitted, per Section 2's lifecycle.
- *Quarantined content* is held per Section 1 §1.28 / Section 2 §2.5.3, never admitted while held.
- *Rejected content* never becomes memory in any form and is not retried automatically.

**Reconciliation of Gemini finding ("MemoryService.store() has zero active callers" / "MemoryManager.save_message() is the de facto write path"):** If accurate, this indicates the canonical-boundary requirement above is *not currently met* — there are at least two write-capable surfaces and the actively used one is reported as not enforcing governance. Section 3 does not decide which surface becomes canonical (that is an architecture-design decision, §3.22); it requires that whichever surface is chosen, it must be the *only* one, and every other write-capable path must either be retired or made to call through it.

---

## 3.3 Memory Candidate Requirements

A memory candidate MUST carry enough information to support validation, deduplication, approval-binding, and lifecycle tracking. Stated behaviorally, not as a schema:

- **MUST** have a unique, stable identity suitable for audit, deduplication, approval binding, and lifecycle tracking across retries. (The exact identifier mechanism — UUID, hash-derived, sequence-based, or otherwise — is an implementation option, not mandated here.)
- **MUST** record the originating turn/session/task context sufficient to reconstruct when and in what interaction it arose.
- **MUST** record a source-type classification consistent with Section 2 §2.3.1's categories (Owner explicit statement, Owner preference/decision, system-verified observation, agent observation, agent-generated inference, model-generated hypothesis, external/RAG-derived claim).
- **MUST** record the content itself in a form sufficient to support later content-integrity verification (e.g., detecting whether stored content has been altered after admission) — the specific mechanism (hash, checksum, or otherwise) is an implementation option.
- **MUST** carry, or be capable of acquiring during validation, a trust classification per Section 2 §2.4 and a namespace assignment per Section 2 §2.8.
- **MUST** carry a timestamp of candidate creation, distinct from any timestamp of eventual promotion.
- **MUST** be able to represent its current lifecycle state (Section 2 §2.5) at all times, transitioning only through the governed paths Section 2 defines — a candidate's lifecycle state is not a free-form field a caller sets, but a reflection of governance-process outcomes (restated at the write-boundary level in §3.12).
- **MUST** carry, or be derivable to, an idempotency identity distinct from its record identity — i.e., a stable value that lets the formation boundary recognize "this is the same submission attempt" across retries, separate from "this is the same candidate record" (§3.9).
- **SHOULD** carry a reference to supporting evidence where the source category requires verification (e.g., what was checked to reach SYSTEM_VERIFIED).

---

## 3.4 Provenance and Source Integrity

**Core distinction (MUST be preserved):** a **caller-provided claim** about source ("this came from the Owner") is not the same thing as **runtime-authenticated provenance** (proof that it actually did). Section 2 defines trust categories; Section 3 requires that the category assigned to a candidate reflect authenticated origin, not a self-reported label.

**Requirements:**
- **MUST:** The formation boundary MUST be able to distinguish an authenticated Owner-originated statement from an unauthenticated claim of Owner origin. A component or payload asserting `source="owner"` MUST NOT be accepted as OWNER_STATED trust on that assertion alone.
- **MUST:** LLM-generated payloads MUST NOT be able to forge authoritative provenance — i.e., no candidate's source classification may be determined solely from content the model itself produced, without an independent, runtime-verified signal of who/what actually initiated the write.
- **MUST:** The formation boundary MUST be able to record which turn/task/operation produced a candidate, sufficient to support later audit and dispute resolution.
- **SHOULD:** Where system-verified status is claimed, the formation boundary should be able to record what evidence or check produced that verification.
- **Not mandated:** No specific authentication mechanism (cryptographic signing, session-token binding, stack validation, or otherwise) is prescribed. This is an architecture-design decision (§3.22, ADR-S3-P1), constrained only by the behavioral requirement above.

**Reconciliation of Gemini finding ("Provenance is not enforceable"):** If accurate, this is the most consequential gap identified in this round — it means Section 2's entire trust-level model (§2.4) currently has no authenticated basis to rest on for at least the active write path. This is elevated to a MUST, not merely a SHOULD, specifically because Section 2's Promotion Authority Matrix (§2.3.1) is meaningless if the source category it keys off can be freely asserted by whoever calls the write path.

---

## 3.5 Formation Validation and Admission

- **MUST:** A candidate MUST pass Section 1's Secret/Sensitive Scan #1 before admission to any durable state, per Section 1 §1.7. Section 3 does not redefine or re-implement this scan; it requires that the formation boundary actually invoke it, at the correct point, for every candidate, with no path that skips it.
- **MUST:** A candidate MUST satisfy Section 2 §2.3's formation-boundary eligibility criteria before becoming VALIDATED, and MUST satisfy Section 2 §2.3.1's Promotion Authority Matrix before becoming ACTIVE.
- **MUST:** The admission decision (accept as VALIDATED/ACTIVE, reject, or quarantine) MUST be a single authoritative outcome per candidate — no candidate may exist in an ambiguous or partially-admitted state.
- **MUST NOT:** No caller may directly assign a candidate to a lifecycle state that Section 2's authority rules would not permit it to reach on its own (e.g., an agent-observed candidate cannot be handed a VALIDATED/ACTIVE state as if it were OWNER_STATED, merely by the caller setting a field).

---

## 3.6 Trust and Promotion Enforcement

Section 3 consumes and enforces Section 2 §2.3.1's Promotion Authority Matrix; it does not create a second one. For each source category, the write boundary's obligation is:

| Source Category | Write-Boundary Obligation |
|---|---|
| Owner-stated | Admit per §2.3.1, once authenticated per §3.4 above |
| System-verified | Admit per §2.3.1, once the verification evidence (§3.3) is present |
| Agent-observed | Admit only into the scoped namespace/class Section 2 permits (Episodic/Task); MUST NOT admit directly into Owner/shared namespace without the promotion path in §2.9 |
| Provisional / model-generated inference | MUST NOT reach ACTIVE through this boundary under any confidence framing; may exist only as CANDIDATE pending an explicit confirmation event |
| RAG-derived information | MUST NOT be admitted as memory directly through this boundary at all — this is a hard block, not a trust-level question, per Section 2 §2.11/§2.3.1 |

**MUST:** The write boundary MUST provide no path — direct database access, an alternate internal API, a batch/background job, or otherwise — by which any of the above obligations can be circumvented.

**Reconciliation of Gemini findings ("Brain directly writes raw user/model content," "HackerGuardian directly writes memory," "raw model output can enter durable memory"):** If accurate, these are direct violations of the table above and of §3.2's single-boundary requirement. Section 3 does not name which specific components must be changed (that's implementation), but the requirement that **no component of any kind may write durable memory outside the canonical boundary** directly closes this class of finding, whatever its current extent.

---

## 3.7 Raw Conversation / Model Output Protection

- **MUST:** Raw user prompts and raw model/assistant responses MUST NOT become durable memory automatically, by mere virtue of having occurred in a conversation.
- **MUST NOT (clarification, not a new restriction):** This requirement does not prohibit retaining conversational/session history in whatever mechanism Sections 1–2 already permit (Working/Session Memory, §2.2). The restriction is specifically on *uncontrolled promotion into durable memory*, not on conversational retention itself.
- **MUST:** Speculative or hedged reasoning produced by a model MUST NOT be treated as a durable fact merely because it appears in a plausible or confident-sounding form (restates Section 2 §2.12, enforced here at the write boundary).
- **MUST:** Content that is, or resembles, an injected instruction (e.g., text within a retrieved document or a tool result that attempts to direct the system to store it as fact) MUST NOT bypass the same candidate→validation→admission path that any other content follows. Section 3 does not define prompt-injection detection itself (that is a security-engineering concern potentially spanning multiple sections); it requires that *no shortcut exists* that would let injected content skip formation governance.

---

## 3.8 Security and Secret-Content Boundary

- **MUST:** Before admission to any durable state, every candidate MUST pass the applicable existing Section 1 security controls (Scan #1 at formation, Scan #2 at cloud-promotion time, per Section 1 §1.7/§1.9).
- **MUST:** A candidate that fails these controls MUST NOT become ordinary durable memory — it MUST be rejected or quarantined per Section 1/Section 2's existing lifecycle and security semantics (Section 2 §2.5.1a, §2.5.3).
- **MUST:** Every such rejection or quarantine event MUST be auditable (§3.14).
- **MUST NOT:** Section 3 MUST NOT create a second scanner, secret-detection engine, or parallel security control. It may only require that the existing one is actually invoked, at the correct point, for every candidate.

**Reconciliation of Gemini finding ("Secret scanning before formation is missing"):** If accurate, this is a critical, not merely important, gap — it means the write path currently violates Section 1's own mandatory security boundary. This elevates §3.5 and §3.8's "MUST invoke Scan #1" requirement to the highest priority item in the MUST list (§3.19).

---

## 3.9 Duplicate / Idempotency Requirements

Four distinct concepts, kept separate per the review instructions:

1. **Delivery/retry duplicate** — the same write request submitted more than once due to a retry, timeout, or client resend.
2. **Exact content duplicate** — a new candidate whose content is identical (or immaterially different) to an already-admitted memory.
3. **Semantic duplicate** — a new candidate that expresses the same underlying fact in different words.
4. **Version/supersession conflict** — a new candidate that *conflicts* with an existing fact (already fully owned by Section 2 §2.7 — not addressed further here).

**Requirements:**
- **MUST:** Admission MUST be retry-safe — a delivery/retry duplicate MUST NOT create a second durable record or apply a side effect (audit entry, notification, etc.) more than once for the same underlying request.
- **MUST:** The formation boundary MUST be able to durably recognize a delivery/retry duplicate across a crash or restart, not only within a single in-memory request lifecycle.
- **MUST:** A retried submission of the same underlying request MUST produce the same outcome every time it is replayed (deterministic replay) — it MUST NOT be possible for a retry to be accepted where the original was rejected, or vice versa, for the same unmodified input.
- **SHOULD:** Exact content duplicates SHOULD be detected and suppressed (not stored as a second record) where detection is inexpensive and reliable (e.g., exact-match content comparison within the same namespace/class).
- **DEFERRED:** Semantic duplicate detection (e.g., via embeddings/similarity) is **not required** by this section. Gemini's suggestion of cosine-similarity-based deduplication is noted but not adopted as a requirement — it is a possible future enhancement, not a MUST or SHOULD, and must not be confused with Section 2 §2.7's supersession model, which already handles conflicting (not merely similar) facts.
- **Not mandated:** No specific mechanism (idempotency key, unique constraint, transactional admission record) is prescribed; any of these or another architecture-approved mechanism may satisfy the retry-safety requirement.

---

## 3.10 Owner Confirmation Binding

Section 2 already defines *when* Owner confirmation is required (§2.3.1 rule 6, §2.5.3, identity-class Profile facts in §2.2). Section 3 defines the *binding* requirement for that confirmation:

- **MUST:** An Owner confirmation MUST be bound to the exact candidate it approves — it MUST NOT be possible for an approval intended for one candidate to be applied to a different one (no replay across candidates).
- **MUST:** The system MUST be able to represent that a pending confirmation request has an implicit or explicit validity boundary (e.g., it corresponds to a specific candidate at a specific point in time) — the exact expiration mechanism is an implementation option, not mandated here.
- **MUST NOT:** Section 3 MUST NOT designate `ExecutionGate` as the authority for memory-formation approval. `ExecutionGate` governs execution authority, a distinct domain from memory admission (Section 2 §2.4, §2.14); reusing it here would blur that boundary even if no code changes to `ExecutionGate` itself were made.
- **SHOULD:** If an existing, general-purpose Owner-approval/notification primitive already exists and is capable of being bound to a specific candidate/operation/timestamp (per the criteria above), it SHOULD be reused rather than a new one built — stated as a preference for reuse, not a mandate for a specific existing component, since that determination requires architecture-level evidence not available in this review.

**Reconciliation of Gemini finding ("Owner confirmation for memory formation is missing"):** If accurate, this means no binding mechanism currently exists for this domain. The requirement above stands regardless — whether that's closed by extending an existing approval primitive or building a narrowly-scoped new one is an architecture decision (§3.22), not resolved here.

---

## 3.11 Agent Write Governance

- **MUST:** The architecture MUST distinguish three distinct acts: an agent *proposing* a candidate, an agent or the Owner *authorizing* its promotion, and the system *admitting* it. These are not the same event and MUST NOT be collapsed into one.
- **MUST:** An agent's ability to propose a candidate MUST NOT, by itself, grant execution authority, policy authority, Owner-level authority, or unrestricted memory authority of any kind.
- **MUST:** Namespace-scoped agent write permissions (which agent may write to which namespace) remain owned by Section 2 §2.8 — Section 3 does not redefine them, only requires that the write boundary actually enforces them rather than trusting a caller's self-declared scope.
- **MUST NOT:** Section 3 MUST NOT introduce a second namespace/permission model alongside Section 2's.

**Reconciliation of Gemini finding ("HackerGuardian directly writes memory"):** Addressed structurally by §3.2's single-boundary requirement and this section's requirement that agent-originated writes be enforced against Section 2's namespace rules, not by any special-casing of a particular agent.

---

## 3.12 Lifecycle Enforcement

Section 2 owns the lifecycle state machine (§2.5). Section 3 owns making it unbypassable at the write boundary:

- **MUST:** A candidate MUST NOT be able to skip a required lifecycle state (e.g., CANDIDATE directly to ACTIVE without passing through VALIDATED and the applicable promotion-authority check).
- **MUST:** Rejected content MUST NOT be able to silently become ACTIVE through any retry, resubmission, or alternate path.
- **MUST:** Quarantined content MUST NOT be able to bypass the re-validation/clearance path defined in Section 2 §2.5.3 to reach ACTIVE directly.
- **MUST:** Every lifecycle transition triggered through the write boundary MUST be auditable (§3.14), consistent with Section 2's own "audited" requirements throughout §2.5.
- **MUST NOT:** A write-path caller MUST NOT be able to arbitrarily assign a privileged lifecycle state (e.g., ACTIVE, or a specific trust level) to a candidate merely by setting a field in its request — the assignment must result from the governance process, not from caller-supplied state.

---

## 3.13 Memory-Domain Separation (Write-Side)

Preserving Section 2 §2.11's domain boundaries, stated as write-side invariants:

| Direction | Requirement |
|---|---|
| RAG → Memory | **MUST NOT** — RAG-derived content cannot be admitted as durable memory through this boundary, at any trust level (restates §3.6's hard block) |
| Memory → RAG | **MUST NOT**, absent an explicit, separately-governed indexing decision outside this section's scope — Section 3 does not redesign RAG's reference corpus; it only requires that memory admission does not implicitly or automatically feed it |
| Live State → Memory | Live state observations may become memory only via the System-Verified/Agent-Observed candidate paths already defined (§3.6) — a live read is never itself durable memory (Section 2 §2.11) |
| Trajectory → Memory | Execution/audit trajectory records remain their own domain (Section 2 §2.11); Section 3 does not redesign TrajectoryStore, and trajectory data does not become memory through this boundary without going through the same candidate path as any other source |
| Execution Telemetry → Memory | Same as Trajectory — no privileged path for telemetry to enter memory as fact |

**Reconciliation of Gemini finding ("Memory/RAG separation is violated"):** If accurate, this is a direct violation of the RAG→Memory row above. The requirement stands as stated regardless of the current violation's specific mechanism, which is not diagnosed further here (that is implementation-phase work).

**Reconciliation of Gemini finding ("Trajectory and live-state separation appears clean"):** Noted positively — no additional requirement is warranted beyond the invariant already stated, since the reported evidence suggests it. This finding, unlike the others, is not treated as identifying a gap.

---

## 3.14 Audit Requirements

- **MUST:** At minimum, the following memory-formation event types MUST be auditable: candidate submitted; validation result (pass/fail); write accepted; write denied; quarantine imposed; duplicate/idempotent replay detected; Owner approval requested; Owner approval accepted/rejected; promotion (VALIDATED→ACTIVE); and formation-boundary failure.
- **MUST NOT:** Section 3 MUST NOT create a second audit/event logger. It requires only that memory-formation events are actually recorded through whatever canonical audit/event infrastructure already exists (Section 1 §1.16 owns the audit-trail storage mechanic).
- **Reconciliation of Gemini finding ("Event infrastructure exists but memory formation is not governed by it"):** If accurate, the requirement is not "build audit infrastructure" but "wire memory-formation events into the infrastructure that already exists" — a narrower and different requirement than Gemini's finding might suggest at first read, and the one actually adopted here.
- **Not mandated:** No specific event schema, field set, or API is prescribed — only the semantic requirement that the event types above be representable and captured.

---

## 3.15 Failure and Transaction Safety

- **MUST:** Admission MUST be atomic from the caller's perspective — a candidate must end up either fully admitted (in the state the governance process determined) or not admitted at all; no partially-written memory record may result from a failure.
- **MUST:** A failure during admission MUST NOT produce a false success response to the caller.
- **MUST:** Retry after a failure MUST be safe per §3.9's idempotency requirements — it must not be possible for a crash between validation and storage, or between storage and response, to result in either a lost governed write or a duplicate one.
- **MUST:** Any cache layer sitting in front of or alongside durable memory (e.g., a session/working-memory cache) MUST NOT present rejected, quarantined, or not-yet-admitted candidate content as if it were durable memory — cache state MUST remain consistent with the authoritative admission outcome, not race ahead of or diverge from it.
- **MUST:** An audit record MUST be consistent with the actual admission outcome — the audit trail MUST NOT show a write as succeeded when it failed, or vice versa; a failure between the governance decision and audit-record creation MUST NOT leave an orphaned or contradictory audit entry.
- **MUST NOT:** Section 3 MUST NOT take ownership of cloud synchronization/outbox durability — that remains Section 1's (§1.10, §1.16). Where Section 3's admission process must hand off to Section 1's synchronization mechanics, it does so via a defined interface contract, not by duplicating outbox logic.

---

## 3.16 Legacy / Migration Boundary

Gemini reported existing historical memory rows lacking modern provenance, and separately reported that a compression/consolidation operation can directly insert summary rows *and delete original rows*. Section 3 states the boundary condition without designing the migration or the compression subsystem:

- **MUST:** Existing legacy memory rows that lack authenticated provenance (per §3.4) MUST NOT be automatically treated as ACTIVE/fully-trusted merely because they already exist in storage.
- **MUST:** Such rows MUST be classified under a reduced-trust or legacy-designated status (consistent with Section 2's PROVISIONAL trust level, or an equivalent legacy marker within Section 2's existing taxonomy — this section does not create a new trust level) until reconciled.
- **Open, not decided here:** Whether legacy rows default to a *reduced-trust* classification or an initial *quarantine-until-reviewed* classification (Section 2 §2.5.3) is not settled by this requirement — it depends on the actual volume and risk profile of affected rows, which is repository evidence not available in this review (added to §3.22).
- **SHOULD:** Where feasible, provenance for legacy rows SHOULD be reconstructed from available context; where not feasible, the row's reduced-trust status persists.
- **MUST:** Any migration action taken on legacy rows MUST itself be auditable (§3.14).
- **MUST:** Any deletion of an original row performed as part of a compression/consolidation operation MUST pass through the same deletion-authorization boundary as any other deletion (Section 1 §1.17, Section 2 §2.8's namespace-dependent deletion authority) — a consolidation process MUST NOT delete durable memory directly, even when it is simultaneously creating a replacement summary record.
- **MUST:** A compression/consolidation-created summary record MUST itself enter as a candidate through the canonical formation boundary (§3.2) — it is not exempt from validation, trust assignment, or Scan #1 merely because its source content was already-admitted memory.
- **DEFERRED:** The actual migration mechanism, tooling, rollout sequence, and compression-subsystem redesign are explicitly deferred to a future migration-specific section or architecture design effort. This section only establishes that legacy rows cannot be grandfathered into full trust silently, and that compression cannot bypass either the formation boundary or the deletion-authorization boundary.

---

## 3.17 Architectural Invariants

Restated as binding, non-negotiable constraints on Section 3's own scope (not new — these are drawn from Sections 1–2 and the review's own governance rules):

- No second memory database, Memory Service, promotion authority, lifecycle engine, secret scanner, audit logger, or quarantine engine may be introduced.
- No execution authority, tier elevation, or policy bypass may result from any memory-formation path.
- No raw model output may be promoted to trusted durable memory without passing the full formation boundary.
- No provenance may be forged or self-asserted into authoritative status.
- No RAG, live-state, or trajectory contamination of memory (or vice versa) may occur through any write path.
- No stale or superseded memory may substitute for a required live-system-state read (Section 2 §2.10's OPERATIONAL_READ separation) — this is primarily a retrieval-side invariant but is restated here because a write-side failure (e.g., admitting a live-state observation as if it were a durable fact) is what would create the substitution risk in the first place.
- No duplication of Section 1's cloud-sync/outbox mechanics.
- No weakening of any V7 security invariant, `ExecutionGate`, `PolicyAggregator`, or `ExecutionGrant`.

---

## 3.18 Ownership Matrix

| Capability | Section 1 | Section 2 | Section 3 | Future/Deferred |
|---|---|---|---|---|
| Durable storage | ✓ | | | |
| Encryption | ✓ | | | |
| Cloud sync | ✓ | | | |
| Cloud egress | ✓ | | | |
| Recovery | ✓ | | | |
| Taxonomy | | ✓ | | |
| Lifecycle semantics | | ✓ | | |
| Trust semantics | | ✓ | | |
| Promotion semantics (who may) | | ✓ | | |
| Namespaces | | ✓ | | |
| Retrieval | | ✓ | | |
| Supersession | | ✓ | | |
| Quarantine semantics | | ✓ | | |
| Write interface / canonical formation boundary | | | ✓ | |
| Candidate formation requirements | | | ✓ | |
| Provenance enforcement (authentication) | | | ✓ | |
| Source validation (write-side) | | | ✓ | |
| Secret-scan integration point (not the scan itself) | | | ✓ | |
| Owner confirmation binding | | | ✓ | |
| Idempotency (delivery/retry) | | | ✓ | |
| Duplicate handling (exact-content) | | | ✓ | |
| Semantic duplicate detection | | | | ✓ (deferred) |
| Agent write boundary (enforcement) | | | ✓ | |
| Audit (formation events, wired into existing infra) | | | ✓ | |
| Failure/transaction safety (admission) | | | ✓ | |
| RAG separation (write-side enforcement) | | | ✓ | |
| Live-state separation (write-side enforcement) | | | ✓ | |
| Trajectory separation (write-side enforcement) | | | ✓ | |
| Context injection (memory → prompt assembly) | | | | ✓ (deferred to `TurnContext`/agent-context architecture) |
| Legacy/migration mechanism design | | | | ✓ (deferred) |
| Canonical component selection (which existing facade becomes "the" interface) | | | | ✓ (deferred — architecture design) |

Every capability has exactly one owner or is explicitly marked deferred.

---

## 3.19 MUST / SHOULD / DEFERRED Requirements

**MUST**
1. Exactly one canonical, governed memory-formation boundary; no write path may bypass it (§3.2).
2. Every candidate must carry a stable identity, source classification, content-integrity basis, and timestamps (§3.3).
3. Authenticated provenance is required before a trust category is assigned; self-asserted source claims are insufficient (§3.4).
4. LLM-generated payloads must not be able to forge authoritative provenance (§3.4).
5. Every candidate must pass Scan #1 (and Scan #2 at cloud-promotion time) before admission (§3.5, §3.8).
6. No caller may assign a privileged lifecycle state or trust level directly (§3.5, §3.12).
7. The Promotion Authority Matrix (Section 2 §2.3.1) must be enforced with no bypass path, including the hard block on RAG-derived and raw model-hypothesis promotion (§3.6).
8. Raw conversation/model output must not automatically become durable memory (§3.7).
9. Admission must be retry-safe; a delivery/retry duplicate must not create a second record (§3.9).
10. Owner confirmation must be bound to the exact candidate it approves, with no cross-candidate replay (§3.10).
11. `ExecutionGate` must not be repurposed as memory-approval authority (§3.10).
12. Proposing, authorizing, and admitting a memory must remain three distinct acts; proposal alone grants no authority (§3.11).
13. Lifecycle states cannot be skipped or forged at the write boundary (§3.12).
14. RAG/live-state/trajectory separation must hold on the write side (§3.13).
15. The specified minimum set of formation events must be auditable through existing infrastructure (§3.14).
16. Admission must be atomic; no partial memory record may result from failure (§3.15).
17. Legacy rows without authenticated provenance must not be silently treated as fully trusted (§3.16).
18. A candidate must be able to represent its current lifecycle state and its own idempotency identity, distinct from its record identity (§3.3).
19. A retried submission must produce the same outcome every time (deterministic replay) (§3.9).
20. Cache state must never diverge from the authoritative admission outcome; audit records must never contradict the actual admission outcome (§3.15).
21. Any deletion performed as part of a compression/consolidation operation must pass through the same deletion-authorization boundary as any other deletion; any compression-created summary must itself enter as a candidate through the canonical formation boundary (§3.16).

**SHOULD**
1. Exact-content duplicates should be suppressed where detection is inexpensive (§3.9).
2. An existing general-purpose approval primitive should be reused for Owner-confirmation binding if it meets the binding criteria (§3.10).
3. System-verified evidence should be recorded alongside the verification claim (§3.3).
4. Legacy provenance should be reconstructed where feasible (§3.16).

**DEFERRED**
1. Semantic/embedding-based duplicate detection (§3.9).
2. Selection of which existing component (or a replacement) becomes the canonical formation-boundary implementation (§3.2, §3.22).
3. The specific provenance-authentication mechanism (§3.4, §3.22).
4. The specific Owner-approval binding mechanism/primitive (§3.10, §3.22).
5. Legacy-migration tooling and rollout, and compression-subsystem redesign (§3.16).
6. Memory-to-context injection/assembly (belongs to `TurnContext`/agent-context architecture, per the prior Scope Audit).
7. Whether legacy rows default to reduced-trust or quarantine-until-reviewed classification (§3.16, ADR-S3-P8).
8. Whether a manual, Owner-initiated retrospective conversation-promotion feature exists (§3.21, ADR-S3-P7).

**NOT NEEDED**
1. A second promotion authority, trust engine, lifecycle engine, audit logger, or secret scanner (explicitly excluded throughout).
2. Redesign of RAG, TrajectoryStore, or live-state storage (§3.13).

---

## 3.20 Acceptance Criteria

Stated behaviorally, not as implementation-specific tests:

1. Raw model output cannot directly become trusted durable memory.
2. A candidate without authenticated provenance cannot become ACTIVE.
3. A duplicate retry cannot create a second durable record.
4. A forged or self-asserted source claim cannot pass formation governance as if authenticated.
5. A quarantined candidate cannot bypass quarantine to reach ACTIVE.
6. Owner approval for one candidate cannot be replayed against a different candidate.
7. No memory write of any kind (including compression/consolidation operations) can bypass the canonical formation boundary.
8. RAG content cannot automatically become durable memory.
9. Memory cannot automatically and implicitly enter the RAG reference corpus.
10. Every formation event in the minimum set (§3.14) is auditable.
11. A failed write cannot leave a partially admitted memory record.
12. Memory formation cannot grant execution authority, policy authority, or tier elevation under any circumstance.
13. A legacy row lacking provenance is never presented as equivalently trustworthy to an authenticated OWNER_STATED or SYSTEM_VERIFIED record.
14. A compression/consolidation operation cannot delete an original memory record without passing the same deletion-authorization boundary as any other deletion, and its summary output cannot skip the formation boundary.
15. A retried submission of the same request always produces the same outcome; it cannot be accepted on one attempt and rejected on another.
16. A cache never presents rejected, quarantined, or not-yet-admitted content as if it were durable memory.

---

## 3.21 ADRs (Candidates for Future Architecture Decision)

- **ADR-S3-P1:** Provenance-authentication mechanism (session/identity binding, cryptographic signing, or another approach) — not decided here; constrained by §3.4's behavioral requirement only.
- **ADR-S3-P2:** Which existing component (or replacement) becomes the single canonical formation-boundary interface — not decided here; constrained by §3.2's single-boundary requirement.
- **ADR-S3-P3:** Owner-approval binding primitive — reuse of an existing approval mechanism vs. a new narrowly-scoped one — not decided here; constrained by §3.10's binding requirements and the explicit exclusion of `ExecutionGate`.
- **ADR-S3-P4:** Idempotency mechanism for retry-safety (idempotency key, unique constraint, transactional record, or other) — not decided here; constrained by §3.9.
- **ADR-S3-P5:** Legacy-migration approach for provenance-less rows — not decided here; constrained by §3.16's boundary condition only.
- **ADR-S3-P6:** Audit-event schema extension, if the existing infrastructure requires one to represent the event set in §3.14 — not decided here; contingent on evidence not available in this review.
- **ADR-S3-P7:** Whether a manual, Owner-initiated "promote this past conversation turn to memory" flow is in scope for V8, and if so, whether it re-enters through the ordinary candidate path (as an OWNER_STATED candidate the Owner explicitly confirms) or needs a distinct interaction pattern. §3.7 only settles that *automatic* promotion of raw conversation is prohibited; it does not settle whether a deliberate, human-initiated retrospective promotion exists as a feature, and if so, how it's triggered.
- **ADR-S3-P8:** Whether legacy rows lacking authenticated provenance (§3.16) default to a reduced-trust classification or an initial quarantine-until-reviewed classification — not decided here; depends on the volume and risk profile of affected rows, which is repository evidence not available in this review.

None of the above belongs to, or is decided by, Section 1 or Section 2 — each is a genuinely new architecture question this section's requirements create the need to answer.

---

## 3.22 Open Decisions / Future Architecture Questions

These are correctly **not** requirements gaps — per the review principle that an implementation/architecture choice should not be prematurely locked in — but they are listed explicitly so they are not lost:

1. Whether the canonical formation-boundary interface is built by resurrecting/evolving the reported disconnected facade, evolving the reported de facto write path, or replacing both.
2. Whether an existing Owner-approval/notification mechanism (such as the Telegram-based approval-gating infrastructure referenced in this project's history) is capable of meeting §3.10's binding criteria, or whether a narrowly-scoped extension is needed.
3. Whether the reported compression/consolidation pathway can be retrofitted to call through the canonical boundary, or requires structural change to do so.
4. The specific mechanism for provenance authentication (ADR-S3-P1).
5. The specific legacy-migration mechanism and its rollout sequencing (ADR-S3-P5).
6. Whether the existing audit/event infrastructure needs a schema extension to represent the minimum event set in §3.14, and if so, its exact shape.
7. Whether legacy rows default to reduced-trust classification or initial quarantine-until-reviewed (ADR-S3-P8) — depends on the actual volume/risk profile of affected rows.
8. Whether a manual, Owner-initiated retrospective conversation-to-memory promotion flow is in scope for V8 (ADR-S3-P7).

**Every one of these depends on repository evidence not independently verified in this review** (see §3.0's caveat). They should be resolved during architecture design, informed by an actual, verified repository audit — not by this requirements document.

---

## 3.23 Final Requirements Status

**SECTION 3 STATUS: REQUIREMENTS COMPLETE — READY FOR OWNER APPROVAL.**

This status rests on keeping three distinct axes separate, rather than conflating them as an earlier draft of this section did:

**A. Requirements completeness — COMPLETE.** The behavioral requirements themselves (§3.2–§3.17), the MUST/SHOULD/DEFERRED list (§3.19), the acceptance criteria (§3.20), the ownership matrix (§3.18), and the architectural invariants (§3.17) are internally consistent, non-duplicative of Sections 1–2, and complete as a requirements specification. Every requirement is stated as a behavioral guarantee that holds regardless of what the current implementation happens to do — "every candidate must pass Scan #1 before admission" is true whether or not any code currently violates it. Requirements completeness asks whether the *desired guarantees* are fully and consistently specified, not whether they are yet satisfied.

**B. Current implementation conformance — NOT YET VERIFIED; NOT A REQUIREMENTS GAP.** Whether CyberGuardian's actual code currently satisfies §3.2–§3.17 is unknown in this review — no repository was accessible in this session, and the Gemini/Antigravity findings cited throughout this document as reconciliation context are reported evidence, not independently confirmed by this reviewer. That is a distinct question from requirements completeness, exactly as it was for Section 2 (whose `memory_service.py`/`cache_manager.py` conformance was likewise left as an open implementation-verification item without blocking Section 2's own "REQUIREMENTS COMPLETE" status). The correct next step is a **future, evidence-based implementation-conformance audit** against this document — not a rewrite of the requirements themselves.

**C. Architecture design decisions — DEFERRED, BY DESIGN.** The ADR candidates (§3.21, ADR-S3-P1 through P8) and the open decisions (§3.22) — which existing component becomes the canonical interface, the provenance-authentication mechanism, the Owner-approval binding primitive, the idempotency mechanism, legacy-migration tooling, and the two items added on review (legacy default classification, manual conversation-promotion scope) — are correctly left unresolved here. Deciding them now would prematurely constrain the future architecture, which this document's own review principles (§4 of the closure request that produced this section) explicitly warn against. Their deferral does not indicate incomplete requirements; each one is already bounded by a stated behavioral requirement that any eventual choice must satisfy.

**Summary for Owner review:**
- Section 3 requirements are complete.
- Section 3 does not duplicate Section 1 or Section 2 — every capability in §3.18's ownership matrix has exactly one owner.
- Remaining architecture decisions (§3.21, §3.22) are intentionally deferred to the future architecture design phase, not unresolved requirements.
- The current repository implementation may or may not already conform to these requirements; that determination requires a future, evidence-based implementation-conformance audit and is not authorized or performed by this document.
- No implementation, code change, configuration change, feature flag change, or V7 modification is authorized by this closure.
- Architecture design begins only after Owner approval of these requirements, and implementation only after architecture design.

