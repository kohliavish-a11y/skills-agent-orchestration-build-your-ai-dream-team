# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a custom agent team for building Mona's Project Pulse dashboard. The team separates planning, design, implementation, and coordination so that work can be assigned to clear file scopes and integrated carefully.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Designer, and Coder. It turns requirements into phased, dependency-aware tasks, delegates work with explicit file scopes, avoids conflicting parallel changes, verifies integration, and reports the final outcome.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and relevant documentation, identifies implementation dependencies and edge cases, and produces a practical, ordered plan with file assignments and validation expectations. It does not write code.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the Project Pulse UI/UX, accessibility, visual hierarchy, responsive behavior, and interaction direction. It creates the polished dashboard experience, including project cards, status badges, clear priority treatment, and deterministic hooks such as `.dashboard` and `.project-card`.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the code and runnable application within the assigned scope, follows repository patterns, adds testable and deterministic behavior, validates changes, and creates support configuration such as `.vscode/launch.json` when requested.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)
