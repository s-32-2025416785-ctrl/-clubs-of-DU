# DU Club Recruitment

One place to see which University of Dhaka clubs are recruiting, when it closes, who can join and how they select. Built so students don't have to dig through Facebook pages every semester.

## How it works

- `index.html` is the whole site (no build step, no backend)
- `data.json` holds every club, one entry each
- Entries past their deadline hide automatically; "Show closed" brings them back
- If `opens` is a future date, the card shows how many days until recruitment opens and hides the Apply button
- "Send the details" opens a GitHub Issue so clubs and students can submit or correct entries

## Add a club

Add an entry to `data.json`:

```json
{
  "name": "Club name",
  "tagline": "One line on what the club does",
  "category": "Business",
  "opens": "2026-12-15",
  "deadline": "2027-01-10",
  "eligibility": "Who can join",
  "process": "Form, then interview",
  "fee": "Free",
  "form_link": "https://application-form",
  "facebook": "https://facebook.com/club-page",
  "last_verified": "2026-12-21"
}
```

Dates use `YYYY-MM-DD`. `opens`, `fee`, `form_link` and `facebook` are optional. Update `last_verified` whenever you re-check an entry.

## Publish on GitHub Pages

1. Create a repo and upload these three files
2. Settings > Pages > Deploy from a branch > `main` / root
3. In `index.html`, change `REPO` to `your-username/your-repo`

## Roadmap

- Phase 1: curated static list (this)
- Phase 2: clubs log in and post their own recruitment, with an approval queue and verified badge (Supabase)
