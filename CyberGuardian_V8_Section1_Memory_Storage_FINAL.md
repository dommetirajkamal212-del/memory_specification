# SECTION 1 — DURABLE MEMORY STORAGE ARCHITECTURE
### (Final Revision — All Identified Gaps Closed)

This revision incorporates every fix from the full review cycle, including the writer-handoff/versioning fix, outbox-on-handoff behavior, writer-lease lifecycle, deletion authorization, and key-rotation auditability. New or materially changed subsections are marked **[NEW]** / **[UPDATED]**. Everything else is carried forward unchanged from the prior approved draft.

---

## 1.1 Core Architecture Decision

CyberGuardian shall use a hybrid local + cloud durable memory architecture.

There shall be one logical CyberGuardian Memory System, with local and cloud storage functioning as different storage tiers rather than separate memory systems.

```
                 CyberGuardian Memory System
                            │
              ┌─────────────┴─────────────┐
              │                           │
        Local Memory                 Cloud Memory
        Fast / Local              Durable / Recovery
              │                           │
              └─────────────┬─────────────┘
                            │
                    Unified Memory
                        Service
```

The owner must not need to know where a memory physically resides. CyberGuardian shall determine the appropriate storage/retrieval path through the governed Memory System.

## 1.2 Local-First Requirement

Local storage shall provide: fast memory access; offline operation; working/current memory; locally cached durable memories; local runtime continuity.

CyberGuardian's core operation must continue when cloud connectivity is unavailable.

Cloud-only historical memories may be temporarily unavailable while the cloud is unreachable.

CyberGuardian must distinguish "the memory does not exist" from "the memory may exist but is currently unreachable."

## 1.3 Purpose of Cloud Durable Memory

Cloud storage shall provide: protection against laptop/device loss; durable long-term memory preservation; six-month-and-beyond historical retrieval; disaster recovery; a foundation for future multi-device continuity.

V8 does not claim to fully solve concurrent multi-device semantic conflict resolution.

Cloud memory is not a complete backup of the computer. The cloud memory domain must not automatically contain: passwords; API keys; credentials; approval tokens; sandbox identifiers; temporary working state; hardware-specific state; transient execution data.

## 1.4 Architectural Domain Separation

The following domains shall remain architecturally separate: Durable Memory ≠ RAG/Knowledge ≠ Live System State ≠ Trajectory/Evidence.

They may reference one another through governed interfaces where necessary, but they must not become one uncontrolled data pool.

Cloud Memory Synchronization applies only to the governed Durable Memory domain. It must not automatically synchronize: RAG indexes; FAISS/vector stores; static knowledge documents; live system state; trajectory/evidence stores; execution telemetry; OS state; sandbox state.

Any future cloud synchronization of another domain requires its own explicit architectural and governance decision.

## 1.5 Cloud Synchronization Governance

Cloud synchronization is an external network-egress capability because it transmits CyberGuardian data outside the local machine.

Cloud Memory Synchronization MUST NOT bypass CyberGuardian's security or network governance merely because it originates from the Memory Service.

The final architecture must explicitly determine whether cloud synchronization is governed through the existing ExecutionGate, or a dedicated, narrowly scoped Memory Sync / Network Egress Gate. This is an architecture-design decision, not an implementation assumption.

**Pending-decision behavior:** While the cloud-egress governance mechanism is undecided, unimplemented, unaudited, or not formally activated, cloud synchronization MUST remain disabled. No implementation may interpret "governance TBD" as authorization to transmit memory.

## 1.6 Cloud Memory Feature Flag

CyberGuardian shall introduce `cloud_memory_sync_enabled = false`, default FALSE.

Implementation of cloud-memory infrastructure does not authorize its use. Cloud synchronization may become operational only after: architecture finalization; security and egress boundary implementation; required testing; governance review; explicit owner activation consent.

## 1.7 Memory Write Security

Secrets and prohibited sensitive content must be detected before durable-memory formation.

```
User / Agent Input
       ↓
Memory Candidate
       ↓
Secret / Sensitive Content Scan #1
       ↓
Memory Write Policy
       ↓
Approved / Rejected / Quarantined
```

The Memory Write Policy must be able to reject or quarantine content containing: credentials; API keys; access tokens; private keys; authentication material; sensitive secrets; other explicitly prohibited sensitive content.

