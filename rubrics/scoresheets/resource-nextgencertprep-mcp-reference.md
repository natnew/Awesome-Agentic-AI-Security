---
rubric: resource-quality-rubric.md
artefact: NextGenCertPrep MCP Permissions & Guardrails Reference
artefact_url_or_path: https://nextgencertprep.com/tools/gh-600-mcp-cheat-sheet/
artefact_version: fc98c373e32aaab45aae92eb726a0f703ff55ef3
last_checked: 2026-12-21
scored_by: yingjieapple2026-tech (author self-assessment, not independent review)
scored_on: 2026-12-21
rater_count: 1
---

## Scores

| Criterion | Score (0-3) | Evidence | Notes |
|---|---|---|---|
| Relevance to agentic AI security | 2 | Reference sheet and paired MCP topic guide cover MCP Resources vs. Tools vs. Prompts, `stdio` `stderr` hygiene, Streamable HTTP Origin/OAuth 2.1 audience checks, prompt-injection blast-radius isolation, and GitHub ruleset/environment gates. | Narrow educational teaching reference focused on MCP and coding-agent boundaries, not a comprehensive security framework. |
| Evidence-based claims | 2 | All claims link directly to primary specifications (MCP 2025-11-25 Server and Authorisation specs, GitHub Docs on Rulesets/CODEOWNERS/Environments, Microsoft Learn) listed on `/content-sources/`. | Synthetic teaching scenarios do not constitute empirical benchmark measurements or runtime validation. |
| Clarity and editorial quality | 2 | Clear structured comparison tables, calm option-by-option rationales, zero registration wall, and explicit vendor non-affiliation disclaimer on every page. | Author-maintained site also offers optional future study packs (currently closed); the linked reference and drills are completely free without sign-up. |
| Recency and ongoing relevance | 2 | Reviewed on 2026-12-21 against the 2025-11-25 MCP specification and December 2026 GitHub/Microsoft outlines; live commit recorded above. | Newly launched site (December 2026); short operating history does not yet demonstrate long-term community adoption. |
| Transparency of limitations | 3 | Explicitly discloses independent developer maintenance (no vendor affiliation), AI drafting assistance, zero exam dumps, and that educational exercises neither enforce runtime security nor predict official exam scores. | Scope and caveats are stated clearly on both the tool page and `/about/#editor`. |

## Aggregate

- Raw total: 11 / 15
- Floor rule triggered: no
- Verdict: Include with caveats, proposed for maintainer review.

## Reviewer commentary

This author self-assessment proposes inclusion strictly as a free educational reference and teaching drill under Tool Use, MCP, and Runtime Security—not as an independently audited security control or empirical benchmark. Its practical contribution is giving developers a quick, login-free way to test whether they distinguish MCP primitives, transport authorisation boundaries (`Origin` + OAuth 2.1 `aud`), and repository-level enforcement gates from ineffective prompt-only instructions. The maintainer should independently verify placement, wording, and scores before accepting.
