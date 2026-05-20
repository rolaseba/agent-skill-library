# Document Generation Pipeline

## Description of the 6 Stages

### 1. Ingestion (a_ingestion.md)

Converts all PDFs from `/ingest/` to Markdown and unifies all sources into a single `sources.md` file.

**Processing:**
- PDFs → Markdown (keep originals)
- Markdown/text → use directly
- Unify in `sources.md` with clear structure

**Rules:**
- DO NOT delete original PDFs
- DO NOT overwrite existing markdown without validating
- If `.md` exists, verify content before regenerating

### 2. Structure (b_structure.md)

Generates a complete hierarchical structure of the document.

**Includes:**
- Main sections
- Subsections
- Dimensions: theoretical foundations, implementation, metrics, use cases, limitations

**Detects:**
- Recurring topics across sources
- Contradictions or different approaches

**Output**: Expanded index in Markdown

### 3. Base Writing (c_writing.md)

Develops the complete document following the structure.

**Style:**
- Clear and explanatory
- Not extremely dense
- Integrate sources (do not just list them)

**DO NOT:**
- Optimize yet
- Add unnecessary complexity

### 4. Densification (d_densification.md)

**Automatic: 3 iterations without intervention**

Each iteration:
1. Identifies vague concepts, oversimplified explanations, lack of precision
2. Incorporates specific algorithms, LaTeX formulas, metrics, concrete examples
3. Rewrites by eliminating redundancy, compacting text, merging ideas

**Rules:**
- DO NOT significantly increase length
- YES increase technical density
- Each iteration must be clearly better

**Control:**
- Before: list detected improvements
- After: list what was improved

### 5. Refinement (e_refinement.md)

Improves editorial quality of the document.

**Improves:**
- Flow between sections
- Transitions
- Organization

**Maintains:**
- Technical density achieved

**Eliminates:**
- Ambiguity
- Unnecessary phrases

### 6. Final Format (f_formatting.md)

Converts to final version optimized for reading.

**Improves Markdown:**
- Clear and consistent titles
- Comparative tables
- Structured lists

**Adds:**
- Technical blocks (code, quotes)
- LaTeX equations

**Ensures:**
- Visual consistency
- Clear navigation