If the system cannot safely determine whether content is suitable for durable memory, it must fail closed or quarantine the candidate. Secret detection is a safety control, not a guarantee of perfect detection.

## 1.8 Lifecycle-Controlled Cloud Promotion

CyberGuardian shall reuse the existing memory lifecycle model: candidate, validated, active, superseded, expired, soft_deleted, quarantined.

Initial cloud promotion: candidate → NO; validated → YES; active → YES; superseded → controlled lifecycle handling; expired → NO NEW PROMOTION; soft_deleted → NO; quarantined → NO.

Only validated and active memories are eligible for initial cloud promotion. Unvalidated or quarantined content must never be promoted merely because it exists locally. Lifecycle transitions must be represented consistently across local and cloud durable state.

## 1.9 Defense-in-Depth Cloud Boundary Scan

A second independent sensitive-content scan shall occur immediately before cloud promotion.

```
Memory Formation → Secret Scan #1 → Memory Write Policy → Validated/Active Memory
   → Cloud Promotion → Secret Scan #2 → Encryption → Governed Network Egress → Cloud
```

If Scan #2 detects sensitive/prohibited content that Scan #1 did not detect: cloud promotion is DENIED → the record is quarantined → the sync operation is blocked → an audit event is created → the event is owner-visible. The operation must not silently retry until the safety condition is resolved.

## 1.10 Durable Local Synchronization Outbox

Cloud synchronization must not depend on volatile RAM or an assumption that the machine will remain online.

CyberGuardian shall maintain a durable local synchronization outbox for pending cloud-memory operations, supporting: durable persistence; crash recovery; restart recovery; offline operation; retry; idempotent delivery; duplicate-safe processing; preservation of deletion tombstones; appropriate ordering for dependent lifecycle changes.

Synchronization events must not be silently lost.

## 1.11 Memory Version / Ordering **[UPDATED]**

Dependent lifecycle changes require an explicit ordering mechanism.

Each durable memory shall have a monotonic version/sequence identifier sufficient to order its state changes. **This sequence is a property of the memory record itself, tracked globally (i.e., anchored to the cloud/durable tier as the arbiter of "current" state), not a counter maintained independently per device.** A device does not generate version numbers from a private local counter; it advances the record's version only from the last globally-known version it has synchronized or been issued, per the writer-lease mechanism in 1.13–1.14.

```
Memory: Apple preference
Version 1 → ACTIVE
Version 2 → SUPERSEDED
Version 3 → DELETED
```

A delayed older synchronization event must not overwrite or resurrect a newer lifecycle state.

**Epoch binding (closes the writer-handoff/versioning gap):** Each version is additionally tagged with the writer **epoch** under which it was created (see 1.14). A synchronization event is accepted only if both (a) its version number is greater than the record's currently known version, **and** (b) its epoch is greater than or equal to the record's currently known epoch. An event carrying a lower epoch is rejected outright regardless of its version number, which prevents a stale device — one that held writer authority under an old epoch and is only now reconnecting — from resurrecting or colliding with state written by a subsequent legitimate writer, even if its local version counter happens to be numerically high. The exact database/storage implementation is an architecture-design decision; the (version, epoch) ordering requirement itself is mandatory in V8.

## 1.12 Multi-Device Synchronization Scope

V8 establishes the foundation for future multi-device continuity but does not support concurrent multi-device durable-memory writes.

V8 supports a single active memory-writing device. Concurrent multi-device durable-memory writes are out of scope and MUST NOT be enabled until a governed conflict-resolution architecture exists. Full concurrent semantic conflict resolution is therefore explicitly deferred. Simple last-write-wins shall not be assumed to be sufficient for semantic memory.

## 1.13 Single-Writer Enforcement **[UPDATED]**

The single-writer rule shall be an enforced architectural boundary, not merely documentation.

The architecture shall provide a writer-lease / ownership / fencing mechanism (an **epoch**, per 1.11) to prevent unauthorized concurrent durable-memory synchronization. A stale or previously authorized device must not be able to synchronize new durable-memory writes after its writer authority has expired or been revoked — its held epoch will be lower than the current epoch and its events will be rejected per 1.11, regardless of local version numbering.

Offline-first behavior must be preserved where possible, but offline devices must not silently introduce concurrent cloud-synchronized writes outside the V8 single-writer boundary.

## 1.14 Writer Lease Lifecycle: Bootstrap, Handoff, and Forced Takeover **[NEW]**

