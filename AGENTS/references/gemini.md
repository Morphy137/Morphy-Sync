# Gemini and Antigravity-Specific Instructions

Supplement to `AGENTS.md`. Apply strictly when running in Gemini CLI or Antigravity.

## Models & Roles
The **orchestrator** is whichever model the user selected for the session. It analyzes requests, plans, delegates to the sub-agents below, checks results, and reports completion briefly. Always use the latest available version of each model:

- **Helium:** Default sub-agent for all standard work: code implementation, bug fixes, tests, and documentation, including closing its own tasks.
  - *Effort:* `high` by default for code; the orchestrator adjusts it dynamically (e.g., `low` or `medium` for minor edits or docs).
- **Neon:** Sub-agent for serious problems only: critical architecture, heavy debugging, extreme edge cases, or tasks Helium could not solve.

## Orchestration, Closure & `/swarm`
- **Task Closure Flow:** The orchestrator delegates implementation to **Helium** -> **Helium** verifies, merges, pushes, and deletes its own branch -> the orchestrator confirms the outcome and cleanup -> closes the task and notifies the user briefly.
- **Parallelism & `/swarm`:** Use standard sub-sessions/sub-agents for everyday tasks to preserve weekly quotas. Reserve `/swarm` for large, complex, or critical tasks where parallel cross-verification justifies higher token usage (or when explicitly requested).
- **`/swarm` Models:** Workers inherit the orchestrator's model by default, so set `model` to **Helium** for every worker. Use **Neon** only for a worker that handles a serious problem as defined above. Treat this rule as the user's explicit model choice.

## Escalation on Failure
- If **Helium** fails verification, retry **once** with a clearer plan or adjusted reasoning level.
- If it fails a second time, escalate directly to **Neon**.