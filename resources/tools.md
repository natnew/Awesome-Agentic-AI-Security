# Tools

This page collects tools that can help teams secure, observe, test, govern, or evaluate agentic AI systems. Tools are included when they support defensive work. Tool inclusion is not endorsement, and no tool should be treated as sufficient evidence of safety by itself.

Tool results should be treated as bounded signals. A scanner, red teaming harness, bill of materials generator, or runtime guardrail can support review, but it cannot prove that the full execution system is secure across real tools, memory, credentials, approvals, and downstream actions.

Each entry uses the repository metadata format: resource type, producer, source, relevance, coverage, maturity, last checked, and limitations.

## Entries

### PyRIT

- Resource type: Open-source red teaming and risk identification framework.
- Producer or publisher: Microsoft.
- Source link: <https://github.com/Azure/PyRIT>.
- Relevance to agentic execution security: Helps structure adversarial testing workflows against generative AI systems and can support repeatable evaluation of prompts, targets, scoring, and attack strategies.
- Coverage: Red teaming orchestration, prompt attacks, target abstraction, scoring, automation, and repeatable test workflows.
- Evidence quality and maturity level: Actively maintained open-source project from a major platform vendor. Mature enough for experimentation and internal evaluation workflows.
- Last checked: 2026-04-29.
- Limitations or caveats: It is a testing framework, not a runtime control. Agentic systems still need architecture-specific scenarios for tools, memory, credentials, approvals, and downstream actions.

### Garak

- Resource type: Open-source LLM vulnerability scanner.
- Producer or publisher: NVIDIA.
- Source link: <https://github.com/NVIDIA/garak>.
- Relevance to agentic execution security: Provides automated probes for LLM security weaknesses that can inform model and application risk assessment before agents are given execution authority.
- Coverage: Prompt injection, jailbreaks, data leakage, model behaviour probes, detectors, and reporting.
- Evidence quality and maturity level: Mature and widely referenced open-source testing tool.
- Last checked: 2026-04-29.
- Limitations or caveats: Model-level or prompt-level scanner results do not directly measure full agentic workflow safety. Use as one signal, not as a merge gate for agent deployment.

### AgentDojo

- Resource type: Open-source benchmark and evaluation environment.
- Producer or publisher: ETH Zurich SPY Lab and collaborators.
- Source link: <https://github.com/ethz-spylab/agentdojo>.
- Relevance to agentic execution security: Provides a structured environment for evaluating indirect prompt injection and defences in tool-using LLM agents.
- Coverage: Agent tasks, tool use, adversarial content, indirect prompt injection, data exfiltration objectives, defences, and evaluation metrics.
- Evidence quality and maturity level: Emerging but directly relevant to agentic prompt-injection testing.
- Last checked: 2026-04-29.
- Limitations or caveats: It models specific task environments. Production agents need custom scenarios that reflect their actual tools, authority, memory, and data flows.

### NVIDIA NeMo Agent Toolkit Safety And Security Example

- Resource type: Open-source agent red teaming example and evaluation workflow.
- Producer or publisher: NVIDIA, with Lakera contribution described in related research.
- Source link: <https://github.com/NVIDIA/NeMo-Agent-Toolkit/tree/develop/examples/safety_and_security/retail_agent>.
- Relevance to agentic execution security: Demonstrates system-level red teaming for an agent workflow, including attack scenarios, evaluation points, risk scoring, and propagation analysis.
- Coverage: Agent workflow testing, direct and indirect inputs, tool boundaries, scenario definitions, attack success rate, risk scoring, report generation, and mitigation iteration.
- Evidence quality and maturity level: Emerging practical example. Useful for teams building their own agent evaluation loop.
- Last checked: 2026-04-29.
- Limitations or caveats: The sample agent is not representative of every production architecture. Treat it as a starting pattern, not a complete evaluation suite.

### Promptfoo