The mechanism by which a device becomes — or stops being — the active writer must itself be a defined flow, not left implicit. Three cases are named:

**Bootstrap (first-time setup).** The first device on which cloud memory sync is configured and activated becomes the initial writer and is issued epoch 1. No prior writer exists to hand off from.

**Cooperative handoff (owner-initiated device switch).** When the owner explicitly designates a new active device (e.g., "I'm switching to my desktop now"):
```
Owner initiates handoff on new device
        ↓
New device requests writer lease from cloud tier
        ↓
Cloud tier confirms current writer is reachable and releases its lease
        ↓
Current epoch N → new epoch N+1 issued to the new device
        ↓
Old device's lease is revoked; its outbox transitions to
"pending re-authorization" (see 1.15)
```
A cooperative handoff requires the outgoing device to acknowledge release where reachable, ensuring no in-flight local writes are silently abandoned without the owner's awareness.

**Forced takeover (device lost, stolen, or unreachable).** When the previous writer device cannot be reached to cooperatively release its lease (e.g., it has been lost or is offline indefinitely):
```
Owner explicitly authorizes forced takeover on a new device
   (subject to the same recovery-authorization requirements as
    key recovery, 1.24)
        ↓
Cloud tier unilaterally revokes the unreachable device's epoch
        ↓
New epoch N+1 issued to the new device
        ↓
If the old device ever reconnects, its writes carry the old,
now-inferior epoch and are rejected per 1.11
```
Forced takeover MUST require explicit, authenticated owner action — it must never occur automatically merely because a device has been offline for some period, since that would make the single-writer boundary vulnerable to a simple denial-of-availability condition.

## 1.15 Non-Writer Device Outbox Handling **[NEW]**

A device that is not the current active writer — whether it has never held writer status, or has just had its lease revoked (1.14) — may still accumulate local memory-candidate activity (e.g., conversation on that device continues to generate candidates even though it cannot sync them as durable writes).

Such pending items MUST NOT be silently dropped and MUST NOT be silently promoted to durable memory once the device later regains connectivity or writer status. Instead:

```
Non-writer device local activity
        ↓
Held in that device's local outbox, marked
"pending writer authorization"
        ↓
Never auto-synced while non-writer
        ↓
On next legitimate writer-lease acquisition by that device (1.14),
owner is presented with the pending items for explicit review/promotion
        ↓
Owner approves → items proceed through the normal write path (1.7-1.9)
Owner declines / items are stale → discarded per local retention policy
```

This ensures a non-writer device is never a silent, unauthorized second source of durable memory, while also ensuring its local activity is not simply lost.

## 1.16 Cloud Synchronization Audit Trail **[UPDATED]**

Every cloud-memory synchronization operation must be auditable. The audit record must establish, as appropriate: memory identity; synchronization operation; lifecycle state; timestamp; destination/provider identity; content/payload hash; success/failure; retry state; correlation/operation identifier.

**Writer-lease and key-rotation events are explicitly included in this audit requirement**: every lease issuance, cooperative handoff, forced takeover (1.14), and every key rotation/revocation event (1.25) must produce its own audit record, on the same non-content-bearing basis as memory synchronization events — because these are security-sensitive state transitions in their own right, not merely internal bookkeeping.

The audit trail must not become another plaintext copy of the memory. The objective is to establish what was synchronized/changed, when, where, and whether it succeeded, without unnecessarily recording full sensitive memory content.

## 1.17 Deletion / "Forget" Propagation **[UPDATED]**

An owner-requested deletion must apply across both local and cloud durable memory.

```
Owner: "Forget X"
        ↓
Deletion authorization check (see below)
        ↓
Memory Lifecycle Change
        ↓
Local Soft Delete
        ↓
Minimal Durable Tombstone
        ↓
Local Sync Outbox
        ↓
Governed Cloud Synchronization
        ↓
Cloud Copy Invalidated / Deleted
```

