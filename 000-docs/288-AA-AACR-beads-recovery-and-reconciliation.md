# 288-AA-AACR — Beads recovery and Hustle reconciliation after-action report

> This report covers a single session on 2026-12-11 in which the Hustle issue tracker ("beads") was
> recovered onto a new machine, the tracker was reconciled against what actually shipped, and the
> project was assessed for commercial production readiness. Nothing in the application was changed;
> the work was recovery, configuration, reconciliation and audit.

- **Lane:** full
- **Epic or milestone:** Beads tracker recovery and pre-implementation reconciliation (beads: `hustle-pk7`, `hustle-4dc`)
- **Acceptance test:** a fresh clone on any machine recovers the same Hustle task state, and no open bead contradicts a merged pull request.
- **GitHub:** epics #52–#58 (all still open); no application PR was opened by this work
- **Period:** 2026-12-11 (single session)
- **Author:** MiniMax Code (agent), with Jeremy Longshore (owner)
- **Template:** 000-AA-TMPL v1.0.0

## 1. Summary and business value

Hustle had a working beads tracker on another machine and a committed `.beads/` directory, but this
machine had no `bd` binary, no skill, and no issue database. The tracker was recovered from the git
remote (`refs/dolt/data`), backed up, verified, and re-published so other machines can recover the
same state. The recovered database was then reconciled against the codebase, the merged pull requests,
the release history and roadmap documents 280–287.

The organisation can now answer, from evidence rather than memory: what state the tracker is in, where
work stopped inside P0–P6, which beads are stale, and which production defects stand between Hustle and
commercial readiness. Nine new beads were filed under the existing epics — no competing roadmap.

## 2. Scope — planned, completed, deferred

**Completed**

- Installed `bd` 1.4.0 (checksum-verified upstream release) and the upstream beads skill.
- Recovered the database with `bd bootstrap`; backed it up; verified integrity; pushed twice.
- Verified remote recoverability with a scratch bootstrap from origin.
- Removed the global Hustle fallback from `~/.bashrc` and `~/.zshrc`; added an explicit `hustle-bd` shortcut.
- Installed the five missing beads git hooks; corrected `.beads/` to mode 0700.
- Tested read/write concurrency and claim arbitration; tested worktree resolution.
- Reconciled beads: 1 closed, 9 notes, 1 priority change, 9 new beads, 1 new dependency.
- Audited roadmap docs, GitHub history and production readiness (three parallel read-only audits).

**Deferred / not done**

- No application code was changed; every production defect is filed as a bead, not fixed.
- No staging environment exists (286:81), so nothing was verified against a staging copy.
- Production environment values were read from the running container later the same day (Appendix B).
- `bd setup claude` / `bd setup codex` were not run: both would rewrite `AGENTS.md` and vendor the
  skill into the repo. The skill is installed globally and symlinked instead.

## 3. Architecture and tradeoffs

- **Binary source:** the upstream install script from `gastownhall/beads` (the `steveyegge/beads` URL
  in `.beads/README.md` now redirects there; both serve a byte-identical script). Chosen over the AUR
  package (`beads-bin` 1.3.4, one minor behind) and npm (`@beads/bd` 1.4.0, tied to the mise Node
  version) because it installs to `~/.local/bin`, which is already on PATH and needs no sudo.
- **Skill placement:** global `~/.agents/skills/beads`, symlinked into `~/.claude/skills/beads` and
  `.agents/skills/beads`. Chosen over vendoring 49 files into the repo because the owner's own issue
  #3934 documents version drift in the shipped skill file.
- **Backend:** embedded Dolt (the default) was kept. Concurrency testing (§4) did not justify shared
  server mode, so the backend was not changed.
- **Push credentials:** dolt cannot prompt for HTTPS credentials, so a host-scoped helper
  (`credential.https://github.com.helper = !gh auth git-credential`) was configured. Chosen over
  switching the dolt remote to SSH, which would change tracked `.beads/config.yaml` for every clone.

## 4. Verification evidence

