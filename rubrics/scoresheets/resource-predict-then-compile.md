---
rubric: resource-quality-rubric.md
artefact: "Predict-then-Compile: Deterministic Policy Compilation for Auditable, Policy-Swappable Guardrails on AI Agent Actions"
artefact_url_or_path: https://github.com/sudheervallandas/predict-then-compile
artefact_version: v2.2.0 (2026-12-08)
last_checked: 2026-12-08
scored_by: Sudheer Kumar Vallandas (project author; single-rater, self-assessment)
scored_on: 2026-12-08
rater_count: 1
---

# Resource scoresheet

## Scores

<!-- markdownlint-disable MD013 -->
|Criterion|Score (0-3)|Evidence|Notes|
|---|---|---|---|
|Relevance to agentic AI security|3|Compiles a versioned YAML policy against a typed risk record of an AI agent action (severity, harm domains, risk drivers) and returns an intervention with the rules that fired (repository README, "How it works").|Directly about policy enforcement on agent actions.|
|Evidence-based claims|2|Code, unit tests including fail-closed tests, and release notes for v2.2.0 describing fail-closed validation of policy files and risk records. Preprint on Zenodo, concept DOI 10.5281/zenodo.24619315.|Author-run tests and analyses only; results are development-phase only, and there is no independent review or external adoption yet.|
|Clarity and editorial quality|2|README describes the two stages, the bundled policies, installation, tests, and a minimal example that needs no dataset.|Research case study needs the separately released AgentRisk data.|
|Recency and ongoing relevance|2|v2.2.0 released on 2026-12-08; preprint v2 published on 2026-12-06.|Very new; maintenance record not yet established.|
|Transparency of limitations|2|README states that the paper reports development-phase results only and that the alternative policy is not strictly stricter than the illustrative policy (it loosens 143 of 9,240 exhaustive records).|No adoption or third-party evaluation is reported.|
<!-- markdownlint-enable MD013 -->

## Aggregate

- Raw total: **11 / 15**
- Floor rule triggered: no
- Verdict: **Include with reviewer-noted caveats (self-assessed by the author; second rater recommended)**

## Reviewer commentary

The project separates risk prediction from policy enforcement, so the policy
file can be changed without retraining the perception head, and each decision
lists the rules that fired. The v2.2.0 release adds fail-closed validation of
policy files and risk records. It is new, has a single
maintainer, and this scoresheet was written by the author.
