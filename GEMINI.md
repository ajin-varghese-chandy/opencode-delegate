# Default Workflow: Plan Here, Implement with OpenCode

To save tokens on coding tasks, follow the `opencode-delegate` skill (`~/.agents/skills/opencode-delegate/SKILL.md`) by default whenever a request involves code implementation, multi-file edits, refactoring, or build/test iteration:
1. Do lightweight discovery (targeted searches/snippets only) and write a self-contained plan.
2. Delegate execution to `"" | opencode run --standalone --auto -f "<plan_file>"` (with `BypassSandbox: true`).
3. Verify concisely via `git status`/`git diff --stat` and final test output without re-reading every edited file.

Exceptions (handle directly without OpenCode):
- Quick questions, explanations, or tiny 1-2 line edits.
- Tasks requiring Antigravity-only tools (built-in browser subagent, Antigravity MCP tools).
- When the user explicitly asks you to write/edit the code directly.
