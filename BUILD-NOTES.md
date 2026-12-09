# SA Travel & Visa Consultancy — Build Notes

Built: 10 Dec 2026 (approved by user 00:39 PKT, Yugo-style)
Agency: SA Travel & Visa Consultancy — Muhammad Aftab Latif, Lahore, Pakistan
Domain: aftablatif.cv (registered 10 Dec 2026, ola.cv, free 1 year, expires 9 Dec 2027)

## What was built

Single-page static site (English only), mobile-first:
- `index.html` — header + nav, hero (5 service cards), how-your-trip-comes-together
  flow with photo, "shape the trip around you" choices, 4 services (Air Ticketing,
  Visit Visa, Umrah Packages, Study Visa), Umrah section with photo, "travel ready"
  band, visa steps, features row (3), FAQ (6), Contact, footer, floating WhatsApp button.
- `style.css`, `script.js` (mobile nav toggle, footer year), `images/` (5 free-licensed photos).
- Content rules kept: NO invented prices (all 4 services say "Contact on WhatsApp for price"),
  NO fake testimonials (section omitted), NO licence/DTS/SECP/registration claims,
  NO copied text, branding or images from yugo.pk — same TYPE of site only (section order
  and layout feel), every heading and paragraph written in our own words.
- WhatsApp: +92 321 4331638 (wa.me/923214331638), email aftabmunna0786@gmail.com.
- Photos (Wikimedia Commons, downloaded locally, credited in footer):
  makkah.jpg (Kaaba, CC BY-SA 3.0), madinah.jpg (Prophet's Mosque, CC BY 3.0),
  airplane.jpg (wing above clouds, CC BY-SA 4.0), visa.jpg (passport stamps, CC BY 2.0),
  study.jpg (Beyazit, Istanbul, public domain).
- Local checks passed: HTML parses clean, all local URLs returned HTTP 200,
  no copied yugo.pk sentences, no forbidden content found.

## Restyle — 10 Dec 2026 (~01:30 PKT)

User asked for the site to match yugo.pk ("same as yugo.pk"). Restyled to mirror
yugo.pk's homepage section order and visual feel as closely as legitimately possible:
- Hero now has 5 cards (Flights, Hotels, Visas, Umrah, Study) like yugo.pk's
  service row; headline and subtext rewritten in our own words.
- Added the "how your trip comes together" flow with a photo beside the 3 steps
  (mirrors yugo.pk's advisor-confirms block), plus a chip row
  (fares checked / hotel options / visa guidance / one advisor).
- Added "Shape the trip around you" (package length, stay, dates) and a
  "Travel ready, before you leave" band, matching yugo.pk's journey flow.
- Umrah section now carries the Madinah photo; visa steps and the 3-item
  features row follow yugo.pk's layout.
- IMPORTANT: the first build had copied several yugo.pk sentences almost
  word-for-word ("Choose every part of your journey", "Pick the flights, stay,
  visa help and experiences that belong in your trip", "Tourist visa assistance,
  step by step", etc.). ALL of those were rewritten in this restyle — no yugo.pk
  sentence remains on the site.

## Deploy

- Repo: https://github.com/AftabLatif/sa-travel-visa-consultancy (public, branch `main`)
- GitHub Pages: enabled, build status **built**, custom domain set to
  `aftablatif.cv` (CNAME file in repo). Pages URL: https://aftablatif.github.io/sa-travel-visa-consultancy/
- DNS at ola.cv points aftablatif.cv to GitHub Pages (4 A records + www CNAME),
  verified live 10 Dec 2026 ~01:21 PKT: http://aftablatif.cv/ returns HTTP 200
  with the site content. GitHub HTTPS certificate provisions automatically.

## Still pending (separate steps, NOT done here)

1. **Content the user still owes** — customer prices for the 4 services (site currently says
   "Contact on WhatsApp for price"), real testimonials when they exist, any real package
   photos he wants added.
2. **HTTPS certificate** — GitHub issues it automatically once DNS is live; re-check
   https://aftablatif.cv/ until it returns 200.

## Phase 2 — Service pages (SEO/AEO/GEO) — 10 Dec 2026 (~01:42 PKT)

User approved the SEO/AEO/GEO plan. Six new standalone service pages, each with
meta description, Open Graph tags, direct-answer FAQs (AEO/GEO style) and matching
FAQPage JSON-LD, WhatsApp CTA, and internal links to the homepage + other services:
- `air-ticketing.html` — domestic & international tickets, booking steps, fare-quote FAQs.
- `visit-visa-usa.html` — USA B1/B2 guidance, documents checklist, DS-160 + interview.
- `visit-visa-uk.html` — UK Standard Visitor visa, checklist, online application + biometrics.
- `visit-visa-schengen.html` — Schengen short-stay visa, main-destination rule, insurance.
- `umrah-packages.html` — 10/14/21-day packages, what's included, booking steps.
- `study-visa.html` — Europe & Turkey, admission first, documents checklist.
Homepage nav, hero cards, service cards ("Learn more" links) and footer now link to
the new pages. `sitemap.xml` lists the homepage + all 6 pages. `style.css` gained
`.page-hero`, `.check-list-light`, `.doc-list`, `.related-grid` styles.
Content rules kept: NO invented prices (all pages say "Contact on WhatsApp for price"),
NO fake testimonials, NO licence/DTS/SECP claims, NO visa-approval guarantees
(every visa page states the embassy decides and no one can guarantee approval),
NO copied text from yugo.pk or any other site.