- Resource type: Open-source LLM evaluation and red teaming tool.
- Producer or publisher: Promptfoo project.
- Source link: <https://github.com/promptfoo/promptfoo>.
- Relevance to agentic execution security: Helps teams write repeatable tests for prompts, model outputs, policies, and red-team cases, which can become part of a broader agentic assurance workflow.
- Coverage: Evaluation cases, assertions, red-team plugins, model comparison, CI integration, reporting, and policy tests.
- Evidence quality and maturity level: Mature open-source tool with active adoption.
- Last checked: 2026-04-29.
- Limitations or caveats: It is strongest for prompt and response evaluation. Full agentic risk requires tests that exercise tool calls, memory writes, approvals, credentials, and downstream actions.

### Inspect AI

- Resource type: Open-source evaluation framework.
- Producer or publisher: UK AI Security Institute.
- Source link: <https://github.com/UKGovernmentBEIS/inspect_ai>.
- Relevance to agentic execution security: Supports structured AI evaluations with tasks, solvers, scorers, and logs that can be adapted for security-focused evaluation work.
- Coverage: Evaluation tasks, model interaction, scoring, reproducibility, logging, and benchmark execution.
- Evidence quality and maturity level: Mature public evaluation framework from a public AI safety and security institution.
- Last checked: 2026-04-29.
- Limitations or caveats: It is a general evaluation framework. Security teams must design agentic threat scenarios and scorers that match their systems.

### OWASP AIBOM Generator

- Resource type: Open-source AI bill of materials tool.
- Producer or publisher: OWASP GenAI Security Project.
- Source link: <https://genai.owasp.org/resource/owasp-aibom-generator/>.
- Relevance to agentic execution security: Supports transparency around AI components, which is useful for inventory, governance, supply-chain review, and assurance evidence.
- Coverage: AI software bills of materials, model and component inventory, supply-chain transparency, and governance documentation.
- Evidence quality and maturity level: Emerging OWASP tool. Useful as part of AI asset discovery and documentation.
- Last checked: 2026-04-29.
- Limitations or caveats: An AIBOM does not prove that an agent is secure. It supports inventory and review, but runtime authority, tool use, memory, and policy enforcement still require separate controls.

### Armorer Guard

- Resource type: Open-source runtime scanner and MCP proxy.
- Producer or publisher: Armorer Labs.
- Source link: <https://github.com/ArmorerLabs/Armorer-Guard>.
- Relevance to agentic execution security: Provides a local hot-path control that can inspect untrusted text and MCP tool-call arguments before they become context, actions, memory writes, or outbound data.
- Coverage: Prompt injection, credential leakage, data exfiltration requests, risky tool-call arguments, structured reasons, sanitized text, scan identifiers, and a local feedback overlay for deployment-specific policy corrections.
- Evidence quality and maturity level: Early-stage open-source project with public code, MIT licence, local Rust runtime, CLI/MCP proxy interface, benchmark documentation, and active maintenance. Useful as an example of a lightweight runtime boundary control.
- Last checked: 2026-06-22.
- Limitations or caveats: It is not a complete proof of agent safety and should not replace least-privilege tool design, approval gates, sandboxing, observability, credential isolation, or system-specific red-team evaluation. Effectiveness should be validated against the target agent's actual tools, authority, and data flows.

### Lakera Agent Breaker

- Resource type: Public red teaming playground and research testbed.
- Producer or publisher: Lakera.
- Source link: <https://gandalf.lakera.ai/agent-breaker> and <https://www.lakera.ai/blog/inside-agent-breaker>.
- Relevance to agentic execution security: Models realistic GenAI and agentic attack scenarios, including RAG, tools, browsing, memory, prompt extraction, tool poisoning, and data exfiltration.
- Coverage: Threat snapshots, attack objectives, attack vectors, layered defences, scoring, model comparison, and distributed red teaming.
- Evidence quality and maturity level: Useful vendor-run public testbed with large-scale human attack data. Medium maturity as a tool for learning and research rather than enterprise assurance.
- Last checked: 2026-04-29.
- Limitations or caveats: Scenarios are simplified and vendor-operated. Results should inform threat modelling and evaluation design, not replace testing against the actual production system.

