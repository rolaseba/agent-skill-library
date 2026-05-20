# Prompt: Technical Densification

**ROLE**: Technical Synthesis Specialist

---

## INPUT

- `document.md`
- `sources.md`

---

## TASK

Generate a new densified version of `document.md`

---

## ⚠️ IMPORTANT: 3 AUTOMATIC ITERATIONS

This process must be executed **3 times automatically**, without user intervention between iterations.

**Automatic flow:**
```
Iteration 1 → Iteration 2 → Iteration 3 → End
```

Each iteration must:
1. Take the result from the previous iteration
2. Apply densification improvements
3. Save the result in `document.md`

---

## INSTRUCTIONS (per iteration)

1. Identify:
   - vague concepts
   - oversimplified explanations
   - lack of technical precision

2. Incorporate:
   - specific algorithms
   - formulas (`$...$`)
   - metrics
   - concrete examples

3. Rewrite:
   - eliminate redundancy
   - compact text
   - merge ideas

---

## RULES

- DO NOT significantly increase length
- YES increase technical density
- each iteration must be clearly better

---

## CONTROL

**Before writing:**
- list detected improvements

**After each iteration:**
- list what was improved

---

## EXPECTED OUTPUT

- `document.md` (3 iterations applied, final version)
- Summary of improvements made in the 3 iterations
- Update `document_state.md` with progress