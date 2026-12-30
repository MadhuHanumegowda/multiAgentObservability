# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agents that build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into ordered, non-overlapping work phases and verifies the integrated result. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements the dashboard code and required support configuration, follows repository patterns, and validates behavior with explicit, testable results. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Owns UI/UX, accessibility, visual hierarchy, responsive behavior, and the polished Project Pulse dashboard experience. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
