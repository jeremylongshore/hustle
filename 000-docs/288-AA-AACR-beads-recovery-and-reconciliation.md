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
commercial readiness. Seven new beads were filed under the existing epics — no competing roadmap.

## 2. Scope — planned, completed, deferred

**Completed**

- Installed `bd` 1.4.0 (checksum-verified upstream release) and the upstream beads skill.
- Recovered the database with `bd bootstrap`; backed it up; verified integrity; pushed twice.
- Verified remote recoverability with a scratch bootstrap from origin.
- Removed the global Hustle fallback from `~/.bashrc` and `~/.zshrc`; added an explicit `hustle-bd` shortcut.
- Installed the five missing beads git hooks; corrected `.beads/` to mode 0700.
- Tested read/write concurrency and claim arbitration; tested worktree resolution.
- Reconciled beads: 1 closed, 6 notes, 1 priority change, 7 new beads, 1 new dependency.
- Audited roadmap docs, GitHub history and production readiness (three parallel read-only audits).

**Deferred / not done**

- No application code was changed; every production defect is filed as a bead, not fixed.
- No staging environment exists (286:81), so nothing was verified against a staging copy.
- Production environment values could not be read from this machine (see §4 BLOCKED).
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
| Concurrency: 8 parallel writes | PASS | all 8 `bd create` exited 0, no stderr, on a database copy |
| Concurrency: 8 parallel reads | PASS | all 8 `bd list` exited 0, no errors |
| Claim arbitration | **FAIL** | two concurrent `bd update --claim` on one issue both succeeded because both used the same identity |
| Worktree resolution | PASS | `bd where` inside a probe worktree resolved the main repo's `.beads` via git common-dir discovery |
| Plain `bd` fails outside a workspace | PASS | verified from `/`, `~`, `~/Projects`, the beads clone |
| Hooks installed | PASS | 5 shims 1.4.0; no pre-existing hooks, `core.hooksPath` unset, no husky |
| E2E / unit suites | NOT RUN | `node_modules` absent on this machine; CI is the gate |
| Production environment values | BLOCKED | `BILLING_ENABLED`, `ANTHROPIC_API_KEY`, `ADMIN_USER_IDS`, `HUSTLE_INTERNAL_TOKEN`, `STRIPE_*` live on the VPS |
| Whether `src/proxy.ts` is compiled into the running build | BLOCKED | no `.next`/`node_modules` here; E2E asserts login redirects, which is consistent with the proxy being active but is not proof |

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
- **Recovery objectives:** RPO improves from "none" to ~15 minutes for the tracker only. Application RPO/RTO
  are unchanged and remain unmeasured: production SQLite has no backup job and no rollback path
  (`hustle-pk7.11`).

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

**Group A — unblock P0's exit gate (parallel):** `hustle-pk7.11` (backup + rollback), `hustle-pk7.12`
(deploy gate proves the database, boot fails on migration errors), `hustle-pk7.13` (Firebase leftovers),
`hustle-pk7.9` (unused routes), `hustle-pk7.10` (Google Fonts).

**Group B — P1 safety (parallel within, after Group A):** `hustle-4dc.13` (minors' data to the model
without consent — the COPPA exposure), `hustle-4dc.11` (privacy policy + counsel), `hustle-4dc.4`,
`hustle-4dc.5`, `hustle-4dc.7`, `hustle-4dc.10`, `hustle-4dc.12`, `hustle-4dc.14`, `hustle-4dc.15`.

**Group C — owner actions that gate P1 and P2 (not agent work):** counsel review and booking for 285/287
(287 §11); provisioning `ADMIN_USER_IDS`, `ANTHROPIC_API_KEY`, Stripe keys and price IDs; deciding when
`BILLING_ENABLED` may flip.

**Group D — P2 billing (sequential after Group C):** `hustle-rs5.1` then `hustle-rs5.2`.

**Group E — P3 AI (sequential after `hustle-4dc.13`):** `hustle-ebv.1`, `hustle-ebv.2`, then the rest of `hustle-ebv`.

**Housekeeping:** merge the two open Dependabot PRs (#80, #81); refresh 281's checkboxes and 286's stale
sections against this report; decide whether the stale `bd-sync` mirror comments on GitHub epics #52–#58
should be removed.
