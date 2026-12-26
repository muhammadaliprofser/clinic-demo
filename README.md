# CityCare Clinic — Demo Website (A1 Redesign, 2026-12-26)

User ne purana design reject kiya tha ("real website lagni chahiye") — ye naya design bilkul asal premium clinic website jaisa hai: bari asal doctor photo wala layered 3D hero, floating glass cards, photo cards har jagah. **Publish nahi kiya gaya** — sirf local folder update hai, live base wahi: https://muhammadaliprofser.github.io/clinic-demo/

## Skill packs se liye gaye ideas (repo code copy/run NAHI kiya — sirf techniques, apna code)
- **MengTo 3D Web Skills** (`animation-on-scroll`, `beautiful-shadows`, `refract-liquid-glass`): IntersectionObserver scroll-reveal (once, threshold), layered soft shadows se elevation, glass panels (backdrop blur + rim border) hero floating cards par.
- **Agami Design Skills** (`agami-ui`, `agami-motion`, `agami-3d`): ek hi hero moment, real text HTML mein, tokens (`:root` variables), har state handled, `prefers-reduced-motion` par parallax/tilt band, honest sample content, phone-first layout.
- **Oil UI / oil-motion-effect**: native CSS motion, custom `cubic-bezier(.22,1,.36,1)` ease, sirf transform/opacity animate, press feedback (3D button dabta hai), reveal pre-hidden taake flash-replay na ho.
- **UI/UX Pro Max** (design-system search: medical clinic): healthcare teal/cyan palette, Figtree typography (medical/clean/trustworthy), hero + testimonials + CTA pattern, WCAG contrast, 44px+ touch targets, SVG icons (emoji icons nahi).
- **Walk-In**: jagah ko mehsoos karwana — hero mein clinic/doctor ki bari asal photo, andar ke pages par photo banners, aakhir mein hamesha asal action (Book/Call/WhatsApp), sample placeholders labelled.
- **Marketing Skills** (`cro`, `schema`, `copywriting`): 5-second value proposition headline, ek primary CTA (Book Appointment) har jagah repeat, fees pehle se saaf (trust), MedicalClinic JSON-LD schema, meta/OG copy.
- **Immersive 3D Website** (learned skill): impressive + instantly understandable saath saath — gehri 3D hero mein, listing cards dimensional magar naam/fees bare aur saaf parhne mein, sample labelled, lazy images.

## Naye design ki khaas baatein
- **3D hero:** arch-shape bari asal doctor photo (Unsplash, eager), mouse tilt + parallax layers, animated gradient mesh background, 3 floating glass cards (timings + live Open/Closed pill, next slot, 4.9 rating), amber ring decoration, stats strip hero ke neeche overlap.
- **Asal photos har jagah:** hero, 4 department photo cards, har service card par photo + fee chip, har doctor card par asal portrait photo, gallery 9 photos lightbox ke saath, inner pages par photo banners. Sab alt text, lazy (hero eager), `onerror` fallback gradient — design nahi toot-ta. Tamam 17 Unsplash photo IDs HTTP 200 verify kiye gaye (2026-12-26).
- **3D har jagah:** press-hone wale 3D buttons (neeche solid shadow), hover lift/zoom cards, photo-stack (main + mini photo + floating experience badge), testimonials deep-teal panel, emergency banner 3D edge ke saath.
- **Typography/colour:** Fraunces serif headings + Figtree body, deep teal/coral/amber premium palette, contrast theek, fees/names bare aur readable.
- **Mobile:** hamburger menu, neeche sticky Book/Call bar, floating WhatsApp/call, responsive 375/768/1024/1440 breakpoints.

---
**Niche:** Clinic / Doctor (Pakistan)
**Type:** Single-file static website (`index.html`) — GitHub Pages ready, saara CSS/JS andar; sirf Google Fonts + Unsplash images external
**Note:** All names, doctors, fees, timings, reviews and numbers are sample/demo content (site par har jagah "sample" labelled hai).

## Design
- 3D teal/coral medical design: layered-gradient hero banner (parallax orbs + tilt-on-hover photo/timings card), 3D cards (depth, shadow, hover lift/tilt), 3D gradient buttons, naam/fees saaf parhne mein aate hain
- Asal photos (Unsplash direct URLs) — har image ke peeche gradient fallback hai, image fail ho to `onerror` par hide ho jati hai, design nahi toot-ta
- Fully responsive (mobile/tablet/laptop), mobile-app jaisa smooth, sticky header + hamburger menu
- Floating WhatsApp + call buttons (sample number 0300-1234567, prefilled WhatsApp text), back-to-top button

## Pages (JS page-switching, URL hash ke saath)
- **Home** (`#home`) — 3D hero, timings card (live Open/Closed badge), stats counters, popular services, why-us, sample testimonials slider, FAQ accordion, emergency banner
- **About** (`#about`) — clinic story, values, timings, booking CTA
- **Services** (`#services`) — search + department filter (chips + dropdown) + fee sort, fees PKR mein (sample), har service se direct booking
- **Doctors** (`#doctors`) — department filter, sample profiles, "Book" button booking form mein doctor preselect karta hai
- **Gallery** (`#gallery`) — 6 photos, click par lightbox (prev/next/close, keyboard Esc + arrow keys)
- **Contact** (`#contact`) — appointment booking + message form + contact info + emergency/WhatsApp cards
- Hash se direct page khulta hai (e.g. `index.html#doctors`), active nav highlight hota hai, koi dead link/button nahi

