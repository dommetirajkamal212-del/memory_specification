# SECTION 5 — TARGETED REQUIREMENTS CORRECTION REPORT

### CyberGuardian V8 — Memory Provenance & Trust

**Correction authority:** Independent Adversarial Requirements Audit (Verdict B: APPROVE WITH CONDITIONS)

---

## 1. Corrections Applied

| Finding | Severity | Affected Subsection(s) | Correction Summary |
|---|---|---|---|
| **F-01** | MUST-FIX | §5.5.3 (Upgrade row) | Replaced "the equivalent of the Promotion Authority Matrix" with direct delegation: "MUST pass through Section 2 §2.3.1's Promotion Authority Matrix directly." Added explicit prohibition: "Section 5 MUST NOT create, reproduce, approximate, or substitute for the Promotion Authority Matrix." Added bounded ADR escape for post-admission edge cases §2.3.1 does not directly address. |
| **F-02** | MUST-FIX | New §5.5.7 | Added "ACTIVE + PROVISIONAL Retrieval Interaction" subsection. States Section 4 §4.6's PROVISIONAL handling applies directly. ACTIVE+PROVISIONAL is explicitly not a new lifecycle state. Record is ineligible for current-truth grounding. Added AC #29. |
| **F-03** | MUST-FIX | New §5.4.3 | Added "Provenance Record Model" defining three-part model: (A) Original Formation-Time Provenance (immutable), (B) Governed Provenance History (additions only), (C) Current Provenance State (composition). Includes tamper-detection reconciliation. No schema mandated. Added 3 new MUSTs (#42-44). Added AC #30. |
| **F-04** | MUST-FIX | §5.7.4 | Added MUST: pending review MUST have a governed resolution bound. Added MUST NOT: resolution bound MUST NOT silently create a new trust level. Updated DEFERRED to include resolution-bound enforcement. Updated ADR-S5-04 description. Added 2 new MUSTs (#47-48). Added AC #31. |
| **F-05** | MUST-FIX | §5.18 (Ownership Matrix) | Split dual-ownership row "Retrieval provenance (what semantics must not be lost)" into two single-owner rows: "Retrieval-time evidence-package content" → Section 4 §4.10 (sole owner); "Pre-retrieval provenance preservation" → Section 5 (sole owner). Verified full matrix — every capability now has exactly one owner. |
| **F-06** | SHOULD-FIX | §5.15 | Clarified: Section 2 §2.4's "epistemic confidence" describes the conceptual basis of categorical trust classification. The "confidence" Section 5 distinguishes from trust is numeric/scalar confidence scoring. Trust is categorical; numeric confidence is not a substitute. |
| **F-07** | SHOULD-FIX | §5.11.2 | Promoted mislabeled "**SHOULD:** ... MUST still be distinguishable" to "**MUST:**". Updated §5.19 — moved from SHOULD list to MUST list (#49). |
| **F-08** | SHOULD-FIX | AC #12 | Replaced "identical" with preservation-with-annotation language: original formation-time provenance preserved unchanged; restoration event recorded as governed provenance annotation (§5.4.3); annotation is distinguishable from original formation event. |
| **F-09** | OPTIONAL | §5.3.3 (Note) | Added clarifying note: consolidation trust ceiling (lowest-source-trust default) is a Section 5 conservative requirement, not directly inherited from Section 2. Any future refinement must remain subordinate to §2.3.1 and must not permit automatic trust escalation. |
| **F-10** | SHOULD-FIX | §5.8.2 | Replaced "Immediately flag the affected record" with "Flag the affected record before next use." Preserved security guarantee: record MUST NOT continue to be served as trusted evidence until reviewed. Updated MUST #16 wording in §5.19. |
| **F-11** | SHOULD-FIX | §5.6.3 | Expanded PROVISIONAL evidence characterization. Added distinction: (a) newly formed PROVISIONAL has no completed verification evidence; (b) memory reset to PROVISIONAL from higher trust level retains original evidence reference in provenance record. PROVISIONAL status indicates evidence is under question, not that evidence never existed. |
| **F-12** | SHOULD-FIX | §5.7.3, §5.8.2, §5.19 | Resolved MUST/SHOULD inconsistency. Body text MUSTs ("Owner MUST be notifiable") are correct. Removed from SHOULD list. Added as MUST #50 and #51 in §5.19. Remaining SHOULDs (#1-3) are genuine SHOULDs. |
| **F-13** | SHOULD-FIX | New §5.5.8 | Added "Trust-Transition Cache Consistency" subsection. Mirrors Section 4 §4.17's lifecycle-cache safety principle, extended to trust metadata. No separate cache-management system created. Added MUST #46. Added AC #32. |
| **F-14** | OPTIONAL | §5.3.1 (Diagram) | Replaced single-chain diagram with two-part diagram showing derivation and supersession as separate, independent relationship types. Added explanatory paragraph. |
| **F-15** | OPTIONAL | ADR-S5-07 | Replaced "confidence annotation" with "provenance-quality annotation." Added "Must NOT … introduce a numeric confidence model." |
| **F-16** | OPTIONAL | §5.17 | Retained as-is. Redundancy in items 10-12 is acceptable for emphasis in a security-invariant list. No behavioral distinction is introduced by the redundancy. |
| **F-17** | OPTIONAL | New §5.12.5 | Added "Owner-Initiated Provenance Inspection" subsection. Owner may request Internal Security Provenance for dispute resolution through existing governed access mechanisms. No new authorization system created. |
| **F-19** | OPTIONAL | §5.22 (Open Decision #7) | Added explicit architecture dependency: determine during architecture design whether Section 1's tombstone representation preserves sufficient information for provenance-lineage pointer resolution. Any extension handled through Section 1 architecture decision. |

---

## 2. MUST-FIX Closure

| Finding | Status | Evidence |
|---|---|---|
| **F-01** | **CLOSED** | §5.5.3 Upgrade row now reads "MUST pass through Section 2 §2.3.1's Promotion Authority Matrix directly." All "equivalent of" language removed (verified by global search — zero matches). Bounded ADR escape for edge cases. MUST #41 in §5.19 reflects direct delegation. |
| **F-02** | **CLOSED** | New §5.5.7 explicitly states Section 4 §4.6 applies to ACTIVE+PROVISIONAL. Not a new lifecycle state. Ineligible for current-truth grounding. MUST #45 in §5.19. AC #29 added. |
| **F-03** | **CLOSED** | New §5.4.3 defines three-part provenance record model (original, governed history, current state). Tamper-detection reconciliation included. No schema mandated. MUSTs #42-44 in §5.19. AC #30 added. |
| **F-04** | **CLOSED** | §5.7.4 now contains MUST for governed resolution bound. MUST NOT for silent new trust level. ADR-S5-04 updated to include resolution-bound question. MUSTs #47-48 in §5.19. AC #31 added. |
| **F-05** | **CLOSED** | Ownership matrix row split into "Retrieval-time evidence-package content" (Section 4 sole owner) and "Pre-retrieval provenance preservation" (Section 5 sole owner). Matrix audited — every capability has exactly one owner. Cross-section audit check E confirms. |

---

## 3. SHOULD-FIX Closure

| Finding | Status | Evidence |
|---|---|---|
| **F-06** | **CLOSED** | §5.15 now explicitly distinguishes Section 2 §2.4's "epistemic confidence" (categorical classification basis) from "numeric/scalar confidence scoring." No terminology loop remains. |
| **F-07** | **CLOSED** | §5.11.2 changed from "**SHOULD:**" to "**MUST:**". Moved to MUST list as #49 in §5.19. No MUST inside a SHOULD classification remains. |
| **F-08** | **CLOSED** | AC #12 replaced "identical" with "original formation-time provenance preserved unchanged; restoration event recorded as governed provenance annotation; annotation is distinguishable from original formation event." Consistent with §5.10.4 and §5.4.3. |
| **F-10** | **CLOSED** | §5.8.2 item 1 changed from "Immediately flag" to "Flag the affected record before next use." MUST #16 in §5.19 updated to "flag the record before it can next be served." No synchronous architecture requirement imposed. |
| **F-11** | **CLOSED** | §5.6.3 expanded with explicit characterization of reset-to-PROVISIONAL case: original evidence reference remains in provenance record; PROVISIONAL status means evidence is under question, not that evidence never existed. References §5.4.3. |
| **F-12** | **CLOSED** | Body text MUSTs retained ("Owner MUST be notifiable"). Removed SHOULD #5 and #6 from SHOULD list. Added as MUST #50 and #51 in §5.19. No MUST/SHOULD inconsistency remains. |
| **F-13** | **CLOSED** | New §5.5.8 added. Trust-transition cache consistency mirrors §4.17 principle. No separate cache system. MUST #46 in §5.19. AC #32 added. |

---

## 4. Optional Findings

| Finding | Status | Evidence |
|---|---|---|
| **F-09** | Acknowledged | §5.3.3 note added: consolidation trust ceiling is a Section 5 requirement, not inherited from Section 2. Future ADR refinement possible, subordinate to §2.3.1. |
| **F-14** | Clarified | §5.3.1 diagram split into derivation and supersession as separate relationships. Explanatory paragraph added. |
| **F-15** | Corrected | ADR-S5-07 "confidence annotation" replaced with "provenance-quality annotation." |
| **F-16** | Retained as-is | §5.17 items 10-12 redundancy noted but retained for security emphasis. No new semantic distinction introduced. |
| **F-17** | Included | New §5.12.5 added: Owner-initiated provenance inspection through existing governed access mechanisms. No new authorization system. |
| **F-19** | Acknowledged | §5.22 Open Decision #7 added: tombstone sufficiency for lineage-pointer resolution is a Section 1 architecture dependency. |

---

## 5. Updated Requirement Counts

| Classification | Count | Change from Pre-Correction |
|---|---|---|
| **MUST** | **51** | +10 (3 from §5.4.3, 1 from §5.5.7, 1 from §5.5.8, 2 from §5.7.4, 1 promoted from SHOULD per F-07, 2 promoted from SHOULD per F-12) |
| **SHOULD** | **3** | -3 (1 promoted to MUST per F-07, 2 promoted to MUST per F-12) |
| **DEFERRED** | **9** | unchanged |
| **NOT NEEDED** | **11** | unchanged |

Every requirement appears in exactly one classification. No duplicate classifications remain.

---

## 6. Updated Acceptance Criteria

**Total: 32** (was 28; 4 added, 1 modified)

### Modified
- **AC #12**: "identical" replaced with preservation-with-annotation language per F-08.

### Added
- **AC #29**: ACTIVE + PROVISIONAL retrieval behavior (per F-02).
- **AC #30**: Original provenance survives governed updates (per F-03).
- **AC #31**: Pending-review resolution bound (per F-04).
- **AC #32**: Trust-transition cache consistency (per F-13).

Every new MUST requirement has a corresponding acceptance criterion where the requirement is behaviorally testable.

---

## 7. Updated Ownership Matrix Result

**Every capability has exactly one owner or is explicitly marked as deferred / future.**

The dual-ownership row identified by F-05 has been split:

| Old Row | New Row(s) | Owner |
|---|---|---|
| "Retrieval provenance (what semantics must not be lost)" — Section 4 + Section 5 | "Retrieval-time evidence-package content (what to carry at retrieval)" | Section 4 §4.10 (sole owner) |
| | "Pre-retrieval provenance preservation (what must survive to be available for retrieval)" | Section 5 (sole owner) |

Full matrix re-audited. No other dual-ownership rows found. All deferred items explicitly reference their ADR.

---

## 8. Final Cross-Section Audit

| Check | Result | Evidence |
|---|---|---|
| **A. Section 1 consistency** | **PASS** | No redefining of storage/sync/encryption/recovery/audit/deletion/tombstone mechanics. Cloud trust boundary (§5.10.2) consistent with §1.3/§1.34. Open Decision #7 defers tombstone sufficiency to Section 1. |
| **B. Section 2 consistency** | **PASS** | Trust levels, lifecycle states, Promotion Authority Matrix, supersession, namespace, quarantine — all referenced, none redefined. §5.5.3 delegates directly to §2.3.1 (F-01 closed). No second promotion authority. |
| **C. Section 3 consistency** | **PASS** | Formation-time authentication (§3.4) vs post-admission integrity (§5.4) explicitly distinguished. §5.4.3 clarifies original provenance immutability. No second formation boundary. |
| **D. Section 4 consistency** | **PASS** | §5.5.7 confirms §4.6 PROVISIONAL handling for ACTIVE+PROVISIONAL (F-02 closed). §5.5.8 extends §4.17 cache-safety to trust metadata (F-13 closed). Ownership matrix split corrected (F-05 closed). |
| **E. Provenance ownership** | **PASS** | Every provenance capability has exactly one owner: formation-time auth → Section 3; post-admission integrity → Section 5; retrieval-time evidence-package → Section 4; pre-retrieval preservation → Section 5; storage mechanics → Section 1. |
| **F. Trust ownership** | **PASS** | Trust definitions → Section 2. Trust transitions → Section 5 (upgrades delegate to §2.3.1 directly). No second taxonomy. No second promotion authority. |
| **G. Lifecycle ownership** | **PASS** | All seven lifecycle states → Section 2. No new states. QUARANTINED reused for tamper-flagging. ACTIVE+PROVISIONAL is not a new state. |
| **H. Retrieval/grounding boundary** | **PASS** | Section 5 supplies trust/provenance semantics; Section 4 owns retrieval and grounding. §5.5.7 uses Section 4's existing PROVISIONAL handling. §5.5.8 extends §4.17 principle without new cache system. |
| **I. Cloud/local boundary** | **PASS** | Section 1 owns all storage/sync/encryption/recovery mechanics. Section 5 owns semantic integrity across those mechanics. No duplication. |
| **J. Multi-agent identity** | **PASS** | §5.9 defines post-admission identity integrity without creating a second identity system. Section 4 §4.18 retrieval-authorization identity requirements unduplicated. |
| **K. Security invariants** | **PASS** | §5.17 states 17 security invariants. Trust transitions, provenance repair, evidence invalidation, tamper response cannot produce ExecutionGrant, modify PolicyAggregator, bypass ExecutionGate, or elevate tier. |
| **L. V7 safety boundary** | **PASS** | No V7 component referenced, touched, or weakened. Safety-boundary exclusion stated in §5.17 and not reopened. |
| **M. Duplicate architecture** | **PASS** | No second trust system, lifecycle engine, audit system, promotion authority, memory service, secret scanner, authorization system, or ExecutionGate introduced. |

---

## 9. Final Requirements Status

```
REQUIREMENTS COMPLETE — READY FOR OWNER APPROVAL
```

**Justification:**
- All 5 MUST-FIX findings (F-01 through F-05): **CLOSED**
- All 7 SHOULD-FIX findings (F-06, F-07, F-08, F-10, F-11, F-12, F-13): **CLOSED**
- All 6 optional findings (F-09, F-14, F-15, F-16, F-17, F-19): appropriately addressed
- No new substantive issue introduced by corrections
- No V7 component modified, weakened, or reopened
- No second system of any kind created
- No execution authority granted
- No implementation performed
- Cross-section audit: 13/13 PASS

The corrected document is structurally complete, internally consistent, non-duplicative of Sections 1–4, safe, testable, and architecturally neutral.

---

**No implementation is authorized.** This report is a requirements-correction verification artifact only.
