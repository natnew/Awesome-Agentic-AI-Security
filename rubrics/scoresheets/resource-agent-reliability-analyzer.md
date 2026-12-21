---
rubric: resource-quality-rubric.md
artefact: Agent Reliability Analyzer
artefact_url_or_path: https://github.com/trustabl/agent-reliability-analyzer
artefact_version: 8c47ff8836d92026e2df2981190aae9c8f245fc3
last_checked: 2026-12-21
scored_by: Claude (AI-assisted assessment for affiliated contributor Brendan-trustabl)
scored_on: 2026-12-21
rater_count: 1
---

## Scores

| Criterion | Score (0–3) | Evidence | Notes |
|---|---|---|---|
| Relevance to agentic AI security | 2 | [README][readme] states the rules cover "tool grants that exceed what the agent claims to do", "a subagent granted `Bash` despite a read-only description", "a skill that auto-approves unrestricted shell access" and "a user-controlled URL flowing into a fetch". | Directly about agent authority and tool boundaries, read from source. It analyses the declared surface, not a running system, so it covers one stage of the execution-security problem rather than the whole of it. |
| Evidence-based claims | 2 | [COVERAGE.md][coverage] records per rule batch what is judged and what is not, and repeatedly states where precision was not established, for example "no true positive outside the fixture, so precision is not measured". | The documentation is unusually explicit about unmeasured precision, which supports the claims it does make. There is no independent evaluation, and the rule counts are self-reported; nothing here was reproduced for this assessment. |
| Clarity and editorial quality | 2 | [README][readme] shows real scan output, the six-scope model, and the exit-code contract; [ARCHITECTURE.md][arch] carries the implementation reference. | A reader can tell what is checked and what the output means. The README is long and partly promotional in structure, so the scope model takes some reading to locate. |
| Recency and ongoing relevance | 3 | [Reviewed commit][commit], dated 2026-12-21. The coverage matrix carries dated review lines through December 2026. | Active development with a visible per-batch change record. |
| Transparency of limitations | 2 | [COVERAGE.md][coverage] lists what is "Not covered" and "Not built" per batch, including an SDK that "is discovered (agents, tools, MCP servers) but has no rules yet". | Gaps are named rather than implied. False-positive and false-negative rates in production use are not quantified, and the limits of static analysis against runtime-acquired authority are not stated as plainly as the per-rule gaps. |

## Aggregate

- Raw total: **11 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats**

## Reviewer commentary

The strongest evidence is the coverage matrix, which states per rule batch what
the analyser does not judge and where precision has not been measured. That is
the opposite of the usual pattern for a vendor-published scanner and it is the
main reason this scores as it does.

The main gap is that no independent party has evaluated the rules against real
agent repositories, so detection effectiveness is undemonstrated outside the
project's own fixture. The structural limitation is static analysis itself: the
tool reads declarations and call shapes, so authority acquired at runtime, and
behaviour that depends on model output, are outside what it can see. A clean
scan is not evidence that a deployed agent is safe, and the entry should be read
as a review-time control that pairs with runtime enforcement, not as a
substitute for it.

Disclosure: Brendan-trustabl is affiliated with Trustabl, the producer of Agent
Reliability Analyzer. This is an AI-assisted contributor assessment, not an
independent evaluation or a maintainer acceptance decision.

[readme]: https://github.com/trustabl/agent-reliability-analyzer/blob/8c47ff8836d92026e2df2981190aae9c8f245fc3/README.md
[coverage]: https://github.com/trustabl/agent-reliability-analyzer/blob/8c47ff8836d92026e2df2981190aae9c8f245fc3/COVERAGE.md
[arch]: https://github.com/trustabl/agent-reliability-analyzer/blob/8c47ff8836d92026e2df2981190aae9c8f245fc3/ARCHITECTURE.md
[commit]: https://github.com/trustabl/agent-reliability-analyzer/commit/8c47ff8836d92026e2df2981190aae9c8f245fc3
