---
name: local-rank-tracking
description: Track local rankings on Google Maps and local search for a business — keywords, Maps position, review growth, calls and direction requests — and report what changed and what to do next. Use when the user asks to track rankings, check Maps position, or says "rank tracking", "are we ranking", "local rank report" or "monthly SEO report".
---

# Local Rank Tracking

## When to use it

Monthly, and 2–4 weeks after any big change (GBP fix, new city page,
new reviews). Rankings move slowly — weekly checks create noise.

## Inputs needed

- Top-10 keywords from Skill 03 (with the city for each)
- GBP insights access (owner shares a screenshot / export) or
  Search Console access — never ask for a password in chat
- Baseline: the first check is the baseline, dated. No baseline,
  no "we improved" claim.

## Exact steps

1. **Define the grid.** For each keyword, record: keyword | search
   location (city / ZIP) | device (mobile first) | date.
   Local rankings change by street — note the search location every time.
2. **Record, don't guess.** For each keyword, record on the same day:
   - Maps pack position (1–3, 4–10, not in pack) + which businesses
     are above
   - Organic position of the client's page (if in top 20)
   - Review count + average (client vs. top competitor)
   - GBP insights (if shared): searches, calls, direction requests,
     website clicks — use the owner's real numbers only
3. **Save the snapshot.** `work/<client>-rank-<YYYY-MM>.csv` +
   a 1-page summary: what went up, what went down, what stayed,
   and the likely cause (new reviews? new page? competitor change?
   "unknown" is a valid answer).
4. **Report honestly.** One page, plain language:
   - Top wins (with numbers + dates)
   - What dropped, and the next fix (link to the skill that fixes it)
   - What to do next month (max 3 actions)
   - No vanity metrics without context. A #1 rank with no calls
     is not a win — say so.
5. **Compare monthly, not daily.** Keep every monthly CSV. A trend
   over 3 months matters; one day's move does not.

## Output

- `work/<client>-rank-<YYYY-MM>.csv`
- `work/<client>-rank-<YYYY-MM>.md` — 1-page report

## Quality bar

- Every number has a date, keyword, location and source.
- No invented rankings, calls or traffic. If GBP insights are not
  shared, write "not available" — never fill it in.
- No ranking guarantee, no "page 1 in 30 days" promise.
- The report says what to do next, not just what happened.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Rank dropped suddenly | Check: GBP suspended? NAP changed? Competitor got many reviews? Google update? Report the cause, do not panic-edit. |
| Rank differs on two phones | Normal — location matters. Always record the search location. |
| No data in Search Console | The site may not be verified. Owner verifies it; tracking waits. |
