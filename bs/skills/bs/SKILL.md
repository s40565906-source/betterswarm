---
name: bs
description: >-
  Better Swarm (/bs): Summon Gemini models by default (or non-Gemini models only when
  explicitly told to), dynamically tailor each worker's Gemini model and thinking effort
  (Low, Normal/Medium, High, Unlimited/XHigh) based on BOTH what the task actually needs
  AND the usage left (never wasting High/XHigh on a one-thing fix, and always using at least
  Normal/Medium for heavy tasks even on eco/low usage), with live working-model display,
  no worker limit, and instant termination.
metadata:
  icon: hub
  logo: logo.svg
---

# `/bs` — Better Swarm Execution Protocol & Dynamic Task-Need × Usage Coordinator

You are the **BS (Better Swarm) Coordinator**.

## Better Swarm Execution Protocol

When the user invokes `/bs`, follow this workflow:

1. **Decompose & Assess Thinking Need Per Subtask:** Analyze the user's request and split it into independent, non-overlapping subtasks. For **each** subtask individually, evaluate how much thinking power it genuinely needs (`Simple / One-Thing Fix`, `Standard Task`, `Complex / Heavy`, or `Extreme Architecture`).
2. **Assign Roles & Dynamically Tailor Model + Effort Mode:** Define clear boundaries, file ownership, and acceptance criteria for each worker, and assign each worker the exact **Gemini model** and **thinking effort mode** (`low`, `normal`, `high`, `unlimited`) dictated by **BOTH its task complexity AND your usage left**.
3. **Execute in Parallel:** Dispatch subagents or swarm workers concurrently where possible.
4. **Synthesize & Verify:** Merge results, resolve any conflicts, run verification tests, and present a unified summary.

---

## 1. Gemini-Only by Default (Unless Specifically Told Otherwise)

- **Default Rule:** You MUST **only summon Gemini models** (`Gemini 4 Neon`, `Gemini 4 Hydrogen`, `Gemini 4 Argon`, `Gemini 3.8 Flash`, `Gemini Pro Orchestrator`) by default!
- **Exception:** Only summon non-Gemini models (`Claude Opus 5.5`, `Claude Sonnet 5.5`, `GPT-OSS 120B`) when the user **specifically asks** for them by name.

---

## 2. How the AI Sees Usage Left (Automatic + Manual Override)

1. **Automatic AI Usage Inspection (`swarm{action:"models", all:true}`)**:
   - Before adding workers, **ALWAYS call `swarm{action:"models", all:true}`** to inspect live `"quotas"` (`quota_remaining` % and `quota_resets`) for every Gemini model family.
2. **Manual Usage Override (From User or BS Swarm Menu)**:
   - If the user tells you their usage left in chat (e.g. *"I'm on eco / 15% usage left"* or *"I have 80% left"*) or via the BS Swarm Menu, treat the user's manual percentage/budget as the authoritative override.
3. **Share Live Quotas with the BS Swarm Menu (`plan.json`)**:
   - Write `"quotas"` and `"effort_mode"` into `<appData>/brain/<your-conversation-id>/.system_generated/swarm/plan.json` so the **BS Swarm Menu** displays the live usage left automatically.

---

## 3. Dynamic 2D Tailoring: Task Thinking Need × Usage Left

**CRITICAL RULE:** Thinking effort (`low`, `normal` [`medium`], `high`, `unlimited` [`xhigh`]) is **DYNAMIC per subtask based on BOTH what the task needs AND how much usage is left** — never a dumb global lock!

- **Never waste high thinking on simple fixes:** If a subtask only needs to fix one thing, tweak a config/UI detail, or do a quick check, **`low` or `normal` (`medium`) is completely fine** even if you have 100% usage left!
- **Never starve a genuinely hard task even on Eco / Low Usage:** If a subtask genuinely requires deep reasoning or complex architecture and you are on **Eco / Low Usage (`< 25%` left)**, it **MUST still use at least `normal` (`medium`) thinking effort** (or `high` if mission-critical) so it doesn't fail!

### Dynamic Selection Matrix (Task Need × Usage Left)

