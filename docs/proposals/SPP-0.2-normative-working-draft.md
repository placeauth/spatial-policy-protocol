# Spatial Policy Protocol 0.2 — Normative Working Draft

**Status:** Candidate text for public review; not adopted  
**Protocol version:** Proposed SPP 0.2  
**Baseline:** SPP 0.1 remains the current normative specification  
**Decision authority:** Pending explicit Foundation Board approval under the applicable governance process  
**Review state:** Review cycle initiated by proposal; no independent reviewer commitment or approval is implied

This document is a separate candidate working draft. It does not amend, replace, or reinterpret [SPP 0.1](../../spec/SPP-0.1.md), its normative schemas, evaluator, fixtures, or published releases. Bracketed questions and all clauses below require review. No implementation is required to claim SPP 0.1 conformance based on this draft.

## 1. Proposed scope

This draft proposes to consider clarifications to the existing policy decision contract:

1. the authority responsible for a policy and the scope it governs;
2. the distinction between `permit`, `conditional`, and `deny`, including obligations;
3. policy and protocol version identification;
4. decision freshness and re-evaluation triggers; and
5. a portable minimum set of decision information for an implementation to expose or record.

This draft does not propose new identity proofing, geometry, robot control, transport authentication, credential formats, distributed revocation, planner semantics, or enforcement mechanisms.

## 2. Candidate clauses for review

The following are **candidate normative clauses**, not requirements in force. Reviewers should propose edits, identify conflicts with 0.1, or recommend removing a clause.

### C1 — Policy authority and governed scope

**Candidate:** A policy bundle MUST identify the authority responsible for issuing that bundle and the scope to which its rules apply. An evaluator MUST NOT treat a policy as applicable to a requested scope unless the evaluator can establish that the policy governs that scope under the deployment's declared scope model.

**Question:** Should the protocol define a portable scope relation, or require each deployment/profile to declare and test its scope model?

### C2 — Conditional results and obligations

**Candidate:** A `conditional` result MUST NOT authorize the requested action. The enforcement point MUST block the action until the stated conditions are satisfied and a new evaluation yields a result that permits continuation. An evaluator or enforcement point that cannot interpret or enforce a required obligation MUST fail closed for that action.

**Question:** Is “fail closed” sufficiently precise here? Should obligation handling distinguish unsupported, unsatisfied, and unenforceable cases in the exchange contract?

### C3 — Version identification

**Candidate:** Each request and decision MUST identify the SPP protocol version used for interpretation. An implementation MUST reject an unsupported protocol version without silently applying another version's semantics. Policy versions MUST be distinguishable from protocol versions.

**Question:** Is the 0.1 version rule adequate, or does this need an explicit negotiation or incompatibility result?

### C4 — Decision freshness and reevaluation

**Candidate:** An enforcement point MUST NOT rely on a decision after its declared validity interval. It MUST request a new evaluation when a material input to the decision changes, including actor, action, governed scope, relevant context, applicable policy version, or authorization state.

**Question:** Which input changes are objectively observable and which require deployment-specific definitions? How should clocks, expiry boundaries, unavailable evaluators, and long-running actions be handled?

### C5 — Minimum decision information

**Candidate:** A decision intended for exchange or durable audit SHOULD expose a unique decision identifier, protocol version, policy identifier and version, evaluation time, validity interval, decision result, and applicable governed scope when known. A record MUST distinguish values supplied by the requester from values asserted by the evaluator.

**Question:** Is durable audit in scope for the core protocol, or should decision records remain an optional profile? What privacy and data-minimization constraints apply?

## 3. Compatibility and security impact

This is a normative successor proposal and may be incompatible with existing SPP 0.1 consumers if adopted. No wire-schema change is made by this draft. Before adoption, the proposal needs:

- a clause-by-clause compatibility matrix against SPP 0.1 behavior and schemas;
- explicit protocol-version selection, migration, and unsupported-version behavior;
- an inventory of existing consumers and fixtures affected by each candidate requirement;
- security review of scope confusion, stale decisions, obligation bypass, forged or conflated decision fields, clock and replay assumptions, and fail-open behavior;
- privacy review if decision records or audit retention become normative; and
- revised clauses, schemas, examples, fixtures, and tests after review.

Until that analysis is complete, no claim is made that these clauses are backward compatible, secure for production, or implementable without ambiguity.

## 4. Evidence and independent review requirements

Existing repository evidence includes a non-normative engine-neutral Core Profile with native and OPA reference evaluators, an independent-implementation challenge, and a peer-review package describing Python, Node, and Rust verification against deterministic vectors. These are useful inputs to review, but repository-authored implementations and vectors are not independent external review evidence by themselves.

Before proposing adoption, record:

- at least one independent technical review of the candidate normative semantics;
- independent implementation or conformance evidence for any newly specified exchange behavior;
- the exact reviewer contribution or artifact and the scope actually examined;
- unresolved disagreements, reproductions, and dispositions; and
- security review findings and coordinated handling for any vulnerability-sensitive details.

No reviewer is named or represented as committed in this proposal.

## 5. Separate experimental tracks

The following remain separate experimental or integration tracks. Their existence, implementation, or release history does not promote them into SPP 0.2:

- signed admission envelopes, evidence trust, admission-profile lifecycle, and verification pipelines;
- decision receipts and receipt signatures;
- planner-aware route, action, and sequence constraints;
- telemetry and MCAP integration;
- production PKI, issuer federation, hardware attestation, robot control, and physical enforcement.

Each would require its own scope, evidence, compatibility/security analysis, independent review, and explicit promotion decision before inclusion.

## 6. Open questions for public review

1. Which specific 0.1 ambiguities create a demonstrated cross-implementation or safety problem?
2. Are C1–C5 sufficiently bounded to form a coherent 0.2, or should any be split into optional profiles?
3. Which existing standards and vocabularies should be reused, and where would SPP add incompatible duplication?
4. What compatibility mode, migration path, and failure outcomes are required?
5. What independent implementation evidence is proportionate to each clause?
6. What review period and evidence package should be used? The current change process sets no fixed duration.
7. What is the Foundation's authorized path and procedure for Board approval? This repository does not document a delegated standards authority, voting threshold, or Board procedure.

## 7. Approval and release gate

This proposal is **not adopted**. Public comments, maintainer review, implementation evidence, or a draft PR merge cannot substitute for Foundation approval. The normative 0.2 text MUST NOT be merged as adopted protocol text or released until the applicable Foundation Board approval is explicitly documented, the required reviews and compatibility/security work are complete, and the final decision record identifies the actual authority and outcome.

## 8. References

- [SPP 0.1](../../spec/SPP-0.1.md)
- [SPP Technical Change Process](../governance/spp-change-process.md)
- [Technical peer-review entry point](../review/README.md)
- [Security reporting guidance](../../SECURITY.md)
