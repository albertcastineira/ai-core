---
name: session-capabilities
description: Resolve client and tool limitations, save or resume a task, and diagnose workflow decisions.
triggers: [client capabilities, execution tools, /checkpoint, /resume-task, /workflow-diagnosis]
covers: [environment, task continuity, workflow diagnosis]
---

# Session Capabilities

## Required inputs

The active session context, required capabilities, and available tools and permissions.

## Execution steps

1. Use explicit host metadata or the launch context supplied by the user to identify the client and user-facing surface. Treat the installed profile as a client hint. Record tool access separately. API transport identifies how the model is reached. A shell, installed executable, or project folder identifies a capability or location. When the launch surface cannot be verified, leave it unconfirmed and work from the available tools.
2. Select the execution path for the available environment. Treat the execution location as separate from the interaction surface.

   | Situation | Approach |
   | --- | --- |
   | IDE agent | Use the selected workspace, file, or diagnostics as clues to scope. Confirm the repository when multiple roots are open. Prefer the exposed editor, test, or preview tools for the task. |
   | CLI agent | Confirm the working directory and project root. Use the project's available commands, collect compact output and exit statuses, and account for non-interactive approval limits. |
   | Hosted AI or read-only chat | Work from supplied files and authorized connectors. Produce an answer, review, or proposed patch in the available format. Report edits and test execution only when actually performed. |
   | Remote workspace, container, or WSL | Resolve files, runtime, browser reachability, and write permissions inside that environment. Keep local machine paths and services separate from remote ones. |

3. Before execution, check only the capabilities the task needs, such as file writes, shell, browser, test runner, network, or connectors. Use the narrowest available tool for each step. If a capability is unavailable, choose an equivalent permitted tool or verify what is possible and report the gap. Ask only when the missing access or workspace selection blocks progress.
4. Reuse this assessment within the session. Recheck when the client, workspace, or permissions change. Use [Context Budget](references/context-budget.md) when repeated reads, tool output, or a handoff threatens the context budget. Keep host and account details out of project files and include relevant limitations in the result.

### User interaction

1. Resolve known choices from the conversation, project rules and previous handoffs. Use [requirements and design direction](../requirements-and-design-direction/SKILL.md) for material uncertainty. The coordinating assistant collects open questions across agents and skills. Pass confirmed answers and pending questions with the task so only one participant asks.
2. Respect explicit user preferences and mandatory [permission rules](../permission-rules/SKILL.md). Keep required approvals separate and use their prescribed channel and wording. Never treat a default, dismissal or timeout as consent.
3. Choose by capabilities exposed in this session, regardless of provider. Prefer a native question dialog when it can capture the needed answers. Group independent questions in one interaction within host limits. For single-question clients, ask them in sequence. Defer dependent questions until their prerequisites are answered and drop any that no longer apply.
4. Ask concise questions in the user's language. For meaningful alternatives, offer distinct choices and put an evidence-backed recommendation first with a short reason. Allow a custom answer wherever the decision is open. Use built-in free text when available. If fixed choices would exclude valid replies, use a text prompt or chat.
5. Without a suitable dialog, ask the same questions in one numbered chat message. If a dialog fails before delivery, fall back to chat. For uncertain delivery, check pending state before retrying. With no reply channel, report the unresolved decisions in the available output and leave dependent work pending.
6. Continue independent authorized work while waiting. Apply partial replies immediately, keep unanswered items pending and ask only for missing decisions. Recheck capabilities when the interaction surface changes.

### Tool choice and evidence

Before relying on a capability, verify the one fact that could invalidate the plan. Use [tool selection and recovery](references/context-budget.md#tool-selection-and-recovery) for deferred discovery, recoverable failures, and operations with uncertain results.

| Observation | Resulting choice |
| --- | --- |
| Editor shows a file in a multi-root workspace | Confirm which project owns that file before applying instructions. |
| Read-only terminal with shell access | Inspect files and run only permitted checks. Keep implementation as a proposed patch when writes are blocked. |
| Hosted client receives selected files | Scope findings and proposed edits to those files and state missing context where material. |
| Unknown launch surface but known file access | Proceed using the confirmed access and leave surface identification open. |

### Workflow continuity

For an explicit task checkpoint, saved-task resume, or workflow diagnosis, open the relevant section of [Workflow Continuity](references/workflow-continuity.md). Use the available session evidence first and run the capability checks above only when the requested operation depends on them.

## Expected output

Mention the execution environment only when it affects the outcome. State the actual check or restriction, such as a browser preview unavailable inside a container, rather than listing every tool seen in the session.
