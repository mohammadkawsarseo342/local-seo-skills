---
name: citations-nap-cleanup
description: Find and fix Name, Address, Phone (NAP) inconsistencies for a local business across directories — Google, Yelp, Bing, Apple Maps, Facebook, Yellow Pages and industry directories. Use when the user asks to fix listings, clean up citations, or says "NAP", "citations", "business listed wrong" or "address is wrong on Google".
---

# Citations & NAP Cleanup

## When to use it

When the business moved, changed phone / name, has duplicate listings,
or GBP (Skill 01) keeps reverting. Inconsistent NAP confuses Google
and customers — fix the source, then the copies.

## Inputs needed

- The ONE correct NAP from `templates/business.json` + website footer
  (exact spelling, suite number, ZIP, phone format)
- List of directories the business is already on, if the owner knows
- Any old address / phone / name that must be replaced

## Exact steps

1. **Freeze the correct NAP.** Write it once, exactly:
   `Name | Street, Suite | City, ST ZIP | (xxx) xxx-xxxx | website`
   Every listing must match this, character-for-character. Decide the
   phone format once and use it everywhere.
2. **Search.** Search Google for: `"Business Name" + city`,
   `"Business Name" + old phone`, `"Business Name" + old address`.
   Record every directory found in `work/<client>-citations.csv`:
   directory | URL | NAP shown | status (correct / wrong / duplicate / closed)
3. **Prioritise.** Fix in this order:
   1. Google Business Profile, Apple Maps, Bing Places
   2. Facebook, Yelp, Yellow Pages, BBB
   3. Industry directories (e.g. RealSelf / Healthgrades for MedSpa,
      HomeAdvisor / Angi for roofing, Houzz for landscaping)
   4. Data aggregators (Neustar / Localeze, Foursquare, Data Axle)
4. **Fix, don't create duplicates.** Claim the existing listing and
   edit it. Create a new listing only if none exists. Never create a
   second listing for the same location to "rank twice".
5. **Close the old ones.** Old address / closed location: mark closed
   or remove, do not leave it live with the old phone.
6. **Report.** Deliver the CSV + a short list: fixed (with URL),
   pending owner action (needs login / verification), cannot fix
   (needs owner to claim). Re-check in 2 weeks — aggregators are slow.

## Output

- `work/<client>-citations.csv` — full audit
- `work/<client>-citations-fixed.md` — what changed, what is pending

## Quality bar

- One NAP everywhere. No variations in suite, abbreviation or phone.
- No duplicate listings created.
- No listing for a city / address the business does not serve.
- Every change is traceable to a URL in the CSV.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Directory won't let you edit | It needs claiming. Give the owner the claim link, do not use a fake account. |
| Wrong NAP keeps coming back | An aggregator is feeding it. Fix the aggregator first, then the directory. |
| Two listings, same address | Report both. Only the owner / Google support can merge them. |
