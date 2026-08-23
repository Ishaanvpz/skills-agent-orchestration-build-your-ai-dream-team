# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 4.7 (copilot) | Coordinates the specialist agents, breaks work into phases, manages dependencies and file scopes, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 4.7 (copilot) | Researches the repository and relevant documentation, identifies requirements and edge cases, and produces an implementation plan without writing code. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic and runnable-app support, fixes bugs, and validates deterministic, testable behavior within the assigned scope. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.1 Pro (copilot) | Defines and implements the dashboard's UI/UX, accessibility, information hierarchy, responsive behavior, visual clarity, and Project Pulse styling. | `.github/agents/designer.agent.md` |

The team will work together in stages: the Orchestrator will ask the Planner to research the repository and create an implementation plan, then divide that plan into scoped tasks for the Coder and Designer. The Coder will build the dashboard behavior and runnable support while the Designer shapes the interface and visual experience, with parallel work used where scopes do not overlap. The Orchestrator will coordinate dependencies, integrate the results, and verify that the completed Project Pulse dashboard works as a cohesive product.