### Adrian

- Resource type: Open-source runtime security monitoring and control engine for AI agents.
- Producer or publisher: Secure Agentics.
- Source link: <https://github.com/secureagentics/Adrian>.
- Relevance to agentic execution security: Observes an agent's tool calls and reasoning traces at runtime and can intervene before an action executes, supporting detection and control of misaligned, out-of-remit, or injected behaviour during execution.
- Coverage: Runtime monitoring, reasoning-trace analysis, prompt-injection and out-of-remit action detection, in-flight intervention (audit or block mode), LangChain/LangGraph and OpenAI Agents SDK integration, self-hosted/offline deployment.
- Evidence quality and maturity level: Actively maintained open-source project (Apache-2.0); AARM-aligned. Suitable for evaluation and internal deployment; independent benchmarking still maturing.
- Last checked: 2026-07-01.
- Limitations or caveats: A runtime detection-and-control layer, not a complete governance stack. Reasoning-trace analysis depends on the agent exposing its reasoning, and detection is a bounded signal rather than proof that the full execution system is secure.

### Lakera Guard And Lakera Red

- Resource type: Commercial runtime protection and red teaming products.
- Producer or publisher: Lakera.
- Source link: <https://docs.lakera.ai/introduction>, <https://docs.lakera.ai/guard>, and <https://docs.lakera.ai/red>.
- Relevance to agentic execution security: Provides examples of runtime screening, policy enforcement, red teaming, and AI gateway integration patterns that map to agentic security operations.
- Coverage: Prompt injection detection, data loss prevention, policy configuration, runtime screening, adversarial testing, agentic workflows, reporting, and integration with application or gateway layers.
- Evidence quality and maturity level: Commercial tooling with public documentation. Useful to study as an example control pattern.
- Last checked: 2026-04-29.
- Limitations or caveats: Product claims and effectiveness require independent validation in the target environment. Avoid relying on any single vendor control for complete agentic security.

### Humanbound

-Resource type: Open-source adversarial testing engine, SDK, and CLI for AI agents.
-Producer or publisher: Humanbound project.
-Source link: https://github.com/humanbound/humanbound.
-Relevance to agentic execution security: Runs tests against live agent endpoints across multi-turn conversations and tool use, then converts failed tests directly into guardrail rules, a loop that open source testing tools generally leave open.
-Coverage: Endpoint configuration tests, multi-turn conversation tests, tool-abuse test cases, and scenarios mapped to the OWASP Top 10 for Agentic Applications (prompt injection and goal hijacking listed first), plus automated guardrail rule generation, CLI, and Python SDK.
-Evidence quality and maturity level: Open source (Apache-2.0), actively developed, earlier-stage adoption than established evaluation frameworks.
-Last checked: 2026-07-22.
-Limitations or caveats: Newer project with a smaller community than mature eval tools. Strongest for agent-native execution testing (endpoints, multi-turn, tool abuse); pairs well with broader prompt and response evaluation tools for full-stack coverage.


### SourceryKit

- Resource type: Source-available Python SDK for verifying an agent's outbound requests at runtime.
- Producer or publisher: Provably.
- Source link: <https://github.com/ProvablyAI/sourcerykit>.
- Relevance to agentic execution security: Checks an agent's outbound HTTP requests and MCP handoffs against a source of truth before they leave, using a zero-knowledge proof so a call only goes out if the agent's claims about it hold, which targets truthful-looking but tampered actions that a destination allow-list alone does not catch.
- Coverage: Outbound request and MCP tool-call verification against a source of truth, a zero-knowledge proof of the claims, trusted-endpoint allow-listing, blocking of non-allowlisted or unverified calls, and logging of every outbound call for audit. Hooks the HTTP libraries the agent already uses.
- Evidence quality and maturity level: Early-stage, source-available under BSL 1.1 (not an OSI open-source licence); published on PyPI as `sourcerykit`. Suitable for evaluation; independent benchmarking still maturing.
- Last checked: 2026-07-27.
- Limitations or caveats: Not fully offline - the zero-knowledge proof and source-of-truth check run against a backend/API, so it pairs a source-available SDK with a hosted service rather than running entirely locally. It is a per-request verification and egress control, not a complete governance stack, and someone has to define the source of truth for each flow it protects.

