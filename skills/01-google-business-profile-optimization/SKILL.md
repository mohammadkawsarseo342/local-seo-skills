---
name: google-business-profile-optimization
description: Optimize a Google Business Profile (GBP) for a local business — name, categories, hours, services, photos, posts, Q&A and attributes — so it shows up better in Google Maps and local search. Use when the user asks to optimize, fix, audit or set up a GBP, or says "Google Business Profile", "GBP", "Google Maps ranking" or "local listing".
---

# Google Business Profile Optimization

## When to use it

When a local business wants more calls, direction requests and bookings
from Google Maps / local search. Run this before any other Local SEO
skill — a wrong name, category or phone here breaks Citations (Skill 04)
and Rank Tracking (Skill 10).

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need, verified
from the client or their website — never invented:

- Exact legal / trading name as on signage and website
- Full street address, city, state, ZIP (or service-area only, if no storefront)
- Phone, website URL, hours (including holidays)
- Primary + up to 9 secondary categories
- Services list with short descriptions
- Service areas (cities / ZIPs actually served)
- Real photos: exterior, interior, team, work — no stock, no AI faces

If any of these are missing, ask once, list what is missing, and stop.
Do not fill gaps with guesses.

## Exact steps

1. **Audit first.** Open the live GBP and the website side by side.
   Record: name, categories, hours, phone, website, description,
   photo count / age, review count / average, last post date, Q&A.
   Save as `work/<client>-gbp-audit.md`.
2. **Fix NAP first.** Name, address and phone must match the website
   footer and `business.json` character-for-character. Fix the website
   first if they disagree — GBP follows the website.
3. **Categories.** Primary category = the one service that earns the
   most revenue (e.g. `Medical Spa`, `Roofing Contractor`,
   `Landscaper`). Add secondary categories only for services really
   offered. Never add a category to rank for a service not offered.
4. **Description (750 chars max).** First sentence: what + where.
   Example: "Arrowhead Medical & Wellness Center is a MedSpa in
   Peoria, AZ offering Botox, fillers, facials and IV therapy."
   No keyword stuffing, no fake claims, no prices unless the client
   confirms them.
5. **Services.** Add every service from the website, with the website's
   own wording. Add a price only if the website lists it.
6. **Photos.** Upload in this order: logo, cover, exterior, interior,
   team at work, real results / finished work. Rename files before
   upload: `business-city-service-01.jpg`. Minimum 10 photos, newest
   first. Never upload another business's photos.
7. **Posts.** Draft 1 post per week from real news: offer, event,
   new service, seasonal tip. 100–300 words, one real photo, one CTA
   (Call / Book / Learn more). No expired offers.
8. **Q&A.** Add 3–5 real questions customers actually ask, with short
   factual answers. Answer real customer questions within 24 hours.
9. **Attributes & hours.** Set wheelchair access, parking, languages,
   appointment / walk-in, women-owned etc. only if true. Set holiday
   hours before every holiday.
10. **Hand over a checklist.** List what changed, what is still pending
    (e.g. owner verification, photo approval), and what the owner must
    do in GBP themselves — verification and owner actions are never
    done by the agent without the owner's login.

## Output

- `work/<client>-gbp-audit.md` — before / after table
- `work/<client>-gbp-posts.md` — 4 ready-to-publish posts
- A short list of changes made vs. changes the owner must make

## Quality bar

- NAP identical on GBP, website and `business.json`.
- Primary category matches the main revenue service.
- No invented service, price, hour or photo.
- Every post has a real photo and a working link / phone.
- No keyword-stuffed business name (never add city / keywords to
  the name unless that is the real legal name — Google suspends this).

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Profile suspended / "not verified" | Stop. Tell the owner to verify in GBP. Do not create a duplicate profile. |
| Duplicate listing exists | Report both URLs. Only the owner can request a merge / removal. |
| Hours / phone keep reverting | The website or another directory disagrees. Fix the source first, then GBP. |
| No ranking change in 1 week | Normal. GBP changes take 2–4 weeks. Track with Skill 10, do not keep editing daily. |
