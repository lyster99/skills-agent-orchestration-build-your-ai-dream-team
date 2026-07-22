# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the work for Mona's Project Pulse dashboard.

Custom agent team:

- Planner, model: Claude Opus 4.7 (copilot), responsibility: researches the repository, checks documentation and edge cases, and produces implementation plans. Definition: [.github/agents/planner.agent.md](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/planner.agent.md)
- Coder, model: GPT-5.5 (copilot), responsibility: implements code, fixes bugs, and keeps the work deterministic and testable. Definition: [.github/agents/coder.agent.md](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/coder.agent.md)
- Designer, model: Gemini 3.1 Pro (copilot), responsibility: handles UI/UX, accessibility, information hierarchy, and visual design. Definition: [.github/agents/designer.agent.md](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/designer.agent.md)
- Orchestrator, model: Claude Opus 4.7 (copilot), responsibility: coordinates the specialist agents, assigns file scope, and verifies the integrated result. Definition: [.github/agents/orchestrator.agent.md](/workspaces/skills-agent-orchestration-build-your-ai-dream-team/.github/agents/orchestrator.agent.md)
