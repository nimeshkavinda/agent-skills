---
name: council
description: Have models from other providers review a diff in rounds until they approve. One reviewer by default, three providers with scores for "council 3" or risky changes. Use for "council", "sol loop", "cross-review", or "second opinion on this diff".
---

# Council

Reviewers from other providers catch what your own model misses. Run them read-only, verify what they find, fix the real bugs, and repeat until they approve.

## Pick the size

- **One reviewer** (default, also "sol loop"): the latest flagship from a provider other than yours, at high reasoning effort. Use it for everyday PRs.
- **Three reviewers** ("council 3", "full council", or a change that touches auth, payments, permissions, data loss, migrations or concurrency): one flagship from each of three providers, such as Claude Opus, GPT and Gemini Pro. Each gives a score out of 10.

Use the models the user names when they name any.

In T3 Code, start each reviewer with `delegate_task` and `role: "review"`, after one `orchestrator_capabilities` call. Run three reviewers in parallel. Outside T3 Code, use a native subagent and say in the report that the review was single-provider.

## Budget

Up to 3 rounds, or 5 for the risky areas above or when the user asks. Stop early when a round has only nits, or when your edits since the last round only touch docs, comments, formatting or redundant tests.

## 1. Scope

Address open PR comments and fix known issues first. Run `git status --short` and keep unrelated changes out of scope (stop and ask if they overlap). Find the base: `git fetch origin`, then `git merge-base HEAD origin/<base>`, or `HEAD` for uncommitted work only. Run the relevant checks before the first round.

## 2. Brief

Send this in round 1:

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <results; note missing or pre-failing>

Read the surrounding code. Find real bugs, broken callers, security holes, or mismatches with intent.
For a risky change, load the thermo-nuclear-review skill and follow its checklist.
Skip style unless it hides a bug. Favor the smallest change.
Flag unneeded code, guards, or low-value tests (say whether to delete, trim, or fold).
Do not ask for tests on rare edge cases, UI polish, or nits. Ask for a test only if you name the realistic regression and why existing checks miss it.
Do not deduct for missing permanent tests on narrow fixes or UI polish when proof is given.

Severity: blocker (intent is broken), should (a real bug callers will hit), nit (everything else).
Reply format:
VERDICT: APPROVE or CHANGES
SCORE: <n>/10   (three-reviewer council only)
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
```

## 3. Handle findings

Verify each finding and its severity against the code as results arrive. With several reviewers, do not edit files until all of them finish the round. Rare edge cases, other code paths and bare "add a test" asks are nits however they are labeled.

- **Agree:** make the smallest fix (delete or narrow code before adding helpers, caches or options) and prove it works. Keep a permanent test only if it clears the repo's testing bar.
- **Disagree:** reply with evidence (`file:line`, a test, or output).
- **Nit or out of scope:** decline in one line and list it as a follow-up.

Rerun checks and `git diff --shortstat <base>`. If the diff grew meaningfully from review changes, stop and check with the user. Never add tests or helpers to chase a higher score.

## 4. Later rounds

Run another round only if a blocker or `should` is still open, or behavior code changed since the last review. Send the original brief, what you fixed or disputed with evidence, and the diff since the last round. Ask the reviewer to check only open findings and changed code, and to mark each old ID `resolved` or `still open: <reason>`.

## 5. Finish

- **Approved:** no open blocker or `should` on the current diff, and with three reviewers every one reaches the target score (default 9/10, or the N in "council N").
- **Stuck or out of rounds:** summarize each side in 2 or 3 lines and let the user decide. Running out of rounds is not approval.

Do not push during the loop. Push afterwards only if asked. When a PR is open, edit its description (do not post a comment) and put this above the attribution line:

```markdown
## Council review

| Reviewer | Round 1 | Round 2 |
| --- | --- | --- |
| GPT | changes | approve |
```

With three reviewers, put scores in the cells. Write `no score` when a reviewer gives none. Never invent one.

Report the rounds, models, diff size before and after, what changed, declined findings, and whether you pushed.
