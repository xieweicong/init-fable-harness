# fable-harness

**Spend the expensive model once; let cheap models cash the check every session after.**

A Claude Code plugin that uses a frontier model (Claude Fable 5) to audit any repository and generate an **evidence-verified AI development harness** — `AGENTS.md`, a `CLAUDE.md` bridge, layered `docs/ai/` files, path-scoped rules, and a single verification gate — calibrated so cheaper models (Sonnet / Haiku) can develop in the repo reliably afterward.

用贵而聪明的模型（Fable）对仓库做一次深度审计，生成一套经过实测验证的 AI 开发 harness；之后日常开发交给便宜模型，也能稳定接住。

## Quick start（30 秒上手）

Inside Claude Code, run:

```text
/plugin marketplace add xieweicong/init-fable-harness
/plugin install fable-harness@fable-harness-marketplace
```

Then open any project and run:

```text
/fable-harness:init
```

That's it. It audits the repo, generates the harness files, has a reviewer lint them, has a Haiku agent test-drive them, and hands you a report with open questions. Answer the questions, skim the files like a PR, done. From then on, do your daily work on cheaper models and occasionally run `/fable-harness:learn` (after a rough session) and `/fable-harness:check` (monthly-ish).

## Why this exists (and why it's not just `/init`)

The naive version of this idea measurably **doesn't work**: a controlled study (ETH Zurich, [arXiv 2602.11988](https://arxiv.org/abs/2602.11988)) found single-pass `/init`-style generated context files cost **+20% inference with zero success gain** — LLM-generated files slightly *reduced* success, and repository-overview prose was pure dead weight. Meanwhile, what demonstrably works:

- **Curated non-inferable facts**: Microsoft's dotnet/runtime went **38% → 69%** agent-PR success from a maintained instructions file — "preparation matters more than the model" ([devblogs](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/)).
- **Execution-verified commands**: every command published must have actually been run during the audit.
- **Probe-tested guidance**: patching guidance from a consumer model's observed failures beats single-pass generation with p<0.001 ([arXiv 2606.20512](https://arxiv.org/abs/2606.20512)).
- **Enforcement over prose**: compiling rules into executable checks raised compliance 67% → 88% ([arXiv 2603.00822](https://arxiv.org/abs/2603.00822)).
- **Hard budgets**: files over ~200 lines lose adherence (official Claude Code guidance); an 8KB index outperformed 40KB of inlined docs (Vercel evals).

So this plugin does the evidenced things: the Fable audit **executes** the commands it publishes, **refuses** to write overviews or inferable content, gets **linted** by a fresh-context reviewer, gets **probed by an actual Haiku agent** (the future consumer) and patched from its friction report, and ships as a **reviewable draft** with open questions for the human. Then a feedback loop (`learn`) keeps folding real failures back in — the part that produced dotnet's +31pp.

## Install options

```bash
# Recommended: marketplace install (inside Claude Code)
/plugin marketplace add xieweicong/init-fable-harness
/plugin install fable-harness@fable-harness-marketplace

# Or session-scoped, for development / trying it out
claude --plugin-dir /path/to/init-fable-harness
```

Requires Claude Code v2.1+. The audit skill pins itself to `model: fable`; if your org/plan lacks Fable access it silently falls back to your session model (still works, audit quality follows the model). A typical audit costs a few dollars of Fable usage on a small repo; the daily savings come after.

## Usage

```text
/fable-harness:init                 # full audit → generate → review → Haiku probe → report
/fable-harness:init --quick         # skip the probe (faster, less calibrated)
/fable-harness:init --validate      # additionally run a canary A/B smoke test
/fable-harness:init packages/api    # scope to a subsystem (monorepos)

/fable-harness:learn                # after a rough session: fold failures back into the harness
/fable-harness:check                # lint + drift detection + cheap-model readiness scorecard
/fable-harness:check --fix          # also apply mechanical fixes
```

The intended loop:

1. **Once per repo**: `/fable-harness:init` on Fable. Answer the open questions it surfaces; review the draft like a PR.
2. **Daily**: work on Sonnet/Haiku. The harness gives them verified commands, boundaries, a gate, and golden-example pointers.
3. **When a session went badly**: `/fable-harness:learn` — evidence-backed lessons land in `docs/ai/lessons/`; recurring ones get promoted into AGENTS.md.
4. **Periodically**: `/fable-harness:check` — catches drift (documented commands that stopped working are the worst harness bugs) and scores readiness.

## What gets generated in your repo

```
AGENTS.md            # portable source of truth, 60–120 lines: verified commands first,
                     # ≤10-line project map, non-inferable rules, verification, docs index
CLAUDE.md            # "@AGENTS.md" bridge + optional Claude-specific section
scripts/ai-check.sh  # (or Makefile/justfile target) — the single verification gate, if absent
docs/ai/*.md         # on-demand depth that earned its place (testing, gotchas, decisions)
docs/ai/lessons/     # one observed failure per file; the learn loop's inbox
.claude/rules/*.md   # area-specific rules, loaded only when matching files are touched
```

Everything carries confidence tags (Verified / Inferred / Gap); every Gap becomes a question for you, never a guess in a file.

## Plugin anatomy

```
skills/init/         # the Fable audit + generation orchestrator (model: fable)
  references/        #   detection probes · file spec + lint checklist · validation designs
skills/learn/        # failure → lesson → promotion loop
skills/check/        # lint + drift + readiness scorecard
agents/harness-prober.md    # Haiku consumer-calibration probe
agents/harness-reviewer.md  # fresh-context lint reviewer (Sonnet)
docs/research-notes.md      # the evidence base behind every design decision
```

## Honest limits

No published study yet shows that *frontier-model-generated* files beat self-generated ones for cheap consumers — the premise is plausible but unproven, which is exactly why this pipeline leans on the steps that *are* proven (execution verification, consumer probing, human review, failure-driven iteration) rather than on model pedigree. Treat `--validate` results as smoke tests, never as benchmarks. See [docs/research-notes.md](docs/research-notes.md) for the full evidence review.
