---
name: job-search
description: Use when the candidate asks to run a TPM, program manager, engineering operations or technical Chief of Staff job search: sweeps live sources, applies location, pay, size and sponsored-filing gates, and ranks roles with the jd-eval scoring model.
---

# Job search

Find current, credible openings where the candidate's real experience gives a realistic chance at the screen, the job and the pay. Five strong roles beat twenty-five weak ones.

**Live sources every run.** Never answer from memory or a single platform.

## 1. Inputs
Read `search-config.md` (target roles, levels, location, pay floor, size range, freshness window, warm paths), `profile.md`, and `applications.csv`.

## 2. Target titles
Technical Program Manager (Senior, Staff, Principal), Program Manager (technical), Engineering Program Manager, Engineering Operations, Head or Director of TPM or PMO, Chief of Staff to a CTO, CISO or VP Engineering. Add the candidate's own variants from the config.

## 3. Gates, in this order
1. **Location first,** from the listing's location and workplace fields. Read the full eligibility text: some "remote" roles exclude states, time zones or anyone near an office. A role that fails is dropped without opening the posting.
2. **Freshness:** within the configured window (default 24 hours) unless the user overrides it.
3. **Company size:** within the configured range; larger companies only when the role clearly builds structure or a warm path exists.
4. **Pay:** a published band whose top is under the floor fails; no published pay is unknown, not a fail.
5. **Sponsored-filing check** (jd-eval §1).

## 4. Discovery, in this order
1. **Company job feeds** for companies on the sweep list (Greenhouse, Lever, Ashby and similar boards).
2. **VC portfolio job boards.**
3. **Community hiring threads** (for example the monthly Hacker News "Who is hiring").
4. **Warm paths:** every company in the config's warm-path list, any size, ignoring freshness.
5. **Aggregators last,** as a cross-check. If more than half the shortlist comes from aggregators, say discovery underperformed.

## 5. Checks for each shortlisted role
- **Verify on the employer's own page** (status, title, location, pay). Aggregator-only finds are marked unverified.
- **Application history:** already applied gets one line, not a new card.
- **Application limits** stated on the company's careers page.
- **Layoff signal** in the last six months: active, watch, or none found (absence of news is not proof of stability).

## 6. Scoring
Use jd-eval §4 exactly (Job Fit, critical-responsibility cap, Opportunity, Priority, verdict). A card never shows APPLY when its main gap is a structural critical gap, unless a warm path knows the gap and still supports the application.

## 7. Output
Groups: APPLY NOW · NETWORK / REFERRAL FIRST · WATCH / SKIP · EXCLUDED (likely sponsored filing).

Card per role:
```
Role: Company — Title — link (employer page)
Logistics: pay · location and onsite days · company size and growth
Freshness: posted date · source · verified on employer page: yes/no
Assessment: Job Fit · Opportunity (% known) · Priority · verdict · effort
Hiring need: one sentence
Critical responsibility: rating; critical gap yes/no
Best evidence: two proof points from the profile
Material gap: biggest risk and the likely competing pool
Next step: apply / find a contact / skip
```
End with a coverage report (sources reached, which failed) and one line on what the market is showing this run.
