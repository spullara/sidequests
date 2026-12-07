---
name: sidequests
description: Turn idle wait time into productive background work ("sidequests") while waiting on hooks, PR/MR monitors, long-running scripts, subagents, timers, or external responses. Use this skill whenever you register a hook, monitor, watch, or async wait and would otherwise sit idle, OR whenever the user mentions sidequests, idle-time housekeeping, background cleanup, or staying productive while waiting. Covers safe task-relevant web research, repository exploration, comment cleanup, README and doc updates, small housekeeping, immediate abandonment on wakeup, and tracking progress in a Sidequests note.
---

# Sidequests

Use idle wait time productively without ever getting in the way of the main task.

A **sidequest** is a small, useful piece of work—housekeeping, repository exploration, task-relevant web research, comment cleanup, or updating docs like `README.md`—that improves the task or repository but is too small to justify its own human prompt. Sidequests happen while a hook, monitor, build, test suite, or subagent watch is waiting, and they pause or drop the instant real work wakes you up.

**Core principle: the main task always wins.** Sidequests are opportunistic, low-risk, and interruptible. A good sidequest makes the user glad you used the spare minutes; a bad one delays the main task, breaks the working tree, or adds surprise churn to a diff.

---

## When to Run a Sidequest (and When Not To)

Start a sidequest when:
- You have registered a background hook (`ws.hook.schedule`), PR/MR monitor (`ws.pr.monitor` / `ws.mr.monitor`), script monitor (`ws.script.monitor`), subagent watch (`ws.agent.watch`), event subscription, or timer, and the wait will last long enough to do something meaningful.
- You are waiting on a slow external condition (CI, review, build, deployment, another agent) and have no other blocking main-task step to run right now.

Skip sidequests and simply wait when:
- The hook or command will finish in a few seconds.
- You are blocked on a human decision, missing credentials, or broken environment and need to hand control back cleanly.
- Nothing genuinely useful is left to do—resting idle is always better than inventing busywork.

---

## Choosing a Safe Sidequest

Match the sidequest to your current git and workspace state so you never interfere with running checks, open reviews, or other agents.

### Tier 1 — Read-only & zero-diff (safe during *any* wait)
Prefer Tier 1 whenever CI is running, a PR/MR is open for review, or other agents are editing the same workspace. These produce zero git diff and can be abandoned cleanly at any second.

- **Web research for the current task**: Look up documentation, release notes, API caveats, error messages, migration guides, or known upstream bugs related to what you are building or debugging. Distill concrete takeaways and links into notes.
- **Repository reconnaissance**: Look at what else is going on in the repository—recent commits, other branches, sibling modules, related tests, TODOs/FIXMEs, build configs, CI workflows, or conventions—so your main work fits local patterns and avoids surprises.
- **Audit and prep**: Re-read your current diff with fresh eyes for subtle edge cases, error paths, security pitfalls, or rollback risks. Sketch the next step you will take once the hook fires.
- **Drafting in notes**: Draft `README.md` updates, changelog entries, PR descriptions, or follow-up proposals inside notes without modifying tracked files yet.

### Tier 2 — Scoped local polish (safe during active development)
Use Tier 2 only when the branch is still in active development (not sitting under CI or PR review) and no other active agent owns the files you plan to touch.

- **Comment cleanup**: Remove stale, misleading, or commented-out code comments in files around your work; tighten verbose comments or add a brief note where a non-obvious invariant genuinely needs one.
- **README and docs sync**: Update `README.md`, setup instructions, usage examples, or inline docs to reflect changes already made on this branch.
- **Local housekeeping**: Fix clear typos, remove unused imports or dead local helpers in the area you are working in, or tidy small inconsistencies noticed during the main task.

### Off-limits for sidequests
Avoid these during waits because they carry high blast radius, surprise reviewers, or stall resumption:
- Broad refactors across unrelated modules, mass reformatting of untouched files, dependency upgrades, or public API changes.
- Editing tracked files on a branch with an open PR under review or CI in flight (log the edit as a `Queue` item in the `Sidequests` note instead of mutating the branch mid-review).
- Touching files another active subagent is editing.
- Running heavy builds, test suites, or package installs that compete for lockfiles, ports, or build caches with the script you are waiting on.
- Pushing branches, merging PRs, or taking external actions the user did not ask for.

---

## The Interruptible Sidequest Loop

Because hook wakes and notifications are delivered between turns (or queued until you yield), never lock yourself into a long, uninterrupted chain of sidequests. Work in short, checkpointed slices so the main task can reclaim you quickly.

