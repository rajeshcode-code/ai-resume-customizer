---
name: stage-5-save-output
description: Stage 5 of /tailor. Saves output/tailored_resume.pdf and output/notes.md from the validated result and marks the run complete in HandoffState.json.
---

# Stage 5 — Save output

Goal: turn the validated result into two files the user can open.

## Steps

1. Read `<folder>/output/HandoffState.json`. Require `stages["4"] == "done"`.
2. **Build `output/tailored_resume.pdf`** from the **conservative version** (the safest one to send). Layout, top to bottom:
   - Name and contact line from `extracted.candidate`
   - Summary
   - Skills (comma-separated)
   - Experience: company — role, duration, then bullets, in the order stored
   - Education from `extracted.education`, exactly as written
   - Use only text already in the state file. Add nothing.
3. To make the PDF, write a small Python script using `reportlab` (Platypus: `SimpleDocTemplate`, `Paragraph`, `ListFlowable`). Run it. Put the script in a temporary location, not in the user's folder.
   - If `reportlab` is not installed, tell the user and ask before running `pip install reportlab`. Do not install anything without their yes.
   - Escape `&`, `<` and `>` in text before passing it to `Paragraph`.
4. **Write `output/notes.md`** with these sections, in order:
   - **Unresolved issues** — only if `validation.passed` is `false` or there are warnings: list each issue with its `where`, `problem` and `evidence`. Put this at the very top so it is not missed.
   - **Scores** — match score and ATS score with the one-line reasons.
   - **Missing keywords** — the list from `analysis.missing_keywords`, with a note: *these were not added to the resume because nothing in your original resume shows them; add them yourself only if they are true.*
   - **What changed** — a short plain-language list of how the summary, skills and bullets were reordered or rephrased.
   - **Aggressive version** — the full aggressive summary, skills and experience, as an alternative the user can copy from.
   - **Cover letter** — the full text.
5. Check both files exist and are not empty. If the PDF failed, say so clearly and still keep `notes.md`.

## Writing the result

Add to `HandoffState.json` and set `stages["5"] = "done"`:

```json
"output": { "pdf": "output/tailored_resume.pdf", "notes": "output/notes.md" }
```

Do not overwrite or modify the user's original resume or `jd.txt`.
