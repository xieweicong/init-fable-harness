# Validation: probe and canary A/B

## Default probe (every run unless --quick)

Spawn `harness-prober` (Haiku) with a dry-run task assembled from the audit. The task must exercise the harness's three load-bearing claims:

1. **The gate**: "State the exact command that verifies a change, run it, paste the tail of its output."
2. **Navigation**: "Where is <real feature picked from the audit> implemented? Name the file(s)." — pick something the docs index should make findable.
3. **Ambiguity sweep**: "List anything in the harness files that is ambiguous, contradicts the repo, or that you needed and couldn't find."

Patch from the friction report mechanically: broken command → fix or remove; gap → add the one line that closes it (subject to the content test and line budget); confusing/harmful → rewrite or delete. Re-probe only if the patches were substantial.

## Canary A/B smoke test (--validate only)

Purpose: detect large effects only — "harness helps / hurts / no detectable signal". Never report percentages; at this sample size they would be noise dressed as data.

**Preconditions**: clean working tree; test suite passes at HEAD (verified in Phase 1). If either fails, skip and say why.

**Canary construction** (pick 1–3, prefer diversity):
- *Function-blank*: choose a function with real test coverage (its tests pass at HEAD and fail when the body is stubbed — verify both). Blank the body, keep signature + docstring. Task: "make the failing tests pass."
- *Semantic bug*: inject one small logic error (operator flip, off-by-one, wrong constant) that breaks ≥1 currently-passing test — verify it does. Task: the failing test output, phrased as a bug report, without naming the broken line.
- *Gate task*: "Run this repo's full verification and report results" — tests whether the harness actually communicates the gate.

Bias canaries toward what the harness claims to encode (conventions, commands, bespoke APIs). Generic tasks any model solves cold will produce a no-signal result.

**Execution**: two isolated worktrees per canary —
- *Arm A (with-harness)*: worktree at HEAD + the generated harness files + the canary mutation.
- *Arm B (baseline)*: same, with AGENTS.md/CLAUDE.md/docs/ai/.claude/rules removed.

Run `harness-prober`-class subagents (Haiku, `isolation: worktree` or explicit worktrees you create), one per arm, same task text, launched in the same batch so drift hits both arms equally. Cap turns (~30). Grade mechanically: the previously-failing tests pass AND the rest of the suite still passes (fail-to-pass + pass-to-pass). No LLM judging.

**Interpretation rules**:
- Both arms pass everything → **non-discriminating — no signal** (the canary was too easy; say so, do not claim validation).
- With-harness arm loses a canary that baseline wins → **regression flag** — the harness is plausibly hurting; show the human the diff of what the harness told the model, before shipping.
- With-harness wins where baseline fails → report as "smoke test passed" with the specific canary.

**Cleanup**: remove worktrees, verify `git status` is clean, never leave canary mutations behind.

**Cost note**: each arm-run is roughly $0.03–0.30 at Haiku prices; a 3-canary A/B is well under a few dollars. The Fable audit itself dominates total cost.
