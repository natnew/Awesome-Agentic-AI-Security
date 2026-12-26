---
rubric: resource-quality-rubric.md
artefact: ToolShield Audit
artefact_url_or_path: https://github.com/lazarus426666/toolshield-audit
artefact_version: 4200361cd962fbdde2b197a35b40e1fda33decf6
last_checked: 2026-12-26
scored_by: AI-assisted contributor review
scored_on: 2026-12-26
rater_count: 1
---

## Scores

| Criterion | Score (0–3) | Evidence | Notes |
|---|---|---|---|
| Relevance to agentic AI security | 2 | The [README][readme] describes security checks for MCP tooling. | Directly relevant to the tool and MCP server boundary. |
| Evidence-based claims | 2 | The repository scanner and hosted scanner sections document the advertised audit scope. | Supports the catalogue description, not claims about detection accuracy or effectiveness. |
| Clarity and editorial quality | 2 | The quickstart and hosted scanner sections describe separate ways to use the tool. | The assessment is limited to the audit functions described in the entry. |
| Recency and ongoing relevance | 2 | The reviewed revision is dated 2026-12-25. | Recent public revision; long-term maintenance was not assessed. |
| Transparency of limitations | 2 | The repository scanner section states that it fetches only allowlisted files; the [catalogue entry][entry] states the limits of a clean result. | These are scope boundaries, not measured detection limits. |

## Aggregate

- Raw total: **10 / 15**
- Floor rule triggered: no
- Verdict: **Include with caveats**

## Reviewer commentary

The tool is directly relevant to reviewing what agents can call. This review
checked the public documentation and links; it did not run an audit or evaluate
detection effectiveness. Independent evaluation in representative agent
workflows would strengthen a future assessment.

[readme]: https://github.com/lazarus426666/toolshield-audit
[entry]: ../../resources/tools.md#toolshield-audit
