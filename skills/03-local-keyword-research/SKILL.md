---
name: local-keyword-research
description: Find local keywords customers actually search for — "near me", geo-modified and service + city terms — and map each one to a page that should rank for it. Use when the user asks for local keywords, SEO keywords for a city/service, or says "keyword research", "near me keywords" or "what should we rank for".
---

# Local Keyword Research

## When to use it

Before writing a Service Area Page (Skill 05), fixing a GBP (Skill 01),
or planning content. Keywords decide what pages to build — never build
a page first and find keywords later.

## Inputs needed

- Business type, services (from website / `business.json`)
- City + nearby cities / neighbourhoods actually served
- Website URL (to see which pages already exist)

## Exact steps

1. **Seed list.** For each service, write 3 forms:
   - Service only: `botox`, `roof repair`, `landscaping`
   - Service + city: `botox peoria az`, `roof repair kingman`
   - Service + "near me": `medspa near me`, `roofer near me`
   - Problem form: `forehead lines treatment`, `leaking roof repair`,
     `backyard landscaping ideas`
2. **Expand from real sources, in this order:**
   - Google Autocomplete / People Also Ask for the seed terms
   - Google Business Profile search terms (if the owner shares them)
   - Competitor pages (Skill 07) — what terms their titles use
   - Free tools if available: Google Keyword Planner, Search Console
   Do not invent search volume. If no tool is connected, label volume
   as "not checked" — never make up numbers.
3. **Classify every keyword:**
   - Intent: transactional (book / price / near me), informational
     (how / what / cost), navigational (brand name)
   - Difficulty: easy (long-tail + city), medium (service + city),
     hard (service + big city, no modifier)
   - Page: GBP, homepage, service page, service-area page, blog
4. **Map, don't list.** Produce a table: keyword | intent | page
   that should rank | current rank (if known) | priority.
   One keyword = one primary page. Never target the same keyword
   on two pages.
5. **Pick the first 10.** 5 quick wins (long-tail + city, low
   competition) + 5 core terms (service + main city). Those 10 go
   into Skills 01 and 05 first.

## Output

- `work/<client>-keywords.md` — seed list, classified table,
  top-10 priority list, and keywords explicitly NOT to target
  (services not offered, cities not served, misleading terms)

## Quality bar

- Every keyword has a real service and a real city the business serves.
- No keyword for a service the business does not offer.
- No invented search volume, CPC or ranking position.
- No keyword stuffing: one primary keyword per page, used naturally
  in title, H1 and first paragraph only.

## Examples — Arrowhead, Peoria AZ

| Keyword | Intent | Page |
| --- | --- | --- |
| medspa peoria az | transactional | Homepage / GBP |
| botox peoria az | transactional | Botox service page |
| lip filler peoria az | transactional | Fillers service page |
| facial near me | transactional | Facials service page |
| how long does botox last | informational | Blog |
| iv therapy peoria | transactional | IV therapy page |
