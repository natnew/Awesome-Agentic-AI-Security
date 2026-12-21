---
rubric: resource-quality-rubric.md
artefact: Trustabl Probe
artefact_url_or_path: https://github.com/trustabl/agent-network-access-probe
artefact_version: 667313c58fd4fe6487bbbf7eddf87e38e293d659
last_checked: 2026-12-21
scored_by: Claude (AI-assisted assessment for affiliated contributor Brendan-trustabl)
scored_on: 2026-12-21
rater_count: 1
---

## Scores

| Criterion | Score (0–3) | Evidence | Notes |
|---|---|---|---|
| Relevance to agentic AI security | 2 | [README][readme]: runs an agent tool in an isolated sandbox, "observes the network destinations it actually reaches, and generates a least-privilege OpenShell `network_policies` draft from that evidence". | Egress scoping for agent tools is squarely an execution-security control. The tool produces the policy; it does not enforce it, so it covers the deriving step only. |
| Evidence-based claims | 2 | [README][readme] describes the mechanism concretely: cache keyed on "the tool's source content and effective run config", metadata and link-local addresses "always excluded from the generated policy", and `--allow-list` turning an observed-but-unlisted destination into a flag rather than an auto-add. | Claims are about mechanism rather than effectiveness, which is the right register. No effectiveness or coverage evaluation is published, and none was reproduced here. |
| Clarity and editorial quality | 2 | [README][readme] separates how it works, requirements, the runner choice, and the side-effect policy, and documents the Sigstore fallback behaviour when no CI identity is present. | Readable and specific about defaults. The relationship between the static pass and the sandbox pass could be stated earlier. |
| Recency and ongoing relevance | 2 | [Reviewed commit][commit], dated 2026-12-20. Public since September 2026. | Active, but with a short public history and no release-level track record to judge. |
| Transparency of limitations | 2 | [README][readme] states that a tool containing a side-effecting call shape is skipped by default, that the generated policy is an "unsigned draft", and that local signing falls back to a browser login recorded in a public transparency log. | The important defaults and their consequences are disclosed. The central limitation — that the draft only reflects paths exercised in the observed run — is implied by the design but not stated outright, so a reader could over-read the completeness of a generated allow list. |

## Aggregate

- Raw total: **10 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats**

## Reviewer commentary

The value here is the inversion of the usual allow-list problem: rather than
asking an author to enumerate the destinations a tool needs, which is the usual
reason an agent allow list ends up wider than necessary, the policy is derived
from destinations observed in a sandboxed run. The unconditional exclusion of
cloud metadata and link-local addresses is a sensible default for an SSRF-prone
surface.

The limitation a reader should hold onto is coverage: the draft reflects the
paths actually exercised, so a destination reached only on an unexercised branch
will be absent, and the first production run that takes that branch will be
denied or, if the policy is not enforced, unrecorded. The draft is unsigned and
needs review before use, and observation is not authorisation — the tool
generates a policy and something else has to enforce it. Independent evaluation
of the generated policies against known-good allow lists would strengthen a
future reassessment.

Disclosure: Brendan-trustabl is affiliated with Trustabl, the producer of
Trustabl Probe. This is an AI-assisted contributor assessment, not an
independent evaluation or a maintainer acceptance decision.

[readme]: https://github.com/trustabl/agent-network-access-probe/blob/667313c58fd4fe6487bbbf7eddf87e38e293d659/README.md
[commit]: https://github.com/trustabl/agent-network-access-probe/commit/667313c58fd4fe6487bbbf7eddf87e38e293d659
