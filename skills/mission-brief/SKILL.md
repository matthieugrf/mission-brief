---
name: mission-brief
description: >-
  Prepares and launches an autonomous AI-led software project (greenfield or
  brownfield, any stack) with 1 human gate. Runs a fast intake, optional
  lightweight domain research, pre-flight project-scoped setup, and outputs a
  tight Contract Prompt (Git-locked spec, proof matrix, domain pitfalls,
  escalation protocol) plus a tool-specific launch card (Antigravity, Claude
  Code + superpowers, Codex, Cursor, or any agent runtime) optimized for prompt
  caching and low token cost.
license: MIT
metadata:
  author: matthieugrf
  version: "1.0.0"
---

# Mission Brief — AI Project Lead Kickoff

Prepare a high-autonomy, token-lean **Contract Prompt** and pre-flight setup before writing any product code. Govern by **constraints, proof contracts, and known failure modes** — never rigid step-by-step micro-management.

Do **not** reinvent workflow or design skills (e.g., `superpowers`, `impeccable`); sit upstream of them and prevent double ceremony. Always write the generated Contract Prompt in the **user's language**.

## Step 1 — Fast Intake (1 single block)

Determine the profile (`Light` < 2k LOC vs `Full` ≥ 2k LOC; `Greenfield` vs `Brownfield`; `Prototype` vs `Prod`) and gather only what cannot be inferred from the repo.

- **If the user's goal is clear:** ask all missing items in **one single concise block** (max 5 bullets, with defaults pre-filled so the user can just reply "ok"):
  1. **Deliverables & non-negotiable criteria** (what must exist/run, measurable floor).
  2. **Context & repo mode** (greenfield vs existing brownfield repo; prototype vs prod).
  3. **Target execution tool** (Antigravity, Claude Code + optional `superpowers`, Codex, Cursor, or other) and whether stack is fixed or open.
  4. **Hard limits** (available runtimes, no `sudo`, network/secrets policy, Git local vs push).
- **If the idea is still vague:** run a short one-by-one interview (max 4 questions) before proceeding.
- **Brownfield rule:** inspect the existing repo read-only first (via a code-index MCP such as `codegraph_explore` if available, or targeted file reads) before asking questions the codebase already answers.

## Step 2 — Domain Reconnaissance (Full profile only)

Skip this step on **Light** projects.

On **Full** projects, run isolated research using the **runtime's lightweight model** (`flash` on Antigravity, `haiku` on Claude Code, `mini`/low-effort on Codex — or 2 targeted web searches directly if subagents are unavailable) to return (< 350 words):
1. **2–4 critical domain-specific failure modes** (where naïve implementations fail silently).
2. **Best-fit stack, deterministic harness tools** (strict linter/typechecker, architecture fitness linter, fast E2E runner), and **relevant project-scoped skills** (e.g., via `skills.sh` / `find-skills`).

## Step 3 — Generate Contract Prompt & Launch Card (Single Human Gate)

Load references **lazily by section only** — never read entire reference files when targeted sections suffice:
- Read `## Universal` + **1–2 matching domain sections** (e.g., `Web / UI` + `Backend / DB` for full-stack, plus `## Brownfield` if applicable) from [references/pitfalls-catalog.md](references/pitfalls-catalog.md).
- Read **1 matching tool section** + `## Prompt Caching` from [references/launch-matrix.md](references/launch-matrix.md).
- Read **1 matching template** (`Light` ≤ 300 words OR `Full` ≤ 600 words) from [templates/contract-prompt.md](templates/contract-prompt.md).

Present to the user for their **single approval**:
1. **Proposed Pre-flight actions** (Full/Greenfield only): exact project-scoped skills to install into `.agents/skills/` (never global), minimal `AGENTS.md` (≤ 100 lines), and code-index initialization (e.g., `codegraph init -i`, only if installed and the repo benefits). In **Brownfield**, default to zero meta-files committed unless explicitly approved.
2. **The tailored Contract Prompt** (in the user's language; strictly ≤ 300 words Light / ≤ 600 words Full):
   - Locks non-negotiable criteria **at Gate 1** unconditionally (no silent relaxation, Greenfield or Brownfield); commits `SPEC.md` before code in Greenfield.
   - Requires exact command + real output per criterion in the proof matrix (no mock-only Fake Green) and an independent cold-context reviewer re-running checks + auditing `git diff` on `SPEC.md` (if present) and `tests/`.
   - Includes `BLOCKED.md` escalation protocol (uncommitted, or direct report in Brownfield) on ≥ 3 consecutive failures, missing secrets, or blocked network.
   - Prevents tool collisions (both Light & Full): if `superpowers` is active, skip redundant `brainstorming` (Gate 1 criteria + `SPEC.md` if present are authoritative) and avoid double reviewers; if a dedicated UI/design skill (e.g., `impeccable`) is active, scope criteria/`SPEC.md` to functional/perf and delegate all UI/a11y craft to it.
3. **A 4-line Launch Card**: exact tool/command, fixed model + effort, caching rule, and instruction to start in a fresh session.

## Step 4 — Pre-flight Bootstrap (Before Execution Session)

**Never** instruct the autonomous execution session to install skills, mutate `AGENTS.md`, or change MCP/effort mid-run — that invalidates prompt caching (~10× input cost) and leaves newly installed skills unloaded until restart.

Once the user approves Gate 1:
1. Run approved pre-flight setup **now** (install selected skills strictly inside project `.agents/skills/`, write minimal `AGENTS.md` if Greenfield, initialize code index if applicable and installed).
2. Hand off the finalized **Contract Prompt** + **Launch Card** so the user starts execution in a **fresh session** with a 100% stable prefix cache from turn 1.
