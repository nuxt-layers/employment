# Employment — UUID Generator dependency facet

**Status:** Target dependency facet only; not a complete artefact public contract, implementation or release. The respective approved conceptual design remains authoritative (architecture repository, `docs/capabilities/employment/capability-record.md`). Other public interfaces are outside this scoped reconciliation.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Recruitment handover admission facet (compatibility 1)

Additive target extension of the Employment conceptual createEngagement operation (POST /api/employment/engagements). The existing native create operation remains valid without a handover. Recruitment owns the immutable transfer, Employment owns its own draft and decisions. The structurally portable payload has no runtime import:

```ts
export namespace EmploymentRecruitmentV1 {
  export type Scope = { installationId:string;tenantId:string;ownerGroupId:string }
  export type SourceRef = { source:string;id:string;revision:string;observedAt:string;
    qualification:'confirmed'|'attested'|'pending'|'stale'|'unknown'|'revoked'|'disputed' }
  export type Payload = { offerId:string;offerRevision:number;
    candidate:{displayName:string;contacts:readonly {kind:'email'|'telephone';value:string}[];
      preferredLocale:string;preferredChannel?:string};
    terms:{title:string;pay:{amount:string;currency:string;period:string};hours:string;
      location:string;start:string;contractType:string;probation:string;documentRef?:SourceRef};
    position?:SourceRef;capacity?:SourceRef;
    conditions:readonly {type:string;state:'pending'|'satisfied'|'failed'|'waived'|'unknown';evidence:readonly SourceRef[]}[];
    sourceRevisions:readonly SourceRef[] }
  export type Transfer = { scope:Scope;handoverId:string;contentRevision:number;payloadDigest:string;
    payload:Payload;issuedAt:string;freshUntil:string;disclosureEvidence:SourceRef }
  export type CreateAddition = { handover?:Transfer }
  export type Outcome = { digest:string;outcome:'acknowledged'|'rejected'|'engagement-confirmed';
    engagementRef?:SourceRef;rejectionCode?:string;receipt:SourceRef }
}
```

This specifies the optional input facet of existing createEngagement, not a replacement for scoped party/category/jurisdiction/start/proposed terms, the existing command receipt, or its authorisation. Independently authenticate source/authorised delivery workload and qualified disclosure evidence (bound to exact scope, purpose, resource, digest and freshness); a digest alone is never authority. Require current scope, known revocations checked, exact source values, unexpired observation, and current Employment permission `employment.engagement.manage`. Verify Cryptographic sha256-v1 over RFC 8785 canonical JSON {schemaVersion:1,purpose:'employment-handover',installationId,tenantId,ownerGroupId,resource:{id:handoverId,type:'handover',version:contentRevision},operation:'employment-handover',revision:contentRevision,content:payload}; 64 lower-case hex. No synchronously required callback to Recruitment; no private store access. Deduplicate source handover ID and immutable content revision within scope; same digest replays original receipt, different digest conflicts. Reject expired, known revoked, altered, unqualified, out-of-scope or insufficiently authorised material without establishing an engagement. Employment independently validates party, category, employer, capacity and all applicable authority; receipt of an approved offer is not activation. Acknowledgement is admission of transfer, not engagement confirmation; engagement-confirmed requires actual independently committed engagement evidence, not a delivery receipt. Rejection contains safe code only; outcome receipt is a source-qualified Employment reference bound to the digest, scope and actual outcome. Authorised independent delivery conveys it to Recruitment recordHandoverOutcome; no direct mutation. Late withdrawal is handled through independent source notices/reconciliation and Employment's own lifecycle, not cross-domain atomic rollback. No new dependency, route or native operation change. Doubles cover replay, changed digest, expired/revoked/unknown evidence, denied/mismatched scope, refused and committed draft versus confirmed engagement. This is not an implementation or release.
