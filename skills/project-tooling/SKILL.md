---
name: project-tooling
description: Suggest and install the provider plugins, skills and MCP servers a project needs (databases, hosts, SDKs, language servers). Use when starting work in an unfamiliar project, when the user asks what tools, skills or MCPs to add for this project, or after the project adds a provider such as Supabase, Stripe or Sentry.
---

# Project tooling

Provider tools are useful only in projects that use the provider. Offer them; never install one the user hasn't picked.

## 1. Detect

Run the script in this skill's folder against the project root:

```bash
python3 <this skill's folder>/scripts/project.py <project> --dry-run
```

It prints:

- **packs**: language skills kept in the agent-skills repo. Packs are only found when this skill is used from a clone of the repo.
- **suggested**: providers from `catalog.json` that match the project's files or dependencies, each with its install commands. A plugin Claude Code already loads in this folder is marked as on.

The script reads only dependency and config files. When the project has planning documents but no app code yet, take the stack from the architecture document instead, and ignore matches that come from a prototype.

## 2. Link the packs

Run the script again without `--dry-run`, against the main checkout (first in `git worktree list`), because new worktrees copy its pack choices. If you are working in another worktree, run it there too. With no code yet, name the pack: `--add typescript`. This step is done when the script prints `packs active` with every language the project uses that has a pack.

Git doesn't carry the links into new worktrees. If the project is worked on in worktrees, ask the user whether to add a git hook that links them, then rerun with `--worktrees`. The hook lives in `.git/hooks` and runs for `git worktree add`, including from tools that call it. `claude --worktree` skips it. If the script reports that it added no hook, or the user's tool skips it, put the plain script command in that tool's worktree setup script.

## 3. Fill gaps

The catalog only covers common providers. Read the project's dependency files, config and architecture yourself. For a provider the script missed, use the `find-skills` skill (`npx skills find <provider>`) and check `claude plugin list --available --json` for an official plugin. Suggest only sources the provider publishes itself, or ones with clear adoption. Say which is which.

## 4. Offer

Show one short list: provider, what it adds, and the command. With no code yet, split it into **now** (needed for the first stories) and **later** (when that part gets built). Then ask which to install, and which agents the user runs. Offer one way in per agent:

- **Claude Code**: the plugin, with `claude plugin install <id> --scope local`. It loads in every worktree of this repo on this machine and stays off elsewhere. A provider's plugin usually includes its skills and its MCP server.
- **Other agents** (Codex, Cursor, Gemini): a Claude plugin gives them nothing. List the repo's skills with `npx skills add <repo> --list`, pick the few the project needs, then run `npx skills add <repo> -p -a <agent> -y -s <names>`. For Codex this writes only to `.agents/skills`, so Claude Code sees no duplicates. These are project files. Ask whether to commit them, which also carries them into worktrees, or list them in `.git/info/exclude`.

Local scope doesn't reach a separate clone. If the user wants the plugin on in every clone, ask before doing this, because it changes their own settings and adds a file to the repo:

```bash
claude plugin install <id> --scope user
claude plugin disable <id> --scope user
claude plugin enable <id> --scope project   # commit .claude/settings.json
```

Other machines still need the first two commands.

If the user already has the provider as a claude.ai connector, its MCP tools are already on in every project. Say that installing the plugin adds a second copy of the same tools, so they may want only its skills.

## 5. Install and check

Run the commands for the providers the user picked. Report any command that failed, with its output, and any security warning the installer printed, after reading what it is about.

Then check both:

- Rerun the script. Each plugin shows as on. For a provider the script doesn't list, check `claude plugin list --json`: `enabled` is true and there are no `errors`. If the project uses worktrees or clones, check in one of those too.
- Compare the installed guides with the project's architecture and `AGENTS.md`. A guide can recommend a different tool from the one the project chose. Ask the user about each conflict and record the answer in `AGENTS.md`.

## Adding to the catalog

When a provider keeps coming up, add it to `catalog.json` in the agent-skills repo: a `description`, `detect` rules (`{"dependency": "name"}` or `{"file": "path"}`, both accept `*`), and a `plugin` id, a `skills` repo, or both. Check that the plugin or repo exists before adding it.