**Deletion authorization (closes the access-control gap):** Deletion of shared/owner-level durable memory (Part XXI's `shared` namespace, from the parent memory-foundation volume) requires owner-level authorization — an agent may propose or request deletion of a shared record, but may not unilaterally execute it. An agent MAY delete memory within its own agent-scoped namespace without separate owner authorization, since that namespace is already scoped to the agent's own write authority. Task-scoped memory follows its task's own access policy. This mirrors the existing `access_policy`/namespace model already established for memory generally — no new authorization mechanism is introduced.

A stale cloud copy must never resurrect a memory that the owner has deleted. Deletion state must propagate across storage tiers.

## 1.18 Tombstone Content Minimization

Deletion tombstones must contain only the minimum information required to identify and synchronize the deletion: memory identity/reference; deletion timestamp; synchronization/operation metadata required for convergence. A tombstone must never contain the original memory content.

```
❌ Tombstone: "API key = ........"
✅ Tombstone: memory_id = <identity>, deleted_at = <timestamp>, operation_id = <identifier>
```

## 1.19 Expiration vs Historical Retention

Memory expiration and memory destruction are separate concepts. Expiration means the memory should no longer be treated as an active/current memory. Deletion means the memory has been explicitly removed according to the deletion policy.

```
ACTIVE → EXPIRED → Historical record may remain
```

An expired memory shall not automatically be treated as an active answer source merely because it remains historically stored. Six-month-and-beyond historical retention may therefore coexist with expiration. Actual destruction is governed separately by the retention/deletion policy.

## 1.20 Operational-Read Separation

The introduction of cloud memory does not change the existing operational-read boundary. No memory tier — local or cloud — may answer an OPERATIONAL_READ request.

```
OPERATIONAL_READ → Live System Tool → Existing execution/security governance → Live result
```

It must never use local or cloud memory to provide a remembered/historical value as current system state.

## 1.21 Response Grounding States

The Response Grounding Gate must distinguish at least three states:

- **GROUNDED** — relevant evidence was successfully retrieved and supports the response.
- **NOT_FOUND** — the relevant memory/evidence was searched and no applicable record was found.
- **UNAVAILABLE** — relevant evidence may exist, but the required storage/source is currently unreachable.

Cloud unavailable → UNAVAILABLE, never NOT_FOUND. CyberGuardian must never convert temporary source unavailability into a false claim that the memory never existed.

## 1.22 Local and Cloud Encryption

CyberGuardian shall protect durable memory both locally and in the cloud: local encryption at rest; encryption in transit; cloud-side encryption at rest; owner-controlled encryption keys; secure key storage; secure recovery mechanism.

**Local encryption / FTS5 reconciliation:** Local encryption at rest shall not require field-level encryption that prevents governed local FTS5 indexing and retrieval. The architecture shall prefer an appropriate storage-level/full-disk/database-container protection mechanism that preserves required local retrieval capabilities. CyberGuardian must not claim that storage-level encryption protects against a fully compromised, already-unlocked endpoint.

All local durable artifacts containing memory content must receive equivalent at-rest protection, including: local memory databases; synchronization outbox; persistent synchronization state; other durable memory artifacts. The exact encryption technology is an architecture-design decision.

## 1.23 On-Device Key Protection

Encryption keys must not be stored as plaintext in: ordinary configuration files; source code; memory databases; memory records; synchronization outboxes; other unprotected local storage.

The architecture may evaluate: OS keychain/credential store; TPM/hardware-backed protection; passphrase-protected key material; another appropriately protected mechanism. The exact mechanism is deferred to architecture design.

**Mandatory rule:** Plaintext encryption keys on ordinary persistent storage are prohibited.

## 1.24 Owner-Controlled Key Recovery

The primary encryption key shall remain under owner/CyberGuardian control. Recovery shall use an owner-held offline recovery secret, not cloud-provider key escrow. The recovery secret must be stored separately from the primary device and primary encryption key.

```
        OWNER
          │
  ┌───────┴────────┐
  │                │
Primary Key   Offline Recovery Secret
  │                │
  └───────┬────────┘
          ↓
   Authorized Recovery
          ↓
   Encrypted Memory
```

The cloud provider shall not receive decryption authority merely to simplify recovery. CyberGuardian explicitly accepts: if the owner loses both the primary key and the offline recovery secret, encrypted cloud memory may become permanently unrecoverable. This is an intentional security tradeoff in favor of owner-controlled confidentiality.

Forced takeover of writer status (1.14) is subject to this same recovery-authorization standard — a new device cannot claim writer authority over an existing encrypted memory store without the same authorized-recovery proof required for key recovery generally.

## 1.25 Key Rotation and Revocation **[UPDATED]**

CyberGuardian must support controlled encryption-key rotation and revocation. Rotation may be initiated by: explicit owner request; suspected or confirmed key compromise; security incident response; a future explicitly approved rotation policy. Automatic rotation must not be introduced without explicit governance.

The architecture must define how rotation applies to: active durable memories; historical encrypted memories; locally cached durable memories; synchronization outbox; cloud ciphertext. Deletion tombstones and non-content-bearing audit metadata shall not automatically require re-encryption merely because a memory encryption key rotates.

**Every rotation or revocation event must produce an audit record per 1.16.** The exact cryptographic rotation protocol is deferred to architecture design.

## 1.26 Cloud Destination Pinning

Cloud synchronization shall use an explicitly approved and pinned destination.

```
Memory Sync → Approved Destination Check → Allowed? → YES: Egress / NO: DENY
```

The architecture shall define controls for: approved cloud provider; approved endpoint(s); approved protocol; TLS/certificate validation; rejection of unexpected destinations; configuration integrity. A compromised or misconfigured Memory Service must not be able to redirect durable memory to an arbitrary external destination.

## 1.27 Cloud Egress Volume and Rate Limits

Cloud synchronization shall have bounded network/data-plane behavior: synchronization rate limits; volume limits; batch limits; abnormal-volume detection; alert/audit behavior; fail-closed behavior when defined limits are exceeded. Exact numerical limits are an architecture-design decision. The objective is to prevent a defect or compromise from turning memory synchronization into an unbounded data-exfiltration channel.

## 1.28 Quarantine Retention and Access

Quarantined memory is untrusted and must be handled separately from normal durable memory. Quarantined content: MUST NOT be promoted to cloud memory; MUST NOT be used as authoritative memory; MUST NOT be included in ordinary memory retrieval; MUST have restricted access; MUST receive at least the same local at-rest protection as durable memory; MUST be auditable; MUST have a defined retention period; MUST eventually be purged according to the approved quarantine policy. The exact retention period and authorized review mechanism are architecture/owner decisions.

## 1.29 Provider-Side Retention and Deletion

CyberGuardian's deletion command controls CyberGuardian's logical memory state, but provider-side retention mechanisms may independently preserve data. Approved cloud providers must therefore support deletion/retention behavior compatible with CyberGuardian's memory-deletion requirements, where technically possible.

Preferred posture: provider versioning disabled for durable memory where possible; provider retention/immutable backup features disabled for this data where possible; provider deletion semantics documented; residual provider-side retention explicitly identified. CyberGuardian must not claim complete physical provider-side destruction unless the provider's actual guarantees support that claim. Any unavoidable residual retention risk must be explicitly accepted before cloud activation.

## 1.30 Logical, Cryptographic, and Physical Deletion

CyberGuardian shall distinguish: **logical deletion** (no longer accessible through governed Memory APIs); **cryptographic deletion** (where supported, destruction/revocation of the relevant key renders retained ciphertext computationally inaccessible); **physical erasure** (actual sector-level destruction — an OS/filesystem/hardware/provider concern CyberGuardian cannot automatically guarantee).

CyberGuardian MUST provide governed logical deletion and, where supported, cryptographic erasure/key destruction. It MUST NOT claim guaranteed physical-sector erasure on SSDs or journaling filesystems unless independently verified.

## 1.31 Owner Activation Consent

Governance approval of the implementation is separate from permission to begin transmitting durable memory.

```
Architecture approved → Implementation verified → Security tests passed
   → Governance activation gate passed → Explicit owner consent
   → cloud_memory_sync_enabled = true
```

The owner must explicitly acknowledge that CyberGuardian will transmit approved durable memory outside the local machine to the approved cloud destination. Build-time approval must not be interpreted as permanent consent for cloud transmission.

## 1.32 Audit vs. "Forget"

When an owner forgets a memory: the actual memory content must be deleted/invalidated according to the deletion policy; content-bearing derived copies must not survive; synchronization deletion must be auditable. Minimal non-content-bearing audit metadata may remain for security accountability.

```
Before: Audit → memory content + destination + hash
After Forget: Audit → memory identity + deletion event + timestamp
```

The audit record must not preserve the original memory content merely for forensic convenience.

## 1.33 Data Portability

Durable memory must not become permanently locked to one cloud provider. CyberGuardian shall maintain a provider-independent logical representation sufficient to export and later re-import durable memory, preserving: memory identity; lifecycle state; provenance; timestamps; relationships; versions (including epoch, per 1.11); supersession information; deletion state; integrity information.

```
Export → Verify → Import to new provider → Integrity Verification
   → Owner Confirmation → Governed Deletion from Old Provider
```

After successful migration verification, the old provider's copy must be handled according to CyberGuardian's approved deletion policy. Migration must not leave unauthorized plaintext copies behind.

## 1.34 Endpoint Compromise Residual Risk

Owner-controlled encryption protects against cloud-provider plaintext access and reduces exposure from lost encrypted storage. It does not eliminate the risk of a compromised endpoint. If an attacker compromises a device while CyberGuardian is operating and has access to the authorized decryption capability, the attacker may potentially access locally available or decrypted memory.

Owner-controlled encryption does not protect against a fully compromised authorized endpoint. CyberGuardian shall rely on appropriate endpoint security, protected key storage, least privilege, process isolation, and existing security boundaries to reduce this risk. This is an explicitly accepted residual risk of the owner-controlled-key architecture.

## 1.35 V8 Multi-Device Boundary

V8 permits: one active memory-writing device; disaster recovery; cloud durability; restoration to another device after loss/replacement, subject to recovery authorization (1.24) and the writer-lease lifecycle (1.14).

V8 does not permit: concurrent durable-memory writes from multiple devices; ungoverned cross-device lifecycle conflicts; accidental last-write-wins behavior.

Full multi-device semantic conflict resolution is deferred to a future architecture phase. The single-writer boundary must be technically enforced through the epoch/lease mechanism (1.11, 1.13, 1.14), not documentation alone.

## 1.36 Architecture Decision Records **[UPDATED — new ADs added]**

**AD-V8-MEM-01 — Hybrid Durable Memory.** The previous local-only durability constraint is superseded, for laptop/device-loss protection, durable long-term memory, six-month+ retrieval, disaster recovery, and future multi-device continuity. The previous decision is not deleted; it remains architectural history. V8 does not introduce microservices or distributed databases merely for memory durability.

**AD-V8-MEM-02 — Governed Cloud Network Egress.** Cloud memory synchronization is an external network-egress capability requiring an explicit security/governance boundary; it must not bypass existing governance because it originates from the Memory Service. Final mechanism (ExecutionGate vs. dedicated gate) is an architecture-design decision.

**AD-V8-MEM-03 — Owner-Controlled Encryption.** Durable cloud memory uses owner/CyberGuardian-controlled keys. Recovery uses an owner-held offline recovery secret, stored separately from the primary device and key, not cloud-provider escrow. Loss of both may result in permanent loss of encrypted cloud memory.

**AD-V8-MEM-04 — Cloud Synchronization Disabled by Default.** `cloud_memory_sync_enabled = false` until architecture, egress governance, destination controls, security controls, encryption, synchronization durability, auditability, testing, governance review, and owner activation consent are all complete.

**AD-V8-MEM-05 — Cloud Destination Control.** Cloud synchronization may communicate only with explicitly approved destinations; arbitrary external destinations are prohibited.

**AD-V8-MEM-06 — V8 Single-Writer Boundary.** V8 supports a single active memory-writing device. Concurrent multi-device durable-memory writes are prohibited until governed semantic conflict resolution is implemented and approved. The boundary must be enforced through writer ownership/lease/epoch fencing, not documentation alone.

**AD-V8-MEM-07 — Global Epoch-Bound Versioning [NEW].** Memory record versioning is anchored globally (to the durable/cloud tier), not per-device, and is bound to a writer epoch. An event with a lower epoch than the record's current epoch is rejected regardless of its version number. This closes the gap where a stale reconnecting device could otherwise resurrect or collide with state written by a subsequent legitimate writer.

**AD-V8-MEM-08 — Deletion Authorization Boundary [NEW].** Deletion of shared/owner-level durable memory requires owner-level authorization. Agents may request but not unilaterally execute deletion of shared-namespace records. Agent-scoped memory may be deleted by its owning agent without separate owner authorization. This reuses the existing namespace/access_policy model; no new authorization mechanism is introduced.

## 1.37 Section 1 Acceptance / Testing Requirements **[UPDATED — new test groups added]**

Before cloud synchronization can be activated, implementation testing must demonstrate at minimum:

**Local Storage:** durable memory protected at rest; local retrieval (including FTS5) continues to function with the selected protection mechanism; synchronization outbox protected at rest; persistent memory artifacts protected; protected memory survives restart; unauthorized local access is rejected.

**Key Security:** keys not stored as plaintext on ordinary disk; authorized key retrieval works; unauthorized key retrieval fails; recovery works; recovery secret not stored on the primary device; loss of both primary key and recovery secret produces the defined unrecoverability behavior; key rotation/revocation works per the approved design; **rotation/revocation events produce audit records**.

**Cloud Synchronization:** flag defaults false; no egress while false; sync disabled while governance incomplete; only approved destinations accepted; unexpected destinations denied; egress governance enforced; rate/volume limits operate; abnormal synchronization detected/handled.

**Memory Security:** Scan #1 before formation; Scan #2 before cloud promotion; Scan #2 detection denies promotion; detected content quarantined; quarantined content cannot reach cloud; quarantined content receives required local protection; quarantine retention/access controls operate.

**Lifecycle:** only eligible states reach cloud initially; supersession preserved; expiration does not destroy historical state; deletion propagates; stale cloud state cannot resurrect deleted memory; tombstones contain no original content.

**Synchronization:** outbox survives restart; offline changes survive; retries idempotent; duplicates don't corrupt state; **(version, epoch) ordering prevents both stale-version and stale-epoch updates from overwriting newer state**; single-writer enforcement prevents unauthorized concurrent synchronization.

**Writer Lease Lifecycle [NEW]:** bootstrap issues epoch 1 correctly; cooperative handoff correctly increments epoch and revokes the prior device; forced takeover requires explicit authenticated owner authorization and correctly invalidates the prior epoch; a reconnecting revoked device's writes are rejected regardless of its local version numbering; non-writer device local activity is held pending authorization, never silently dropped and never silently auto-promoted (1.15).

**Deletion Authorization [NEW]:** an agent cannot unilaterally delete a shared-namespace durable memory without owner-level authorization; an agent can delete its own agent-scoped memory without additional authorization; unauthorized deletion attempts are rejected and auditable.

**Domain Separation:** explicit negative tests confirm cloud sync operates only on the Durable Memory domain — RAG, Live State, Trajectory, and execution data are all denied.

**Grounding:** GROUNDED / NOT_FOUND / UNAVAILABLE produced correctly per 1.21; cloud memory cannot answer OPERATIONAL_READ.

**Audit:** every sync operation, deletion, and key-rotation/lease event generates the required non-content-bearing audit record; failed/blocked synchronization is auditable.

**Multi-Device:** concurrent writes from multiple devices rejected; stale writer/fencing credentials cannot synchronize after revocation or supersession.

**Deletion:** logical deletion works; cloud deletion/invalidation works per provider capabilities; tombstones contain no original content; cryptographic deletion operates where supported; provider-side retention documented; physical-erasure claims are not made without evidence.

**Portability:** durable memory exportable in provider-independent form (including epoch/version history); exported state verifiable/importable; migration preserves identity, lifecycle, provenance, and integrity; old-provider data handled per deletion policy after migration; no unauthorized plaintext copies created.

## 1.38 Final Section 1 Decision

CyberGuardian shall use a single logical, local-first Memory System with durable cloud storage for long-term persistence and disaster recovery. Cloud synchronization is a separately governed external network-egress capability, disabled by default, restricted to explicitly approved destinations, protected by pre-formation and pre-egress security controls, controlled by memory lifecycle state, protected by local and cloud storage encryption, protected by owner-controlled keys and a separately held offline recovery secret, protected by a durable synchronization outbox with global epoch-bound versioning, bounded by egress limits, auditable without duplicating plaintext (including writer-lease and key-rotation events), synchronized with deletion tombstones, constrained by an enforced single-writer boundary with a defined bootstrap/handoff/takeover lifecycle, and governed by an explicit owner-authorization boundary for deletion of shared memory. Memory, RAG, live system state, and trajectory/evidence remain separate domains. V8 supports one active memory-writing device; full concurrent multi-device semantic conflict resolution is deferred.

```
SECTION 1 STATUS:
    REQUIREMENTS COMPLETE — NO OPEN ARCHITECTURAL GAPS IDENTIFIED
    READY FOR OWNER APPROVAL
```

Implementation is NOT authorized by this section. This section is the requirements and governance baseline that the later V8 architecture-design phase must satisfy. Owner review and explicit sign-off are required before this section is treated as approved.
