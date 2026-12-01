# Aviteus Business Solutions website: Lovable build brief

You are rebuilding a finished, approved website in Lovable. The files in this package are the **source of truth** (the built site is in the `site/` folder): the built HTML of every page, the full stylesheet, the scripts, fonts, images and SEO files. Your job is to reproduce them faithfully as a Lovable app. **Do not redesign, rewrite or "improve" anything unless this brief says so.**

Business: Aviteus Business Solutions Ltd, UK accountants for owner-managed businesses. Company no. 16694378. Domain: https://www.aviteusbusiness.co.uk

## 1. Non-negotiables

1. **Copy is final, word for word.** Copy every heading, paragraph, list item, FAQ, button label, table and footnote exactly as it is in the HTML. UK English. Never add em dashes. Never add marketing words, testimonials, stats, awards or stock photos.
2. **Design is final.** Import `site.css` unchanged as the global stylesheet and keep every class name from the HTML (`av-btn`, `section`, `wrap`, `rows`, `ticks`, `faq-list`, `lf-*`, `wa-*`, `book-*` and so on). Do not restyle these pages with shadcn or Tailwind defaults. The colours and the logo must not change.
3. **SEO must survive the move.** Every route must return its full content in the **initial server HTML** (server-side rendering or prerendering), not only after JavaScript runs. Per route, keep exactly: `<title>`, meta description, meta robots, canonical, Open Graph and Twitter tags, `<html lang="en-GB">`, one H1, and the JSON-LD `<script type="application/ld+json">` block (copy it verbatim from each page's `<head>`).
4. **Privacy (UK PECR).** Nothing from Google Tag Manager, Google Analytics or any third party loads before the visitor clicks "Accept" on the cookie banner. Reject must be as easy as accept. Google Calendar loads only after a click.
5. **No placeholders on the public site.** Blocks that depend on missing data stay hidden (see section 6).

## 2. Routes (clean URLs, no trailing slash)

| Route | Source file |
|---|---|
| `/` | `site/index.html` |
| `/services` | `site/services.html` |
| `/services/bookkeeping` | `site/services/bookkeeping.html` |
| `/services/payroll` | `site/services/payroll.html` |
| `/services/vat-tax` | `site/services/vat-tax.html` |
| `/services/self-assessment` | `site/services/self-assessment.html` |
| `/services/business-advisory` | `site/services/business-advisory.html` |
| `/services/virtual-cfo` | `site/services/virtual-cfo.html` |
| `/services/company-formation` | `site/services/company-formation.html` |
| `/services/accounting-software` | `site/services/accounting-software.html` |
| `/about-us` | `site/about-us.html` |
| `/contact` | `site/contact.html` |
| `/deadline-finder` | `site/deadline-finder.html` |
| `/tools` | `site/tools.html` |
| `/tools/vat-threshold-checker` | `site/tools/vat-threshold-checker.html` |
| `/tools/switching-checklist` | `site/tools/switching-checklist.html` |
| `/blog` | `site/blog.html` |
| `/blog/<slug>` (7 posts) | `site/blog/<slug>.html` |
| `/privacy-policy` | `site/privacy-policy.html` |
| `/cookies` | `site/cookies.html` |
| `/terms-and-conditions` | `site/terms-and-conditions.html` |
| any unknown URL | `404.html`, with a real **404 status** |

Blog slugs: `making-tax-digital-income-tax`, `how-to-change-accountant-uk`, `limited-company-deadlines-uk`, `bookkeeping-vs-management-accounts`, `small-business-payroll-checklist`, `vat-returns-making-tax-digital`, `catch-up-bookkeeping`.

**301 redirects:** `/contactus`, `/contactus/`, `/contactus.html` to `/contact`. `/index.html` to `/`. `/industries` and `/industries/` to `/services#who-we-help`. Trailing slash to no trailing slash.

**Static files at the site root, served as-is:** `robots.txt`, `sitemap.xml`, `llms.txt`, `favicon.ico`, `apple-touch-icon.png`, and the IndexNow key file `21a3960ab9ad3caaa942fd01b0b59ea5.txt` whose only content is `21a3960ab9ad3caaa942fd01b0b59ea5`.

**Assets:** keep the paths in `site/assets/` exactly (`/assets/site.css`, `/assets/img/...`, `/assets/fonts/...`), because the CSS and HTML reference them. Fonts are self-hosted and preloaded; do not swap them for Google Fonts.

**Response headers:** `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`, `X-Frame-Options: DENY`, HSTS. Long cache on `/assets/*`, immutable on fonts.

## 3. Shared layout (identical on every page)

Take these from `site/index.html` and reuse everywhere:
- Skip link, header with logo, the **Services mega panel** (4 groups, 8 services, "Who we help" strip, Free tools strip, "All services" link and CTA), Free tools, About us, Blog, phone, "Book a review" button, and the phone menu.
- Footer, with "Cookie settings" link.
- Cookie banner (`#cookie`).
- Sticky phone bar (`#sticky-bar`), shown on phones only.
- WhatsApp widget (`#wa-widget`): bottom right, 4 topic links, hidden until the cookie choice is made.

## 4. Behaviour (port the scripts in `site/assets/` exactly)

Port each script's behaviour 1:1. Loading them as plain scripts is acceptable if that is safer than rewriting.
- **`site.js`**: consent mode (defaults denied, GTM only after Accept, GTM id empty for now), event tracking to `dataLayer` with no personal data, services mega panel (click toggles; hover on desktop; Escape, outside click and focus-out close it), phone menu, sticky bar rules, "Book a review" scrolls to the lead form when the page has one, Google Calendar booking (section 7), WhatsApp widget rules (hidden until the cookie choice, fades while the lead form is on screen, one greeting after 20 seconds per visit, Escape closes).
- **`leadform.js`**: the 5-step lead form. Per-step validation, error summary, phone required when the reply method is phone or WhatsApp, a hidden lead score and tier (hot 11+, warm 7 to 10, nurture under 7), attribution fields, honeypot, and success, rate-limit and failure states. It posts JSON to `POST /api/enquiries`.
- **`finder.js`**: the UK deadline finder, including calendar (.ics) export.
- **`tools.js`**: the VAT registration checker (threshold from settings) and the switching checklist (saved in localStorage key `av_switch_v1`).

## 5. Lead form backend (stage 2, not now)

Do **not** build a backend in this first pass. Keep `POST /api/enquiries` as the target. Until it exists, the form must show its honest failure state ("We could not send your enquiry just now") with WhatsApp and booking fallbacks. It must never pretend a lead was sent.

Contract for later: 201 `{"reference":"AV-0042"}` shows the thank-you state. 422 `{"errors":{"field":"message"}}` shows field errors. 429 shows "Please wait a minute". Any other status shows the failure state. The backend must re-score the lead on the server, reject `elapsed_ms` under 3000 and a filled honeypot, and store the attribution fields.

## 6. Settings file (data-driven, hidden until filled)

Create one settings module from `data.json` in this package (for example `src/content/site-data.ts`). The built HTML already reflects the current values. Keep the same rules so the owner can switch things on later by editing one file:
- `team`: empty, so the team cards stay hidden.
- `founder.photo`: null, so initials are shown.
- `booking.google_calendar_url`: null, so the booking section stays hidden on the public site.
- `approved_posts`: empty, so **every blog post and the blog index stay `noindex, follow` with their draft note, and stay out of `sitemap.xml`**. A slug added here becomes indexable.
- `vat_threshold`: 90000 (used by the VAT checker).
- `aml_supervisor`, `pi_insurer`, `linkedin_company_url`, `management_pack_day`, `payroll_cutoff_day`, `where_work_is_done`: null, so their blocks stay hidden.
- `content_updated`: the date for `dateModified` and sitemap `lastmod`. Do not use the build date.

## 7. Google Calendar booking (contact page)

The contact page has a "Pick a time that suits you" section (`#book`) and a "Pick a time now" line. Both stay hidden until `booking.google_calendar_url` is set. When it is set: the body carries `data-booking`, the Google appointment schedule loads in an iframe (`?gv=true`) **only after** the visitor clicks "Show available times", and the lead form's success and failure states show a booking button. Google adds a Google Meet link to every booking.

## 8. Acceptance checks (please run them and report back)

- Every route in section 2 renders. Its title, description, canonical, H1 and JSON-LD match the source file exactly.
- Viewing the page source (without JavaScript) shows the full page content.
- No horizontal scroll at 390 px wide. The services mega panel works on desktop. The phone menu works on mobile.
- Nothing from Google loads before Accept. The WhatsApp widget is hidden until the cookie choice is made.
- The lead form moves through all 5 steps and shows the failure state on submit (no backend yet).
- The deadline finder, VAT checker and switching checklist work.
- Unknown URLs return a 404 status. The redirects in section 2 return 301.
- Blog posts are `noindex` and are not in `sitemap.xml`.
