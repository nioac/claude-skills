# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a collection of **Agent Skills** — self-contained folders that teach Claude how to perform specialized tasks. Skills are loaded dynamically by Claude Code, Claude.ai, and the Claude API.

## Skill Structure

Every skill is a directory containing a `SKILL.md` file with YAML frontmatter followed by Markdown instructions:

```
my-skill/
  SKILL.md         # required entrypoint
  LICENSE.txt      # optional
  <other assets>   # scripts, fonts, data files, etc.
```

### SKILL.md frontmatter (required fields)

```yaml
---
name: skill-name          # must match directory name; lowercase alphanumeric + hyphens only
description: ...          # what the skill does and when to invoke it
---
```

Optional frontmatter fields: `license`, `allowed-tools` (list of pre-approved tools, Claude Code only), `metadata` (arbitrary key/value map).

## Plugin Marketplace

`.claude-plugin/marketplace.json` defines two installable plugin bundles:

- **document-skills** — `document-skills/{xlsx,docx,pptx,pdf}`
- **example-skills** — the remaining skills in the repo root

Install via Claude Code:
```
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

## Adding a New Skill

1. Copy `template-skill/` to a new directory named after the skill.
2. Edit `SKILL.md`: set `name` (must equal directory name), `description`, and write the Markdown body.
3. Add the skill path to the appropriate plugin entry in `.claude-plugin/marketplace.json`.

## Key Files

- `agent_skills_spec.md` — authoritative spec for the SKILL.md format and versioning
- `template-skill/SKILL.md` — minimal starting point for new skills
- `document-skills/` — source-available (not Apache 2.0) skills for Word/Excel/PowerPoint/PDF; treat as reference, not for redistribution
