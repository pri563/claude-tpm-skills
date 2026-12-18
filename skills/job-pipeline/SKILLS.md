---
name: job-pipeline
description: Use to run the full TPM job-search pipeline: job-search shortlist, the candidate picks roles, then jd-eval, resume-tailoring, independent resume-review, hand-over, and a learning log.
---

# Job pipeline

This skill orders the others; each stage follows its own skill. The candidate decides what to apply to. The pipeline never submits an application or contacts anyone.

## Stage 1: search
Run job-search and save the output to `outputs/shortlist-YYYY-MM-DD.md`.

## Stage 2: shortlist
Merge any other source lists the candidate keeps, putting every role through the same gates. Deduplicate by company and title. Number the roles (S1, S2…) and group them APPLY NOW / NETWORK FIRST / WATCH-SKIP. Add each to the decision log in `learning-log.md`.

## Stage 3: stop for picks
Ask which roles to pursue, and briefly why notable ones are skipped (the most useful learning signal). In unattended runs, stop here.

## Stage 4: evaluate and tailor (per pick)
1. Save the posting text. Run jd-eval.
2. If SKIP, report and move on. If it needs one answer first, ask and hold.
3. Save the fit handoff and run resume-tailoring from it. Stop and ask only when a needed fact isn't recorded, sources conflict, or tailoring would need a never-claim item.

## Stage 5: review and hand-over
1. Run resume-review in a fresh subagent with file paths only (posting, draft, profile, boundaries, this session's corrections). It never sees the handoff or the reasoning.
2. Fix blockers with sourced wording; send material improvements to the candidate with their trade-off. Re-review after non-trivial changes, two rounds maximum.
3. Hand over: the draft, fit tier, verdict, review status, gaps wording can't fix, new wording to approve, what to verify, and the application link from the employer's page only (never a constructed URL).

## Stage 6: learning
Record verdicts, review calls and outcomes in `learning-log.md`. Add a pattern only when at least three rows support it, grade its evidence, check it against roles that progressed, and keep its effect to ranking or a note, never a gate. Proposed rule changes wait for the candidate's approval and are recorded in `skills-changelog.md`.
