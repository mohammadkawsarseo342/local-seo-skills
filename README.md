# 10 Claude Skills for Local SEO

Build once. Use on every client.

Save a skill once. Use it again for every local business — MedSpa,
roofing, landscaping, or any local service business.

This repo is the 10 skills from the Facebook post
"10 Claude Skills Every Local SEO Professional Should Know".

## The 10 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `google-business-profile-optimization` | Optimizes business info, categories, photos to boost local discovery |
| 2 | `local-review-replies` | Writes friendly, on-brand replies to customer reviews to build trust |
| 3 | `local-keyword-research` | Finds 'near me' and geo keywords customers search for locally |
| 4 | `citations-nap-cleanup` | Fixes name, address, phone consistency across directories |
| 5 | `service-area-pages` | Builds location pages for each neighbourhood and city you serve |
| 6 | `local-schema-markup` | Adds LocalBusiness schema for map and search rich results |
| 7 | `nearby-competitor-analysis` | Analyzes local competitors and identifies ranking opportunities |
| 8 | `local-link-building` | Finds local backlinks from community, chamber, and news sites |
| 9 | `review-generation-campaigns` | Creates review invites to get more 5-star reviews from customers |
| 10 | `local-rank-tracking` | Tracks your rankings on Google Maps and local search results |

## How to use

### 1. Copy the business info template

For each client, copy `templates/business.json` to
`work/<client>-business.json` and fill it in from the client's
website — name, address, phone, hours, services, cities served.
Never invent these. Every skill reads that file first.

### 2. Install the skills

**Claude Code / Muse:**
```bash
cp -r skills/* ~/.claude/skills/
# or, for this project only:
cp -r skills/* .claude/skills/
```

**Muse (custom skills):**
Copy a skill folder into your custom-skills folder and use it
the same way as any other skill.

### 3. Use them in order for a new client

1. Keywords (03) — what should we rank for?
2. GBP Optimization (01) — fix the listing first
3. Citations & NAP (04) — make NAP consistent everywhere
4. Service Area Pages (05) + Schema (06) — build the pages
5. Competitor Analysis (07) — find the gaps
6. Review Replies (02) + Review Generation (09) — build trust
7. Local Link Building (08) — earn local links
8. Rank Tracking (10) — measure monthly, not daily

## Rules every skill follows

- **Real data only.** No invented prices, hours, reviews, rankings,
  search volume or coordinates. If it is not verified, it says
  "not checked" / "not available".
- **No fake reviews.** Never write fake reviews, never pay for
  reviews, never ask only happy customers (review gating).
- **No paid links, no link farms.** Only real local links.
- **No ranking promises.** Schema and links are eligibility, not a
  guarantee. Track monthly and report honestly.
- **Owner actions stay with the owner.** Verification, claiming a
  listing, reporting a review, and sending outreach are the owner's
  job unless they explicitly ask otherwise. Never ask for a password
  in chat.

## Repo layout

```text
local-seo-skills/
  README.md
  LICENSE
  templates/business.json   Fill in once per client
  skills/
    01-google-business-profile-optimization/SKILL.md
    02-local-review-replies/SKILL.md
    03-local-keyword-research/SKILL.md
    04-citations-nap-cleanup/SKILL.md
    05-service-area-pages/SKILL.md
    06-local-schema-markup/SKILL.md
    07-nearby-competitor-analysis/SKILL.md
    08-local-link-building/SKILL.md
    09-review-generation-campaigns/SKILL.md
    10-local-rank-tracking/SKILL.md
```

## Licence

MIT — see `LICENSE`. Use it for your clients, share it, improve it.
