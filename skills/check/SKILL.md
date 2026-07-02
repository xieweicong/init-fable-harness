---
name: check
description: Read-only health check of a repo's AI harness and cheap-model readiness — lints AGENTS.md/CLAUDE.md against the evidence-based checklist, re-verifies that documented commands still work, detects drift and dead references, and scores the repo across the dimensions that determine whether budget models can work here. Use when the user asks to check, score, lint, or audit the harness or the repo's agent-readiness, wonders why cheap models underperform here, or wants to know what to fix before switching daily work to Sonnet/Haiku.
argument-hint: "[--fix]"
---

# Harness Check

Read-only by default: report findings, change nothing. With `--fix`, apply mechanical fixes (dead paths, stale commands, budget trims) after listing them.

Repo state:
!`ls AGENTS.md CLAUDE.md 2>/dev/null; ls -d .claude/rules docs/ai/lessons 2>/dev/null; true`

If no harness files exist, say so and point to `/fable-harness:init` — don't score an empty repo.

## Part 1 — Harness lint

Spawn the `harness-reviewer` agent against all harness files (AGENTS.md, CLAUDE.md, `.claude/rules/`, `docs/ai/`). It returns FAIL/WARN findings against the checklist (length budgets, inferable content, contradictions, vague rules, dead paths, emphasis inflation).

## Part 2 — Drift detection

The harness makes claims; check them against reality:

- **Commands**: execute each command AGENTS.md documents (same guardrails as an audit: time-boxed, nothing destructive, no installs). A documented command that no longer works is the worst kind of harness bug — a cheap model will trust it.
- **Paths**: every path in the project map, docs index, golden-example pointers, and `paths:` globs must still exist and still mean what the harness says.
- **Coverage**: significant new areas of the repo (from `git log --stat` since the harness's provenance date) that the harness doesn't know about.
- **Learn-loop health**: `git log --oneline -- AGENTS.md CLAUDE.md docs/ai` — a flat history while code churns means lessons aren't flowing back; `docs/ai/lessons/` with old unpromoted recurring lessons means promotion isn't happening.

## Part 3 — Cheap-model readiness scorecard

Score each dimension ✅ / ⚠️ / ❌ with one line of evidence. Priority order matters — it's the order fixes pay off:

1. **Verification gate** — one command runs every check; it passes at HEAD; ideally <60s or a fast variant is documented. (Without a check it can run, "looks done" is a model's only signal.)
2. **Instructions layer** — AGENTS.md exists, passes lint, commands verified.
3. **Failure→lesson loop** — lessons dir in use; instruction files have iteration history.
4. **Mechanical enforcement** — must-always-happen rules exist as hooks/lint/CI rather than prose (measured 67%→88% compliance gain); anti-test-gaming protection (the one failure class where cheap models are confirmed worse: hardcoding test values).
5. **Golden exemplars** — the harness points to a copy-this file for each common task shape.
6. **Structure legibility** — names signal purpose (no `misc/`, `utils2/` dumping grounds); consistent file naming per type; implicit conventions promoted to types/schemas/lint where possible.
7. **Error-output quality** — a single test failure produces short, actionable output rather than thousands of noise lines (agents debug from logs more than humans do).
8. **Parallel-friendliness** — tasks idempotent, no shared ports/locks that break worktree fan-out.

## Report

1. Verdict line: PASS / PASS-WITH-WARNINGS / FAIL plus the scorecard summary (e.g. "5✅ 2⚠️ 1❌").
2. Lint findings (from Part 1) and drift findings (Part 2), most severe first, each with a one-line fix.
3. Scorecard with evidence.
4. **Top 3 fixes by leverage** — concrete, ordered by the priority list above, each with who should do it (mechanical fix now with `--fix`, `/fable-harness:init` re-audit, `/fable-harness:learn`, or human decision).
