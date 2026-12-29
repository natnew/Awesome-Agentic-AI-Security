---
rubric: resource-quality-rubric.md
artefact: "ZAL (ZeroLog Agent Language)"
artefact_url_or_path: https://github.com/ZerologCH/zal
artefact_version: v0.5.0 (d158c5c4f9)
last_checked: 2026-12-29
scored_by: ZeroLogAdminCH (tool publisher; single-rater, self-assessment)
scored_on: 2026-12-29
rater_count: 1
---

# Resource scoresheet

## Scores

<!-- markdownlint-disable MD013 -->
|Criterion|Score (0-3)|Evidence|Notes|
|---|---|---|---|
|Relevance to agentic AI security|3|Repository `SPEC.md` and compiler/VM crates enforce declared tool capabilities, effect checking, sealed `Secret<T>` leak prevention, and nested execution and memory budgets (`BudgetError.Memory` in `v0.5.0`) prior to execution.|Directly addresses tool authorisation, secret leakage, and bounded execution on the Protect plane.|
|Evidence-based claims|2|Public Rust workspace includes differential VM vs Cranelift JIT/AOT parity tests, `#![forbid(unsafe_code)]` across core compiler/IR/CLI/LSP crates, reproducible suites in `benchmarks/`, and a 31-task offline evaluation harness in `tests/agent-eval/README.md`.|Substantiated by public code and test suites, though independent third-party security audits are not yet published.|
|Clarity and editorial quality|2|`README.md`, `SPEC.md`, `ARCHITECTURE.md`, and `CHANGELOG.md` document language semantics, journalled checkpoint/resume (`JournalStore` append-only JSONL), and breaking changes.|Clear technical documentation, though the language is specialist and early-stage.|
|Recency and ongoing relevance|2|Release `v0.5.0` published on 2026-12-28 (HEAD `d158c5c4f9`), checked on 2026-12-29.|Active development and directly aligned with secure agent runtimes, but too recent to establish a long-term maintenance track record.|
|Transparency of limitations|2|`README.md` and `LICENSE` disclose early-stage maturity and the BSL 1.1 source-available licence (converting to Apache 2.0 after four years), and scope boundaries are explicit.|Compile-time capability and `Secret<T>` checks do not substitute for OS-level sandboxing or untrusted-context prompt-injection defences.|
<!-- markdownlint-enable MD013 -->

## Aggregate

- Raw total: **11 / 15**
- Floor rule triggered: no
- Verdict: **Include with reviewer-noted caveats (self-assessed by publisher; second rater recommended)**

## Reviewer commentary

ZAL is directly relevant to runtime enforcement, capability scoping, and
credential-leakage controls for agentic workflows, backed by a public
specification, reproducible `benchmarks/`, and an append-only JSONL
`JournalStore` for durable runs. Because it is early-stage (`v0.5.0`),
source-available under BSL 1.1 rather than OSI open source until conversion,
and self-scored by its publisher without a second rater yet, independent
maintainer review and explicit caveats alongside the catalogue entry are
warranted.
