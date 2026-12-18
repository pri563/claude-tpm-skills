---
name: resume-review
description: Use to review any tailored resume, master resume, LinkedIn text, cover letter or application answer before it goes out, and again after any edit round or external AI rewrite. Runs as an independent reviewer and reports findings; it never edits.
---

# Resume review

Find material weaknesses and verify them. Don't manufacture edits to show a review happened.

**No invented experience (hard rule).** An experience claim with no source line in `profile.md`, `boundaries.md` or a confirmed fact is a blocker, including one an external rewrite added.

## 0. Setup
- **Independent by default.** Run in a fresh subagent that receives only file paths: the posting, any recruiter scope note, the draft, `profile.md`, `boundaries.md`, corrections from this session saved to a file, and this skill. It does not see the fit handoff, the drafting conversation or any note on what was cut and why. It reports; the drafting session applies fixes. Maximum two independent rounds, then hand over with open items.
- The reviewer names the three decisive requirements itself; the drafter compares them with jd-eval's afterwards.
- **Regression check:** diff against the last version the candidate approved; wording they chose must survive.

## 1. Fit
- Alignment table: each decisive requirement, the evidence on the page, strong / partial / gap.
- **Six-second scan:** do the header, summary and first two bullets show the top asks and the right level?
- **Best proof present:** re-scan the whole profile against every ask before accepting a cut.
- **Finished results balance plans:** two or more bullets ending at a plan or handoff in one section, with a finished result available elsewhere, is a material improvement.
- **Recruiter read:** every bullet opens with what changed; activity-first bullets with a recorded result get a result-first rewrite; facilitation verbs ("helped", "supported", "brought") get stronger sourced verbs; each summary sentence after the first states an impact.
- **Skills parity and labels:** every skill traces to a source; no headline segment, group header or label is bigger than the bullet behind it.

## 2. Accuracy, every line
For each claim, find the source line. Watch for:
1. ownership verbs inflated (built vs designed vs coordinated);
2. causation inflated (led to vs contributed to);
3. separate facts merged into one;
4. baselines credited as results;
5. confidential mechanics (run confidentiality-review);
6. unfinished work worded as done;
7. targets, forecasts or other teams' numbers credited as results;
8. a metric that doesn't measure what the bullet claims.

Fact hygiene: contact details, titles and dates match LinkedIn, one years-of-experience figure, named requirements in the posting present or deliberately omitted.

## 3. Voice
- Phrase echo of the posting reads generated; describe the evidence in the candidate's words.
- No slogan or defensive sentences, no keyword clusters, no em dashes, no semicolons in bullets.
- Tone stays consistent between summary sentences and bullets.

## 4. Output
```
REVIEW: <file>
Content: Ready / Ready with optional improvements / Needs correction
Submission: Ready / Not yet (reasons)
Independent review: yes (round N) / no (same-session)
Decisive requirements: 1–3 with page evidence and rating
Blockers: … Material improvements: … Optional: …
Plans vs finished results: balanced / note
Confidentiality: clear / flags
Page count: N (renderer)
Open questions for the candidate: …
```
Each finding: severity, exact text, source line, proposed edit using recorded facts only. Say plainly where the draft is fine.

## 5. Miss log
When an external reviewer later catches something verified that this review passed, log it in `skills-changelog.md` with the check that should have caught it. Change a check only when a miss is material or repeats.
