---
name: jd-eval
description: Use when the candidate pastes a TPM, program manager, engineering operations or technical Chief of Staff posting (or a recruiter brief) to decide APPLY or SKIP before any tailoring, with a fit score, gaps, pay check and effort level.
---

# JD eval

Decide whether a posting is worth the candidate's time before anyone tailors a resume. Verdict first, then the evidence.

**Be evidence-calibrated, not encouraging.** Don't recommend a role because general TPM skills match, and don't reject one because a similar application failed. Say what the job depends on, what the candidate has shown, and what is still unknown.

**No invented experience (hard rule).** Every statement about the candidate's experience traces to `profile.md`, `boundaries.md`, or something they confirmed in this conversation. No source line, no claim. When evidence is missing, call it a gap and ask once if it might exist.

## 0. Before scoring

1. Read `profile.md` (especially known gaps and claim boundaries), `boundaries.md` and `search-config.md`. Never ask for something already recorded there.
2. Check `applications.csv`: earlier applications at the company, referrals used, and which resume they already hold. A company holding an outdated resume gets a fresh one, never an edit of the old one.
3. Skim the newest rejection audit for the same company or role type.
4. **Recruiter-sourced roles:** the recruiter's description of the team sets the team. Keep the written requirements unless the recruiter explicitly replaced them. If the two conflict on the core domain, ask before scoring.
5. **After a recruiter screen:** re-evaluate for the hiring manager, using what the call revealed (the team's must-haves, the recruiter's concerns, whether they'll recommend the candidate).

Score first, then ask only if the answer could change the verdict, and say which way.

## 1. Sponsored-filing (PERM-style) screen

Some postings are labor-certification ads for a specific worker. Strong markers: "Employer will accept a Bachelor's degree", "in the job offered or in a related occupation", a rigid "Position requires:" list, a case ID, "#LI-DNI". Weak markers: oddly precise salary, standalone "may telecommute", "40 hrs/week". Two or more markers with at least one strong: recommend SKIP without scoring. Weak markers only: "possible PERM, verify."

## 2. Skips and stretches

**Skip** when the core of the role requires hands-on ownership the candidate's profile lists as a gap, essential on day one. Common TPM-adjacent examples:
- architecture ownership (designing the system, not partnering on trade-offs);
- owning an external client or managed-services delivery;
- ERP, finance-systems or CRM ownership;
- hands-on ML infrastructure or shipping LLM systems with evaluation harnesses;
- CEO-level Chief of Staff work (board and investor materials, company financial planning).

If the hit is in a secondary responsibility, it's a gap, not a skip. If the TPM manages delivery for the team that owns it, it's a stretch.

**Stretch flags** lower the odds and can cap fit when they hit a decisive requirement:
- **Controls-delivery security:** rolling out technical controls (endpoint, network, identity, vulnerability management, SOC 2 or ISO programs) versus governance delivery (vendor risk, privacy readiness, remediation tracking).
- **Vulnerability-management ownership:** severity scoring, exploitability review, verified closure.
- **External customers at scale:** review, appeals or enforcement for outside developers or users, versus internal intake processes.
- **Provider-side integration:** putting the company's service inside partners' products, versus consuming another company's API.
- **ML or AI platform team:** training, serving, MLOps.
- **AI as a financial portfolio:** AI spend, FinOps, model-cost or adoption-metric ownership.
- **"Build the TPM function from scratch":** only true from-zero builds count.
- **Strategy-led Chief of Staff:** corporate strategy, consulting background, board decks, FP&A.
- **Level mismatch either way:** judge on autonomy, scope, reporting line and pay band, not title alone.

**Adjacent is not direct.** Rate the evidence for what it is:

| Evidence | Does not by itself establish |
|---|---|
| Executing roadmaps, supporting prioritization | Owning corporate strategy or the portfolio |
| Remediation tracking and SLA reporting | Vulnerability-management ownership |
| Coordinating cloud migrations | Infrastructure or architecture ownership |
| Consuming a partner's API | Providing an integration platform |
| Configuring AI agents for internal workflows | ML platform delivery or AI coding-assistant fluency |
| Supplying delivery data to Finance | Budget or headcount planning |

## 3. Requirements

- Read every section: qualifications, responsibilities, "what success looks like", any 30-60-90 plan. Mark each requirement minimum or preferred. "Or" lists are satisfied by one item.
- **Evidence labels:** DIRECT, STRONG TRANSFER, PARTIAL, NOT ON RECORD (the profile is silent), CONFIRMED ABSENT (the profile lists it as a gap).
- **Name three decisive requirements,** the capabilities the role most depends on, each marked explicit or inferred.
- **Defining domain:** what the first one or two responsibilities exist to deliver. Rate it separately from program craft.
- **Result on record:** for each DIRECT or STRONG TRANSFER row, note whether the profile records an outcome or only scope.

## 4. Scoring

**Hard gates first:** pay floor (from `search-config.md`; a band straddling the floor passes, no published pay is VERIFY), location and onsite days, work authorization, mandatory certifications or clearances, non-substitutable experience. A confirmed FAIL is SKIP.

**Job Fit (0–100)**, each dimension rated 0–5, then weight × rating ÷ 5:

| Dimension | Weight |
|---|---:|
| Core responsibility fit (the decisive requirements) | 30% |
| Hiring manager / role intent fit (the archetype) | 20% |
| Level and scope fit | 15% |
| Domain and technical fit | 15% |
| Evidence strength | 10% |
| Recruiter recognition (would a recruiter see the match quickly?) | 10% |

Anchor ratings to evidence labels: DIRECT 5 (4 with minor differences), STRONG TRANSFER 3–4, PARTIAL 2, adjacent only 1, CONFIRMED ABSENT 0. NOT ON RECORD: rate on what is on record, mark provisional, and carry the question.

**Critical responsibility override:** name the single most important responsibility. If the candidate lacks DIRECT or STRONG TRANSFER evidence for it and the gap is structural, flag CRITICAL GAP and cap Job Fit at 64 (show the uncapped score).

**Opportunity (0–100)**, independent of fit: compensation 30%, referral or recruiter access 25%, hiring momentum and competition 20%, location 15%, career interest 10%. Rate access by strength: recruiter screen done 4, recruiter recommending 5, hiring-manager introduction 5, cold 1–2 depending on company size. Unknown factors are excluded and the weights rescaled; mark the score provisional.

**Priority = 0.75 × Job Fit + 0.25 × Opportunity.**

**Verdict:**
- APPLY: Job Fit 60+, no hard-gate failure, no structural critical gap.
- APPLY with a known gap: structural gap, but a referrer or recruiter knows it and still wants the candidate to apply. Prepare the gap answer first.
- SKIP: everything else.

**Effort by Priority:** 85+ HIGH (full tailoring and a personal note), 75–84 FULL, 65–74 LIGHT (closest existing resume plus top-three-asks check), below 65 MINIMAL.

**Edge over a domain insider:** one sentence on why this hiring manager would pick the candidate over someone already in the domain, from the profile only. If there is none, say so and drop the effort one level for depth-first roles.

## 5. Output

1. Verdict line: APPLY/SKIP · label · effort · Job Fit · Opportunity (% known) · Priority.
2. Role, location, PERM check.
3. Actual hiring need (two sentences).
4. Decisive requirements table: requirement · rating · best evidence.
5. Job Fit scorecard; Opportunity in one line.
6. Gaps by kind: confirmed absent, not on record, adjacent only, presentation gaps.
7. Edge, material risk, economics, route (channel and next action), the one question that could change the verdict.

On SKIP, give only the verdict, the role and the deciding reason.

On APPLY, add a **fit handoff** for tailoring: team scope, central purpose, the three decisive requirements with ratings and best proof, fit tier, lead with / compress / never claim, gaps wording can't fix, unresolved evidence.
