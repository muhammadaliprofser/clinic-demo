# CityCare Clinic — Demo Website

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

## Asal Client Version (note)
Ye demo sirf front-end hai. Asal client version mein:
- **Backend + admin panel + database** hoga — appointments/messages server par save honge, clinic admin panel se confirm/cancel karegi, slots asal bookings se block honge
- WhatsApp/SMS confirmation aur reminders add ho sakte hain
- **Secrets (API keys, database password waghera) `.env` file mein private rakhe jayenge — public repo (GitHub) mein kabhi nahi jayenge**; repo mein sirf `.env.example` (bina asal values ke) hoga
- Asal clinic ka naam, doctors, fees, photos aur number sample content ki jagah aayenge — koi jhoota claim asal naam se nahi hoga
