# Hunt: an AI skill for company-by-company job searching

Type **`Hunt Stripe`** in your AI assistant and it will:

1. Go to Stripe's careers site and pull its current software roles.
2. Filter them by your rules: location, recency, years required, level, citizenship or clearance requirements.
3. Skip roles you've already applied to, using your registry.
4. Show one shortlist table with work mode, travel and sponsorship wording, so you can rule roles out before any work is done.
5. Tailor **one honest resume** for the roles you pick, starting from your base resume and using only skills you've confirmed.
6. Estimate ATS fit, proofread, and save the resume as a new file.
7. Draft a referral blurb if you have a contact there.
8. Log the roles to your registry and end with direct apply links.

Built while running a real job search across 100+ companies, then generalized so anyone can use it with **any AI tool**.

## Why it's built this way

- **Honesty is enforced.** Hunt puts on a resume only what's in your base resume or confirmed skills list. For anything else, it asks you. That protects you in interviews and background checks.
- **One resume per company, not per job.** Roles at one company usually overlap, so one well-targeted version covers them.
- **Filters are hard rules.** If a role doesn't fit, it doesn't appear. You don't wade through "maybe skip this" rows.
- **A registry prevents re-applying** to the same job ID across chats and weeks.

## What you need

- An AI assistant that can **browse the web** (to read careers pages) and **read files you give it**
- About 30 minutes, once, to fill in your four files

## Setup

**1. Download this repo.** Click **Code → Download ZIP** on GitHub and unzip it, or run:

```
git clone https://github.com/meghana-v-adlapally/hunt-job-search-skill.git
```

**2. Fill in your files.** Copy the `templates/` folder, rename the copy `job-hunt/`, and fill in:

- `profile.md`: your canonical facts and search preferences
- `base-resume.md`: your best general resume, as text
- `skills-inventory.md`: what you've really done, and at which job
- `registry.md`: roles you've already applied to (with job IDs if you have them)
- `tracker.md`: optional

**3. Connect Hunt to your AI.** Pick the option that matches your tool.

**Option A: AI tools that support skill folders** (the open Agent Skills format, used by many coding agents and AI apps)

- Copy the `skills/hunt/` folder into your tool's skills folder. Each tool names this folder differently, so check its docs for "skills".
- Open the tool in the folder that contains `job-hunt/`.
- These tools can usually update `registry.md` for you after every run.

**Option B: any AI chat app**

- Open `skills/hunt/SKILL.md` and paste its contents into your app's custom instructions, project instructions, or custom assistant setup.
- Attach your four `job-hunt/` files to the chat or project.
- At the end of each run, Hunt prints your updated registry. Replace your `registry.md` with it and re-attach it next time.

**4. Run it.** Type `Hunt <Company>`, for example `Hunt Stripe`.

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
- setup notes for specific AI tools
- careers-site patterns for more applicant tracking systems
- non-US location rules
- better fit scoring

## License

MIT. See `LICENSE`.
