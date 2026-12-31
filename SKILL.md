---
name: agy-cli-delegate
description: >-
  Default orchestrator/prompter workflow: delegate coding, exploration,
  refactoring, test-writing, and BrowserOS neo visual/E2E verification to
  Antigravity CLI (`agy`) from another AI agent so implementation and
  browser-checking consume Antigravity's quota while the primary agent acts
  strictly as prompter, orchestrator, and concise reviewer. Use whenever
  executing multi-step coding/UI/QA tasks or when the user says "delegasiin ke
  agy", "suruh agy", "pakai agy cli", "delegate to antigravity", or asks to
  save main-model quota.
---

# Antigravity CLI Delegate (Orchestrator / Prompter Mode)

Act strictly as **prompter, orchestrator, and lightweight reviewer** from your
current AI agent (e.g., Claude Code, Kiro CLI, Codex, OpenCode, Cursor). Hand
codebase reading, implementation, build/test loops, **and live browser
verification (via BrowserOS neo MCP)** to `agy` in headless print mode so heavy
token/tool usage stays on Antigravity's quota.

## Environment Notes (Windows)

- Binary location: `%LOCALAPPDATA%\agy\bin\agy.exe`
  (available on `PATH` as `agy`).
- Running `agy` requires access outside a restricted sandbox because the binary
  lives outside the workspace and needs network/auth access to Antigravity's
  backend and local MCP servers.
- **BrowserOS neo MCP in Antigravity CLI:** configured as `browseros-neo`
  (`http://127.0.0.1:9010/mcp`, tool `run`). Verify anytime with
  `agy mcp list`.
- Do not probe or run `npm.ps1` (blocked by PowerShell execution policy); if
  verification needs npm, use `npm.cmd`.

## Workflow

1. **Stay thin as prompter (protect primary-model quota)**
   - Do **not** read large source files, iterate builds, or run BrowserOS neo
     scripts yourself unless a tiny 1-command check is strictly needed to write
     a better prompt.
   - Use lightweight context only (`git status -sb`, file names, or user
     screenshots) to craft a complete, unambiguous specification for `agy`.

2. **Craft a detailed delegation prompt (use a scratch file for long prompts)**
   Include:
   - Exact goal, design rules (e.g. `DESIGN.md`), and expected behavior.
   - Target files/directories, reference files/screenshots, and what **not** to
     touch.
   - Acceptance criteria / build & test commands (e.g. `0 Warning, 0 Error`,
     do not commit or push unless asked).
   - **Browser verification instructions (when UI/web checks are needed):**
     explicitly tell `agy` to use MCP **`browseros-neo` (`run`) — NOT
     `playwright`** — to verify live rendering, interactions, DOM/layout
     checks, and `neo.consoleHistory({ page })` (0 console errors). If the user
     needs screenshots, give `agy` the exact output directory path to save
     screenshots or summarize every verified screen cleanly.
   - **PowerShell 5.1 quoting safety:** for long or multiline prompts containing
     quotes, backticks, or `--` flags, write the prompt to a scratch markdown
     file (e.g. `agy_task.md`) and invoke `agy` with a short single-line
     instruction pointing to that file.

3. **Run Antigravity CLI non-interactively**
   Choose the least-privileged execution mode that fits the task:
   - **Read-only / analysis / plan:**
     ```powershell
     agy -p "<prompt>" --mode plan
     ```
   - **Code edits only:**
     ```powershell
     agy -p "<prompt>" --mode accept-edits
     ```
   - **Edits + shell/build/tests + BrowserOS neo MCP verification (standard E2E):**
     ```powershell
     agy -p "Baca dan eksekusi secara lengkap instruksi di file <path_ke_prompt.md> pada workspace <workspace>. Gunakan MCP 'browseros-neo' (BUKAN playwright) untuk cek browser." --mode auto --dangerously-skip-permissions
     ```

   Useful optional flags:
   - `--model <MODEL>` — pick a specific Antigravity model (`agy models`).
   - `--effort <none|low|medium|high|xhigh|max>` — tune reasoning effort for
     the session.
   - `--continue` (`-c`) — continue the most recent conversation in this
     workspace.
   - `--resume <SESSION_ID>` (`--conversation` / `-r`) — resume a specific
     prior conversation (`agy conversations list`).
   - `--output-format <text|json|stream-json>` — emit structured output in
     print mode.
   - `--add-dir <PATH>` — add an extra directory to the workspace (repeatable).
   - `--print-timeout <DURATION>` — optional time limit for print mode (default
     `0s`, waits until the turn completes).
   - `--sandbox` — enable terminal sandbox restrictions when shell commands
     should stay isolated.

   For long tasks, let the command run asynchronously with a generous timeout
   (e.g. `300`–`600` seconds) and wait reactively without polling. Only run
   parallel `agy` calls when they edit non-overlapping files (never run two
   browser-driving `agy` sessions against the same tab at once).

4. **Handle auth or MCP errors**
   - If `agy` reports an authentication or quota error, run `agy usage` to
     inspect status and ask the user to run `agy login`.
   - If `browseros-neo` fails to connect, verify `agy mcp list` shows
     `browseros-neo` enabled at `http://127.0.0.1:9010/mcp` and confirm
     BrowserOS neo is running locally.
   - If a run stops early or needs follow-up fixes, continue with
     `agy -p "<follow-up>" --continue ...` or `--resume <SESSION_ID>`.

5. **Review concisely (do not redo Antigravity's work)**
   - Run `git status -sb` and `git diff --stat` to catch stray files or
     out-of-scope edits.
   - Inspect only targeted diffs if something looks suspicious; trust `agy`'s
     verified build/test/BrowserOS neo output when clean, and report a concise
     summary of changes, verification results, and any remaining risks.