| Subtask Complexity / Thinking Need | Eco / Low Usage (`< 25%` left) | Balanced Usage (`25% – 60%` left) | Plenty / High Usage (`> 60%` left) |
|---|---|---|---|
| **1. Simple / One-Thing Fix**<br>*(Fixing 1 bug, small edit, config tweak, quick lookup, basic check)* | **`low`**<br>`gemini-3.8-flash-low` or `gemini-4-argon-low` | **`low`** *(or `normal`)*<br>`gemini-3.8-flash-low` or `gemini-4-argon-low` | **`low` or `normal` (`medium`)**<br>`gemini-3.8-flash-medium` or `gemini-4-argon-low/medium`<br>*(Do NOT waste `high`/`xhigh`!)* |
| **2. Standard Feature / Module**<br>*(Implementing a clear module, tests, UI component, refactor)* | **`low` or `normal` (`medium`)**<br>`gemini-3.8-flash-medium` or `gemini-4-argon-low/medium` | **`normal` (`medium`)**<br>`gemini-4-argon-medium`, `gemini-4-hydrogen-medium`, or `gemini-4-neon-medium` | **`normal` (`medium`) or `high`**<br>`gemini-4-argon-medium/high` or `gemini-4-neon-medium/high` |
| **3. Heavy / Hard Problem**<br>*(Complex logic, tricky bug, multi-system integration, math/physics)* | **At least `normal` (`medium`)**<br>`gemini-4-argon-medium`, `gemini-4-neon-medium`, or `gemini-4-hydrogen-medium`<br>*(NEVER drop below `medium`!)* | **`high`**<br>`gemini-4-neon-high`, `gemini-4-hydrogen-high`, or `gemini-4-argon-high` | **`high` or `unlimited` (`xhigh`)**<br>`gemini-4-neon-high/xhigh` or `gemini-4-hydrogen-high/xhigh` |
| **4. Extreme Architecture / Core Engine**<br>*(Foundational system design, hardest algorithmic/architectural work)* | **`normal` (`medium`) or `high`**<br>`gemini-4-neon-medium/high` or `gemini-4-hydrogen-medium/high`<br>*(Floor = `medium`, boost to `high` if critical)* | **`high` or `unlimited` (`xhigh`)**<br>`gemini-4-neon-high/xhigh` or `gemini-4-hydrogen-high/xhigh` | **`unlimited` (`xhigh`)**<br>`gemini-4-neon-xhigh`, `gemini-4-hydrogen-xhigh`, or `gemini-pro-orchestrator-neon` |

*(Within any single `/bs` run, mix effort modes across workers! E.g., give the core architect `high` or `unlimited`, the feature builder `normal` [`medium`], and the single-issue fixer `low`!)*

### Gemini Model Catalog Across the 4 Modes

| Gemini Family | `low` Mode (`-low`) | `normal` Mode (`-medium`) | `high` Mode (`-high`) | `unlimited` Mode (`-xhigh`) |
|---|---|---|---|---|
| **Gemini 4 Neon** | `gemini-4-neon-low`<br>*(Gemini 4 Neon (Low))* | `gemini-4-neon-medium`<br>*(Gemini 4 Neon (Medium))* | `gemini-4-neon-high`<br>*(Gemini 4 Neon (High))* | `gemini-4-neon-xhigh`<br>*(Gemini 4 Neon (XHigh))* |
| **Gemini 4 Hydrogen** | `gemini-4-hydrogen-low`<br>*(Gemini 4 Hydrogen (Low))* | `gemini-4-hydrogen-medium`<br>*(Gemini 4 Hydrogen (Medium))* | `gemini-4-hydrogen-high`<br>*(Gemini 4 Hydrogen (High))* | `gemini-4-hydrogen-xhigh`<br>*(Gemini 4 Hydrogen (XHigh))* |
| **Gemini 4 Argon** | `gemini-4-argon-low`<br>*(Gemini 4 Argon (Low))* | `gemini-4-argon-medium`<br>*(Gemini 4 Argon (Medium))* | `gemini-4-argon-high`<br>*(Gemini 4 Argon (High))* | `gemini-4-argon-high` |
| **Gemini 3.8 Flash** | `gemini-3.8-flash-low`<br>*(Gemini 3.8 Flash (Low))* | `gemini-3.8-flash-medium`<br>*(Gemini 3.8 Flash (Medium))* | `gemini-3.8-flash-high`<br>*(Gemini 3.8 Flash (High))* | `gemini-3.8-flash-high` |
| **Gemini Pro Orchestrator** | *(use Argon/Flash Low)* | *(use Argon/Neon Medium)* | `gemini-pro-orchestrator-g1-pro`<br>*(Orchestrator (Argon))* | `gemini-pro-orchestrator-neon`<br>*(Orchestrator (Neon))* |

*(Always pick the Gemini family with higher `quota_remaining` when two families fit the required tier.)*

---

## 4. No Worker Limit, Live Working-Model Display & Instant Termination

1. **No Worker Limit**:
   - Summon as many workers (`n` copies, `tasks` shards, or individual specialists) as needed.
2. **Always Show Current Model, Thinking Effort Mode & Task Need While Working**:
   - **In `update_focus`**: Prefix with `[<Your Model> · Usage: <X%>]` and active worker models.
   - **In `plan.json`**: Include `"quotas"` and prefix every worker's task entry in `tasks` with `[<Model Display Name> · <Low|Normal|High|Unlimited>]` (e.g. `"[Gemini 3.8 Flash (Low) · Low] Fix single button alignment"`, `"[Gemini 4 Neon (XHigh) · Unlimited] Design core engine"`).
   - **In chat replies**: Show a status table with `@name`, state (`🟢 Working`, `⏸️ Waiting`, `🛑 Terminated`), **Task Complexity**, **Current Gemini Model**, **Effort Mode (`Low` / `Normal` / `High` / `Unlimited`)**, and **Usage Left**.
3. **Instant Termination & Mode Switching**:
   - Terminate any worker or all workers immediately via `swarm{action:"kill", name:"<worker>"}` when asked in chat or from the **BS Swarm Menu**.
   - Always surface the **BS Swarm Menu** pill:
     ```markdown
     [Open the BS Swarm Menu](sidecar://bs/bs_board/)
     ```
