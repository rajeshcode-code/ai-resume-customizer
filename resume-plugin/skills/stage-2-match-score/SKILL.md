---
name: stage-2-match-score
description: Stage 2 of /tailor. Compares the extracted resume facts with the JD keywords, gives a match score and an ATS score (0-100), and lists matched and missing keywords. Writes to HandoffState.json.
---

# Stage 2 — Match and score

Goal: measure how well the resume already fits the JD, and say honestly what is missing.

## Steps

1. Read `<folder>/output/HandoffState.json`. Require `stages["1"] == "done"`; otherwise stop.
2. Use **only** `extracted` from the state file. Do not re-read the resume.
3. For every keyword in `jd_keywords.required` and `jd_keywords.preferred`, decide whether the resume **demonstrates** it:
   - **Matched** — the skill list or an experience bullet clearly shows it (same word, a common spelling variant such as "Node.js"/"NodeJS", or an obvious synonym).
   - **Missing** — nothing in the resume shows it. Be strict: a related skill is not the same skill. Do not count something because it is "probably" known.
4. Score (integers 0–100):
   - `match_score` — how well the candidate's real experience fits the role. Weight `required` keywords about twice as much as `preferred`, and consider relevance of roles and seniority, not just keyword count.
   - `ats_score` — how well the resume as written would pass keyword filters: share of JD keywords literally present in the resume text, plus a standard-sections check (summary, skills, experience, education). Lower it if the resume has none of the standard sections.
5. Write a one-sentence `score_reason` for each score so the user can see why.

## Writing the result

Add to `HandoffState.json` and set `stages["2"] = "done"`:

```json
"analysis": {
  "match_score": 0,
  "ats_score": 0,
  "score_reason": { "match": "", "ats": "" },
  "matched_keywords": [],
  "missing_keywords": []
}
```

`missing_keywords` is the list Stage 3 must **not** weave into the resume and Stage 4 will check is reported. Keep the JD's own wording for each keyword.
