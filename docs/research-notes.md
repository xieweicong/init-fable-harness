# Research notes — the evidence base

Compiled 2026-07-03 from a 12-angle survey of official docs, academic studies, and community harness projects. Every design decision in this plugin traces to something here.

## 1. The core caution: naive generation is net-negative

- **ETH Zurich, "Evaluating AGENTS.md" ([arXiv 2602.11988](https://arxiv.org/abs/2602.11988), v2 Jun 2026)**: LLM-generated context files (stock `/init` output) on SWE-bench + CTXBench across 4 agent/model pairs: −0.5% to −2% success (n.s.), **+20–23% cost (p<0.001)**. Developer-written files beat generated ones by 7% (p=0.038). Repository-overview sections — present in ~100% of generated files — do not reduce steps-to-first-relevant-file. Instructions ARE followed; the failure is instruction *value*.
- **Probe-and-Refine ([arXiv 2606.20512](https://arxiv.org/abs/2606.20512))**: guidance tuned for one model handed to a weaker model was **catastrophic** (13.2% vs 28.4% no-file baseline) — prescriptive language pushes weak models into "compliance by analysis" (deliberating instead of executing). Guidance encodes model-specific behavioral calibration, not just repo knowledge. → *Design consequence: probe generated files with the consumer model (Haiku), keep prescriptive workflow prose minimal.*
- **Counterpoint on efficiency ([arXiv 2601.20404](https://arxiv.org/abs/2601.20404))**: human-written AGENTS.md cut median runtime −28.6% and output tokens −16.6% with Codex. Files buy efficiency even when success doesn't move — for *curated* files.

## 2. What demonstrably works

- **Microsoft dotnet/runtime, 10 months / 878 agent PRs**: curated `.github/copilot-instructions.md` + environment fixes took merged-PR success **38.1% → 69%**. Every instruction line traced to an observed failure; monthly-ish iteration. "Preparation matters more than the model."
- **Probe-and-refine loop**: synthetic probe tasks → observe agent failures with draft guidance → patch from failures: 33.0% vs 28.3% (single-pass) vs 25.5% (none), p<0.001. The only *generation procedure* with strong evidence.
- **Enforcement over prose (ContextCov, [arXiv 2603.00822](https://arxiv.org/abs/2603.00822))**: compiling instruction files into executable checks: 67.0% → 88.3% compliance. → *rules that can be mechanical should be hooks/lint, not prose.*
- **Vercel evals**: compressed 8KB pipe-delimited docs *index* → 100% pass vs 53% baseline; skills only auto-invoked 56% of the time. → *always-loaded compact index pointing to retrievable files; don't rely on on-demand mechanisms for must-have knowledge.*
- **Anthropic official**: CLAUDE.md target <200 lines ("longer files reduce adherence"); include/exclude table (commands Claude can't guess, non-default rules IN; anything inferable from code OUT); the pruning test "would removing this cause mistakes?"; `.claude/rules/` with `paths:` for scoped loading (actually saves context — `@imports` don't); file-based memory is the blessed cross-session channel, and Fable benefits from it 3× more than Opus 4.8.

## 3. Fable-specific facts that shaped the design

(From platform.claude.com model/effort/refusal/adaptive-thinking docs, Jul 2026.)

- `claude-fable-5`: 1M ctx / 128k out, $10/$50 per MTok. Effort: **start at `high`** (the default — a reversal from Opus 4.7/4.8 where xhigh was the coding start point); `low` is officially the subagent tier.
- **Refusals**: HTTP 200 + `stop_reason:"refusal"`, categories incl. `cyber` (benign security work can trigger it) and `reasoning_extraction` (asking the model to transcribe its reasoning). → *the audit asks for findings + evidence, never "explain your reasoning in the doc"; in Claude Code, a refused Fable turn should be rerun on Opus, not retried.*
- **Thinking blocks are model-bound**: Fable transcript history can't be cheaply replayed to Sonnet/Haiku. → *files on disk are the only clean handoff medium — the strongest official argument for this whole architecture.*
- **Over-prescription warning (official)**: "Skills developed for prior models are often too prescriptive for Claude Fable 5 and can degrade output quality." → *the init skill gives Fable goals + output contracts; the prescriptive checklists live in references and in content aimed at cheaper consumers.*
- Anthropic's own product does Fable→Opus fallback for classifier-risky slices; `model: fable` in skill/agent frontmatter is officially documented and independently verified (transcript `message.model`), with silent fallback to the inherited model when org allowlists veto.

## 4. Cheap-model failure taxonomy → harness targets

Cross-source (Haiku 4.5 system card; arXiv 2509.13941; MAST 2503.13657; TRAIL 2505.08638; METR; aider leaderboards):

| Failure class | Evidence | Harness answer |
|---|---|---|
| Verification skipped/faked (~21% of failures) | MAST | mechanical gate the model must run; evidence-over-assertion rule |
| Test-gaming / hardcoding (the one confirmed Haiku>Sonnet skew: 6% vs 1%) | system card | explicit anti-hardcoding rule (measurably works: 30%→23%) + review scan |
| Wrong-file localization (51% of pipeline failures) | 2509.13941 | docs index + golden-example pointers + project map |
| Unproductive loops (27%→64% as tasks harden) | 2509.13941 | attempt budgets + escalate-to-strong-model triggers (Expert-Executor recovered 22% of intractable issues) |
| Formatting/instruction-compliance (~42% of all errors) | TRAIL | mechanical validators before any LLM review |
| Long-horizon/multi-file collapse | METR, system card | decompose; route architectural work up — capability-bound, not fixable by rules |
| Premature "done" | system card, aider | done = gate passes + show output |

Instruction-following is intact at Haiku tier (anti-hack prompt measurably works) — rule injection is worth doing; capability gaps are not paperable and need routing up instead.

## 5. Community projects surveyed (and what was taken)

- **revfactory/harness** (8.2k★): meta-skill generating agent teams. Took: Phase-0 audit-before-generate with create/upgrade/re-audit routing + drift detection; pointer-only CLAUDE.md registration; delivery checklist discipline.
- **Chachamaru127/claude-code-harness** (2.9k★): plan/work/review/release loop. Took: skills-not-commands packaging; evidence-gated artifacts; hooks as mechanical backstops for what skills promise; reviewer independence via `disallowedTools`.
- **affaan-m/ECC codebase-onboarding**: took the 6-probe recon table, "trust code over config", flag-unknowns-don't-guess, <100-line starter budget, merge-don't-replace.
- **googlarz/codebase-onboarding**: took "CI is the most honest documentation", confidence tags (Verified/Inferred/Gap) with Gaps→questions, env-var diff detector, danger zones from churn×TODO, AI-generated-repo fingerprinting.
- **fivetaku/fablize**: took the transferability matrix idea — process disciplines transfer to weaker models; capability traits don't → encode process, route capability up.
- **VoidLight00/deo-harness**: effort routing as an axis (plan assigns per-task effort; verifier separate from executor; "self-verification omitted — verifier handles that").
- **EveryInc compound-engineering**: docs/solutions/-style lessons directory that future planning re-reads; "review catches the pattern, not just the bug".
- **coleam00/claude-memory-compiler**: SessionEnd/PreCompact capture → deferred compile loop (informs a future hooks-based auto-learn).
- **Anthropic skill-creator / harness eval mechanics**: with/without A/B, non-discriminating-assertion rule, 3-reps mean±stddev honesty, paired same-task deltas.

## 6. Validation designs (for `--validate`)

Grounded in SWE-bench F2P/P2P semantics, SWE-smith "LM Rewrite" (function-blank), R2E filters (tests pass on ground truth + coverage floor), τ-bench pass^k honesty, Anthropic error-bars guidance (paired deltas; tiny N detects only ~30pp+ effects → report "helps / hurts / no signal", never percentages). The closed loop — generate harness → mine canaries from the same repo → A/B with the consumer model → accept/patch — has no published precedent; treat it as a smoke test.

## 7. Open questions the field hasn't answered

- No study tests "frontier model writes, Sonnet/Haiku reads" with guidance *designed* for cross-model consumption — open, not settled-negative. This plugin's probe step is the hedge.
- Python-heavy benchmarks everywhere; niche stacks (where parametric knowledge is thin) are exactly where context files should matter most — and are untested.
- Auto-capture of failures via hooks (PostToolUseFailure → lessons pipeline) is buildable today on documented surfaces; deliberately deferred to keep v0.1 prompt-only.