## Working Features (demo full-stack feel)
- **Appointment booking:** department → doctor select, date picker (aaj se pehle ki date block, 30 din tak), time-slot buttons (booked/guzray slots disabled, sample booked pattern; Sunday ke alag slots), form validation (naam, Pakistani mobile number), booking `localStorage` mein save, **"Meri Appointments"** list cancel option ke saath — cancel karne se slot dobara free ho jata hai
- **Services search/filter/sort** naam/department se, result count + empty state + reset
- **Doctor "Book"** seedha booking form mein doctor preselect karta hai
- **FAQ accordion**, **testimonials slider** (sample labelled), **contact form** (validation + localStorage save), **newsletter** (demo validation)
- **Emergency call banner** Home, Doctors aur Contact pages par

## Security
- Code mein koi secret/key/password nahi
- Form inputs validate + sanitize hote hain; user data hamesha `textContent` se render hota hai (`innerHTML` mein user data kabhi nahi) — XSS safe
- Meta CSP: Google Fonts, Unsplash images aur inline CSS/JS allow; baaki sab block (`object-src 'none'`, `base-uri 'self'`)
- SEO meta title/description/Open Graph, semantic HTML, aria labels

## Har Website Checklist (19 items) — 2026-12-26 ko implement
- [x] 1. `sitemap.xml` — home, `privacy.html`, `terms.html` ke absolute URLs (live base `https://muhammadaliprofser.github.io/clinic-demo/`), `lastmod` 2026-12-26
- [x] 2. `robots.txt` — `User-agent: *`, `Allow: /`, sitemap ka absolute URL
- [x] 3. `privacy.html` — CityCare Clinic Privacy Policy (appointment data, demo/localStorage note, cookies), home link, meta title/description, favicon, teal/coral responsive design
- [x] 4. `terms.html` — Terms and Conditions (appointment, cancellation/rescheduling sample terms), home link, meta, favicon, responsive design
- [x] 5. `404.html` — custom khoobsurat 404, "Home par wapis" button `index.html` ki taraf
- [x] 6. `favicon.svg` — medical cross teal/coral; index/privacy/terms/404 sab mein `<link rel="icon">`
- [x] 7. `og-image.svg` (1200×630, clinic naam + "Doctors, Services & Appointments") + index/privacy/terms mein `og:title/description/type/url/image` aur `twitter:card summary_large_image` + `twitter:image` (absolute URL)
- [x] 8. Cookie consent banner — Accept/Decline, choice `localStorage` (`citycare_cookie_consent_v1`) mein save, dobara nahi aata, Privacy Policy link ke saath
- [x] 9. Footer mein Privacy Policy + Terms and Conditions links (quick links + copyright line dono mein)
- [x] 10. Har `<img>` par alt text (hero, why-us, about, gallery, lightbox, legal pages ke logo)
- [x] 11. Unsplash compressed params — hero/section `w=1000&q=75`, gallery `w=800&q=75`
- [x] 12. `loading="lazy"` sab images par, hero `loading="eager"` + `fetchpriority="high"`
- [x] 13. Colour contrast theek — muted/coral text aur button gradients gehre kiye (white text par parhne mein saaf)
- [x] 14. Har form (booking, contact, newsletter) mein spam honeypot hidden field `name="website_hp"` (CSS hidden, `tabindex="-1"`); bhara ho to JS submit rok deta hai
- [x] 15. Form validation mazboot — required/minlength/maxlength/pattern attributes + JS checks (naam, Pakistani mobile, department/doctor match, date aaj se 30 din ke andar, note/message/email length, subject whitelist)
- [x] 16. Analytics placeholder — index `<head>` mein HTML comment; demo mein koi tracking code ya jhoota GA ID nahi (neeche note dekhein)
- [x] 17. Canonical link — index (live base URL), privacy aur terms par apna absolute canonical
- [x] 18. `scroll-margin-top: 90px` sections/forms par (sticky header ke neeche heading nahi chhupta) + `href="#"` zero (koi dead link nahi)
- [x] 19. Secrets scan — code/files mein koi API key, password, token ya secret nahi (scan confirm, 2026-12-26)

## Publish Notes
- **Force HTTPS (GitHub Pages):** publish karte waqt repo ki **Settings → Pages** mein "Enforce HTTPS" lazmi ON karein, taake site hamesha `https://` par khulay aur `http://` wale visitors khud secure version par chale jayein. Ye setting sirf GitHub par hoti hai — code se nahi lagti, is liye har nayi site publish karte waqt ye step check karein.
- **Analytics:** asal client ka Google Analytics (GA4) Measurement ID milne par index ke `<head>` mein diye gaye placeholder comment ki jagah asal `gtag.js` snippet lagayein — aur wo sirf cookie consent "Accept" ke baad load ho. Demo mein jaan-boojh kar koi jhoota GA ID nahi lagaya gaya.
- **Files jo saath publish hongi:** `index.html`, `privacy.html`, `terms.html`, `404.html`, `favicon.svg`, `og-image.svg`, `sitemap.xml`, `robots.txt` (sab isi folder mein hain).

## Asal Client Version (note)
Ye demo sirf front-end hai. Asal client version mein:
- **Backend + admin panel + database** hoga — appointments/messages server par save honge, clinic admin panel se confirm/cancel karegi, slots asal bookings se block honge
- WhatsApp/SMS confirmation aur reminders add ho sakte hain
- **Secrets (API keys, database password waghera) `.env` file mein private rakhe jayenge — public repo (GitHub) mein kabhi nahi jayenge**; repo mein sirf `.env.example` (bina asal values ke) hoga
- Asal clinic ka naam, doctors, fees, photos aur number sample content ki jagah aayenge — koi jhoota claim asal naam se nahi hoga
