# SH Hair Studio — Landing Page

Premium unisex salon website for **SH Hair Studio**, Vijay Nagar, Indore. Single-file HTML with luxury dark aesthetic, Three.js hero, booking system, and AI chat widget.

---

## Tech Stack

- **Vanilla HTML/CSS/JS** — no build step, no framework
- **Three.js r128** — animated particle canvas in hero
- **Google Fonts** — Cormorant Garamond + DM Sans
- **localStorage** — booking persistence (client-side only)
- **WhatsApp API** — auto-message on booking confirmation

---

## Features

| Feature | Details |
|---|---|
| Hero | Full-viewport Three.js particle animation |
| Navigation | Fixed nav with scroll-shrink + mobile hamburger menu |
| Marquee | Infinite-scroll service ticker |
| Services | 6 service cards with hover shimmer effect |
| Gallery | Auto-scrolling horizontal image strip |
| Booking | Form with time slot picker, localStorage persistence, WhatsApp notification |
| Admin Dashboard | Password-protected overlay showing booking stats + table |
| AI Chat Widget | Rule-based chatbot (keyword matching) with quick-reply buttons |
| Cursor | Custom dot + ring cursor (desktop only) |
| Scroll Progress | Top bar progress indicator |
| Analytics Stub | `window.SHAnalytics` event tracker (in-memory, no backend) |

---

## Services & Pricing

| Service | Starting Price |
|---|---|
| Men's Grooming | ₹199 |
| Precision Haircut | ₹299 |
| Head Spa & Treatments | ₹799 |
| Luxury Color & Highlights | ₹1,499 |
| Keratin & Smoothing | ₹2,499 |
| Bridal Packages | ₹4,999 |

---

## Business Info

| | |
|---|---|
| **Phone** | +91 91111 55538 |
| **WhatsApp** | +91 91111 55538 |
| **Address** | Ag 276, Near Golden Gate Hotel, Opp. CHL Path Lab, Vijay Nagar, Scheme No 76C, Indore 452010 |
| **Hours** | Mon–Sat: 10 AM – 9 PM · Sun: 11 AM – 7 PM |

---

## File Structure

```
sh-hair-studio.html   # Entire site — CSS, JS, and HTML in one file
```

---

## Usage

Open directly in any browser. No server required.

```bash
open sh-hair-studio.html
```

---

## Admin Panel

Click the **lock icon (🔒)** in the bottom-left FAB. Password: `SH2024`

Displays:
- Total / today's / upcoming booking counts
- Full booking table (name, phone, service, date, time, status)

> ⚠️ Bookings are stored in `localStorage`. Clearing browser data wipes all records. There is no backend.

---

## Limitations & Known Issues

- **No real backend** — bookings exist only in the user's browser. Refresh on a different device = no data.
- **AI chat is keyword-based** — not connected to any LLM. Responses are hardcoded strings.
- **Admin password is hardcoded** in plaintext JS (`SH2024`). Not secure for production.
- **Analytics are in-memory** — `window.SHAnalytics` resets on every page load. No data is sent anywhere.
- **Gallery uses Unsplash placeholder images** — not actual salon photos.
- **WhatsApp booking notification** opens a new tab, which browsers may block as a popup.

---

## Customization

| What | Where in file |
|---|---|
| Business name / address / phone | `aiKnowledge` object + contact section HTML |
| Service prices | Service cards HTML + `aiKnowledge.services` string |
| Time slots | `timeSlots` array in JS |
| Admin password | `openAdmin()` function — `prompt()` check |
| Three.js colors / particle count | Hero canvas init block |
| Color palette | `:root` CSS variables |

---

## Deployment

Drop the single `.html` file on any static host:

- **Netlify** — drag and drop in dashboard
- **GitHub Pages** — rename to `index.html`, push to repo
- **Vercel** — `vercel deploy` with no config needed
- **Any shared hosting** — upload via FTP

No dependencies to install. No build step.
