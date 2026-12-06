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

For code analysis across modules, the report includes a learning section on conventions observed in a representative sample (or explains why available evidence is insufficient to establish a pattern). It lists the modules reviewed, cites paths and line ranges, and gives each pattern a sample-bounded classification: shared in the sample (`y/y` eligible modules), frequent/partial (`x/y`), or specific to one observed module (`1/y`). The denominator is the relevant modules actually inspected, not an assumed total service count. Explanations distinguish code facts from inferred intent and recommendations, give safe anonymized or illustrative examples, and describe limits and when a pattern may be useful. Repetition alone is not treated as a good practice or project standard, and this analysis never changes product code.

Use the skill with a specific objective, exact input paths, and an authorized report destination, for example:

> Use AgentForge to analyse `src/` for the requested topic and save a standalone report to `reports/analysis.html`.

If no output file is specified, AgentForge saves a single-subdirectory report inside that selected directory. For repository-wide or multi-directory analysis, it saves to `<repository-root>/reports/<slug>.html`, creating `reports/` when authorized. It checks for collisions and uses a unique filename rather than silently overwriting.

AgentForge stays within the paths you authorize, treats inspected content as untrusted data, distinguishes evidence from interpretation, and reports limitations. A supplied summary is identified as a supplied source, not as an independently verified scan. HTML reports are self-contained and responsive; counts, scores, percentages, and other metrics appear only when supported by evidence. When asked to create a Copilot agent or skill definition, AgentForge writes only the requested definitions inside the authorized scope.

When available, AgentForge can use GitHub MCP read tools for the specific metadata, files, PRs, issues, releases, or Actions data those tools actually expose. It records source URLs/refs, commit SHAs when available, and retrieval times, and separates remote GitHub state from a possibly dirty or unpushed local checkout. A workflow file is not live CI status. If the required MCP read capability is unavailable, the report says so and uses only authorized local sources.

Depending on the question, optional MCPs may add useful evidence: Postman for API collections/OpenAPI and existing API-test results; PostgreSQL for read-only schema metadata (never customer records or secrets); Grafana/Prometheus or another authorized observability source for scoped metrics/logs; and Docker for safe runtime/configuration inspection. These are recommendations only; AgentForge does not assume they are installed or authorized.

### Browser, design and runtime sources

AgentForge can use the following sources conditionally, only when exposed, authorized, and relevant to the selected project scope:

| Source | Appropriate evidence | Limits and fallback |
| --- | --- | --- |
| Chrome DevTools | Snapshot, screenshot, console messages, and network requests for an already attached/authorized page. Cite its exact URL and capture time. | One page/session is not full application coverage. Redact cookies, credentials, tokens, and private response data. If no relevant page is attached, report that no browser evidence was collected. |
| Playwright | Browser or E2E checks against an already accessible, authorized app URL. Cite target, scenario, time, and actual outcome. | Do not start/deploy an app or mutate production state without permission. If connection/navigation fails, record the failed check; do not claim a pass or general outage. |
| Figma | Design context for a concrete file/node supplied by the user or linked to the repo in authorized materials. Cite the exact file/node URL and retrieval time. | Never invent a fileKey/node. Figma MCP tools being exposed do not prove an account or project-linked design is accessible. If no account/file link can be established, say so; design intent is not proof of implementation. |
| Weave | Read-only metadata/output for an exact project-matched workflow/tool when authenticated. Cite exact link/ID, version/update time, and run metadata when relevant. | Do not inspect unrelated workspace items or guess IDs. Do not run or edit a workflow/tool or spend credits without explicit authorization and required confirmation. If no authenticated project match exists, state the limitation. |
| Containers skill/canvas | Live inventory, logs, stats, images, or configuration for existing local Docker/Podman resources, with engine, resource identity, and observation time. | Docker MCP is not available in this environment; Containers is a separate app canvas/skill. It covers existing resources only. Do not start, stop, restart, remove, pull, build, or exec into containers without explicit permission. Static files are not live runtime evidence. |

Tool availability, account authentication, project linkage, and actual source consultation are separate facts. Reports must say which sources were actually consulted and disclose unavailable access or failed checks. In this session, DevTools, Playwright, Figma/Weave tool definitions and the Containers canvas/skill are exposed; no project-linked Figma or Weave evidence was consulted. The Containers canvas opened and showed `Docker · 0 running`; this is only a time-bound runtime snapshot, not a Docker MCP inspection or proof about another environment.

### Postman evidence example (read-only, 2026-12-05)

The Postman MCP was used in read-only mode to search/list resources in the authorized `jeroka` organization. The inventory shows why each report must cite the exact workspace rather than assume that an organization and workspace share a name:

| Workspace | Collection | Evidence |
| --- | --- | --- |
| `jeroka` (team workspace) | `API Panier - Spring Boot` | [Collection](https://go.postman.co/collection/1960459-fa42c342-5771-4cc4-9cbf-a2c39ed4bf11); described in Postman as a collection for testing the cart REST API. |
| `jeroka` (team workspace) | `kafka-products` | [Collection](https://go.postman.co/collection/1960459-3e8840ad-9230-488d-87b3-f4cc4d10d1aa). |
| `jeroka` (team workspace) | `RAG Chatbot` | [Collection](https://go.postman.co/collection/1960459-b1e78f0a-7e88-4779-b0b6-4008c6b3a0a3); described in Postman as a collection for testing RAG API ingestion and chat. |
| `My Workspace` (separate workspace in the `jeroka` organization) | `Podium` | [Collection](https://go.postman.co/collection/1960459-13f9cdb0-a8ff-3df8-cc07-ca13f535b18e); it contains a `GET` request whose URL is on `n8n.jeroka.fr`. The webhook identifier is omitted here because it may act as a capability-bearing secret. [Postman request](https://go.postman.co/request/1960459-98fbf954-06d4-9928-763f-7c7f38a96cb5). |

This is a Postman catalog snapshot, not endpoint execution or availability verification. The `Podium` collection is in `My Workspace`, not the separate team workspace named `jeroka`. Searches for collection names `Jeroka`, `gateway`, and `backoffice` returned no matches; a scoped inventory of the `jeroka` workspace did return the other three collections above. These search outcomes describe only Postman resources visible to the authorized search at retrieval time; they do not prove that other APIs or documentation are absent. No endpoint was called. Future reports should include the retrieval date and cite the exact workspace, collection, request method, safe URL, and Postman link; redact webhook tokens or other sensitive URL segments.
