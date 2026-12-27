---
rubric: resource-quality-rubric.md
artefact: AIGov Core
artefact_url_or_path: https://github.com/AIGovDev/aigov-core
artefact_version: b5c898ec5218e21e39a0e42031c149a6f3a33e9d
last_checked: 2026-12-27
scored_by: AIGov maintainer (AI-assisted self-assessment)
scored_on: 2026-12-27
rater_count: 1
---

# Resource scoresheet

## Scores

<!-- markdownlint-disable MD013 -->
|Criterion|Score (0-3)|Evidence|Notes|
|---|---|---|---|
|Relevance to agentic AI security|3|Core README and public reproduction snapshot document registered tool-call policy checks, approval handling and signed execution.|Relevant to the execution boundary and accountable delegated actions.|
|Evidence-based claims|2|The [pinned snapshot](https://github.com/AIGovDev/aigov-integrations/releases/tag/core-repro-b5c898ec) includes executable, SDK, checksums and a synthetic local reproduction guide.|Maintainer-produced evidence; no claim of independent validation or field effectiveness.|
|Clarity and editorial quality|2|Source README and reproduction guide specify runnable setup, test examples, pinned revision and limitations.|A practitioner can reproduce the scoped fixture; integration effort and coverage vary.|
|Recency and ongoing relevance|2|Source snapshot from December 2026 and repository checked 2026-12-27.|Recently maintained; not an established production track record.|
|Transparency of limitations|2|Reproduction release notes explicitly scope the artifact to local synthetic workflows, distinguish the evidence and independently observed state, and disclaim production guarantees.|Unregistered and bypassable tool paths remain outside enforcement.|
<!-- markdownlint-enable MD013 -->

## Aggregate

- Raw total: **11 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats; request maintainer review**

## Reviewer commentary

The relevant contribution is the distinction between agent-generated tool
requests, deterministic execution authorisation and verifiable evidence.
The reference is early-stage and the local fixture does not establish
performance or safety in distributed production systems. This is a
maintainer-affiliated self-assessment prepared with AI assistance, not an
independent endorsement; the inclusion decision belongs to reviewers.
