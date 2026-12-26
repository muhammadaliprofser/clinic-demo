# CityCare Clinic — Demo Website (A1 Redesign, 2026-12-26)

> **Note:** This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.

The previous design was rejected ("it should look like a real website") — this new design looks like a genuine premium clinic website: a layered 3D hero with a large real doctor photo, floating glass cards, and photo cards throughout. **It has not been published** — this is a local folder update only; the live base remains https://muhammadaliprofser.github.io/clinic-demo/

**Language:** All copy on the website is in professional English (converted 2026-12-26) — headings, buttons, form labels, placeholders, meta/OG text, alt text, aria labels, the prefilled WhatsApp message, JS messages/toasts, empty states and validation errors. The "Demo website — sample content" label is shown in English.

**Layout fixes (2026-12-26):** Hero overflow fixed — the hero grid (and nav/footer grids) previously had their horizontal container padding overridden to 0, so text sat flush against the left edge and the photo arch/glass cards were clipped at the right edge below the 1220px container width. Horizontal padding is now restored, glass cards and the decorative ring sit inside the container, grid children can shrink (`min-width: 0`), and `overflow-x: clip` is set on `html`/`body`, so nothing is clipped and there is no horizontal scrolling at mobile, tablet or laptop widths. The cookie consent banner is now compact in the bottom-left corner (max 340px wide, 320px on small screens, raised above the mobile call bar) so it never covers the hero call-to-action buttons. The 404 page is fully in English ("This Page Could Not Be Found").

## Ideas taken from the skill packs (no repo code copied or run — techniques only, original code)
- **MengTo 3D Web Skills** (`animation-on-scroll`, `beautiful-shadows`, `refract-liquid-glass`): IntersectionObserver scroll-reveal (once, with threshold), layered soft shadows for elevation, glass panels (backdrop blur + rim border) on the hero floating cards.
- **Agami Design Skills** (`agami-ui`, `agami-motion`, `agami-3d`): one hero moment, real text in HTML, design tokens (`:root` variables), every state handled, parallax/tilt disabled under `prefers-reduced-motion`, honest sample content, phone-first layout.
- **Oil UI / oil-motion-effect**: native CSS motion, a custom `cubic-bezier(.22,1,.36,1)` ease, only transform/opacity animated, press feedback (3D buttons depress), reveals pre-hidden so there is no flash-replay.
- **UI/UX Pro Max** (design-system search: medical clinic): healthcare green palette, Figtree typography (medical/clean/trustworthy), hero + testimonials + CTA pattern, WCAG contrast, 44px+ touch targets, SVG icons (no emoji icons).
- **Walk-In**: make the place feel real — a large real clinic/doctor photo in the hero, photo banners on inner pages, always ending in a real action (Book/Call/WhatsApp), sample placeholders labelled.
- **Marketing Skills** (`cro`, `schema`, `copywriting`): 5-second value-proposition headline, one primary CTA (Book Appointment) repeated throughout, fees shown upfront (trust), MedicalClinic JSON-LD schema, meta/OG copy.
- **Immersive 3D Website** (learned skill): impressive and instantly understandable together — deep 3D in the hero, dimensional listing cards with large, clearly readable names/fees, sample content labelled, lazy images.

## Colour palette (bold Black + Green + Red mix, natural grading, 2026-12-26)
A bold but natural three-colour identity — charcoal black, deep natural green and muted brick red — balanced on clean off-white, with no neon or garish gradients. Charcoal black carries the headline, logo, top bar and footer for a strong professional base; deep green is the primary health/trust colour for sections, secondary buttons and highlights; brick red is the medical accent for primary booking buttons, badges and the emergency banner. Photos carry a light natural grade (`saturate(.9) contrast(1.02) brightness(1.01) sepia(.07)`) with soft dark neutral overlays; buttons are solid bold colours with a clean hover; glass cards are warm white. The same mix is used in `index.html`, `privacy.html`, `terms.html`, `404.html`, `og-image.svg` and `favicon.svg`.
- Charcoal black `#171a18` · deepest black `#14181a` · muted grey text `#565f5a`
- Deep natural green primary `#1b6b4f` · mid green `#2e8563` · deep green `#14402f` · light green tint `#9fc4ae` / `#e7ede8`
- Muted brick red accent/buttons `#a93226` · red dark `#8c2a20` · red light `#c65a4a`
- Off-white background `#f7f5f0` · warm white `#fdfcfa` · border `#dde2dc` · soft sand detail `#d9c39a`

