# Agent Skill Library

Reusable AI agent skills written primarily in Markdown.

This repository contains modular skills for LLM-based agents, copilots, automation workflows, and AI-assisted systems. Each skill is designed to be portable, reviewable, and easy to install into agent runtimes that support skill folders.

Built and maintained by Sebastián Rolando.

> **Note:** The skills included in this repository are custom and developed from scratch; no existing skills serving these purposes were found, so they were built as custom solutions. They were not extracted or adapted from platforms such as skills.sh or other repositories.

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── registry.yaml
├── conventions.md
└── .agents/
    └── skills/
        ├── cv-fit/
        │   ├── SKILL.md
        │   ├── metadata.yaml
        │   └── schema.json
        ├── document-generator/
        │   ├── SKILL.md
        │   ├── metadata.yaml
        │   ├── schema.json
        │   ├── prompts/
        │   ├── references/
        │   └── templates/
        └── skill-hr-networking/
            ├── SKILL.md
            ├── metadata.yaml
            └── schema.json
```

## What Is a Skill?

A skill is a reusable AI capability packaged as a self-contained folder. It can provide:

- Procedural instructions for a specialized workflow
- Domain knowledge that should be loaded only when relevant
- Prompt templates, schemas, or references
- Scripts or assets that make repeated work more reliable

Skills should be concise enough for agents to use efficiently while still containing the context needed to execute the task well.

## Available Skills

| Skill | Description |
|---|---|
| [`cv-fit`](.agents/skills/cv-fit/SKILL.md) | Tailor your CV and generate cover letters optimized for a specific job posting. |
| [`document-generator`](.agents/skills/document-generator/SKILL.md) | Iterative system for generating unified technical documents from multiple sources. |
| [`skill-hr-networking`](.agents/skills/skill-hr-networking/SKILL.md) | Generate professional LinkedIn networking messages for recruiters and headhunters. |

The complete machine-readable index is maintained in [`registry.yaml`](registry.yaml).

## Conventions

Repository and skill authoring standards are documented in [`conventions.md`](conventions.md). In short:

- Use `kebab-case` directory names.
- Every skill must include `SKILL.md` with YAML frontmatter.
- Keep `SKILL.md` focused on core instructions.
- Move detailed references, prompts, templates, and schemas into resource folders.
- Update `registry.yaml` whenever a skill is added, renamed, or materially changed.

## Skill Layout

```text
skill-name/
├── SKILL.md             # Required entrypoint
├── metadata.yaml        # Recommended library metadata
├── schema.json          # Optional external-tooling schema
├── agents/              # Optional runtime or UI metadata
├── prompts/             # Optional — only if materially needed
├── references/          # Optional — only if materially needed
├── scripts/             # Optional — only if materially needed
├── templates/           # Optional — only if materially needed
└── assets/              # Optional — only if materially needed
```

## License

MIT License. See [`LICENSE`](LICENSE) for details.
