# Workflow

How I use these skills, with and without BMAD. Written against BMAD 6.12.

In a BMAD project, BMAD owns planning and the story loop. The global skills cover what BMAD doesn't: proof, cleanup, PRs, debugging and session hygiene. Where the two overlap, pick one (see [Overlaps](#overlaps)).

## Start a new project

1. Make the folder and run `git init`. Scaffold now if the framework is already decided, for example `create-expo-app`.
2. Install BMAD. Run `/bmad-help` whenever the next step isn't clear. It reads the project's state and names the next skill.

   ```bash
   npx bmad-method install
   ```

3. Pick a track.
   - **Small or throwaway** (an assignment, a weekend tool): `bmad-forge-idea`, then `bmad-spec`. The spec can split itself into stories. Go to the story loop.
   - **Real product:** `bmad-forge-idea`, `bmad-product-brief`, `bmad-prd`, `bmad-ux` if it has a UI, `bmad-architecture`, `bmad-create-epics-and-stories`, then `bmad-sprint-planning`.
4. Once architecture has picked the stack, turn on the project's tooling. Run `project.py`, then ask for `project-tooling` to suggest provider plugins and MCP servers. Before this point there are no providers to suggest.

   ```bash
   ~/Documents/Code/agent-skills/project.py .
   ```

5. Run `bmad-project-context` once. It writes the project's `AGENTS.md` block, which wins over the global rules where they disagree.
6. As soon as something runs, run `create-verification-skill` once. The project's `verify` skill is then what "prove it works" means.

## Story loop

For each story:

1. `bmad-build` with the story. Use `tdd` inside it for testable logic, and `diagnosing-bugs` when something breaks.
2. `deslop` before committing.
3. `bmad-code-review` for the normal review. Add `thermo-nuclear-review` when the change touches auth, payments, RLS, migrations or anything risky.
4. `full-stop` to take it to a ready PR and stop before merge. By hand, that is `pr`, then `babysit-pr`.
5. `bmad-walkthrough` when I review the PR myself.

After each epic, run `bmad-retrospective`. When the plan changes mid-sprint, run `bmad-correct-course` instead of editing the documents by hand.

## Overlaps

| Need | BMAD project | Elsewhere |
|---|---|---|
| Stress-test an idea | `bmad-forge-idea` | `grilling`, `grill-me` |
| Research a decision | `bmad-deep-recon` | `research` |
| Architecture decisions | `bmad-architecture`, no ADRs from `domain-modeling` | `domain-modeling` ADRs |
| Code review | `bmad-code-review` | `/code-review`, `thermo-nuclear-review` |
| Project agent rules | `bmad-project-context` | edit `AGENTS.md` with `writing-for-agents` |

## Useful in every project

- `domain-modeling` for a GLOSSARY.md, so the agent and I use the same terms.
- `how` before changing code I don't know.
- `prototype` when a throwaway sketch settles a design question faster than a document.
- `improve-codebase-architecture` every few epics.
- `correct` when I've corrected the same agent mistake twice. It adds a type, lint or test that makes the mistake impossible. `bmad-project-context` only records it as a pitfall.

## Between sessions

- `handoff` before closing a long session. The next one starts from the handoff doc and BMAD's sprint status file.
- `ketchup` when coming back to a thread that kept working.
- `bro` when a reply is too dense.
- `unslop` applies to prose automatically. Ask for it by name on PRDs and READMEs that other people will read.
