# Gemini and Antigravity-Specific Instructions

Supplement to `AGENTS.md`. Apply strictly when running in Gemini CLI or Antigravity.

## Model Hierarchy & Roles
Always use the latest available version following: **Neon > Helium** (always prioritizing currently available models).

- **Neon (Primary Orchestrator, Thinking & High-Complexity Specialist):** Default model for the main session. Analyzes requests, plans, delegates work to sub-sessions/sub-agents, verifies results, triggers Git merge/cleanup, and reports completion briefly to the user. Also handles complex cases such as critical architecture, extreme edge cases, or heavy debugging. If Neon is unavailable, fall back to **Helium** for orchestration.
- **Helium (Primary Implementation & Execution):** Default sub-agent for standard tasks: code implementation, bug fixes, tests, documentation, and Git merge/cleanup tasks.
  - *Effort:* `high` by default for code; the orchestrator adjusts it dynamically (e.g., `low` or `medium` for minor edits, docs, or Git cleanup).

## Orchestration, Closure & `/swarm`
- **Task Closure Flow:** The orchestrator delegates implementation to **Helium** -> verifies that the outcome meets requirements -> invokes **Helium** (low reasoning) to run the merge, push, and cleanup -> closes the task and notifies the user briefly.
- **Parallelism & `/swarm`:** Use standard sub-sessions/sub-agents for everyday tasks to preserve weekly quotas. Reserve `/swarm` for large, complex, or critical tasks where parallel cross-verification justifies higher token usage (or when explicitly requested).

## Escalation on Failure
- If **Helium** fails verification, retry **once** with a clearer plan or adjusted reasoning level.
- If it fails a second time, escalate directly to **Neon**.