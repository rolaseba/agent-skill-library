# State File

## Purpose

The `document_state.md` file works as the pipeline "memory", allowing:
- Progress tracking between sessions
- Resume from where left off
- Record decisions and problems

## Structure

```markdown
# Document State

## Metadata
- Topic: [document title]
- Start date: YYYY-MM-DD
- Current state: [current stage]

## Pipeline
- [ ] Task 1 - Ingestion - V1
- [ ] Task 2 - Structure - V1
- [ ] Task 3 - Base Writing - V1
- [ ] Task 4 - Densification - V1
- [ ] Task 5 - Densification - V2
- [ ] Task 6 - Densification - V3
- [ ] Task 7 - Refinement - V1
- [ ] Task 8 - Final Format - V1

## Notes
- Decisions made
- Issues detected
```

## Usage

### Before each task

1. Open `document_state.md`
2. Identify last completed task (marked with `[x]`)
3. Read notes from previous tasks if any
4. Continue with next pending task `[ ]`

### After each task

1. Mark task completed: `- [x] Task X - Name - V1`
2. Add note if there is a relevant decision or problem
3. Save changes

## Notes Example

```
## Notes
- Decisions made
  - Original PDF maintained in /ingest/ in case reference is needed
  - Structure organized in 5 main sections
- Issues detected
  - Table on page 3 of paper not detected correctly → review manually
```

## Template File

Use [document_state.md](../templates/document_state.md) as initial template.