| Check | Result | Evidence |
|---|---|---|
| Backup created | PASS | `bd backup sync` → `file:///home/jeremy/backups/hustle-beads/dolt`, 91 ms; auto-backup enabled, 15 m interval |
| Database opens | PASS | `bd ping` → ok (24 ms) |
| Dependency cycles | PASS | `bd dep cycles` → none detected |
| Doctor (embedded-mode subset) | PASS with warnings | artifacts: none; pollution: none; conventions: 16/16 open issues missing recommended sections, 21 issues inactive 14+ days |
| Pending migrations | PASS | `bd migrate schema --json` → applied 0, latest_version 74, status `current` |
| No conflicting remote changes | PASS | `refs/dolt/data` was `37a82217` (last pushed 2026-10-03) and unchanged across checks before push |
| Push 1 (migrated database) | PASS | `37a82217` → `9adbe46f` |
| Remote recoverability | PASS | scratch bootstrap from origin returned 34 issues with identical counts and "Restored 139 pre-upgrade audit event(s)" |
| Push 2 (reconciled database) | PASS | `9adbe46f` → `a9cec16f`; 41 issues |
| Push 3 (claims audit filed) | PASS | 43 issues; see Appendix A |
| Concurrency: 8 parallel writes | PASS | all 8 `bd create` exited 0, no stderr, on a database copy |
| Concurrency: 8 parallel reads | PASS | all 8 `bd list` exited 0, no errors |
| Claim arbitration | **FAIL** | two concurrent `bd update --claim` on one issue both succeeded because both used the same identity |
| Worktree resolution | PASS | `bd where` inside a probe worktree resolved the main repo's `.beads` via git common-dir discovery |
| Plain `bd` fails outside a workspace | PASS | verified from `/`, `~`, `~/Projects`, the beads clone |
| Hooks installed | PASS | 5 shims 1.4.0; no pre-existing hooks, `core.hooksPath` unset, no husky |
| E2E / unit suites | NOT RUN | `node_modules` absent on this machine; CI is the gate |
| Production environment values | PASS (2026-12-11, Appendix B) | read from the running container: `BILLING_ENABLED=false`; Stripe key, webhook secret, three price IDs, `ADMIN_USER_IDS`, `HUSTLE_INTERNAL_TOKEN` set; `ANTHROPIC_API_KEY` **unset** |
| Whether `src/proxy.ts` is compiled into the running build | PASS (2026-12-11, Appendix B) | production returns `307 → /login?callbackUrl=…` on both webhook paths and on `/api/games`, and serves `/api/healthz` and `/api/health/email` without a redirect — exactly the `publicPrefixes` behaviour of `src/proxy.ts:16-29,63-66` |

## 5. Issues and root causes

1. **No database on this machine.** Root cause: `.beads/.gitignore` deliberately excludes
   `dolt/`, `embeddeddolt/` and `proxieddb/`, so a fresh clone carries configuration and history
   but never the data. The data lives in `refs/dolt/data` and is only materialised by `bd bootstrap`.
2. **Push failed on first attempt.** Root cause: dolt refuses interactive credential prompts and no
   credential helper was configured for `github.com`. Fixed with a host-scoped `gh` helper.
3. **The global fallback was wrong.** A wrapper added earlier silently pointed `bd` at Hustle from any
   directory. Root cause: convenience chosen over explicitness. Removed; replaced with `hustle-bd`.
4. **Claims cannot be arbitrated between agents sharing one identity.** Root cause: `bd` arbitrates by
   actor; two processes with the same actor both succeed. Fix is procedural (distinct `--actor`).
5. **The tracker was 68–83 days stale.** Root cause: the repo went idle after v3.5.2 (2026-10-17);
   no commits since, and the only open GitHub items are two Dependabot PRs from 2026-09-25.

## 6. Lessons learned

