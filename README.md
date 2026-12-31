# agy-cli-delegate

An AI agent skill (for Claude Code, Kiro CLI, Codex, OpenCode, Cursor, and other skill-compatible agents) that delegates coding, refactoring, codebase exploration, test-writing, and BrowserOS neo visual/E2E verification to [Antigravity CLI (`agy`)](https://antigravity.google) in headless print mode. You stay in one interface while Antigravity handles heavy work on its own quota, and your primary agent reviews the diff afterward.

## How it works

1. You ask your primary AI agent to delegate a task, for example `"delegasiin ke agy"` or `"delegate this to Antigravity"`.
2. The primary agent checks lightweight context such as `git status -sb` or file names instead of reading large source files itself.
3. It runs Antigravity CLI non-interactively (`agy -p`) with the lowest permission level the task needs:
   - Read-only analysis or planning: `agy -p "<prompt>" --mode plan`
   - Code edits: `agy -p "<prompt>" --mode accept-edits`
   - Edits plus shell commands, tests, or MCP tools: `agy -p "<prompt>" --mode auto --dangerously-skip-permissions`
4. The primary agent reviews `git status -sb`, `git diff --stat`, and targeted diffs when needed, and summarizes the result.

Optional flags documented in [SKILL.md](SKILL.md) include `--model`, `--effort`, `--continue` / `--resume`, `--output-format`, `--add-dir`, `--print-timeout`, and `--sandbox`.

## Requirements

- An AI agent that supports `SKILL.md` skills (Claude Code, Kiro CLI, Codex, OpenCode, etc.).
- Antigravity CLI (`agy`) installed and signed in on the same machine (`agy usage` / `agy login`).

## Installation

Clone this repository into your agent's global skills directory.

On Windows (PowerShell):

```powershell
# Universal / Codex / shared agent skills
git clone https://github.com/hafizaryan/agy-cli-delegate.git "$HOME\.agents\skills\agy-cli-delegate"

# Kiro CLI
git clone https://github.com/hafizaryan/agy-cli-delegate.git "$HOME\.kiro\skills\agy-cli-delegate"

# Claude Code
git clone https://github.com/hafizaryan/agy-cli-delegate.git "$HOME\.claude\skills\agy-cli-delegate"

# OpenCode
git clone https://github.com/hafizaryan/agy-cli-delegate.git "$HOME\.config\opencode\skills\agy-cli-delegate"
```

On macOS or Linux:

```bash
# Universal / Codex / shared agent skills
git clone https://github.com/hafizaryan/agy-cli-delegate.git ~/.agents/skills/agy-cli-delegate

# Kiro CLI
git clone https://github.com/hafizaryan/agy-cli-delegate.git ~/.kiro/skills/agy-cli-delegate

# Claude Code
git clone https://github.com/hafizaryan/agy-cli-delegate.git ~/.claude/skills/agy-cli-delegate
```

Restart your agent session or reload skills so the agent picks up `agy-cli-delegate`.

### Windows notes

- Antigravity CLI installs to `%LOCALAPPDATA%\agy\bin\agy.exe` and is expected on `PATH` as `agy`.
- Run `agy` outside restricted sandboxes because the binary lives outside the workspace and needs network/auth access to Antigravity's backend and local MCP servers.
- Use `npm.cmd` instead of `npm.ps1` when running npm checks in PowerShell.

## License

MIT. See [LICENSE](LICENSE).
