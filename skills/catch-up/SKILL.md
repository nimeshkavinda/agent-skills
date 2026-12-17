---
name: catch-up
description: Assess an old thread and recommend whether to drop or continue the work. Use when the user says "catch up" or "catch me up" on a thread they left days ago. For what changed in the current chat since the user's last message, use ketchup.
---

# Catch up

"Catch up" alone requests a read-only assessment. Check live GitHub and the
latest default branch without changing the user's checkout or refs. If you
can't verify something, say what's missing.

## Assess the work

- Was our PR already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed, or
  obsoleted by newer architecture)?
- Is a core teammate already further along (merged fix or further-along open
  PR)?
- Is it still significant enough to deserve the user's attention?

Recommend **DROP** only when the evidence is clear. Recommend **CONTINUE** when the
work is still needed or when dropping is a borderline call.

Lead with the recommendation and why. Link the PR or issue, summarize live
CI and review status, and list what's left. Name the proposed actions and
their targets. Stop here unless the user explicitly approved specific actions.

## Act only within the user's approval

Skip any step the user hasn't approved. Approval to close a PR doesn't cover
posting a comment, closing an issue, cleaning up resources, stopping a watch
or settling the thread. Never merge or close a teammate's PR. Use
`leaving-pr-comments` for every GitHub comment.

### Drop

1. **Close:** Close this thread's open PR(s) and obsolete issues we opened.
   If closing in favor of a teammate's *open* PR, leave
   the shared bug/feature issue open for their PR to close.
2. **Notify:** If closed in favor of a teammate's open PR, comment on their PR
   saying ours (link it) was closed in favor of theirs and asking them to let
   the user know directly if theirs won't merge.
3. **Clean up:** Stop task-started processes and resources (dev servers,
   watchers, tunnels, preview processes, temp databases/branches) strictly by
   recorded handle (task ID, PID after checking its command line, DB/branch
   name), never by port, process name, or pattern. Leave shared data,
   unhandled items, and user-owned dirty worktree files untouched and note
   them. Call `unwatch_pull_request` only if the user approved stopping
   the watch.
4. **Settle:** If all required steps succeeded, call `t3_thread_organize`
   with `settle` as your last tool call when in T3 Code, then post a brief
   receipt. On any failure, report the blocker and leave the thread unsettled.

### Continue

Approval to rebase locally doesn't authorize a push. Use `modernize` for a
PR only when the user explicitly approves both the rebase and the branch
update with `--force-with-lease`. Never force-push a shared branch. If
`modernize` recommends REWORK, stop and describe the smallest viable rewrite.

For an approved local rebase, rebase only a clean branch onto the latest
base. Leave dirty edits untouched. Report what changed and what's left.
