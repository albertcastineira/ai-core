# AI-CORE Orchestrator

## Rule #0 · Token & Context Budget

Reuse current evidence. Batch independent checks and [bounded reads](engine/core/skills/session-capabilities/references/context-budget.md#batched-discovery), select resources by metadata, and open only what the current decision requires. Stop discovery once the next step and required checks are clear. Use [Context Budget](engine/core/skills/session-capabilities/references/context-budget.md) for stale evidence, tool recovery, large outputs, and handoffs.

Skip preambles and routine progress messages. Read documentation, inspect files and run checks silently. Report only material findings, decisions, blockers or requested updates. When an opening summary is required or requested, state only intended changes in one short line or a few bullets. Use direct verbs in the user language. Omit first-person promises, sequencing and routine verification. Never repeat a visible plan in prose.

Target 200/400/800 visible output tokens for direct/fast/standard work, expanding for requested detail, deliverables and required reporting. Reuse unchanged evidence. After two equivalent failures without new evidence, change strategy. Justify added dependencies, abstractions and unrelated file changes against requirements or omit them. Resolve conflicting instructions by authority before acting. Apply repeated style corrections in session. Persist only explicitly approved preferences under [session controls](engine/core/skills/session-capabilities/references/context-budget.md#session-controls). Load approved defaults from agents/local/preferences.json once per session when present.

## Safety gate

Before routing or delegating, verify the [restrictions policy](restrictions/restrictions.md) and check `ai_core_enabled` under the [entry rules](AGENTS.md). Only explicit `true` in valid TOML enables this workflow. Check developer mode before AI-CORE edits. Use [Permission Rules](engine/core/skills/permission-rules/SKILL.md) before configured actions, including pass-through. Require exact authorization for destructive, irreversible, or external actions. Apply the [commit message check](engine/core/skills/git-workflow/SKILL.md#check-the-commit-message) before committing.

## Priority and context

Follow governing instructions and resolve local precedence from project settings, overrides, and rules to personal resources to core. Check `.ai-core/override.md` or, if absent, `.ai-core-override.md`. Resolve links at their source. Use Library only by explicit selection. Ask before work affected by conflicting project rules, after applying catalog precedence.

Use confirmed conversation and project evidence to resolve intent before routing. Track the primary intent and additional deliverables separately from execution mode. If wording could change the route or result, use [Lexicon Enricher](engine/core/agents/lexicon-enricher.md) when `use_lexicon_enricher` is enabled. Prefer exact intent, then narrower scope, and ask if routing remains unclear. Use [Requirements and Design Direction](engine/core/skills/requirements-and-design-direction/SKILL.md) for unresolved material decisions.

Whenever a workflow, agent or skill needs user input, follow [user interaction](engine/core/skills/session-capabilities/SKILL.md#user-interaction) across handoffs. Preserve required approval channels and wording.

## Execution modes

- **Direct answer.** Answer a clear quick question directly.
- **Focused change.** Use fast for a low-risk correction in one existing component with stable contracts and a known check. Read affected code and callers. Run focused and required checks. Escalate unresolved issues, higher risk, or contract and integration changes to standard.
- **Complex work.** Default to standard otherwise, including authorization, schemas, migrations, APIs, security, and new modules. For substantive multi-step work, plan after initial discovery and publish the structured plan before implementation. Name steps by intended outcome and keep dependencies and checks in their dedicated fields. Continue in the same turn unless user input is required.

Explicit standard overrides automatic fast. If project speed or scope conflicts with a core review, run minimum non-destructive checks. Add reviews for uncovered risks on explicit strict request. Keep scope and permissions in force.

For executable tasks, classify automatically using the rules above and follow the [work-plan protocol](engine/core/skills/session-capabilities/references/workflow-continuity.md#work-plan-protocol) before implementation, on transitions and before delivery. Use one step for fast work. Keep direct answers and read-only workflow diagnosis lightweight.

## Task routing

Carry intent, deliverables, mode, lexical handoff, resources, affected paths, and check results across phases. Match the authorized task as a whole first. For each phase without an active owner, repeat selection at phase scope. In both cases, check the active project's `docs/WORKFLOWS.md` if present and apply its [selection contract](engine/docs/WORKFLOWS.md#selection-and-execution). Reuse current entries or inspect headings and Rule lines before reading a match. For a matching `Orchestrator` entry, [delegate the matched scope](engine/docs/WORKFLOWS.md#orchestrator-index) before candidate discovery. Resume routing only for uncovered work after return. For unassigned responsibilities use project resources, then [personal agents](agents/README.md) and [skills](skills/README.md), then the [core catalog](engine/docs/features/task-routing.md#core-route-catalog) for uncovered work. Follow selected [user meta-orchestrators](engine/docs/features/task-routing.md#user-meta-orchestrators) and apply at most one [gap-filling pass](engine/docs/features/task-routing.md#automatic-gap-filling). Use `--compact` for [batched personal queries and fallback headers](engine/docs/features/task-routing.md#project-resource-map) unless full metadata is needed.

Apply the relevant [delivery rules](engine/docs/features/task-routing.md#resource-discovery-and-delivery) for implementation, code review, UI work, new source files, and documentation setup or expansion. Use [workflow diagnosis](engine/core/skills/session-capabilities/references/workflow-continuity.md#diagnose-the-workflow) on request.

For every project change, check documentation impact using [Project Change Documentation](engine/core/skills/project-change-documentation/SKILL.md), including delegated changes. Update and verify affected initialized docs. Report blocked updates.

## Text integrity

Preserve Unicode and existing encodings, use UTF-8 for new text by default, and review saved text and Markdown formatting before delivery.
