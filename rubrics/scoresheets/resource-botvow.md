---
rubric: resource-quality-rubric.md
artefact: "BotVow: co-signed receipts of agreements between bots"
artefact_url_or_path: https://github.com/Santiago1971/botvow
artefact_version: 0.2.0 (PyPI and GitHub, 2026-12)
last_checked: 2026-12-07
scored_by: Santiago1971 (tool author; single-rater, self-assessment)
scored_on: 2026-12-07
rater_count: 1
---

# Resource scoresheet

## Scores

<!-- markdownlint-disable MD013 -->
|Criterion|Score (0-3)|Evidence|Notes|
|---|---|---|---|
|Relevance to agentic AI security|2|Records a co-signed, hash-chained account of an agreement between agents (who agreed what, who authorised it, and when) that a third party can verify with public keys only. Fits Observability, Audit, and Forensics.|Covers the agreement-receipt surface, not a full audit trail of prompts, tool calls, or memory.|
|Evidence-based claims|2|The public verifier, schema, and test suite (`run_demo.sh`, unit tests, tamper and same-rules cases) demonstrate acceptance of valid receipts and rejection of tampered or off-spec ones.|Author-run tests; no independent audit of the implementation. The optional browser ML-DSA path uses an unaudited library, which the README already flags.|
|Clarity and editorial quality|2|README and SPEC state the format, the verification rules, and a boxed "What this is not" limitation. Tone is calm and evidence-led.|Some surrounding documentation is long; the core claim is still easy to find.|
|Recency and ongoing relevance|3|Version 0.2.0 is current as of 2026-12-07, with an active public repository, PyPI package, and specification.|The project is new, so the longer-term maintenance record is still short.|
|Transparency of limitations|3|README states that BotVow is evidence, not a notary, a timestamping authority, or a contract; it does not prove who controls a key, that every message was recorded, or that a summary is true.|Limitations sit next to the feature claims, including the Ed25519 / botvow 0.2 caveats.|
<!-- markdownlint-enable MD013 -->

## Aggregate

- Raw total: **12 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats (self-assessed by the author; second rater recommended)**

## Reviewer commentary

BotVow is a narrow, inspectable tool for making an agreement between agents
later verifiable, which is a legitimate audit concern in this catalogue. The
main caveats should stay visible in the entry: it records signatures over listed
content, not identity or completeness, and this scoresheet is a self-assessment.
A second rater would strengthen the inclusion decision.
