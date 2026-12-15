---
name: stage-0-check-inputs
description: Stage 0 of /tailor. Checks the working folder has exactly one resume (.pdf or .docx) and a non-empty jd.txt. Stops with a clear error if not. Creates output/HandoffState.json.
---

# Stage 0 — Check inputs

Goal: make sure the folder is ready **before** any work is done.

## Steps

1. Take `<folder>` from the command (the argument, or the current directory). Use its absolute path.
2. Look for the resume: files directly in `<folder>` ending in `.pdf` or `.docx` (case-insensitive). Ignore anything inside `output/`.
   - **None found** → fail with: `No resume found in <folder>. Add your resume as a .pdf or .docx file and run /tailor again.`
   - **More than one found** → fail with: `Found <n> resumes (<names>). Keep only one resume file in the folder and run /tailor again.`
3. Look for `<folder>/jd.txt`.
   - **Missing** → fail with: `jd.txt not found in <folder>. Paste the job description into a file named jd.txt and run /tailor again.`
   - **Fewer than 50 characters after trimming** → fail with: `jd.txt is too short (<n> characters). Paste the full job description (at least 50 characters).` (The 50-character minimum is the same rule the web app's backend uses.)
4. Create `<folder>/output/` if it does not exist.

## Writing the result

**On success**, write `<folder>/output/HandoffState.json` (overwrite any old one):

```json
{
  "folder": "<absolute path>",
  "stages": { "0": "done" },
  "inputs": { "resume_file": "<file name>", "resume_type": "pdf or docx", "jd_file": "jd.txt" }
}
```

**On failure**, write the same file with `"stages": { "0": "failed" }` and `"error": "<the message>"` (if the folder itself does not exist, skip the file). Then print the error message to the user exactly as written above and **tell the command to stop** — no later stage may run.

Do not read the resume or JD contents here beyond the length check. That is Stage 1's job.
