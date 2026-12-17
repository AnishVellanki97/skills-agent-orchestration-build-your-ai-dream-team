# Agent team

I will build Mona's Project Pulse dashboard with a coordinated custom-agent team in GitHub Copilot CLI, running in a Codespace.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, turns the implementation plan into phases, assigns non-overlapping file scopes, and verifies the integrated dashboard. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the dashboard's user experience and visual implementation, including accessibility, responsive layout, project cards, status badges, priority treatment, and consistent styling. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the planned application and support configuration, follows repository patterns, and validates the runnable dashboard behavior. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
