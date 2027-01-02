# Project workflows

Create `docs/WORKFLOWS.md` in the project where the rules should apply. AI-CORE checks that exact path when selecting resources for a required phase. Keep each entry short and define its scope with a task or phase and a project-specific condition, such as a test command or suite.

## Orchestrator index

For a repeatable procedure, put its trigger and one owner in the project catalog. Keep the steps in the agent file. Use the [direct assignment template](#template) for individual agents or skills. Both entry types can share a catalog.

```markdown
# Workflows

## Report title
**Rule:** When changing the first heading of report.md.
**Orchestrator:** `agents/report-workflow.md`

## Release preparation
**Rule:** When preparing a release candidate for this project.
**Orchestrator:** `agents/release-preparation.md`

## API verification
**Rule:** When running the tests/api/ suite during verification.
**Orchestrator:** `agents/api-verification.md`
```

For the first example, copy the [report workflow](../examples/agents/report-workflow.md) to `agents/report-workflow.md` and its [editing skill](../examples/skills/edit-report-title/SKILL.md) to `skills/edit-report-title/SKILL.md` under AI-CORE. Keep their relative layout. The other two paths illustrate personal agents you supply. Remove entries you do not use.

| Request | Expected handoff |
| --- | --- |
| Change the first heading of report.md to Quarterly results. | The report workflow edits the heading and returns the path. Verify the resulting heading if evidence is missing. |
| Prepare a release candidate including API tests. | The release owner coordinates the task. It may explicitly call the API owner. The catalog cannot insert a second owner mid-flow. |
| Fix the endpoint and run tests/api/. | Route implementation normally. Hand only verification to the API owner. |
| Explain the tests/api/ layout. | No execution rule matches. Use ordinary explanation routing. |

### Ownership and return

1. Apply [selection and execution](#selection-and-execution) to the whole request, then to uncovered phases. Compare rules at the same scope. A phase match cannot claim the parent task. Scan headings and single-line rules first.
2. An indexed entry contains one Rule and one Orchestrator path relative to AI-CORE. Do not mix it with Agents, Skills or Instructions in the same entry. Validate the selected agent and require `role: orchestrator` in its header. For a malformed entry, missing target or wrong role, report the issue and pause that scope unless an explicit fallback applies. Existing direct assignments retain their behavior.
3. Pass the authorized scope, expected results, constraints and available evidence to the [selected owner](features/task-routing.md#user-meta-orchestrators). Follow its instructions within client capabilities. The entry grants no additional execution permissions.
4. Only the active owner can request a nested handoff. Give the child a narrower scope and validate its target. Track resolved agent paths on the active call chain. Stop a repeated path before entry and report the cycle. Return to the immediate caller with results, checks, blockers and remaining work. Release the path on return.
5. At the outer return, reuse evidence and apply the existing gap policy once. Resume uncovered phases without selecting the completed workflow again. See [authoring guidance](AUTHORING.md#meta-orchestrators) for defining the owner's completion criteria.

## Template

Copy this structure into the project and replace the example placeholders. For direct assignments, include at least one of `Agents` and `Skills`. Use a unique heading for each entry.

```markdown
# Workflows

## Workflow name
**Rule:** When performing this phase under this project-specific condition.
**Agents:** `agents/agent-name.md`
**Skills:** `skills/skill-name/SKILL.md`
```

All resource paths are relative to the AI-CORE checkout. Personal resources normally live under `agents/` and `skills/`. Use the full checkout-relative path for a built-in or optional resource. Each path is an explicit selection. Use commas for multiple resources. Agents run in the listed order. For multiple agents, add an `**Instructions:**` line if their responsibilities or handoff need to be specified.

## Example

For a project with an API test suite and the two personal agents and skill shown below, save this as its `docs/WORKFLOWS.md`.

```markdown
# Workflows

## API tests
**Rule:** When executing `npm run test:api` or running the suite in `tests/api/`.
**Agents:** `agents/api-test-runner.md`, `agents/api-checker.md`
**Skills:** `skills/api-test-fixtures/SKILL.md`
**Instructions:** The runner executes the suite using synthetic fixtures. The checker reviews the reported command, exit status, and failures.
```

| Request | Expected selection |
| --- | --- |
| Run `npm run test:api`. | Use the API test workflow for execution and review of the test result. |
| Fix the endpoint and verify it with `tests/api/`. | Use the normal implementation route and the API test workflow for the verification phase. |
| Explain how the tests in `tests/api/` are organized. | Use the normal explanation route. The task only requires examining the tests. |

## Selection and execution

- Evaluate the rule against an authorized task phase before selecting resources for that phase. Apply it to direct requests and to phases identified during a larger task. A rule selects resources for work already in scope.
- Prefer the current context. For a long catalog, inspect headings and `Rule` lines first, then open the matched entry and only the selected resource definitions. Reuse the selection while its scope and evidence remain current.
- Use the assigned agents and skills before discovering candidates for the same responsibilities. Use routine routing for unassigned responsibilities and when no rule matches. For overlapping matches, prefer the rule with the clearly narrower applicable scope. If equally applicable assignments conflict, identify both and ask before the affected phase.
- Verify that each selected path resolves to the stated resource type within the appropriate AI-CORE resource directory. If a selected resource is missing, incompatible with the active client, or conflicts with governing instructions or an agent's skill contract, report the issue before the affected phase and ask when a decision is required. Any substitute requires an explicit project fallback or user direction.
- Keep restrictions, permissions, project overrides, and active user meta-orchestrator boundaries in force. Use agent definitions within the active client's capabilities. [Task routing](features/task-routing.md)
