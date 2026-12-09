---
name: local-schema-markup
description: Add LocalBusiness / Service schema (JSON-LD) to a local business website so Google understands name, address, phone, hours, services, reviews and service area for Maps and rich results. Use when the user asks for schema, structured data, JSON-LD, or says "add schema", "rich results" or "local business markup".
---

# Local Schema Markup

## When to use it

After GBP (Skill 01) and NAP (Skill 04) are correct. Schema must match
the live GBP and website exactly — schema never fixes a wrong NAP,
it amplifies it.

## Inputs needed

- Correct NAP, hours, website, logo URL, social profiles
  (from `templates/business.json`)
- Business type: `MedicalBusiness` / `HealthAndBeautyBusiness`,
  `RoofingContractor`, `LandscapingBusiness`, `LocalBusiness`, etc.
- Services with website URLs, price range only if the website lists it
- Geo coordinates (from Google Maps, for the real address only)

## Exact steps

1. **Pick the type.** Use the most specific Schema.org type that fits:
   MedSpa → `HealthAndBeautyBusiness` (+ `MedicalBusiness` if
   primary care is offered); Roofing → `RoofingContractor`;
   Landscaping → `LandscapingBusiness`. Never use a type for a
   service not offered.
2. **Build one JSON-LD block for the homepage.** Include only verified
   fields: `@type`, `name`, `image`, `url`, `telephone`, `priceRange`
   (only if real), `address` (PostalAddress), `geo`, `openingHours`,
   `sameAs` (real social / directory URLs only), `areaServed`
   (real cities), `hasOfferCatalog` / `makesOffer` for services
   with real website URLs.
3. **Service pages:** add a smaller `Service` block with `provider`,
   `areaServed` and `url` — pointing at that service page.
4. **Reviews:** `aggregateRating` ONLY if the rating is shown on the
   page itself and comes from a real source. Never invent a rating,
   never copy Google's rating into schema unless the page displays it.
5. **Validate.** Test in Google's Rich Results Test and Schema
   Validator. Fix every error; warnings for optional fields are OK
   to leave. Save the validated JSON in
   `work/<client>-schema.json`.
6. **Hand over install instructions.** Tell the owner / developer
   exactly where to paste it (homepage `<head>`, service pages).
   Do not claim you installed it on their website unless you did.

## Example (shortened — fill every field from business.json)

```json
{
  "@context": "https://schema.org",
  "@type": "HealthAndBeautyBusiness",
  "name": "Arrowhead Medical & Wellness Center",
  "image": "https://www.arrowheadmedwc.com/logo.png",
  "url": "https://www.arrowheadmedwc.com/",
  "telephone": "+1-602-694-5603",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "16155 N 83rd Ave, Suite 207",
    "addressLocality": "Peoria",
    "addressRegion": "AZ",
    "postalCode": "85382",
    "addressCountry": "US"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": 33.65, "longitude": -112.24 },
  "openingHours": "Mo-Fr 09:00-20:00",
  "areaServed": ["Peoria", "Glendale", "Surprise", "Sun City"]
}
```

Note: check latitude / longitude on Google Maps for the real address
before delivering — the numbers above are a placeholder format, not
a verified coordinate.

## Quality bar

- JSON is valid, tested, and matches GBP + website exactly.
- No invented rating, price, hours, service or coordinate.
- No `sameAs` link the business does not own.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Rich Results Test error | Fix the field it names. Do not delete the whole block. |
| No rich result appears | Normal — schema is eligibility, not a guarantee. Wait 2–4 weeks, re-test. |
| Rating disappears from search | The page does not show that rating. Remove `aggregateRating` from schema. |
