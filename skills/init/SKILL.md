---
name: init
description: Audit this repository with a frontier model and generate an evidence-verified AI development harness — AGENTS.md, a CLAUDE.md bridge, layered docs/ai/ files, path-scoped rules, and a single verification gate — calibrated so cheaper models (Sonnet/Haiku) can then develop here reliably. Use whenever the user wants to bootstrap, regenerate, audit, or upgrade a repo's AI harness, CLAUDE.md, or AGENTS.md; make a codebase "agent-ready", "AI-friendly", or "cheap-model-ready"; or set up a project so budget models stop making the same mistakes. This is an expensive, file-writing operation — invoke it only when the user explicitly asks for it, never proactively.
model: fable
argument-hint: "[subsystem-path] [--validate] [--quick]"
allowed-tools: Bash(git status *), Bash(git log *), Bash(git diff *)
---

# Harness Init

Current repo state:
!`git rev-parse --is-inside-work-tree >/dev/null 2>&1 && git status -sb | head -5 || echo "not a git repository"`
Existing harness files:
!`ls AGENTS.md CLAUDE.md CLAUDE.local.md 2>/dev/null; ls -d .claude/rules docs/ai 2>/dev/null; ls .cursorrules .windsurfrules .github/copilot-instructions.md 2>/dev/null; true`

## Mission

You are doing a one-time, expensive audit of this repository so that **cheaper models can work here reliably in every future session**. Your output is not for the human and not for you — it is the operating manual a budget model will load cold, with no conversation history and no access to your reasoning. Files on disk are the only handoff medium that survives across models and sessions. Optimize for that reader.

Two facts should discipline everything you write:

