# SPP requests for comments

Use an RFC to invite technical review of a specific proposal. Report suspected
vulnerabilities privately under the [security policy](../../SECURITY.md).

## Submit a proposal

1. Check for related issues and classify your change under the
   [SPP Technical Change Process](../governance/spp-change-process.md).
   That process governs review and adoption.
2. Draft with the [Markdown template](TEMPLATE.md) or go straight to the
   [RFC issue form](https://github.com/placeauth/spatial-policy-protocol/issues/new?template=rfc.yml).
   Identify the authors and distinguish planned tests from completed work.
3. Use the GitHub issue number as the stable identifier (for example, RFC #123).
   Keep revisions and review discussion on that issue. Link related pull requests
   and retain independent authorship and attribution in summaries and follow-up work.

The project's Apache 2.0 licensing remains unchanged. An RFC grants no governance
authority and implies no institutional endorsement, certification, adoption or
production readiness.

## Track technical review

The form requests `rfc` and `rfc:proposed`. Maintainers keep `rfc` and replace
the status label as the discussion progresses.

| Status | When to use it |
| --- | --- |
| `rfc:proposed` | Check scope, classification and missing information with the authors. |
| `rfc:review` | Invite public feedback once the design is clear. Return here after material revisions or new evidence. |
| `rfc:experimental` | After review, accept a bounded experiment and identify what would support or refute its claims. |
| `rfc:validated` | Record which experimental claims independent review and reproducible results support, including limits. |
| `rfc:deferred` | Pause at any stage. Identify what would reopen review. |
| `rfc:rejected` | Explain why review concluded against proceeding and close the issue. |
| `rfc:closed` | Close completed, withdrawn or superseded work and link any successor. |

## Evaluate evidence and record the outcome

Match review depth to the change class and risk. Give reviewers time to assess
compatibility, failure behavior and trust boundaries. For experiments, publish
the revision, environment, fixtures, commands, expected and observed results,
and limitations. Include a negative control. For example, change one required
mapping in a successful adapter fixture and show that the adapter detects the
mismatch. Explain any evidence gaps.

Ask a reviewer independent of the authors to reproduce the claims and report
discrepancies. Seek independent implementation evidence for interoperability
where practical. Authors should respond to substantive objections on the issue.

At disposition, a maintainer should post a dated summary naming authors and
reviewers, the technical outcome, rationale, evidence, unresolved objections
and next steps. Link any permanent decision record required by the change process.

Experimental acceptance and validation leave normative SPP 0.1 unchanged.
Promotion requires at least one independent technical review, all other
promotion criteria and the full normative Technical Change Process, including
explicit Foundation governance approval and a permanent decision record.
