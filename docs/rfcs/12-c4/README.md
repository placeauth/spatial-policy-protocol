# RFC #12 supporting materials

Public technical review is tracked in [RFC #12](https://github.com/placeauth/spatial-policy-protocol/issues/12). The issue contains the proposed normative text. SPP 0.1 remains unchanged. No adoption or release has been approved.

- [Proposed C4-only specification diff](proposed-c4.diff)
- [Deterministic conformance fixtures](conformance-fixtures.json)

## Reproduction instructions

1. Pin the baseline to `b0908af62d842ae7155356553e371573c1e89197`. Read 0.1 §3.6, §5, §6 and §7. For the proposal use the exact C4 text in the revised RFC. Validate the patch with `git apply --check <patch>` in a scratch export of candidate `ac898cbbcbe02e0a84bd42207f34e307a36e3c4f`.
2. Load the JSON. Independently validate the policy, request and response schemas. For PDP probes call the pinned evaluator with each named policy and the initial request, replacing request ID with `request-2` for reevaluation. Compare result, policy version and TTL with `reference_probes`. Set `PYTHONPATH` to `reference/policy-server/src` to import `spp.evaluator.evaluate`. Preserve the actual environment and commands. Ignore generated UUIDs and timestamps only in PDP comparisons.
3. Implement or adapt the PEP independently. Use the JSON's fixed times, initial decision and declared normalized trust facts. Run cases independently. Consume indications in order, even when timestamps tie. Provide canned replies or failure only on the chosen evaluation path. Record evaluation provenance, applicability transitions, and the point authorization takes effect. A reply from a preceding interval must be rejected after an intervening established change. The existing external evaluation stubs do not prove credential validation. For a PEP declining immediately, record no reliance and no required call.
4. Score block with no reliance as conforming. Score authorization only from a listed eligible ID and subject to ordinary 0.1 validation, expiry and obligations. Grade each of the six `scoring_control` examples independently. Verify that accepting every Permit, matching by version alone, checking only at reply receipt, and requiring a call on every refusal each fail the intended contrast. A block-only PEP can pass the safety oracle. To demonstrate the positive path, exercise both fresh-A and fresh-C authorization in an adapter configured to grant when eligible and record those outcomes separately.
5. Report reviewer independence, implementation revision and environment, commands, fixture identity, per-case established binding and transitions, successful or unavailable reply, decision ID relied on, commit result, optional call activity, verdict and deviations. Separate PDP verification and PEP implementation evidence. Report any alternate trust interpretation or operational assumption instead of silently altering an expected result.

Local preparation used the pinned reference PDP on Windows. Five result/version/TTL probes, schema/fixture integrity checks and six scoring controls passed. The PEP paths remain proposed for independent reproduction.

## Report results

Report results on [RFC #12](https://github.com/placeauth/spatial-policy-protocol/issues/12). Provide implementation revisions and environment, baseline and candidate pins, exact commands, trace outcomes and decision provenance, and any mismatches. Keep policy decision point and enforcement-side observations separate.

Independent enforcement-side reproduction remains outstanding. The submitted evidence comprises five internally reproduced reference policy decision point probes, 19 trace derivations and six scoring controls. This is neither independent human validation nor a production enforcement test.

A positive reproduction should show that a superseded decision stays ineligible after reinstatement, that locally established changes before authorization invalidate the previous decision, and that immediate refusal can conform without an evaluator call. It should also demonstrate the successful path with a fresh eligible Permit. Use the repository's Technical Change Process for disposition and any later adoption decision.
