---
name: learn
description: Fold this session's failures, corrections, and hard-won discoveries back into the repo's AI harness (AGENTS.md, .claude/rules/, docs/ai/lessons/) so the next session doesn't repeat them. Use after a model struggled, a task failed or needed several attempts, the user corrected the agent's approach, or at the end of any session that surfaced a repo gotcha — including when the user says "remember this", "record this lesson", "why does it keep doing that", or "update the harness".
argument-hint: "[optional: description of the failure to record]"
---

# Harness Learn

The harness compounds in value only if failures flow back into it — this skill is that return path. Microsoft's dotnet/runtime data made the pattern explicit: their instruction file's git history shows monthly-ish commits, each tracing to an observed agent mistake, and that iteration (not the initial file) carried agent PR success from 38% to 69%.

`$ARGUMENTS`

## 1. Collect the evidence

From this session (and `$ARGUMENTS` if the user described the failure), list concrete incidents — not vibes:

- Tool/command failures: what was run, what error came back, what actually worked.
- User corrections: places the user said "no, do it this way" — quote the correction.
- Wrong assumptions: things the model believed about the repo that reality contradicted.
- Expensive discoveries: information that took many steps to find and would have been one line in the harness.
- Rules that existed but were violated anyway — that's a signal about the harness (rule lost in an over-long file? ambiguous phrasing?), not just the model.

Each incident needs the evidence attached (the actual error text, the actual correction). No incident, no lesson.

## 2. Filter: does this belong in the harness at all?

A lesson earns a write only if at least one holds (otherwise drop it):

- The same mistake happened **twice** (this session or across sessions — check `docs/ai/lessons/` for a prior sighting).
- A review/user caught something the model should have known from the harness.
- The user retyped a correction they've given before.
- A new teammate (human or model) would need this to avoid the same trap.

And it must still pass the content test: non-inferable, mistake-preventing, verifiable. "Be more careful with X" is not a lesson; "`npm test` runs against the stale build — use `npm run bd-test`" is.

## 3. Route each lesson

| Situation | Write to |
|---|---|
| First sighting, not yet recurring | `docs/ai/lessons/YYYY-MM-DD-<slug>.md` — one lesson per file, one-line summary on top, evidence quoted below |
| Recurring + relevant to most sessions | AGENTS.md (the right existing section) |
| Recurring + specific to one area of the tree | `.claude/rules/<topic>.md` with `paths:` frontmatter |
| Procedure-shaped (multi-step, repeated) | propose a project skill to the user — don't auto-create |
| Must-happen-every-time, mechanically checkable | propose a hook or lint rule to the user — enforcement beats prose (measured: 67%→88% compliance) |
| An existing harness line turned out wrong | fix or delete it — wrong notes are worse than no notes |

Promotion discipline: when promoting a lesson out of `docs/ai/lessons/`, delete the lesson file. When adding to AGENTS.md, respect the 200-line ceiling — adding a line may mean cutting the weakest existing line ("would removing this cause mistakes?"). Update existing rules rather than adding near-duplicates; if a new lesson contradicts an old rule, resolve the contradiction now — never leave both.

## 4. Anchor the provenance

For every AGENTS.md/rules addition, append an HTML comment with the source incident and date (`<!-- 2026-07-03: session failure — npm test passed while bd-test failed -->`). HTML comments are stripped before the file enters model context — provenance costs zero tokens and lets a future re-audit tell load-bearing rules from cruft.

## 5. Report

Tell the user: which lessons were recorded where (with the one-line summaries), what got promoted or deleted, current AGENTS.md line count, and any proposals (skills/hooks) awaiting their yes. If nothing survived the filter, say that plainly — an empty write is a valid outcome, and better than harness bloat.
