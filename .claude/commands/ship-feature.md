---
description: Ship a feature end-to-end through planner -> coder -> tester -> reviewer, using the shared .pipeline/ folder to pass context between agents.
argument-hint: <feature description>
---

Feature request: $ARGUMENTS

Run the full dev-team pipeline for this feature, in strict order. Do not skip steps or run them out of order. Each agent must finish and write its output file before the next one starts.

If a `.claude-team.config.md` file exists at the root of this repo, each agent will read it automatically and follow any repo-specific overrides it contains — you don't need to do anything extra for that here.

1. **Planner**: Use the `planner` subagent (via the Task tool) to turn the feature request above into a detailed spec. Wait for it to confirm `.pipeline/specs.md` is written.

2. **Coder**: Use the `coder` subagent to implement exactly what `.pipeline/specs.md` describes. Wait for it to confirm `.pipeline/changes.md` is written.

3. **Tester**: Use the `tester` subagent to write and run tests based on `.pipeline/specs.md` and `.pipeline/changes.md`. Wait for it to confirm `.pipeline/test-report.md` is written.

4. **Reviewer**: Use the `reviewer` subagent to review the full diff against the spec and test report. Wait for its verdict in `.pipeline/review.md`.

5. **Report back to me**:
   - If the reviewer's verdict is APPROVE: summarize what was built, in plain language, and note it's ready to merge.
   - If the verdict is REQUEST_CHANGES: summarize the blocking issues and tell me which agent needs to re-run (re-invoke that agent and continue the chain from there — you don't need to ask me first unless the issue suggests the original spec itself was wrong, in which case go back to the planner).

Mkdir `.pipeline/` first if it doesn't exist. Do not touch the main/master branch directly — work on a feature branch for this change.
