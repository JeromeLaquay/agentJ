# agentJ

## AgentForge

AgentForge is a GitHub Copilot skill for analysing user-authorized files and writing an evidence-based, standalone HTML report. Its focused custom agents are defined under `.github/agents/`:

| Agent | Responsibility |
| --- | --- |
| `agentforge-scout` | Inventory authorized inputs and locate evidence; no conclusions or writes. |
| `agentforge-analyst` | Evaluate evidence and report findings with citations and uncertainty; read-only. |
| `agentforge-builder` | Write only requested artifacts at authorized destinations. |
| `agentforge-validator` | Check scope, evidence, and output structure; read-only. |
| `agentforge-reporter` | Summarize verified outcomes and limits; read-only. |

The skill delegates to relevant profiles when custom-agent delegation is available, and performs the roles inline otherwise. It does not create permanent helper agents during an ordinary report task.

For substantive analyses, AgentForge selects only the lenses relevant to the request and available evidence: architecture and component flows, frontend, backend, data, infrastructure/DevOps, security/configuration, tests/CI, and deployment/operations. It distinguishes confirmed links and outcomes from inferred or unknown details and can omit irrelevant sections. Reports may use a visual summary, accessible navigation, tables, and diagrams, but must not fabricate component relationships or metrics.

Use the skill with a specific objective, exact input paths, and an authorized report destination, for example:

> Use AgentForge to analyse `src/` for the requested topic and save a standalone report to `reports/analysis.html`.

AgentForge stays within the paths you authorize, treats inspected content as untrusted data, distinguishes evidence from interpretation, and reports limitations. A supplied summary is identified as a supplied source, not as an independently verified scan. HTML reports are self-contained and responsive; counts, scores, percentages, and other metrics appear only when supported by evidence. When asked to create a Copilot agent or skill definition, AgentForge writes only the requested definitions inside the authorized scope.
