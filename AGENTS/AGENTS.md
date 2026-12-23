# Global Agent Instructions

## Tool-Specific Reference
Identify the active client harness (not from the model name alone) and read **only** its reference file relative to this directory before planning or executing work. Read it at session start, before the first plan; its rules override the generic ones below where they conflict:
- Codex: `references/codex.md`
- Claude Code: `references/claude.md`
- Gemini CLI / Antigravity: `references/gemini.md`

## Orchestration, Sub-Sessions & Worktrees
- **Lean Main Session:** Use the main session strictly to analyze requests, confirm scope, and orchestrate. Delegate features, fixes, and testing to sub-sessions/sub-agents. Reuse existing sub-sessions when iterating on the same task. Require short summary reports back, never file dumps.
- **Before a new task:** If the client reports **90% or more** of the context window in use, pause before planning, delegating, or starting work. Ask the user to compact the conversation manually and confirm when ready to resume. If usage is unavailable, proceed without guessing.
- **During an active task:** Keep working through follow-up messages and corrections. Let the client compact automatically when needed, then resume from the last completed step without waiting for user confirmation.
- **Mandatory Sub-Agent Briefing:** Always pass project context to sub-agents and explicitly instruct them to read `AGENTS.md` and obey core constraints (strictly **no `Co-authored-by`**, English commits, targeted tests only).
- **Worktree Isolation:** Isolate parallel write tasks in separate worktrees at `~/.worktrees/<project_name>/<worktree_name>` (one per task branch), unless the tool reference defines its own worktree mechanism. Never create worktrees for read-only tasks.

## Configuration — AgentSync
Always load and follow the `agentsync` skill when installing, updating, or syncing skills, MCP servers, or agent configs instead of editing client files manually.

## Git & Version Control
- **Branches:** Keep only `main` (releases) and `development` (integration) as permanent branches. Branch every task from `development` using `feature/`, `fix/`, `refactor/`, or `chore/` prefixes.
- **Commits & Authorship:** Make incremental commits per logical change using **Conventional Commits in English**. Never add AI/tool attribution or `Co-authored-by` trailers anywhere.
- **Delegated Auto-Merge & Cleanup:** Once task implementations are verified, the orchestrator must invoke a sub-agent to **merge the task branch into `development`, run `git push origin development`, and delete the local task branch and temporary `git worktree`** (unless instructed otherwise) or the mechanism defined in the tool reference.
- **Restrictions:** Never commit, merge, or push to `main`, and never force-push without explicit user authorization. Never commit secrets, `.env` files, or private keys.

## Code & Architecture
- Follow **Clean Code** and **Clean Architecture**. Write all code identifiers, comments, and commits in **English**.
- Reuse existing project patterns and libraries before creating new ones. Ask before adding heavy dependencies.
- Comment only non-obvious logic or constraints; never comment obvious code.

## Verification & Documentation
- **Targeted Tests:** Run **only** tests/linters directly related to modified code to save tokens. Run full suites/builds only on major structural changes. Stop and report options after 3 failed attempts on the same error.
- **Context7:** Query live docs (`npx ctx7@latest library <name> "<query>"` -> `npx ctx7@latest docs <libraryId> "<query>"`) **only** for new tools, recent APIs, or version mismatches.

## Communication
- **Brevity:** Keep every reply and progress update very short. Give only the essential answer or result. Include details, explanations, or step-by-step descriptions only when the user explicitly asks for them.
- **Breaking changes:** Ask with a brief proposal before making breaking structural changes.
- **Response:** Speak in neutral Spanish without regional accents or local slang.