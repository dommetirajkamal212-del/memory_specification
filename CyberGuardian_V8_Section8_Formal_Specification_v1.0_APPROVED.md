# CYBERGUARDIAN V8 — SECTION 8
# SECURITY, ENCRYPTION & KEY MANAGEMENT
## FORMAL REQUIREMENTS SPECIFICATION — v1.0 (OWNER APPROVED BASELINE)


---

## 1. Document Control

| Field | Value |
|---|---|
| **Document** | V8 Memory System — Section 8: Security, Encryption & Key Management |
| **Document type** | Formal requirements specification (behavioral / cryptographic contract) |
| **Version** | 1.0 — Approved Requirements Baseline |
| **Date** | 2026-10-05 |
| **Author role** | Requirements engineer (formal specification author) |
| **Controlling source** | Section 8 Research & Requirements Discovery Package (Gemini research), hereafter **RP** |
| **Authoring instruction** | Section 8 Formal Specification Authoring prompt, hereafter **AP** |
| **Governance sequence** | Gemini (research/discovery) → Requirements Engineer (v0.1 specification, with pre-draft compliance audit) → ChatGPT (independent audit) → Requirements Engineer (v0.2 targeted correction pass) → ChatGPT (final audit) → Requirements Engineer (v0.3 targeted final correction pass) → ChatGPT (final audit) → Requirements Engineer (v0.4 targeted final correction pass) → ChatGPT (final audit) → Requirements Engineer (v0.5 targeted correction pass) → ChatGPT (final audit) → Requirements Engineer (v0.6 targeted correction pass) → ChatGPT (final audit — READY FOR OWNER APPROVAL) → **Project Owner (EXPLICIT OWNER APPROVAL — v1.0 Approved Baseline)** |
| **Status** | **OWNER APPROVED — SPECIFICATION BASELINE ONLY** |
| **Governance** | **SECTION 8 REQUIREMENTS CLOSED** |
| **Implementation status** | **NOT AUTHORIZED** |
| **Architecture design status** | **NOT AUTHORIZED** |
| **Open Decisions** | OD-S8-03, OD-S8-04 (carried forward unchanged) |
| **Open Gaps** | GAP-S8-03 through GAP-S8-09 (including GAP-S8-09, carried forward unchanged) |
| **Next Stage** | SECTION 9 — RESEARCH / SPECIFICATION WORK ONLY (awaiting explicit instruction) |

### 1a. Owner Approval Record

**Approval status:** OWNER APPROVED — SPECIFICATION BASELINE.
**Approval scope:** The Section 8 requirements specification baseline — REQ-S8-001 through REQ-S8-012 as written in this document, their traceability (§27), the Cross-Section Dependency Matrix (§5.1, §18), the Ownership Matrix (§21), and the closure of OD-S8-01 (OPTION 1) and OD-S8-02 (OPTION B) — is explicitly approved by the Project Owner as the official requirements baseline for Section 8.
**Approved baseline version:** v1.0, promoted from the final corrected draft v0.6.
**Prior baseline version:** Section 8 v0.6 — Corrected Draft.
**Final audit decision referenced:** Independent ChatGPT final audit of Section 8 v0.6 — **READY FOR OWNER APPROVAL**.
- Audit findings: The remaining nonce/IV consistency issue was resolved in v0.6. REQ-S8-004 remains MUST. Deterministic and randomized nonce/IV constructions are properly decoupled. No blocking specification defect remains. No implementation or architecture implementation is authorized.
**Owner decision date:** 2026-10-05.
**Explicit Owner approval:** I, the project owner, explicitly APPROVE CyberGuardian V8 Section 8 (Security, Encryption & Key Management) based on the final ChatGPT audit of Section 8 v0.6.

**What this approval explicitly does NOT do:**
- Does NOT authorize implementation, coding, or deployment.
- Does NOT authorize architecture design or architecture implementation.
- Does NOT close OD-S8-03 or OD-S8-04 (both remain OPEN).
- Does NOT close GAP-S8-03 through GAP-S8-09 (all remain OPEN, including GAP-S8-09).
- Does NOT resolve dependencies belonging to Section 9 (sync/DR), Section 10 (deletion/retention), Section 11 (conflict/arbitration), Section 13 (privacy/owner control), Section 15 (observability/audit), or Section 17 (disaster recovery).
- Does NOT authorize any change to V7 governance, `PolicyAggregator`, `ExecutionGrant`, `ExecutionGate`, `TurnContext`, `ToolRegistry`, tiers, sandbox, approval, whitelist/policy, or trajectory infrastructure (V7 remains frozen).
- Does NOT alter Section 2 §2.8 namespace ownership (Section 2 owns namespace taxonomy; Section 8 provides cryptographic key separation only).
- Does NOT alter existing ACL/authorization architecture (Section 2 §2.8 policy and Sections 3/4 enforcement remain authoritative; Section 8 does not create a second authorization system).
- Does NOT alter Section 5 provenance/trust ownership (Section 5 owns provenance schemas and categorical trust; Section 8 provides cryptographic sealing primitives only).
- Does NOT introduce any duplicate security, audit, memory, lifecycle, or key-management system.
- Does NOT convert any SHOULD requirement into MUST (REQ-S8-011 and REQ-S8-012 remain SHOULD).
- Does NOT claim that any unresolved acceptance criteria or cross-section dependency question is solved.

**What remains open, carried forward unchanged by this approval:**
- **OD-S8-03:** Maximum permissible DEK cache TTL during KPI unavailability (architecture-design decision).
- **OD-S8-04:** Whether field-level encryption (REQ-S8-011 SHOULD) should be elevated to MUST for specific field categories (e.g., credentials; depends on Section 13).
- **GAP-S8-03 through GAP-S8-09:** All non-blocking open gaps in the Gap Register (§26) remain OPEN, including **GAP-S8-09** (Backup/replica cryptographic-erasure coordination across independently-keyed copies).

**Next Stage:**
- **SECTION 9 — RESEARCH / SPECIFICATION WORK ONLY** (awaiting explicit Owner instruction; Section 9 must begin with source research and ownership reconciliation, not coding or implementation).

---

### 1.1 Source Citation Key

| Tag | Meaning |
|---|---|
| **RP§n** | Part *n* of the Research Package |
| **RP-CAND-nnn** | Candidate requirement CAND-S8-nnn from Research Package Part 17 |
| **AP§n** | Section *n* of the Authoring Prompt |
| **S1–S7 §x** | A frozen Section 1–7 specification clause |
| **V7** | Frozen V7 governance (PolicyAggregator, ExecutionGrant, ExecutionGate, TurnContext, tiers, sandbox, approval, whitelist/policy, trajectory infrastructure, ToolRegistry) |
| **OD-S8-nn** | Owner Decision for Section 8 |
| **NIST/RFC/OWASP** | External standards as cited |

### 1.2 Source Integrity Notice

The Research Package (Gemini) was supplied in full. Five factual corrections were applied during the pre-draft compliance audit:

1. **Section 1 encryption:** RP states "NOT ESTABLISHED BY SUPPLIED SOURCES." **Correction:** Section 1 §1.22–§1.25 already establish encryption at rest, key protection, key recovery, and key rotation. Section 8 extends with specifics Section 1 defers.
2. **Memory taxonomy "procedural":** RP references a "procedural" tier. **Correction:** Section 2 §2.2 defines Episodic, Semantic, Profile, Project, Working/Session. No "procedural" tier exists.
3. **Section 5 "quantitative trust scoring":** RP references quantitative trust scoring. **Correction:** Section 5 §5.15 defines trust as CATEGORICAL (OWNER_STATED, SYSTEM_VERIFIED, AGENT_OBSERVED, PROVISIONAL). No numeric scoring exists or is required.
4. **Section 7 namespace/ACL ownership:** RP assigns namespace hierarchies and ACLs to Section 7. **Correction:** Per OD-S7-05 (CLOSED), Section 2 §2.8 owns namespace taxonomy; Section 7's scope is limited to peer-agent Trajectory visibility.
5. **Secret scanning:** RP proposes "prohibit storing raw secrets in memory records." **Correction:** Already owned by Section 1 §1.7 (pre-formation secret scan). Section 8 does not duplicate.

### 1.3 Owner Decisions Incorporated

| Decision | Resolution | Impact |
|---|---|---|
| **OD-S8-01** (Vector Search) | **OPTION 1** (exact selection from Gemini research): Vector indexes operate on plaintext in protected in-memory buffers at runtime; receive at-rest encryption when persisted. | Resolves CAND-S8-013/GAP-S8-01. No encrypted-vector-search requirement. |
| **OD-S8-02** (Key Provider) | **OPTION B — HOST-PROVIDED KEY PROVIDER**: The Memory System defines a vendor-neutral Key Provider Interface contract; the host environment injects a concrete implementation. No embedded reference KMS. | Resolves CAND-S8-014/GAP-S8-02. Enforces standalone reusability. |

---

## 2. Purpose

Section 8 defines the cryptographic security requirements for the V8 Memory System: how persistent memory content is protected at rest, how cryptographic key material is governed across its lifecycle, and how the Memory System's cryptographic boundaries interface with the security-relevant capabilities already owned by Sections 1–7.

Its purpose is to ensure that durable memory records, provenance metadata, index structures, and operational logs are cryptographically protected against unauthorized disclosure, unauthorized modification, and undetectable tampering — while maintaining the standalone, host-neutral reusability of the Memory System component.

Section 8 is a **cryptographic security specification**. It is not an execution authority, an authorization system, a namespace model, or a privacy-governance framework.

---

## 3. Scope

Section 8 owns:

1. **AEAD cipher-class requirements** for data at rest (extending Section 1 §1.22's deferred architecture-design decision).
2. **Envelope Encryption architecture** (DEK/KEK hierarchy).
3. **Algorithm agility and envelope versioning**.
4. **Nonce/IV governance** (construction and reuse controls).
5. **Vendor-neutral Key Provider Interface (KPI)** contract.
6. **Key lifecycle governance** (state machine, cryptoperiods, rotation models).
7. **Cryptographic erasure** mechanism (key destruction for sanitization).
8. **Namespace cryptographic isolation** (key-to-namespace binding, interfacing with Section 2 §2.8).
9. **Provenance cryptographic sealing** interface (HMAC/signature primitives for Section 5 tamper-detection).
10. **Fail-closed security** semantics.
11. **Security audit event definitions** (emitted to Section 1 §1.16's canonical infrastructure).
12. **Minimum transport security constraints** (for Section 9's future sync transport).

---

## 4. Non-Goals

Section 8 does **not**:

- Redesign storage engine layouts, serialization, WAL structures, or disk I/O (Section 1).
- Redefine memory taxonomy, lifecycle states, trust levels, or promotion authority (Section 2).
- Redefine write admission, formation boundary, ingestion filters, or deduplication (Section 3).
- Alter retrieval algorithms, vector indexing, similarity scoring, ranking, or context-window packing (Section 4).
- Redefine provenance schemas, lineage data structures, trust categories, trust-transition governance, or tamper-detection requirements (Section 5).
- Alter domain-separation boundaries, state partitioning, or freshness semantics (Section 6).
- Define namespace taxonomy, namespace creation, ACL models, permission schemas, or inter-agent communication protocols (Section 2 §2.8 / Section 7).
- Define deletion policy, tombstone lifecycles, retention schedules, or forgetting commands (Section 10).
- Define synchronization protocols, replication mechanics, or disaster-recovery sequencing (Section 9/17).
- Define privacy governance, consent models, data minimization, or regulatory compliance (Section 13).
- Define observability infrastructure, telemetry pipelines, log aggregation, or alerting (Section 15).
- Create a second memory system, provenance system, audit system, authorization system, identity system, lifecycle engine, namespace model, or execution-authority mechanism.
- Mandate a specific cloud provider, KMS vendor, HSM vendor, or identity provider.
- Mandate a specific programming language, database schema, serialization format, or API framework.
- Authorize, approve, or admit any action, or weaken any V7 control.

---

## 5. Architectural Context

### 5.1 Frozen Dependencies

| Authority | What Section 8 relies on | What Section 8 must not do |
|---|---|---|
| **Section 1** (§1.22–§1.25, §1.16) | Encryption-at-rest requirement; key-protection requirement; key-rotation/revocation requirement; audit infrastructure | Redefine encryption-at-rest scope; redefine key storage prohibition; create a second audit logger |
| **Section 2** (§2.2, §2.4, §2.5, §2.8) | Memory taxonomy (5 classes); trust levels (categorical); lifecycle states; namespace model (5-tier) | Redefine memory classes, trust levels, lifecycle states, or namespace taxonomy |
| **Section 3** (§3.2–§3.6, §3.14) | Formation boundary (write admission); formation audit events | Inspect semantic payload content; execute write admission filters |
| **Section 4** (§4.4, §4.10, §4.21) | Retrieval pipeline; evidence packages; retrieval audit events | Alter retrieval scoring, indexing structures, or ranking |
| **Section 5** (§5.4, §5.8, §5.9, §5.16) | Provenance integrity requirements; tamper-detection requirement (ADR-S5-03 defers mechanism); agent-identity integrity | Redefine provenance schema, trust categories, or tamper-detection requirements |
| **Section 6** (§7, §8, §17) | Domain separation boundaries (Memory/RAG/Live State/Trajectory); contamination defenses | Alter domain classification or state-partitioning rules |
| **Section 7** (REQ-S7-001, REQ-S7-002) | Non-duplication of namespace/ACL models; private Trajectory isolation | Define namespace topology or ACL logic |
| **V7** | PolicyAggregator, ExecutionGrant, ExecutionGate, TurnContext, ToolRegistry — all frozen | Replace, duplicate, weaken, or bypass any V7 component |

### 5.2 Standalone Component Boundary

The V8 Memory System is a **standalone reusable component** designed to operate across diverse host environments. Therefore:

- Section 8 MUST NOT hardcode integration with any specific cloud KMS, HSM, identity provider, or host platform service.
- Section 8 MUST define its external key-management dependency through a vendor-neutral Key Provider Interface (§11).
- Section 8 MUST NOT assume the existence of CyberGuardian-specific infrastructure, services, or daemons beyond what Sections 1–7 specify.
- The host environment is responsible for injecting a concrete Key Provider implementation at system initialization.

### 5.3 Classification of Normative Statements

| Class | Meaning | Count |
|---|---|---|
| **REQ-S8-nnn** | Formal requirements (MUST or SHOULD) | 12 |
| **BC-S8-nn** | Boundary constraints restating frozen V7 governance and non-duplication obligations | 4 |
| **SC-S8-nn** | Specification self-constraints (implementation independence, standalone boundary) | 2 |

---

## 6. Terminology

| Term | Definition | Source |
|---|---|---|
| **Data Encryption Key (DEK)** | A symmetric key generated locally by the Memory System's cryptographic engine to encrypt a memory record payload or index structure directly. | NIST SP 800-175B Rev. 1 |
| **Key-Encryption Key (KEK)** | A key that wraps (encrypts) DEKs. KEKs are managed by the Key Provider. | NIST SP 800-175B Rev. 1 |
| **Envelope Encryption** | An encryption architecture where payloads are encrypted under DEKs, and DEKs are wrapped under KEKs. The wrapped DEK is stored alongside the ciphertext. | NIST SP 800-175B Rev. 1 |
| **Authenticated Encryption with Associated Data (AEAD)** | An encryption mode that provides both confidentiality and integrity/authenticity in a single operation, binding ciphertext to associated unencrypted metadata. | NIST SP 800-38D |
| **Key Provider Interface (KPI)** | A vendor-neutral abstract contract through which the Memory System accesses KEK-mediated key-management operations (wrap, unwrap, rotate, destroy) and key-state queries. | This specification (§11) |
| **Cryptoperiod** | The time span during which a specific cryptographic key is authorized for use. | NIST SP 800-57 Part 1 Rev. 5 |
| **Cryptographic Erasure (CE)** | Sanitization by irrevocable destruction of the cryptographic key, rendering all ciphertext encrypted under that key permanently unrecoverable. | NIST SP 800-88 Rev. 2 (current normative; supersedes Rev. 1, withdrawn 2025-09-26) |
| **Nonce / Initialization Vector (IV)** | A parameter passed to an AEAD encryption operation under a given key to ensure distinct ciphertexts, satisfying either deterministic uniqueness by construction or bounded collision probability per the applicable cipher standard. | NIST SP 800-38D, RFC 8439 |
| **Additional Authenticated Data (AAD)** | Data authenticated (integrity-protected) but not encrypted, binding the ciphertext to contextual metadata. | NIST SP 800-38D |
| **Namespace** | As defined in Section 2 §2.8 — one of five tiers: Owner, Project, Agent-scoped, Task/Episodic, Private/Local-Only. | Section 2 §2.8 |

---

## 7. Encryption Architecture Contract

### 7.1 At-Rest Encryption

Section 1 §1.22 requires encryption at rest for all durable artifacts. Section 8 specifies the *cryptographic standard* that satisfies this requirement:

**All persistent memory records, write-ahead logs, transaction journals, persistent index structures, and persistent cache databases MUST be encrypted at rest using an Authenticated Encryption with Associated Data (AEAD) cipher suite** (REQ-S8-001).

Plaintext persistence of memory content to durable media is prohibited.

### 7.2 Envelope Encryption

The encryption architecture MUST implement a two-tier Envelope Encryption model (REQ-S8-002):

1. **Data Encryption Keys (DEKs):** Symmetric keys generated locally by the cryptographic engine. Each DEK encrypts one or more memory record payloads directly.
2. **Key-Encryption Keys (KEKs):** Managed by the Key Provider (§11). KEKs wrap DEKs using approved key-wrapping algorithms. The wrapped DEK is stored alongside the ciphertext in the envelope header.

DEKs MUST NOT be written to persistent storage in unwrapped (plaintext) form.

### 7.3 Envelope Header

Every encrypted memory record MUST include an unencrypted, authenticated metadata envelope header containing, at minimum:

1. **Envelope specification version** (e.g., `v1`).
2. **Cipher suite identifier** (e.g., `AES-256-GCM`).
3. **Key identifier** identifying the KEK used to wrap the payload DEK.
4. **KEK version number.**
5. **Wrapped DEK** (ciphertext).
6. **Nonce / IV.**
7. **AAD binding:** The Additional Authenticated Data MUST bind the ciphertext to contextual metadata (at minimum: record identifier, namespace identifier) to prevent ciphertext relocation attacks.

The envelope header is integrity-protected by the AEAD authentication tag but not encrypted. The exact field layout, serialization format, and byte ordering are architecture-design decisions.

### 7.4 Algorithm Agility

The encryption subsystem MUST support **algorithm agility** (REQ-S8-003): the ability to evolve cipher suites across deployments without requiring invasive storage migrations. The envelope versioning header (§7.3) enables this by explicitly identifying the cipher suite and key version used for each stored record.

**Approved AEAD primitives** (requirements-level, not implementation mandates):

- **AES-256-GCM** (NIST SP 800-38D) — primary.
- **ChaCha20-Poly1305** (RFC 8439) — approved alternative for environments lacking hardware AES acceleration.

**Prohibited:** Unauthenticated modes (ECB, CBC without independent MAC), deprecated ciphers (3DES, RC4), and broken hash functions (MD5, SHA-1 for integrity purposes).

The specific approved cipher list is an architecture-design decision that MUST satisfy the above constraints. Algorithm agility MUST NOT be used as a mechanism to introduce prohibited or unauthenticated ciphers.

### 7.5 Nonce/IV Construction and Governance

In AEAD ciphers (including AES-GCM and ChaCha20-Poly1305), repeating a nonce/IV under the same cryptographic key degrades security, completely compromising confidentiality and enabling message forgery. The architecture MUST employ an approved nonce/IV construction strategy (ADR-S8-03) governing nonce generation under each DEK (REQ-S8-004).

The architecture MUST implement one of the following construction models:

- **Deterministic construction:** Guarantees nonce uniqueness deterministically by construction for every encryption operation under a given DEK (e.g., monotonic counters or sequence-based IVs per NIST SP 800-38D §8.2.1 / RFC 8439), backed by persistent state-management controls that prevent counter reuse or rollback across system restarts or state restores; **OR**
- **Randomized / pseudorandom construction:** Generates nonces from an approved CSPRNG governed by strict cipher-specific invocation limits and cryptoperiod rotation (per NIST SP 800-38D §8.2.2 / RFC 8439) so that nonce-collision probability under the same DEK remains within the permitted cryptographic security bound. Because randomized generation does not mathematically guarantee zero collision probability, mandatory invocation bounds and key-rotation cryptoperiods MUST be strictly enforced; **OR**
- **Hybrid construction:** Combines deterministic state and pseudorandom fields to prevent collisions across distributed or partitioned components.

The nonce is stored unencrypted within the envelope header.

### 7.6 Key Separation

Cryptographic keys MUST be segregated by functional role:

- Keys used for storage encryption MUST NOT be reused for transport security, digital signatures, or backup archives.
- Keys used for provenance sealing (§14) MUST be distinct from record-encryption keys.

### 7.7 Vector Index Encryption (OD-S8-01 Applied)

Per Owner Decision OD-S8-01 (OPTION 1): vector embedding similarity indexes operate on plaintext in protected in-memory buffers at runtime. When persisted to durable storage, vector index structures receive the same AEAD at-rest encryption as all other persistent artifacts (REQ-S8-001).

Section 8 MUST NOT alter Section 4's retrieval algorithms, similarity scoring, or indexing structures. The decryption-to-memory and memory-protection mechanism is an architecture-design decision.

### 7.8 Dual-Layer Encryption (Record and Field)

**Record-level encryption** (the AEAD envelope) is the baseline and is MUST (REQ-S8-001).

**Field-level encryption** for designated sensitive attributes SHOULD be supported as a defense-in-depth layer (REQ-S8-011), subject to the constraint that field-level encryption MUST NOT prevent governed local retrieval capabilities (Section 1 §1.22's FTS5-preservation requirement). Fields requiring field-level encryption are identified by Section 2 classification or Section 13 privacy policies — Section 8 provides the cryptographic primitive, not the identification logic.

---

## 8. Minimum Transport Security Constraints

For any network transport of memory content (cloud synchronization, inter-node replication, remote memory operations — owned by Section 9 when supplied):

- Transport channels MUST use TLS 1.3 or higher (RFC 8446).
- Mutual authentication (mTLS) MUST be enforced across node boundaries.
- Memory payloads MUST be envelope-encrypted end-to-end; intermediate relays MUST NOT receive payload decryption keys.

Section 8 defines these as minimum constraints. The synchronization protocol, replication schedule, and transport implementation are Section 9's responsibility.

---

## 9. Backup and Snapshot Protection

Backup and snapshot archives of memory data MUST be encrypted prior to persistence using dedicated Backup KEKs that are distinct from active runtime KEKs (key separation, §7.6).

Section 8 defines the cryptographic requirement. Backup scheduling, retention policy, and disaster-recovery sequencing are Section 9/Section 17's responsibility.

---

## 10. Log and Diagnostic Security

The cryptographic engine MUST NOT emit into any log, trace, diagnostic output, or error message:

- Plaintext memory record content.
- Unwrapped DEKs or KEKs.
- Nonce/IV values paired with key material.
- CSPRNG internal state or seed material.
- Raw authentication tokens or credentials.

Security audit events (§16) MUST record operational metadata (timestamp, event type, key identifier, namespace, result status) without exposing key material or plaintext content.

---

## 11. Key Provider Interface Contract

### 11.1 Design Principle

Per OD-S8-02 (OPTION B — HOST-PROVIDED KEY PROVIDER), the Memory System defines a **vendor-neutral, abstract Key Provider Interface (KPI)** that decouples the cryptographic engine from any specific KMS, HSM, or key-storage implementation (REQ-S8-005).

The host environment or deployment wrapper is responsible for injecting a concrete KPI implementation at system initialization. The Memory System MUST NOT hardcode integration with AWS KMS, Google Cloud KMS, Azure Key Vault, HashiCorp Vault, PKCS#11 HSM, or any other specific vendor.

### 11.2 Required KPI Operations

The KPI contract MUST support, at minimum, the following operations:

| Operation | Description | Responsibility Boundary |
|---|---|---|
| **wrap_dek** | Wrap (encrypt) a locally-generated DEK under the currently active KEK | KPI performs the wrapping using host-managed KEK material. The Memory System supplies the plaintext DEK; the KPI returns the wrapped DEK. |
| **unwrap_dek** | Unwrap (decrypt) a wrapped DEK using the identified KEK version | KPI performs the unwrapping using host-managed KEK material. The KPI returns the plaintext DEK to the Memory System. |
| **rotate_kek** | Initiate rotation of the active KEK to a new version | KPI manages KEK generation and version transitions within the host Key Provider boundary. |
| **get_kek_metadata** | Retrieve metadata (version, state, cryptoperiod bounds) for a KEK | KPI returns metadata; the Memory System enforces lifecycle-state compliance (§13). |
| **destroy_wrapped_dek** | Irrevocably destroy a wrapped DEK such that the key material is permanently unusable and all subsequent unwrap attempts for this key identifier fail permanently (for cryptographic erasure, §12) | KPI destroys the wrapped key material under its management according to the host's destruction semantics. The Memory System separately zeroizes any locally-held plaintext DEK copy. |
| **destroy_kek** | Irrevocably destroy a specific KEK within the host Key Provider boundary (for cryptographic erasure, §12) | KPI destroys KEK material. All wrapped DEKs under this KEK become permanently un-unwrappable. |
| **get_key_state** | Query the lifecycle state of a key (§13) | KPI returns the current state; the Memory System enforces state-dependent operation restrictions. |

**DEK generation responsibility:** DEK material is generated locally by the Memory System's cryptographic engine using an approved CSPRNG (consistent with §6 and §7.2). The KPI does not generate DEKs. The KPI's role begins at wrapping: the Memory System generates a DEK, uses it for AEAD encryption, and then submits it to the KPI for wrapping under the active KEK before the wrapped DEK is persisted in the envelope header.

**DEK destruction responsibility:** Cryptographic erasure (§12) involves two coordinated actions: (a) the Memory System zeroizes any locally-held plaintext DEK material from its own memory/cache, and (b) the KPI irrevocably destroys the wrapped DEK via `destroy_wrapped_dek`, ensuring all subsequent unwrap attempts for the destroyed key identifier fail permanently.

### 11.3 KPI Behavioral Contract

- The KPI MUST return the key lifecycle state (§13) for any requested key. The cryptographic engine MUST NOT use a key in a state that prohibits the requested operation (e.g., encrypt with a Deactivated key).
- The KPI MUST reject **protect operations** (wrap) for Compromised or Destroyed keys.
- The KPI MUST reject **all operations** (wrap and unwrap) for Destroyed keys.
- For Compromised keys, the KPI MUST permit **process operations** (unwrap) only when the request includes an elevated-authorization indicator, and MUST emit a high-severity audit event for every such operation. This enables the emergency data-recovery and re-encryption workflow defined in §13.1 and §13.2 (Compromised → Destroyed transition requires emergency re-encryption of affected records). Without elevated authorization, the KPI MUST reject the unwrap request.
- The KPI MUST support concurrent access from the Memory System's read and write paths.
- The KPI MUST NOT expose unwrapped KEK material to the Memory System process. The Memory System receives unwrapped DEKs; KEKs remain within the Key Provider boundary.
- If the KPI is unreachable, the Memory System MUST fail-closed (§15).

### 11.4 KPI Independence

The KPI is an abstract behavioral contract. It does not mandate:
- A specific wire protocol (gRPC, REST, PKCS#11, KMIP).
- A specific programming-language interface.
- A specific authentication mechanism between the Memory System and the Key Provider.
- A specific key-storage technology.

The concrete KPI implementation is the host environment's responsibility and is outside this specification's scope.

---

## 12. Cryptographic Erasure

### 12.1 Mechanism

The Memory System MUST support **Cryptographic Erasure (CE)** as a sanitization mechanism (REQ-S8-007): irrevocable destruction (zeroization) of a DEK renders all ciphertext encrypted under that specific key permanently unrecoverable on any media where that key was the sole protection.

> **Scope clarification (v0.2):** Cryptographic erasure is scoped to the key(s) actually destroyed. If backup or replica copies of a record are independently protected under a separate key hierarchy (e.g., dedicated Backup KEKs per §9 and key-separation per §7.6), destroying the runtime DEK does not automatically sanitize those separately protected copies. Complete sanitization across independently-keyed backup/replica copies requires coordinated destruction of all applicable keys across all applicable key hierarchies. The coordination policy is outside Section 8's mechanism boundary (see GAP-S8-09, §26).

### 12.2 Ownership Split

| Concern | Owner |
|---|---|
| When to erase (deletion policy, retention schedules, forgetting commands, tombstone lifecycle) | **Section 10** (not supplied) |
| How to erase cryptographically (key destruction, zeroization, verification) | **Section 8** |

Section 8 provides the key-destruction capability. When that capability is invoked is Section 10's decision. Section 8 MUST NOT define tombstone states, retention policies, or user-facing forgetting commands.

### 12.3 Fine-Grained Key Mapping

To support targeted erasure (destroying a single record's DEK without affecting adjacent records), the key-mapping design MUST allow DEKs to be bound at granularities fine enough that destroying one DEK does not render unrelated records inaccessible. The specific granularity (per-record, per-partition, per-namespace) is an architecture-design decision.

### 12.4 Destruction Verification

The system MUST be able to verify that zero active records reference a destroyed key ID before confirming erasure completion. This is a verifiability requirement, not a mechanism mandate.

### 12.5 Backup/Replica Erasure Boundary

Section 8 defines the cryptographic erasure mechanism for keys under the Memory System's operational scope. The coordination of erasure across independently-keyed backup copies, remote replicas, or disaster-recovery archives is a cross-sectional concern involving Section 9 (synchronization/DR), Section 10 (deletion/retention policy), and the host Key Provider. Section 8 MUST NOT define backup retention policy, replica lifecycle management, or disaster-recovery sequencing. See GAP-S8-09 (§26).

---

## 13. Key Lifecycle Governance

### 13.1 Key Lifecycle States

All cryptographic keys operating within the Memory System's security boundary (DEKs, KEKs, provenance-sealing keys) MUST conform to a formal lifecycle with the following states (REQ-S8-006):

> **Ownership clarification (v0.2):** The Memory System **directly manages** the lifecycle of DEKs and provenance-sealing keys that it generates locally. For KEKs managed by the host-provided Key Provider (per OD-S8-02, OPTION B), Section 8 **requires** that the host KPI implement lifecycle semantics conforming to the five-state model below, and the Memory System **enforces** compliance by querying key state via `get_key_state` before any operation. The Memory System does not directly manage host-owned KEK material — it queries and enforces the required lifecycle contract.

| State | Description | Permitted Operations |
|---|---|---|
| **Pre-Activation** | Key material generated, assigned identifier, bound to namespace attributes. Not yet authorized for operational use. | None (key exists but is not usable) |
| **Active** | Authorized for both protect operations (encryption, wrapping, signing) and process operations (decryption, unwrapping, verification). Bounded by the Originator Usage Period (OUP). | Encrypt, Decrypt, Wrap, Unwrap, Sign, Verify |
| **Deactivated** | Retired from new protect operations. Retained exclusively for recipient processing (decrypting historical records) during the Recipient Usage Period (RUP). | Decrypt, Unwrap, Verify only |
| **Compromised** | Cryptoperiod terminated. Prohibited from all protect operations (encrypt, wrap, sign). Process operations (decrypt, unwrap, verify) are permitted only under elevated authorization, triggering mandatory high-severity audit alerts. The purpose is to enable emergency data recovery and re-encryption (§13.2: Compromised → Destroyed requires prior re-encryption of affected records). | Decrypt/Unwrap/Verify under elevated authorization only; emergency re-encryption workflow. Encrypt/Wrap/Sign prohibited. |
| **Destroyed** | Key material irrevocably zeroized. All ciphertext under this key is permanently inaccessible. | None |

### 13.2 State Transition Rules

- Active → Deactivated: OUP expiration or administrative rotation.
- Active → Compromised: Confirmed or suspected key compromise.
- Deactivated → Destroyed: RUP expiration and verification that zero active records reference this key.
- Compromised → Destroyed: After emergency re-encryption of affected records.
- Pre-Activation → Active: Administrative activation.
- **Prohibited:** Compromised → Active. Destroyed → any state. Deactivated → Active (key reactivation is prohibited).

### 13.3 Cryptoperiod Governance

Cryptoperiod limits MUST be enforced. The specific duration values (OUP, RUP) are architecture-design decisions that MUST satisfy NIST SP 800-57 Part 1 Rev. 5 Table 1 guidance for the key type and use case. This specification does not mandate specific durations.

### 13.4 Key Rotation Models

The system MUST support key rotation (REQ-S8-006, extending Section 1 §1.25's rotation requirement). Two operational models are recognized:

1. **Lazy (on-access) re-encryption:** When a KEK rotates, stored records retain their legacy-wrapped DEK until next read or write. On write, the DEK is unwrapped using the deactivated KEK and re-wrapped under the active KEK.
2. **Eager (background) re-encryption:** An administrative process iterates across storage, re-wrapping DEKs under the active KEK.

Both models are recognized as valid architectural approaches. The choice is an architecture-design decision. REQ-S8-012 (SHOULD) recommends support for background re-encryption.

### 13.5 Section 1 §1.25 Reconciliation

Section 1 §1.25 already requires key rotation and revocation support and requires audit records for each event. Section 8's key lifecycle governance is the *mechanism specification* for how Section 1's requirement is satisfied. Section 8 does not re-require what Section 1 already mandates; it specifies the state machine and operational models that govern how rotation and revocation operate.

Section 1 §1.25 states: "Deletion tombstones and non-content-bearing audit metadata shall not automatically require re-encryption merely because a memory encryption key rotates." Section 8 preserves this constraint.

---

## 14. Provenance Cryptographic Sealing Interface

### 14.1 Ownership Split

| Concern | Owner |
|---|---|
| Provenance schema, lineage data structures, trust categories, trust-transition governance, tamper-detection *requirements* | **Section 5** |
| Cryptographic primitives (HMAC, digital signatures, hash computation) that Section 5's tamper-detection architecture may consume | **Section 8** |

### 14.2 Sealing Contract

Section 8 MUST provide cryptographic sealing primitives that enable tamper-evidence for provenance records (REQ-S8-009). The available primitives are:

- **HMAC** (keyed hash) using a dedicated Provenance Sealing Key managed through the KPI.
- **Digital signature** (asymmetric) using a signing key managed through the KPI.
- **Cryptographic hash** (e.g., SHA-256) for content-binding.

These primitives enable Section 5's ADR-S5-03 (tamper-detection mechanism) to bind memory content to its provenance record cryptographically. If the content or provenance is modified after sealing, verification will fail.

### 14.3 What Section 8 Does NOT Do

- Section 8 does NOT define what constitutes "tampered" provenance — Section 5 does (§5.8).
- Section 8 does NOT define the provenance schema, lineage graph, or trust categories — Section 5 does.
- Section 8 does NOT define "trust scores" or numeric confidence values. Section 5's trust is CATEGORICAL (§5.15).
- Section 8 does NOT decide whether HMAC or digital signatures are used for a specific provenance sealing use case — that is Section 5's ADR-S5-03, consuming Section 8's primitives.

---

## 15. Fail-Closed Security Semantics

### 15.1 Governing Principle

**The Memory System MUST fail-closed (fail-secure) upon any cryptographic failure** (REQ-S8-010). Under no operational condition may a cryptographic error, service timeout, or corrupted data produce an unauthenticated or plaintext fallback. Operations using validly cached DEKs (per §15.3) during transient KPI unavailability are not a fail-closed violation — the cryptographic operation itself succeeds using an already-unwrapped key in protected memory. Fail-closed applies to operations that would require the KPI but cannot reach it and have no valid cached DEK.

### 15.2 Failure Semantics

| Condition | Required Behavior |
|---|---|
| **AEAD authentication tag mismatch** | Terminate record processing. Never return partial or unauthenticated plaintext. Emit INTEGRITY_VERIFICATION_FAILED audit event. |
| **Key Provider unreachable** | Block operations requiring uncached key unwrapping. Emit KMS_UNAVAILABLE exception. MUST NOT fall back to unencrypted operations. |
| **Corrupted envelope header** | Terminate record processing. Emit audit event. |
| **Unsupported or prohibited cipher suite encountered** | Reject the operation. Emit audit event. |
| **Compromised key used for protect operation** | Reject the operation. Emit KEY_COMPROMISED audit event. |

### 15.3 DEK Cache During KPI Unavailability

To withstand transient Key Provider unavailability, the cryptographic engine MAY maintain an ephemeral in-memory cache of unwrapped DEKs. If such a cache exists:

- DEKs in cache MUST be protected by host memory-locking primitives (e.g., `mlock`) to prevent swapping to disk.
- The cache MUST be bounded by a strict Time-To-Live (TTL). The specific TTL is an architecture-design decision.
- Cached DEKs MUST be zeroized from memory upon TTL expiration, process termination, or explicit cache invalidation.
- The cache MUST NOT persist to durable storage.

---

## 16. Security Audit Events

### 16.1 Ownership

Section 8 defines security-specific audit event types. All events MUST be emitted to Section 1 §1.16's canonical audit infrastructure. Section 8 MUST NOT create a second audit logger or observability pipeline. Section 15 (when supplied) owns the logging/telemetry infrastructure.

### 16.2 Mandatory Audit Events (Section 8 Owns)

| Event Category | Events |
|---|---|
| **Key Lifecycle** | Key generation, key activation, key deactivation, key rotation (KEK version change), key compromise marking, key destruction (zeroization) |
| **Cryptographic Failures** | AEAD authentication tag mismatch (INTEGRITY_VERIFICATION_FAILED), corrupted envelope header, unsupported/prohibited cipher suite encountered, invalid provenance signature/HMAC |
| **Isolation Violations** | Attempt to unwrap a key or decrypt a record for a namespace the caller is not authorized to access |
| **Administrative Operations** | Emergency re-keying, manual migration override, cipher-suite policy change |
| **Erasure Verification** | Cryptographic erasure completion (DEK destroyed, zero-reference verification result) |

### 16.3 Audit Event Content

Each audit event MUST record:
- UTC ISO 8601 timestamp.
- Event type identifier.
- Namespace identifier (where applicable).
- Key identifier (key ID only — **never** key material).
- Operation type and result status.

Each audit event MUST NOT contain: plaintext memory content, unwrapped DEK/KEK material, nonce/IV paired with key material, CSPRNG state, or raw credentials.

### 16.4 What Section 8 Does NOT Audit

Section 8 does not own and does not define additional audit events for:
- Memory formation events (Section 3 §3.14).
- Memory retrieval events (Section 4 §4.21).
- Provenance/trust-transition events (Section 5 §5.16).
- Cloud sync events (Section 1 §1.16).
- Normal lifecycle transitions unrelated to cryptographic operations (Section 2 §2.5).

---

## 17. Namespace Cryptographic Isolation

### 17.1 Principle

Section 2 §2.8 defines the five-tier namespace model. Section 8 provides **cryptographic enforcement** of namespace isolation (REQ-S8-008): namespace boundaries MUST be reinforced by cryptographic key separation such that compromise of one namespace's key material provides zero mathematical capability to decrypt records in another namespace.

### 17.2 Key-to-Namespace Binding

- Each isolated namespace (as defined by Section 2 §2.8) MUST be bound to distinct DEKs or wrapped by namespace-specific KEKs.
- Cross-namespace decryption MUST require separate key-unwrap authorization from the Key Provider.
- AAD binding (§7.3) MUST include the namespace identifier, preventing ciphertext relocation from one namespace to another.

### 17.3 What Section 8 Does NOT Do

- Section 8 does NOT define which namespaces exist — Section 2 §2.8 does.
- Section 8 does NOT define access-control rules, ACL logic, or permission evaluation — Section 2 §2.8 (policy) and Sections 3/4 (enforcement) do.
- Section 8 does NOT define namespace creation, deletion, or hierarchy — Section 2 §2.8 does.
- The specific key-to-namespace mapping granularity (per-namespace KEK, per-agent DEK, per-record DEK) is an architecture-design decision.

---

## 18. Multi-Agent Security Boundary

### 18.1 Agent Security Context

Section 8 MUST require an authenticated security context for every cryptographic operation. The Memory System does not generate agent credentials or define identity systems — it accepts host-injected security contexts.

### 18.2 Blast-Radius Containment

If an agent's execution context is compromised:
- Cryptographic isolation (§17) constrains the blast radius to the namespaces the agent is authorized to access.
- The compromised agent MUST NOT be able to escalate to administrative key-management operations, export KEK material, or decrypt records outside its authorized namespaces.

### 18.3 Delegation and Revocation

When Section 2 §2.8's access policy revokes an agent's access to a namespace, subsequent decryption requests from that agent MUST be denied at the Key Provider checkpoint. The revocation mechanism is an architecture-design decision; Section 8 requires that the cryptographic boundary enforces the revocation.

---

## 19. Formal Requirements

### REQ-S8-001 — Authenticated Encryption at Rest (MUST)

**Normative statement.** All persistent memory records, write-ahead logs, transaction journals, persistent index structures, and persistent cache databases MUST be encrypted at rest using an Authenticated Encryption with Associated Data (AEAD) cipher suite. Plaintext persistence of memory content to durable media is prohibited. Per OD-S8-01, vector index structures receive at-rest AEAD encryption when persisted; at runtime, vector search operates on decrypted representations in protected memory.

| Attribute | Value |
|---|---|
| Rationale | Section 1 §1.22 requires encryption at rest but defers the cipher-class decision. AEAD provides both confidentiality and integrity in a single authenticated operation, preventing both unauthorized disclosure and undetected tampering. |
| Security property | Confidentiality, Integrity |
| Authoritative owner | Section 8 (cipher-class requirement). Section 1 (scope of "all durable artifacts"). |
| Dependencies | Section 1 §1.22 (encryption-at-rest scope); Section 4 (retrieval — not altered). |
| Baseline source | RP-CAND-001; RP§5; NIST SP 800-175B Rev. 1; NIST SP 800-38D. |
| OD-S8-01 applied | Vector indexes: plaintext in protected memory at runtime, AEAD at rest. |
| Acceptance criteria | AC-S8-01, AC-S8-02, AC-S8-03 |

### REQ-S8-002 — Envelope Encryption Architecture (MUST)

**Normative statement.** The Memory System MUST implement an Envelope Encryption architecture: data payloads are encrypted under Data Encryption Keys (DEKs), and DEKs are wrapped under Key-Encryption Keys (KEKs) managed via the Key Provider Interface (REQ-S8-005). Wrapped DEKs are stored alongside the ciphertext in the envelope header. DEKs MUST NOT be written to persistent storage in unwrapped form.

| Attribute | Value |
|---|---|
| Rationale | Envelope encryption enables key-to-namespace isolation, key rotation without full re-encryption, and compartmentalized compromise containment. |
| Security property | Confidentiality, Compartmentalization |
| Authoritative owner | Section 8 (sole owner). |
| Dependencies | REQ-S8-005 (KPI). |
| Baseline source | RP-CAND-002; RP§5; NIST SP 800-175B Rev. 1. |
| Acceptance criteria | AC-S8-04 |

### REQ-S8-003 — Algorithm Agility and Envelope Versioning (MUST)

**Normative statement.** The cryptographic subsystem MUST support algorithm agility: the envelope header for each stored record MUST identify the cipher suite, key identifier, and key version used for encryption (§7.3). Algorithm agility MUST NOT be used to introduce prohibited or unauthenticated ciphers.

| Attribute | Value |
|---|---|
| Rationale | Long-lived persistent memory must survive cipher-suite evolution without invasive migration. |
| Security property | Forward resilience, Maintainability |
| Authoritative owner | Section 8 (sole owner). |
| Dependencies | Section 1 (serialization — interface only). |
| Baseline source | RP-CAND-003; RP§5; NIST SP 800-175B Rev. 1. |
| Acceptance criteria | AC-S8-05 |

### REQ-S8-004 — Nonce/IV Construction and Reuse Controls (MUST)

**Normative statement.** The system MUST implement an approved nonce/IV construction mechanism (ADR-S8-03) for all encryption operations performed under a given DEK that satisfies one of the following security requirements:
1. **Deterministic construction:** If a deterministic nonce/IV construction is selected, it MUST guarantee uniqueness by construction for every encryption operation under the same DEK (e.g., monotonic counters or sequence-based IVs per NIST SP 800-38D §8.2.1 / RFC 8439), subject to verified state-management controls that prevent counter rollback or reset.
2. **Randomized construction:** If a randomized or pseudorandom nonce/IV construction is selected, it MUST comply with the applicable cryptographic standard's invocation limits and cryptoperiod constraints (e.g., NIST SP 800-38D §8.2.2 / RFC 8439) so that nonce-collision probability under the same DEK remains within the permitted cryptographic security bound. The implementation MUST NOT describe or assume that randomized generation mathematically guarantees zero collision probability, and MUST enforce key rotation before invocation limits are reached.

| Attribute | Value |
|---|---|
| Rationale | AES-GCM nonce reuse completely compromises confidentiality and enables forgery. |
| Security property | Cryptographic integrity |
| Authoritative owner | Section 8 (sole owner). |
| Dependencies | None. |
| Baseline source | RP-CAND-004; NIST SP 800-38D; RFC 8439. |
| Acceptance criteria | AC-S8-06 |

### REQ-S8-005 — Vendor-Neutral Key Provider Interface (MUST)

**Normative statement.** The Memory System MUST define and operate through a vendor-neutral Key Provider Interface (KPI) decoupling the cryptographic engine from proprietary KMS/HSM implementations. Per OD-S8-02 (OPTION B), the host environment injects a concrete KPI implementation at system initialization. The KPI contract MUST support the operations defined in §11.2 and satisfy the behavioral contract in §11.3. The Memory System MUST NOT hardcode integration with any specific cloud provider, KMS, HSM, or identity provider.

| Attribute | Value |
|---|---|
| Rationale | The Memory System is a standalone reusable component. Host-specific key-management coupling destroys portability. |
| Security property | Reusability, Portability |
| Authoritative owner | Section 8 (sole owner of KPI contract). Host environment (sole owner of KPI implementation). |
| Dependencies | Host platform (provides implementation). |
| Baseline source | RP-CAND-005; OD-S8-02 (OPTION B); standalone mandate. |
| Acceptance criteria | AC-S8-07 |

### REQ-S8-006 — Key Lifecycle Governance (MUST)

**Normative statement.** All cryptographic keys managed within the Memory System's scope MUST follow the five-state lifecycle defined in §13.1 (Pre-Activation, Active, Deactivated, Compromised, Destroyed). State transitions MUST follow the rules in §13.2. Cryptoperiod limits MUST be enforced per §13.3. Key rotation MUST be supported per §13.4, extending Section 1 §1.25's rotation requirement with the lifecycle state machine.

| Attribute | Value |
|---|---|
| Rationale | Unmanaged key lifecycles lead to orphaned ciphertext, indefinite exposure windows, and uncontrolled compromise blast radius. |
| Security property | Lifecycle governance |
| Authoritative owner | Section 8 (lifecycle state machine). Section 1 §1.25 (rotation/revocation trigger requirement). |
| Dependencies | Section 1 §1.25 (rotation/revocation); Section 1 §1.16 (audit). |
| Baseline source | RP-CAND-006; NIST SP 800-57 Part 1 Rev. 5. |
| Acceptance criteria | AC-S8-08, AC-S8-09 |

### REQ-S8-007 — Cryptographic Erasure (MUST)

**Normative statement.** The Memory System MUST support Cryptographic Erasure: irrevocable destruction of a DEK — comprising local plaintext zeroization by the Memory System and wrapped-key destruction via the KPI (§11.2 `destroy_wrapped_dek`) — rendering all ciphertext protected solely by that key permanently unrecoverable. Cryptographic erasure is scoped to the key(s) actually destroyed; separately-keyed backup copies require coordinated treatment of their applicable key hierarchy (§12.5, GAP-S8-09). The key-mapping design MUST support targeted erasure granularities (§12.3). Destruction verification MUST confirm zero active records reference the destroyed key (§12.4).

| Attribute | Value |
|---|---|
| Rationale | Physical block overwriting cannot reliably purge data from wear-leveling flash, WAL residues, or immutable backups. Cryptographic erasure provides mathematically sound sanitization. |
| Security property | Confidentiality, Sanitization |
| Authoritative owner | Section 8 (cryptographic mechanism). Section 10 (deletion policy — NOT SUPPLIED). |
| Dependencies | Section 10 (when to invoke); KPI (key destruction). |
| Baseline source | RP-CAND-007; NIST SP 800-88 Rev. 2 (current normative; historically grounded in Rev. 1). |
| Acceptance criteria | AC-S8-10 |

### REQ-S8-008 — Namespace Cryptographic Isolation (MUST)

**Normative statement.** The cryptographic engine MUST enforce namespace isolation by segregating DEKs such that agents cannot unwrap keys or decrypt records outside their authorized namespaces (§17). AAD binding MUST include namespace identifier to prevent ciphertext relocation (§7.3). Section 8 MUST NOT define namespace topology, ACL rules, or permission schemas — it maps cryptographic key boundaries to Section 2 §2.8's existing namespace model.

| Attribute | Value |
|---|---|
| Rationale | Logical access-control checks can fail. Cryptographic partitioning provides defense-in-depth. |
| Security property | Isolation, Confidentiality |
| Authoritative owner | Section 8 (cryptographic enforcement). Section 2 §2.8 (namespace model). Sections 3/4 (access-policy enforcement). |
| Dependencies | Section 2 §2.8 (namespace definitions); KPI (key-per-namespace). |
| Baseline source | RP-CAND-008; Section 2 §2.8; Section 7 REQ-S7-001. |
| Acceptance criteria | AC-S8-11 |

### REQ-S8-009 — Provenance Cryptographic Sealing Interface (MUST)

**Normative statement.** Section 8 MUST provide cryptographic sealing primitives (HMAC, digital signatures, cryptographic hashing) that enable tamper-evidence for Section 5 provenance records (§14). These primitives MUST use dedicated provenance-sealing keys managed through the KPI, distinct from record-encryption keys (§7.6 key separation). Section 8 MUST NOT redefine provenance schema, lineage data structures, trust categories, or tamper-detection requirements — Section 5 owns all of these.

| Attribute | Value |
|---|---|
| Rationale | Section 5 §5.8 requires tamper detection as a MUST. ADR-S5-03 defers the mechanism. Section 8 provides the cryptographic primitives that mechanism may consume. |
| Security property | Authenticity, Provenance integrity |
| Authoritative owner | Section 8 (cryptographic primitives). Section 5 (provenance requirements, schema, and tamper-detection architecture). |
| Dependencies | Section 5 §5.8, ADR-S5-03; KPI (provenance-sealing keys). |
| Baseline source | RP-CAND-009; Section 5 §5.8; NIST SP 800-57 Part 1 Rev. 5. |
| Research correction | RP references "trust score calculation" — **filtered**. Section 5 trust is categorical. |
| Acceptance criteria | AC-S8-12 |

### REQ-S8-010 — Fail-Closed Security (MUST)

**Normative statement.** The Memory System MUST fail-closed upon any cryptographic failure, corrupted ciphertext, AEAD tag mismatch, or Key Provider unavailability for operations requiring uncached key unwrapping (§15). Under no operational condition may a cryptographic error produce an unauthenticated or plaintext fallback. Partial or unauthenticated plaintext MUST NEVER be returned to any calling process. Operations using validly cached DEKs (per §15.3 constraints) during transient KPI unavailability are permitted — the AEAD cryptographic operation itself is fully authenticated using the cached key; this is not a fail-closed exception but a normal operation on already-available key material.

| Attribute | Value |
|---|---|
| Rationale | Silent fallback to plaintext undermines the entire encryption architecture. |
| Security property | Fail-safe defaults |
| Authoritative owner | Section 8 (sole owner). |
| Dependencies | Section 1 §1.16 (audit events for failures). |
| Baseline source | RP-CAND-010; OWASP ASVS. |
| Acceptance criteria | AC-S8-13, AC-S8-14 |

### REQ-S8-011 — Field-Level Encryption (SHOULD)

**Normative statement.** The Memory System SHOULD support targeted field-level encryption for designated sensitive attributes using dedicated sub-keys distinct from primary record DEKs. Field-level encryption MUST NOT prevent governed local retrieval capabilities (Section 1 §1.22 FTS5-preservation constraint). Sensitive-field identification is owned by Section 2 classification or Section 13 privacy policies — Section 8 provides the cryptographic primitive.

| Attribute | Value |
|---|---|
| Rationale | Defense-in-depth for fields containing credentials, PII, or other sensitive values. |
| Security property | Confidentiality, Minimization |
| Authoritative owner | Section 8 (cryptographic mechanism). Section 2/13 (field identification). |
| Dependencies | Section 1 §1.22 (FTS5 constraint); Section 13 (privacy — NOT SUPPLIED). |
| Baseline source | RP-CAND-011; NIST SP 800-175B Rev. 1. |
| Section 1 constraint | Section 1 §1.22 explicitly disfavors field-level encryption that breaks retrieval. |

### REQ-S8-012 — Background Re-Encryption (SHOULD)

**Normative statement.** The Memory System SHOULD support background re-encryption worker capabilities to facilitate key rotation and cryptographic migration without taking memory partitions offline.

| Attribute | Value |
|---|---|
| Rationale | Operational resilience during key rotation at scale. |
| Security property | Operational resilience |
| Authoritative owner | Section 8 (re-encryption mechanism). Section 1 §1.25 (rotation trigger). |
| Dependencies | Section 12 (performance — NOT SUPPLIED); Section 14 (migration — NOT SUPPLIED). |
| Baseline source | RP-CAND-012; NIST SP 800-57 Part 1 Rev. 5. |

---

## 20. Boundary Constraints

### BC-S8-01 — V7 Execution Authority Exclusion

No cryptographic operation, key-management event, provenance-sealing operation, fail-closed response, or audit-event emission defined by Section 8 MUST EVER:

1. Create an `ExecutionGrant`.
2. Modify `PolicyAggregator`.
3. Bypass `ExecutionGate`.
4. Elevate execution tier.
5. Authorize tools.
6. Authorize network access.
7. Modify feature flags.
8. Weaken safe mode.
9. Reopen V7.

**Cryptography is a data-protection mechanism. It is not execution authority.**

### BC-S8-02 — No Second System Creation

Section 8 MUST NOT create a second: memory system, provenance system, trust system, lifecycle engine, namespace model, ACL model, authorization system, identity system, secret scanner, audit logger, or execution-authority mechanism.

### BC-S8-03 — No Host Infrastructure Assumption

Section 8 MUST NOT assume the existence of CyberGuardian-specific daemons, services, or infrastructure components beyond what Sections 1–7 define. The Key Provider Interface (KPI) is Section 8's sole external key-management dependency, and it is an abstract behavioral contract (REQ-S8-005, OD-S8-02 OPTION B). Outside of key management, Section 8 integrates with canonical cross-section interfaces within the CyberGuardian architecture (including Section 1 storage and audit infrastructure, Section 2 namespace model, and Section 5 provenance sealing), but requires no external host services, third-party infrastructure, or background daemons.

### BC-S8-04 — Section 1 Secret Scanner Non-Duplication

Section 1 §1.7 (pre-formation) and §1.9 (pre-egress) own secret/sensitive scanning. Section 8 MUST NOT create a third scanner. Section 8's field-level encryption (REQ-S8-011, SHOULD) is a defense-in-depth cryptographic layer, not a content-inspection mechanism.

---

## 21. Specification Self-Constraints

### SC-S8-01 — Implementation Independence

This specification is behavioral and requirements-level. It does not mandate: a specific programming language, database schema, serialization format, API framework, message protocol, object model, or low-level library. Approved cipher suites (§7.4) are requirements-level constraints on algorithm selection, not implementation mandates.

### SC-S8-02 — Standalone Boundary

Every requirement, interface, and mechanism defined here MUST be satisfiable by a standalone Memory System component without assuming any specific host platform, cloud provider, or enterprise infrastructure beyond the abstract Key Provider Interface.

---

## 22. Ownership Matrix

| Capability | S1 | S2 | S3 | S4 | S5 | S6 | S7 | **S8** | Future |
|---|---|---|---|---|---|---|---|---|---|
| Encryption-at-rest scope (what to encrypt) | ✓ §1.22 | | | | | | | | |
| AEAD cipher-class requirement (how to encrypt) | | | | | | | | **✓** | |
| Envelope encryption architecture | | | | | | | | **✓** | |
| Algorithm agility / envelope versioning | | | | | | | | **✓** | |
| Nonce/IV governance | | | | | | | | **✓** | |
| Key Provider Interface contract | | | | | | | | **✓** | |
| Key Provider implementation | | | | | | | | | Host |
| Key lifecycle state machine | | | | | | | | **✓** | |
| Key rotation/revocation (trigger) | ✓ §1.25 | | | | | | | | |
| Key rotation (mechanism/models) | | | | | | | | **✓** | |
| Cryptographic erasure (mechanism) | | | | | | | | **✓** | |
| Deletion policy / when to erase | | | | | | | | | S10 |
| Namespace definitions | | ✓ §2.8 | | | | | | | |
| Namespace cryptographic isolation | | | | | | | | **✓** | |
| ACL / authorization policy | | ✓ §2.8 | ✓ §3.11 | ✓ §4.4 | | | | | |
| Provenance schema / trust categories | | | | | ✓ | | | | |
| Tamper-detection requirement | | | | | ✓ §5.8 | | | | |
| Provenance sealing primitives (HMAC/sig) | | | | | | | | **✓** | |
| Tamper-detection mechanism (choice) | | | | | | | | | ADR-S5-03 |
| Secret/sensitive scanning | ✓ §1.7, §1.9 | | | | | | | | |
| Audit infrastructure | ✓ §1.16 | | | | | | | | |
| Security audit event definitions | | | | | | | | **✓** | |
| Fail-closed semantics | | | | | | | | **✓** | |
| Transport security constraints | | | | | | | | **✓** | |
| Sync protocol / transport implementation | | | | | | | | | S9 |
| Vector search algorithms | | | | ✓ | | | | | |
| Vector index at-rest encryption | | | | | | | | **✓** | |
| Field-level encryption (SHOULD) | | | | | | | | **✓** | |
| Domain separation boundaries | | | | | | ✓ | | | |
| Post-quantum cryptography | | | | | | | | | S18 (Deferred) |

---

## 23. Acceptance Criteria

Behavioral acceptance criteria, stated as observable system-level guarantees:

| ID | Criterion | Validates |
|---|---|---|
| **AC-S8-01** | All persisted memory records, WAL entries, index structures, and cache databases are encrypted using AEAD. No plaintext memory content exists on durable media. | REQ-S8-001 |
| **AC-S8-02** | AEAD authentication tags detect any unauthorized modification of persisted ciphertext or envelope metadata. A bit-flip in ciphertext or metadata causes decryption to fail with INTEGRITY_VERIFICATION_FAILED; zero plaintext is returned. | REQ-S8-001 |
| **AC-S8-03** | Vector index structures are encrypted at rest. At runtime, search operates on decrypted representations in protected memory. | REQ-S8-001, OD-S8-01 |
| **AC-S8-04** | DEKs are never written to durable storage in unwrapped form. Wrapped DEKs are stored in the envelope header alongside ciphertext. | REQ-S8-002 |
| **AC-S8-05** | Envelope headers identify cipher suite, key ID, and key version. Records encrypted under an older cipher suite or key version remain readable without a priori knowledge of which version was used — the header provides it. | REQ-S8-003 |
| **AC-S8-06** | Nonce/IV management satisfies REQ-S8-004 per the selected construction strategy: (a) for deterministic constructions, verification confirms uniqueness by construction across all encryption operations under the same DEK and validates state-management controls preventing counter reset or rollback; (b) for randomized constructions, verification confirms compliance with the cipher standard's invocation limits (e.g., $\le 2^{32}$ invocations for 96-bit random IVs per NIST SP 800-38D) and cryptoperiod rotation controls bounding collision probability, and empirical test runs observe no duplicate nonces in the tested sample population without asserting a theoretical impossibility of collision. | REQ-S8-004 |
| **AC-S8-07** | The Memory System operates through the KPI without hardcoded references to any specific cloud provider, KMS vendor, or HSM vendor. Swapping the KPI implementation does not require changes to the cryptographic engine. | REQ-S8-005 |
| **AC-S8-08** | A key in Deactivated state can decrypt (unwrap) but cannot encrypt (wrap) new payloads. A key in Compromised state is rejected for all protect operations (encrypt, wrap, sign); process operations (decrypt, unwrap, verify) are permitted only under elevated authorization and trigger mandatory high-severity audit events. A Destroyed key returns permanent failure for all operations. | REQ-S8-006 |
| **AC-S8-09** | Key rotation (KEK version change) preserves read access to records encrypted under the prior version. Lazy re-wrap occurs on next write; eager re-wrap via background process (if supported). | REQ-S8-006 |
| **AC-S8-10** | After cryptographic erasure (DEK destruction), decryption of records protected solely by the destroyed key is permanently impossible. Zero-reference verification confirms no active records reference the destroyed key. Separately-keyed backup copies are not automatically sanitized (§12.5, GAP-S8-09). | REQ-S8-007 |
| **AC-S8-11** | Agent A cannot decrypt records in Agent B's namespace using Agent A's key context. Cross-namespace decryption fails at the KPI. Ciphertext relocated from one namespace to another fails AAD verification. | REQ-S8-008 |
| **AC-S8-12** | Modification of sealed provenance metadata or the associated memory content causes cryptographic verification (HMAC/signature check) to fail. Provenance sealing keys are distinct from record-encryption keys. | REQ-S8-009 |
| **AC-S8-13** | On AEAD tag mismatch, corrupted envelope, or KPI unavailability for operations requiring uncached key unwrapping: zero plaintext is returned to any caller. The system does not fall back to unencrypted operation. Operations using validly cached DEKs (per §15.3) during transient KPI unavailability continue to use fully authenticated AEAD encryption/decryption and are not a fail-closed violation. | REQ-S8-010 |
| **AC-S8-14** | Security audit events for all categories in §16.2 are emitted through Section 1 §1.16's canonical audit infrastructure. No second audit logger is introduced. Audit events contain no plaintext content or key material. | REQ-S8-010, §16 |

---

## 24. ADRs / Future Architecture Decisions

Section 8's requirements create the need for the following architecture decisions. None are resolved here. Each is bounded by the stated behavioral requirement that any architectural choice must satisfy.

**ADR-S8-01: Envelope Header Serialization and Storage Integration**
How is the envelope header (§7.3) serialized and integrated with Section 1's storage engine? Options include a structured binary prefix, a protobuf/JSON wrapper, or integration with an existing record-header format. Must satisfy §7.3's content requirements without redesigning Section 1's storage engine.

**ADR-S8-02: DEK Granularity and Key-to-Namespace Mapping**
At what granularity are DEKs assigned? Per-record, per-partition, per-namespace, or a hybrid scheme? Must satisfy §12.3's targeted-erasure requirement and §17.2's namespace-isolation requirement. Trade-off: per-record DEKs maximize erasure precision but increase key-management overhead; per-namespace DEKs simplify management but limit erasure granularity.

**ADR-S8-03: Nonce Construction Strategy**
Deterministic monotonic counter vs. cryptographically secure random nonces within strict invocation limits? Must satisfy REQ-S8-004's construction and reuse controls. Trade-off: deterministic counters guarantee uniqueness by construction but require persistent monotonic state management to prevent rollback; randomized nonces avoid cross-instance state synchronization but require strict enforcement of invocation limits and cryptoperiod rotation to keep collision probability within the permitted cryptographic security bound.

**ADR-S8-04: DEK Cache Architecture**
If a DEK cache is implemented (§15.3), what is the TTL, eviction strategy, and memory-protection mechanism? Must satisfy §15.3's constraints (memory-locked, TTL-bounded, not persisted).

**ADR-S8-05: Provenance Sealing Mechanism Selection**
Which cryptographic primitive(s) does Section 5's tamper-detection architecture (ADR-S5-03) consume from Section 8? HMAC, digital signatures, or both? Must satisfy REQ-S8-009 and Section 5 §5.8's tamper-detection requirement.

**ADR-S8-06: Key Provider Interface Protocol**
What wire/API protocol does the KPI use? gRPC, REST, PKCS#11, KMIP, or in-process library interface? Must satisfy REQ-S8-005's vendor-neutrality and §11.4's independence constraints.

**ADR-S8-07: Vector Index Memory Protection**
How are decrypted vector indexes protected in memory at runtime (OD-S8-01)? Options include memory-locked buffers, separate protected address space, or hardware enclave. Must prevent the decrypted index from being swapped to unencrypted disk.

---

## 25. Open Decisions

| ID | Decision | Status | Blocking? | Owner |
|---|---|---|---|---|
| **OD-S8-01** | Vector index encryption strategy | **CLOSED** (OPTION 1 — plaintext in protected memory, AEAD at rest) | No | Owner |
| **OD-S8-02** | Embedded vs. host-provided Key Provider | **CLOSED** (OPTION B — host-provided KPI) | No | Owner |
| **OD-S8-03** | Maximum permissible DEK cache TTL during KPI unavailability | OPEN | Non-blocking (architecture-design decision) | Architecture |
| **OD-S8-04** | Whether field-level encryption (REQ-S8-011 SHOULD) should be elevated to MUST for specific field categories (e.g., credentials) | OPEN | Non-blocking (depends on Section 13) | Owner / Section 13 |

---

## 26. Gap Register

| ID | Gap | Impact | Owning Domain | Blocking? |
|---|---|---|---|---|
| **GAP-S8-01** | Vector index encryption strategy | **CLOSED by OD-S8-01** | — | No |
| **GAP-S8-02** | Embedded reference Key Provider | **CLOSED by OD-S8-02** | — | No |
| **GAP-S8-03** | Section 1 internal serialization layout (block format, WAL headers) | Envelope header integration (ADR-S8-01) must use abstract wrapper pattern | Section 1 interface | Non-blocking |
| **GAP-S8-04** | Section 7 / Section 2 ACL token structure not formalized | Section 8 defines abstract agent security context interface | Section 2/7 interface | Non-blocking |
| **GAP-S8-05** | Section 10 (Deletion/Retention) not supplied | Cryptographic erasure trigger conditions undefined | Section 10 | Non-blocking for mechanism; blocking for invocation policy |
| **GAP-S8-06** | Section 9 (Cloud Sync/DR) not supplied | Transport security constraints defined; implementation deferred | Section 9 | Non-blocking |
| **GAP-S8-07** | Section 13 (Privacy/Owner Control) not supplied | Field-level encryption identification criteria undefined | Section 13 | Non-blocking for mechanism; blocking for field identification |
| **GAP-S8-08** | Section 15 (Observability/Audit) not supplied | Security audit event ingestion contract undefined | Section 15 | Non-blocking |
| **GAP-S8-09** | Backup/replica cryptographic-erasure coordination | §7.6 and §9 establish that backup copies use dedicated Backup KEKs distinct from runtime KEKs. §12.1 establishes that CE is scoped to the key(s) actually destroyed. Therefore, destroying a runtime DEK does not automatically sanitize separately-keyed backup/replica copies. Complete sanitization across all copies requires coordinated destruction of all applicable keys across all applicable key hierarchies (runtime, backup, replica). Section 8 defines the CE mechanism; it does NOT define the coordination policy. The coordination policy must be established by Section 9 (sync/DR), Section 10 (deletion/retention), and the host Key Provider's key-lifecycle management. | Section 9 / Section 10 / Host KPI | Non-blocking for Section 8 mechanism; blocking for complete end-to-end sanitization assurance |

---

## 27. Traceability Matrix

| Requirement | Research Candidate | RP Part | Owner Decision | Strength | Baseline Dependency | Correction Applied? |
|---|---|---|---|---|---|---|
| REQ-S8-001 | CAND-S8-001, CAND-S8-013 | RP§5, §17 | OD-S8-01 (OPTION 1) | MUST | Section 1 §1.22 (scope) | Yes — §1.22 already requires encryption at rest |
| REQ-S8-002 | CAND-S8-002 | RP§5, §17 | — | MUST | — | No |
| REQ-S8-003 | CAND-S8-003 | RP§5, §17 | — | MUST | Section 1 (serialization interface) | No |
| REQ-S8-004 | CAND-S8-004 | RP§5, §17 | — | MUST | — | No |
| REQ-S8-005 | CAND-S8-005, CAND-S8-014 | RP§5, §6, §17 | OD-S8-02 (OPTION B) | MUST | Host platform (provides implementation) | No |
| REQ-S8-006 | CAND-S8-006 | RP§6, §17 | — | MUST | Section 1 §1.25 (rotation trigger) | No |
| REQ-S8-007 | CAND-S8-007 | RP§12, §17 | — | MUST | Section 10 (deletion policy — NOT SUPPLIED) | Yes — v0.2: scoped CE to keys actually destroyed; backup-copy erasure coordination recorded as GAP-S8-09 |
| REQ-S8-008 | CAND-S8-008 | RP§7, §17 | — | MUST | Section 2 §2.8 (namespace model) | Yes — namespaces owned by §2.8, not §7 |
| REQ-S8-009 | CAND-S8-009 | RP§8, §17 | — | MUST | Section 5 §5.8, ADR-S5-03 | Yes — "trust scoring" → categorical trust |
| REQ-S8-010 | CAND-S8-010 | RP§10, §17 | — | MUST | Section 1 §1.16 (audit) | Yes — v0.2: synced "uncached" qualifier from §15.2 into normative statement and AC-S8-13 |
| REQ-S8-011 | CAND-S8-011 | RP§5, §17 | — | SHOULD | Section 1 §1.22 (FTS5 constraint) | No |
| REQ-S8-012 | CAND-S8-012 | RP§6, §17 | — | SHOULD | Section 1 §1.25 | No |
| — (DEFERRED) | CAND-S8-015 | RP§17 | — | DEFERRED | Section 18 (boundaries) | No |

---

## 28. MUST / SHOULD / DEFERRED / NOT NEEDED Summary

### MUST (10)

1. AEAD encryption at rest for all persistent artifacts (REQ-S8-001).
2. Envelope encryption with DEK/KEK hierarchy (REQ-S8-002).
3. Algorithm agility with envelope versioning (REQ-S8-003).
4. Nonce/IV construction and reuse controls (REQ-S8-004).
5. Vendor-neutral Key Provider Interface (REQ-S8-005).
6. Five-state key lifecycle with cryptoperiod enforcement (REQ-S8-006).
7. Cryptographic erasure via key zeroization (REQ-S8-007).
8. Namespace cryptographic isolation via key separation (REQ-S8-008).
9. Provenance cryptographic sealing interface (REQ-S8-009).
10. Fail-closed on any cryptographic failure (REQ-S8-010).

### SHOULD (2)

1. Field-level encryption for sensitive attributes (REQ-S8-011).
2. Background re-encryption worker capabilities (REQ-S8-012).

### DEFERRED (1)

1. Post-Quantum Cryptography (CAND-S8-015 → Section 18).

### NOT NEEDED

1. A second namespace system (Section 2 §2.8 is authoritative).
2. A second ACL/authorization system (Sections 2/3/4 own this).
3. A second identity system (host-injected).
4. A second provenance system (Section 5 is authoritative).
5. A second trust taxonomy or scoring model (Section 5's categorical trust is authoritative).
6. A second audit logger (Section 1 §1.16 is canonical).
7. A second secret scanner (Section 1 §1.7/§1.9 are canonical).
8. A second lifecycle engine (Section 2 §2.5 is authoritative).
9. An embedded reference KMS (OD-S8-02 CLOSED — host-provided).
10. Host-specific KMS/HSM integration (standalone component boundary).

---

## 29. Security and Authority Invariants

The following invariants are binding, non-negotiable, and consistent with Sections 1–7:

**SECTION 8 CRYPTOGRAPHIC OPERATIONS MUST NEVER:**

1. Create an `ExecutionGrant`.
2. Modify `PolicyAggregator`.
3. Bypass `ExecutionGate`.
4. Elevate execution tier.
5. Authorize tools.
6. Authorize network access.
7. Modify feature flags.
8. Weaken safe mode.
9. Reopen V7.

**SPECIFICALLY FOR SECTION 8:**

10. A key rotation or revocation MUST NOT produce any of items 1–9 above.
11. A cryptographic erasure (key destruction) MUST NOT produce any of items 1–9 above.
12. A fail-closed response MUST NOT produce any of items 1–9 above.
13. A provenance-sealing operation MUST NOT grant the sealing agent more authority than it otherwise holds.
14. Namespace cryptographic isolation MUST NOT be used to bypass Section 2 §2.8's access-policy model.
15. Key Provider Interface operations MUST NOT create authorization grants or modify execution policy.

**CRYPTOGRAPHY IS A DATA-PROTECTION MECHANISM. IT IS NOT EXECUTION AUTHORITY.**

---

## 30. Cross-Section Compliance Audit (Self-Check)

| Check | Result | Finding |
|---|---|---|
| **A. Section 1 contradiction check** | PASS | Section 8 extends §1.22's deferred cipher-class decision with AEAD, respects §1.22's FTS5-preservation constraint, respects §1.23's key-storage prohibition, extends §1.25's rotation with the lifecycle state machine, and emits audit events to §1.16. No contradiction. |
| **B. Section 2 contradiction check** | PASS | Section 8 references §2.8 namespace model without redefining it. Uses Section 2's actual five memory classes and four categorical trust levels. No "procedural" tier. No numeric trust scores. No second taxonomy. |
| **C. Section 3 contradiction check** | PASS | Section 8 provides signature-verification primitives for Section 3's formation boundary. Does not inspect semantic content, execute write filters, or create a second admission pipeline. |
| **D. Section 4 contradiction check** | PASS | Section 8 does not alter retrieval algorithms, scoring, or indexing. OD-S8-01 confirms vector search operates on plaintext in protected memory (consistent with Section 4's requirements). |
| **E. Section 5 contradiction check** | PASS | Section 8 provides cryptographic sealing primitives for Section 5 §5.8's tamper-detection requirement. Does not redefine provenance schema, trust categories, trust transitions, or lineage structures. Filtered RP's "quantitative trust scoring" error. |
| **F. Section 6 contradiction check** | PASS | Section 8 does not alter domain-separation boundaries. Relies on Section 6's domain boundaries as pre-existing structural enforcement. |
| **G. Section 7 contradiction check** | PASS | Section 8 does not create a second namespace, ACL, or authorization system. References Section 2 §2.8 namespace model (consistent with OD-S7-05). |
| **H. V7 boundary check** | PASS | No V7 component (PolicyAggregator, ExecutionGrant, ExecutionGate, TurnContext, ToolRegistry) is replaced, duplicated, weakened, or bypassed. |
| **I. Standalone boundary check** | PASS | No specific cloud provider, KMS, HSM, or host service is assumed. KPI is abstract and vendor-neutral. |
| **J. Non-duplication check** | PASS | No second audit system, namespace system, ACL system, identity system, provenance system, trust system, lifecycle engine, secret scanner, or execution authority is introduced. |

---

## 31. AI Context Record

This specification was produced by the requirements engineer based on:

1. **Primary source:** Section 8 Research & Requirements Discovery Package (Gemini).
2. **Verified baseline:** Section 1–7 specification files, read directly.
3. **Owner Decisions:** OD-S8-01 (OPTION 1, vector search), OD-S8-02 (OPTION B, host-provided KPI).
4. **Pre-draft compliance audit (v0.1):** 15 candidates audited against Sections 1–7; 5 factual corrections applied; 10 MUST requirements, 2 SHOULD requirements produced; 1 deferred.
5. **Correction methodology:** Every Research Package claim was verified against the actual text of Sections 1–7 (not the RP's summary of them). Where the RP's characterization diverged from the baseline text, the baseline text was authoritative.
6. **Independent audit (ChatGPT):** Confirmed architectural soundness and non-duplication boundaries; identified six specification-level ambiguities.
7. **Targeted correction pass (v0.2):** Six wording corrections applied to resolve identified ambiguities. No normative requirement strength changed. No Owner Decision reopened. No architecture changed. GAP-S8-09 added.
8. **Final audit (ChatGPT):** Confirmed v0.2 corrections; identified two remaining specification-level inconsistencies.
9. **Targeted final correction pass (v0.3):** Two wording corrections applied. No normative requirement strength changed. No Owner Decision reopened. No architecture changed.
10. **Final audit (ChatGPT):** Confirmed v0.3 corrections; identified two remaining specification-level findings (REQ-S8-004 nonce uniqueness vs. random generation, BC-S8-03 external dependency wording scope).
11. **Targeted final correction pass (v0.4):** Two wording corrections applied. No normative requirement strength changed. No Owner Decision reopened. No architecture changed.
12. **Final audit (ChatGPT):** Confirmed v0.4 corrections; identified remaining wording inconsistency in REQ-S8-004 and AC-S8-06 combining absolute mathematical uniqueness with probabilistic randomized constructions.
13. **Targeted correction pass (v0.5):** Reframed REQ-S8-004, §7.5, AC-S8-06, and ADR-S8-03 around nonce reuse prevention, distinguishing deterministic uniqueness by construction from randomized constructions with cryptographically negligible collision probability bounded by invocation limits and rotation cryptoperiods. No normative strength changed (MUST preserved). No Owner Decisions reopened. No architecture changed.
14. **Final audit (ChatGPT):** Confirmed v0.5 improvements; identified remaining subtle inconsistency combining an absolute prohibition of nonce reuse with randomized constructions that cannot mathematically guarantee zero collision probability.
15. **Targeted final correction pass (v0.6):** Fully decoupled deterministic constructions (uniqueness guaranteed by construction + state management) from randomized constructions (bounded collision probability via invocation limits and rotation cryptoperiods). Updated REQ-S8-004, §7.5, AC-S8-06, and ADR-S8-03 so that randomized generation is not described as mathematically guaranteeing zero collision probability. Updated AC-S8-06 to test realistic properties for both models. No normative strength changed (MUST preserved). No Owner Decisions reopened. No architecture changed.
16. **Owner Approval (v1.0 Baseline):** Following the independent ChatGPT final audit verdict ("READY FOR OWNER APPROVAL") on Section 8 v0.6, the Project Owner explicitly approved Section 8 on 2026-10-05. Promoted from v0.6 corrected draft to v1.0 Approved Requirements Baseline (`CyberGuardian_V8_Section8_Formal_Specification_v1.0_APPROVED.md`). No requirements added, removed, strengthened, or weakened. REQ-S8-001 through REQ-S8-012 preserved substantively identical to v0.6. Nonce/IV consistency corrections from v0.6 preserved intact. OD-S8-01 and OD-S8-02 remain CLOSED. OD-S8-03, OD-S8-04, and GAP-S8-03 through GAP-S8-09 remain OPEN. Implementation status: NOT AUTHORIZED. Architecture design status: NOT AUTHORIZED.

### v1.0 Owner Approval Baseline

| Milestone | Authority | Outcome | Reference |
|---|---|---|---|
| **Independent Final Audit** | ChatGPT | **READY FOR OWNER APPROVAL**. Confirmed v0.6 nonce/IV normative consistency resolved; REQ-S8-004 remains MUST; no blocking specification defects remain; implementation and architecture implementation NOT AUTHORIZED. | Section 8 v0.6 audit verdict |
| **Owner Approval** | Project Owner | **EXPLICIT OWNER APPROVAL**. Approved Section 8 specification as official v1.0 requirements baseline. Promoted v0.6 to v1.0. Implementation NOT AUTHORIZED. Architecture implementation NOT AUTHORIZED. OD-S8-03, OD-S8-04, and GAP-S8-03–09 remain OPEN. | Owner Decision (2026-10-05) |

### v0.6 Revision History

| Correction | Finding | Resolution | Affected Locations |
|---|---|---|---|
| #1 | Nonce/IV normative consistency between deterministic uniqueness and randomized bounded collision probability: v0.5 stated that nonce reuse was strictly prohibited for all constructions, which conflicted with permitting randomized constructions that cannot mathematically guarantee zero collision probability | Reframed §7.5, REQ-S8-004, AC-S8-06, ADR-S8-03, §4, §6, and §28 to establish one consistent rule with two distinct branches: (a) deterministic constructions MUST guarantee uniqueness by construction subject to state-management rollback controls; (b) randomized constructions MUST strictly enforce cipher standard invocation limits and cryptoperiod rotation so that collision probability remains within permitted cryptographic bounds, without falsely claiming zero collision probability. Updated AC-S8-06 to test realistic verification criteria for both construction models. | §4 list item 4, §6 terminology table, §7.5, §19 REQ-S8-004, §23 AC-S8-06, §24 ADR-S8-03, §28 MUST summary |

### v0.5 Revision History

| Correction | Finding | Resolution | Affected Locations |
|---|---|---|---|
| #1 | Nonce/IV consistency between absolute uniqueness invariant and randomized constructions: REQ-S8-004 combined an absolute requirement of mathematical uniqueness with a probabilistic randomized construction, and AC-S8-06 imposed an absolute mathematical guarantee on a probabilistic mechanism | Reframed §7.5, REQ-S8-004, and AC-S8-06 to express a unified security invariant: nonce reuse under the same DEK is strictly prohibited. Explicitly distinguished deterministic constructions (guaranteeing uniqueness by construction) from randomized constructions (governed by invocation limits and cryptoperiod rotation ensuring collision probability remains cryptographically negligible per NIST SP 800-38D §8.2.2 / RFC 8439). Updated AC-S8-06 to be testable without contradiction. Harmonized ADR-S8-03, §4 summary, and §6 terminology. | §4 list item 4, §6 terminology table, §7.5, §19 REQ-S8-004, §23 AC-S8-06, §24 ADR-S8-03, §28 MUST summary |

### v0.4 Revision History

| Correction | Finding | Resolution | Affected Locations |
|---|---|---|---|
| #1 | Nonce uniqueness invariant vs. random generation: v0.3 asserted absolute uniqueness while presenting random nonces as an alternative, but random generation alone does not mathematically guarantee uniqueness without invocation limits and cryptoperiod controls | Reframed §7.5 and REQ-S8-004 to focus on the cryptographic security property (uniqueness invariant; no nonce reuse under a given DEK). Clarified that deterministic counters guarantee uniqueness by construction, while random nonces require strict invocation limits and rotation to maintain cryptographically negligible collision probability per cipher standards (NIST SP 800-38D, RFC 8439). Updated ADR-S8-03. | §7.5, §19 REQ-S8-004, §24 ADR-S8-03 |
| #2 | External dependency vs. cross-section interface scope in BC-S8-03: "Section 8's cryptographic operations depend on no external service other than the KPI" could be misread as denying Section 8's canonical cross-section interfaces | Clarified BC-S8-03 to explicitly distinguish Section 8's sole external key-management dependency (the abstract KPI) from its internal cross-section integrations (Section 1 storage and audit, Section 2 namespace taxonomy, Section 5 provenance sealing). Affirmed no external host daemons or third-party services are assumed. | §20 BC-S8-03 |

### v0.3 Revision History

| Correction | Finding | Resolution | Affected Locations |
|---|---|---|---|
| #1 | Compromised-key lifecycle: §11.3 rejected all wrap/unwrap for Compromised keys, contradicting §13.1's explicit allowance of historical decrypt/unwrap under elevated authorization | Reconciled §11.3 to distinguish protect operations (wrap — rejected for Compromised) from process operations (unwrap — permitted under elevated authorization per §13.1). Updated §13.1 Compromised row and AC-S8-08 for clarity. | §11.3, §13.1 lifecycle table, AC-S8-08 |
| #2 | `destroy_wrapped_dek` KPI abstraction: "key-ID registry record" assumed internal KPI implementation architecture | Replaced implementation-specific language with behavioral contract language ("permanently unusable", "all subsequent unwrap attempts fail permanently") | §11.2 KPI table, §11.2 DEK destruction paragraph |

### v0.2 Revision History

| Correction | Finding | Resolution | Affected Locations |
|---|---|---|---|
| #1 | REQ-S8-010 / DEK cache ambiguity | Synced "uncached" qualifier from §15.2 into REQ-S8-010 normative statement, §15.1, and AC-S8-13 | §15.1, §19 REQ-S8-010, §23 AC-S8-13 |
| #2 | Cryptographic erasure vs backup/replica keys | Scoped CE to keys actually destroyed; added §12.5 and GAP-S8-09 | §12.1, §12.5 (new), §19 REQ-S8-007, §23 AC-S8-10, §26 GAP-S8-09 |
| #3 | DEK generation/destruction responsibility | Clarified KPI operations table: DEK generation is local; KPI wraps/unwraps/destroys wrapped keys | §6, §11.2 |
| #4 | KEK lifecycle ownership under OD-S8-02 | Added ownership clarification distinguishing required lifecycle contract (Section 8) from concrete KEK management (host KPI) | §13.1 |
| #5 | "Sole external dependency" overstatement | Scoped to "Section 8's sole external key-management dependency" | BC-S8-03 |
| #6 | NIST SP 800-88 reference | Rev. 1 withdrawn 2025-09-26, superseded by Rev. 2 (verified against authoritative NIST CSRC). Updated normative reference to Rev. 2; preserved historical traceability to Rev. 1 | §6, §19 REQ-S8-007 |

**Implementation status:** NOT AUTHORIZED.
**Architecture design status:** NOT AUTHORIZED.
**Approval status:** OWNER APPROVED — REQUIREMENTS BASELINE (v1.0).
