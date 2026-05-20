# Agent Skill Library Conventions

These conventions keep the library consistent, easy to review, and practical for agent runtimes.

## Repository Layout

- Keep repository-level documentation and indexes at the repository root.
- Store installable skills under `.agents/skills/`.
- Use one directory per skill.
- Use `kebab-case` for skill directory names and skill IDs.
- Keep `.agents/skills/` focused on skill packages, not repository documentation.

## Required Skill Files

Every skill must include:

- `SKILL.md`: the agent-facing entrypoint.
- YAML frontmatter in `SKILL.md` with at least:
  - `name`: the skill ID, matching the directory name.
  - `description`: a clear trigger description explaining when the skill should be used.

Recommended files:

- `metadata.yaml`: library metadata such as version, tags, author, and dates.
- `agents/metadata.yaml`: optional runtime or UI metadata when supported by a target agent environment.
- `schema.json`: optional input schema for external tooling integrations.

## Resource Folders

Use resource folders only when they materially help the skill:

- `references/`: detailed guidance, policies, domain notes, API docs, or long examples.
- `prompts/`: reusable prompt stages or prompt templates.
- `scripts/`: deterministic helpers for fragile or repeated operations.
- `templates/`: reusable output document templates.
- `assets/`: binary or non-text resources used by the skill.

Avoid creating extra documentation files inside a skill unless the agent needs them to execute the workflow. Prefer `references/` for detailed material and keep `SKILL.md` concise.

## `SKILL.md` Standards

- Start with YAML frontmatter.
- Keep the body focused on workflow, decision points, and when to load bundled resources.
- Prefer links to resource files over duplicating long reference material.
- Keep examples short and directly executable.
- State assumptions, required inputs, outputs, and validation steps.
- Avoid marketing language, changelogs, installation notes, and contributor notes inside skill packages.

## Metadata Standards

`metadata.yaml` should use this shape:

```yaml
version: 1.0
name: skill-name
description: One-sentence summary
tags:
  - primary-domain
  - workflow
author: Sebastián Rolando
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
```

Keep metadata aligned with `SKILL.md` frontmatter and `registry.yaml`.

## Registry Standards

Update `registry.yaml` whenever a skill is added, renamed, removed, or materially changed.

Each registry entry should include:

- `id`
- `name`
- `display_name`
- `version`
- `status`
- `path`
- `entrypoint`
- `description`
- `tags`
- `author`
- `created`
- `updated`

Use `status: draft` for incomplete skills and `status: stable` for skills ready for reuse.

## Review Checklist

Before merging or publishing a skill:

- `SKILL.md` has valid YAML frontmatter.
- Skill directory name, frontmatter `name`, `metadata.yaml`, and `registry.yaml` agree.
- `description` clearly explains when the skill should trigger.
- Resource links in `SKILL.md` point to existing files.
- Detailed content lives in resource folders, not in the entrypoint.
- `registry.yaml` includes the new or updated skill.
- The skill can be understood without reading unrelated repository files.
