# AI Agents

Three AI coding agents work on the game. Each runs in CI via GitHub Actions, clones the private repo, writes code, and pushes a branch back.

## Roster

| Agent | CLI | Model | Provider | Base URL |
|-------|-----|-------|----------|----------|
| **GLM** | [OpenCode](https://opencode.ai) | glm-4.7 | Z.AI | `api.z.ai/api/coding/paas/v4` |
| **Kimi** | [Kimi CLI](https://code.kimi.com) | kimi-for-coding | Moonshot | `api.kimi.com/coding/v1` |
| **Qwen** | [OpenCode](https://opencode.ai) | qwen3.5-plus | Alibaba Model Studio | `coding-intl.dashscope.aliyuncs.com/v1` |

## Selection

Round-robin by issue number:

```
issue_number % 3:
  0 → Kimi
  1 → GLM
  2 → Qwen
```

On retry (`agent-retried` label): shifts +1 from original assignment.

Manual override: `workflow_dispatch` with `agent: glm|kimi|qwen`.

## Orchestrator

A fourth agent (not a coding agent) acts as a task planner:

- **Engine**: GitHub Copilot (GPT)
- **Trigger**: Issues labeled `plan`
- **Action**: Breaks high-level tasks into focused sub-issues
- **Workflow**: `orchestrator.md` (compiled to `orchestrator.lock.yml`)

## Agent Prompt

All agents receive the same base prompt containing:
- Godot 4.6 C# API reference (lifecycle, movement, signals, resources)
- Common mistakes to avoid (Unity patterns, non-existent APIs)
- File organization conventions
- GdUnit4 testing guidelines (check csproj first)
- Phantom Camera addon reference
- The issue title and body as the task description

## Concurrency

| Agent | Limit |
|-------|-------|
| GLM | ~2 simultaneous |
| Kimi | unlimited |
| Qwen | unlimited |
