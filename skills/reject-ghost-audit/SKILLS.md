---
name: reject-ghost-audit
description: Use when the candidate wants to know why job applications were rejected or ghosted. Runs a per-role ATS-parse and fit-scoring audit to separate genuine mismatches from resume-execution failures and noise.
---

# Rejects and ghosts audit

Separate three causes: the background didn't fit, the resume failed a real fit, or the outcome was noise (competition, timing, a filled req).

## Inputs
For each role: the posting, the exact resume submitted, the rejection text if any, the channel (cold, referral, recruiter), dates, and how far it got. Plus `profile.md` and `boundaries.md`. Score profile fit before reading the resume, so the resume can't bias it.

## Per role (identical structure every time)
1. **ATS parse:** read the resume literally, as keyword software would. List the posting's required terms, tools and certifications as present, missing but true (in the profile), or missing and not on record.
2. **Profile fit (0–100):** jd-eval's Job Fit score from the profile only.
3. **Resume fit (0–100):** the same score from the submitted resume only.
4. **Gap:** profile minus resume. About 10+ points means the resume under-represented a real fit. Name the two to four specific misses.
5. **Verdict,** one plain sentence:
   - "Should not have applied: genuine mismatch."
   - "Should have applied: the resume failed them."
   - "Applied correctly: outcome was noise."

Don't soften the verdict.

## Grade every cause
- **Employer-stated:** the email or recruiter said why.
- **Stage outcome:** how far it got (screen, assessment, hiring manager).
- **Inferred:** the audit's best explanation. Inferred patterns stay provisional, however many cases they collect.

## Synthesis
- Summary table: role, ATS, profile fit, resume fit, gap, verdict, cause grade.
- **Mismatch pattern:** recurring disqualifying requirements, as a checklist to screen against.
- **Resume failure pattern:** dropped proof points, stale facts, missing keywords, wrong emphasis, file-hygiene problems (old contact details, outdated titles).
- **False positives:** resume fit above profile fit means polish disguised a mismatch.
- **Channel pattern:** outcomes by cold, referral and recruiter, and by company size.
- Before proposing any new rule, check it against every application that progressed. If it would have screened out one of them, narrow it.

## Next steps
Two lists: how to target roles, and how to build resumes. Specific enough to act on.
