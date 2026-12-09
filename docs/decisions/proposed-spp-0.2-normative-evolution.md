# Proposed decision — SPP 0.2 normative evolution

**Date:** 2026-12-09  
**Status:** proposed  
**Affected protocol/version:** Possible successor to normative SPP 0.1; candidate SPP 0.2  
**Decision authority:** Pending; no Board approval is recorded by this proposal  
**Outcome:** No adoption decision made

## Proposal

Initiate a public review cycle to determine whether a bounded normative SPP 0.2 should clarify policy authority and governed scope, conditional decisions and obligations, protocol/policy versioning, decision freshness and reevaluation, and minimum decision information.

The candidate language is maintained separately in [SPP-0.2-normative-working-draft.md](../proposals/SPP-0.2-normative-working-draft.md). All candidate clauses remain open for revision or removal.

## Rationale

SPP 0.1 is the current normative baseline. Later experimental work and implementation experience raise useful questions about scope binding, cross-engine semantics, version interpretation, freshness, and decision evidence. A public scoping cycle can test whether these changes solve a demonstrated interoperability need before any normative text is adopted.

## Alternatives considered

- Keep SPP 0.1 unchanged and continue only experimental work.
- Clarify selected ambiguities through non-normative implementation guidance.
- Develop optional profiles for scope, obligations, or decision records rather than changing the core protocol.
- Defer normative evolution until independent review evidence is available.

## Compatibility impact

Unknown and potentially breaking. This proposal changes no 0.1 text, schema, evaluator, fixture, or release. Adoption would require a clause-by-clause compatibility matrix, migration and version-selection behavior, and synchronized schemas/examples/tests where applicable.

## Security impact

No runtime security behavior changes in this proposal. Candidate clauses could affect governed-scope confusion, stale decision reliance, obligation bypass, version downgrade/interpretation, data integrity, and privacy in durable records. These require independent security analysis before adoption. Vulnerability details must follow [SECURITY.md](../../SECURITY.md).

## External/interoperability considerations

Existing internal reference implementations, deterministic vectors, and an independent-implementation challenge provide evidence inputs but do not by themselves establish independent review or conformance to candidate SPP 0.2 clauses. No external endorsement, adoption, or reviewer commitment is claimed. Independent review and reproducible interoperability evidence remain required.

## Separate tracks

Signed admission envelopes and trust, receipts, planner-aware work, and telemetry/MCAP remain experimental and out of scope unless separately proposed, reviewed, and explicitly approved for promotion.

## Decision authority and approval gate

The SPP Technical Change Process requires explicit Foundation-governance approval before a normative change is adopted. The repository documents no delegated standards authority, Board procedure, or voting threshold. This record does not invent one. The applicable Foundation Board approval and its actual record must be added before the outcome can become accepted.

## Outcome

**No decision on adoption.** This record remains proposed and must not be read as Foundation approval or SPP 0.2 adoption.
