---
rubric: resource-quality-rubric.md
artefact: "camelguard: CaMeL capability runtime for MCP agents"
artefact_url_or_path: https://github.com/aniketatgithub/camelguard
artefact_version: v0.1.0 (2026-12-15)
last_checked: 2026-12-15
scored_by: Aniket Kumar Tikariha (tool author; single-rater, self-assessment)
scored_on: 2026-12-15
rater_count: 1
---

# Resource scoresheet

## Scores

<!-- markdownlint-disable MD013 -->
|Criterion|Score (0-3)|Evidence|Notes|
|---|---|---|---|
|Relevance to agentic AI security|3|Directly addresses indirect prompt injection steering tool use: plan fixed before untrusted data exists, capability tags on every value, policy gate before each MCP dispatch.|Fits tool use, MCP, and runtime security; implements the CaMeL design (arXiv:2503.18813).|
|Evidence-based claims|2|38 deterministic tests cover validator rejections, tag propagation, each policy rule with a paired safe control, and a poisoned-inbox case blocked with zero sends across the MCP stdio boundary; CI on Python 3.10-3.13.|Author-run tests only; demo extractor is a labelled simulated stand-in; no real-model or AgentDojo numbers yet.|
|Clarity and editorial quality|2|README states the narrow claim, the five mechanisms, a runnable demo, and status/limits in one screen.|No separate documentation site; planner and policy surfaces need careful reading.|
|Recency and ongoing relevance|2|v0.1.0 released 2026-12-15; checked the same day.|Brand new; maintenance record and adoption not yet established.|
|Transparency of limitations|3|README and entry state what is not claimed (plan quality, tool safety, extracted-value truth), simulated demo, no loops in v0.1, and no affiliation with the paper authors.|Limitations sit next to the claims, including in this scoresheet.|
<!-- markdownlint-enable MD013 -->

## Aggregate

- Raw total: **12 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats (self-assessed by the author; second rater recommended)**

## Reviewer commentary

The value is the form: CaMeL as a maintained runtime with an MCP transport,
where the official research code is unmaintained. The entry should keep its
caveats visible - it is new, single-maintainer, unbenchmarked against a real
model, and this scoresheet was written by the author.
