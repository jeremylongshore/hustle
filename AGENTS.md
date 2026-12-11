<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# AGENTS.md

Hustle — youth soccer stats and athlete-development platform. Next.js 16 App Router + React 19 + TypeScript, Drizzle ORM on SQLite, Auth.js v5, Stripe billing, shipped as a standalone Docker container to a VPS.

## Setup commands

- Install deps: `npm ci` (npm only — `package-lock.json` is authoritative, `node_modules/` is not committed)
- Start dev:    `npm run dev` → http://localhost:3000
- Build:        `npm run build` (standalone output, see `next.config.ts`)
- Start prod:   `npm run start`
- Lint:         `npm run lint` (ESLint 9 flat config)
- Typecheck:    `npx tsc --noEmit` (no `typecheck` script; this is what CI runs)
- Tests:        `npm run test:unit` · `npm run test:integration` · `npm run test:e2e`
- Security:     `npm run test:security` (`npm audit --audit-level=moderate`, non-blocking in CI)

There is **no `npm test` script** — `make test` and any `npm test` call fail. Use the specific `test:*` scripts.
Node: CI runs Node 20 (`ci.yml`, `auto-fix.yml`); the deploy gate and `Dockerfile` use Node 22. No `engines` field, no `.nvmrc`.

## Project layout

- `src/app/` — App Router: `(public)/`, `dashboard/`, `verify/`, legal pages, and route handlers under `src/app/api/` (`auth`, `players`, `games`, `practice-logs`, `workout-logs`, `schedule`, `analytics`, `billing`, `webhooks`, `storage`, `workspace`, `account`, `admin`, `ai`, `internal`, `waitlist`, `verify`, `health`, `healthz`)
- `src/lib/` — domain logic: `db/` (Drizzle client, `db/schema/*`, `db/queries/`), `ai/`, `billing/`, `stripe/`, `email*`/`smtp*`, `rate-limit`, `auth*`, `storage/`, `monitoring/`, `dashboard/`, `dream-gym/`
- `src/components/` — `ui/` (shadcn) plus feature folders (`athletes/`, `analytics/`, `billing/`, `dashboard/`, `dream-gym/`, `journal/`, `layout/`)
- `src/hooks/`, `src/types/`, `src/schema/` (JSON schemas), `src/prompts/` (Anthropic system/user templates)
- `src/auth.ts`, `src/auth-handlers.ts`, `src/proxy.ts` — Auth.js v5 wiring and request proxy
- `drizzle/` — SQL migrations + journal; `drizzle.config.ts` reads schema from `src/lib/db/schema/*`
- `03-Tests/` — Playwright E2E (`03-Tests/e2e`), fixtures, mocks, snapshots; excluded from `tsconfig` and ESLint
- `tests/` — orphaned: matched by no Vitest include and not the Playwright `testDir`
- `05-Scripts/` — ops scripts (deployment, maintenance, migration, utilities); excluded from `tsconfig`
- `06-Infrastructure/` — Docker, systemd units, Terraform
- `000-docs/` — numbered filing system (`NNN-CC-name`); start at `000-INDEX.md`
- `99-Archive/` — frozen legacy code, not current truth
- `scripts/` — CI helpers, incl. `check-resend-secrets.py`

## Code style

- TypeScript strict (`tsconfig.json`); path alias `@/*` → `./src/*`
- React 19 server components by default; `"use client"` only where interactivity requires it
- Tailwind CSS v4 + shadcn/ui (`components.json`)
- ESLint 9 flat config: `eslint-config-next/core-web-vitals` + `typescript`. Several rules are deliberately downgraded to `warn` (`no-explicit-any`, `no-require-imports`, `ban-ts-comment`, `no-empty-object-type`, `react/no-unescaped-entities`, `prefer-const`, `react-hooks/set-state-in-effect`, `react-hooks/purity`) — leave them unless the change is scoped to them
- Validation with `zod`; forms with `react-hook-form` + `@hookform/resolvers`

## Testing instructions

