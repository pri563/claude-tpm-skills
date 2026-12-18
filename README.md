# claude-tpm-skills
TPM specific Skills to use in Claude for JD eval, resume building

# TPM job search skills for Claude

A set of Claude skills for running a technical program manager (TPM) job search with evidence instead of guesswork: find roles, decide which are worth applying to, tailor a resume without overclaiming, review it independently, prepare for interviews, and learn from rejections.

They're written for Technical Program Managers, Program Managers, Engineering Operations and Chief of Staff (technical) roles, from Senior through Principal and Director.

## The skills

| Skill | Use it to |
|---|---|
| `job-search` | Find current openings that pass your location, pay and company-size gates, and rank them |
| `jd-eval` | Decide APPLY or SKIP on one posting, with a fit score, gaps and an effort level |
| `resume-tailoring` | Draft a tailored resume from the posting outward, using only verified facts |
| `resume-review` | Review a draft independently before it goes out |
| `confidentiality-review` | Catch true but sensitive detail before anything leaves your hands |
| `interview-prep` | Build a prep pack, gap answers, a recruiter follow-up note and a debrief |
| `reject-ghost-audit` | Work out whether a rejection was a fit problem, a resume problem or noise |
| `job-pipeline` | Chain the above: search, shortlist, your picks, evaluation, tailoring, review |

## Setup

1. Copy `templates/profile-template.md` to `profile.md` and fill it in. It's the single source of truth for your experience. Every skill reads it, and nothing goes on a resume unless it's there.
2. Copy `templates/boundaries-template.md` to `boundaries.md`. Record the ceiling for each sensitive or easily inflated claim, and anything that's interview-only.
3. Copy `templates/search-config-template.md` to `search-config.md` and set your target roles, location, pay floor and company-size range.
4. Keep an applications tracker (`applications.csv`), a `learning-log.md` and a `skills-changelog.md` (templates included).
5. Install each folder under `skills/` the way your Claude client loads skills (check its current documentation), and keep your personal files in the folder you work from.

## Principles built into every skill

- **No invented experience.** Every claim traces to a line in your profile, your boundaries file, or something you confirm in the conversation. A gap stays a gap.
- **Fit decides whether to apply; opportunity decides how hard to try.** A great company never turns a weak fit into an APPLY.
- **Adjacent is not direct.** Coordinating with a team that owns something is not owning it. The skills name the bridge and its limits.
- **Independent review.** The reviewer doesn't see the drafter's reasoning, so it can't inherit its blind spots.
- **Learn from outcomes honestly.** Every lesson is graded: employer-stated, stage outcome, or inferred. Inferred patterns stay provisional.

## Your files are private

The skills hold no personal data. Your `profile.md`, `boundaries.md`, tracker and generated resumes do. Keep them out of any public repo (the included `.gitignore` excludes them).

## License

MIT. See [LICENSE](LICENSE).