1. **Confirm your wait is active first.** Make sure your hook, monitor, or watch is actually registered before starting any sidequest.
2. **Pick one small slice.** Check the `Sidequests` note first for a paused item (`In Progress`) or a queued idea (`Queue`). Otherwise pick one concrete item that fits the current tier (Tier 1 or Tier 2) and takes roughly 1–3 minutes of work.
3. **Bookmark it before starting.** Add or update the single `In Progress` entry in the `Sidequests` note so context is not lost if you get pulled away.
4. **Keep edits atomic and yield.** Make small, self-contained edits that leave the repository valid after each step. Finish **one** slice, update the `Sidequests` note, and end the turn rather than grinding through an entire backlog in one turn (and never poll or sleep to check your hook). Yielding promptly ensures queued notifications and hook wakes are delivered without delay.
5. **Abandon immediately on notification.** The moment a hook dispatches, a monitor wakes you, a subagent reports back, or the user messages you:
   - Stop the sidequest right where it is—do not try to squeeze in "one last file."
   - Leave the working tree clean and safe: if a Tier 2 edit is half-finished or would break tests/compilation, revert it immediately and record the idea in the `Sidequests` note instead of carrying broken state into the main task.
   - Update `Resume point` in the `Sidequests` note (or move the item to `Parked / Abandoned` if it is no longer relevant).
   - Switch full attention back to the main task.
6. **Resume on the next wait.** The next time you have a hook waiting, read the `Sidequests` note first and continue from `Resume point` or promote the next queued item.

---

## Tracking Work in a `Sidequests` Note

Keep a single, lightweight `Sidequests` note so paused work, research findings, and cleanup ideas persist across waits without cluttering the main Spec or the repository.

### Where to store it
- **With workspace notes (`ws.note`)**: Check for an existing note first with `ws.note.list("sidequests")` (or check `ws.note.list()` for a note titled `Sidequests`). Create it lazily with `ws.note.create("Sidequests", content, ["sidequests"])` only once you have an item or finding worth tracking. Update it incrementally with `ws.note.edit` or `ws.note.add`.
- **Without workspace notes**: Keep the same markdown structure in a private scratch file (such as `$TMPDIR/sidequests.md`). Do not commit a scratch tracking file into the user's repository.

### Template
Keep entries brief—spending more time maintaining the note than doing the sidequest defeats the purpose. Hold at most one item in `In Progress`.

```markdown
# Sidequests

## In Progress
- **[Short title]** *(Tier 1 | Tier 2)* — Why it helps.
  - Done: Brief summary of completed slice.
  - Resume point: Exact file:line, URL, or next concrete step.

## Queue
- [ ] **[Short title]** *(Tier 1 | Tier 2)* — 1-line scope and value.

## Findings
- **[Topic]** — Actionable takeaway + source URL or repo path.

## Done
- [x] **[Short title]** — Outcome (`note-only` or files touched).

## Parked / Abandoned
- **[Short title]** — 1-line reason dropped so it is not retried.
```

When a finding in `Findings` directly informs the main task, fold the takeaway into your main work or Spec so it is not buried.

---

## Transparency and Handoff

- Do not interrupt the user just to announce that you started a sidequest.
- When you next report on the main task (or wrap up), briefly mention any repository edits made during sidequests—keep them visible, clean, and easy to review or revert—and share any research findings that shaped a decision.
- If the `Sidequests` note holds useful unstarted follow-ups at the end of the session, link the note briefly rather than dumping every queued item into chat.

---

## Examples

**Waiting on CI for an open PR**
- *Good (Tier 1)*: Search the web for a deprecation warning spotted in the build log, read a neighboring test file to see how fixtures are structured, and record both takeaways under `Findings` in the `Sidequests` note.
- *Avoid*: Cleaning up comments across 8 files and committing to the PR branch while CI is running, which re-triggers CI and adds noise to the review diff.

**Waiting on a delegated subagent building an API endpoint**
- *Good (Tier 2)*: Update `README.md` with the new CLI flag you already finished earlier, remove two stale comments in your own module, mark both done in `Sidequests`, and yield so the subagent's completion wake arrives promptly.
- *Avoid*: Editing files inside the API directory the subagent is working on, or running the full test suite while the subagent is using the same build cache.

**Hook wakes you mid-sidequest**
- *Good*: You are halfway through reorganizing a section of `README.md` when the build hook fires with a test failure. Revert the unfinished edit (or keep only the already-complete paragraph), write `Resume point: finish Configuration table in README.md` in `Sidequests`, and immediately investigate the test failure.
- *Avoid*: Finishing the rest of the `README.md` rewrite before looking at the hook alert.
