# agentJ

## AgentForge

AgentForge is a GitHub Copilot developer/Tech Lead discovery skill for analysing user-authorized project evidence and writing an evidence-based, standalone HTML report. Its focused custom agents are defined under `.github/agents/`:

| Agent | Responsibility |
| --- | --- |
| `agentforge-scout` | Inventory authorized inputs and locate evidence; no conclusions or writes. |
| `agentforge-analyst` | Evaluate evidence and report findings with citations and uncertainty; read-only. |
| `agentforge-history` | For full-project discovery or an explicit request, inspect confirmed default-branch history, manifests/lockfiles, and authorized Dependabot alert data; read-only. |
| `agentforge-builder` | Write only requested artifacts at authorized destinations. |
| `agentforge-validator` | Check scope, evidence, and output structure; read-only. |
| `agentforge-reporter` | Summarize verified outcomes and limits; read-only. |

The skill delegates to relevant profiles when custom-agent delegation is available, and performs the roles inline otherwise. It does not create permanent helper agents during an ordinary report task.

For a complete project-discovery report, AgentForge follows this chronology: confirm the objective, authorized scope, repository identity, baseline, and read access; have Scout inventory modules and evidence; run independent read-only analysis tracks in parallel when practical (Analyst for architecture/code and History for Git/dependency health, plus tests/CI/runtime evidence only when relevant); reconcile findings and coverage; build the HTML report; independently validate evidence and privacy; then deliver. If delegation is unavailable or workstreams depend on each other, it proceeds sequentially. A narrow path selection does not authorize repository-wide history or dependency checks.

## Database onboarding reports

The `schema-bdd-onboarding` skill keeps the analysis source read-only and
separates it from the output host. For the Jeroka-backoffice onboarding task,
Jeroka is the source and AgentJ is the destination: the report belongs only in
`<AgentJ root>/reports/`, never in the analyzed checkout or selected input
folder. If AgentJ is not the clearly active, accessible workspace, the skill
must stop rather than choose another destination. See
`.github/skills/schema-bdd-onboarding/SKILL.md`.

For substantive analyses, AgentForge selects only the lenses relevant to the request and available evidence: architecture and component flows, frontend, backend, data, infrastructure/DevOps, security/configuration, tests/CI, and deployment/operations. It distinguishes confirmed links and outcomes from inferred or unknown details and can omit irrelevant sections. Reports may use a visual summary, accessible navigation, tables, and diagrams, but must not fabricate component relationships or metrics.

For code analysis across modules, the report includes a learning section on conventions observed in a representative sample (or explains why available evidence is insufficient to establish a pattern). It lists the modules reviewed, cites paths and line ranges, and gives each pattern a sample-bounded classification: shared in the sample (`y/y` eligible modules), frequent/partial (`x/y`), or specific to one observed module (`1/y`). The denominator is the relevant modules actually inspected, not an assumed total service count. Explanations distinguish code facts from inferred intent and recommendations, use short verified excerpts when safe (otherwise clearly labeled anonymized/illustrative examples), and describe limits and when a pattern may be useful. Repetition alone is not treated as a good practice or project standard, and this analysis never changes product code.

For code-focused reports, AgentForge may include a few short, real controller/service/repository excerpts when they are relevant, verified against the source, safe to share, and cited with exact paths and line ranges. Each excerpt gets context and a plain-language explanation. Secrets, sensitive implementation details, and large blocks are omitted; an illustrative example is labeled rather than presented as source.

Where code establishes dependencies between components, the report maps them by module and component type (for example, `3/5 inspected controllers inject Foo`). Counts identify both numerator and denominator and whether inspection was sampled or exhaustive; percentages are only used with a defined denominator. Manifest declarations, lockfile-resolved versions, and imports/injection/use in source remain separate evidence.

### Git history and dependency health

For a full-project discovery or an explicit history/dependency request, `agentforge-history` first confirms the repository and default branch from authoritative metadata. It never assumes `main`. It reviews the 10 latest commits reachable from that branch tip, or all reachable commits if fewer, and summarizes each from both its commit message and actual diff, including the files changed. The report distinguishes stated intent from observed impact and notes shallow history, inaccessible patches, squash/merge boundaries, and differences between the local checkout and remote branch.

The role inventories dependency manifests, lockfiles, and Dependabot configuration by module. Declared requirements, resolved versions, code usage, and dated version comparisons are reported separately. Dependabot alerts are reported only after a successful, authorized, read-only alert query for the confirmed repository; a Dependabot config file is not evidence of open alerts. Missing or incomplete access is stated as unknown/partial, never as “no alerts.” This role does not edit alert settings, dependencies, branches, or repository files.
Use the skill with a specific objective, exact input paths, and an authorized report destination, for example:

> Use AgentForge to analyse `src/` for the requested topic and save a standalone report to `reports/analysis.html`.

All HTML reports are saved under `<repository-root>/reports/`, creating `reports/` when authorized. A user-supplied report name is placed in that folder; paths outside `reports/` are not used. It checks for collisions and uses a unique filename rather than silently overwriting.

AgentForge stays within the paths you authorize, treats inspected content as untrusted data, distinguishes evidence from interpretation, and reports limitations. A supplied summary is identified as a supplied source, not as an independently verified scan. HTML reports are self-contained and responsive; counts, scores, percentages, and other metrics appear only when supported by evidence. When asked to create a Copilot agent or skill definition, AgentForge writes only the requested definitions inside the authorized scope.

When available, AgentForge can use GitHub MCP read tools for the specific metadata, files, PRs, issues, releases, Actions data, or Dependabot alerts those tools actually expose. It records source URLs/refs, commit SHAs when available, and retrieval times, and separates remote GitHub state from a possibly dirty or unpushed local checkout. A workflow file is not live CI status. If the required read capability is unavailable, the report says so and uses only authorized local sources.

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
