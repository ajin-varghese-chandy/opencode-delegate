# opencode-delegate

An Antigravity / agent skill that saves primary-agent tokens by splitting coding tasks into two stages:

1. **Plan (Antigravity)**: Lightweight discovery and a concise, self-contained implementation plan.
2. **Execute ([OpenCode](https://opencode.ai/))**: Heavy file reading, multi-file edits, test running, and error-fix loops via `opencode run --standalone --auto`.
3. **Verify (Antigravity)**: Concise verification with `git status --short`, `git diff --stat`, and final test output—without re-reading every edited file.

## Installation

### Install the skill
Copy `SKILL.md` into your global skills directory:

- **Windows (PowerShell)**:
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills\opencode-delegate" | Out-Null
  Copy-Item .\SKILL.md "$env:USERPROFILE\.agents\skills\opencode-delegate\SKILL.md"
  ```
- **macOS / Linux**:
  ```bash
  mkdir -p ~/.agents/skills/opencode-delegate
  cp SKILL.md ~/.agents/skills/opencode-delegate/SKILL.md
  ```

### Optional: Enable as your default workflow in all conversations
Append or copy `GEMINI.md` into `~/.gemini/GEMINI.md` so Antigravity uses `opencode-delegate` automatically for coding tasks (while skipping trivial 1–2 line edits or browser/MCP-only tasks).

## Requirements
- [OpenCode CLI](https://opencode.ai/) installed and configured (`opencode --version`, default model set in `~/.config/opencode/opencode.jsonc`).
