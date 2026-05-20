# Prompt: Source Ingestion

**ROLE**: Knowledge Engineer specialized in technical data ingestion.

---

## CONTEXT

There is an `/ingest` folder containing multiple heterogeneous sources:
- markdown files
- PDF files
- potentially other text formats

The goal is to build a unified Markdown corpus called:
→ `sources.md`

---

## GENERAL TASK

1. Iterate all files in `/ingest/`
2. Process them by type
3. Unify them into a single clean and structured file

---

## FILE TYPE PROCESSING

### 📄 PDFs

For each `.pdf` file:

1. Convert PDF to Markdown using the best available local tooling.
   - If a PDF skill is available in the current environment, use it.
   - Otherwise use an installed converter or extraction tool and note the method used.

2. Save the result:
   - same base name
   - `.md` extension
   - same `/ingest` folder

   Example:
   `paper_ml.pdf` → `paper_ml.md`

3. Rules:
   - DO NOT delete original PDF
   - DO NOT overwrite existing markdown without validating content
   - if `.md` already exists:
     → verify if it is empty or incomplete before regenerating

---

### 📝 Markdown and text

For `.md` or text files:

- Use them directly as source
- Do not modify them at this stage

---

## CORPUS NORMALIZATION

Once all PDFs have been converted:

1. Unify all sources in `sources.md`

2. For each document:

   Include:

   ```markdown
   ---

   ## Source: [filename]

   ### Type:
   (pdf | markdown | other)

   ### Content:
   [clean content]
   ---
   ```

---

## EXPECTED OUTPUT

- Converted `.md` files in `/ingest/`
- `sources.md` file with all unified sources
- Update `document_state.md` with progress
