---
name: local-link-building
description: Find real local backlink opportunities for a local business — chamber, community, news, suppliers, partners, sponsorships and local directories — and draft outreach the owner can send. Use when the user asks for backlinks, local links, or says "link building", "get more links" or "local SEO links".
---

# Local Link Building

## When to use it

After GBP, NAP and service pages are correct (Skills 01, 04, 05).
Links help a solid site rank — they do not fix a broken listing.

## Inputs needed

- Business name, city, website, services
- Real relationships: chamber member? supplier? sponsor? partner?
  charity? local event? (owner confirms — never invent one)
- Competitor link sources from Skill 07 (public ones only)

## Exact steps

1. **List real opportunities first (no buying links):**
   - Chamber of Commerce, business associations, BBB
   - City / county business directories, local news / blogs
   - Suppliers / brands the business really uses (e.g. product
     manufacturer, distributor) — "where to buy / find a provider"
   - Partners: complementary local businesses (e.g. MedSpa +
     salon, roofer + realtor, landscaper + nursery)
   - Community: sponsorships, school / sports team, charity event,
     local event page — only if the business really sponsored it
   - Unlinked mentions: search `"Business Name" -site:website.com`
     and ask those sites to link the name.
2. **Score each one:** relevance (local + industry) / effort /
   likelihood. Pick the top 10. Ignore any site that sells links,
   is a link farm, or is unrelated to the city / industry.
3. **Draft outreach — one short email per site, plain text:**
   - Who you are, one sentence on the business + city
   - Why a link helps their readers (real page to link to)
   - Exact URL + anchor text (business name, or service + city)
   - No payment offer, no reciprocal-link promise, no pressure
4. **Hand over, do not send.** The owner sends from their own email
   unless they explicitly ask you to send it. Track replies in
   `work/<client>-links.csv`: site | contact | date sent | reply | link live?

## Output

- `work/<client>-links.csv` — top-10 opportunities with URLs
- `work/<client>-link-outreach.md` — 3 ready outreach drafts
  (chamber, supplier, partner) the owner can personalise

## Quality bar

- Every target is a real local / industry site, with a real reason
  to link. No paid links, no link farms, no PBNs, no fake directory.
- Anchor text is the business name or a real service — never
  keyword-stuffed money anchors repeated everywhere.
- No outreach is sent without the owner's approval.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| No reply in 2 weeks | One polite follow-up, then move on. Do not spam. |
| Site asks for payment for a link | Decline and remove it from the list. Paid links risk a penalty. |
| Link is nofollow | Still useful for local trust / traffic. Record it, do not chase only dofollow. |
