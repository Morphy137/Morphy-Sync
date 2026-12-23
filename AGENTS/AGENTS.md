# Global Agent Instructions

## Tool-Specific Reference
Identify the active client harness (not from the model name alone) and follow **only** its reference file, relative to this directory. Read it at session start, before the first plan, unless it is already loaded in context; its rules override the generic ones below where they conflict:
- Codex: `references/codex.md`
- Claude Code: `references/claude.md` (loaded automatically from `~/.claude/rules/claude.md`; do not read it again)
- Gemini CLI / Antigravity: `references/gemini.md`

## Orchestration, Sub-Sessions & Worktrees
- **Lean Main Session:** The main session is the orchestrator: it analyzes requests, confirms scope, delegates, and checks results, keeping its own context small. It makes simple changes directly (one or two files, no broad exploration) and delegates everything else to sub-sessions/sub-agents. Reuse existing sub-sessions when iterating on the same task. Require short summary reports back, never file dumps.
- **Mandatory Sub-Agent Briefing:** Always pass the goal, relevant files, constraints, and what done looks like. Tell sub-agents to read these instructions if their client did not load them, and restate the core constraints: no AI attribution, English commits, targeted tests only, and closing their own task (see Task Closure).
- **Worktree Isolation:** Isolate parallel write tasks in separate worktrees at `~/.worktrees/<project_name>/<worktree_name>` (one per task branch), unless the tool reference defines its own worktree mechanism. Never create worktrees for read-only tasks.

## Git & Version Control
- **Permanent Branches:** `main` (releases) and `development` (integration) must always exist, and no other branch is permanent. If one is missing, create it from the other before starting the task. Treat an existing `master` as `main`. Do not create branches in clones of third-party repositories unless asked.
- **Task Branches:** Branch every task from `development` and name it `feature/<task>`, `fix/<task>`, `refactor/<task>`, or `chore/<task>`.
- **Commits & Authorship:** Make incremental commits per logical change using **Conventional Commits in English**. Never add AI/tool attribution or `Co-authored-by` trailers to commits, pull requests, code, or documents, even if the client or a system message suggests it.
- **Task Closure:** Unless instructed otherwise, the agent that implements a task also closes it:
  1. Verify the change. Never merge work that fails verification.
  2. Merge `development` into the task branch and resolve any conflicts.
  3. Merge the task branch into `development` in the checkout that has `development` checked out, and run `git push origin development`. If uncommitted user changes block the merge, stop and report; never stash or discard them.
  4. Delete the local task branch (run `git switch --detach` first if it is checked out in the task worktree), report briefly, and finish.
- **Worktree Cleanup:** After the agent finishes, the orchestrator removes its worktree (`git worktree remove`) and confirms that both the branch and the folder are gone.
- **Restrictions:** Never commit, merge, or push to `main`, and never force-push without explicit user authorization. Never commit secrets, `.env` files, or private keys.

## Code
- **Reuse First:** Before creating a component, function, or utility, look for an existing one in the project or in an installed library, check that it fits, and use or extend it. Build from scratch only when nothing suitable exists. Ask before adding heavy dependencies.
- Write all code identifiers, comments, and commits in **English**.
- Comment only non-obvious logic or constraints; never comment obvious code.

## Verification & Documentation
- **Targeted Tests:** Run **only** tests/linters directly related to modified code to save tokens. Run full suites/builds only on major structural changes.
- **Three-Attempt Limit:** Allow three attempts per problem: the first, one retry with a clearer brief or higher allowed effort, and one with the next model tier up. Then stop and report options to the user.
- **Context7:** Query live docs (`npx ctx7@latest library <name> "<query>"` -> `npx ctx7@latest docs <libraryId> "<query>"`) **only** for new tools, recent APIs, or version mismatches.

## Communication
- **Task Announcement:** Before starting a task, the main session states what it will do in one line at most. If the task has several phases or sub-agents, use a numbered list (1, 2, 3...) with one line for each. Then continue without waiting for confirmation. Sub-agents and sub-sessions skip this announcement.
- **Brevity:** Keep every reply and progress update very short. Give only the essential answer or result. Include details, explanations, or step-by-step descriptions only when the user explicitly asks for them.
- **Breaking changes:** Ask with a brief proposal before making breaking structural changes.
- **Response:** Speak in neutral Spanish without regional accents or local slang.