- Unit: `npm run test:unit` — Vitest + jsdom (`vitest.setup.ts`), matches `src/**/*.{test,spec}.*`, excludes `src/**/*.integration.test.ts`
- Integration: `npm run test:integration` — Vitest node env, `src/**/*.integration.test.ts`, forks pool, single worker, 30s timeout (serial by design)
- E2E: `npm run test:e2e` — Playwright, `testDir: 03-Tests/e2e`, base URL `http://localhost:4000`. `playwright.config.ts` starts its own server (dev locally, standalone build in CI), migrates a private throwaway SQLite DB under the OS temp dir, and needs `NEXT_PUBLIC_E2E_TEST_MODE=true` at build **and** runtime. CI runs `--project=chromium` only.
- `src/test-utils/` is excluded from `tsconfig`; add tests beside the existing `*.test.ts` / `*.integration.test.ts` files in the same area
- Before a PR: `npm run lint && npx tsc --noEmit && npm run test:unit`

## PR & commit conventions

- Branch from `main`; never push to it directly — pushes to `main` trigger `release.yml` and `deploy.yml`
- Conventional commits (`feat:` / `fix:` / `docs:` / `chore:` / `refactor:` / `ci:`): `feat` → minor, `BREAKING CHANGE` → major, otherwise patch
- Releases are automated: `release.yml` bumps `package.json`, prepends `CHANGELOG.md`, tags `vX.Y.Z`, creates the GitHub release
- CI gate (`ci.yml`): secrets guard → lint → `tsc --noEmit` → build → unit → integration → E2E → `npm audit` (non-blocking), then a Docker build with a `/api/healthz` smoke check
- Open PRs with `gh pr create`; `auto-fix.yml` may push ESLint autofixes to the PR branch

## Deployment

- `deploy.yml` on push to `main`: build gate (secrets guard + `npm run build` on Node 22), then the reusable `vps-deploy.yml` → Contabo VPS at `/srv/hustle`, Docker variant, smoke check `https://hustlestats.io/api/health/email`
- Runtime image: standalone Next server on port `8084`, `DATABASE_PATH=/data/hustle.db` (volume), Drizzle migrations shipped at `/app/drizzle` and applied at boot

## Security

- Never commit secrets — `.env*` is gitignored; copy `.env.example` for local setup
- CI and deploy reject tracked Resend credentials via `python3 scripts/check-resend-secrets.py` (and its unittest)
- Report vulnerabilities privately to jeremy@intentsolutions.io (`SECURITY.md`), never as a public issue
- Tracked credential paths (`.credentials/`, `06-Infrastructure/security/credentials/`, `99-Archive/credentials/`) hold 0-byte placeholders — no secret material; keep it that way and never commit real keys
- Minors' data is in scope: read `000-docs/285-BL-CMPL-minor-safety-compliance.md` and `287-AT-DSGN-parent-consent-and-athlete-accounts.md` before touching consent, account, or messaging flows

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:970c3bf2 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   bd dolt push
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

<!-- BEGIN BEADS CODEX SETUP: generated by bd setup codex -->
## Beads Issue Tracker

Use Beads (`bd`) for durable task tracking in repositories that include it. Use the `beads` skill at `.agents/skills/beads/SKILL.md` (project install) or `~/.agents/skills/beads/SKILL.md` (global install) for Beads workflow guidance, then use the `bd` CLI for issue operations.

### Quick Reference

```bash
bd ready                # Find available work
bd show <id>            # View issue details
bd update <id> --claim  # Claim work
bd close <id>           # Complete work
bd prime                # Refresh Beads context
```

### Rules

- Use `bd` for all task tracking; do not create markdown TODO lists.
- Run `bd prime` when Beads context is missing or stale. Codex 0.129.0+ can load Beads context automatically through native hooks; use `/hooks` to inspect or toggle them.
- Keep persistent project memory in Beads via `bd remember`; do not create ad hoc memory files.

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.
<!-- END BEADS CODEX SETUP -->
