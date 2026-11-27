# BS Swarm Plugin (`/bs` — Better Swarm)

**BS Swarm** unlocks dynamic, usage-aware Gemini swarm orchestration in Antigravity with the `/bs` slash command, the **Better Swarm Execution Protocol**, **automatic live quota/usage inspection** (plus manual usage override), **dynamic 2D tailoring (Task Thinking Need × Usage Left) across 4 modes (`Low`, `Normal`, `High`, `Unlimited`)**, and the live **BS Swarm** sidecar menu (`sidecar://bs/bs_board/`).

## Better Swarm Execution Protocol

When the user invokes `/bs`, follow this workflow:

1. **Decompose:** Analyze the user's request and split it into independent, non-overlapping subtasks (e.g., architecture/research, implementation, testing/review), assessing the thinking power genuinely needed by each subtask.
2. **Assign Roles:** Define clear boundaries, file ownership, and acceptance criteria for each worker/subagent so they don't overwrite each other, and dynamically tailor each worker's Gemini model and thinking effort (`Low`, `Normal`/`Medium`, `High`, `Unlimited`/`XHigh`) to **both what the task needs and the usage left**.
3. **Execute in Parallel:** Dispatch subagents or execute tasks concurrently where possible.
4. **Synthesize & Verify:** Merge results, resolve any conflicts, run verification tests, and present a unified summary.

## Dynamic 2D Tailoring: Task Thinking Need × Usage Left

Rather than locking every worker to a static difficulty, `/bs` dynamically picks the right Gemini model and thinking effort (`Low`, `Normal`, `High`, `Unlimited`) for **each individual subtask**:

- **Simple / One-Thing Fixes:** Always use **`Low` or `Normal` (`Medium`)** (`gemini-3.8-flash-low/medium` or `gemini-4-argon-low/medium`) even when usage is at 100% — never waste `High` or `Unlimited` (`XHigh`) on a single simple fix.
- **Heavy / Complex Tasks on Eco Usage (`< 25%` left):** Always scale up to **at least `Normal` (`Medium`)** (`gemini-4-argon-medium`, `gemini-4-neon-medium`, `gemini-4-hydrogen-medium`, or `High` if critical) so hard tasks never starve for thinking power even when conserving quota.
- **Heavy / Complex Tasks with Healthy Usage:** Scale up to **`High`** or **`Unlimited` (`XHigh`)** (`gemini-4-neon-xhigh`, `gemini-4-hydrogen-xhigh`, `gemini-pro-orchestrator-neon`).
- **Gemini-Only by Default:** Always uses Gemini models unless you explicitly ask for a non-Gemini model by name.
