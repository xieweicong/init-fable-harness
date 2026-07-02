# Recon probes

Run probes in parallel where possible. Prefer Glob/Grep over reading whole files; read files only to resolve ambiguous signals. Trust code over config, and CI over README.

## 1. Stack fingerprint

Manifests (detection priority order): `package.json` → `tsconfig.json` → `pom.xml`/`build.gradle` → `Cargo.toml` → `go.mod` → `pyproject.toml`/`setup.py` → `Gemfile` → `composer.json` → `mix.exs` → `pubspec.yaml` → `Package.swift`/`*.xcodeproj`.

Versions: lockfile exact version first (`package-lock.json`, `pnpm-lock.yaml`, `Cargo.lock`, `poetry.lock`, `Gemfile.lock`), manifest range second, `-` never guess. Package manager: infer from which lockfile exists.

Dependency → role mapping (only note deps that shape how code is written): react/vue/svelte → frontend; next/nuxt/remix/astro → fullstack; express/fastify/hono/nest/django/fastapi/gin/rails → backend; prisma/typeorm/drizzle/activerecord/sqlalchemy → ORM; jest/vitest/pytest/rspec/go-test/swift-testing → test runner; eslint/ruff/rubocop/clippy + prettier/black → lint/format.

Describe what each technology does *in this project*, not generically ("PostgreSQL 15 — main DB storing users, orders" not "a powerful RDBMS").

## 2. CI extraction (highest-trust source)

Read `.github/workflows/*.yml` (or `.gitlab-ci.yml`, `Justfile`/`Makefile` CI targets, `.circleci/`). Extract every `run:` step — these are the commands the project actually gates on. Where CI and README disagree, CI wins; note the disagreement as a candidate gotcha.

## 3. Entry points and structure

- Entry candidates: `main.*`, `index.*`, `app.*`, `server.*`, `cmd/*/main.go`, `src/main/`, framework-specific (`app/layout.tsx`, `manage.py`, `*Application.java`, `*App.swift`).
- Directory snapshot: top 2 levels, ignoring `node_modules`, `vendor`, `.git`, `dist`, `build`, `__pycache__`, `.next`, `DerivedData`.
- Skip generated code (`generated/`, `*.generated.*`, `prisma/client/`, `*.pb.go`).

## 4. Command execution log

For each candidate command (from CI first, then manifest scripts, then Makefile/justfile), execute the narrowest safe variant and record:

| command | source (CI/README/manifest) | exit | duration | tree clean after? |

Rules of engagement:
- Time-box: kill anything past ~120s and record it as "slow — needs narrow variant".
- Prefer single-test-file invocations over full suites; if only the full suite exists, run it once to verify, then find/document the narrow form.
- Never `install`/`update`/`fetch` without asking the user once; never run scripts you haven't read; nothing destructive (`clean`, `reset`, migrations against real DBs).
- If a command needs env vars/services that aren't available, mark unverified with the reason — that reason is itself harness content ("tests need Docker running").

## 5. Non-obvious signal mining

- **Env-var diff**: vars referenced in code (`process.env.`, `os.environ`, `os.Getenv`, `ENV[`) minus vars in `.env.example`/README = silent-failure list. High-value harness content.
- **Danger zones**: `git log --name-only --since="6 months ago" | sort | uniq -c | sort -rn | head -20` (churn) crossed with TODO/FIXME density and file size. A file that is huge, churning, and TODO-ridden earns a "touch with care" line.
- **Fix-commit mining**: skim recent `fix:`/bug commits for repeated classes of mistake — these become rules ("don't assert on exception message strings — localization").
- **Convention detection**: naming case per file type, test file naming, error-handling style (exceptions vs Result), import style — from the actual files. Only record conventions that *differ from the ecosystem default*; defaults are inferable.
- **Existing AI config**: `.cursorrules`, `.windsurfrules`, `.github/copilot-instructions.md`, old CLAUDE.md — read as "what an AI already learned here"; salvage verified content, cite it as Inferred otherwise.
- **Git history of instruction files**: if AGENTS.md/CLAUDE.md exists, `git log --oneline -- AGENTS.md CLAUDE.md`. A flat history while code churns means the learn loop was never active — note it in the report.

## 6. Repo-health flags (report-level, not harness content)

- Test suite fails at HEAD → the verification gate can't be trusted; this becomes the report's #1 recommendation, and the harness must say "suite red at HEAD as of <commit>: known failures X, Y".
- AI-generated-codebase heuristics (repo <3 months, 1–2 authors, >60% generic commit messages, big initial commit): if 3+ match, distrust test pass rates and prioritize danger-zone mining.
- Secrets scan: if `git grep` for `sk_live_|AKIA|ghp_|BEGIN.*PRIVATE KEY` hits live-looking credentials, STOP the audit and tell the user before anything else.

## 7. Large-repo strategy

Over ~100k LOC or when reading would flood context: fan out parallel read-only subagents, one per area (build/test system, top-level packages, CI, git history), each returning condensed findings with confidence tags. You synthesize; they read.
