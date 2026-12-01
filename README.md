# Hunt: a Claude skill for company-by-company job searching

Type **`Hunt Stripe`** and Claude will:

1. Go to Stripe's careers site and pull its current software roles.
2. Filter them by your rules: location, recency, years required, level, citizenship or clearance requirements.
3. Skip roles you've already applied to, using your registry.
4. Show one shortlist table with work mode, travel and sponsorship wording, so you can rule roles out before any work is done.
5. Tailor **one honest resume** for the roles you pick, starting from your base resume and using only skills you've confirmed.
6. Estimate ATS fit, proofread, and save the resume as a new file.
7. Draft a referral blurb if you have a contact there.
8. Log the roles to your registry and end with direct apply links.

Built while running a real job search across 100+ companies, then generalized so anyone can use it.

## Why it's built this way

- **Honesty is enforced.** The skill puts on a resume only what's in your base resume or confirmed skills list. For anything else, it asks you. That protects you in interviews and background checks.
- **One resume per company, not per job.** Roles at one company usually overlap, so one well-targeted version covers them.
- **Filters are hard rules.** If a role doesn't fit, it doesn't appear. You don't wade through "maybe skip this" rows.
- **A registry prevents re-applying** to the same job ID across chats and weeks.

## Setup (about 30 minutes, once)

1. Copy `templates/` into a folder called `job-hunt/` and fill in:
   - `profile.md`: your canonical facts and search preferences
   - `base-resume.md`: your best general resume, as text
   - `skills-inventory.md`: what you've really done, and at which job
   - `registry.md`: roles you've already applied to (with job IDs if you have them)
   - `tracker.md`: optional
2. Install the skill:
   - **Claude Code:** copy `skills/hunt/` to `~/.claude/skills/hunt/` (or `.claude/skills/hunt/` inside your `job-hunt` project). Run Claude from the `job-hunt/` folder.
   - **Claude apps (claude.ai / desktop):** zip the `skills/hunt/` folder and upload it as a skill in Settings. Then keep your five files in a Project, or attach them to the chat. If you use Claude's memory, you can ask Claude to remember their contents instead.
3. Say `Hunt <Company>`.

For the careers-site step, Claude needs web access: web search plus a browser tool or web fetch.

## Options

```
Hunt Figma, ATS 95
Hunt Notion, posted Nov 20+
Hunt Stripe, one page
Hunt Datadog, referral
Hunt Airbnb, cover letters
```

## Tips from using it

- **Fix your base resume first.** Every tailored version inherits its strengths and its mistakes.
- **Assign every skill to a job** in `skills-inventory.md`. Unassigned skills mean a question on every run.
- **Record job IDs.** Title matching is a weak fallback.
- **Track outcomes.** Referrals usually convert far better than cold applications, and `tracker.md` shows you whether that's true for you.
- **ATS scores are estimates.** Don't trade honesty for a few points.

## Contributing

Issues and pull requests are welcome, especially:
- careers-site patterns for more applicant tracking systems
- non-US location rules
- better fit scoring

## License

MIT. See `LICENSE`.
