---
name: stage-4-validate
description: Stage 4 of /tailor. Validator that checks the rewritten resume has no made-up facts and that JD keywords are either covered or honestly reported as missing. Lists any issues in HandoffState.json.
---

# Stage 4 — Validator

Goal: catch mistakes before anything is saved. Be skeptical: assume the rewrite may have slipped, and check it against the original facts.

## Steps

1. Read `<folder>/output/HandoffState.json`. Require `stages["3"] == "done"`.
2. Compare `tailored` (both versions and the cover letter) against `extracted`, the original facts. Look for these problems:

   **No made-up facts** (every one of these is a *blocking* issue):
   - A job, company, role or duration that is not in `extracted.experience`, or one that was changed.
   - A skill in either version that is not in `extracted.skills` and is not clearly shown by an original bullet.
   - A number, percentage, team size, tool, or outcome in a bullet that the original bullet does not contain.
   - A degree, certification, or employer in the cover letter that is not in the original.
   - Anything from `analysis.missing_keywords` used in a summary, skills list or bullet as if the candidate had it.

   **Keywords covered** (non-blocking warnings):
   - Each `analysis.matched_keywords` entry should appear in at least one version's summary, skills or bullets. List any that were dropped.
   - Each `analysis.missing_keywords` entry must appear in both versions' `missing_keywords`. List any that are not reported.

   **Completeness** (non-blocking):
   - Every original job is still present; both versions and the cover letter are non-empty.

3. For each problem create an issue: `{ "severity": "blocking" or "warning", "where": "conservative|aggressive|cover_letter", "problem": "<what is wrong>", "evidence": "<the offending text and what the original said>" }`.
4. `passed` is `true` only when there are **no blocking issues**. Warnings alone do not fail the run.

## Writing the result

Add to `HandoffState.json` and set `stages["4"] = "done"`:

```json
"validation": {
  "passed": true,
  "issues": [],
  "keyword_coverage": { "covered": [], "dropped": [], "reported_missing": [] }
}
```

Do **not** edit `tailored` yourself — the validator only reports. If `passed` is `false`, the command sends the issues back to Stage 3 for one repair attempt.