## Highlights of the new design
- **3D hero:** large arch-shaped real doctor photo (Unsplash, eager), mouse tilt + parallax layers, animated gradient mesh background, 3 floating glass cards (timings + live Open/Closed pill, next slot, 4.9 rating), soft sand ring decoration, stats strip overlapping below the hero.
- **Real photos throughout:** hero, 4 department photo cards, a photo + fee chip on every service card, a real portrait photo on every doctor card, a 9-photo gallery with lightbox, photo banners on inner pages. Alt text on all images, lazy loading (hero eager), `onerror` gradient fallback so the design never breaks. All 17 Unsplash photo IDs verified HTTP 200 (2026-12-26).
- **3D throughout:** pressable 3D buttons (solid shadow underneath), hover lift/zoom cards, photo stack (main + mini photo + floating experience badge), deep green-to-black testimonials panel, emergency banner with a 3D edge.
- **Typography/colour:** Fraunces serif headings + Figtree body, natural professional palette (below), good contrast, large readable fees/names.
- **Mobile:** hamburger menu, sticky Book/Call bar at the bottom, floating WhatsApp/call buttons, responsive 375/768/1024/1440 breakpoints.

---
**Niche:** Clinic / Doctor (Pakistan)
**Type:** Single-file static website (`index.html`) — GitHub Pages ready, all CSS/JS inline; only Google Fonts + Unsplash images are external
**Note:** All names, doctors, fees, timings, reviews and numbers are sample/demo content (labelled "sample" throughout the site).

## Design
- 3D bold black/green/red medical design: soft layered hero banner (gentle parallax orbs + tilt-on-hover photo/timings card), 3D cards (depth, shadow, hover lift/tilt), solid natural-colour 3D buttons, names/fees clearly readable
- Real photos (Unsplash direct URLs) — a gradient fallback sits behind every image; if an image fails it is hidden via `onerror` and the design does not break
- Fully responsive (mobile/tablet/laptop), smooth like a mobile app, sticky header + hamburger menu
- Floating WhatsApp + call buttons (sample number 0300-1234567, prefilled WhatsApp text), back-to-top button

## Pages (JS page-switching, with URL hash)
- **Home** (`#home`) — 3D hero, timings card (live Open/Closed badge), stats counters, popular services, why-us, sample testimonials slider, FAQ accordion, emergency banner
- **About** (`#about`) — clinic story, values, timings, booking CTA
- **Services** (`#services`) — search + department filter (chips + dropdown) + fee sort, fees in PKR (sample), direct booking from every service
- **Doctors** (`#doctors`) — department filter, sample profiles, the "Book" button preselects the doctor in the booking form
- **Gallery** (`#gallery`) — 9 photos, click for lightbox (prev/next/close, keyboard Esc + arrow keys)
- **Contact** (`#contact`) — appointment booking + message form + contact info + emergency/WhatsApp cards
- Direct page opening from the hash (e.g. `index.html#doctors`), active nav highlighting, no dead links/buttons

## Working Features (full-stack feel in the demo)
- **Appointment booking:** department → doctor select, date picker (past dates blocked, up to 30 days ahead), time-slot buttons (booked/past slots disabled, sample booked pattern; separate Sunday slots), form validation (name, Pakistani mobile number), bookings saved in `localStorage`, **"My Appointments"** list with a cancel option — cancelling frees the slot again
- **Services search/filter/sort** by name/department, result count + empty state + reset
- **Doctor "Book"** preselects the doctor directly in the booking form
- **FAQ accordion**, **testimonials slider** (sample labelled), **contact form** (validation + localStorage save), **newsletter** (demo validation)
- **Emergency call banner** on the Home, Doctors and Contact pages

## Security
- No secrets/keys/passwords in the code
- Form inputs are validated + sanitized; user data is always rendered with `textContent` (never user data in `innerHTML`) — XSS safe
- Meta CSP: Google Fonts, Unsplash images and inline CSS/JS allowed; everything else blocked (`object-src 'none'`, `base-uri 'self'`)
- SEO meta title/description/Open Graph, semantic HTML, aria labels