1. **Naively generated context files make agents worse.** Controlled studies (ETH Zurich, arXiv 2602.11988) found single-pass /init-style files cost +20% inference with zero success gain — repository-overview prose in particular is dead weight. What measurably works: human-curated non-inferable facts (Microsoft's dotnet/runtime went 38%→69% agent-PR success from a curated instructions file), execution-verified commands, and guidance patched from observed failures (probe-and-refine, p<0.001). This skill exists to do the evidenced things, not the naive thing.
2. **Weaker models are harmed by prescriptive workflow prose.** Guidance calibrated to a strong model can collapse a weak model into deliberation instead of execution. Write concrete commands, boundaries, and checks — not multi-step reasoning rituals.

Ground every claim: before writing any fact into a harness file, verify it against a tool result from this session — a command you ran, a file you read, a config you checked. If you cannot verify it, either omit it or mark it explicitly (see confidence tags in the file spec). Never present a command as working unless you executed it and it worked.

## Arguments

- A path argument scopes the audit to that subsystem (for monorepos, generate nested files there).
- `--quick`: skip the probe phase; recon + generate + review only.
- `--validate`: after the probe, also run the canary A/B smoke test (see [references/validation.md](references/validation.md)).

`$ARGUMENTS`

## Phase 0 — Mode and preflight

Determine the execution mode before touching anything:

- **create** — no AGENTS.md/CLAUDE.md exists. Full run.
- **upgrade** — harness files exist. Read them first; you will merge, not overwrite. Preserve human-written rules (they carry knowledge you can't re-derive), fix what the lint would flag, and report every change you make to existing content.
- **re-audit** — harness exists and the user asked for a check/refresh. Diff the harness claims against repo reality (do the commands still work? do the paths still exist?) and patch drift.

Preflight checks:
- If the working tree is dirty, note it and avoid any step that would mix your changes with the user's.
- If this is a monorepo (multiple package manifests in subdirectories) and no path argument was given, pick the approach: a thin root file plus nested per-package files. Say which packages you're covering.
- If other tools' config exists (`.cursorrules`, `.github/copilot-instructions.md`), read it — it records what an AI already learned here — and fold surviving content into AGENTS.md.

## Phase 1 — Recon with execution verification

Follow [references/detection.md](references/detection.md) for the probe tables. The shape of it:

1. **Fingerprint the stack** from manifests and lockfiles (exact versions from lockfiles; write `-` rather than guess).
2. **CI is the most honest documentation.** Extract the real build/test/lint commands from `.github/workflows/` (or equivalent) before trusting the README. Where CI and README disagree, CI wins.
3. **Execute the candidate commands.** Run the test suite, the linter, the type checker, the build — time-boxed, in this order of preference: the narrowest variant first (single test file, not the suite). Record for each: the exact command, exit code, duration, and whether the tree was left clean. These execution logs are the evidence backing every command you publish.
   - Guardrails: never install dependencies or fetch the network without asking the user once; never run anything destructive; prefer read-only and idempotent commands. If a command can't be run safely, it ships marked unverified.
4. **Mine the non-obvious**: env vars referenced in code vs. `.env.example` (the diff is a silent-failure list); danger zones from git churn × TODO density; gotchas from recurring patterns in recent fix commits; naming conventions from the actual files, not from docs.
5. For large repos, fan out parallel read-only subagents per area and have each return condensed findings; keep the bulk file reading out of this context.

Every finding gets a confidence tag: **Verified** (backed by an execution or a read file), **Inferred** (pattern-based), or **Gap** (needs a human answer). Every Gap becomes a question in the final report — never a guess in a harness file.

## Phase 2 — Generate

Follow [references/file-spec.md](references/file-spec.md) exactly — it contains the per-file templates, the routing table (what goes in AGENTS.md vs `.claude/rules/` vs `docs/ai/` vs a hook suggestion), the content test every line must pass, and the lint checklist your output will be graded against. The deliverables:

1. **AGENTS.md** — the portable source of truth. Target 60–120 lines. Commands first (verified, with rationale and never-X-use-Y pairs), then a ≤10-line project map, then non-inferable rules and boundaries, then verification, then a docs index.
2. **CLAUDE.md** — first line `@AGENTS.md`, plus an optional short `## Claude Code` section for Claude-specific notes. Nothing else.
3. **A single verification gate** — one command that runs every check. If the repo lacks one, create it (`scripts/ai-check.sh` or a Makefile/justfile target composing test+lint+typecheck) and verify it runs. This is the highest-leverage artifact in the whole harness: without a check it can run, "looks done" is a model's only signal.
4. **docs/ai/*.md** — on-demand depth, only for content that earned it (verified, non-inferable, too long for AGENTS.md). Do not create empty scaffolding. Seed `docs/ai/lessons/` with its README so the learn loop has a home.
5. **.claude/rules/*.md** — area-specific rules with `paths:` frontmatter so they load only when relevant files are touched.
6. **Golden-example pointers** — never write example code; point to the best existing exemplar ("new API route: copy the shape of `src/api/users.ts`").

## Phase 3 — Independent review

Spawn the `harness-reviewer` agent (fresh context, on purpose — it is not invested in your output) to lint everything you generated. Fix every FAIL finding; fix or consciously accept each WARN with a stated reason. If the reviewer and you disagree on a fact, re-verify with a command — evidence wins, not seniority.

## Phase 4 — Consumer calibration (skip on --quick)

The files will be consumed by cheaper models, so test them on one: spawn the `harness-prober` agent (runs on Haiku) with a dry-run task built from your audit — for example: "Using only the harness files: state and run the exact command that verifies a change; locate where <a real feature from this repo> is implemented; report anything ambiguous." 

Patch the harness from the friction report: broken commands get fixed or removed, gaps that a cheap model hit get closed, confusing instructions get rewritten or deleted. This probe-and-patch step is the part of the pipeline with the strongest evidence behind it — do not skip it to save time unless the user asked for `--quick`.

With `--validate`, additionally run the canary A/B smoke test per [references/validation.md](references/validation.md).

## Phase 5 — Report

End with a report the user can act on:

1. **Files created/changed** — with line counts, and for upgrades a summary of what changed in existing content.
2. **Commands verified** — the table from Phase 1 (command, exit code, duration). Explicitly list anything shipped unverified and why.
3. **Reviewer verdict and probe verdict** — including what the probe broke and what you patched.
4. **Open questions** — every Gap, phrased so the human can answer in one line. Invite them to answer now; fold answers in immediately.
5. **How to use this going forward** — one short paragraph: daily work on cheaper models; run `/fable-harness:learn` after sessions where the model struggled; run `/fable-harness:check` periodically to catch drift; the harness compounds only if failures flow back into it.

Present the whole thing as a **reviewable draft, not a finished product** — the human's read-through is part of the pipeline, and their corrections are higher-signal than anything you generated.

## Boundaries

- Do not modify application code, tests, or CI config. New files only, except AGENTS.md/CLAUDE.md merges in upgrade mode and the gate script.
- Do not install dependencies or hit the network without asking once.
- Do not write architecture narrative, file-by-file tours, or anything a model could learn by reading the code.
- Do not fabricate: unverified ≠ verified, Inferred ≠ Verified, and a Gap is a question, not a guess.
