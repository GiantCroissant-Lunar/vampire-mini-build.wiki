# CI/CD Pipeline

## Verification Layers

The integration build runs 7 verification layers in sequence:

| # | Layer | What it proves | Blocks build? |
|---|-------|---------------|---------------|
| 1 | Nuke build (`dotnet restore + build`) | Code compiles | Yes |
| 2 | GdUnit4 unit tests (`dotnet test`) | Class logic correct | Yes |
| 3 | Feature manifest (`scripts/feature-check.sh`) | Expected files/classes exist | No (informational) |
| 4 | Headless scene verification (`godot --headless`) | Scenes instantiate correctly | No (warning) |
| 5 | Linux export (`godot --export-release`) | Game exports as binary | No (skips if no preset) |
| 6 | Smoke test (exported binary `--smoke-test`) | Binary starts, scenes load | No (warning) |
| 7 | Gameplay simulation (`--gameplay-test`) | Features work at runtime | No (warning) |
| 8 | Play session transcript (60s headless) | Full game loop works | No (posts to #174) |

## Agent Pipeline

```
Issue labeled "agent"
  → agent-sync.yml triggers
  → Round-robin selects agent (issue# % 3): 0=Kimi, 1=GLM, 2=Qwen
  → Agent writes code in private repo clone
  → Pre-commit checks (gitleaks, file size, patterns)
  → Nuke build verification
  → GdUnit4 unit tests (if test files exist)
  → GitVersion (semver) + git-cliff (changelog)
  → Push branch to private repo
  → Report on issue (✅ pushed / 🔨 build failed / ❌ crashed / ℹ️ no changes)
  → Close issue on success
  → Auto-retry with next agent on failure (once, via agent-retried label)
```

## Integration Pipeline

```
Agent-sync completes
  → integration.yml triggers
  → Clone private repo
  → Merge all agent/* branches into integration/latest
  → Run 7 verification layers
  → Post play session transcript to #174
  → Push integration/latest on success
  → Create fix issue on build failure (with compiler errors + blame)
```

## Auto-Retry

When an agent fails to produce a passing build:
1. Report step adds `agent-retried` label
2. Re-labels issue with `agent` to trigger next run
3. Agent selection detects `agent-retried` and rotates to next agent
4. Only retries once — second failure stays open for manual review

## Sequential Dependencies

The orchestrator classifies sub-issues as:
- **Parallel-safe** (label: `agent`) — start immediately, stubs for missing deps
- **Sequential** (label: `agent-pending`) — blocked by other issues
- `unblock-pending.yml` auto-promotes pending→agent when blockers close
