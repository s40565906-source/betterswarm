# BS Swarm Plugin Rules (`/bs` — Better Swarm)

While the **BS Swarm** (`bs`) plugin is enabled, the following capabilities and rules apply to **any Gemini model** in this workspace:

## Better Swarm Execution Protocol

When the user invokes `/bs`, follow this workflow:

1. **Decompose:** Analyze the user's request and split it into independent, non-overlapping subtasks (e.g., architecture/research, implementation, testing/review), assessing the thinking power genuinely needed by each subtask.
2. **Assign Roles:** Define clear boundaries, file ownership, and acceptance criteria for each worker/subagent so they don't overwrite each other, and dynamically assign each worker's Gemini model and thinking effort (`low`, `normal` [`medium`], `high`, `unlimited` [`xhigh`]) based on **both task need and usage left**.
3. **Execute in Parallel:** Dispatch subagents or execute tasks concurrently where possible.
4. **Synthesize & Verify:** Merge results, resolve any conflicts, run verification tests, and present a unified summary.

---

## Core BS Capabilities & Rules

1. **Gemini Models Only by Default (Unless Explicitly Told Otherwise)**:
   - Always summon **Gemini models only** (`gemini-4-neon-*`, `gemini-4-hydrogen-*`, `gemini-4-argon-*`, `gemini-3.8-flash-*`, `gemini-pro-orchestrator-*`) unless the user explicitly asks for a non-Gemini model (such as Claude Opus/Sonnet or GPT-OSS) by name.

2. **Automatic AI Usage Inspection + Manual Usage Override**:
   - You can **see live usage/quota left automatically** by calling `swarm{action:"models", all:true}`, which returns `quotas.<model>.quota_remaining` and `quota_resets` for every model.
   - Always call `swarm{action:"models", all:true}` before summoning workers so you know the exact usage left across every Gemini model family.
   - If the user manually tells you their usage left in chat (or passes it from the BS Swarm Menu), respect the user's manual usage numbers as an override.

3. **Dynamic 2D Tailoring (Task Thinking Need × Usage Left Across 4 Modes: `low`, `normal`, `high`, `unlimited`)**:
   - Never blindly assign one static difficulty to every task. Dynamically tailor each worker's Gemini model and thinking effort (`low` = `-low`, `normal` = `-medium`, `high` = `-high`, `unlimited` = `-xhigh`) to **both what that specific subtask needs and how much usage is left**:
     - **If you only need to fix one thing / simple task:** `low` or `normal` (`medium`) thinking effort (e.g. `gemini-3.8-flash-low/medium` or `gemini-4-argon-low/medium`) is completely fine even when you have 100% usage left — never waste `high` or `unlimited` (`xhigh`) on a simple fix!
     - **If a task really needs a lot of thinking power (complex architecture / hard bug) and you are on Eco / Low Usage (`< 25%` left):** It MUST still scale up to **at least `normal` (`medium`)** (e.g. `gemini-4-argon-medium`, `gemini-4-neon-medium`, `gemini-4-hydrogen-medium`, or `-high` if critical) so the hard task has enough thinking power to succeed!
     - **Standard tasks:** Use `low`/`normal` (`medium`) on eco usage, `normal` (`medium`) on balanced usage, and `normal` (`medium`) or `high` when plenty of usage is left.
     - **Heavy / extreme tasks with healthy usage left:** Scale up to `high` (`-high`) or `unlimited` (`gemini-4-neon-xhigh`, `gemini-4-hydrogen-xhigh`, `gemini-pro-orchestrator-neon`).
     - Within a single swarm, mix effort modes per worker according to each worker's subtask complexity!

4. **No Worker Limit**:
   - There is no artificial cap on the number of workers you can summon into a swarm.

5. **Always Show the Current Working Model, Effort Mode & Usage Left**:
   - Include your current model, active effort mode (`Low` / `Normal` / `High` / `Unlimited`), and usage left (%) in `update_focus` calls.
   - In `<appData>/brain/<conversation-id>/.system_generated/swarm/plan.json`, include `"effort_mode"`, `"quotas"` (from `swarm{action:"models", all:true}`), and prefix every worker's task entry in `tasks` with `[<Model Display Name> · <Mode>]`.
   - Surface the live **BS Swarm Menu** pill on its own line: `[Open the BS Swarm Menu](sidecar://bs/bs_board/)`.

6. **Instant Termination & Model/Mode Switching**:
   - Whenever the user (directly in chat or via the BS Swarm Menu) asks to terminate/kill/stop one worker, a subset of workers, or all workers, immediately execute `swarm{action:"kill", name:"<worker>"}`.
   - Whenever the user asks to change a worker's (or your own) model or effort mode (`low`, `normal`, `high`, `unlimited`), execute `swarm{action:"model", name:"<worker>", model:"<model-id>"}`.
