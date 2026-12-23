# agent-skills

An AI coding setup in one place: global instructions plus a core set of skills for every project, for any tool that reads Agent Skills (`SKILL.md` folders). Type `/workflow` in a project to get the next step, with or without BMAD.

The core names no platform or provider. Language skills live in packs that turn on only where the language is used. Provider tools (Supabase, Vercel, Sentry and so on) are never bundled. A project gets suggestions for the official ones that match it and installs only what it picks. The only plugins on everywhere are general-purpose ones like GitHub and Playwright.

## Layout

- `AGENTS.md` holds global instructions: principles, security habits, git rules, writing rules.
- `skills/` holds the core skills, one folder each. Some are written for this repo, some are vendored from upstream (see `sources.json`).
- `packs/<name>/` holds a language pack: a `pack.json` (how to detect it) and `skills/`.
- `claude/plugins.json` lists the Claude Code plugins to enable globally. It gets merged into `~/.claude/settings.json`.
- `install.sh` links the core into each tool it finds.
- `project.py` links a project's packs and suggests its provider tools. It's a link to `skills/project-tooling/scripts/project.py`, and `catalog.json` sits next to it.
- `scripts/upstream-diff.sh` compares vendored skills with upstream.

## Set up a machine

```bash
git clone https://github.com/nimeshkavinda/agent-skills.git
cd agent-skills
./install.sh --dry-run
./install.sh
```

The installer is safe to rerun. Anything it replaces goes to `~/.agent-skills-backup/<timestamp>/`.

| Tool | Skills | Instructions |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `~/.claude/CLAUDE.md` |
| Codex, Gemini CLI, Copilot, OpenCode | `~/.agents/skills/` | `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md` |
| Antigravity | `~/.gemini/config/skills/` | `~/.gemini/GEMINI.md` |
| T3 Code (Antigravity) | each provider's `config/skills/` links to `~/.gemini/config/skills/` | each provider's `GEMINI.md`, which T3 already links to `~/.gemini/GEMINI.md`. The installer links `AGENTS.md` there only if it's missing |
| Cursor | `~/.cursor/skills/` | paste `AGENTS.md` into Settings > Rules |

Each skill is linked into place, not copied. Editing a skill from any tool edits this repo.

## Packs and provider suggestions

The repo ships no vendor content. Two things cover project-specific needs:

- **Packs** are language skills kept in this repo (`packs/<name>/`). They turn on by themselves in projects that use the language. Today there is one: [`typescript`](packs/typescript/skills/typescript-best-practices/SKILL.md), detected by `tsconfig.json`.
- **Provider suggestions** come from `skills/project-tooling/catalog.json`. It maps signals in a project (a dependency, a config file) to the official plugin or skills repo for that provider. Nothing is installed until you pick it.

From the repo folder, pass the project's path:

```bash
./project.py path/to/my-app --dry-run
./project.py path/to/my-app
```

It needs Python 3.11 or later. It reads `package.json`, `requirements*.txt` and `pyproject.toml` files up to four folders deep, then:

- links the skills of detected packs into the project's `.claude/skills`, `.agents/skills` and `.cursor/skills`, and lists the links in `.git/info/exclude`
- prints each matching provider with its install commands, for example:

```text
  suggested (not installed by this script):
    supabase: Supabase database, auth, storage and edge functions
      plugin  claude plugin install supabase@claude-plugins-official --scope local
      skills  npx skills add supabase/agent-skills -p -a <agent> -y -s <names>
```

`--scope local` turns the plugin on for that project only, in all of its git worktrees but not in a separate clone. Use the `npx skills` line for agents other than Claude Code. `npx skills add <repo> --list` shows the skill names.

Git doesn't carry pack links into new worktrees. `./project.py path/to/my-app --worktrees` adds a `post-checkout` hook to the project's `.git/hooks` that links them whenever `git worktree add` runs. `claude --worktree` skips that hook. The script leaves an existing `post-checkout` hook or a custom `core.hooksPath` alone and says so.

Or ask your agent to set the project up. The `project-tooling` skill runs the script, looks for providers the catalog misses with `find-skills`, and installs what you choose. In a project with no code yet, it takes the stack from the architecture document.

Turn a pack on or off by hand with `--add typescript` or `--remove typescript`. The choice is saved in the project's `.agent-packs` file, which is also excluded from git. A new worktree starts with the main checkout's choices. Rerun after pulling this repo or changing a project's dependencies. A skill the project already ships itself is left alone.

To add a provider, add an entry to `catalog.json` with a `description`, `detect` rules (`{"dependency": "name"}` or `{"file": "path"}`, both accept `*`), and a `plugin` id, a `skills` repo, or both. To add a language pack, create `packs/<name>/pack.json` with a `description` and `detect` rules, plus `skills/`.

## Working in a project

Type `/workflow` in any project. The `workflow` skill checks where the project is and names the next step and the skill that runs it:

