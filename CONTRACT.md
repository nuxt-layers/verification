# Verification — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/verification/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Comments Engine age-assurance finding binding (target version 1)

Compatibility 1, target server-only projection for Comments Engine. This is additive to existing public interfaces and is not implementation or acceptance evidence. It is a reusable owner-supplied binding of the named conceptual operations, not a new browser endpoint, host business adapter or reverse dependency. No private imports.
 
```ts
type Id = string
type Token = string
type Instant = string
type Scope = { installationId: Id; ownership: 'installation' } |
  { installationId: Id; ownership: 'group'; tenantId: Id; groupId: Id }
type Resolution<T> = {status:'qualified';value:T;validUntil:Instant} |
  {status:'absent'|'denied'|'unknown'}
```

UUIDs canonical RFC 9562; tokens non-empty and at most 256 UTF-8 bytes; times UTC ISO 8601. Closed version-1 objects; reject malformed, unknown fields and mismatched scope. Caller/workload, permissions, current standing and assurance come from verified server context bound at composition, never a supplied ID or token. A qualified response expires at the earliest source, policy, evidence or authority expiry. Absent/denied/unknown never grants permission; conceal inaccessible existence. Bounded requests and deadlines; unknown commitment requires lookup/reconciliation of the original operation, never new-key retry. Independent test doubles reproduce permission, scope, expiry, invalidation, failure and uncertain outcomes; no production substitute.

Derived from approved Verification record §3 VER-I04/I05/I10 and QualifiedFinding. Verification owns qualification, issuer and revocation; Comments Engine evaluates current contribution/appreciation authority and applicable age policy. The `qualified-finding` binding projects VerifyClaim/Threshold, CheckAttestationStatus and permitted DiscloseFinding through trusted workload:

```ts
type CommentFindingInput = {scope:Scope;subjectId:Id;requirement:Token;purpose:Token}
type CommentFinding = {satisfied:boolean;findingRef:Token}
interface CommentVerificationBinding {
 qualify(input:CommentFindingInput):Promise<Resolution<CommentFinding>>
}
```

Requirement is an immutable configured policy/claim threshold reference, including required age threshold, audience, purpose, assurance, jurisdiction, policy revision and maximum freshness; no hardcoded universal age, caller-supplied threshold or unverified date of birth. Resolve existing opaque subject binding and permitted qualified finding for exact scope and purpose; check current trusted issuer, method/profile, status, qualification, expiry and disclosure. Qualified satisfied true only when all requirements are proved at current time; qualified false only for a definite scoped insufficient finding; pending, withdrawn, stale, indeterminate, untrusted or inaccessible evidence maps unknown or concealed denial. Return only findingRef and boolean plus bounded validity; no age, birth date, identity document, provider raw response or evidence payload. On revocation or policy/subject change recheck before action; no cached authority or lifetime claim. Provider unavailable or necessary proof missing denies age-gated actions. A finding is evidence, not a role, permission or account admission. No new proof collection flow in Comments Engine.
