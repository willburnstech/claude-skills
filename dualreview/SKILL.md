---
description: Two independent review passes (Claude + Codex adversarial) merged into one pre-merge verdict, bucketed Blocker / Should-fix / Nice-to-have with plain-English impact. Accepts one or many PRs.
argument-hint: '[<PR|PR url|branch> ...] [--comment] [--quick] [focus text]'
allowed-tools: Read, Glob, Grep, Bash(git:*), Bash(gh:*), Bash(codex:*), Bash(node:*), Bash(cd:*), Task, AskUserQuestion
---

# /dualreview — dual-AI pre-merge review

Run **two independent reviews** of the same change — Claude's own pass and an adversarial Codex pass — then **merge them into one verdict** that tells the user exactly what must be fixed before merging to production versus what is merely worth fixing. Every finding is explained in **plain English** (what real-world problem it prevents), not just code-speak.

Raw arguments: `$ARGUMENTS`

This command is **review-only**. Do not fix code, apply patches, push, or change branches. Report only. (The user runs `--comment` to publish; nothing else is written.)

---

## Step 0 — Parse arguments & resolve scope

Parse `$ARGUMENTS`:
- **One or more** bare integers / GitHub PR URLs → **PR mode** (multi-PR supported — see below).
- `--comment` → after producing each verdict, also post it to that PR (PR mode only).
- `--quick` → run the lighter Claude pass (see Step 2). Default is the thorough pass.
- Anything else → free-text **focus** to weight both reviewers toward (e.g. "auth", "the migration", "race conditions").
- No PR and no branch given → review the **current branch vs its base**, falling back to the **working tree** if the branch has no diff.

**Multiple PRs:** if more than one PR is given (e.g. `/dualreview 142 145 150`), treat them as a **batch**. Run the full Steps 1–6 pipeline **independently per PR** — each PR gets its own diff file (`/tmp/dualreview_diff_<n>.txt`), its own guardrail load (PRs may live in different sub-repos), its own two passes, and its own bucketed verdict. Do PRs sequentially unless they are in different repos, in which case they may run in parallel. Keep verdicts clearly separated by PR header. The same `--comment` / `--quick` / focus flags apply to every PR in the batch.

**Pick the right git repo first.** This may be a multi-repo workspace where the cwd is NOT a git repo (e.g. a sandbox root with `Backend/`, `Frontend/`, `Admin/` sub-repos). Resolve the actual repo directory before any `git`/`gh`/`codex` call:
1. If a PR is given, find which sub-repo's `gh` remote owns it (try `gh pr view <n>` from each candidate repo dir, or match the PR's repo to a local clone).
2. Otherwise use the git repo containing the current changes.
3. Run every `git`, `gh`, and `codex` command **from that repo directory** (`-C <repo>` for codex; `cd <repo> && …` for git/gh).

