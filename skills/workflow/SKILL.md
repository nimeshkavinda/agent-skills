---
name: workflow
description: "The operator's workflow: which skill to use at each step, from a new project through BMAD planning, each story, the PR and between sessions. Use for /workflow, when starting a new project, when deciding what to do next, or when two skills could cover the same job."
---

# Workflow

Work the way the operator does. In a BMAD project, BMAD owns planning and the story loop. The global skills cover what BMAD doesn't: proof, cleanup, PRs, debugging and session hygiene. Where both cover a job, use the pick in [Overlaps](#overlaps).

When invoked as `/workflow`, find where the project is, then say which step comes next and which skill runs it. Don't run it until the operator agrees.

## 1. Find where the project is

Check these in the project root:

- No `_bmad/` folder and little or no code: a new project. Start at [Choosing BMAD](#choosing-bmad).
- No `_bmad/` folder in an existing codebase: follow [Without BMAD](#without-bmad). Don't suggest installing BMAD into a repo someone else or a team owns.
- `_bmad/` but no spec, PRD or architecture document: planning isn't done. Continue at step 3 of [New project](#new-project).
- Planning documents and a sprint status file: run `bmad-help` to find the next story, then follow [Story loop](#story-loop).
- No `verify` skill in `.claude/skills/` while the app runs: recommend `create-verification-skill`.

## Choosing BMAD

Use BMAD when its planning documents will be read again later:

- the work spans many sessions or more than one epic
- the requirements are still fuzzy
- the operator will leave it for weeks and needs the sprint status file to pick it up
- it is the operator's own repo

Skip BMAD when the plan fits in one conversation: a one-off script, a fix, a small feature, a prototype, an assignment that already comes with a spec, or a repo whose owners have their own process.

Ask the operator one question: will they open this again more than about three sessions from now? Yes means BMAD. When unsure, recommend the small track in [New project](#new-project), which can grow into a PRD later. Then follow [New project](#new-project) or [Without BMAD](#without-bmad).

## New project

1. `git init`. Scaffold now only if the framework is already decided.
2. Install BMAD with `npx bmad-method install`. Use `bmad-help` whenever the next step isn't clear.
3. Pick a track with the operator.
   - **Small or throwaway** (an assignment, a weekend tool): `bmad-forge-idea`, then `bmad-spec`. The spec can split itself into stories.
   - **Real product:** `bmad-forge-idea`, `bmad-product-brief`, `bmad-prd`, `bmad-ux` if it has a UI, `bmad-architecture`, `bmad-create-epics-and-stories`, then `bmad-sprint-planning`.
4. Once architecture has picked the stack, run `~/Documents/Code/agent-skills/project.py .`, then `project-tooling` to suggest provider plugins and MCP servers. Before this there are no providers to suggest.
5. Run `bmad-project-context` once. The project's `AGENTS.md` block wins over the global rules where they disagree.
6. As soon as something runs, run `create-verification-skill` once. Its `verify` skill is what "prove it works" means from then on.

## Story loop

In a BMAD project, for each story:

1. `bmad-build` with the story. Use `tdd` inside it for testable logic and `diagnosing-bugs` when something breaks.
2. `deslop` before committing.
3. `bmad-code-review`. When the change touches auth, payments, RLS, migrations or anything risky, add `council` with three reviewers. Without other providers, add `thermo-nuclear-review` instead.
4. `full-stop` to reach a ready PR and stop before merge. By hand, that is `pr`, then `babysit-pr`. Never merge unless the operator asks.
5. Offer `bmad-walkthrough` when the operator reviews the PR.

After each epic, run `bmad-retrospective`. When the plan changes mid-sprint, run `bmad-correct-course` instead of editing the planning documents by hand.

## Without BMAD

The plan lives in the conversation, not in planning documents, so what's worth keeping has to be written down on purpose.

1. **Orient.** `how` for code you don't know. `catch-up` for a thread left days ago, `takeover` for another agent's PR, branch or thread. Run `~/Documents/Code/agent-skills/project.py .` and `project-tooling` once per project.
2. **Plan.** `grilling` for anything beyond a small change. `prototype` for a design question. `research` when the plan rests on facts not yet checked.
3. **Build.** `tdd` for testable logic, `diagnosing-bugs` when something breaks.
4. **Prove.** If the operator will work in this repo again, run `create-verification-skill` once and use its `verify` skill. Otherwise run the real feature and read the result.
5. **Clean.** `deslop` before committing.
6. **Review.** `council` with one reviewer from another provider. Use three reviewers when the change touches auth, payments, data access or anything risky. Without other providers, use `/code-review`, plus `thermo-nuclear-review` for risky changes.
7. **Ship.** `full-stop`, or `pr` then `babysit-pr`. Never merge unless the operator asks.
8. **Keep what matters.** `domain-modeling` for a glossary and ADRs, `writing-for-agents` for the project's `AGENTS.md`, `handoff` before a long session ends.

## Overlaps

| Need | BMAD project | Elsewhere |
|---|---|---|
| Stress-test an idea | `bmad-forge-idea` | `grilling` |
| Research a decision | `bmad-deep-recon` | `research` |
| Architecture decisions | `bmad-architecture`, no ADRs from `domain-modeling` | `domain-modeling` ADRs |
| Code review | `bmad-code-review`, then `council` for risky changes | `council`, or `thermo-nuclear-review` without other providers |
| Project agent rules | `bmad-project-context` | edit `AGENTS.md` with `writing-for-agents` |

## Any project

- `domain-modeling` keeps a GLOSSARY.md so you and the operator use the same terms.
- `how` before changing code you don't know.
- `prototype` when a throwaway sketch settles a design question faster than a document.
- `improve-codebase-architecture` every few epics.
- `correct` when the operator corrects the same mistake twice. It adds a type, lint or test that makes the mistake impossible. `bmad-project-context` only records it as a pitfall.

## Between sessions

- `handoff` before a long session ends. The next one starts from the handoff doc and BMAD's sprint status file.
- `ketchup` when the operator comes back to a thread that kept working. It only reports.
- `catch-up` when a thread sat for days. It checks whether the work still matters, then drops it or rebases it.
- `takeover` when another agent, such as a Codex or Antigravity thread, left work to finish.
- `bro` when the operator says a reply is too dense.
- `unslop` on all prose for people. Run it by name on PRDs and READMEs others will read.
