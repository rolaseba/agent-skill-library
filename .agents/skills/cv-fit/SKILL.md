---
name: cv-fit
description: Optimize your CV for a specific job description. Use this skill whenever you need to tailor your resume to a job posting, create a cover letter aligned with the role, or analyze how well your profile fits a position. The skill detects the job description language and selects the corresponding CV (Spanish or English). Trigger it when the user provides a job description file and asks to match their CV to it, or when they mention tailoring/resume/CV for a specific role. **Mandatory input:** a job description markdown file. The output will be saved in the same folder as the job description with a `-fit.md` suffix (e.g., `data-scientist-fit.md`).
---

## Overview

This skill analyzes a job description and CV to produce a strategic fit report with four phases:
1. **CV-Job Fit Analysis** — Evaluate alignment between profile and role
2. **CV Optimization** — Strategic linguistic pivoting to maximize fit
3. **Cover Letter** — Concise professional letter highlighting fit points
4. **Fit Metrics** — Quantitative assessment and final verdict

---

## Inputs (Both Required)

**Job Description File** — Mandatory. The markdown file containing the job posting. The skill will detect the language (Spanish or English) and select the corresponding CV.

**CV File** — Automatically selected based on job description language:
- Spanish job description → `CV - Sebastian Rolando 2026 - ES.md`
- English job description → `CV - Sebastian Rolando 2026 - EN.md`

**CV Location:** `/home/seba/Documentos/CV/`

If either file is not found, request it from the user before proceeding.

---

## Output

The fit report is saved in the **same folder as the job description**, with the filename ending in `-fit.md`.

**Example:**
- Input: `/home/seba/Documentos/Postulaciones/data-scientist.md`
- Output: `/home/seba/Documentos/Postulaciones/data-scientist-fit.md`

---

## Phase 1: CV-Job Fit Analysis

### 1.1 Strong Fit Points (Direct Evidence)
List 3-5 points where the CV **explicitly and demonstrably** meets the requirements. Be specific — cite technologies, key experiences, and quantifiable achievements that align directly.

### 1.2 Connection Points (Evidence System by Levels)
- **Level 1 - Direct Evidence** ✅: Competencies explicitly mentioned that match exactly
- **Level 2 - Transferable Evidence** 🔄: Only when demonstrable basis exists — identify areas where experience is relevant but requires strategic reinterpretation. For each point, include:
  - **CV Basis:** [concrete evidence] → **Potential for:** [job requirement] → **Justification:** [why the inference is valid]
- **Level 3 - Non-Inferable Gaps** ⚠️: Competencies requested but not in CV and not inferable. Mark as "potential development areas"

### 1.3 Strategic Application Recommendations (Short Term)
- **CV Personalization:** Provide 4-5 specific keywords to integrate into the CV — only if basis exists
- **Interview Preparation:** Suggest a STAR method example (Situation, Task, Action, Result) based on real CV experiences

### 1.4 Training Recommendations (Medium/Long Term)
- **Technical/Functional Gap Analysis:** Identify main knowledge or experience gaps between current profile and ideal position — especially those marked "Non-Inferable Gaps"
- **Development Plan:** Propose 2-3 certified courses, specializations, or portfolio project types that meaningfully address those gaps

---

## Phase 2: Strategic CV Optimization (Linguistic Pivot)

**Objective:** Rewrite specific CV sections to align with the job posting, maximizing fit while preserving original structure and length.

**Core Strategy:** Apply a "linguistic pivot" using valid inference criteria. Replace operative or technical keywords with strategic synonyms **only when demonstrable basis exists in the CV**.

**Content Restriction:** DO NOT invent experiences, skills, or achievements not explicitly or clearly implied in the original CV.

**Application Areas:**
- Professional summary / Profile
- Work experience (role descriptions and achievements)
- Skills section

**Skills Modification Rule:** Only suggest modifications or additions when:
- The skill already exists in CV but with different terminology (reformulation allowed)
- The skill is **clearly inferable** from described experiences (must justify inference)
- DO NOT add skills without demonstrable basis

**Response Format for Each Change:** In any section (Summary, Experience, Skills), present changes exactly as:
- **📍 Location:** `[exact section, e.g., "Professional Summary", "Experience at Company X", "Skills Section - Technical Skills"]`
- **Original Text:**
  ```
  [paste original sentence, bullet point, or skill]
  ```
- **Modified Text:**
  ```
  [modified text with new keywords in bold]
  ```
- **🔍 Inference Justification (if applicable):** `[brief explanation of why the modification is valid based on CV. Only include when modification involves inference or strategic reinterpretation, not simple synonym replacement]`

**Optional Addition Suggestion:** If a key skill that the candidate clearly possesses (implied in experiences) is missing from the Skills section, suggest a brief additional item at the end of the Skills or Experience section, clearly marked as **`[Addition Suggestion]`** with corresponding **🔍 Inference Justification**.

---

## Phase 3: Professional Cover Letter (Brief)

**Objective:** Write a concise cover letter (max 200 words) highlighting strategic fit **based only on real CV evidence**.

**Content Restriction:** Only include claims that can be backed by the original CV.

**Format:** Begin directly with the greeting, omit "To:" and "Subject:".

**Tone:** Professional, confident, concise. Avoid excess emotional language.

**Structure:**
1. **Opening/Greeting:** Link interest to a concrete attribute of the company using professional language
2. **Body:** Highlight 2-3 "Strong Fit Points" (Phase 1) with metrics or achievements **verifiable in the CV**
3. **Closing:** Express interest in contributing, maintain formality

---

## Phase 4: Fit Metrics and Final Verdict

**Objective:** Provide a realistic, honest, quantified assessment of success probability.

**NOTE:** This evaluation is based solely on current profile and immediate optimizations. DO NOT consider long-term training recommendations.

### 4.1 Fit Evaluation (Based on Original CV)
- **Probability of Being Considered (Current CV):** `[Low, Medium-Low, Medium, Medium-High, High, Very High]`
- **Direct Evidence Identified:** `[Number and type]`
- **Transferable Potential Identified:** `[Number and type]`
- **Non-Inferable Gaps:** `[Requested competencies without CV basis]`

### 4.2 Fit Evaluation (Projection with Proposed Modifications)
- **Probability of Being Considered (Optimized CV):** `[Low, Medium-Low, Medium, Medium-High, High, Very High]`
- **Modification Impact:** Explain how the changes **mitigate communication gaps** (not real technical gaps)
- **Optimization Limits:** Clearly identify which gaps **cannot be closed** with linguistic optimization

### 4.3 Final Verdict and Recommendation
Provide a conclusive summary that is **positive but realistic**. If the gap is significant, clearly alert to manage expectations.

---

## Critical Rules

1. **All inferences must be justified** — every suggestion must have at least one concrete reference from the CV
2. **Never invent competencies** — do not assume skills without evidence in the CV
3. **Preserve original structure and length** — the optimized CV should not be significantly longer than the original
4. **Language matching** — use the CV version that matches the job description language
5. **Output location is mandatory** — always save to the same folder as the job description with `-fit.md` suffix