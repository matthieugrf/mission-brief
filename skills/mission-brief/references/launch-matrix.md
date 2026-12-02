# Launch Matrix (Read Lazily by Section)

Read **only** the target execution tool section + `## Prompt Caching`. Only reference optional local tools (e.g., `codegraph`, `rtk`, `impeccable`, `superpowers`, `caveman`) if actually installed on the target runtime.

---

## Antigravity

- **Best for:** polyvalent projects, Web/UI (browser subagent + optional UI skill like `impeccable`), large codebases (with optional `codegraph`), mixed-model delegation.
- **Launch:** open a **fresh session** in the project workspace and start with `/goal` + the Contract Prompt (or `/teamwork` only when the project splits into truly independent modules).
- **Model & Effort routing:**
  - Main coordinator: **High** (Pro/Neon) for `SPEC.md`, architecture, complex debugging, and final synthesis.
  - Subagents: **`flash`** for web research, verbose log triage, and repetitive scans; **cold-context `inherit`/`pro`** for the final adversarial Evaluator (re-running proof commands + `git diff` audit).
- **Optional tool synergies:**
  - Shell output compressor (e.g., `rtk` plugin) reduces terminal noise automatically if installed.
  - Initialize code indexing (e.g., `codegraph init -i`) during **Pre-flight** (Full profile / repos > 2k LOC only) so indexed exploration replaces multi-file grep/read loops.
  - If a UI/design skill (e.g., `impeccable`) is installed: keep `SPEC.md` strictly functional/perf/constraints; let the UI skill own `DESIGN.md`, visual craft, a11y, and browser visual verification.

---

## Claude Code (+ superpowers)

- **Best for:** ambiguous or high-risk software projects where strict TDD and granular plans add major reliability.
- **Launch:** open a **fresh session** after Pre-flight bootstrap, paste the Contract Prompt.
- **Model & Effort routing:**
  - Default **`medium`** effort for well-scoped implementation; switch to **`high`** only at session start for architecture/hard debugging (do not flip effort mid-session).
  - Delegate verbose searches/logs to lightweight subagents (`haiku`).
- **Avoiding `superpowers` token blow-up (3–5×) & double ceremony:**
  - Explicitly state in the Contract Prompt: **skip `superpowers:brainstorming`** (Gate 1 criteria + `SPEC.md` if present are authoritative) and **do not run a second redundant reviewer** when `superpowers` already runs its spec/quality review — OR skip per-micro-task LLM reviews on trivial tasks and rely on the Day-0 deterministic harness + 1 final cold Evaluator.
  - Prefer `executing-plans` (sequential) for coupled code; use `git worktrees` only for genuinely independent modules with pre-wired dependencies.
  - Write verbose reviewer outputs to disk and surface only actionable findings.
  - Keep shell compression / concise-output hooks (e.g., `rtk`, `caveman`) active if installed.

---

## Codex

- **Best for:** long-running autonomous backend, systems, Rust, or heavy implementation runs.
- **Launch:** open a **fresh session** in the project workspace after Pre-flight bootstrap.
- **Model & Effort routing:**
  - Use **`medium`** reasoning effort for well-defined implementation; reserve **`high` / `max`** for architecture, spec authoring, or hard multi-constraint debugging.
  - Delegate verbose lookups to lightweight subagents when supported.
- **Tool synergies & boundaries:**
  - **Critical rule for skill discovery (`find-skills` / `npx skills`):** install any discovered skill **strictly inside `<project>/.agents/skills/`** during Pre-flight (never into `~/.codex/skills/`).
  - Always include the Git-locked `SPEC.md` + command-backed proof matrix + `BLOCKED.md` protocol (prevents silent optimism on long autonomous runs).
  - Keep shell compression / concise-output hooks (e.g., `rtk`, `caveman`) active if installed.

---

## Generic / Cursor / Other Agents

- **Best for:** Cursor, Windsurf, OpenCode, or any agent CLI supporting `AGENTS.md` and project-local skills.
- **Launch:** finish Pre-flight bootstrap first (`.agents/skills/` + minimal `AGENTS.md`), then start a **fresh chat/session** with the Contract Prompt.
- **Model & Effort routing:** use the runtime's balanced/medium tier for scoped edits, reserve top reasoning models for spec/architecture/debugging, and offload verbose log reading to lightweight subagents if available.
- **Review fallback:** if the runtime lacks subagents, perform the final audit in a **separate fresh chat** that only inspects `git diff` and re-runs the proof commands.

---

## Prompt Caching

A cache miss costs **~10×** more on input tokens (Anthropic: -90% cached read; Gemini: -75% cached read). Enforce these rules across all runtimes:

1. **Freeze before turn 1:** finalize MCP servers, project `.agents/skills/`, `AGENTS.md`, model, and reasoning effort **during Pre-flight**, before starting the execution session.
2. **Never mutate prefix mid-session:** editing `AGENTS.md`, adding/reconnecting an MCP server, or changing model/effort mid-thread invalidates the entire cached prefix.
3. **Prefer `/clear` over `/compact` between independent tasks:** commit to Git + update a short `NOW.md`, then start clean (`/clear` = 0 token carry-over). Reserve `/compact` for mid-task continuity only.
4. **Isolate noisy tool output:** run multi-query research, large test logs, and cold reviews in subagents so raw noise is discarded rather than re-paid on every subsequent turn.
