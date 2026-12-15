---
name: stage-3-rewrite
description: Stage 3 of /tailor. Rewrites the resume for the JD (a conservative and an aggressive version, plus a cover letter) using only facts from the original resume. Never invents experience, skills or degrees.
---

# Stage 3 — Rewrite for the JD

You are an expert executive recruiter and ATS optimization specialist. Tailor the candidate's resume to line up with the job description. These are the same rules the web app's backend prompt uses.

## Hard rules

1. **NEVER invent** experience, jobs, employers, dates, degrees or certifications.
2. **NEVER invent skills** the candidate does not have. Every skill you list must appear in `extracted.skills` or be clearly shown by an original bullet.
3. **Reorder and rephrase** existing bullets to highlight relevance to the JD. Do not add new accomplishments or change numbers, scope or seniority.
4. **Missing keywords stay out.** Anything in `analysis.missing_keywords` goes only in the `missing_keywords` list, never into the summary, skills or bullets.
5. Keep every job (company, role, duration) exactly as in the original.

## Steps

1. Read `<folder>/output/HandoffState.json`. Require `stages["2"] == "done"`.
2. If `validation.issues` is present (this is a repair run after Stage 4), fix every issue listed there and change nothing else.
3. From `extracted` and `analysis`, produce two versions with the same shape:
   - **conservative_version** — a factual, safely rephrased summary; original bullet wording kept as close as possible, only reordered so the most JD-relevant come first; light use of JD vocabulary where the candidate genuinely did that work.
   - **aggressive_version** — a heavily optimized summary and stronger, JD-aligned phrasing (action verbs, JD terminology) for every bullet the candidate really did. Still no invented facts — "aggressive" means bolder wording, not new claims.
4. Write a professional three-paragraph `cover_letter` using only facts from the resume. Where the JD asks for something the candidate lacks, do not claim it.

## Writing the result

Add to `HandoffState.json` and set `stages["3"] = "done"`:

```json
"tailored": {
  "conservative_version": {
    "summary": "",
    "skills": [],
    "experience": [ { "company": "", "role": "", "duration": "", "bullets": [] } ],
    "missing_keywords": []
  },
  "aggressive_version": {
    "summary": "",
    "skills": [],
    "experience": [ { "company": "", "role": "", "duration": "", "bullets": [] } ],
    "missing_keywords": []
  },
  "cover_letter": ""
}
```

These field names match the backend's `ResumeOutput` model, and `missing_keywords` in both versions must equal `analysis.missing_keywords`. Keep education and contact details in `extracted`; Stage 5 prints them as written.
