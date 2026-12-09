# SA Travel & Visa Consultancy — Build Notes

Built: 10 Dec 2026 (approved by user 00:39 PKT, Yugo-style)
Agency: SA Travel & Visa Consultancy — Muhammad Aftab Latif, Lahore, Pakistan
Domain: aftablatif.cv (registered 10 Dec 2026, ola.cv, free 1 year, expires 9 Dec 2027)

## What was built

Single-page static site (English only), mobile-first, in `~/workspace/sa-travel-visa-consultancy/`:
- `index.html` — header + nav, hero ("Choose every part of your journey"), How it works (3 steps),
  4 services (Air Ticketing, Visit Visa, Umrah Packages, Study Visa), Umrah section, visa steps,
  Why us, FAQ (6), Contact, footer, floating WhatsApp button.
- `style.css`, `script.js` (mobile nav toggle, footer year), `images/` (5 free-licensed photos).
- Content rules kept: NO invented prices (all 4 services say "Contact on WhatsApp for price"),
  NO fake testimonials (section omitted), NO licence/DTS/SECP/registration claims,
  NO copied text/branding/images from yugo.pk (same TYPE of site only, own wording).
- WhatsApp: +92 321 4331638 (wa.me/923214331638), email aftabmunna0786@gmail.com.
- Photos (Wikimedia Commons, CC BY / CC BY-SA, downloaded locally, credited in footer):
  makkah.jpg (Kaaba), madinah.jpg (Prophet's Mosque), airplane.jpg (wing),
  visa.jpg (visa stamp), study.jpg (Istanbul University campus).
- Local checks passed: HTML parses clean, all 7 local URLs returned HTTP 200,
  no forbidden content found.

## Deploy

- Repo: https://github.com/AftabLatif/sa-travel-visa-consultancy (public, branch `main`)
- GitHub Pages: enabled, build status **built** (commit b62fb43), custom domain set to
  `aftablatif.cv` (CNAME file in repo). Pages URL: https://aftablatif.github.io/sa-travel-visa-consultancy/
- Verification: the github.io URL returns **HTTP 301 redirecting to http://aftablatif.cv/** —
  this is GitHub's normal behaviour once a custom domain is set. It does NOT return 200
  directly, because the custom domain is configured.
- Direct content check was not possible from the VM: aftablatif.cv has no DNS records yet
  (ola.cv nameservers still default), so the redirect target does not resolve. The Pages
  build itself reports "built" with no error, and all files are present in the repo.

## Still pending (separate steps, NOT done here)

1. **DNS at ola.cv** — point aftablatif.cv to GitHub Pages (A records 185.199.108.153,
   185.199.109.153, 185.199.110.153, 185.199.111.153, or CNAME to
   aftablatif.github.io). Do this in the ola.cv dashboard.
2. **Live verification** — after DNS propagates, open https://aftablatif.cv and confirm
   the site loads over HTTPS (GitHub issues the certificate automatically once DNS is live).
3. **Content the user still owes** — customer prices for the 4 services (site currently says
   "Contact on WhatsApp for price"), real testimonials when they exist, any real package
   photos he wants added.
