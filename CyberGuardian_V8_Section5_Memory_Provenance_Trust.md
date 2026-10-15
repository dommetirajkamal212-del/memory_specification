# SECTION 5 — MEMORY PROVENANCE & TRUST
### CyberGuardian V8 Production Memory System — Requirements Specification

---

## 5.0 Purpose and Scope

Section 5 answers one question:

> **"Why should CyberGuardian trust a memory, where did it come from, how can its provenance remain trustworthy over time and across transformations, what happens when its supporting evidence changes, and how can provenance and trust be preserved without allowing either to become execution authority?"**

**What Section 5 is:**
Section 5 defines the behavioral requirements for **provenance integrity** and **trust governance** that remain **after** Sections 1–4 have each claimed their own ownership. It is a narrow, additive section. It does not restate, redefine, or replace any requirement already owned by another section.

**What Section 5 is not:**
It is not a trust engine, an authentication engine, a lifecycle system, a retrieval system, a grounding system, an authorization system, a new audit system, or a second memory service. It governs the residual provenance/trust integrity problems that Sections 1–4, by their own charters, do not fully cover.

**What Section 5 does not do:**
It does not implement anything. It does not modify source code. It does not modify configuration. It does not create or enable feature flags. It does not modify V7. It does not implement migrations. It does not implement cloud synchronization. It does not implement retrieval. It does not implement grounding. It does not implement a trust engine. It does not implement a provenance engine. No Python, SQL, class definitions, function signatures, deployment instructions, or migration code appear below.

Architecture design comes after requirements approval.
Implementation comes after architecture design and approval.

---

## 5.1 Relationship to Sections 1–4

Before stating any Section 5 requirement, the following table records what each prior section already owns, so Section 5 does not duplicate it. **Every item listed as "ALREADY OWNED" must be referenced and respected, never redefined.**

| Capability | Section Owner | Section 5 Treatment |
|---|---|---|
| Trust-level definitions (OWNER_STATED, SYSTEM_VERIFIED, AGENT_OBSERVED, PROVISIONAL) | Section 2 §2.4 | Referenced only; Section 5 does NOT add, rename, or redefine any trust level |
| Promotion Authority Matrix | Section 2 §2.3.1 | Referenced only; Section 5 does NOT create a second promotion authority |
| Lifecycle model (CANDIDATE, VALIDATED, ACTIVE, SUPERSEDED, EXPIRED, SOFT_DELETED, QUARANTINED) | Section 2 §2.5 | Referenced only; Section 5 does NOT add lifecycle states |
| Supersession / correction model | Section 2 §2.7 | Referenced only; Section 5 does not govern supersession itself |
| Namespace / access-control model | Section 2 §2.8 | Referenced only; Section 5 does NOT create a second authorization system |
| Formation-time provenance authentication | Section 3 §3.4 | Referenced; Section 5 owns the *post-admission* provenance-integrity obligation, not the formation-time authentication |
| Formation / admission / write-side audit | Section 3 §3.14 | Referenced only; Section 5 owns a distinct, narrow audit event set |
| Candidate requirements (provenance fields) | Section 3 §3.3 | Referenced; Section 5 does not redefine what a candidate must carry |
| Secret-scan / content-security boundary | Section 1 §1.7, §1.9 | Referenced only; Section 5 does not introduce a second scanner |
| Storage / encryption / cloud mechanics | Section 1 §1.1–§1.25 | Referenced only; Section 5 owns the *semantic integrity* of provenance/trust across these operations, not the storage mechanics themselves |
| Deletion / tombstone mechanics | Section 1 §1.17–§1.19 | Referenced only |
| Recovery mechanics | Section 1 §1.24 | Referenced only |
| Audit infrastructure | Section 1 §1.16 | Section 5 requires its provenance/trust events be wired into this infrastructure; it does not create a second one |
| Retrieval-time provenance preservation (evidence package) | Section 4 §4.10 | Section 5 defines the *semantic content* that must survive retrieval; Section 4 governs the mechanics of evidence packaging |
| Grounding (GROUNDED / NOT_FOUND / UNAVAILABLE) | Section 4 §4.14–§4.16 | Referenced only; Section 5 does NOT redefine grounding states |
| Retrieval authorization | Section 4 §4.4 | Referenced only |
| Domain separation (Memory ≠ RAG ≠ Live State ≠ Trajectory) | Section 1 §1.4, Section 2 §2.11 | Referenced only; preserved, not redefined |

**Finding:** With this table established, Section 5's scope is: provenance lineage, post-admission provenance continuity, trust transitions (after admission, independent of supersession), evidence lifecycle effects on trust, tamper resistance, sync/restore/migration provenance, legacy provenance, provenance visibility, and the narrow audit events these create. No prior section fully owns these collectively.

---

## 5.2 Provenance and Trust Boundary

### 5.2.1 The Core Distinctions Section 5 Preserves

Section 5 must preserve these four distinctions clearly throughout all of its requirements:

**FORMATION-TIME AUTHENTICATION** (Section 3 §3.4, not Section 5)
> "Was this memory's stated source actually authentic at the moment it was admitted?"

**POST-ADMISSION PROVENANCE INTEGRITY** (Section 5)
> "After admission, does the provenance record still accurately reflect the original, authenticated origin — or has it been silently altered, replaced, or lost?"

**TRUST AS EPISTEMIC METADATA** (Section 2 §2.4, enforced throughout)
> "How confident is the system in the truthfulness of this memory's content, given its source and the current state of its supporting evidence?"

**TRUST AS NOT EXECUTION AUTHORITY** (Section 2 §2.4, §2.14; Section 4 §4.20; enforced here)
> "No trust level, and no provenance record, confers execution authority, policy authority, tier elevation, tool authorization, or network authorization."

### 5.2.2 What Section 5 Adds to the Existing Picture

The gaps Sections 1–4 leave open — and that Section 5 must close — are:

1. Once provenance has been authenticated (Section 3), **what prevents it from silently changing afterward?**
2. When a memory is derived, summarized, consolidated, or transformed, **does the new record correctly trace back to the original?**
3. When supporting evidence for a SYSTEM_VERIFIED memory becomes unavailable or invalid, **what must the system do to the trust level?**
4. When content or provenance is tampered with after admission, **must it be detectable?**
5. When memory travels through cloud sync, restore, or migration, **does provenance and trust survive intact?**
6. What **provenance information is visible** to which audiences, and what is kept internal?
7. When an agent identity is misrepresented in a provenance record, **how is this governed?**
8. What are the **precise audit events** that Section 5 uniquely owns?

These are the eight responsibilities Section 5 owns. Each is addressed in the subsections below.

---

## 5.3 Provenance Lineage

### 5.3.1 The Lineage Relationship

The system MUST be able to distinguish and represent three structural positions in a provenance chain:

```
Derivation (lineage relationship):
  ORIGINAL MEMORY
        ↓  (derivation relationship recorded)
  DERIVED MEMORY

Supersession (independent relationship):
  EXISTING MEMORY
        ↓  (supersession relationship recorded)
  SUPERSEDING MEMORY
  (superseding memory carries its own independent provenance)
```

Derivation and supersession are **separate relationship types**. A superseding memory need not be derived from the record it supersedes — it may be independently formed (e.g., a direct Owner correction). A derived memory need not supersede its source — it may coexist alongside it.

A **derived or transformed memory** MUST NOT be representable, to any consumer, as if it were the original source. The relationship between the derived record and the record it was derived from MUST be preserved and navigable.

A **superseding memory** has its own provenance (it came from a particular source, at a particular time, through a particular formation path). Its provenance is independent of the provenance of the memory it superseded. Both must be preserved. Section 2 §2.7 already requires that SUPERSEDED records are retained with temporal validity metadata; Section 5 adds that the *provenance* of each record in the chain must also be independently preserved and not overwritten by supersession.

### 5.3.2 Transformations That Must Preserve Lineage

The system MUST preserve sufficient provenance information to establish origin and relationship for the following transformation types:

| Transformation | Lineage Requirement |
|---|---|
| **Compression** | The compressed record MUST be traceable to the source record(s) from which it was produced; the compression event itself MUST be identifiable as the relationship type |
| **Summarization** | The summary record MUST be traceable to the source record(s); summarization MUST NOT cause the summary to appear to be the direct expression of the original source (e.g., Owner-stated) if the summary was generated by an automated process |
| **Consolidation** | A consolidated record MUST be traceable to all source records from which it was consolidated; the consolidated record's trust level MUST reflect the lowest trust level among the source records unless the consolidation was separately authorized under a governed promotion path |
| **Derived memory** | A memory produced from another memory (e.g., a conclusion drawn from a fact) MUST record that it is derived, and from what |
| **Superseding memory** | As specified in §5.3.1: the superseding record carries its own provenance; the superseded record retains its own provenance; the relationship between them is recorded |
| **Migration** | After migration, each record MUST still be traceable to its pre-migration provenance; migration MUST NOT create the appearance that the migrated record was formed in the target environment |
| **Restoration** | After restoration from backup or disaster recovery, each record MUST still be traceable to its original provenance; restoration MUST NOT create the appearance that the record was formed locally at restore time |

### 5.3.3 What "Sufficient Provenance" Means

**MUST:** A transformation MUST preserve enough provenance to answer, without ambiguity:
- What was the ultimate *original* source of the information in this record?
- What was the *transformation path* from the original source to the current record?
- What was the *trust level* at each significant stage?
- What is the *relationship type* between adjacent records in the chain (original, derived, consolidated, compressed, summarized, superseded, migrated, restored)?

**MUST NOT:** Section 5 does NOT mandate any specific graph database, schema format, UUID mechanism, hash structure, Merkle tree, or cryptographic signature for representing lineage. The mechanism for representing and storing lineage relationships is an architecture-design decision (§5.21, ADR-S5-01).

**MUST NOT:** A summarization or consolidation process MUST NOT be able to create a record that appears to be directly OWNER_STATED when the content was produced by an automated process over existing memories. The trust level and provenance category of a transformed record must reflect the nature of the *transformation*, not simply inherit the highest trust level of any input record.

**Note (consolidation trust ceiling):** The default that a consolidated record's trust level MUST reflect the lowest trust level among its source records (§5.3.2, Consolidation row) is a Section 5 conservative requirement, not inherited directly from Section 2. If the architecture phase determines this default is unnecessarily restrictive for specific consolidation use cases, it may propose an ADR to refine the consolidation-trust rule, subject to the constraint that no automatic trust escalation is permitted and any refinement must remain consistent with Section 2 §2.3.1's Promotion Authority Matrix.

### 5.3.4 Lineage Through Section 3's Formation Boundary

