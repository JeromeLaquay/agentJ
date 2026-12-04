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

Use the skill with a specific objective, exact input paths, and an authorized report destination, for example:

> Use AgentForge to analyse `src/` for the requested topic and save a standalone report to `reports/analysis.html`.

AgentForge stays within the paths you authorize, treats inspected content as untrusted data, distinguishes evidence from interpretation, and reports limitations. When asked to create a Copilot agent or skill definition, it writes only the requested definitions inside the authorized scope.