---
rubric: resource-quality-rubric.md
artefact: "Agent Card Scanner Core"
artefact_url_or_path: https://github.com/agentcollusion/agent-card-scanner-core
artefact_version: v0.5.1 (2026-09-25)
last_checked: 2026-12-18
scored_by: AgentCollusion (maintainer submission, AI-assisted self-assessment)
scored_on: 2026-12-18
rater_count: 1
---

# Resource scoresheet

## Scores

<!-- markdownlint-disable MD013 -->
| Criterion | Score (0-3) | Evidence | Notes |
| --- | --- | --- | --- |
| Relevance to agentic AI security | 2 | The CLI verifies signatures on discovery metadata before an A2A client delegates a task. | Covers one stage of delegation. |
| Evidence-based claims | 2 | The [signature tests](https://github.com/agentcollusion/agent-card-scanner-core/blob/v0.5.1/test/crypto-algorithms.test.mjs) cover matching keys and modified cards. | Maintainer tests only. |
| Clarity and editorial quality | 2 | The [release README](https://github.com/agentcollusion/agent-card-scanner-core/blob/v0.5.1/README.md) shows how to supply public keys and require a signature. | Readers must decide which keys to trust. |
| Recency and ongoing relevance | 2 | Version 0.5.1 was released on 25 September 2026. | Partial coverage of the protocol. |
| Transparency of limitations | 3 | The unsigned example passes the default policy with an advisory. The README explicitly excludes identity, authorisation and revocation checks. | The example shows why a passing result alone is insufficient. |
<!-- markdownlint-enable MD013 -->

## Aggregate

- Raw total: **11 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats**

## Reviewer commentary

The useful distinction is between checking a card against a selected key and
deciding who may act. A client must still establish trust in that key and
enforce permissions for the requested operation. This is a single assessment
from the project team. Independent review is welcome.