Build the diff once and reuse it:
- PR mode: `gh pr diff <n> --patch > /tmp/dualreview_diff.txt` (from the repo dir). Also capture `gh pr view <n> --json title,body,baseRefName,headRefName,files,additions,deletions`. The diff is computed server-side by GitHub, so it is correct regardless of local git state (stale `main`, dirty tree, wrong branch).
- Branch mode: `git diff <base>...HEAD > /tmp/dualreview_diff.txt` (base = the PR base, else the repo's default branch).
- Working-tree fallback: `git diff HEAD > /tmp/dualreview_diff.txt`; if still empty, `git diff HEAD~1 HEAD`.

If the resolved scope is genuinely empty, say so and stop — do not invent work.

**Pin source to the PR's real code (PR mode — critical for correct verification).** The diff is always right, but Step 2/4 verification reads *files on disk*. If the local tree is stale or on another branch, findings get validated against the wrong code. So do NOT trust the current working tree for PR review. Instead, materialise the PR's exact head in an isolated, read-only checkout that never disturbs the user's branch or uncommitted work:
1. `git -C <repo> fetch <remote> pull/<n>/head` (remote = the one that owns the PR; usually `origin`).
2. `git -C <repo> worktree add --detach /tmp/dualreview_pr<n> FETCH_HEAD` — a throwaway worktree at the PR head. This leaves the user's checkout and dirty files completely untouched.
3. Use `/tmp/dualreview_pr<n>` as the **source-of-truth path** for all file reads (Step 2/4) and as `codex -C /tmp/dualreview_pr<n>` (Step 3).
4. After the verdict, clean up: `git -C <repo> worktree remove --force /tmp/dualreview_pr<n>`.
- If the worktree can't be created (shallow clone, fetch denied, perms), fall back to verifying against the **patch text only** and state explicitly in the verdict: "Verified against the diff patch, not a full PR checkout — confirm locally before merge." Never silently validate against a stale tree.
- Never run `gh pr checkout` / `git checkout` on the user's working branch to do this — that would clobber uncommitted work. Worktree only.

**Branch / working-tree mode:** read the tree as-is (that's the point — reviewing local changes). But open the verdict with exactly what was reviewed so the user can catch a wrong-scope run: current repo, branch name, base ref, whether the tree is dirty, and whether HEAD is behind its base (`git fetch` then `git rev-list --left-right --count <base>...HEAD`). If HEAD is behind base, warn that the review may miss conflicts with newer base code.

**Ingest the PR's own history & conversation (PR mode).** A PR is usually not a fresh change — it has been commented on and fixed already. Read that context so the review builds on it instead of repeating it:
- Commits in the PR: `gh pr view <n> --json commits` — note whether later commits look like fix-ups responding to feedback.
- Review threads + comments: `gh pr view <n> --json reviews,comments` and inline review comments via `gh api repos/<owner>/<repo>/pulls/<n>/comments`. Capture each prior point: what was raised, by whom, and whether it's marked resolved/outdated.
- Your own prior runs: check if a previous `/dualreview` verdict was already posted (look for its heading in the comments). If so, this is a re-review — diff against it.

Use that context three ways (applied in Steps 4–5):
1. **Don't repeat settled points.** If a finding was already raised and resolved, or the dev/maintainer explicitly called it intentional, drop it or demote it to FYI with a note ("raised earlier, marked intentional").
2. **Verify prior fixes actually landed and work.** For each earlier review comment that asked for a change, check the current head code: is the fix present AND correct? Surface these as a dedicated follow-up list — `✅ fixed correctly`, `⚠️ fix incomplete/incorrect`, or `❌ still unaddressed`. An unaddressed prior reviewer request that is genuinely a problem is **blocker-grade** (a human already flagged it).
3. **Avoid duplicate noise on the PR.** When `--comment` is set and a prior `/dualreview` comment exists, post only what changed (new or now-resolved findings), not a full re-paste.

## Step 1 — Load project guardrails (this is what makes it project-aware)

Before reviewing, gather the rules this codebase must obey so violations can be **elevated to Blocker**:
- Read the **root `CLAUDE.md`** and any `CLAUDE.md` in directories the diff touches.
- Skim other guardrail docs if present: `README.md`, `agents.md`, `docs/` security/architecture/runbook files, `DEV_JOURNAL.md`.
- Extract the project's hard invariants into a short checklist you will test the diff against. Treat any explicit project rule as **blocker-grade** when violated.

Always layer these **universal high-stakes checks** on top, regardless of project:
- Auth / permissions / multi-tenant or workspace isolation / trust-boundary bypass.
- Secrets, keys, or service-role / admin credentials reachable from the browser or committed to the repo.
- Data loss, corruption, duplication, irreversible state; migration hazards and schema drift across coupled repos.
- Rollback safety, retries, partial failure, idempotency, race conditions, ordering, stale state.
- Empty-state / null / timeout / degraded-dependency behavior; observability gaps that would hide a failure in production.
- Anything that behaves differently between sandbox/staging and production (wrong project ref, wrong env, wrong remote).

## Step 2 — Pass A: Claude's own review (independent)

Review the diff yourself. Default (thorough) = fan out parallel `Task` agents, each returning findings with a reason tag; `--quick` = do a single focused pass inline.

Thorough agents:
- **A1 — Project rules:** does the diff violate any invariant from the Step 1 checklist? Cite the exact CLAUDE.md / doc line.
- **A2 — Bugs:** read only the changed hunks; flag real logic/correctness bugs. Big issues, not nitpicks.
- **A3 — History:** `git log`/`git blame` on the touched code — does the change reintroduce a past bug or contradict why the code was written?
- **A4 — Prior PRs / comments:** earlier PRs touching these files — do past review comments apply again here?
- **A5 — Blast radius:** for shared/coupled code (schemas, shared tables, config maps, env), does the change need a matching update elsewhere that the diff is missing?

Weight every agent toward the user's focus text if given.

## Step 3 — Pass B: Codex adversarial review (independent second model)

Run Codex from the repo directory with an **adversarial stance** — its job is to break confidence in the change, not validate it. Use the user's trusted invocation:

```
codex exec -m "gpt-5.5" -c 'model_reasoning_effort="xhigh"' -c 'service_tier="fast"' --dangerously-bypass-approvals-and-sandbox -C "<repo dir>" "You are a READ-ONLY adversarial code reviewer. Read /tmp/dualreview_diff.txt (a git diff/PR patch) and try to find the strongest reasons this change should NOT ship yet. Default to skepticism; assume it can fail in subtle, high-cost, or user-visible ways until evidence says otherwise. Give no credit for good intent or likely follow-up work. Prioritise: auth/permissions/tenant isolation; data loss/corruption/irreversible state; rollback/retry/partial-failure/idempotency; races/ordering/stale state; empty-state/null/timeout/degraded-dependency; migration & schema-drift hazards; prod-vs-staging divergence; observability gaps. You MAY read files and run tests to verify, but you must NOT edit/delete files, change branches, push, reset, revert, or run any destructive or network-mutating command — strictly READ and REPORT. For each finding give: file + line(s), what can go wrong, why this code path is vulnerable, likely impact, a concrete fix, and a confidence 0-1. Prefer one strong finding over several weak ones; if it looks safe, say so. User focus (weight heavily if present): <FOCUS or 'none'>. Context on the change: <ONE-LINE SUMMARY>."
```

If the `codex` CLI is unavailable, note that Pass B was skipped and continue with Pass A only — never block the whole review on Codex.

## Step 4 — Validate, then merge

**Validate before trusting anything — both passes, especially Codex.** Codex runs with limited project context and will sometimes invent issues or overstate severity on intentional design choices. For every candidate finding from either pass:
- Open the actual source **from the pinned PR checkout** (`/tmp/dualreview_pr<n>` in PR mode; the working tree in branch mode) and confirm the issue is real on **lines this diff changed** (not pre-existing, not a misread). Do not read the user's possibly-stale working tree for PR-mode verification.
- Check it against the Step 1 guardrails and project intent — is it a genuine violation or a misunderstanding?
- Drop pure style/naming/nitpicks, lint/typecheck/compiler-caught items, and unverifiable speculation. Assume CI runs build/lint/type separately.

Then merge:
- **Deduplicate** findings the two passes share. A finding flagged by **both** Claude and Codex is high-confidence — mark it `[both]`. Single-source survivors are `[claude]` or `[codex]`.
- Score each survivor's confidence (0–100). Keep only ≥ ~70; below that, list at most briefly under a "low-confidence / FYI" line.

## Step 5 — Bucketed verdict (the output)

Lead with a one-line **ship / no-ship** call and the blocker count. Then three buckets. **Each finding must include a plain-English impact line** — what breaks for a real user or the business if it ships — before any code detail.

```
## Dual review — <repo> <PR #/branch>  ·  <N> blockers, <M> should-fix
Verdict: ❌ Not ready to merge   (or ✅ Ready — no blockers)

### 🔴 Blockers — fix before this merges to production
1. <short title>  [both | claude | codex]  ·  conf NN%
   Impact (plain English): <what goes wrong for a user / the business>
   Where: <path:line>
   Fix: <concrete change>
   Rule: <CLAUDE.md / doc quote, if a project-rule violation>

### 🟡 Should-fix — real bugs, safe to merge but fix soon
… same shape …

### 🟢 Nice-to-have — improvements, not blocking
… same shape, terse …

### 🔁 Prior-review follow-up — only when the PR already had review comments/fixes
- ✅ <earlier point> — fixed correctly in <commit/file>.
- ⚠️ <earlier point> — fix attempted but incomplete: <why>. (→ also listed as Should-fix/Blocker above)
- ❌ <earlier point> — still unaddressed. (→ Blocker if it's a real problem a reviewer already raised)
```

Bucket rules:
- **🔴 Blocker** = violates a project guardrail, OR hits a universal high-stakes check (auth/isolation/data-loss/secrets/migration/prod-divergence), OR a correctness bug on a path users will hit. These are the "must do before merge to prod" list.
- **🟡 Should-fix** = a real, verified bug or risk that won't corrupt data or breach access — worth fixing but not merge-blocking.
- **🟢 Nice-to-have** = robustness, clarity, or efficiency wins.

If both passes came back clean, say so plainly: "No blockers. Checked project guardrails, auth/isolation, data safety, and the changed logic." Note if Pass B (Codex) was skipped.

**Batch roll-up (multi-PR only):** after all PRs' individual verdicts, print one summary table so the user can triage at a glance — least work first:

```
## Batch summary
| PR     | Repo     | Verdict        | 🔴 | 🟡 | 🟢 |
|--------|----------|----------------|----|----|----|
| #142   | Frontend | ❌ 2 blockers  | 2  | 3  | 1  |
| #145   | Admin    | ✅ ready       | 0  | 1  | 0  |
| #150   | Backend  | ❌ 1 blocker   | 1  | 0  | 2  |
Merge-ready now: #145. Needs work before prod: #142, #150.
```

## Step 6 — Optional publish

Only if `--comment` was passed AND in PR mode: post the bucketed verdict to the PR via `gh pr comment <n> --body …` (from the repo dir). Keep it brief, no emojis-only noise, link files with full-SHA GitHub URLs. Otherwise write nothing to GitHub.

Finally, ask the user if they want to act on any blockers (this command never edits code itself).
