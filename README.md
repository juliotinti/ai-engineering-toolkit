# AI Engineering Workflow v2.0

Reusable Claude Code and Codex configuration for collaborative software engineering. No application-specific code, shell scripts, hooks, MCP servers, or dependencies are included. Use only in authorized projects and follow your organization's security and AI-use policies.

## 1. Install

Extract **all files**, including the three hidden folders, into the root of an authorized repository (same level as `pom.xml`, `package.json`, or equivalent). Do not copy only `.claude` and `.codex`: Codex skills live in `.agents/skills/`; both root instruction files matter. If the repository already has instructions/settings, merge them manually; do not overwrite existing policy. Restart the CLI from the project root. Trust only repositories you are authorized to use. Check your user/global, local, and organization settings, installed MCP servers, plugins and hooks: this package cannot disable all externally configured capabilities. Validate in a disposable workspace before using it on important code.

## 2. Claude Code — recommended interactive flow

Start `claude` in the project root. Check `/permissions` and stay in Manual/default mode, never acceptEdits, auto or bypass mode. Choose one-time approval only, never Always Allow. The project asks for Edit/Write, denies Bash/PowerShell, web and MCP tools, and denies agent spawning and edits to toolkit paths. After scope/scenarios are approved and implementation is requested, the model calls native Edit/Write directly, one file at a time. The built-in permission prompt is the only per-edit confirmation; choose Yes for that operation, not accept edits for the session. There is no separate chat approval. If the tool cannot reliably request approval, use manual patches. A skill is instructions, not an independent permission boundary. Planner/review are read-only by instruction in the main session; to enforce a restricted Planner tool list, start a separate `claude --agent planner` session (copy the handoff when switching). Custom agents can also be launched as the main thread via `claude --agent tester` or `claude --agent coder`; they have fixed model aliases and tool lists. The default project rules block delegated Agent calls on purpose.

Use one conversation to avoid context handoffs. Technical references are loaded by the active role only when needed; invoking a technical skill does not replace the role:

| Stage | Model | Skill |
| --- | --- | --- |
| Discuss requirements and approve plan | `/model sonnet` | `/planner` |
| Discuss scenarios and propose RED tests | `/model haiku` | `/tester` |
| Implement GREEN and refactor | `/model sonnet` | `/coder` |
| Focused review | Sonnet | `/review` |

Select a model using `/model` if the alias form is not accepted. Model selection is manual in the main session; skills deliberately do not fork or select a model. If Haiku struggles with concurrency, payment invariants, or ambiguity, switch to Sonnet. Opus only for justified complex reasoning. Check actual availability and usage on your account.

## 3. Codex — safe default

Start `codex --sandbox read-only --ask-for-approval never` in the project root. Approve repository trust only if appropriate, then check `/status` and the active settings. The bundled project config uses these same read-only defaults: Codex proposes one-file patches; **you apply them manually**. This is the most predictable option when every source mutation must be controlled by you. Do not switch to workspace-write, full access, auto review or broad permission grants. The sandbox limits writes; it does not enforce the semantic separation of roles or guarantee the absence of third-party tools.

| Stage | Model via `/model` | Skill |
| --- | --- | --- |
| Planner | GPT-6.2 Sol, medium | `$planner` |
| Tester | GPT-6 Luna, supported effort (start high per docs) | `$tester` |
| Coder | GPT-6.2 Sol, medium | `$coder` |
| Review | Sol, medium | `$review` |

Use `/skills` if the skill is not discovered via the `$` picker. If a configured model is not available, choose the closest supported balanced or economical model via `/model` and adjust the optional agent TOML if needed. No model switching is automatic when invoking a skill. Custom agent definitions are included for optional explicit delegation in other sessions; they inherit the parent sandbox and are instructed to produce proposals only. The interactive workflow does not require spawning them. Avoid autonomous multi-agent modes.

### Optional supervised edits in Codex

If you explicitly prefer Codex to apply approved patches itself, start a **new** session with `codex --sandbox read-only --ask-for-approval on-request` (CLI flags override the project defaults). Approve only a native single-file patch that exactly matches the previously reviewed content, if the client actually presents such an approval. Never grant session-wide access, approve shell/script editing, or allow a broad sandbox escalation. If the client does not offer a granular native patch approval, deny and apply the diff yourself. `on-request` is not a guarantee of per-file approval. Return to the strict default whenever in doubt. With either mode the agent must follow the same conversational approval rules.

## 4. Collaborative TDD loop

1. Planner discusses ambiguities, contracts and the simplest design with you. You approve a compact plan, not any edits.
2. Tester proposes roughly four initial scenario IDs, Given/When/Then and expected results. Discuss, add/remove cases, then explicitly approve the final list. Tester implements test code one file at a time. In Claude, review the native prompt only; in Codex, retain the manual patch workflow. Discuss minimal compile-only stubs when they change scope; do not implement business behavior.
3. Run the targeted test command yourself in a second terminal; paste the relevant result. Verify behavioral RED (compile failure alone is not RED). If it already passes, investigate rather than manufacture a failure.
4. Coder implements the approved scope one file at a time. Run focused tests after coherent increments. Never change tests merely to achieve GREEN. Return to Tester/Planner if an expectation is wrong. After GREEN, review justified refactoring and rerun regression tests.
5. Run the app and individual HTTP demo commands yourself; paste real responses. Record remaining risks, measured usage when available, and the next approved action. Stop before any unapproved work.