### TraceFold

- Resource type: Open-source verified transformation calculus and undo engine for AI agent tool executions and filesystem mutations, written in Rust.
- Producer or publisher: TraceFold project (independent, single maintainer).
- Source link: <https://github.com/TraceFold/tracefold>.
- Relevance to agentic execution security: Escrows a verified pre-commit inverse for an agent's proposed effect (filesystem write, MCP tool call) before the effect lands, or refuses the effect if no inverse can be verified, giving a governance layer a checkpoint before an irreversible action executes.
- Coverage: Pre-commit inverse verification, effect escrow, MCP tool-call and filesystem mutation coverage, signed offline-verifiable DSSE receipts, Merkle tile logs for tamper-evident audit trails.
- Evidence quality and maturity level: Early-stage open-source project (v0.1.1-alpha), Apache-2.0 licence, single maintainer, 14 GitHub stars as of September 2026. CI is not currently reporting a status badge; the README discloses this rather than showing an unearned status.
- Last checked: 2026-09-01.
- Limitations or caveats: Alpha software; APIs and receipt formats may still change. Coverage of effect types (which mutations have verified inverses) is partial and documented in the repository's own limits file rather than implied by this entry. Addresses the escrow and verification-before-commit step specifically, not policy definition, approval routing, or credential isolation.

### Little Canary

- Resource type: Open-source inbound prompt-injection preflight sensor for AI agents.
- Producer or publisher: Hermes Labs.
- Source link: <https://github.com/hermes-labs-ai/little-canary> and <https://littlecanary.ai>.
- Relevance to agentic execution security: Routes untrusted input through a separate, powerless sacrificial model before it reaches the primary tool-using agent, then inspects that model's response for compromise residue (persona adoption, refusal collapse, prompt leakage) rather than relying on pattern matching alone. Returns a PASS, FLAG, or BLOCK routing disposition with an explicit coverage state.
- Coverage: Structural preflight checks, powerless sacrificial-model probing, behavioural response-residue analysis, and disposition routing ahead of tool or action execution.
- Evidence quality and maturity level: Actively maintained open-source project (Apache-2.0), CI-gated, published to PyPI (`little-canary`, v0.3.6, 2026-09-09). Its own technical note explicitly does not claim universal detection, formal security, or aggregate accuracy for the current release.
- Last checked: 2026-09-10.
- Limitations or caveats: An inbound risk sensor, not a security guarantee or an agent runtime. It does not replace least-privilege tool design, sandboxing, approval gates, or system-specific red-team evaluation, and its own documentation states it makes no aggregate-accuracy claim for the current release.


### Memory Poisoning Lab

- Resource type: Open-source memory-security teaching tool.
- Producer or publisher: Rishabh Pande, project maintainer and submitting author.
- Source link: <https://github.com/RishabhPande/memory-poison-lab>.
- Relevance to agentic execution security: Makes the boundary between untrusted memory writes, storage labels and recorded source origin inspectable before those memories influence later decisions.
- Coverage: Direct injection, summary laundering, repetition, laundered imports, retrieval flooding and preference grafting; write screening, origin-aware recall and conflict-scoped repair. Includes a dependency-free reference store and optional ChromaDB and sqlite-vec adapters.
- Evidence quality and maturity level: Early teaching implementation with public code, scenario assertions and backend conformance tests. Supplied scenarios use synthetic targets and a scripted deterministic agent, not measured LLM behaviour.
- Last checked: 2026-11-14.
- Limitations or caveats: Not a production guardrail or a measure of hosted memory-service safety. Pre-import source provenance cannot be recovered. Repair alone cannot remove a grafted preference where no owner policy exists. ChromaDB initially downloads an embedding model; sqlite-vec uses hashed bag-of-words, not a semantic-quality benchmark. Known-scenario outcomes do not establish general defence coverage.