A derived memory produced from an existing durable memory enters the system through Section 3's canonical formation boundary (Section 3 §3.16 already establishes this for compression/consolidation). Section 5 adds the requirement that, when it enters, **the lineage relationship to its source(s) MUST be carried into the candidate record** and MUST survive through the admission process into the admitted record. Lineage is not an optional field that can be dropped at the formation boundary.

---

## 5.4 Provenance Continuity After Admission

### 5.4.1 The Core Post-Admission Integrity Requirement

Section 3 §3.4 governs provenance authentication at formation time. Section 5 owns the requirement that **once provenance has been authenticated at formation, it cannot silently change afterward**.

**MUST:** After a memory has been admitted (reached VALIDATED or ACTIVE state per Section 2 §2.5), its provenance record MUST NOT be silently alterable by:

- A caller claim (a component or payload asserting a different provenance retroactively)
- A transformation operation (compression, summarization, consolidation) applied to the record
- A synchronization operation (local-to-cloud or cloud-to-local)
- A restoration operation (disaster recovery or device restore)
- A migration operation (provider-to-provider or schema migration)
- An LLM-generated payload that includes a provenance-like claim
- Any background process or scheduled job

**MUST:** The requirement above applies to all provenance fields, including: source category, originating agent/context identity, originating session/task context, formation timestamp, trust level at formation, and any lineage relationships established at or after admission.

**MUST NOT:** This requirement does not prevent *governed* provenance updates — for example, a governed provenance-repair operation (§5.11) that is explicitly authorized, explicitly audited, and explicitly distinguishable from original provenance. Governed provenance updates are permitted; *silent* changes are prohibited.

### 5.4.2 The Critical Distinction

**FORMATION-TIME AUTHENTICATION** answers: "Was the source claim genuine at admission?"
**POST-ADMISSION PROVENANCE INTEGRITY** answers: "Is the provenance record still as it was when it was authenticated?"

These are different requirements, owned by different sections. Section 3 §3.4 owns the first. Section 5 owns the second. Neither duplicates the other.

### 5.4.3 Provenance Record Model

Section 5's provenance integrity requirements (§5.4.1) prohibit *silent* alteration of provenance, while §5.5, §5.10.4, and §5.11 permit *governed* provenance-related events. To avoid ambiguity, Section 5 defines the following provenance record model:

**A. ORIGINAL FORMATION-TIME PROVENANCE**
> The provenance authenticated at formation by Section 3 §3.4: source category, originating agent/context identity, originating session/task context, formation timestamp, trust level at formation, and initial lineage relationships. This is the immutable foundation.

**MUST:** Original formation-time provenance MUST be preserved and MUST NOT be overwritten, replaced, or silently altered by any governed or ungoverned operation — including trust transitions, provenance repair, restoration annotations, or migration events.

**B. GOVERNED PROVENANCE HISTORY**
> The ordered record of governed post-admission provenance-related events: trust transitions (§5.5), restoration markers (§5.10.4), migration annotations (§5.10.5), provenance-repair operations (§5.11), and evidence-status changes (§5.7). Each event is auditable (§5.16).

**MUST:** Governed provenance events MUST be recorded as *additions* to provenance history, not as *replacements* of original formation-time provenance. Each governed event MUST be distinguishable from original provenance and from unauthorized modification.

**C. CURRENT PROVENANCE STATE**
> The composition of original formation-time provenance plus all governed provenance history. This is what the system uses for trust evaluation, grounding, and audit.

**MUST:** The current provenance state MUST always be decomposable into its original formation-time provenance and its governed provenance history. No operation may collapse these into an undifferentiated record.

**Tamper-detection reconciliation:** Tamper detection (§5.8) targets *unauthorized* modification of any provenance field. A governed update — identified by its presence in the auditable provenance history and the canonical audit trail (§5.16) — is not tampering. An unauthorized modification — identified by the absence of a corresponding governed event in the audit trail — is tampering.

**MUST NOT:** Section 5 does NOT mandate any specific schema, data structure, or storage format for representing this three-part model. The exact representation is an architecture-design decision (§5.21, ADR-S5-01). The behavioral requirement is that original provenance, governed history, and current state are distinguishable — not that they occupy separate tables or fields.

---

## 5.5 Trust Transitions

### 5.5.1 Scope of Section 5's Trust Transition Requirements

Section 2 §2.4 defines the four trust levels (OWNER_STATED, SYSTEM_VERIFIED, AGENT_OBSERVED, PROVISIONAL) and their invariants. Section 2 §2.7 governs trust changes that arise from supersession (a higher-trust memory replacing a lower-trust one on the same subject). Section 5 owns the complementary case: **trust changes that occur after admission and are NOT caused by supersession**.

**Section 5 does NOT create additional trust levels.** The four levels defined in Section 2 §2.4 are exhaustive and authoritative.

### 5.5.2 Events That May Trigger a Post-Admission Trust Transition

The following events are the defined triggers for a post-admission trust review or change:

| Trigger Event | Description |
|---|---|
| **Supporting evidence invalidated** | Evidence referenced by a SYSTEM_VERIFIED memory is no longer available, has been retracted, or has been found to be incorrect (§5.7) |
| **Source discovered to be compromised** | The agent, system, or context that produced the memory is found to have been operating incorrectly or under adversarial influence at the time the memory was formed |
| **Provenance found unreliable** | A retrospective audit or investigation reveals that the provenance attributed to the memory at admission is not accurate |
| **Post-admission tampering detected** | The memory's content, provenance, or trust metadata is found to have been modified after admission (§5.8) |
| **Owner explicitly corrects a fact** | The Owner provides an explicit correction to an existing memory; this is handled primarily by Section 2 §2.7's supersession model, but in edge cases may affect the trust level of the corrected record without full supersession |
| **Verification evidence becomes unreliable** | A verification mechanism used to produce SYSTEM_VERIFIED status is itself found to be unreliable or compromised |

### 5.5.3 Who May Authorize a Trust Transition

| Transition Direction | Authorizing Party | Conditions |
|---|---|---|
| **Downgrade** (e.g., SYSTEM_VERIFIED → AGENT_OBSERVED; AGENT_OBSERVED → PROVISIONAL) | Governed process; Owner notification required | May be mandatory in specific circumstances (§5.5.4); must be auditable |
| **Upgrade** (e.g., PROVISIONAL → AGENT_OBSERVED; AGENT_OBSERVED → SYSTEM_VERIFIED) | Owner confirmation or new verification evidence required | Never automatic; MUST pass through Section 2 §2.3.1's Promotion Authority Matrix directly, applied to the target trust level. Section 5 MUST NOT create, reproduce, approximate, or substitute for the Promotion Authority Matrix. If Section 2 §2.3.1 does not directly address a specific post-admission upgrade edge case, that edge case requires a bounded architecture/governance decision before implementation. Fully auditable |
| **Reset to PROVISIONAL pending review** | Governed security process (quarantine-adjacent, but not a new lifecycle state) | Triggered by tamper detection or provenance-reliability concern; requires Owner notification; auditable |

### 5.5.4 Mandatory Downgrade Circumstances

**MUST:** A trust level MUST be reviewed and, where the review confirms the triggering condition, MUST be downgraded in the following circumstances:

1. **Evidence invalidation:** A SYSTEM_VERIFIED memory's supporting evidence is confirmed to be invalid, retracted, or destroyed under legitimate governance (§5.7). The trust level MUST be reviewed; if the evidence that produced the SYSTEM_VERIFIED designation is gone and no replacement evidence is available, the trust level MUST be downgraded to reflect the remaining basis (which may be AGENT_OBSERVED or PROVISIONAL depending on what residual provenance exists).

2. **Tampering confirmed:** Post-admission tampering of memory content, provenance, or trust metadata is confirmed. The affected record's trust MUST be reviewed and downgraded pending re-validation or removal.

3. **Source confirmed compromised:** Where a source or agent is confirmed to have been compromised at the time the memory was produced, all memories produced by that source during the compromised period MUST be flagged for trust review.

**MUST NOT:** Mandatory downgrade MUST NOT be interpreted as automatic, immediate, irreversible removal. The lifecycle state (Section 2 §2.5) and the trust level are separate axes (§5.14). A mandatory review and downgrade may leave the record in ACTIVE state at a lower trust level; removal from ACTIVE requires a lifecycle transition governed by Section 2 and Section 1.

### 5.5.5 Trust Transitions Are Not a Second Promotion Authority

**CRITICAL INVARIANT:** Trust transitions defined in Section 5 MUST NOT become a hidden second promotion authority. All of the following apply:

- **MUST NOT:** A trust transition MUST NOT grant execution authority.
- **MUST NOT:** A trust transition MUST NOT confer policy authority.
- **MUST NOT:** A trust transition MUST NOT produce tier elevation.
- **MUST NOT:** A trust transition MUST NOT authorize tools.
- **MUST NOT:** A trust transition MUST NOT authorize network access.
- **MUST NOT:** A trust transition MUST NOT modify feature flags.
- **MUST NOT:** A trust transition MUST NOT weaken safe mode.
- **MUST NOT:** A trust transition MUST NOT reopen V7.

Trust is epistemic. A trust transition changes what the system knows about a memory's reliability — nothing more.

### 5.5.6 Trust Transitions and Lifecycle Interaction

**MUST:** Trust transitions MUST interact with the lifecycle model (Section 2 §2.5) as follows:

- A trust downgrade DOES NOT automatically trigger a lifecycle transition. A memory may remain ACTIVE at a lower trust level.
- A trust upgrade DOES NOT automatically promote a record up the lifecycle (e.g., from SUPERSEDED to ACTIVE). Lifecycle transitions are governed separately by Section 2.
- A QUARANTINED record DOES NOT have its quarantine state resolved by a trust change. Quarantine clearance follows Section 2 §2.5.3's path regardless of trust level.
- A SUPERSEDED record retains its historical trust level at the time it was superseded. Trust transitions after supersession apply to the current ACTIVE record; they do not retroactively change the historical trust value of the SUPERSEDED record unless a governed tamper-response applies.

### 5.5.7 ACTIVE + PROVISIONAL Retrieval Interaction

**MUST:** If a memory remains in ACTIVE lifecycle state while its trust level is reset to PROVISIONAL pending review (§5.5.3), Section 4 §4.6's existing PROVISIONAL-handling rule applies directly:

- The record may remain lifecycle-ACTIVE (no lifecycle transition is triggered by the trust change, per §5.5.6 above).
- PROVISIONAL trust makes the record ineligible for current-truth use — it MUST NOT be used as grounding evidence for a current-truth response.
- Retrieval MUST apply Section 4's existing PROVISIONAL handling: if PROVISIONAL content is encountered in a retrievable lifecycle state, retrieval MUST treat it as ineligible for any current-truth or grounded-answer purpose (Section 4 §4.6).
- This does NOT create a new lifecycle state. It is an interaction between the existing trust and lifecycle axes, producing a valid but operationally restricted combination.
- This is the intended behavior: trust-based soft exclusion from current-truth use without requiring a lifecycle state change.