Useful scope approvals: `I approve the plan.` / `I approve T01–T04; write the tests.` / `Implement the approved plan.` In Claude, use the native Yes/No prompt for individual edits. In Codex, review and apply each patch manually by default.

## 5. Preflight in a disposable repository

- Check CLI versions; install a current supported release if needed. Open from the repo root and confirm the three role skills, review skill and eight technical skills appear. Verify chosen models in `/model`.
- Check that an attempt to write a harmless scratch file without your approval is refused by the role. In Claude, request an in-scope edit and deny the native tool prompt without a separate chat approval; confirm the file was not created. Repeat with a one-time tool approval and confirm only the intended file changed. For Planner use `claude --agent planner` if you require tool-level read-only behavior. In Codex default mode, check that writes are blocked; apply an example patch yourself. Do not test destructive commands.
- Confirm shell-based writes and unapproved edits are not accepted. Inspect effective permission settings, including inherited rules; remove conflicting global allow rules and disable unrelated hooks/plugins/MCPs before proceeding. Use `git diff` and `git status` yourself to verify each increment.
- Confirm test command, Java/Maven or chosen stack, and HTTP client work before starting a task. Run tests and API in a separate terminal. The toolkit was syntax-checked, not executed in authenticated CLIs; permission behavior and model availability require this local preflight.

## 6. Context and cost

Use one conversation per coherent task. Don't start new agents for each step. Keep handoffs compact and use targeted reads. The cheap model is for narrow tasks, not guaranteed lower token count. Higher reasoning may save rework when a task is difficult. Use available CLI usage/status reports and note actual measured consumption; do not invent token savings. If changing CLIs, paste the approved handoff and actual test evidence, not the full transcript.

See [EVALUATION.md](EVALUATION.md) for a behavioral validation checklist and a repeatable comparison with other workflows.

## References
- https://code.claude.com/docs/en/skills
- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/permissions
- https://learn.chatgpt.com/docs/build-skills
- https://learn.chatgpt.com/docs/agent-configuration/subagents
- https://learn.chatgpt.com/docs/agent-approvals-security
- https://learn.chatgpt.com/docs/models

## 7. Professional engineering workflow

Three agents own the lifecycle; eight specialist skills provide technical guidance for all of them. A skill is not a new agent or permission grant. The default role workflow is Planner → Tester → Coder → optional read-only Review. Analysis-only tasks may stop after Planner or Review. For infrastructure, docs or config work, agree on appropriate verification rather than artificial TDD. Significant changes can use ADRs, migration/rollback and operational checklists; small changes do not need a documentation package.

| Skill | Scope |
| --- | --- |
| `backend-java` | Java, Spring Boot, JVM, Maven/Gradle, REST/gRPC, domain design and service implementation. |
| `distributed-systems` | Microservices, Kafka, event-driven architecture, Camunda/BPMN, reliability, integration and consistency. |
| `data-engineering` | PostgreSQL, Cassandra, Elasticsearch, Redis, schema design, migrations, CDC and indexing. |
| `platform-delivery` | Docker, Kubernetes, Helm charts, Istio, CI/CD, Jenkins and deployment configuration. |
| `frontend-angular` | Angular, TypeScript, RxJS, UI architecture, accessibility and frontend testing. |
| `debugging-performance` | Root-cause debugging, JVM profiling, memory leaks, concurrency, latency, throughput and observability. |
| `security` | Secure design/review, authentication, authorization, OAuth2/Keycloak, TLS, secrets and input validation. |
| `engineering-docs` | Architecture records, technical documentation, ADRs, Git diff review, commit messages and handoffs. |

### Example: Helm change

1. `/planner` (Claude) or `$planner` (Codex): “Discuss adding readiness/startup probes and a configurable resource policy to the existing chart. Consult platform-delivery. Preserve compatibility with existing values.”
2. `/tester` or `$tester`: “Propose validation scenarios for default and overridden values, rendering and deployment compatibility. Discuss them with me before proposing changes.”
3. `/coder` or `$coder`: “Implement the approved chart changes one file at a time. Use the platform-specific per-edit approval workflow. Give me local lint/render commands and wait for evidence. Do not deploy.”
4. `/review` or `$review`: “Review the diff for chart correctness, runtime risk, and compatibility.”

Technical roles may read the skill directly from the platform skill folder (no spawning). The optional custom agents load their matching role skill on demand. Role selection and model switches remain manual in the main session. No new operational tool permissions are added.

### Professional quality bar

Use repository conventions and appropriate language idioms, test behavior, preserve compatibility, investigate root causes, consider security and performance, and make operational impact explicit. Add complexity only when requirements justify it. Use the platform’s actual permission controls and verify the effective policy; prompts alone are not a sandbox. Always follow employer AI/data policies, and do not expose proprietary data, secrets or production logs to an unauthorized provider.

See [SKILL-MAP.md](SKILL-MAP.md) for responsibilities and [EVALUATION.md](EVALUATION.md) for local evaluation.