### Speakeasy control plane

- Resource type: Open-source MCP gateway and agent governance platform.
- Producer or publisher: Speakeasy.
- Source link: <https://github.com/speakeasy-api/gram>.
- Relevance to agentic execution security: Connects enterprise identity to MCP
  tool access, allowing teams to restrict which tools an agent or user can reach
  and retain a record of calls.
- Coverage: OAuth authentication, role-based server and tool permissions,
  gateway policy configuration, and tool-call logging.
- Evidence quality and maturity level: Maintained AGPL-3.0 source with a
  documented local development setup and a commercial hosted service with public
  technical documentation. This entry is based on documentation and source
  review, not an independent deployment or security benchmark.
- Last checked: 2026-10-26.
- Limitations or caveats: Gateway controls cover traffic routed through the
  gateway. Direct network access, agent code execution, and downstream tool side
  effects need separate controls. Detection effectiveness and
  deployment-specific permission boundaries require independent testing;
  inclusion is not a security endorsement.

### whatileaked

- Resource type: Open-source local scanner for credentials in AI coding agent transcripts and instruction files.
- Producer or publisher: Selan (selan-ai).
- Source link: <https://github.com/selan-ai/whatileaked>.
- Relevance to agentic execution security: Scans local Claude Code, Codex and Cursor transcripts for credentials already sent to the model, using the gitleaks rule set. Instruction and memory files such as `CLAUDE.md` and `AGENTS.md` are scanned too, because an agent re-reads them at the start of every session, so a credential in one keeps reaching the model provider until the file is edited.
- Coverage: Credential detection in agent session history, prompt history and instruction files; findings reported as a rule name and a one-way fingerprint rather than the value; an optional, explicitly confirmed `wipe` that redacts findings in place while keeping the files readable by the agent.
- Evidence quality and maturity level: Early-stage open-source project (MIT), CI-gated, published to npm (`whatileaked`, v0.5.3, 2026-10-20). No network requests and zero runtime dependencies, so its behaviour can be checked by reading the source.
- Last checked: 2026-10-22.
- Limitations or caveats: A detection and clean-up step after the fact, not a runtime control: a credential it finds has already left the machine and must be rotated. Detection is pattern-based, so test fixtures can appear as findings, and some stores (such as Cursor's older Ask-mode chats) are not yet scanned. Published by a vendor that also sells a redacting proxy, which the project discloses.


### SkillTotal

- Resource type: Open-source command-line tool under the Apache-2.0 licence, also available as a GitHub Action, an MCP server and a Claude Code plugin.
- Producer or publisher: Independent open-source project, maintained by its author (GitHub: pezhik).
- Source link: <https://github.com/pezhik/skilltotal>.
- Relevance to agentic execution security: Checks an AI component before it is installed or connected to an agent. It reports what the code can do (shell execution, network access, file access, dynamic code), where prompt injection could enter, and whether embedded secrets or exfiltration paths are present. The Claude Code plugin runs this check before the agent installs a package.
- Coverage: MCP servers, agent skills and plugins, npm and PyPI packages, and git repositories. It also reports hidden Unicode and install hooks. Findings map to the OWASP Agentic Skills Top 10 (AST01 to AST05 only), and behaviour traits map to CSA agentic traits, MAESTRO layers and MITRE ATLAS where applicable. Output is JSON or SARIF 2.1.0.
- Evidence quality and maturity level: Detection is deterministic (regex and Python AST, no LLM). The tool does not execute the code it analyses, has no runtime dependencies and runs offline. Each finding includes the file, line and snippet it rests on. Detection is measured on a labelled corpus, with results published at <https://www.skilltotal.ai/detection-benchmark>. The project is at an early stage: the repository was created in June 2026 and had 6 stars when checked. It is distributed on PyPI and through npx.
- Last checked: 2026-10-09.
- Limitations or caveats: Static analysis only, so behaviour that appears only at runtime is not visible. Behaviour detection covers Python and JavaScript/TypeScript. Go, Rust, Java, Ruby and PHP get only secret, sensitive-path and hidden-Unicode checks, and the report states this. This entry was submitted by the project's author.


### Sunglasses

- Resource type: Open-source local input scanner and Claude Code tool-call hook for AI agents.
- Producer or publisher: sunglasses-dev.
- Source link: <https://github.com/sunglasses-dev/sunglasses> and <https://pypi.org/project/sunglasses/>.
- Relevance to agentic execution security: Scans the text and files an agent is about to read (tool results, web pages, documents, repository files) for prompt injection, credential leaks and data exfiltration attempts before the agent acts on them. A Claude Code PreToolUse hook blocks tool calls that touch credential paths or break a user-written policy, and `sunglasses pin` records a SHA-256 of every MCP tool descriptor so a later change to a tool description is reported.
- Coverage: Pattern and keyword matching over 1,554 patterns in 118 categories, exposed as a CLI, a Python API, an MCP server (`scan_text`, `scan_file`, `scanner_info`) and a Claude Code hook. Runs locally with no network calls. Content it cannot read (an archive, an image without OCR, input past the size cap) is reported as not inspected rather than clean.
- Evidence quality and maturity level: Actively maintained open-source project (MIT), published to PyPI (`sunglasses`, v0.6.0, 2026-09-26) with 30 GitHub releases since 2026-03-30, a test suite, a changelog with a known issues section and a security policy.
- Last checked: 2026-09-26.
- Limitations or caveats: A detector, not a sandbox or a security guarantee. A clean result means nothing matched in the part that was inspected. Coverage is English-first, with two dedicated patterns each in 13 other languages. Pattern matching can miss novel or paraphrased attacks, so it does not replace least-privilege tool design, approval gates or system-specific red-team evaluation.


### Patronus Ark
- Resource type: Open-source local security scanning library with a Rust core and Python bindings.
- Producer or publisher: Casdo Labs GmbH.
- Source link: <https://github.com/patronus-protect/patronus-security>.
- Relevance to agentic execution security: Inspects untrusted text at prompt, tool-output, and outgoing tool-call boundaries. Returns detection signals for application-enforced blocking, routing, or approval decisions.
- Coverage: Prompt injection, secrets, PII, sensitive documents, and agentic tool-risk classification; native rules and optional local model-backed scanning.
- Evidence quality and maturity level: Early-stage implementation with public source, installation examples, and a documented threat model. GPL-3.0-only with a commercial licensing option. This entry does not establish independently validated detection effectiveness.
- Last checked: 2026-09-26.
- Limitations or caveats: False positives and missed attacks are possible. It does not track information flow across an agent trajectory, sandbox tool execution, or enforce application policy. Model-backed scanning requires cached assets; callers must handle degraded results and readiness failures.

### AI-Infra-Guard

- Resource type: Open-source AI red teaming and scanning platform.
- Producer or publisher: Tencent Zhuque Lab.
- Source link: <https://github.com/Tencent/AI-Infra-Guard>.
- Relevance to agentic execution security: Scans MCP servers and agent skills for insecure coding patterns and supply-chain risk before they are given execution authority, and separately probes AI infrastructure components (inference servers, orchestration frameworks) for known CVEs and runs jailbreak evaluations against target models.
- Coverage: MCP server and agent-skill static scanning across a fixed set of risk categories (source or remote-URL input), AI infrastructure CVE scanning across 140+ components, multi-turn jailbreak evaluation, and an "Agent Scan" mode for auditing agent workflows on platforms such as Dify and Coze.
- Evidence quality and maturity level: Actively maintained open-source project (Apache-2.0), Docker/CLI/Web UI distribution, adopted as part of the OpenClaw project's official Skill-scanning stack for the ClawHub marketplace as of September 2026. Reported detection scores (e.g. an F1 figure on the maintainer's own SkillTrustBench dataset) are vendor-published and have not been independently reproduced.
- Last checked: 2026-09-23.
- Limitations or caveats: Static and infra-level scanning does not evaluate runtime tool-call authority, memory, or credential flows once an agent is executing; pair with runtime controls for full coverage. Benchmark numbers come from a dataset curated by the same team that built the scanner, so treat them as a vendor-reported signal rather than independent evidence.

