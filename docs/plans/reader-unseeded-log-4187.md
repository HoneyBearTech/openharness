# Plan: say why a stored history never loads (upstream issue #4187)

This plan is for the fork only. The fix goes upstream on its own branch, without this file.

## What Sean asked for

"Check the next three", then "yes to both, go ahead": fix upstream issue
[#4187](https://github.com/autonomous-ai/openharness/issues/4187) on this fork, for Sean to
send upstream.

## What we found

- Four engine readers (Devin, OpenCode, Kilo, Hermes) load an agent's stored history once, then
  follow new activity. If the store never answers (always locked, or always too slow), the reader
  tries again every second forever and the agent's pane stays empty. No log line says why. That
  breaks upstream's rule "failures are seen" (AGENTS.md standard 6).
- Each reader has the same spot: `seed()` returns early when the store did not answer
  (for example `cli/src/engines/kilo/reader.ts:159-164`), and `tick()` calls `seed()` again
  while the reader is unseeded (`kilo/reader.ts:233`).
- There is already one shared "say it once" log helper for these readers, `oversizeRow` in
  `cli/src/lib/sqlitePage.ts:176`, with the log style `[engine] <short session id> <what> · <why>`.
- The code is outside the protected daemon core. It runs in the engine worker process.
- No one upstream is working on it. It is labelled P2 ("community first"). On 2026-11-12 a
  maintainer paused it while other work finished, so Sean asks on the issue whether it is
  still paused before opening the upstream pull request.

## What we'll change

1. **One shared helper next to `oversizeRow` in `cli/src/lib/sqlitePage.ts`.** Each reader gets its
   own small tracker from it, not one shared list, so a reader that is closed and opened again
   starts fresh. The tracker counts the times the reader tried to load the history and the store
   did not answer. That is the first try when the reader starts, then one try per one-second poll.
   One try can be several database reads, so it counts tries, not reads.
   - After 30 such tries in a row (about 30 seconds), it logs one line to the daemon's log with the
     engine name and the short session id, in the same style as `oversizeRow`. The line has no
     file path and no SQL.
   - When the reader later loads the history, it logs one more line, and only if the first line
     was logged.
   - Each line is said only once per reader.
   - Checked by a new unit test for the helper in `cli/src/lib/sqlitePage.spec.ts`: the count,
     saying each line once, and no path in the line. The test sits outside the file's
     built-in-SQLite block, because the helper needs no database.
2. **Wire the helper into the four readers' `seed()`.**
   - The four files are `cli/src/engines/devin/reader.ts`, `opencode/reader.ts`, `kilo/reader.ts`
     and `hermes/reader.ts`.
   - Each gets two or three lines: count a miss when the store did not answer, and report when the
     history finally loads.
   - Checked by a new case in each reader's own spec. The case mocks a store that never answers,
     drives the reader with `start()` and `poll()` (no timers, no fixed sleeps), and checks:
     no line before the 30th try, one line at the 30th, still one line after a few more tries,
     then one recovery line once the store answers, and no more after that.
   - Each case resets its mock afterwards, so a failing case can't affect the next one.
   - Each new test is run first without the fix to show it fails, then with the fix to show it
     passes.
3. **Run upstream's own checks on this machine.** In `cli/`:
   - The typecheck: `npx tsc --noEmit`.
   - The four reader specs and `src/lib/sqlitePage.spec.ts`.
   - `src/architecture.spec.ts`, because `lib/sqlitePage.ts` is shared, and
     `src/architecture.failureLogs.spec.ts`, which checks every daemon log line for paths, error
     text and other content.
   - The full CLI suite once, as upstream's PR CI will run it.
   - From the repo root, upstream's local-checks script: `python3 scripts/local-checks.py --run`.
     No local-only check covers these files, so it should say none is required. The PR says so.
   - All of these run with the Node version upstream's CI uses (24.22.2) and the sqlite3 tool, so
     none of the reader tests skip.

## Contribution rules that apply (upstream CONTRIBUTING.md, AGENTS.md, PR template)

- One task, one pull request against `main`, saying `Closes #4187`.
- The smallest change that does the task. Nothing left behind, no new option or setting.
- A test that fails first, at the layer where the behaviour lives. No fixed sleeps.
- Nothing goes into the daemon core (`cli/src/core/`).
- No secrets, paths or personal content in log lines.
- Names and wording follow upstream's naming system and the existing log style.
- Comments say why.
- The PR description follows upstream's template: what it helps someone do, how to try it, and
  what was verified. It names the commit, the OS (Linux), the Node version and the
  `local-checks.py` output, and says what was not run (macOS, real engines).
- Don't start extra CI runs or push again just to re-run a check.
- After approval here, the fix alone is put on a branch from upstream `main`. Sean opens the
  upstream pull request himself.

## Who's on it

Engineer, then QA, Security Officer and Auditor in parallel. Plan review before this PR.
Plain-English check before the final approval.

## Risks

- The maintainers paused this issue on 2026-11-12. They may not want it yet, or may be slow to
  review it. Sean asks on the issue first.
- The 30-read threshold is the issue's own example. The maintainers may prefer another number.
  It is one constant and easy to change.
- A load that fails with an unexpected error (not a "no answer") is still caught and ignored as
  today, and is not counted. The issue asks only about a store that never answers.
- Not tested on macOS or Windows, and not with a real engine. The change is plain logging in
  shared code, with no platform-specific code.

## Out of scope

- Fixing why a store stops answering. That is the engine's or the disk's problem. This change
  only makes it visible.
- The other engine readers, which don't use this seed path.

## Result (2026-12-02)

- **Shipped on this branch:** 2ffb6b2b8, a shared `unseededLog` tracker in
  `cli/src/lib/sqlitePage.ts`, wired into the four readers' `seed()`, with a helper spec and one
  case per reader spec.
- **Checks:** the plan review found four gaps, all folded into the plan before approval. QA passed:
  the new tests fail before the change and pass after, and the typecheck, architecture specs and
  local checks pass. Security was clear, and the audit approved with no findings.
- **Full suite on this machine:** 36 spec files fail, the same files with the same counts with and
  without the change. The causes are this machine (umask 0002, no `zip`, macOS-only cases).
- **Upstream branch:** `fix-reader-unseeded-log-4187`, the fix alone cherry-picked onto upstream
  `main` bbe4d48a1. Its specs pass there (226 tests), and upstream's local checks say none is
  required.
- **Decisions:**
  - Count tries, not database reads, because one try can be several reads.
  - Keep a tracker per reader rather than a module-level set, so a reader opened again starts
    fresh.
  - A `seed()` that throws is left as before: the issue asks only about a store that never answers.
- **Rejected findings:** none. QA's should-fix (a throw is not counted) was already in the plan's
  Risks, and it is stated in the upstream description as a known limit.
- **Open:** upstream paused #4187 on 2026-11-12. Sean asked on the issue on 2026-12-02 whether that
  still holds; no answer yet.