- A committed `.beads/` directory is not a tracker; document `bd bootstrap` as the first step on a new
  machine. (Now recorded in this AAR; the skill's prerequisites section already implies it.)
- Agents must pass a distinct `--actor`/`BEADS_ACTOR`; otherwise claim arbitration is meaningless.
- `bd doctor` and `bd sql` are unavailable in embedded mode — integrity checks must use
  `--check=artifacts|conventions|pollution`, `bd ping`, `bd dep cycles` and a scratch bootstrap.
- Schema migration is one-way: after publishing migration 74, every machine must run a `bd` build that
  carries it. Older builds refuse the database.

## 7. Operational impact, including cost

- **Automations:** beads git hooks (5) now run on every commit; beads auto-backup every 15 minutes to
  `~/backups/hustle-beads/dolt` (1.3 MB of a 2.0 GB cap).
- **Footprint:** `bd` binary 163 MB in `~/.local/bin`; skill 320 KB; beads clone 192 MB after unshallow.
- **Cost delta:** none in the application. AI spend is unbounded today (see risk 2) — that is a bead, not
  a change made here.
- **Recovery objectives:** RPO improves from "none" to ~15 minutes for the tracker only. For the
  application, a nightly borg job already snapshots the production SQLite volume (§7 corrected in
  Appendix B); what is still unmeasured is RTO, and there is no rollback path in the repo
  (`hustle-pk7.11`, rescoped).

## 8. Rollback procedure and validation

- **Tracker data:** `bd backup restore /home/jeremy/backups/hustle-beads/dolt` restores the pre-push
  state; the remote can also be reset by pushing a restored database. The push path was exercised twice
  and verified by a scratch bootstrap.
- **Global config:** delete the `hustle-bd` script; no rc changes remain to revert.
- **Hooks:** `bd hooks uninstall`.
- **Permissions:** `chmod 755 .beads` reverts (not recommended).
- **Git credential helper:** `git config --global --unset credential.https://github.com.helper`.
- **Repository changes:** revert the branch opened for this work (§9).
- **Last relevant restore drill:** 2026-09-18, bead `hustle-pk7.7` — a one-time restore of production
  SQLite, integrity ok, all tables, counts matching. Measured RTO was not recorded. No drill has been run
  since.

## 9. Next steps

Dependency-ordered. Beads in the same group can run in parallel.

**Group A — unblock P0's exit gate (parallel):** `hustle-pk7.11` (rollback path + dated restore drill —
the nightly borg backup already exists, see Appendix B), `hustle-pk7.12`
(deploy gate proves the database, boot fails on migration errors), `hustle-pk7.13` (Firebase leftovers),
`hustle-pk7.9` (unused routes), `hustle-pk7.10` (Google Fonts).

**Group B — P1 safety (parallel within, after Group A):** `hustle-4dc.16` (the published privacy
policy states practices that do not exist — cheapest fix, highest legal exposure), `hustle-4dc.13`
(minors' data to the model without consent — the COPPA exposure), `hustle-4dc.11` (privacy policy +
counsel), `hustle-4dc.4`,
`hustle-4dc.5`, `hustle-4dc.7`, `hustle-4dc.10`, `hustle-4dc.12`, `hustle-4dc.14`, `hustle-4dc.15`.

**Group C — owner actions that gate P1 and P2 (not agent work):** counsel review and booking for 285/287
(287 §11); provisioning `ADMIN_USER_IDS`, `ANTHROPIC_API_KEY`, Stripe keys and price IDs; deciding when
`BILLING_ENABLED` may flip.

**Group D — P2 billing (sequential after Group C):** `hustle-rs5.1` then `hustle-rs5.2`, with
`hustle-rs5.3` (advertised plan features that are not enforced or not purchasable) alongside.

**Group E — P3 AI (sequential after `hustle-4dc.13`):** `hustle-ebv.1`, `hustle-ebv.2`, then the rest of `hustle-ebv`.

