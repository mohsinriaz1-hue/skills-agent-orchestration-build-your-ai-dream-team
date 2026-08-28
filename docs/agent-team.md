# Agent team

The Mona's Project Pulse dashboard will be built by a four-agent team orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 4.7 (copilot) | Coordinates the team, breaks requests into phases, assigns explicit file scopes, manages dependencies, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 4.7 (copilot) | Researches the repository and requirements, then produces implementation plans covering steps, ownership, dependencies, risks, edge cases, and validation. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic, fixes bugs, creates assigned runnable-app support files, and validates deterministic, testable behavior. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.1 Pro (copilot) | Defines and implements the dashboard's UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual styling. | `.github/agents/designer.agent.md` |

The Orchestrator delegates planning, implementation, and design work to the specialists while keeping file scopes coordinated. GitHub Copilot CLI running in the Codespace is the control point for this workflow; the agents do not stage, commit, or push changes.