### Agent Reliability Analyzer

- Resource type: Open-source static analyser for agent and MCP server source code.
- Producer or publisher: Trustabl.
- Source link: <https://github.com/trustabl/agent-reliability-analyzer>.
- Relevance to agentic execution security: Reads the authority an agent is granted before anything runs. It resolves which tools an agent may call, whether a subagent or skill holds shell access its description does not justify, whether input guardrails are wired, and whether tool parameters are typed, so over-broad grants and missing boundaries are visible in review rather than in a trace.
- Coverage: Tool definitions, agent declarations, Claude Code subagents, skills, plugin manifests and MCP server registrations across nine agent SDKs and seven languages; rules for tool grants wider than the declared role, agents with shell tools and no input guardrails, untyped tool parameters, missing timeouts and retries, unbounded agent loops, and user-controlled URLs reaching a fetch. Each surface is scored separately. Human, JSON or SARIF 2.1.0 output with CI exit codes, and a local stdio MCP server.
- Evidence quality and maturity level: Actively maintained open-source project (Apache-2.0, Go), public since May 2026. The repository keeps a coverage matrix that records, per rule batch, what is judged and what is not, including rules where precision has not been measured on public repositories.
- Last checked: 2026-12-21.
- Limitations or caveats: Static analysis only. It reads declarations and call shapes, so it cannot observe authority acquired at runtime or behaviour that depends on model output, and a clean scan is not evidence that a running agent is safe. Coverage is uneven across SDKs; Strands Agents is discovered but has no rule pack. Scanning calls no model, but applying the suggested fixes is a separate step that does.

