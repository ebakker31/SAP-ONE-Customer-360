---
name: find-skills
description: >-
  Discover and install skills from the open agent skills ecosystem using the
  Skills CLI (npx skills). Use when the user asks "is there a skill for X",
  "find a skill for X", "can you do X" (where X is a specialized capability you
  don't already have), wants to extend agent capabilities, or wishes they had
  help with a domain such as design, testing, deployment, or documentation.
---

# Find Skills

Discover, evaluate, and install skills from the open agent skills ecosystem
using the Skills CLI (`npx skills`).

## When to Use This Skill

Use this skill when the user:

- Asks "is there a skill for X" or "find a skill for X"
- Asks "can you do X" where X is a specialized capability not already available
- Asks "how do I do X" where X is a common task that likely has an existing skill
- Wants to extend agent capabilities with new tools, templates, or workflows
- Mentions wishing they had help with a specific domain (design, testing,
  deployment, documentation, etc.)

Do NOT use this skill when:

- A skill that covers the request is already installed — use that skill instead
  (check with `npx skills list` or the available-skills list if unsure)
- The user asks you to perform a task you can already do well directly —
  don't shop for a skill when you can just do the work
- The user asks you to *create* a skill — write a `SKILL.md` yourself
  (`npx skills init <name>` scaffolds one)

## What is the Skills CLI?

The Skills CLI (`npx skills`) is the package manager for the open agent skills
ecosystem. Skills are modular packages — a `SKILL.md` plus optional supporting
files — that extend agent capabilities with specialized knowledge, workflows,
and tools. Skills install from GitHub repositories and work across multiple
agents (Claude Code, Cursor, and others).

## Workflow

Follow these steps in order. The key rule: **never install a skill without the
user confirming the specific skill first.**

### 1. Search for skills

```bash
npx skills find <query>
```

Keep the query to one or two keywords (e.g. `postgres`, not
`help me manage postgres migrations`). If the first query returns nothing, retry
with a broader or alternative term before concluding nothing exists.

Useful variations:

```bash
npx skills find <query> --owner <github-owner>   # limit to one publisher
npx skills add <owner>/<repo> --list             # list skills in a known repo without installing
```

### 2. Present the options

Show the user the matching skills with a one-line summary of each: name,
publisher (`owner/repo`), and what it does. Recommend the best match and say
why. If nothing relevant was found, say so plainly and offer alternatives
(do the task directly, or create a project-local skill).

### 3. Confirm before installing

Skills are third-party content that will be injected into future agent
context. Before installing:

- Get the user's explicit confirmation of the specific skill and scope
- Prefer skills from well-known publishers; flag unfamiliar sources
- After installing (or via `npx skills use`), skim the `SKILL.md` and mention
  anything surprising (network calls, credential handling, destructive commands)

### 4. Install

```bash
npx skills add <owner>/<repo> --skill <skill-name> -y   # project-level (default)
npx skills add <owner>/<repo> --skill <skill-name> -g -y # global (user-level)
```

- **Project scope** (default): right for team- or repo-specific workflows;
  the skill lives with the project and can be committed for teammates.
- **Global scope** (`-g`): right for personal, cross-project utilities.
- Use `-y` to skip interactive prompts (required in non-TTY environments) —
  only after the user has already confirmed the choice in step 3.
- To try a skill once without installing: `npx skills use <owner>/<repo>@<skill>`.

### 5. Verify and hand off

```bash
npx skills list      # project skills   (npx skills list -g for global)
```

Confirm the skill appears, then tell the user it's ready. If it can serve the
user's original request right away, offer to apply it immediately.

## Managing Installed Skills

```bash
npx skills list                    # show installed skills
npx skills update                  # update all skills to latest versions
npx skills remove --skill <name> -y  # uninstall a skill
```

## Troubleshooting

- **No results:** broaden the query, try synonyms, or search a known publisher
  with `--owner`. If the ecosystem has nothing, offer to do the task directly
  or scaffold a custom skill with `npx skills init`.
- **No network / registry unreachable:** the CLI needs access to the skills
  registry and GitHub. In restricted environments, report the limitation
  instead of retrying, and offer to do the task directly.
- **Interactive prompt hangs in scripts/CI:** add `-y` (and explicit `--skill`
  / `--agent` values) so no TTY prompt is needed.

## Examples

**User:** "Is there a skill for writing changelogs?"
→ `npx skills find changelog`, present matches with publishers, recommend one,
confirm, then `npx skills add <owner>/<repo> --skill <name> -y`.

**User:** "Can you make my PRs follow conventional commits?"
→ Search `npx skills find conventional-commits` (retry `commit` if empty). If a
good match exists, offer it; otherwise offer to just do it directly.

**User:** "Install the skills from vercel-labs/agent-skills"
→ `npx skills add vercel-labs/agent-skills --list` to show what's inside, let
the user pick, then install the selected skills.
