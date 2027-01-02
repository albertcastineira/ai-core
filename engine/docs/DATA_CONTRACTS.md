# Data contracts

The [installer](../tools/setup.ps1) writes a shared Markdown entry file with a heading and the absolute path to the orchestrator, and an optional list of connected profiles. The orchestrator path stays on the second line for compatibility with existing user instructions. Each automatically installed profile block points to that entry file. The generated Cursor User Rules block points directly to the orchestrator and Cursor is excluded from the recorded client list. The installer reads legacy marker pairs and writes the current exact pair on update. The [setup guide](SETUP.md) describes the file format and profile locations.

The [recovery backup](SETUP.md#restore-a-backup) lives outside the checkout. Profile records store the original text, its UTF-8 BOM flag, and the text installed by setup. Migration records identify the original path and hash of each verified resource file. Recovery checks the current profile before replacing instructions and writes migrated resources back only to missing paths.

Target project context is stored in Markdown under its root docs directory. The [documentation setup guide](../core/skills/project-documentation-setup/SKILL.md) defines the index, feature paths, and when to record project decisions.

The [application migration record](../core/skills/application-migration/references/migration-record.md) defines the Markdown fields, evidence, and state transitions for a resumable migration initiative.

The [task handoff](../core/skills/session-capabilities/references/workflow-continuity.md#save-a-task) defines the local Markdown record used to resume a task in another session.

The optional [project workflow catalog](WORKFLOWS.md) uses `docs/WORKFLOWS.md` in the active project and supports a single [Orchestrator assignment](WORKFLOWS.md#orchestrator-index) or direct Agents and Skills per rule, using paths relative to the AI-CORE checkout.

## Lexicons

Put project terminology in `.ai-core/lexicon.yaml` at the project root and personal terminology in `.yaml` or `.yml` files under `~/.ai-core/lexicons/`. Use a `terms` sequence. Each entry contains an `aliases` sequence of nonempty strings, a nonempty `canonical` string, and an optional `domain` string to restrict the match to that task domain. Active personal skills may declare terms in a fenced YAML block with the same shape under a `Lexicon` heading. See the [built-in lexicon](../core/skills/lexical-grounding/lexicon.yaml) for an example.

The [Lexical Grounding skill](../core/skills/lexical-grounding/SKILL.md#expected-output) defines the internal YAML handoff.
