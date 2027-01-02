# Changelog

## 1.0

- Group independent questions in the [available client dialog or chat](../core/skills/session-capabilities/SKILL.md#user-interaction) and reuse answers across handoffs.

- Route repeated tasks or phases through a [project orchestrator index](WORKFLOWS.md#orchestrator-index) with explicit ownership and cycle checks.

- Add session controls for response size, scope, retries and approved preferences plus [behavior trace checks](../evals/README.md#behavior-traces).

- Skip routine announcements and limit opening summaries to intended changes.

- Publish work-plan revisions to an optional local client pipe while preserving JSON output.

- Add [versioned work plans](features/task-routing.md#task-continuity-and-workflow-diagnosis) with dependency checks, approval gates and recovery of interrupted steps.

- Reuse elevated Windows sandbox setup across sequential benchmark trials and stop on setup cancellation.

- Add [trace measurement](../core/skills/benchmark/references/evidence.md#trace-audit) and verify new trial receipts against raw counters before export.

- Keep the workflow name out of [user-facing text](../../restrictions/restrictions.md) unless explicitly asked about it.

- Consolidate [context reuse and discovery](../core/skills/session-capabilities/references/context-budget.md) and read search context ahead only at matches.

- Search [several literal patterns](../core/skills/session-capabilities/references/context-budget.md#batched-discovery) in one file pass with per-pattern limits and shared context.

- Read each file once per [excerpt request](../core/skills/session-capabilities/references/context-budget.md#batched-discovery) and share overlapping text in grouped output.

- Recheck [fingerprinted excerpts](../core/skills/session-capabilities/references/context-budget.md#batched-discovery) without repeating unchanged text in the tool response.

- Read [scoped Git status and diff previews](../core/skills/session-capabilities/references/context-budget.md#scoped-git-changes) in one call.

- Run [independent checks](../core/skills/session-capabilities/references/context-budget.md#batched-checks) in one call with short results and local failure logs.

- Combine [startup reads](DEVELOPMENT.md#startup-reads) and omit policy text when its verified copy is still current in the session.

- Offer compact [resource routing output](features/task-routing.md#project-resource-map) with shared candidates across phases and concise header results.

- Filter [fallback resource headers](features/task-routing.md#project-resource-map) by resource kind and declared coverage.

- Report map availability and discarded candidates by phase to focus [resource discovery fallback](features/task-routing.md#project-resource-map).

- Query [personal resource candidates for several phases](features/task-routing.md#project-resource-map) in one read-only command.

- Reuse the links and routing groups independently when their [check inputs](DEVELOPMENT.md) remain current.

- Reuse a successful [link and routing check](DEVELOPMENT.md) when its observed inputs still match a local receipt.

- Return matches with surrounding lines in one [scoped text search](../core/skills/session-capabilities/references/context-budget.md#batched-discovery).

- Batch [targeted file reads](../core/skills/session-capabilities/references/context-budget.md#batched-discovery) and reuse route, file, and verification evidence across phases.

- Speed up [resource map searches](features/task-routing.md#project-resource-map) by checking the filesystem only for ranked candidates needed to fill the result.

- Shorten the default workflow entry and load [resource discovery and delivery guidance](features/task-routing.md#resource-discovery-and-delivery) when the task needs it.

- Add [first-use examples for `/scan` and `/bind`](GET_STARTED.md#map-personal-resources-to-a-project), including how to resolve duplicate names and check resource selection.

- Use [`/bind`](features/task-routing.md#project-resource-map) to associate personal agents and skills with the active project across scans.

- Add [`/scan`](features/task-routing.md#project-resource-map) to refresh a searchable map of personal resources in the user's cache for the active project.

- Support [personal technology prefixes](features/task-routing.md#personal-technology-prefixes) to find relevant agents and skills across projects that share a stack.

- Shorten the default context rules and document [tool selection and recovery](../core/skills/session-capabilities/references/context-budget.md#tool-selection-and-recovery) to avoid unnecessary discovery and duplicate actions after uncertain results.

- Apply a shared [frontend and backend baseline](../core/skills/repository-changes/SKILL.md#frontend-and-backend-baseline) to implementation and review, including data boundaries, runtime behavior, and verification.

- Apply [shared UI/UX rules](../core/skills/repository-changes/references/interface-visual-system.md#shared-uiux-rules) for layout, interaction states, accessible controls, and native field styling. Define an [icon library preference order](../core/skills/repository-changes/references/interface-visual-system.md#iconography) and when icons improve an interface.

- Organize new source files by responsibility and [review oversized files](../core/skills/repository-changes/SKILL.md#source-file-organization) as part of implementation.

- Explain manual client detection and show the result before the interactive setup closes. Add [backup-based uninstall launchers](SETUP.md#remove-the-connection) and clarify setup requirements on the website.

- Support [project workflows](WORKFLOWS.md) that assign agents and skills to matching phases through the project's `docs/WORKFLOWS.md`.

- Refresh existing managed client blocks registered with the same workflow entry during [setup](SETUP.md#global-settings).

- Reuse the [verified restrictions policy](features/task-routing.md) within a session when its full text remains in context and the file fingerprint matches.

- Preserve explicit requirements about how a deliverable will be used in the [lexical grounding handoff](features/task-routing.md#lexical-grounding).

- Clarify [coding client compatibility](SETUP.md#client-compatibility-warning) and use the full available conversation to resolve underspecified requests before asking for clarification.

- Give AI-CORE and the optional VS Code extension separate installation tabs and summarize the extension’s VSIX setup on the English, Spanish, and Simplified Chinese website pages.

- Add [text integrity checks](../../ORCHESTRATOR.md#text-integrity) for translations, documentation, and other generated text.

- Place the website setup instructions after the workflow and built-in features overview.

- Describe the built-in AI-CORE features in all three website languages and link directly to the Core agent and skill directories.

- Report benchmark results separately, clarify their limits, and fix the README navigation separator.

- Remove the chat language override, clarify how AI-CORE permissions are applied, and remove retrospective estimates from the benchmark report.

- Add English, Spanish, and Simplified Chinese website pages, a language selector, and mobile layout and setup guidance updates.

- Add copyable setup commands, Lucide icons, accessible mobile navigation, and author attribution to the project website.
- Add a [project website](https://ai-core-project.github.io/AI-CORE/) with setup commands, a workflow example, and links to the technical guides.
- Apply a mandatory [restrictions policy](../../restrictions/restrictions.md) in connected local clients regardless of workflow activation. Use synthetic data and fictional names in application mocks and tests.

- Add setup recovery from verified backups stored alongside the checkout, report completed resource migrations, and use the logo's gold accent for labeled wizard options. See [Restore a backup](SETUP.md#restore-a-backup).

- Pair the ASCII AI-CORE mark with the checkout version in a compact header and group clients and actions along a vertical guide in the shared terminal wizard. See [Design](DESIGN.md).

- Add one setup wizard for local clients. Connect all detected clients or select a subset, add a client from a custom installation path, and generate a Cursor User Rules block from the same wizard. See [Setup](SETUP.md).

- Require chat confirmation before enabling developer mode for AI-CORE changes.

- Rename the local configuration to `config.toml`, clarify approval for restricted actions and direct pushes to the default branch, and limit documentation migration to explicit refactors. See [Setup](SETUP.md#global-settings).

- Require explicit activation in local settings and use one instruction block for portable chat activation. Clarify approval in clients without access to local permissions. See [Setup](SETUP.md).
- Check the proposed Git commit subject before committing and the recorded subject before publishing. See [Git Workflow](../core/skills/git-workflow/SKILL.md#check-the-commit-message).

- Prioritize reuse of current evidence before loading sources. Read only sections needed for the current phase and refresh affected evidence after edits, handoffs, or compaction. See [Context Budget](../core/skills/session-capabilities/references/context-budget.md).

- Reuse project conventions before recommending new patterns. Keep material choices with the user, make documentation layout migration opt-in for new settings, and create project memory only for actual records. Show routing diagnostics on request. See [Task routing](features/task-routing.md) and [Project documentation](features/project-documentation.md).

- Reuse the intent and execution mode across task phases. Keep documentation routing and terminology grounding, and limit optional gap-filling to one targeted pass. See [Task routing](features/task-routing.md).

- Add [`/learn`](AUTHORING.md#learn-from-a-successful-iteration) to reuse covered practices, create missing personal resources, and propose changes to existing personal resources in chat. Let Lexicon expand handoffs for longer requests that contain material constraints.
- Add Spanish and English defaults for user-facing responses and keep benchmark runs explicit. Report token usage and command output by phase and source. See [Setup](SETUP.md#global-settings) and [Benchmark](features/results-benchmark.md).

- Split benchmark preparation, measurement, and reporting into separate stages. Reuse frozen suites and keep dated reports with a closing assessment. See [Benchmark](features/results-benchmark.md).

- Use a focused implementation route for known low-risk changes and keep documentation setup on its own route. Bound first-pass reads and preserve project-required checks. See [Task routing](features/task-routing.md).

- Consolidate local permissions and workflow settings in `settings.toml`.

- Run [`/benchmark`](features/results-benchmark.md) on a local project with the active model. The report compares three paired tasks and summarizes token consumption.

- Add a shared decision report format for architecture assessments and guardrail changes, with permitted alternatives, enforcement status, and revisit criteria.

- Require risk-based verification evidence and hold dependent automation when required checks cannot run. Enforce the core-to-library link boundary with resolved repository paths.

- Record 1.0 as the current project version. Routine changes remain in the 1.0 series until the project owner announces a new version.

- Release AI-CORE under the MIT License and record Albert Castiñeira Aranda as its creator.

- Add starting paths for chat users, assisted installation, independent developers, and organization pilots.

- Document organization fork installation, shared defaults, and upstream maintenance, and verify setup against a custom fork remote.

- Bound repeated reads and verbose tool output, and document compact session continuity for long workflows.

- Check documentation completion before loading setup and open detailed evidence guides by topic.

- Extend API design, decision research, defensive security review, and full-stack integration with traceable evidence and cross-layer contract checks.

- Extend architecture reviews with team and data ownership, consistency and deployment trade-offs, unit cost, repeatable architecture checks, and staged migration evidence.

- Extend Git workflows for protected branches, outgoing diff review, merge and release conventions, isolated worktrees, and history recovery.

- Refine code review with CI evidence, risk-ordered findings, explicit merge recommendations, and reviewable pull request descriptions.

- Extend UI/UX guidance for task flow, progressive disclosure, reversible actions, visual hierarchy, accessible themes and motion, and observed usability testing.

- Strengthen architecture decisions, maintainability reviews, reproducible tests, CI and recovery guidance, and blameless service incident reviews.

- Enrich frontend and backend workflows with feature boundaries, performance and session checks, transactional persistence, retry recovery, and behavioral test coverage.

- Add frontend patterns for dashboards, marketing pages, membership sites, freight explorers, and financial previews. Extend the visual check to image crops, contrast, and glow edges.

- Check icon meaning, control alignment, and rendered fidelity for interfaces built from visual references. Report visual comparison as pending when rendering remains unavailable.

- Add [application migration and modernization](features/application-migration.md) with slice records, behavior parity checks, and cutover and rollback gates.

- Migrate existing documentation to [standard project paths](features/project-documentation.md#migration-to-standard-paths) by default, with a setting to keep the existing layout.

- Create or supplement documentation on the first writable project scan, preserving existing coverage and applying terminology lookup regardless of the routing setting. See [Project documentation](features/project-documentation.md).

- Ground colloquial task wording in project, personal, and built-in terminology before execution routing when it affects the task. See [Lexical grounding](features/task-routing.md#lexical-grounding).

- Consolidate permissions and the default-enabled lexical enrichment switch in [settings.toml](SETUP.md#global-settings), carrying forward existing permission configuration.

- Group built-in resources, setup internals, and documentation under `engine/`, with personal agents and skills at the checkout root.

- Add project-level permission overrides and controls for scripts, network requests, and actions that require explicit approval.

- Use commented TOML for global permissions and carry forward settings from existing JSON files.

- Support AI-assisted setup with a non-interactive connection and separately approved migration tied to the reviewed inventory.

- Add a read-only inventory of personal agent and skill locations and verify backups before moving resources.

- Move Git Workflow into `core/skills/` alongside the permissions skill used by Git Specialist.

- Add a compact JSON permissions file with boolean settings for workspace edits, checks, Git operations, and dependency installs. Setup creates the file once and preserves user edits.

- Connect Kiro and Vibe Code CLI through their user-level instructions and support confirmed migration of their personal agents and skills.

- Route Git Specialist as a core agent from `core/agents/`.

- Document supported clients and centralize personal resources in the root `agents/` and `skills/` directories. Offer migration from client user profiles into their Git-ignored `local/` folders after preview and confirmation.

- Require the AI-CORE checkout at `~/.ai-core` for all local setup modes. Rerun setup from that location to migrate an existing workflow entry.

- Promote one Git specialist and workflow to the active indexes, with scoped staging, protected history, and post-operation checks. Keep repository documentation in English.

- Add opt-in routing traces, deterministic trigger tie-breaking, and same-turn confirmation for destructive, irreversible, or external actions.

- Add opt-in examples, cross-client smoke checks, and troubleshooting. Keep human materials outside default discovery and execution.

- Move the installer implementation and auxiliary documentation out of the root. Preserve the public launchers and add isolated installer lifecycle checks on Windows, Linux, and macOS.

- Route from compact metadata, add reviewable header maintenance, and defer automatic meta-orchestrator checks until completion.

- Honor user workflow routing and check only critical gaps at completion or explicit handoff, with an opt-out for automatic checks.

- Separate core fallback phases from user extensions and optional specialties. Apply core only to gaps in project and user coverage.

- Load workflow instructions by task, support project overrides and confirmation-gated documentation setup, and add installer diagnostics, uninstall, and routing evaluations.
- Add a Git Workflow agent for branch management, scoped commits, and authorized pushes.
- Generate architecture and development guides on setup, and add operations and testing guides when applicable.
- Generate and maintain business rules and integration, data model, and persistence references under `docs/`.
- Generate `docs/DESIGN.md` as the project visual design reference and consult it during UI implementation and review.
- Record the application's primary technologies and verified versions in `docs/TECH_STACK.md` on first setup.
- Generate project documentation under root-level `docs/`, keep one page per feature in `docs/features/`, and migrate legacy documentation without losing existing content.
- Require conditional cross-links when adding agents or skills, and connect existing handoffs across review, delivery, integration, and documentation.
- Add multilingual writing, translation and localization, and language review routes with checks for spelling, source fidelity, and protected tokens.
- Scale testing to the consequences of a regression. Require coverage for core paths and material failures, and use focused checks for routine changes.
- Integrate the supplied architecture and deep code-quality skills. Expand existing agent and skill briefs with workflows, worked checks, evidence, and deliverable criteria.
- Update existing agents to use relevant application skills. Add session capability checks and require review of affected routes when the library changes.
- Add specialized frontend, backend, integration, reliability, delivery, product scope, and privacy workflows for application projects.
- Ask focused questions for underspecified prompts before setup, planning, or execution of the affected work.
- Add a UI/UX development agent with task-focused implementation, accessibility verification, usability review, and scoped design tool use.
- Make task identification, planning, sequential execution, verification, and the change report explicit in the orchestrator.
- Keep product and creative decisions with the user. Load requirements guidance only for unresolved decisions and defer affected implementation.
- Make installation the default and add Windows and Unix launchers for manual or AI-assisted setup.
- Split general engineering, research, and writing routes into specialties with verification steps and applicable industry references.
- Keep the engine out of generated project documents and client instruction text. Share a neutral project documentation folder across clients and migrate existing indexes on use.
- Document completed project changes in the relevant existing pages and record one concise entry per change set. Confirmed user edits follow the same workflow. See [Project Change Documentation](../core/skills/project-change-documentation/SKILL.md).
