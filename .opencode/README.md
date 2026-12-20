# OpenCode package for the VC Fundraising Toolkit

This folder makes the repo work natively in **OpenCode V2** — no Claude Code,
plugin marketplace, or separate login required. It is model-agnostic: nothing
pins a model, so every command and subagent uses the model currently selected
with `/models` (including OpenRouter models).

## What is here

- `.opencode/commands/*.md` — six slash commands:
  `/pitch-review`, `/build-narrative`, `/qa-prep`, `/fundraise-plan`,
  `/investor-update`, `/board-deck`.
- `.opencode/agents/*.md` — five read-only subagents:
  `pitch-analyst`, `narrative-architect`, `qa-coach`, `fundraise-strategist`,
  `investor-update-writer`. Each inherits the session model (no `model:` field)
  and is denied file edits and shell access.
- `opencode.jsonc` (repo root) — registers [`skills/`](../skills) with OpenCode so
  `fundraising-narrative` and `investor-relations` auto-discover and activate.
- `keystone-hub/PLAYBOOK.md` — Keystone Hub-specific prompts and workflow.

`commands/`, `agents/`, and `skills/` at the repo root remain the upstream
Claude Code plugin source; `.opencode/` is the OpenCode-native mirror of the
same instructions.

## Use

```bash
cd /Users/abbasi/vc-fundraising
opencode
```

Inside the TUI, type `/` to see the commands, `/models` to switch model, and ask
for Keystone Hub workflows using `keystone-hub/PLAYBOOK.md`.
