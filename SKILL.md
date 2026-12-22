---
name: opencode-delegate
description: >-
  Save tokens by planning tasks in Antigravity and delegating code implementation,
  refactoring, or multi-file edits to the `opencode` CLI (`opencode run`). Use when
  the user asks to save tokens, says "plan it and let opencode do it", "delegate to
  opencode", or wants heavy coding/editing offloaded to OpenCode after planning.
---

# Plan & Delegate to OpenCode

Split work into two roles to minimize main-agent token usage:
- **You (Antigravity)**: Lightweight discovery, architecture, and a crisp, self-contained plan.
- **OpenCode (`opencode run`)**: Heavy file reading, code implementation, test running, and error fixing.

## When to Skip This Skill
- Tiny 1-file / few-line edits or quick factual questions (faster and cheaper to do directly).
- Tasks requiring Antigravity-only tools (built-in browser subagent, MCP tools not configured in OpenCode).
- When the user explicitly asks you to write or edit the code directly.

## Workflow

### 1. Lightweight Discovery (Stay Token-Lean)
- Do **not** read entire large files. Use targeted searches (`rg`, file listings, or small line ranges) only to locate target files, interfaces, and test commands.
- Identify the exact workspace root where `opencode` should run.

### 2. Write a Concise, Self-Contained Plan File
Write the plan to `<Artifact Directory Path>/scratch/opencode-plan.md` (keeps the user's repo clean). To save output tokens, **do not paste large existing code blocks**—reference file paths and symbols, and let OpenCode read them. Include:
1. **Goal & Scope**: What to build/fix and what to leave untouched.
2. **Target Files**: Exact paths to create or modify.
3. **Implementation Details**: Function signatures, data shapes, edge cases, and constraints.
4. **Verification**: Exact test/build/lint commands OpenCode must run and pass before finishing.

> If requirements are ambiguous or the change is destructive/high-risk, briefly confirm the plan with the user before running OpenCode.

### 3. Execute with `opencode run` & Track Progress
Run `opencode` in the target project directory with `BypassSandbox: true` (required because OpenCode needs network access for LLM calls and writes state/logs under `~/.local/share/opencode`).

- **Live UI progress**: Keep `update_steps` / `update_focus` updated across phases (*Discover & plan* → *Implement via OpenCode* → *Verify changes*).
- **Directory safety**: Guard `Set-Location` with `; if ($?) { ... }` so OpenCode never runs in the wrong folder if the path fails.
- **Prevent Windows hangs**:
  - Pass `--standalone` so `opencode run` uses a private server instead of staying attached to the shared background `opencode-service` daemon.
  - Pipe empty stdin (`"" | opencode run ...`) so it never waits for interactive input.
  - Pass `--auto` so OpenCode does not block on permission prompts, and `-f "<plan_file_path>"` to attach the plan cleanly.
  - Instruct OpenCode in the prompt **not** to leave background dev servers, watchers, or PTY processes running when it finishes.
- **Timeout, mid-run check-ins & recovery**: Set `WaitMsBeforeAsync: 10000` and `NotificationTimeoutSeconds: 120`. If OpenCode is still running at 120s, inspect the background task log (`manage_task` `status` / `read_file` on the task log):
  - **Finished but didn't exit**: If it already printed its final summary / finished editing, cancel the lingering task with `manage_task` (`Action: "kill"`) and proceed directly to Step 4.
  - **Making steady progress**: Give the user a brief status update and wait for completion.
  - **Stuck retrying / endpoint down**: If you see repeated `retrying (attempt ...)` or `server_error: Upstream request failed: Endpoint is unavailable`, cancel the task early with `manage_task` (`kill`). Offer or retry with a fallback model (e.g. `-m opencode-go/deepseek-v4.1-flash-fast` or `-m opencode/deepseek-v4.1-flash-free`) or ask the user how to proceed.

Example (PowerShell):
```powershell
Set-Location "<workspace_path>"; if ($?) { "" | opencode run --standalone --auto -f "<plan_file_path>" "Implement the attached plan. Print brief progress lines as you complete each file or check. Run the verification commands listed in the plan, fix any failures, do NOT leave any background servers/watchers running, and end with a structured summary: 1) Modified/created files, 2) Verification commands and pass/fail results, 3) Any blockers." }
```

Useful flags:
- `-m <provider/model>`: Only pass if the user requested a specific model or when recovering from an endpoint outage; otherwise use OpenCode's configured default.
- `--continue` / `-c`: Reuse for immediate follow-up fixes in the same task so OpenCode keeps its context without bloating yours. (Do not combine with `--archived` if you plan to `--continue`.)
- `--archived`: Use only for one-off scripted runs you don't want in the session list.

### 4. Lightweight Verification & Report
To preserve token savings, do **not** read all modified files or full `git diff` patches back into your context:
1. If in a git repo, run `git status --short; git diff --stat` to confirm which files changed.
2. Confirm verification directly: if OpenCode's output didn't show a clean final test/build pass, or if you killed a lingering process, run the main verification command once yourself.
3. Summarize the completed work, changed files (with clickable `file://` links), and verified test results concisely for the user.
