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

- **packs**: language skills kept in the agent-skills repo. It links detected packs when run without `--dry-run`. Packs are only found when this skill is used from a clone of the repo.
- **suggested**: providers from `catalog.json` that match the project's files or dependencies, each with its install commands. A plugin already on for the project is marked as on.

## 2. Fill gaps

The catalog only covers common providers. Read the project's dependency files and config yourself. For a provider the script missed, use the `find-skills` skill (`npx skills find <provider>`) and check `claude plugin list --available --json` for an official plugin. Suggest only sources the provider publishes itself, or ones with clear adoption. Say which is which.

## 3. Offer

Show one short list: provider, what it adds, and the command. Then ask which to install. For each provider, offer one way in:

- **Claude Code**: the plugin, installed for this project only with `claude plugin install <id> --scope local`. A provider's plugin usually includes its skills and its MCP server.
- **Other agents** (Codex, Cursor, Gemini): `npx skills add <repo>`. These skills are project files. Ask whether to commit them for the team or list them in `.git/info/exclude`.

If the user already has the provider as a claude.ai connector, its MCP tools are already on in every project. Say that installing the plugin adds a second copy of the same tools, so they may want only its skills.

## 4. Install

Run the commands for the providers the user picked, then rerun the script and confirm each one now shows as on. Report any command that failed, with its output.

## Adding to the catalog

When a provider keeps coming up, add it to `catalog.json` in the agent-skills repo: a `description`, `detect` rules (`{"dependency": "name"}` or `{"file": "path"}`, both accept `*`), and a `plugin` id, a `skills` repo, or both. Check that the plugin or repo exists before adding it.