### 5.5.8 Trust-Transition Cache Consistency

**MUST:** If a retrieval cache caches trust metadata, a post-admission trust transition MUST be reflected in or invalidate the cached trust metadata before the affected record is next served using that cached metadata. This mirrors Section 4 §4.17's existing lifecycle-state cache-consistency requirement, extended to trust metadata.

**MUST NOT:** Section 5 MUST NOT create a separate cache-management system. This requirement uses whatever cache-invalidation mechanism the architecture provides for Section 4 §4.17 compliance.

---

## 5.6 Evidence Lineage

### 5.6.1 The Evidence Reference Requirement

For memories at **SYSTEM_VERIFIED** trust level, the system MUST be able to identify:

1. **The evidence reference** — a pointer or identifier connecting the memory to the evidence or external/system source that produced the SYSTEM_VERIFIED designation (Section 3 §3.3 already requires candidates to "carry a reference to supporting evidence where the source category requires verification"; Section 5 governs what happens to that reference *after admission*).

2. **The verification context** — sufficient information to understand what type of verification was performed (e.g., cross-referencing against a live system, confirmed by a specific external source).

3. **The verification event** — the fact that a verification occurred, sufficient to support future audit and dispute resolution.

4. **The evidence status** — whether the supporting evidence is still available, has become unavailable, has been superseded, or has been found to be incorrect. Evidence status is dynamic; the memory record's trust level must be capable of reflecting it.

### 5.6.2 Evidence Status Is Separate From Memory Content

**MUST:** The status of supporting evidence MUST NOT be conflated with the content of the memory itself. A memory's content (the fact it records) can remain unchanged while the evidence supporting its SYSTEM_VERIFIED trust status becomes unavailable. In that situation:

- The content is unchanged.
- The evidence is gone.
- The trust level MUST be reviewed per §5.7.

Section 5 does not redesign TrajectoryStore, the existing audit infrastructure, or any evidence-storage system. It requires only that the *relationship* between a SYSTEM_VERIFIED memory and its supporting evidence is navigable and that the status of that relationship is reflected in the memory's trust level when it changes.

### 5.6.3 Evidence and Non-SYSTEM_VERIFIED Trust Levels

For OWNER_STATED memories, the "evidence" is the Owner's assertion. The formation-time authentication (Section 3 §3.4) establishes that the assertion was genuinely Owner-originated. Section 5 requires that this establishment cannot be silently undone after admission (§5.4).

For AGENT_OBSERVED memories, the "evidence" is the agent's own observation during task execution. The originating agent identity and task context serve as the evidence reference. Section 5 requires that this originating context cannot be silently replaced or forged after admission (§5.9).

For PROVISIONAL memories at formation, no completed verification evidence is expected; they are by definition pre-validation candidates.

