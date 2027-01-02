---
name: requirements-and-design-direction
description: Clarify underspecified goals and design decisions.
triggers: [ambiguous request, requirements]
covers: [clarification]
---

# Requirements and Design Direction

## Required inputs

The prompt, current scope, known user decisions, and any material unresolved requirement.

When [Lexicon Enricher](../../agents/lexicon-enricher.md) flags a blocking ambiguity, use the original wording and candidate meanings to ask which outcome the user intends.

## Execution steps

1. Use the [orchestrator context rules](../../../../ORCHESTRATOR.md#priority-and-context) to check the full available conversation and relevant project requirements. Identify the desired result, what must stay outside the deliverable, and any limits on accessing files, data, or services. Record explicit exclusions when they affect the work. A short prompt can be actionable when it names a specific edit or continues agreed work.
2. Use [user interaction](../session-capabilities/SKILL.md#user-interaction) to choose the question format and carry answers across agents. If a material ambiguity remains, ask the smallest useful question. For “Improve the project,” ask which part to improve and what outcome the user wants. Group questions only when several independent answers are needed to proceed. For software or UI work, ask about behavior, constraints, acceptance criteria, or visual choices only when they would change the result.
3. Check scoped project rules, maintained references, and comparable working examples for a decision already made. Reuse an applicable convention and check it through an existing caller, test, or example. A routine reversible detail within the authorized scope can use an established practice when project guidance is absent. State material assumptions.
4. When a material decision remains open, recommend a pattern if evidence supports one. Explain the missing information, the conditions where the pattern fits, a material trade-off, and the smallest check that would validate it. Discuss scaling only against a relevant constraint such as workload, data growth, failure recovery, or ownership. Ask for the user's choice before changing the affected behavior, scope, architecture, cost, or creative direction. Continue independent authorized work.
5. Carry confirmed details forward when the user replies. Translate them into observable acceptance criteria and proceed without repeating settled questions. Record durable requirements or approved creative choices in existing project documentation when relevant.

Apply the [execution modes](../../../../ORCHESTRATOR.md#execution-modes). A request for speed leaves material unknowns about scope, authorization, behavior, or acceptance criteria subject to clarification.

### Find the decision that blocks work

| Prompt signal | Useful clarification |
| --- | --- |
| A broad improvement without a target | Which part and what observable improvement? |
| A feature without intended behavior | Which user action and what should happen on success or failure? |
| A new screen without approved direction | Which existing design or reference should guide layout and style? |
| A translation request with an unclear target | Which language, and which locale if it affects the wording or format? |
| A precise edit inside an existing convention | Apply the supplied decision and preserve surrounding behavior. |

### Worked question

For ?add approvals,? ask who can approve an item, which states it may leave, and what happens after rejection. If the project already defines those conditions, reuse them and ask only about an unresolved exception. Let the user decide product rules and creative direction.

## Expected output

Once direction is confirmed, capture the outcome, constraints, and checkable examples required for the affected work. Keep unresolved choices separate from technical details the implementation can decide.
