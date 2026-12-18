---
name: confidentiality-review
description: Gate check for anything leaving the candidate's hands (resumes, LinkedIn text, cover letters, application answers, repos). Catches true but sensitive detail such as exploitable mechanics, interview-only specifics and implied incidents. Run before a draft goes out and after any external rewrite.
---

# Confidentiality review

Some of a candidate's strongest stories are true and too specific to publish. On the page they get a generalized line; the specifics stay for interviews.

**Sources:** the interview-only list and approved generalized wording in `boundaries.md`. This skill holds no rules of its own; new rulings go into `boundaries.md`.

## What to check
1. **Exploitable mechanics:** anything explaining how a control was bypassed, how fraud was detected (signals, rules, thresholds), or how a system can be attacked. The page says a gap was identified and escalated, never how it worked.
2. **Interview-only specifics:** search the document for every item on the interview-only list.
3. **Implied incidents:** wording suggesting an exposure actually happened ("before it was exploited", "after the breach").
4. **Other people and employers:** named colleagues' personal details, internal disputes, confidential figures, client names, unreleased products.
5. **Public repos and portfolios:** no personal data files, credentials, internal documents or employer code.

## How to review
Read every line, including header, summary and skills. For each hit: quote it, name the category, and propose the approved generalized line, or flag it for the candidate when none exists.

## If it has already been sent
Say so plainly, note which company holds it, and prepare a consistent interview answer. Don't resend unless the candidate decides to.

## Output
`CONFIDENTIALITY REVIEW: Clear` or a list of hits with category and proposed replacement.
