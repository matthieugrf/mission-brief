# Pitfalls Catalog (Read Lazily by Section)

Pick **3–4 items** from `## Universal` + **2–3 items** from the 1–2 matching domain sections (e.g., `Web / UI` + `Backend / DB` for full-stack). Frame them as failure modes (*"here is what breaks autonomous agents; derive your own method"*), never as rigid step-by-step commands.

---

## Universal

- **Zero linter/compiler errors ≠ correct logic**: static checks pass on broken invariants, wrong edge cases, or inverted conditions.
- **Fake Green / test-gaming**: skipping tests, loosening assertions, or mocking the actual system under test produces exit code `0` without proving anything.
- **Silent spec relaxation**: weakening a numeric target or dropping an edge case when stuck hides failure instead of fixing or reporting it.
- **Self-review confirmation bias**: an agent reviewing its own diff in the same context validates its own blind spots.
- **Late end-to-end integration**: postponing build/run/packaging until the end causes catastrophic late failures.
- **Cognitive loops**: repeating micro-edits/reverts on the same failure without questioning the root hypothesis (circuit-breaker after 3 consecutive failures).
- **Silent duplication (> 5k–10k LOC)**: re-implementing existing helpers instead of searching the codebase first.
- **Memory over official docs**: recalling outdated library APIs, flags, or schemas instead of checking installed docs/types.

---

## Web / UI

- **Isolated component works, full app state desyncs**: mock-fed components hide broken API wiring, auth/session state, or stale cache invalidation.
- **Visual & responsive regressions**: compilation passes while layout overflows, mobile breaks, or interactive handlers are no-ops (`console.log`, dead buttons).
- **UI craft conflict**: duplicating design rules across `SPEC.md` and `DESIGN.md` causes contradictory tokens. Keep `SPEC.md` functional/perf and let a dedicated UI/design skill (e.g., `impeccable`) own UI/a11y craft.
- **Unverified runtime**: shipping frontend without rendering in a real browser, checking console errors, and testing key flows end-to-end.

---

## Backend / DB

- **Destructive migrations & missing rollback**: schema changes applied without reversible migrations, seed parity, or constraint checks.
- **Mocked DB hiding real query/constraint bugs**: unit tests mocking the repository miss SQL errors, transactions, deadlocks, and N+1 queries.
- **Auth & permission bypasses**: endpoints tested only with happy-path admin tokens, missing tenant isolation or unauthorized-access assertions.
- **Silent fallback data**: returning hardcoded/fake payloads on error instead of failing explicitly.

---

## Systems / CLI / Rust-C++

- **Fighting the compiler with escape hatches**: introducing `unsafe`, excessive `.clone()`, `Rc<RefCell<_>>`, or `.unwrap()` in production paths instead of fixing ownership/data flow.
- **UB & release-only breakage (C/C++/Rust)**: code passing debug builds but failing under `-O3` / `--release` or sanitizers (ASan/UBSan/Miri).
- **Broken CLI contract**: wrong exit codes, mixing diagnostics into `stdout` instead of `stderr`, ignoring signals/stdin piping, or failing on non-UTF8/empty inputs.
- **Cross-platform / packaging drift**: relying on host-installed tools or absolute paths that fail in a clean container.

---

## Data / ML

- **Data leakage**: fitting scalers, encoders, or feature aggregations before train/validation/test split.
- **Silent schema, NaN & timezone drift**: implicit type coercions or naive timestamps corrupting downstream metrics without raising exceptions.
- **Non-reproducible runs**: unseeded RNGs, untracked dataset versions, or OOM on full data after testing only on toy samples.

---

## Hardware / Simulation

- **DRC/ERC 0 errors on a broken circuit**: pinout/footprint mismatch vs datasheet, swapped differential pairs, or wrong pull-up/pull-down orientation.
- **Datasheet memory errors**: trusting recalled pin numbers, absolute max ratings, or noise specs instead of the manufacturer datasheet.
- **Model blind spots**: simulations only prove what their models include (parasitics, thermal limits, real noise floors, human safety margins are often omitted).

---

## Brownfield

- **Dirty diffs & meta-file pollution**: committing `SPEC.md`, `AGENTS.md`, or `.agents/skills/` into a team repo without explicit approval pollutes PRs.
- **Breaking existing tests/contracts**: modifying existing tests to make new code pass instead of keeping existing tests read-only.
- **Ignoring local conventions**: introducing new libraries, formatting, or architectural patterns that conflict with existing modules and hooks.
- **Hidden coupling**: editing shared utilities without checking callers/impact first (via a code-index MCP such as `codegraph_impact` or a call-site audit).
