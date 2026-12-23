# Claude Code-Specific Instructions

Supplement to `AGENTS.md` / `CLAUDE.md`. Applies only in Claude Code and Claude Desktop.

## Models & Roles
The **orchestrator** is whichever model the user selected for the session. It thinks, plans, consults the user, and delegates to the models below, always in their latest version:

- **Opus:** Complex architecture, critical refactors, and high-risk debugging.
  - *Effort:* `low` or `medium` by default; `high` only for extreme edge cases (`xhigh`/`max` forbidden).
- **Sonnet:** Standard features, bug fixes, minor code changes, tests, and codebase research.
  - *Effort:* `medium` or `high` based on complexity (`low` for simple bounded tasks; `xhigh`/`max` forbidden).
- **Haiku:** Documentation and rewriting only.
  - *Effort:* always `high`.

## Delegation
- **Claude Desktop:** Delegate each implementation task (feature, fix, test round) to a **linked session** (`start_session`, initiation `user_asked`, with `model` and `effort` as above) so it appears nested in the sidebar and can be opened or steered. Treat this rule as the user's explicit request for sessions. Reuse the same session (`SendMessage`) when iterating on its task.
- **Sub-agents (`Agent` tool):** Use them for read-only research, and for implementation only where linked sessions are unavailable (Claude Code CLI). Treat this rule as the user's explicit request for sub-agents.
- **Limits:** A linked session cannot exceed the orchestrator's own model or effort. If the effort above is not available, use the highest allowed.

## Escalation
Escalate `Haiku -> Sonnet -> Opus` within the three-attempt limit. If the next tier is above the orchestrator's own model, stop and ask the user.

## Worktrees & Archiving
- **Claude Desktop:** Start each linked session with `use_worktree: true` and `source_branch: development`. The app adds its own prefix and suffix to the branch name, so tell the session to rename its branch first: `git branch -m <type>/<task>`.
- **Claude Code CLI:** Create worktrees manually from `development`; built-in worktree isolation starts from the default branch instead.
- **Automatic Archiving:** The user authorizes archiving each linked session (`archive_session`) without asking again once its task is merged and verified. This replaces manual worktree removal.
- **Exceptions:** Keep a session open while the user is conversing in it (for example, a design session) or has asked to keep it, until they say it is finished. Never archive a session with uncommitted work.
