---
name: stage-1-extract
description: Stage 1 of /tailor. Reads the resume and jd.txt and extracts the candidate's skills, experience, education and the JD's keywords into HandoffState.json. Extraction only — no scoring or rewriting.
---

# Stage 1 — Extract

Goal: turn the resume and the JD into clean, structured facts. This is the **source of truth** every later stage is checked against.

## Steps

1. Read `<folder>/output/HandoffState.json`. If `stages["0"]` is not `"done"`, stop and say Stage 0 has not passed.
2. Read the resume text:
   - **PDF** → open it with the Read tool (it can read PDFs). If the text comes out empty, the PDF is probably a scan: stop and tell the user the resume has no selectable text.
   - **DOCX** → extract the text with `python-docx` (`Document(path).paragraphs` and table cells) via a short Python command. If `python-docx` is missing, say so and ask before installing it.
3. Read `<folder>/jd.txt`.
4. Extract, **copying wording from the documents, not paraphrasing**:
   - `candidate`: `name`, `email`, `phone`, `location`, `links` (only what is printed on the resume; leave a field `""` if absent).
   - `skills`: every skill, tool, language or technology the resume names, de-duplicated, in the resume's own spelling.
   - `experience`: one entry per job — `company`, `role`, `duration` (as written), `bullets` (the original bullets, unchanged).
   - `education`: one entry per degree — `institution`, `degree`, `year` (as written).
   - `jd_keywords`: the skills, tools, technologies, qualifications and domain terms the JD asks for, de-duplicated. Put each in one of two groups: `required` (must-have wording like "required", "must", "x+ years") or `preferred` (everything else).
5. Do **not** score, judge, rewrite or add anything. If something is unclear in the resume, leave it out rather than guessing.

## Writing the result

Add to `HandoffState.json` (keep everything already there) and set `stages["1"] = "done"`:

```json
"extracted": {
  "candidate": { "name": "", "email": "", "phone": "", "location": "", "links": [] },
  "skills": [],
  "experience": [ { "company": "", "role": "", "duration": "", "bullets": [] } ],
  "education": [ { "institution": "", "degree": "", "year": "" } ],
  "jd_keywords": { "required": [], "preferred": [] }
}
```

The `experience` entries use the same fields as the web app's `ExperienceItem` (company, role, duration, bullets) so later stages can reuse them directly.
