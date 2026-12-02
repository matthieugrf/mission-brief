# mission-brief

A lightweight, multi-agent skill for launching **high-autonomy AI-led software projects** (greenfield or brownfield, any stack) with **one human gate**, minimal token overhead, and prompt-cache discipline.

Works with **Google Antigravity**, **Claude Code** (including `obra/superpowers`), **OpenAI Codex**, **Cursor**, and any agent supporting the `.agents/skills/` standard.

---

## Why

Most AI project frameworks fail in one of two ways:
- **Too loose** (*vibe coding*): the agent silently weakens requirements, fakes green tests with mocks, or drifts at 10k LOC.
- **Too rigid** (heavy multi-file ceremony): burns 3–5× more tokens on boilerplate, invalidates prompt caching mid-session, or collides with existing skills (`superpowers`, `impeccable`).

`mission-brief` takes a different approach: **govern by constraints, proof contracts, and known failure modes** — not step-by-step micro-management.

---

## How It Works (2-Session Split, 1 Human Gate)

```text
[Session 0 — Pre-flight (with mission-brief)]
  1. Fast intake in 1 block (Light < 2k LOC vs Full ≥ 2k LOC; Greenfield vs Brownfield)
  2. (Full only) Isolated lightweight-model research → domain pitfalls + best-fit harness/skills
  3. SINGLE HUMAN GATE → review Contract Prompt + approved project-scoped setup
  4. Pre-flight bootstrap NOW (.agents/skills/, minimal AGENTS.md, code index)
         │
         ▼  Open a fresh session (100% stable prefix cache from turn 1)
[Session 1 — Autonomous Execution]
  1. Commit quantified SPEC.md to Git before code (never relax silently)
  2. Walking skeleton + deterministic Day-0 harness (0-token backpressure)
  3. Cold-context reviewer re-runs proof commands + audits git diff on SPEC.md & tests/
  4. Honest Proof Report (or clean BLOCKED.md on circuit-breaker)
```

---

## Install

### Via `skills` CLI (`skills.sh`)
```bash
npx skills add matthieugrf/mission-brief
```

### Manual
Copy [`skills/mission-brief/`](skills/mission-brief/) into `~/.agents/skills/mission-brief/` (global) or `<your-repo>/.agents/skills/mission-brief/` (project-scoped).

---

## Structure & Token Budget

| File | Role | Size |
| :--- | :--- | :---: |
| [`SKILL.md`](skills/mission-brief/SKILL.md) | Main orchestrator (progressive disclosure, lazy section reads) | ~1 350 tokens (~130t frontmatter) |
| [`references/pitfalls-catalog.md`](skills/mission-brief/references/pitfalls-catalog.md) | Failure modes: Universal + Web/UI, Backend/DB, Systems/CLI, Data/ML, Hardware, Brownfield | Read 1–2 sections only |
| [`references/launch-matrix.md`](skills/mission-brief/references/launch-matrix.md) | Routing & caching rules: Antigravity, Claude Code (`+superpowers`), Codex, Generic/Cursor | Read 1 section + Caching |
| [`templates/contract-prompt.md`](skills/mission-brief/templates/contract-prompt.md) | Full (≤ 600 words) & Light (≤ 300 words) Contract Prompt templates | Pick 1 template |

---

## Key Safeguards Built In

- **Anti-goalpost-moving**: non-negotiable criteria are locked at Gate 1 and committed in Git before product code.
- **Anti-Fake-Green**: every criterion requires the **exact command + real output** (no mock-only critical path), re-executed by a cold-context reviewer who audits `git diff` on `SPEC.md` and `tests/`.
- **Zero prompt-cache sabotage**: skills, `AGENTS.md`, and code index are installed during Pre-flight *before* opening the execution session — never mutated mid-run.
- **Zero global pollution**: dynamically discovered skills are always scoped to `<project>/.agents/skills/`.
- **Clean escalation (`BLOCKED.md`)**: after ≥ 3 consecutive failures or missing secrets/network, the agent halts cleanly on a healthy Git state instead of masking blockers with silent stubs.
- **No tool collisions**: integrates cleanly upstream of `superpowers` (skips duplicate brainstorming/reviews) and dedicated UI skills like `impeccable`.

---

## Usage

In a new project (or brownfield repo), simply ask your agent:

> "Use `mission-brief` to prepare the launch of `<your project>`."

It outputs the tailored Contract Prompt (in your language) + a 4-line Launch Card ready to paste into a fresh autonomous session.

## License

[MIT](LICENSE)