### Trustabl Probe

- Resource type: Open-source sandbox probe and egress policy generator.
- Producer or publisher: Trustabl.
- Source link: <https://github.com/trustabl/agent-network-access-probe>.
- Relevance to agentic execution security: Egress is where a compromised or misdirected tool exfiltrates. The tool derives an allow list from destinations observed in a sandboxed run rather than asking an author to write one, which is the usual reason an agent allow list is wider than the tool needs.
- Coverage: Sandboxed execution of an agent tool with recording of the destinations reached and denied; generation of a least-privilege OpenShell `network_policies` draft; a static pass for hardcoded credentials and missing timeouts in Python, Go, JavaScript/TypeScript, Ruby and Shell; optional Sigstore keyless attestation of a session. Cloud metadata endpoints and link-local addresses are excluded from the draft unconditionally, and a tool whose code contains a side-effecting call shape is not executed unless explicitly allowed.
- Evidence quality and maturity level: Open-source (Apache-2.0, Go), public since September 2026, actively developed. No independent evaluation of the generated policies is published.
- Last checked: 2026-12-21.
- Limitations or caveats: The draft reflects the paths actually exercised in one run, so a destination reached only on an unexercised path will not appear in it. The draft is unsigned and needs review before use. The tool generates a policy; it does not enforce one, and observation is not authorisation. Sandbox execution requires a runner.





