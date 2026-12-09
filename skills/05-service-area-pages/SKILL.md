---
name: service-area-pages
description: Build a location / service-area page for each city and neighbourhood a local business serves — one real page per place, with local proof, not spun copies. Use when the user asks for a city page, location page, service-area page, or says "we want to rank in [city]" or "make a page for [city]".
---

# Service Area Pages

## When to use it

When a business serves more than one city and wants to rank in each
one. One page per city / service combination that matters — never 50
near-identical pages.

## Inputs needed

- Keywords from Skill 03 for that city + service
- Real local facts: neighbourhoods served, landmarks, drive time,
  real jobs / clients in that city (owner confirms), local photos
- The service description from the website — same service, local angle

## Exact steps

1. **Choose the pages.** Build only for cities actually served and
   with real demand. Start with 3–5: main city + 2–4 nearest cities.
   List the rest as "later" — do not build thin pages for every ZIP.
2. **One page structure (use for every city):**
   - Title: `Service in City, ST | Business Name`
     e.g. `Botox in Peoria, AZ | Arrowhead Medical & Wellness Center`
   - H1: `Service in City`
   - Intro (80–120 words): what the service is, who it is for in
     this city, how to book / call.
   - What is included / how it works (from the website, not invented)
   - Why customers in this city choose them (real proof only:
     reviews from that city, years serving it, local team)
   - Service areas nearby (neighbourhoods, with real names)
   - FAQ: 3–4 real questions (price only if the website lists it)
   - CTA: phone + address + booking link, NAP in footer
   - 1–2 real photos from / of work in that area
3. **Make each page different.** At least 40% unique text per city:
   different intro, different local proof, different FAQ. Never
   find-replace the city name on the same paragraph.
4. **Internal links.** Link the city page to the main service page
   and to the GBP / contact page. Link from the homepage's
   "Areas we serve" list.
5. **Technical check.** URL: `/service-city/` (e.g.
   `/botox-peoria-az/`). One H1, meta title ≤60 chars, meta
   description 120–155 chars, LocalBusiness schema (Skill 06).

## Output

- One Markdown draft per page: `work/<client>-<service>-<city>.md`
  with title, meta, H1, full body, FAQ and photo list
- A sitemap list of pages built vs. pages not to build (and why)

## Quality bar

- Every city named is really served; every claim is on the website
  or confirmed by the owner.
- No spun / duplicate pages, no fake addresses, no fake reviews
  from that city, no invented local landmarks.
- No price, time or result promise unless the website states it.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Pages not ranking after 4 weeks | Check: indexed? internal links? unique text? Do not build more pages — fix these first. |
| Google calls it doorway / thin content | Merge thin city pages into one strong service-area page with a city list. |
| Owner serves a city with no office there | Say "serving [city]" — never list a fake address in that city. |
