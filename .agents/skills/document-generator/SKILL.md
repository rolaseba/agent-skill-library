---
name: document-generator
description: Iterative system for generating unified technical documents from multiple sources. Uses a 6-stage pipeline (ingestion → structure → writing → densification → refinement → formatting) to create dense, well-structured documents.
---

# Technical Document Generator

Iterative system for building unified, deep, and progressively denser technical documents from multiple sources.

## When to Use This Skill

- When you have multiple documents (PDFs, markdown) on a topic and want to unify them
- When you need to create a structured, technical knowledge document
- When you want to transform scattered sources into a technical "second brain"

## Complete Pipeline

| Stage | Prompt | Input | Output |
|-------|--------|-------|--------|
| 1 | [a_ingestion.md](prompts/a_ingestion.md) | `/ingest/*` | `sources.md` |
| 2 | [b_structure.md](prompts/b_structure.md) | `sources.md` | `structure.md` |
| 3 | [c_writing.md](prompts/c_writing.md) | `sources.md` + `structure.md` | `document.md` |
| 4 | [d_densification.md](prompts/d_densification.md) | `document.md` + `sources.md` | `document.md` (x3) |
| 5 | [e_refinement.md](prompts/e_refinement.md) | `document.md` | `document.md` |
| 6 | [f_formatting.md](prompts/f_formatting.md) | `document.md` | `document_final.md` |

## Workflow

```
project/
├── ingest/
│   ├── source-1.pdf
│   └── source-2.md
├── document_state.md
├── sources.md
├── structure.md
├── document.md
└── document_final.md
```

## Using the System

### Initialize new document

1. Verify that `[proyecto]/ingest/` folder exists with sources
2. Create `document_state.md` file at project root using [template](templates/document_state.md)
3. Execute prompts sequentially

> The project location can be any valid directory. Only `/ingest/` subfolder with source files is required.

### Progress tracking

The `document_state.md` file records:
- Current pipeline state
- Version of each stage
- Notes and decisions made

See [STATE.md](references/STATE.md) for complete details.

For an expanded step-by-step guide, see [USAGE.md](references/USAGE.md).

### Automatic pipeline

The system is iterative with persistent state. Before each action:
1. Read `document_state.md`
2. Identify last task executed
3. Continue from next pending task

## Quick Reference

- **Ingestion**: Converts PDFs to Markdown, unifies sources
- **Structure**: Generates hierarchical index
- **Writing**: Develops base document
- **Densification**: 3 automatic technical refinement iterations
- **Refinement**: Improves flow and coherence
- **Format**: Final optimized Markdown
