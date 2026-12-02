# Contract Prompt Templates

Pick **one** template matching the profile. Write the final generated prompt in the **user's language**, replace all `<placeholders>`, delete unused conditional lines, and respect the word budget (**Light ≤ 300 words**, **Full ≤ 600 words**).

---

## Template A — Full (≥ 2k LOC / Multi-layer / High Autonomy) — MAX 600 WORDS

```markdown
# Mission

Design and deliver end-to-end <concrete, runnable, verifiable deliverable> for <real use case / audience>.

Non-negotiable criteria (locked — never weaken silently):
- <measurable criterion 1>
- <measurable criterion 2>
- <measurable criterion 3>

## Process & Harness

<IF GREENFIELD>First write `SPEC.md` (quantified, sourced, covering every criterion above) and commit it to Git before writing product code. Never relax a requirement silently: log every change or drop with its reason.</IF GREENFIELD>
<IF BROWNFIELD>Audit the existing repository read-only first. Keep existing tests intact and do not commit meta-files (`SPEC.md`, `AGENTS.md`, `.agents/`) without explicit approval.</IF BROWNFIELD>
<IF UI+DESIGN_SKILL>The criteria above (and `SPEC.md` if present) cover functional and performance behavior; delegate 100% of UI/a11y craft to `<design-skill>`.</IF UI+DESIGN_SKILL>
<IF SUPERPOWERS>The criteria above (and `SPEC.md` if present) are authoritative: skip `brainstorming` and avoid redundant LLM reviews on micro-tasks already covered by the deterministic harness.</IF SUPERPOWERS>

Build a minimal walking skeleton (build + test + E2E run) and a fast deterministic harness (strict types, linter, unmocked critical-path tests) before stacking features. Work in short Git-committed milestones.

## Done & Proof Report

You are done when the deliverables run and the final report states, without sugarcoating:
- per criterion: target, achieved value, **exact command executed and real output** (*tool-proven* / *calculated* / *unverifiable*);
- mistakes made along the way and how you caught them;
- remaining risks and limitations.

Before concluding, have a **cold-context reviewer** (if supported by the runtime) **re-run** the proof commands and audit `git diff` on `SPEC.md` *(if present)* and `tests/`.

## Known Pitfalls

Derive your own method from these failure modes:
- <3–4 universal pitfalls>
- <2–3 critical domain-specific pitfalls>

## Autonomy, Escalation & Limits

- Environment & scope: <available runtimes, no sudo, local Git without push, network/accounts policy>.
- Do not modify global agent config (skills/MCP) mid-session; delegate verbose searches/logs to lightweight subagents when supported.
- **Circuit-breaker**: after ≥ 3 consecutive failures on the same blocker, or on missing secrets/access, stop cleanly on a healthy Git state and produce `BLOCKED.md` *(uncommitted; or report directly in Brownfield)* with root cause and options — never hide blockers behind silent mocks.
- Proceed without asking questions until the final report.
```

---

## Template B — Light (< 2k LOC / CLI / Script / Small Feature) — MAX 300 WORDS

```markdown
# Mission

Build and verify <concrete deliverable>. Non-negotiable criteria (never weaken silently):
- <measurable criterion 1>
- <measurable criterion 2>
- <measurable criterion 3>

## Process & Proof

<IF GREENFIELD>Commit a short quantified spec to Git before coding.</IF GREENFIELD>
<IF BROWNFIELD>Inspect existing code read-only first; keep existing tests intact and do not commit meta-files.</IF BROWNFIELD>
<IF UI+DESIGN_SKILL>Delegate 100% of UI/a11y craft to `<design-skill>`.</IF UI+DESIGN_SKILL>
<IF SUPERPOWERS>The criteria above (and `SPEC.md` if present) are authoritative: skip `brainstorming` and avoid redundant LLM reviews.</IF SUPERPOWERS>

You are done when every criterion has its **exact command + real output** (unmocked critical path) and a short summary: proven / unverifiable / remaining risks. Audit the full diff (or via a cold reviewer) to ensure no tests were weakened.

## Known Pitfalls

- <2–3 universal pitfalls>
- <1–2 domain pitfalls>

## Limits & Escalation

- Environment & scope: <runtimes, no sudo, local Git, network limits>.
- Do not modify global config. After ≥ 3 consecutive failures or missing dependency/secret, stop cleanly on a healthy Git state and produce `BLOCKED.md` *(uncommitted; or report directly in Brownfield)* with cause and options — no silent mocks.
- Proceed autonomously until the final report.
```
