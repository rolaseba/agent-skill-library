# Usage Guide: Document Generator

## Start a new document

### 1. Prepare project structure

```bash
[project-folder]/
├── ingest/              # Mandatory subfolder with sources
│   ├── file1.pdf
│   └── file2.md
├── document_state.md    # copy template
└── ... (other files generated automatically)
```

> **Important**: The only required structure is having an `ingest/` subfolder with source files. The parent folder location can vary depending on project context.

### 2. Copy state template

Copy [document_state.md](../templates/document_state.md) to project root and complete metadata:

```markdown
# Document State

## Metadata
- Topic: [document title]
- Start date: 2026-05-19
- Current state: Not started

## Pipeline
- [ ] Task 1 - Ingestion - V1
...
```

### 3. Load the skill

```bash
skill name=document-generator
```

---

## Execute the Pipeline

### Step 1: Ingestion

Load [prompts/a_ingestion.md](../prompts/a_ingestion.md)

Actions:
1. Read all files in `/ingest/`
2. Convert PDFs to Markdown (using skill `pdf`)
3. Unify everything in `ingest/sources.md`

Result:
```
ingest/
├── sources.md        # Unified corpus
├── paper1.md         # PDF conversion
└── doc1.md           # Markdown copy
```

**Update state**: Mark Task 1 completed

---

### Step 2: Structure

Load [prompts/b_structure.md](../prompts/b_structure.md)

Input: `ingest/sources.md`
Output: `ingest/structure.md`

Actions:
- Generates hierarchical index
- Identifies recurring topics
- Detects contradictions

**Update state**: Mark Task 2 completed

---

### Step 3: Base Writing

Load [prompts/c_writing.md](../prompts/c_writing.md)

Input:
- `ingest/sources.md`
- `ingest/structure.md`

Output: `ingest/document.md`

**Update state**: Mark Task 3 completed

---

### Step 4: Densification (3 automatic iterations)

Load [prompts/d_densification.md](../prompts/d_densification.md)

Input:
- `ingest/document.md`
- `ingest/sources.md`

Output: `ingest/document.md` (updated)

**Automatic**: The prompt applies 3 iterations without intervention.

**Update state**: Mark Tasks 4, 5, 6 completed

---

### Step 5: Refinement

Load [prompts/e_refinement.md](../prompts/e_refinement.md)

Input: `ingest/document.md`
Output: `ingest/document.md` (refined)

Improves flow, transitions, coherence.

**Update state**: Mark Task 7 completed

---

### Step 6: Final Format

Load [prompts/f_formatting.md](../prompts/f_formatting.md)

Input: `ingest/document.md`
Output: `document_final.md` (at project root)

Improves Markdown, adds tables, LaTeX equations, visual consistency.

**Document final location:**
- By default, `document_final.md` is saved in the **project root**
- The project can be at any valid location
- For Obsidian vaults: copy manually to desired location (e.g., `01_Knowledge/Concepts/`)

**Update state**: Mark Task 8 completed

---

## Usage Example

### Scenario: Create document about YOLO

```bash
# 1. Create structure (any valid location)
mkdir ~/projects/generator-yolo
mkdir ~/projects/generator-yolo/ingest

# 2. Place sources in /ingest/
cp paper-yolo-v1.pdf ~/projects/generator-yolo/ingest/
cp tutorial-yolo.md ~/projects/generator-yolo/ingest/

# 3. Copy state template
cp .agents/skills/document-generator/templates/document_state.md \
   ~/projects/generator-yolo/

# 4. Load skill
skill name=document-generator
```

> The project can be at any location: `02_Projects/Active/`, `~/projects/`, `/tmp/`, etc.

Then execute each prompt sequentially.

---

## Summary Workflow

```
[Sources in /ingest/]
          ↓
    a_ingestion → sources.md
          ↓
    b_structure → structure.md
          ↓
    c_writing → document.md
          ↓
    d_densification → document.md (x3)
          ↓
    e_refinement → document.md
          ↓
    f_formatting → document_final.md
```

---

## Notes

- Keep `sources.md` as constant reference throughout the process
- The `document_state.md` file allows resuming from any point
- Prompts can be executed in separate sessions
- See [PIPELINE.md](PIPELINE.md) for details of each stage
- See [STATE.md](STATE.md) for state file handling

## Final Document Location

The pipeline saves `document_final.md` in the **project root** where the pipeline was executed. This applies regardless of project location:

```
# Projects outside of Obsidian
~/projects/my-doc/
├── ingest/
├── sources.md
├── structure.md
├── document.md
└── document_final.md  # here

# Projects in Obsidian (vault)
my-vault/projects/doc-actual/
├── ingest/
├── sources.md
├── structure.md
├── document.md
└── document_final.md  # here (copy manually if desired)
```

**For Obsidian:** After generating the document, copy manually to desired permanent location (e.g., `01_Knowledge/Concepts/`, `05_Templates/`, etc.)
