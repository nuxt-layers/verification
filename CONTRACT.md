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

## Credentials-facing issuer-trust and qualified-finding facet (compatibility 1, additive)

The approved [Verification conceptual specification](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/verification/capability-record.md) §§2–5 owns issuer trust and independently qualified claim assessment. The prior UUID Generator and other published facets remain unchanged. This is a target subset, not a claim of complete Verification implementation or release.

```ts
export namespace VerificationCredentialsV1 {
export type Id = string
export type Instant = string // qualified UTC RFC 3339, millisecond precision
export type Revision = number // positive safe integer, source-owned
export type Scope = Readonly<{installationId:Id;tenantId:Id;ownerGroupId:Id}>
export type Ref = Readonly<{owner:string;type:string;id:Id;scope:Scope;revision?:Revision}>
export type Context = Readonly<{scope:Scope;actor:Ref;purpose:string;correlationId:Id}>
export type ReadResult<T> =
 | {state:'complete';value:T;scope:Scope;observedAt:Instant;asOf:Instant;freshUntil:Instant;revision:Revision}
 | {state:'partial'|'stale';value?:T;scope:Scope;observedAt:Instant;asOf:Instant;limitations:readonly string[]}
 | {state:'concealed'|'denied'|'unavailable'|'unknown';code:string;correlationId:Id}

 export type TrustInput = {issuer:Ref;source:Ref;mandate:Ref;intendedUse:string;audience:Ref;
   jurisdiction:string;profile:Ref;requiredAssurance:string;evidence:Ref;maxAgeSeconds:number}
 export type ClaimCheck = {evidence:Ref;claim:string;subject:Ref;purpose:string;audience:Ref;
   requiredAssurance:string;maxAgeSeconds:number;profile:Ref}
 export type IssuerFinding = {ref:Ref;issuer:Ref;source:Ref;mandate:Ref;
   outcome:'sufficient'|'insufficient'|'rejected'|'indeterminate';
   dimensions:readonly {code:string;state:'confirmed'|'refused'|'indeterminate'}[];
   assurance:string;policy:Ref;checkedAt:Instant;effectiveAt:Instant;validUntil:Instant;caveats:readonly string[]}
 export type QualifiedFinding = {ref:Ref;claim:string;value:boolean|string|number;
   subjectBinding:Ref;issuer:Ref;source:Ref;profile:Ref;method:string;assurance:string;
   policy:Ref;checkedAt:Instant;effectiveAt:Instant;validUntil:Instant;
   status:Ref;freshness:'current'|'stale'|'unknown';caveats:readonly string[];
   disclosureRestrictions:readonly string[]}
 export type StatusResult = {state:'valid'|'invalid'|'expired'|'revoked'|'suspended'|'superseded'|'unsupported'|'unavailable'|'indeterminate';
   evaluation:Ref;checkedAt:Instant;lastSuccessfulCheck?:Instant;freshUntil:Instant;
   expiresAt:Instant;scope:Scope;historical:boolean}
 export type Evaluation<T> =
   | {state:'completed';result:ReadResult<T>}
   | {state:'accepted'|'pending';operation:Ref}
   | {state:'rejected'|'uncertain';code:string;operation?:Ref}
 export type Meta = {idempotencyKey:string;expectedRevision?:Revision}
 export interface Service {
   EvaluateIssuerTrust(c:Context,input:TrustInput,meta:Meta):Promise<Evaluation<IssuerFinding>>
   VerifyClaim(c:Context,input:ClaimCheck,meta:Meta):Promise<Evaluation<QualifiedFinding>>
   GetEvaluation(c:Context,x:{ref:Ref}):Promise<ReadResult<IssuerFinding|QualifiedFinding>>
   CheckAttestationStatus(c:Context,x:ClaimCheck & {attestation:Ref;asOf?:Instant},meta:Meta):Promise<Evaluation<StatusResult>>
 }
}
```

Transport is the existing VER-I03 POST /api/verification/v1/issuer-evaluations, VER-I04 POST /claim-evaluations, GET /evaluations/:id and VER-I05 POST /attestations/:id/status-check; existing JSON/meta and qualified receipt semantics apply. Scope from trusted caller/workload, `verification.finding.evaluate`, `verification.finding.read`, `verification.finding.check` as applicable (registered resource:action form); bound audience, purpose, exact claim/source/issuer/mandate/profile revision, current assurance, freshness and lawful disclosure. Provider resolves actual target from source; mismatching or concealed identity is not disclosed. No raw external proof through this interface: use existing bound request/presentation intake when required, then qualified evidence ref. Unknown, accepted, stale, partial, negative, expired or withheld findings never imply current issuer or credential validity. Only complete sufficient issuer finding and current qualified exact claim/status with no blocking caveat may support a positive observation; Credentials independently verifies its own mandate/profile, source truth, holder, proof and status and never delegates its decision. Recheck current source and authority before reliance; a previously positive finding cannot override revocation. Preserve report/observation times and authority refs; historical status never current. If mandatory Audit custody/evidence unavailable, withhold favourable reliance. Distinguish technical status from domain result; use existing verification code catalogue (including source-stale, evidence-insufficient, provider-uncertain, clock-untrusted); no retry of uncertain command before lookup. Independent doubles exercise all variants, pending-to-current retrieval, stale/negative findings, cross-scope concealment, revoked status, duplicate command and failure of Audit custody. Versioned AttestationSuspended/Revoked/Expired/Superseded and IssuerTrustChanged events trigger requery, not direct credential mutation. No dependency cycle, private import or authority transfer.

## Recruitment verification-status binding (compatibility 1)

The `verification-status` target facet exposes the existing `VerificationCredentialsV1.Service.VerifyClaim`, `GetEvaluation` and `CheckAttestationStatus` without alteration. Recruitment supplies exact scoped subject, evidence, claim, approved purpose, audience, required assurance, profile and max age (and attestation when checking status); use the same trusted IAM workload context and existing evaluate/read/check permissions and provider receipt/error semantics. Only an exact current complete finding with qualified positive claim, current status, sufficient assurance, unexpired validity and no blocking caveat supports a positive evidence observation. Pending/accepted, rejected, uncertain, stale, partial, denied, revoked and unknown remain distinct; retain operation reference and look up before retry. Historical status does not prove current validity; invalidate on source changes and requery at consequential use. No raw proof forwarding, no identity or qualification decision inferred, no automatic recruitment decision. Verification owns findings, Recruitment owns reliance and human decisions. Existing Credentials integration remains unchanged. This additive named facet is target-only.
