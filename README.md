<p align="center"><img src="https://raw.githubusercontent.com/biswal-prem-5677/RapidFIX/main/assets/banner.svg" alt="RapidFix" width="100%"/></p>

# RapidFix: 24/7 Emergency Home Services (making of)

A conversion-focused website for a **fictional** emergency home-services company: plumbing, HVAC, roofing, electrical and 18 more trades, with a booking flow, a parts shop with delivery, live technician tracking, customer accounts, a dispatcher console, and a Google Sheets backend with Stripe payments and Twilio messages.

**Designed & built by [Prem Biswal](https://github.com/biswal-prem-5677).**

**Live demo:** [rapidfix-source.priyabratabiswal567.workers.dev](https://rapidfix-source.priyabratabiswal567.workers.dev/) · **Source code:** private (available on request for hiring or collaboration)

| | |
|---|---|
| **What** | Static front end (HTML, CSS, vanilla JavaScript, no framework) + Google Apps Script backend |
| **Why** | Emergency customers decide in seconds. Every pixel is built to get a phone call or a booking |
| **Built with** | Claude (AI assistant) driven by briefs, screenshots and iteration |
| **Backend** | Google Sheets + Apps Script, Stripe Checkout (server-side), Twilio SMS/WhatsApp |
| **Maps** | OpenStreetMap tiles with Leaflet, real GPS from technicians' phones |

**Read next:** [BRIEF.md](BRIEF.md) · [HOW-WE-MADE.md](HOW-WE-MADE.md) · [PSEUDOCODE.md](PSEUDOCODE.md)

---

## Screenshots

### 1. Message-matched hero
The headline, bullets, safety steps and prices change with the ad (`#ac-repair`, `#gas-line`, ...) so the page matches what the customer searched for. A live dispatch card shows the nearest technician and ETA.
![Hero](screenshots/01-hero-message-match.png)

### 2. 22 trades plus a call-only list
Filter by category. Anything not listed is one tap away on the phone.
![Trades](screenshots/02-22-trades.png)

### 3. Top-rated technicians
Ranked by customer rating, jobs completed or response time. Call or book a specific person.
![Technicians](screenshots/03-top-rated-technicians.png)

### 4. Parts shop: new or refurbished
30 products, a cart, three delivery speeds, optional professional installation and a 30-day warranty on refurbished items.
![Shop](screenshots/04-shop-new-or-refurbished.png)

### 5. Booking flow
Pick a service, time and address (optionally pin your real location), apply a coupon, then pay a refundable call-out deposit.
![Booking](screenshots/05-booking-flow.png)

### 6. Account: orders, invoices, live status
Order history, a status timeline, invoices, ratings, money-back claims and notifications.
![Account](screenshots/06-account-orders-live-status.png)

### 7. Live tracker
Customer and technician on a map with distance and ETA. Technicians share GPS from their phone. (The screenshot is the offline fallback map; the live site uses OpenStreetMap.)
![Tracker](screenshots/07-live-tracker.png)

### 8. Dispatcher console
Change an order's status and the customer's tracker, notification and text message update.
![Dispatcher](screenshots/08-dispatcher-console.png)

### 9. Mobile first
Sticky call bar, thumb-sized buttons, one-column layout.
![Mobile](screenshots/09-mobile-hero.png)

---

*RapidFix is a fictional brand. Names, phone numbers, ratings and prices are made up. Photos are demo placeholders. Shared as a portfolio case study.*