## Every-Website Checklist (19 items) — implemented 2026-12-26
- [x] 1. `sitemap.xml` — absolute URLs for home, `privacy.html`, `terms.html` (live base `https://muhammadaliprofser.github.io/clinic-demo/`), `lastmod` 2026-12-26
- [x] 2. `robots.txt` — `User-agent: *`, `Allow: /`, absolute sitemap URL
- [x] 3. `privacy.html` — CityCare Clinic Privacy Policy (appointment data, demo/localStorage note, cookies), home link, meta title/description, favicon, black/green/red responsive design
- [x] 4. `terms.html` — Terms and Conditions (appointment, cancellation/rescheduling sample terms), home link, meta, favicon, responsive design
- [x] 5. `404.html` — custom, attractive 404 in English ("This Page Could Not Be Found"), "Back to Home" button linking to `index.html`
- [x] 6. `favicon.svg` — medical cross in green with a red accent; icon link in index/privacy/terms/404
- [x] 7. `og-image.svg` (1200×630, clinic name + "Doctors, Services & Appointments") + `og:title/description/type/url/image` and `twitter:card summary_large_image` + `twitter:image` (absolute URL) in index/privacy/terms
- [x] 8. Cookie consent banner — compact, bottom-left corner; Accept/Decline, choice saved in `localStorage` (`citycare_cookie_consent_v1`), does not reappear, with a Privacy Policy link
- [x] 9. Privacy Policy + Terms and Conditions links in the footer (quick links and copyright line)
- [x] 10. Alt text on every image (hero, why-us, about, gallery, lightbox, legal-page logos)
- [x] 11. Unsplash compressed params — hero/section `w=1000&q=75`, gallery `w=800&q=75`
- [x] 12. `loading="lazy"` on all images, hero `loading="eager"` + `fetchpriority="high"`
- [x] 13. Good colour contrast — natural palette checked — body text 6.1:1+, white button text 6.6:1 on brick red, 6.4:1 on deep green
- [x] 14. Spam honeypot hidden field `name="website_hp"` in every form (booking, contact, newsletter) (CSS hidden, `tabindex="-1"`); JS blocks submission if filled
- [x] 15. Strong form validation — required/minlength/maxlength/pattern attributes + JS checks (name, Pakistani mobile, department/doctor match, date within 30 days from today, note/message/email length, subject whitelist)
- [x] 16. Analytics placeholder — HTML comment in the index head; no tracking code or fake GA ID in the demo (see note below)
- [x] 17. Canonical link — index (live base URL), privacy and terms each have their own absolute canonical
- [x] 18. `scroll-margin-top: 90px` on sections/forms (headings are not hidden under the sticky header) + zero dead placeholder links
- [x] 19. Secrets scan — no API key, password, token or secret in the code/files (scan confirmed, 2026-12-26)

## Publish Notes
- **Force HTTPS (GitHub Pages):** when publishing, "Enforce HTTPS" must be switched ON in the repo's **Settings → Pages**, so the site always opens over `https://` and `http://` visitors are redirected to the secure version automatically. This setting exists only on GitHub — it cannot be set from code — so check this step every time a new site is published.
- **Analytics:** once the real client's Google Analytics (GA4) Measurement ID is available, replace the placeholder comment in the index head with the real `gtag.js` snippet — and load it only after cookie consent is accepted. No fake GA ID has deliberately been added to the demo.
- **Files to publish together:** `index.html`, `privacy.html`, `terms.html`, `404.html`, `favicon.svg`, `og-image.svg`, `sitemap.xml`, `robots.txt` (all in this folder).

## Real Client Version (note)
This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.
- **Backend + admin panel + database** — appointments/messages saved on the server, the clinic confirms/cancels from the admin panel, slots blocked by real bookings
- WhatsApp/SMS confirmations and reminders can be added
- **Secrets (API keys, database password, etc.) will be kept private in a `.env` file — never in the public repo (GitHub)**; the repo will contain only `.env.example` (without real values)
- The real clinic's name, doctors, fees, photos and number will replace the sample content — no false claims under a real name