**Housekeeping:** merge the two open Dependabot PRs (#80, #81); refresh 281's checkboxes and 286's stale
sections against this report; decide whether the stale `bd-sync` mirror comments on GitHub epics #52–#58
should be removed.

## Appendix A — What is live, what is disabled, what is planned, what is claimed but untrue

Added 2026-12-11 after the claims audit. Every row was checked against the code on `main` at
`3aca6590` (v3.5.2). "Claimed but untrue" means a statement a visitor or a parent can read today that
the code does not support.

**Live in production (verified in code)**

| Capability | Evidence |
|---|---|
| Auth: register, email verification, login, reset, logout (Auth.js v5 + bcrypt) | `src/auth.ts`, `src/app/api/auth/*` |
| Athlete, game, practice, workout, cardio, meal, biometric, journal, Dream Gym, schedule, analytics | `src/app/dashboard/*`, ownership enforced in `src/lib/db/queries/*` |
| Parent PIN co-signature on a game, 14-day window, per-user rate limit | `src/app/api/verify/route.ts:58-118` |
| Account deletion and full JSON export with re-auth and rate limits | `src/app/api/account/delete`, `src/app/api/account/export` |
| Uploads: MIME + plan-size validation, traversal-safe authorized serve | `src/lib/storage/*` |
| SQLite-backed rate limits on login, register, reset, verification, PIN, game create, delete, export | `src/lib/rate-limit.ts:29-40` |
| AI strategy for a player's own Dream Gym plan (only when `ANTHROPIC_API_KEY` is set) | `src/app/api/players/[id]/dream-gym/ai-strategy/route.ts` |

**Implemented but disabled or degraded**

| Item | State | Evidence |
|---|---|---|
| Billing (checkout, portal, invoices) | Off behind `BILLING_ENABLED`; portal and change-plan are *not* gated and throw without Stripe keys | `src/app/api/billing/*`, `src/lib/stripe/client.ts:20-22` |
| Stripe webhooks | Both handlers are unreachable — `src/proxy.ts:16-29,57-61` redirects cookie-less Stripe calls to /login; two handlers share one idempotency table | `src/app/api/webhooks/stripe`, `src/app/api/billing/webhook` |
| AI recommendation endpoint | Live but has no in-handler auth, ownership check or rate limit | `src/app/api/ai/recommend/route.ts:79-113` |
| AI fallback | Returns a deterministic canned plan that is indistinguishable from model output | `src/lib/ai/workout-strategy.ts:96-115` |
| `/api/ai/feedback` | Hard-coded mock, calls no model | `src/app/api/ai/feedback/route.ts:16-30` |
| `/api/healthcheck` | Still reports `database: 'Firestore'` | `src/app/api/healthcheck/route.ts:17` |

**Planned only (designed or specified, not built)**

Coach co-sign links, parent consent flow and athlete sub-accounts (doc 287, bead `hustle-4dc.9`/`.6`),
age gate, parent controls and audit log, Free/Family tiers (doc 282), unified calendar with ICS feed,
PWA (no manifest and no service worker exist anywhere in the tree), recruiting hub, verified
recruiter accounts, video moderation pipeline, badges and challenges, native apps (the 2025 React
Native app was archived in PR #47).

**Claimed but not true — fix before the next marketing push**

| Published statement | Reality | Bead |
|---|---|---|
| "We comply with COPPA by requiring verifiable parental consent before collecting children's information" (`src/app/privacy/page.tsx:44`) | No consent flow, no consent record, no age gate; `users.isParentGuardian` defaults to false and is never set at registration; `src/lib/validations/player.ts:110-114` accepts athletes aged 5–25 | `hustle-4dc.16` |
| "Encryption of data in transit and at rest" (`privacy/page.tsx:131`) | Plain `better-sqlite3` in a Docker volume; no sqlcipher and no volume encryption in the repo | `hustle-4dc.16` |
| "Secure cloud infrastructure (Google Cloud Platform)" (`:135`, `:166`) and "Resend: Transactional email delivery" (`:167`) | A VPS with Docker and SMTP (`src/lib/smtp.ts`); the GCP/Firebase era is archived history | `hustle-4dc.16` |
| Third-party services list omits any AI provider (`:161-170`) | `src/lib/ai/workout-strategy.ts` sends a minor's name, age, position, goals, workout history, resting HR, HRV, sleep and mood to Anthropic; §2 also omits the biometric and wellness data collected | `hustle-4dc.16`, `hustle-4dc.13` |
| "Parent-controlled accounts with complete data privacy" (`src/app/(public)/page.tsx:179`) | No consent record, no age gate, undisclosed AI processing | `hustle-4dc.13` |
| "Club and high-school coaches invited to review or verify athlete activity" (`src/app/(public)/about/page.tsx:324-325`) | `/api/verify` is parent-PIN only; no route writes a `signerRole='coach'` row | `hustle-4dc.9` |
| "Start Free Trial" and a Free/Starter/Plus/Pro matrix (`page.tsx:120,249-288`) | No plan is purchasable while billing is off; `planHasFeature` is referenced only by its own test, so "Advanced analytics", "CSV export" and "Priority support" are unenforced; the Pro "CSV export" bullet is wrong — export is JSON on every plan | `hustle-rs5.3` |
| "unlock AI-powered training" / "AI-powered workout plans" (`page.tsx:105,160-161`) | Without an API key the user receives a canned plan presented as AI | `hustle-ebv.2` |

The About page is otherwise disciplined: it states the product is not a medical service, not an open
social network for minors, and that "future capabilities remain separate from current product claims
until they ship" (`about/page.tsx:38,63`). The landing page and the privacy policy are where the
claims run ahead of the code.


## Appendix B — Production verification on the VPS (2026-12-11)

Read-only checks against the running system, after Appendix A was written. Host `intentsolutions`
(167.86.106.29), container `hustle-app`, checkout `/srv/hustle` at `3aca6590` (v3.5.2), image
`sha256:93674709…` built 2026-10-17, container started 2026-12-10T20:18Z.

**The webhook defect is live.** `POST` and `GET` to `https://hustlestats.io/api/webhooks/stripe` and
`/api/billing/webhook` both return `307` with `Location: /login?callbackUrl=…`, which is what
`src/proxy.ts:63-66` emits. The allow-list behaves exactly as the source predicts: `/api/healthz` and
`/api/health/email` answer without a redirect, while `/api/games` and `/api/ai/recommend` redirect.
`/var/log/caddy/hustle-access.log` holds exactly four hits on the two webhook paths and all four are
this session's probes, so **Stripe has never delivered an event** — the endpoint is probably not
registered in the Stripe dashboard either (unverified; needs dashboard access).

**Environment, read from the container.** `BILLING_ENABLED=false`. `STRIPE_SECRET_KEY`,
`STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_ID_STARTER`, `STRIPE_PRICE_ID_PLUS`,
`STRIPE_PRICE_ID_PRO`, `ADMIN_USER_IDS` and `HUSTLE_INTERNAL_TOKEN` are set.
`ANTHROPIC_API_KEY` is **not** set, which means (a) every user today receives the canned plan from
`src/lib/ai/workout-strategy.ts:96-115` while the landing page advertises AI-powered training, and
(b) the minors'-data-to-Anthropic exposure in `hustle-4dc.13` is latent rather than active until a key
is provisioned.

**Correction to the earlier audit: production SQLite is backed up.** `borg-backup.timer` runs daily at
02:00 UTC (last run 2026-12-10) and `/usr/local/sbin/borg-backup.sh:369` snapshots
`/var/lib/docker/volumes/hustle_hustle-data/_data/hustle.db` from the container into the borg dump
directory. The earlier statement that production has "no backup job" was wrong: the job exists on the
VPS and is simply invisible from the repository. `hustle-pk7.11` has been rescoped to what is actually
missing — a rollback path, a dated restore drill and a measured RTO.

**Other observations.** `hustle-trial-reminders.timer` is installed and active. `.env` on the VPS was
modified 2026-12-10 14:17 CST and the container restarted 11 hours later; that change is not recorded
anywhere in the repository.