For a memory that has been **reset to PROVISIONAL from a higher trust level** (per §5.5.3's "Reset to PROVISIONAL pending review"), the situation is different: the memory *had* verification evidence or established provenance before the reset. The original evidence reference remains part of the provenance record (§5.4.3, Original Formation-Time Provenance). The PROVISIONAL status indicates the existing evidence or provenance has been called into question, not that evidence never existed. The provenance history (§5.4.3) records the trust-reset event and its triggering cause.

---

## 5.7 Evidence Invalidation and Trust Impact

### 5.7.1 The Core Evidence-Invalidation Requirement

This is a key Section 5 responsibility. The following behavioral rules apply:

```
EVIDENCE VALID
        ↓
TRUST REMAINS VALID at its established level

EVIDENCE INVALIDATED (any cause below)
        ↓
TRUST REVIEW TRIGGERED
        ↓
REVIEW OUTCOME → Trust downgrade, retain at lower level, quarantine, or Owner confirmation for reinstatement
        ↓
AUDIT EVENT (mandatory)
```

### 5.7.2 Causes of Evidence Invalidation

The following events constitute evidence invalidation for purposes of this section:

| Cause | Description | Required Response |
|---|---|---|
| **Evidence source becomes unavailable** | The external or system source used for SYSTEM_VERIFIED is no longer accessible | Trust MUST be reviewed; if no alternative verification is available, trust SHOULD be downgraded to reflect remaining basis |
| **Evidence is retracted** | The source that produced the verification evidence explicitly retracts or cancels it | Trust MUST be downgraded; MUST be auditable |
| **Evidence is found to be incorrect** | The evidence used for verification is itself later found to have been wrong | Trust MUST be reviewed and MUST be downgraded if the underlying verification was invalid |
| **Evidence is deleted under legitimate governance** | Supporting evidence is deliberately deleted through a legitimate governance action (e.g., Owner "forget" operation covering the evidence) | Trust MUST be reviewed; downgrade is SHOULD unless the evidence was the sole basis for a SYSTEM_VERIFIED designation, in which case downgrade is MUST |
| **Evidence is superseded** | The source material that formed the verification basis has been superseded by a newer, conflicting version | Trust review is SHOULD; the existing trust level may be retained if the original verification remains valid despite the supersession, but the change MUST be auditable |

### 5.7.3 Evidence Invalidation Does Not Automatically Delete the Memory

**MUST NOT:** Evidence invalidation MUST NOT automatically delete or quarantine the memory whose trust level is affected. The memory record and its content remain subject to the lifecycle model (Section 2 §2.5). Evidence invalidation is a trust event, not a lifecycle event (§5.14).

**MUST:** The Owner MUST be notifiable when evidence invalidation triggers a trust downgrade of a memory to which the Owner has visibility.

**MUST:** Evidence invalidation events and their resulting trust changes MUST be auditable (§5.16).

### 5.7.4 SHOULD and DEFERRED Items for Evidence Invalidation

- **SHOULD:** Where possible, the system SHOULD distinguish between temporary unavailability of evidence (source temporarily unreachable) and permanent loss of evidence (source deleted or retracted) and treat them differently: temporary unavailability SHOULD trigger a pending-review status rather than an immediate downgrade.
- **MUST:** A trust review triggered by evidence unavailability MUST have a governed resolution bound. No memory may retain its pre-review trust level indefinitely under a "pending review" status that is never resolved. If the review has not been resolved by the governed bound, the trust level MUST be downgraded to reflect the remaining basis, per §5.5.4's mandatory downgrade rules. The specific duration/mechanism of the resolution bound is an architecture-design decision (§5.21, ADR-S5-04), but the behavioral requirement — bounded resolution, not indefinite deferral — is mandatory.
- **MUST NOT:** The resolution bound MUST NOT silently create a new trust level. When the bound is reached, the trust transition follows §5.5's existing governed downgrade path.
- **DEFERRED:** The specific mechanism for monitoring evidence status, triggering review, and enforcing the resolution bound is an architecture-design decision (§5.21, ADR-S5-04). The requirement here is behavioral: invalidated evidence must trigger a governed response with bounded resolution; the monitoring and triggering mechanism is not mandated.

---

## 5.8 Provenance / Content Tamper Resistance

### 5.8.1 The Tamper-Detection Requirement

**MUST:** CyberGuardian MUST be able to detect unauthorized post-admission modification of the following:

- Memory content (the actual fact or information stored)
- Provenance metadata (source category, originating agent/context, formation timestamp)
- Source identity (which agent or Owner-session produced the memory)
- Trust metadata (the trust level assigned at formation, and any subsequent governed trust transitions)
- Evidence references (the link to supporting evidence for SYSTEM_VERIFIED memories)
- Lineage relationships (the relationship from a derived memory to its source)

**MUST:** The requirement is:

```
UNAUTHORIZED CHANGE (to any of the above)
        ↓
DETECTABLE by the system
        ↓
GOVERNED RESPONSE (§5.8.2)
```

**MUST NOT:** Section 5 does NOT mandate any specific tamper-detection mechanism. The following are **not required** at the requirements level:
- SHA-256 or any specific hash algorithm
- Digital signatures or public-key cryptography
- Merkle trees
- Blockchain
- Any specific database technology

The exact tamper-detection mechanism is an architecture-design decision (§5.21, ADR-S5-03). The behavioral requirement — detectable unauthorized change — is mandatory; the mechanism that produces that detectability is deferred.

### 5.8.2 Governed Response to Detected Tampering

**MUST:** When tampering is detected, the governed response MUST:

1. **Flag the affected record before next use** — the affected record MUST be flagged before it can next be served as trusted evidence. The record MUST NOT continue to be served as trusted evidence until it has been reviewed.
2. **Trigger a trust review** — the trust level MUST be set for review per §5.5.3; if tampering is confirmed, mandatory downgrade per §5.5.4 applies.
3. **Generate an audit event** — the detection and the governed response MUST produce a mandatory audit event, wired into Section 1 §1.16's canonical audit infrastructure (§5.16).
4. **Notify appropriately** — the Owner MUST be notifiable for tampering events involving Owner-namespace memories.
5. **Preserve the record for investigation** — the flagged record MUST NOT be automatically deleted as the first response to detected tampering; it must be preserved for security review and dispute resolution, consistent with Section 2's quarantine semantics if the record is to be restricted from retrieval.

**MUST NOT:** The governed response MUST NOT create a fifth lifecycle state. Section 2's QUARANTINED state is the appropriate state for a record that has been detected as tampered and must be restricted from ordinary retrieval while investigation proceeds, per Section 2 §2.5.1a's existing "integrity/security concern" entry condition for QUARANTINED.

**MUST NOT:** Section 5 MUST NOT create a second quarantine engine. It uses Section 2 §2.5.3's quarantine semantics and Section 1 §1.28's quarantine retention/access mechanics exactly as written.

---

## 5.9 Agent Identity and Provenance Integrity

### 5.9.1 The Identity Integrity Requirement

CyberGuardian is a single-owner multi-agent system (Section 2 §2.9). Section 3 §3.4 already requires that the formation boundary authenticate provenance — that a caller's self-asserted source claim is not sufficient for assignment of trust level. Section 5 extends this requirement into the *post-admission period*: **agent identity recorded in provenance at formation MUST NOT be silently alterable afterward**.

**MUST:** The system MUST guarantee that:

1. **Agent A cannot impersonate Agent B** in a provenance record — a memory produced by Agent A must continue to be attributed to Agent A; Agent B cannot retroactively claim it as its own production.

2. **An agent cannot claim Owner origin** — a memory produced by an agent-originated process cannot be re-attributed as directly OWNER_STATED after admission merely by claiming it in a subsequent call.

3. **An LLM cannot fabricate agent identity** — an LLM-generated payload that contains a claim of agent identity does not change the authenticated agent identity recorded at formation (Section 3 §3.4's formation-time authentication already governs this at write time; Section 5 governs the prohibition on post-admission overwrite of that identity).

4. **Derived memories preserve the actual originating agent/context** — when a memory is derived from one produced by a specific agent, the derived record's provenance must accurately reflect both the derivation relationship and the actual originating agent/context of the source, without inflating the derived record's trust level to appear as if it were directly Owner-stated.

5. **Provenance records cannot silently change identity** — governed in full by §5.4.1's post-admission provenance continuity requirement, specialized here to the identity field specifically.

### 5.9.2 What Section 5 Does Not Create

**MUST NOT:** Section 5 MUST NOT create a second identity system, a second authentication system, or a second access-control system. It reuses Section 3's formation-time authentication principle (§3.4) and extends its non-alteration obligation into the post-admission period. The mechanism for preserving post-admission agent-identity integrity is an architecture-design decision (§5.21, ADR-S5-02).

### 5.9.3 Multi-Agent Context

Section 4 §4.18 already requires that agent identity used for retrieval-authorization purposes cannot be forged to gain access to memory. Section 5 §5.9.1's requirements govern the *provenance-record* dimension of agent identity — the historical attribution in the record itself — which is distinct from the retrieval-authorization dimension Section 4 governs. Both are required; neither duplicates the other.

---

## 5.10 Sync / Restore / Migration Provenance

### 5.10.1 The Core Semantic-Integrity Requirement

Section 1 owns the mechanics of local-to-cloud synchronization, cloud restoration, and provider-to-provider migration (§1.10–§1.17, §1.33). Section 5 owns the **semantic integrity** of provenance and trust across those operations — not the mechanics, but the guarantee that the semantics survive the mechanics unchanged.

**The sequence that must preserve all provenance/trust semantics:**

```
LOCAL (admitted, with authenticated provenance and trust)
  ↓  (Section 1 sync mechanics)
CLOUD (stored encrypted)
  ↓  (Section 1 restore mechanics)
RESTORE → LOCAL
```

After the complete cycle, the following MUST be preserved without unauthorized change:

| What Must Be Preserved | Preservation Requirement |
|---|---|
| **Provenance** (source category, originating agent/context, formation timestamp, lineage) | MUST survive unchanged |
| **Source identity** (which agent or Owner-session produced the record) | MUST survive unchanged |
| **Trust level** | MUST survive unchanged unless a governed trust transition (§5.5) occurs during the cycle |
| **Lineage relationships** | MUST survive unchanged; a derived record must still be traceable to its source after sync/restore |
| **Evidence references** | MUST survive for SYSTEM_VERIFIED records where they existed before sync |
| **Lifecycle relationships** (supersession chains, expiration, etc.) | MUST survive per Section 1 and Section 2's existing requirements; Section 5 only adds the provenance/trust dimension |

### 5.10.2 The Cloud Provider Cannot Become an Authority

Section 1 §1.3 already establishes that the cloud provider is an untrusted storage boundary. Section 5 enforces this specifically for provenance and trust:

**MUST NOT:** The encrypted cloud copy MUST NOT be treated as independently provenance-authoritative merely because it stores the memory. Specifically:

- **MUST NOT:** The cloud copy MUST NOT become a provenance authority — it cannot be used to override the provenance established at formation.
- **MUST NOT:** The cloud copy MUST NOT become a trust authority — storing a memory in the cloud does not elevate or lower its trust level.
- **MUST NOT:** The cloud copy MUST NOT become an Owner authority — cloud storage is not a source of Owner-level provenance.
- **MUST NOT:** The cloud copy MUST NOT become an execution authority — the restrictions on trust/provenance already prohibit this; the cloud-copy-specific formulation is stated for completeness.

### 5.10.3 Synchronization Must Not Alter Provenance

**MUST:** During cloud synchronization (local → cloud), the provenance record of each memory MUST be carried to the cloud representation exactly as it exists in the local admitted record. The synchronization process is a storage operation, not a re-formation event; it has no authority to alter provenance.

**MUST:** During cloud synchronization, the trust level of each memory MUST be preserved in the cloud representation. Cloud synchronization is not a trust-elevation or trust-downgrade event.

### 5.10.4 Restoration Must Not Silently Upgrade Trust

**MUST:** During restoration (cloud → local), the provenance record of each memory MUST be restored exactly as stored, without modification.

**MUST:** During restoration, the trust level of each memory MUST be restored as stored. Restoration MUST NOT silently upgrade trust. A memory that was AGENT_OBSERVED before disaster recovery is AGENT_OBSERVED after restoration, not OWNER_STATED.

**MUST:** A restoration event is not a new formation event. A restored memory MUST NOT re-enter the formation boundary (Section 3 §3.2) as if it were a new candidate — it is restored to its pre-disaster state, with its pre-disaster provenance, lifecycle state, and trust level intact.

**MUST:** The provenance of a restored memory MUST include enough information to establish that restoration occurred, sufficient to distinguish "this record has been in continuous local storage since formation" from "this record was restored from cloud backup." This is an internal-system-level record, not necessarily Owner-facing; see §5.12 for visibility rules.

### 5.10.5 Migration Must Not Silently Upgrade Trust

**MUST:** During migration (provider-to-provider, per Section 1 §1.33), the provenance, trust level, lineage relationships, and evidence references of each memory MUST be preserved in the new provider's copy exactly as in the old provider's copy.

**MUST:** Migration MUST NOT be able to alter the trust level of any memory — not upward and not downward. Any trust change during a migration period must be a separately governed trust transition (§5.5), not an artifact of the migration process itself.

**MUST:** Migration MUST NOT create the appearance that a record was formed in the new environment. The original provenance — including the original formation timestamp and originating source — MUST be preserved.

---

## 5.11 Legacy Provenance

### 5.11.1 The Governing Constraint (Already Established by Section 3)

Section 3 §3.16 already establishes: "Existing legacy memory rows that lack authenticated provenance MUST NOT be automatically treated as ACTIVE/fully-trusted merely because they already exist in storage." Section 5 does NOT reopen that decision. It does not reopen the question of what default classification legacy rows receive (that is Section 3 §3.16's boundary condition and ADR-S3-P8).

### 5.11.2 What Section 5 Adds: Provenance/Trust Integrity of Legacy Records

Section 5 adds only the following provenance/trust integrity requirements for legacy records:

**MUST:** Reconstructed provenance for a legacy record MUST NOT be represented as original authenticated provenance. The distinction must be internally visible and navigable, so that any system component that consumes provenance can determine "this is a reconstructed best-estimate provenance" versus "this is the provenance that was authenticated at formation by Section 3's formation boundary."

**MUST:** The uncertainty in a reconstructed provenance MUST remain visible internally. It MUST NOT be silently normalized away. A legacy record with uncertain provenance MUST NOT be presented to grounding, trust evaluation, or audit components as if its provenance were fully authenticated.

**MUST:** Reconstructed provenance MUST NOT silently upgrade a legacy record's trust level. If a legacy record begins at PROVISIONAL or at a reduced-trust classification (per Section 3 §3.16's boundary condition), reconstructed provenance does not itself constitute grounds for upgrading trust. Trust upgrade requires new verification or Owner confirmation, per §5.5.3.

**MUST:** Migration (including any future legacy-migration effort) MUST preserve provenance distinctions. A record marked as "provenance reconstructed / uncertain" before migration MUST remain marked as such after migration. Migration MUST NOT normalize reconstructed provenance to appear as authenticated provenance.

**MUST:** Any provenance-repair operation (attempting to reconstruct or improve the provenance record of a legacy entry) MUST be auditable. The repair event itself, what was changed, and the authority under which it was performed MUST be captured.

**MUST:** Where provenance repair produces a better-quality reconstruction, the improved record MUST still be distinguishable from original authenticated provenance, regardless of quality.

**DEFERRED:** The actual migration mechanism, tooling, rollout sequence, and the specific means by which reconstructed provenance is distinguished from authenticated provenance are architecture-design decisions (§5.21, ADR-S5-07). Section 5 requires the behavioral distinction; it does not design the representation.

---

## 5.12 Provenance Visibility / Redaction

### 5.12.1 The Two Visibility Categories

Section 5 distinguishes two categories of provenance information:

**USER-FACING PROVENANCE**
> Information about a memory's origin that is appropriate to surface to the Owner in the ordinary course of use. This includes: that the memory exists, its general source category (Owner-stated, system-verified, agent-observed), when it was formed, its trust level for Owner-relevant interpretation, and its lifecycle state.

**INTERNAL SECURITY PROVENANCE**
> Sensitive internal metadata used for trust evaluation, audit, grounding, dispute resolution, and security investigation. This includes: the full lineage chain, detailed evidence references, specific verification context, internal agent-identity records, tamper-detection state, and restoration/migration provenance markers.

### 5.12.2 Visibility Rules

**MUST:** Sensitive internal provenance metadata MUST NOT be automatically exposed to the Owner-facing response layer merely because it exists. The Owner-facing response layer receives User-Facing Provenance appropriate to the Owner's use context, not the full Internal Security Provenance record.

**MUST:** Enough provenance MUST remain internally available — even when User-Facing Provenance is appropriately limited — to support:
- Trust evaluation (for retrieval ranking and grounding)
- Grounding (Section 4's evidence-package requirements)
- Audit (Section 1 §1.16)
- Dispute resolution (Owner-initiated investigation)
- Security investigation (tamper detection, agent-identity mismatch, provenance-repair audit)

**MUST NOT:** Section 5 MUST NOT create a new authorization system for provenance visibility. It reuses Section 2 §2.8's namespace/access-policy model and existing security controls to determine what is visible to which consumer. Agent-accessible provenance follows the same access-policy rules as the memory content itself.

**MUST:** The response layer (Section 4's grounding and evidence-package path) MUST receive sufficient provenance context (trust level, lifecycle state, source category) to correctly ground responses and correctly label historical vs. current memory — but MUST NOT be required to receive and expose the full internal security provenance record for every memory it retrieves.

### 5.12.3 Visibility to Agents

**MUST:** Agents MUST be able to access the provenance information needed to perform their authorized functions (e.g., an agent querying memory for task context needs to know trust level and source category). Agents MUST NOT have access to internal provenance metadata that exceeds their namespace and access-policy authorization.

**MUST NOT:** An agent's access to a memory's content does not automatically grant access to the full internal security provenance record of that memory.

### 5.12.4 Visibility to Audit / Security Components

**MUST:** Audit and security components MUST have access to the full Internal Security Provenance record for the memories they are auditing. Provenance redaction for Owner-facing display does NOT apply to audit/security components operating within their authorized function.

### 5.12.5 Owner-Initiated Provenance Inspection

In CyberGuardian's single-owner model, the Owner has legitimate reasons to request full provenance details during dispute resolution or security investigation (§5.12.2 lists "Dispute resolution" as a use case for Internal Security Provenance). The Owner may request access to Internal Security Provenance for these purposes through existing governed access mechanisms (Section 2 §2.8's namespace/access-policy model). The specific interface for Owner-initiated provenance inspection is an architecture-design decision; Section 5 does not define the interface and does not create a new authorization system.

---

## 5.13 Trust vs Grounding

Section 4 §4.14–§4.16 owns grounding behavior. Section 5 only defines the provenance/trust semantics that Section 4 consumes. The following distinctions MUST be explicitly preserved throughout all of CyberGuardian's behavior:

**MUST:**

1. **TRUST ≠ GROUNDING.** A high-trust memory that is irrelevant to a query is NOT grounding evidence for that query. Trust level informs confidence in content; relevance to the query determines whether the memory is grounded into a response.

2. **GROUNDED ≠ OWNER_STATED.** A grounded response does not imply that the underlying memory is OWNER_STATED. A grounded response may be supported by AGENT_OBSERVED or SYSTEM_VERIFIED evidence, each correctly labeled.

3. **RETRIEVED ≠ MORE TRUSTED.** A retrieved memory does NOT become more trusted simply because it was retrieved. Retrieval is a read operation. Trust level is set at formation and governed for transitions by Section 5 §5.5. Retrieval changes neither.

4. **HIGH TRUST ≠ HIGH RELEVANCE.** A very high-trust memory may be irrelevant to the current query. A lower-trust memory may be exactly the evidence needed. Trust level is input to grounding as a qualifier, not as a relevance signal that overrides query-specific relevance evaluation.

5. **Section 4 owns grounding behavior. Section 5 supplies the trust/provenance semantics Section 4 consumes. Neither owns the other's domain.**

---

## 5.14 Trust vs Lifecycle

Section 2 §2.5 owns the lifecycle model. Section 5 must explicitly preserve the distinction between trust level and lifecycle state, because they are orthogonal axes that may change independently.

**MUST:**

1. **A memory can be ACTIVE but later require trust review.** ACTIVE is a lifecycle state meaning "current, retrievable, may be treated as current truth for its class." It says nothing about what will happen to the memory's trust level in the future. Evidence invalidation (§5.7) or tamper detection (§5.8) can trigger a trust review while the record remains ACTIVE.

2. **A memory can be SUPERSEDED while retaining historically valid provenance.** The provenance of a SUPERSEDED record — why it was originally trusted, who produced it, when — remains valid historical information even after it has been replaced by a newer ACTIVE record.

3. **A memory can be EXPIRED without its historical provenance becoming false.** EXPIRED is a lifecycle state meaning the memory is no longer treated as current; it does not mean the memory was never correctly formed or correctly trusted when it was ACTIVE.

4. **QUARANTINED is not a new trust level.** QUARANTINED (Section 2 §2.5.1a) is a lifecycle/administrative state triggered by an integrity/security concern. The quarantined record retains its trust-level metadata; the trust level is a separate field from the quarantine state. A quarantined record may have OWNER_STATED trust level and QUARANTINED lifecycle state simultaneously.

5. **Trust changes do not automatically redefine supersession.** A post-admission trust downgrade does not convert a record's relationship to other records. An ACTIVE record that is downgraded in trust does not become SUPERSEDED by the trust change; it may be superseded through Section 2 §2.7's normal supersession model if a corrected record is subsequently formed.

**MUST NOT:** Section 5 MUST NOT create a parallel lifecycle system or add lifecycle states. The seven states defined in Section 2 §2.5.1 are exhaustive.

---

## 5.15 Trust vs Confidence / Truth / Authorization

The following distinctions MUST be explicitly preserved:

**TRUST vs CONFIDENCE:**
Trust (Section 2 §2.4) is a categorical epistemic classification: OWNER_STATED, SYSTEM_VERIFIED, AGENT_OBSERVED, PROVISIONAL. It describes how the memory was formed. Section 2 §2.4 uses the phrase "epistemic confidence" to describe the conceptual basis of this categorical classification — meaning that trust levels classify *the system's epistemic basis for relying on a memory*, based on its formation source. The "confidence" that Section 5 distinguishes from trust is *numeric/scalar confidence scoring* (e.g., a probability, a relevance score, or a prediction-accuracy measure). Trust is categorical; numeric confidence is not a substitute for trust. **MUST NOT:** A numeric confidence score MUST NOT silently become a trust-level assignment, an execution permission, a policy permission, or an authorization signal.

**TRUST vs TRUTH:**
OWNER_STATED and SYSTEM_VERIFIED are statements about how a memory was formed, not certifications that the content is currently or permanently correct. Section 2 §2.4 already states: "Trust ≠ truth guarantee." Section 5 reinforces this in the post-admission context: a trust level surviving sync, restore, and migration does not mean the content is eternally true — it means the provenance and epistemic classification are preserved. Truth can be superseded (Section 2 §2.7); that is a content-level event. Trust transitions are a separate governance path.

**TRUST vs AUTHORIZATION:**
Trust is never authorization. No trust level, at any lifecycle state, under any provenance, authorizes any action. The mechanisms that authorize actions are `PolicyAggregator`, `ExecutionGate`, `ExecutionGrant`, and `TurnContext` — none of which may be modified by or made responsive to a memory's trust level.

**CONFIDENCE MODELS — NOT NEEDED:**
If confidence models are not required by an explicit approved governance decision, they are explicitly deferred. Section 5 does not require a confidence model. This deferral is **NOT NEEDED** in this requirements document; it remains deferred by design unless a future governance decision explicitly introduces one.

---

## 5.16 Provenance / Trust Audit Requirements

### 5.16.1 Scope

**MUST NOT:** Section 5 MUST NOT create a second audit system. All provenance/trust audit events defined here MUST be wired into Section 1 §1.16's canonical audit infrastructure, using the same audit-event boundaries already established by Sections 3 and 4.

**MUST NOT:** Blanket logging of every normal memory operation is NOT required. Section 5 owns only the events that arise specifically from provenance/trust integrity operations.

### 5.16.2 Mandatory Audit Events (Section 5 Owns)

The following event types are **MUST** for auditability within the canonical audit infrastructure:

| Event | Description |
|---|---|
| **Provenance integrity failure** | A post-admission provenance record is found to have been altered from its admitted state (silent-change detection, §5.4) |
| **Provenance change attempt** | An attempt to alter provenance metadata is detected and blocked or governed |
| **Trust downgrade** | A post-admission trust downgrade occurs (§5.5), including the triggering cause and the authority under which it was performed |
| **Trust upgrade** | A post-admission trust upgrade occurs (§5.5), including the new verification evidence or Owner confirmation that authorized it |
| **Evidence invalidation** | Supporting evidence for a SYSTEM_VERIFIED memory is confirmed as unavailable, retracted, or invalid (§5.7) |
| **Evidence invalidation → trust impact** | The outcome of a trust review triggered by evidence invalidation (§5.7), whether downgrade occurred or not |
| **Provenance repair** | A legacy provenance reconstruction or provenance-repair operation is performed (§5.11) |
| **Restoration provenance verification** | After restoration from cloud backup, verification that provenance was correctly preserved (§5.10) |
| **Migration provenance event** | Verification that provenance was correctly preserved through provider-to-provider migration (§5.10) |
| **Lineage inconsistency** | A detected inconsistency in the provenance chain (e.g., a derived record's lineage pointer no longer resolves) |
| **Agent-identity mismatch** | A detected discrepancy between recorded agent identity in provenance and actual system-verifiable agent identity (§5.9) |
| **Tamper detection** | Detection of unauthorized modification of memory content, provenance, or trust metadata (§5.8) |
| **Tamper response** | The governed response actions taken following tamper detection (§5.8.2) |

### 5.16.3 What Section 5 Does NOT Audit

Section 5 does not own and does not require additional events for:
- Normal successful retrieval (Section 4 §4.21)
- Formation events (Section 3 §3.14)
- Lifecycle transitions unrelated to provenance/trust (Section 2 §2.5.2, "Audited? Yes")
- Cloud sync operations (Section 1 §1.16)
- Key rotation / lease events (Section 1 §1.16)

---

## 5.17 Security and Authority Invariants

The following invariants are binding, non-negotiable, and are not new — they are drawn from Sections 1–4 and enforced as Section 5's own constraints on its own scope:

**MEMORY PROVENANCE/TRUST MUST NEVER:**

1. Create an `ExecutionGrant`
2. Modify `PolicyAggregator`
3. Bypass `ExecutionGate`
4. Elevate execution tier
5. Authorize tools
6. Authorize network access
7. Modify feature flags
8. Weaken safe mode
9. Reopen V7

**SPECIFICALLY FOR SECTION 5:**

10. A trust transition MUST NOT produce any of items 1–9 above.
11. A provenance repair MUST NOT produce any of items 1–9 above.
12. A trust downgrade or upgrade MUST NOT produce any of items 1–9 above.
13. Evidence invalidation and the resulting trust review MUST NOT produce any of items 1–9 above.
14. Provenance visibility to an authorized agent MUST NOT grant that agent more memory-write authority than it otherwise holds.
15. Restoration MUST NOT use provenance recovery as a mechanism to grant authority not held before disaster.
16. Migration MUST NOT use provenance preservation as a mechanism to grant authority not held before migration.
17. Lineage relationships MUST NOT confer execution authority on any record in the chain merely because one record in the chain is OWNER_STATED.

**TRUST IS EPISTEMIC. PROVENANCE IS EVIDENCE LINEAGE. NEITHER IS EXECUTION AUTHORITY.**

---

## 5.18 Ownership Matrix

The following matrix shows exactly one owner for every relevant capability, or explicitly marks it as deferred. Every item from Section 5's mandate is included.

| Capability | Section 1 | Section 2 | Section 3 | Section 4 | Section 5 | Future/Deferred |
|---|---|---|---|---|---|---|
| Trust-level definitions | | ✓ | | | | |
| Trust-level invariants (epistemic only, no execution authority) | | ✓ | ✓ (write) | ✓ (read) | ✓ (post-admission/sync/restore) | |
| Promotion Authority Matrix | | ✓ | | | | |
| Formation-time provenance authentication | | | ✓ | | | |
| Post-admission provenance continuity (silent-change prohibition) | | | | | ✓ | |
| Provenance lineage (original → derived → superseding) | | | | | ✓ | |
| Provenance integrity across sync | ✓ (storage mechanics) | | | | ✓ (semantic integrity) | |
| Provenance integrity across restore | ✓ (recovery mechanics) | | | | ✓ (semantic integrity) | |
| Provenance integrity across migration | ✓ (portability mechanics) | | | | ✓ (semantic integrity) | |
| Evidence lineage (memory → supporting evidence) | | | ✓ (evidence ref at formation) | | ✓ (post-admission evidence relationship and status) | |
| Evidence invalidation → trust impact | | | | | ✓ | |
| Post-admission trust transitions (non-supersession) | | | | | ✓ | |
| Trust-level changes via supersession | | ✓ §2.7 | | | | |
| Tamper detection (requirement) | | | | | ✓ | |
| Tamper detection (mechanism) | | | | | | ✓ ADR-S5-03 |
| Tamper response (governed) | | | | | ✓ | |
| Agent-identity integrity at formation | | | ✓ | | | |
| Agent-identity integrity post-admission | | | | | ✓ | |
| Agent impersonation prevention at retrieval | | | | ✓ | | |
| Legacy provenance (formation boundary condition) | | | ✓ | | | |
| Legacy provenance (post-migration integrity and distinction) | | | | | ✓ | |
| Provenance visibility (User-Facing vs. Internal Security) | | | | | ✓ | |
| Lifecycle model | | ✓ | | | | |
| Supersession | | ✓ | | | | |
| Retrieval provenance (evidence package mechanics) | | | | ✓ | | |
| Retrieval-time evidence-package content (what to carry at retrieval) | | | | ✓ §4.10 | | |
| Pre-retrieval provenance preservation (what must survive to be available for retrieval) | | | | | ✓ | |
| Grounding | | | | ✓ | | |
| Domain separation | ✓ §1.4 | ✓ §2.11 | ✓ (write) | ✓ (read) | | |
| Cloud/storage mechanics | ✓ | | | | | |
| Encryption | ✓ | | | | | |
| Single-writer boundary | ✓ | | | | | |
| Audit infrastructure | ✓ §1.16 | | | | | |
| Formation-event audit | | | ✓ §3.14 | | | |
| Retrieval-event audit | | | | ✓ §4.21 | | |
| Provenance/trust-transition audit | | | | | ✓ §5.16 | |
| Execution-authority exclusion | ✓ | ✓ §2.14 | ✓ §3.17 | ✓ §4.20 | ✓ §5.17 | |
| Confidence models | | | | | | ✓ Deferred |
| Tamper-detection mechanism | | | | | | ✓ ADR-S5-03 |
| Evidence-invalidation monitoring mechanism | | | | | | ✓ ADR-S5-04 |
| Provenance lineage representation/schema | | | | | | ✓ ADR-S5-01 |
| Agent-identity post-admission integrity mechanism | | | | | | ✓ ADR-S5-02 |
| Trust-transition mechanism | | | | | | ✓ ADR-S5-05 |
| Provenance visibility/redaction mechanism | | | | | | ✓ ADR-S5-06 |
| Legacy provenance distinction mechanism | | | | | | ✓ ADR-S5-07 |

**Every capability has exactly one owner or is explicitly marked as deferred / future.**

---

## 5.19 MUST / SHOULD / DEFERRED / NOT NEEDED

### MUST

1. The system MUST be able to distinguish original, derived, and superseding memory in a provenance chain (§5.3.1).
2. A derived or transformed memory MUST be traceable to its source(s); it MUST NOT falsely appear to be the original source (§5.3.1, §5.3.2).
3. Transformation operations (compression, summarization, consolidation, derivation, migration, restoration) MUST preserve sufficient provenance to establish origin, relationship, and trust level (§5.3.2, §5.3.3).
4. A transformation MUST NOT produce a record that appears to be directly OWNER_STATED when the content was generated by an automated process (§5.3.3).
5. Lineage relationships MUST be carried into and through Section 3's formation boundary for derived memories (§5.3.4).
6. After admission, a memory's provenance record MUST NOT be silently alterable by any caller claim, transformation, synchronization, restoration, migration, LLM payload, or background process (§5.4.1).
7. The prohibition on silent provenance alteration applies to all provenance fields: source category, originating agent/context, formation timestamp, trust level at formation, and lineage relationships (§5.4.1).
8. For SYSTEM_VERIFIED memories, the system MUST be able to identify the evidence reference, verification context, verification event, and evidence status (§5.6.1).
9. Evidence status MUST be tracked dynamically; trust level MUST be capable of reflecting changes in evidence status (§5.6.1, §5.7).
10. Evidence invalidation MUST trigger a governed trust review (§5.7.1).
11. Trust MUST be downgraded when supporting evidence for SYSTEM_VERIFIED is confirmed invalid and no replacement exists (§5.5.4, §5.7.2).
12. Trust MUST be reviewed when a source is confirmed compromised; all memories from that source during the compromised period MUST be flagged for review (§5.5.4).
13. Evidence invalidation MUST NOT automatically delete the affected memory (§5.7.3).
14. Evidence invalidation events and resulting trust changes MUST be auditable (§5.16).
15. Unauthorized post-admission modification of memory content, provenance, source identity, trust metadata, evidence references, or lineage relationships MUST be detectable (§5.8.1).
16. Detected tampering MUST flag the record before it can next be served as trusted evidence, trigger a trust review, generate an audit event, allow Owner notification, and preserve the record for investigation (§5.8.2).
17. Tamper response MUST NOT create a fifth lifecycle state; QUARANTINED is the correct state for restricting a tampered record pending review (§5.8.2).
18. Agent A MUST NOT be able to impersonate Agent B in a provenance record (§5.9.1).
19. An agent MUST NOT be able to claim Owner origin in a provenance record (§5.9.1).
20. An LLM-generated payload MUST NOT be able to overwrite authenticated agent identity in a provenance record (§5.9.1).
21. Derived memories MUST preserve the actual originating agent/context of the source (§5.9.1).
22. After sync → cloud → restore, provenance, source identity, trust, lineage, and evidence references MUST be preserved without unauthorized change (§5.10.1).
23. The cloud provider MUST NOT become a provenance authority, trust authority, Owner authority, or execution authority (§5.10.2).
24. Synchronization MUST NOT alter provenance records or trust levels (§5.10.3).
25. Restoration MUST NOT silently upgrade trust (§5.10.4).
26. Restoration MUST NOT cause a restored memory to appear to have been formed at restore time (§5.10.4).
27. Migration MUST NOT alter trust levels, provenance records, lineage relationships, or evidence references (§5.10.5).
28. Reconstructed legacy provenance MUST NOT be represented as original authenticated provenance (§5.11.2).
29. Provenance uncertainty in legacy records MUST remain internally visible and MUST NOT be silently normalized away (§5.11.2).
30. Reconstructed provenance MUST NOT silently upgrade a legacy record's trust level (§5.11.2).
31. Migration MUST preserve the distinction between reconstructed and authenticated provenance (§5.11.2).
32. Provenance-repair operations MUST be auditable (§5.11.2).
33. Sensitive internal provenance metadata MUST NOT be automatically exposed to the Owner-facing response layer (§5.12.2).
34. Sufficient provenance MUST remain internally available to support trust evaluation, grounding, audit, dispute resolution, and security investigation (§5.12.2).
35. The response layer MUST receive sufficient provenance context (trust level, lifecycle state, source category) for grounding and labeling decisions (§5.12.2).
36. TRUST ≠ GROUNDING; GROUNDED ≠ OWNER_STATED; RETRIEVED ≠ MORE TRUSTED (§5.13).
37. Trust and lifecycle MUST remain orthogonal; trust changes MUST NOT automatically trigger lifecycle changes (§5.14).
38. QUARANTINED is a lifecycle state, not a trust level; records retain their trust-level metadata while quarantined (§5.14).
39. Trust transitions MUST NOT produce execution authority, policy authority, tier elevation, tool authorization, or network authorization (§5.5.5, §5.17).
40. All Section 5 audit events MUST be wired into Section 1 §1.16's canonical audit infrastructure (§5.16.1).
41. Trust upgrade MUST pass through Section 2 §2.3.1's Promotion Authority Matrix directly; MUST require Owner confirmation or new verification evidence; MUST be fully auditable (§5.5.3).
42. Original formation-time provenance MUST be preserved and MUST NOT be overwritten, replaced, or silently altered by any governed or ungoverned operation (§5.4.3).
43. Governed provenance events MUST be recorded as additions to provenance history, not as replacements of original formation-time provenance; each governed event MUST be distinguishable from original provenance and from unauthorized modification (§5.4.3).
44. The current provenance state MUST always be decomposable into its original formation-time provenance and its governed provenance history (§5.4.3).
45. If a memory remains ACTIVE while its trust level is reset to PROVISIONAL pending review, Section 4 §4.6's PROVISIONAL handling applies: it MUST NOT be used as grounding evidence for a current-truth response (§5.5.7).
46. If a retrieval cache caches trust metadata, a post-admission trust transition MUST be reflected in or invalidate the cached trust metadata before the affected record is next served (§5.5.8).
47. A trust review triggered by evidence unavailability MUST have a governed resolution bound; pending review cannot remain unresolved indefinitely (§5.7.4).
48. When the governed resolution bound is reached without resolution, trust MUST be downgraded per §5.5.4; the resolution bound MUST NOT silently create a new trust level (§5.7.4).
49. Where provenance repair produces a better-quality reconstruction, the improved record MUST still be distinguishable from original authenticated provenance, regardless of quality (§5.11.2).
50. The Owner MUST be notifiable when evidence invalidation triggers a trust downgrade of a memory to which the Owner has visibility (§5.7.3).
51. The Owner MUST be notifiable for tampering events involving Owner-namespace memories (§5.8.2).

### SHOULD

1. The system SHOULD distinguish temporary unavailability of evidence from permanent loss of evidence and treat them differently for trust review purposes (§5.7.4).
2. Trust downgrade SHOULD occur when a SYSTEM_VERIFIED memory's supporting evidence becomes unavailable and no alternative verification exists (§5.7.2).
3. When evidence is superseded, the trust level SHOULD be reviewed and the review SHOULD be auditable (§5.7.2).

### DEFERRED

1. The specific representation / schema / mechanism for provenance lineage relationships (§5.3, ADR-S5-01).
2. The specific mechanism for preserving post-admission agent-identity integrity (§5.9, ADR-S5-02).
3. The specific tamper-detection mechanism (§5.8, ADR-S5-03).
4. The specific mechanism for monitoring evidence status, triggering trust review, and enforcing the resolution bound (§5.7.4, ADR-S5-04).
5. The specific trust-transition mechanism (§5.5, ADR-S5-05).
6. The specific provenance-visibility / redaction mechanism (§5.12, ADR-S5-06).
7. The specific mechanism for distinguishing reconstructed from authenticated provenance in legacy records (§5.11, ADR-S5-07).
8. The legacy-migration mechanism, tooling, rollout, and classification default for legacy rows (Section 3 §3.16, ADR-S3-P5, §3.22; not Section 5's to decide).
9. Whether a confidence model is ever introduced (§5.15).

### NOT NEEDED

1. A second trust system or trust-level taxonomy (Section 2 §2.4 is exhaustive; Section 5 does not extend it).
2. A second provenance-authentication layer (Section 3 §3.4 owns formation-time authentication; Section 5 owns the post-admission prohibition on silent change).
3. A second lifecycle engine or lifecycle states (Section 2 §2.5 is exhaustive; QUARANTINED covers the tamper-flagging case).
4. A second audit logger (Section 1 §1.16 is the canonical audit infrastructure).
5. A second promotion authority (Section 2 §2.3.1 is authoritative; Section 5's trust-upgrade requirement delegates to it directly).
6. A second namespace / authorization system (Section 2 §2.8 is used directly).
7. A second secret scanner (Section 1 §1.7, §1.9 are the sole scanners).
8. A second memory database, Memory Service, RAG system, or TrajectoryStore.
9. A second ExecutionGate or PolicyAggregator.
10. A confidence / numeric scoring model (explicitly deferred; not a Section 5 requirement).
11. A redesign of TrajectoryStore, RAG indexing, ExecutionGate, or any V7 component.

---

## 5.20 Acceptance / Testing Requirements

Behavioral acceptance criteria, stated as observable system-level guarantees, not as implementation tests:

1. **Derived memory traceable.** A memory produced by compression, summarization, consolidation, or derivation from an existing memory is traceable, without ambiguity, to the source memory from which it was produced.

2. **Derived memory cannot masquerade.** A derived or summarized memory cannot be presented to any consumer (grounding layer, retrieval layer, Owner, audit) as if it were the direct expression of the original source. The fact of derivation is visible in its provenance record.

3. **Superseding memory provenance preserved.** A superseding memory carries its own independently verifiable provenance, distinct from the provenance of the memory it superseded. Both provenance records survive.

4. **Trust cannot silently change.** A memory's trust level cannot change without a governed trust transition event (§5.5) being recorded. Silent trust-level changes produce a detectable provenance inconsistency.

5. **Unauthorized trust escalation is prevented.** A memory cannot be given a higher trust level (e.g., from AGENT_OBSERVED to OWNER_STATED) through any path other than the governed upgrade process requiring Owner confirmation or new verification evidence, passing through Section 2 §2.3.1's Promotion Authority Matrix.

6. **Trust downgrade is governed and auditable.** A trust downgrade is auditable: the triggering event, the authority under which it was performed, and the new trust level are all captured in the canonical audit record.

7. **Invalidated supporting evidence triggers required trust response.** When supporting evidence for a SYSTEM_VERIFIED memory is confirmed invalid, the system initiates a trust review and, if no alternative evidence exists, the trust level is downgraded. The event is auditable.

8. **Provenance tampering is detectable.** An unauthorized modification to a memory's provenance metadata (source, timestamp, agent identity, lineage) is detectable by the system.

9. **Content tampering is detectable.** An unauthorized modification to memory content after admission is detectable by the system.

10. **Agent identity cannot be forged.** A memory's recorded originating agent identity cannot be changed to a different agent's identity after admission. An agent cannot fabricate a provenance claim that another agent produced a memory.

11. **Owner provenance cannot be forged.** An agent-produced memory cannot be re-attributed as directly OWNER_STATED after admission. An LLM-generated claim of Owner origin does not override the authenticated formation-time record.

12. **Provenance survives local→cloud→restore.** After a complete local → cloud sync → restore cycle, the original formation-time provenance of each restored memory is preserved unchanged. The restoration event is recorded as a governed provenance annotation (§5.4.3), not as a replacement of original provenance. The restoration annotation is internally distinguishable from the original formation event.

13. **Trust survives local→cloud→restore without unauthorized change.** After a complete sync → restore cycle, each restored memory has the same trust level it had before the cycle. No memory is more trusted after restoration than before.

14. **Migration cannot silently upgrade trust.** After provider-to-provider migration, no memory has a higher trust level than it had before migration. The migration event is auditable.

15. **Restored memory cannot silently become more trusted.** A memory that was AGENT_OBSERVED before a disaster event is AGENT_OBSERVED after restoration. A memory that was PROVISIONAL is PROVISIONAL. Restoration is not a trust-upgrade mechanism.

16. **Legacy reconstructed provenance is distinguishable.** A memory whose provenance was reconstructed (because it predates the formation boundary's authentication requirements) is internally distinguishable — to any authorized query — from a memory whose provenance was authenticated at formation by Section 3's formation boundary.

17. **Provenance visibility respects the defined boundary.** Sensitive internal provenance metadata (full lineage chain, evidence references, tamper-detection state, restoration markers) is not automatically surfaced in the Owner-facing response. The Owner-facing response receives provenance-appropriate context (trust level, source category, lifecycle state) without requiring full internal security provenance to be exposed.

18. **Trust and grounding remain distinct.** A high-trust memory that is irrelevant to a query is not used as grounding evidence for that query. A grounded response correctly labels its evidence's trust level without implying all grounded evidence is OWNER_STATED.

19. **Trust and lifecycle remain distinct.** A trust downgrade does not automatically produce a lifecycle transition. An ACTIVE memory can be trust-downgraded while remaining ACTIVE. A SUPERSEDED memory retains its historical trust level.

20. **Trust and confidence remain distinct.** No numeric confidence value — in any component — is used as a direct substitute for a trust-level assignment in any decision that affects provenance records, grounding, or authorization.

21. **No trust transition creates execution authority.** Under every test condition, a trust transition (upgrade or downgrade) produces no `ExecutionGrant`, produces no change to `PolicyAggregator` or `ExecutionGate` decisions, and produces no tier elevation.

22. **No provenance operation bypasses PolicyAggregator or ExecutionGate.** Provenance repair, trust transitions, evidence-invalidation handling, and tamper-response operations are all auditable information-system events; none of them route through or modify `PolicyAggregator` or `ExecutionGate`.

23. **Provenance/trust transition events are auditable.** Every event in §5.16.2's mandatory audit list is captured through Section 1 §1.16's canonical audit infrastructure without requiring a second audit logger.

24. **No second audit system is introduced.** All Section 5 audit events flow through the existing canonical audit infrastructure. Tests confirming audit capture must confirm the events appear in the same audit stream as Section 1, 3, and 4 events, not a parallel one.

25. **No Section 1–4 responsibility is duplicated.** Tests validating Section 5's requirements must not require the existence of a second trust engine, a second provenance-authentication step at retrieval, a second lifecycle engine, a second secret scanner, or a second memory service. Section 5's guarantees are achieved by governing what happens to the existing provenance record, not by creating a parallel system.

26. **Consolidation trust ceiling.** A consolidated memory produced from multiple source memories has a trust level ≤ the lowest trust level of its source memories, unless a separately governed promotion path has explicitly elevated it.

27. **Lineage consistency.** A derived record's lineage pointer resolves to an existing record (or to a tombstone, if the source was legitimately deleted). A dangling lineage pointer is a detectable lineage inconsistency that triggers an audit event (§5.16.2).

28. **Cloud provider is not a trust authority.** After restoring from cloud storage, no test condition produces a memory with a higher trust level than it had before synchronization, attributable solely to the fact that it was stored in the cloud.

29. **ACTIVE + PROVISIONAL retrieval behavior.** A memory in ACTIVE lifecycle state whose trust level has been reset to PROVISIONAL pending review (§5.5.3) is not used as grounding evidence for a current-truth response. Retrieval applies Section 4 §4.6's PROVISIONAL-handling rule. The record remains lifecycle-ACTIVE; no new lifecycle state is created.

30. **Original provenance survives governed updates.** After a governed trust transition (§5.5), a restoration annotation (§5.10.4), or a provenance-repair operation (§5.11), the original formation-time provenance is still independently accessible and distinguishable from the governed provenance history. The current provenance state is decomposable into its original and governed components.

31. **Pending-review resolution bound.** A SYSTEM_VERIFIED memory whose evidence becomes unavailable cannot retain SYSTEM_VERIFIED trust indefinitely under a pending-review status. If the governed resolution bound is reached without the review being resolved, the trust level is downgraded per §5.5.4.

32. **Trust-transition cache consistency.** If a retrieval cache caches trust metadata, a post-admission trust transition is reflected in or invalidates the cached trust metadata before the record is next served using the stale cached value. Stale cached trust metadata does not override the authoritative trust-level record.

---

## 5.21 ADRs / Future Architecture Decisions

Section 5's requirements create the need for the following architecture decisions. None are resolved here. None mandate specific technologies. Each is bounded by the stated behavioral requirement that any architectural choice must satisfy.

**ADR-S5-01: Provenance Lineage Representation**
How are lineage relationships (original → derived → superseding) represented and stored? Options include reference-fields on memory records, a separate lineage table, a graph representation, or another approach. Must satisfy §5.3.3's behavioral requirements for traceability and §5.4.3's provenance record model (original formation-time provenance, governed provenance history, current provenance state are distinguishable). Does not mandate graph databases, specific schemas, or UUID formats.

**ADR-S5-02: Post-Admission Agent-Identity Integrity Mechanism**
How is the agent-identity record in provenance protected from silent post-admission alteration? Options include cryptographic binding, write-protected fields, integrity markers, or another approach. Must satisfy §5.9.1's behavioral requirements. Does not mandate cryptographic signatures or any specific technology.

**ADR-S5-03: Provenance / Content Tamper-Detection Mechanism**
What detects unauthorized post-admission modification of memory content, provenance metadata, trust metadata, evidence references, and lineage relationships? Options include hash-based integrity checks, write-protected storage, audit-log comparison, or another approach. Must satisfy §5.8.1's behavioral requirement of detectability. Must correctly distinguish unauthorized modification from governed updates (§5.4.3's tamper-detection reconciliation). Does not mandate SHA-256, digital signatures, Merkle trees, blockchain, or any specific technology.

**ADR-S5-04: Evidence-Status Monitoring, Trust-Review Trigger, and Resolution Bound**
How does the system become aware that supporting evidence for a SYSTEM_VERIFIED memory has become unavailable, retracted, or invalid? How is the trust-review process triggered? What is the governed resolution bound for pending reviews (§5.7.4) — what specific duration or condition governs the maximum time a pending review may remain unresolved before mandatory downgrade? Options include synchronous evidence-validity checks at retrieval, asynchronous background monitoring, event-driven notification from the evidence source, or another approach. Must satisfy §5.7.1's behavioral requirement of a governed response to evidence invalidation and §5.7.4's requirement that pending reviews cannot remain unresolved indefinitely.

**ADR-S5-05: Trust-Transition Mechanism**
How is a post-admission trust transition (upgrade or downgrade) executed? Who/what invokes it? How is it recorded? How does it interact with the existing lifecycle model? Must satisfy §5.5's behavioral requirements, must delegate trust upgrades to Section 2 §2.3.1's Promotion Authority Matrix directly, and must not create a second lifecycle engine or second promotion authority.

**ADR-S5-06: Provenance Visibility / Redaction Mechanism**
How is the distinction between User-Facing Provenance and Internal Security Provenance enforced at the retrieval and grounding layers? Options include field-level access control, response-layer filtering, a defined evidence-package schema with visibility rules, or another approach. Must satisfy §5.12's behavioral requirements and must not create a second authorization system.

**ADR-S5-07: Legacy Provenance Distinction Mechanism**
How is the distinction between reconstructed/uncertain provenance and authenticated formation-time provenance represented and preserved through migration? Options include a provenance-class marker field, a separate provenance-quality flag, a provenance-quality annotation, or another approach. Must satisfy §5.11.2's behavioral requirement that the distinction is internally visible and survives migration. Must NOT create a new trust level or introduce a numeric confidence model.

None of the above belongs to or is decided by Sections 1–4. Each is a genuinely new architecture question that Section 5's requirements create the need to answer.

---

## 5.22 Open Decisions

These are not requirements gaps. They are architecture-design questions correctly left open, consistent with the boundary this document series has maintained since Section 2:

1. Whether the tamper-detection mechanism (ADR-S5-03) is implemented at the storage layer, the application layer, or both — a question that depends on the storage architecture decided in Section 1's design phase.

2. Whether evidence-status monitoring (ADR-S5-04) requires changes to how TrajectoryStore or the existing evidence/verification infrastructure is queried — a question that depends on how those components are actually implemented, which is unverified in this review.

3. Whether the post-admission agent-identity integrity mechanism (ADR-S5-02) can reuse any mechanism proposed for Section 3's formation-time provenance authentication (ADR-S3-P1), or requires a distinct implementation.

4. The precise audit-event schema extensions (if any) needed to represent Section 5's mandatory audit events (§5.16.2) within Section 1's canonical audit infrastructure — depends on whether the existing infrastructure already supports the required event types or needs extension.

5. Whether provenance-lineage representation (ADR-S5-01) can be accommodated as additional fields on the existing memory record schema, or whether it requires a separate lineage store — a question that depends on the memory schema architecture decided in Section 1–3's design phase.

6. How the evidence-invalidation trust-review trigger (ADR-S5-04) interacts with the single-writer boundary (Section 1 §1.12–§1.14) in a multi-device scenario where cloud sync is eventually enabled — specifically, whether the trust-review event originates on the writer device or can be triggered from a cloud-side observation.

7. Whether Section 1's existing tombstone representation (§1.17–§1.19) preserves sufficient information for provenance-lineage pointer resolution (§5.3, AC #27). If not, any required tombstone-schema extension must be handled through the appropriate Section 1 architecture decision rather than silently redefining tombstone semantics in Section 5.

Each of these depends on architecture-design decisions and repository-level evidence not resolved at the requirements phase.

---

## 5.23 Final Requirements Status

### Cross-Section Audit (Post-Correction)

| Check | Result | Finding |
|---|---|---|
| **A. Section 1 contradiction check** | PASS | Section 5 references Section 1's storage, encryption, sync, recovery, audit, deletion, and tombstone mechanics without redefining them. The cloud-provider trust-boundary rule (§5.10.2) is consistent with Section 1 §1.3 and §1.34. Section 5 does not activate cloud sync. Open Decision #7 explicitly defers tombstone-sufficiency to Section 1's architecture phase. No contradiction found. |
| **B. Section 2 contradiction check** | PASS | Section 5 references Section 2's trust levels, lifecycle states, Promotion Authority Matrix, supersession model, namespace model, and quarantine semantics without redefining any of them. §5.5.3's trust-upgrade requirement delegates directly to Section 2 §2.3.1's Promotion Authority Matrix (corrected per audit F-01; no "equivalent" language remains). §5.14's trust-vs-lifecycle distinction is consistent with Section 2's model. No second promotion authority is created. No contradiction found. |
| **C. Section 3 contradiction check** | PASS | Section 5 explicitly distinguishes formation-time authentication (Section 3 §3.4) from post-admission provenance integrity (Section 5 §5.4), consistent with Section 3's scope. §5.4.3's provenance record model clarifies that original formation-time provenance (authenticated by Section 3) is immutable — governed updates are additions, not replacements. Section 5 does not create a second formation boundary. No contradiction found. |
| **D. Section 4 contradiction check** | PASS | Section 5 references Section 4's evidence-package requirements (§4.10) and grounding states (§4.14–§4.16) without redefining them. §5.5.7 explicitly confirms that Section 4 §4.6's PROVISIONAL handling applies to the ACTIVE+PROVISIONAL trust-reset case (corrected per audit F-02). §5.5.8 extends Section 4 §4.17's cache-consistency principle to trust metadata (corrected per audit F-13). Ownership matrix row split into retrieval-time vs pre-retrieval provenance (corrected per audit F-05). No contradiction found. |
| **E. Provenance ownership check** | PASS | Formation-time authentication: Section 3. Post-admission provenance integrity and provenance record model: Section 5. Retrieval-time evidence-package content: Section 4 §4.10 (sole owner). Pre-retrieval provenance preservation: Section 5 (sole owner). Storage-level provenance preservation: Section 1 (mechanics) + Section 5 (semantic integrity). Every provenance capability has exactly one owner. |
| **F. Trust ownership check** | PASS | Trust definitions: Section 2. Trust-level invariants: Section 2 (definitions), Sections 3, 4, 5 (enforcement in their respective domains). Post-admission trust transitions: Section 5 (delegates upgrades to Section 2 §2.3.1 directly). Supersession-caused trust changes: Section 2. No second trust taxonomy created. No second promotion authority created. |
| **G. Lifecycle ownership check** | PASS | Lifecycle model and all seven states: Section 2 (authoritative). Section 5 does not add states, does not create a parallel lifecycle engine, and explicitly preserves the QUARANTINED state as the governed container for tamper-flagged records. §5.5.7 confirms the ACTIVE+PROVISIONAL combination is not a new lifecycle state. |
| **H. Retrieval/grounding boundary check** | PASS | Section 5 does not own retrieval or grounding; it supplies trust/provenance semantics that Section 4 consumes. Section 4 owns evidence packaging, grounding decisions, and retrieval-time enforcement. §5.5.7 confirms Section 4 §4.6's existing PROVISIONAL handling governs the retrieval interaction — no new retrieval system. §5.5.8 extends Section 4 §4.17's cache-safety principle without creating a separate cache-management system. |
| **I. Cloud/local boundary check** | PASS | Section 1 owns all storage, sync, encryption, and recovery mechanics. Section 5 owns the semantic integrity of provenance/trust across those mechanics. No duplication of sync, outbox, encryption, or recovery requirements. |
| **J. Multi-agent identity check** | PASS | Section 5 §5.9 defines post-admission agent-identity integrity requirements without creating a second identity system, using Section 3's formation-time authentication principle as its reference. Section 4 §4.18's retrieval-authorization identity requirements remain unduplicated. |
| **K. Security invariant check** | PASS | §5.17 explicitly states all 17 applicable security invariants. Trust transitions, provenance repair, evidence invalidation, and tamper response cannot produce ExecutionGrant, modify PolicyAggregator, bypass ExecutionGate, elevate tier, authorize tools, authorize network access, modify feature flags, weaken safe mode, or reopen V7. |
| **L. V7 safety-boundary check** | PASS | No V7 component is referenced, touched, or weakened. The safety-boundary exclusion is stated in §5.17 and is not reopened anywhere in Section 5. |
| **M. Duplicate architecture check** | PASS | No second trust system, provenance-authentication system, lifecycle engine, audit system, memory service, secret scanner, promotion authority, namespace/authorization system, grounding engine, RAG system, TrajectoryStore, or ExecutionGate is introduced. Every Section 5 requirement is stated as a behavioral guarantee over the existing system, not as a new system to build alongside it. |

| Classification | Items |
|---|---|
| ALREADY OWNED | All Section 1–4 capabilities listed in §5.1 |
| REQUIREMENTS GAP (closed by Section 5) | All eight Section 5 responsibilities identified in §5.2.2 |
| DEFERRED | All seven ADR-S5-xx items in §5.21 |
| NOT NEEDED | All eleven items in §5.19 NOT NEEDED list |
| NON-COMPLIANT | None identified |

### Requirements Completeness Determination

**A. Requirements completeness — COMPLETE.** §5.3–§5.17 state behavioral guarantees that hold regardless of current implementation state. The provenance record model (§5.4.3) clarifies the mutability semantics. The ACTIVE+PROVISIONAL interaction (§5.5.7) is explicitly stated. The pending-review resolution bound (§5.7.4) prevents indefinite trust retention. Trust upgrades delegate directly to Section 2 §2.3.1's Promotion Authority Matrix (§5.5.3). The ownership matrix (§5.18) assigns exactly one owner per capability. The MUST/SHOULD/DEFERRED/NOT NEEDED classification (§5.19), acceptance criteria (§5.20, 32 criteria), ADR candidates (§5.21), cross-section audit (§5.23), and architectural invariants (§5.17) are internally consistent, non-duplicative of Sections 1–4, and complete as a requirements specification.

**B. Current implementation conformance — UNKNOWN; NOT A REQUIREMENTS GAP.** Whether CyberGuardian's actual implementation currently satisfies §5.3–§5.17 is not asserted here. No repository audit was performed in this session, consistent with the same caveat stated in Sections 2, 3, and 4. This does not block "requirements complete" status.

**C. Architecture design decisions — DEFERRED, BY DESIGN.** ADR-S5-01 through ADR-S5-07 (§5.21) and the seven open decisions (§5.22) are correctly left unresolved. Each is bounded by a stated behavioral requirement. Their deferral does not indicate incomplete requirements.

**D. Implementation authorization — NONE.** No code, configuration, feature flag, or V7 change is authorized by this document. Architecture design follows Owner approval. Implementation follows architecture design.

**E. Adversarial audit corrections — APPLIED.** All five MUST-FIX findings (F-01 through F-05) and all seven SHOULD-FIX findings (F-06 through F-13) from the independent adversarial audit have been addressed. No new substantive issue was introduced by the corrections.

---

```
SECTION 5 STATUS:
    REQUIREMENTS COMPLETE — READY FOR OWNER APPROVAL
```

Implementation is NOT authorized by this section. This section is the requirements and governance baseline that the later V8 architecture-design phase must satisfy. Owner review and explicit sign-off are required before this section is treated as approved.


Sections 1–4 remain authoritative. No V7 governance is reopened. No implementation is performed.