- **New project:** it asks whether BMAD is worth it. The test is whether you'll open the project again more than about three sessions from now. Then it walks either BMAD's planning tracks or the plain loop.
- **BMAD project** (has `_bmad/`): BMAD owns planning and each story's build. The global skills handle cleanup, review, the PR and sessions.
- **No BMAD:** plan with `grilling`, build with `tdd`, then run `deslop`, `council` and `full-stop`. Decisions go into a glossary, ADRs or `AGENTS.md`, because no planning documents hold them.

Where BMAD and a global skill cover the same job, the skill's overlap table says which to use. Agents also load the skill on their own when a project starts or when they're choosing between skills.

## Day to day

- **Change a skill or rule:** edit it (here, or through the linked path), then commit and push.
- **Add a skill:** create `skills/<name>/SKILL.md` for every project, or `packs/<pack>/skills/<name>/SKILL.md` for one language. Run `./install.sh` (core) or `./project.py <project>` (pack), then commit.
- **Remove a skill:** delete its folder and rerun `./install.sh`. That also cleans up the broken links.
- **Moved the repo or a project:** skills are absolute links, so they break when a folder moves. Rerun `./install.sh`, then `./project.py <project>` in each project. Both replace links left at the old path.
- **Another machine:** `git pull && ./install.sh`, then `./project.py <project>` in each project you work on.
- **Upstream updates:** run `scripts/upstream-diff.sh pstack` (or `mattpocock`, or `tstack`), copy in what you want, and update the commit in `sources.json`.

## Core skills

| Skill | From | Use it for |
|---|---|---|
| [`unslop`](skills/unslop/SKILL.md) | pstack | Cleaning AI tells out of any prose meant for people |
| [`correct`](skills/correct/SKILL.md) | pstack | Making a repeated agent mistake impossible (types, lint, test) |
| [`deslop`](skills/deslop/SKILL.md) | pstack | Removing AI code slop from a branch before commit |
| [`thermo-nuclear-review`](skills/thermo-nuclear-review/SKILL.md) | pstack | Deep security and correctness audit of a branch |
| [`create-verification-skill`](skills/create-verification-skill/SKILL.md) | pstack | Generating a project `verify` skill that drives the real app |
| [`how`](skills/how/SKILL.md) | pstack | "How does X work" walkthroughs |
| [`ketchup`](skills/ketchup/SKILL.md) | pstack | What changed in this chat since your last message |
| [`bro`](skills/bro/SKILL.md) | pstack | Restating the last reply in plain words, no jargon |
| [`diagnosing-bugs`](skills/diagnosing-bugs/SKILL.md) | Matt Pocock | Hard bugs and perf regressions |
| [`tdd`](skills/tdd/SKILL.md) | Matt Pocock | Test-first work |
| [`grilling`](skills/grilling/SKILL.md) | Matt Pocock | Stress-testing a plan |
| [`pr`](skills/pr/SKILL.md) | Matt Pocock | Writing PR descriptions |
| [`wizard`](skills/wizard/SKILL.md) | Matt Pocock | Interactive scripts for steps only a human can do (dashboards, secrets) |
| [`prototype`](skills/prototype/SKILL.md) | Matt Pocock | Throwaway sketches to settle a design question |
| [`handoff`](skills/handoff/SKILL.md) | Matt Pocock | Writing a handoff doc for the next session |
| [`research`](skills/research/SKILL.md) | Matt Pocock | Researching from primary sources into a Markdown file |
| [`writing-for-agents`](skills/writing-for-agents/SKILL.md) | Matt Pocock | Editing skills, `AGENTS.md`, `CLAUDE.md` |
| [`git-guardrails-claude-code`](skills/git-guardrails-claude-code/SKILL.md) | Matt Pocock | Hooks that block destructive git commands |
| [`improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md), [`codebase-design`](skills/codebase-design/SKILL.md), [`domain-modeling`](skills/domain-modeling/SKILL.md) | Matt Pocock | Architecture reviews and module design |
| [`workflow`](skills/workflow/SKILL.md) | this repo | Which skill to use at each step, with and without BMAD. Run `/workflow` in a project for the next step |
| [`project-tooling`](skills/project-tooling/SKILL.md) | this repo | Suggesting and installing the provider tools a project needs |
| [`find-skills`](skills/find-skills/SKILL.md) | vercel-labs | Finding installable skills |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | tstack | Watching a PR through CI and review bots, and fixing real findings |
| [`modernize`](skills/modernize/SKILL.md) | tstack | Rebasing an old PR, or deciding it should be reworked or closed |
| [`leaving-pr-comments`](skills/leaving-pr-comments/SKILL.md) | tstack | Formatting comments an agent posts on your behalf |
| [`council`](skills/council/SKILL.md) | tstack | Review by models from other providers in rounds: one reviewer by default, three with scores for risky changes. Merges tstack's `council` and `sol-loop` |
| [`takeover`](skills/takeover/SKILL.md) | tstack | Finishing another agent's PR, branch or thread while keeping its authors' credit |
| [`catch-up`](skills/catch-up/SKILL.md) | tstack | Reopening a thread left for days: drop it, or rebase it and say what's left |
| [`full-stop`](skills/full-stop/SKILL.md) | tstack | Taking a change to a ready PR and stopping before merge |
