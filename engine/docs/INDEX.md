# AI-CORE project documentation

- [Project website](https://ai-core-project.github.io/AI-CORE/) for a plain-language introduction and platform setup commands.
- [Project overview](PROJECT.md) for purpose and source locations.
- [Technology stack](TECH_STACK.md) for script runtimes.
- [Design](DESIGN.md) for the interface scope.
- [Business rules](BUSINESS_RULES.md) for workflow and installer constraints.
- [AI-CORE restrictions](../../restrictions/restrictions.md) to review or maintain the checkout-wide policy.
- [Data contracts](DATA_CONTRACTS.md) for profile files and project documentation.
- [Architecture](ARCHITECTURE.md) for entry points and responsibilities.
- [Development](DEVELOPMENT.md) for local setup and verification.
- [Repository rules](../../AGENTS.md) for changes to routes and guidance.

## Features

- [Personal agents and skills by project](GET_STARTED.md#map-personal-resources-to-a-project) for building a local map with `/scan` and assigning resources with `/bind`.

- [Built-in agents and skills](RESOURCES.md) for browsing Core and Library resources.

- [Benchmark](features/results-benchmark.md) for measured results. Follow the [paired execution procedure](../core/skills/benchmark/SKILL.md#run) to compare a direct run with an AI-CORE run using task-relevant core and library resources.

- [Client connection](features/client-connection.md) to connect or disconnect a local profile.
- [Task routing](features/task-routing.md) to understand how instructions are selected, or use [task continuity and workflow diagnosis](features/task-routing.md#task-continuity-and-workflow-diagnosis) to save or resume a task and inspect its decisions.
- [Project workflows](WORKFLOWS.md) for an orchestrator index, handoff examples and direct phase assignments.
- [Project documentation](features/project-documentation.md) to understand project initialization and feature records.
- [Application migration](features/application-migration.md) to plan stack upgrades, incremental replacements, and parity checks.
