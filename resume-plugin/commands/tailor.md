---
description: Tailor the resume in a folder to the job description in jd.txt (6 stages, saves a PDF and notes)
argument-hint: "[folder containing resume.pdf/.docx and jd.txt — defaults to current folder]"
---

Tailor a resume to a job description. The folder to work in is `$ARGUMENTS`; if that is empty, use the current working directory. Call it `<folder>`.

Run the six stages **in order**, one at a time, by invoking each skill with the Skill tool. Do not skip a stage and do not run them in parallel — each stage reads what the previous one wrote to `<folder>/output/HandoffState.json`.

1. `resume-tailor:stage-0-check-inputs`
2. `resume-tailor:stage-1-extract`
3. `resume-tailor:stage-2-match-score`
4. `resume-tailor:stage-3-rewrite`
5. `resume-tailor:stage-4-validate`
6. `resume-tailor:stage-5-save-output`

Rules for the run:

- **Stop on failure.** If Stage 0 reports an error, print its message to the user and stop. Run no further stages.
- **One repair loop.** If Stage 4 reports `"passed": false`, run Stage 3 once more, telling it to fix every issue listed in `validation.issues`, then run Stage 4 again. If it still fails, continue to Stage 5 anyway — Stage 5 will show the unresolved issues at the top of `notes.md` so the user sees them.
- **Never invent.** Nothing may appear in the tailored resume that is not in the original resume. Missing JD keywords are reported, not added.
- **HandoffState.json is the only way stages talk to each other.** Each stage reads it, adds its own section, and writes it back. Never delete earlier sections.

When Stage 5 finishes, give the user a short summary: match score, ATS score, the missing keywords, whether validation passed, and the paths of `output/tailored_resume.pdf` and `output/notes.md`.

## HandoffState.json shape

```json
{
  "folder": "<absolute path>",
  "stages": { "0": "done", "1": "done", "2": "done", "3": "done", "4": "done", "5": "done" },
  "inputs":     { "resume_file": "", "resume_type": "pdf|docx", "jd_file": "jd.txt" },
  "extracted":  { "candidate": {}, "skills": [], "experience": [], "education": [], "jd_keywords": [] },
  "analysis":   { "match_score": 0, "ats_score": 0, "matched_keywords": [], "missing_keywords": [] },
  "tailored":   { "conservative_version": {}, "aggressive_version": {}, "cover_letter": "" },
  "validation": { "passed": true, "issues": [], "keyword_coverage": {} },
  "output":     { "pdf": "output/tailored_resume.pdf", "notes": "output/notes.md" }
}
```

Each stage's own file describes the exact fields it writes. On a Stage 0 failure the file instead holds `"error": "<message>"` and `"stages": { "0": "failed" }`.
