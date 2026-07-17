---
description: Set or update repo-specific overrides for the planner/coder/tester/reviewer team, without needing separate copies of the agents in this repo.
argument-hint: <plain-language instructions, e.g. "reviewer should be extra strict about security, use pnpm not npm">
---

Instructions to apply to this repo's dev team config: $ARGUMENTS

Do the following:

1. Check if `.claude-team.config.md` already exists at the root of this repo.
   - If it exists, read it first so you don't lose existing settings.
   - If it doesn't exist, you're creating it fresh.

2. Update (or create) `.claude-team.config.md` at the repo root with a clear, organized version of the instructions above, merged with anything already there. Use this structure, only including sections that actually have content:

```markdown
# Dev team config for this repo

## Planner
- <overrides, e.g. specific architecture rules, areas to leave alone>

## Coder
- <overrides, e.g. package manager, style rules, commands to run>

## Tester
- <overrides, e.g. test framework, coverage bar>

## Reviewer
- <overrides, e.g. extra strictness, specific things to always flag>

## General
- <anything that applies to all four, e.g. branch naming, PR conventions>
```

3. If an instruction is ambiguous about which agent(s) it applies to, use your judgment and place it under the most relevant section(s) — duplicate it across sections if it genuinely applies to more than one.

4. Confirm back to me in plain language what changed (new settings added, or existing ones updated/removed), and which agents will be affected next time `/ship-feature` runs in this repo.

Note: this file only affects this repo. The agents themselves stay shared and unmodified at the user level (`~/.claude/agents/`) — this file is read by them at runtime as an override layer, so other repos are unaffected.
