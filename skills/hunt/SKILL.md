---
name: hunt
description: Run an end-to-end job search for one company when the user says "Hunt" plus a company name. Finds and filters the company's current software roles, skips ones already applied to, tailors one honest resume for the shortlist, checks ATS fit, and ends with apply links.
---

# Hunt: company job sweep

**Trigger:** "Hunt <Company>" (e.g. "Hunt Stripe"). Start immediately; don't ask whether to begin.

Options can follow the company name:
- `Hunt Figma, ATS 96`: set the ATS target for this run
- `Hunt Notion, posted Nov 20+`: set the posting-date cutoff
- `Hunt Stripe, one page`: force a one-page resume
- `Hunt Datadog, referral`: mark this run's roles as referrals
- `Hunt Airbnb, cover letters`: also write a cover letter per role

Also use this skill when the user names a company another way ("sweep Datadog", "shortlist Tesla roles") or pastes a batch of postings from one company.

## Your data

This skill works in any AI tool. It reads five files the user keeps up to date. Look for them in this order: a `job-hunt/` folder in the working directory, files attached to the chat, then the user's saved memory if your tool has one. If a required file is missing, say which one and point to `templates/` in this repo.

**Requirements:** you need web access (search, plus a browser or page fetch) to read careers sites. If you have none, say so and ask the user to paste the postings.

| File | What it holds | Required |
|---|---|---|
| `profile.md` | Canonical facts (employers, dates, total years) and search preferences (filters, ATS target, resume format) | Yes |
| `base-resume.md` | The resume every tailored version starts from | Yes |
| `skills-inventory.md` | Skills and experience the user has **confirmed** are real, and which job each was at | Yes |
| `registry.md` | Every role already tailored for or applied to, with job IDs | Created on first run |
| `tracker.md` | Optional outcome log (channel, response) | Optional |

The settings in `profile.md` override every default below.

## Ground rules

- **Never fabricate.** Every claim on a resume must be backed by `base-resume.md` or `skills-inventory.md`. If a job wants something the user hasn't confirmed, ask. Don't pad, guess, or quietly reword to imply it.
- **Don't guess which job a skill came from.** If the inventory doesn't say, ask before placing it under an employer.
- **Keep canonical facts identical across every version:** employer names, dates, titles, total years, and headline numbers. Recruiters and background checks compare versions.
- **ATS scores are estimates.** Report them as approximate, and never chase points with unconfirmed claims.

## Step 1: Sweep

1. **Find the roles.** Go to the company's own careers site, not job boards, which lag and duplicate. Many companies use an applicant tracking system with a public job feed; read it directly in a browser if you can:
   - Greenhouse: `boards-api.greenhouse.io/v1/boards/<company>/jobs?content=true`
   - Lever: `api.lever.co/v0/postings/<company>?mode=json`
   - SmartRecruiters: `api.smartrecruiters.com/v1/companies/<company>/postings`
   - Workday: the company's `*.myworkdayjobs.com` search page

   If several companies share the name, ask which one. If the careers site can't be reached, fall back to web search and say so.

2. **Filter. Filters are hard rules:** a role that fails any filter is dropped and never shown. Don't list it with a "probably skip" note. Defaults, all overridable in `profile.md`:
   - **Location:** keep only roles with at least one location in the user's target country (default: US), including "Remote – US". A role listing "Toronto or New York" passes. Read the posting body, not just the location tag.
   - **Recency:** drop roles posted more than 3 weeks before today, or before the cutoff the user gave. Use the posting's own date.
   - **Experience:** drop roles requiring more years than the user's `max_years_required`.
   - **Level:** drop the levels listed in `exclude_levels` (default: Principal, Lead, Manager, Director, Intern).
   - **Role types:** drop the categories listed in `exclude_role_types` (e.g. pure ML research).
   - **Hard blockers:** drop roles with a must-have the user clearly can't meet (e.g. 6+ years of native iOS when they have none).
   - **Citizenship / clearance:** if `require_no_citizenship_requirement: true`, drop roles that require citizenship, a security clearance, or export-control "US person" status. Read the full posting; this is often near the end.

3. **Check for repeats.** Compare every remaining role against `registry.md`.
   - Same company and same job ID: already applied. Drop it and list it in one line under the table.
   - No ID on record but the same or a near-identical title: possible repeat. Keep it and mark it.

4. **Re-check.** Before showing anything, run every row through the step-2 filters once more and remove any that fail.

5. **Show one combined table**, ranked by fit to the user's target roles. Columns:
   - role, job ID, location
   - work mode (Onsite / Hybrid with days per week / Remote)
   - travel (% or "—")
   - sponsorship (the posting's own wording, quoted briefly, or "Not stated")
   - posted date, years required, fit notes, link
   - registry (New / Already applied / Possible repeat)

   Read the full posting for work mode, travel and sponsorship. If a posting only hints at a citizenship requirement, keep the role and add "citizenship unclear" in its fit notes.

   If nothing passes, say so in a few lines and stop. Don't tailor for a weak match unless the user asks.

6. Let the user confirm or trim the list.

## Step 2: Tailor one resume for the shortlist

- Start from `base-resume.md`. Use an attached resume instead only if the user attaches one in that chat.
- Make **one resume for the whole shortlist**. Split into separate resumes only when the roles need different stacks, or when one version can't reach the ATS target for all of them.
- Edits are **additive**: keep the base's structure, section order and format. Mirror the job descriptions' keywords only where they're genuinely true.
- Collect every job-description requirement with no confirmed match into **one** question list. Ask before writing.
- Follow the style rules in `profile.md`: bullet style, summary length, title wording, one page or not.

## Step 3: Quality gate

1. Estimate ATS match against each job description. Target: `ats_target` in `profile.md` (default 90). If one role drags the group down, suggest dropping that role rather than distorting the resume.
2. Proofread: typos, tense, and dates and numbers checked against the canonical facts.
3. Keep it to one page when the profile or the user asks, without losing ATS score.
4. Write cover letters (PDF) only when asked. Keep them short and specific to the team.
5. Save as a new file, `Company_Role(s)_Resume.pdf`. Never overwrite the base.
6. Give a short changelog: added, reworded, and flagged/skipped.

## Step 4: Referral

If the user has a contact at the company, draft a short blurb the contact can paste into email or chat to the hiring manager and recruiter. Keep it high-level, and include job IDs and links.

## Step 5: Log and finish

1. **Update `registry.md`:** add every role tailored this run under its company, as `Role [job ID] (date; referral or cold)`. Always record the job ID. Don't add roles the user dropped.
   - If you can edit the file directly, do it and say so.
   - If you can't (for example, in a chat app with attached files), end the run with the **complete updated registry** in one code block and tell the user to replace their `registry.md` with it. Otherwise the next run won't know about these roles.
2. Give a one-line tracker entry per role: `Company | Role | Job ID | Date | referral/cold | ATS ~NN`. If `tracker.md` exists, append it there.
3. **End with the apply links:** a numbered list, one per role, as `Role [job ID]: link`. Use the posting's own apply URL, and check that each link opens the right posting.
