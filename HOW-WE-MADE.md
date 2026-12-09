# How it was made

## Process
1. **Research.** Read what converts for emergency services: click-to-call above the fold, a live "open now" signal, upfront pricing, local proof, risk reversal, a short form.
2. **Landing page first**, then add features in layers: nav and trust, booking and accounts, shop and delivery, tracking, backend.
3. **Check every build in a browser** at desktop and phone widths, then fix what looked wrong (an overlapping team card, a clipped map, a wrapping header, reversed before/after photos).

## Decisions
- **No framework.** One HTML file with CSS and vanilla JavaScript loads fast and is easy to host anywhere.
- **Hash routing** (`#shop`, `#account`) so each ad version and page works from a static host.
- **Sheets backend.** Google Sheets is the database and dispatcher's spreadsheet at no cost. Secrets (Stripe, Twilio, admin key) live only in Apps Script properties, never in the front end.
- **Server-side money.** Stripe sessions and shop totals are computed on the server from a price table, so the browser cannot change a price. Payments are confirmed with Stripe itself when the customer returns.
- **Privacy.** Location is requested only on a button press. Technicians must tick a consent box before sharing GPS.
- **Accessibility.** Animations respect the visitor's "reduce motion" setting, with a footer switch to force them on.

## Performance
- No images beyond 8 compressed JPEGs (about 40 KB each); everything else is CSS and emoji.
- Scroll effects use `IntersectionObserver` and one throttled scroll handler.
- Map tiles and Leaflet load only when tracking opens.

## Things that went wrong and were fixed
- Photo overlapped text on technician cards (a CSS aspect-ratio conflict).
- Header wrapped on mid-width screens once the cart icon was added.
- The roof before/after were swapped.
- Scroll animations looked "missing" on computers with reduced motion; a footer switch now controls this.
