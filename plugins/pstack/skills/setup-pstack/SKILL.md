---
name: setup-pstack
description: Configure pstack's delegate models and reasoning effort for Codex or Claude Code.
---

# Setup pstack

Read the existing overrides before editing. Confirm which roles and effort values the user wants to change. Preserve unrelated instructions and existing role choices. A missing row uses the workflow's default.

- On Codex, place the role lines in the project's or user's `AGENTS.md`. Use the models and effort levels available to the session. See the [Codex model mapping](../poteto-mode/references/codex-tools.md#model-names).
- On Claude Code, use the user `pstack-models.md` under the Claude configuration directory or a project sheet at `.claude/pstack-models.md`. Include the chosen sheet by path in the corresponding `CLAUDE.md`. A project sheet takes precedence when both load.

Use `inherit-parent` or `auto` to inherit the parent model. For a panel, list one available model per seat, separated by commas. An entry can include an effort such as `opus @high`. Check availability in the runtime before writing a model or effort. On Codex, use an explicit effort if the dispatch requires one and the session effort cannot be resolved.

The role names and example Claude defaults are below. On Codex, substitute the available Codex models.

```text
feature, refactoring: sonnet
bug-fix: opus
perf-issue: opus
hillclimb: opus
judgment and prose: opus
strongest judgment: fable
arena runners: opus, fable, sonnet, haiku
arena cross-judge pool: opus, fable, sonnet, haiku
swarm workers: opus
interrogate reviewers: opus, fable, sonnet, haiku
thermos reviewers: opus
no-comments reviewer: opus

default effort: session
```

Report the edited file and the roles that changed.
