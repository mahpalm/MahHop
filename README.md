# MahGeneral Hospital — Website

A single-file, responsive oncology hospital website for **MahGeneral Hospital**, a dedicated cancer care centre in Benin City, Edo State, Nigeria — founded by Dr. Mahmud MahPalm in honor of his mother, Mah Esohe.

## Overview

This is a self-contained `index.html` file (no build tools, no npm install) that includes all HTML, CSS, and JavaScript needed to run the site. It's a single-page-application (SPA) style build — all "pages" live in one file and are shown/hidden via JavaScript rather than separate URLs. Built on Bootstrap 5.3.2 with Bootstrap Icons, a custom navy/teal/gold medical color palette, and EmailJS for form submissions.

## Features

- **SPA-style navigation** — Home, Cancer Types, Doctors, Our Story, Programs, Gallery, Patient Feedback, Blog, Appointments, and Contact, all switched via JS without page reloads
- **Animated hero** with counting statistics (years of service, doctors, patients treated) triggered on scroll
- **Cancer Types / Departments** — 6 department cards (Breast, Cervical, Prostate, Lung, Colorectal, Blood/Leukemia) each with a detail modal covering symptoms, screening guidelines, and treatment options
- **Doctors page** with profile cards and a founder tribute/remark section
- **Our Story / About** — founder narrative honoring Mah Esohe, with a dedicated memorial section
- **Programs** — 6 community/medical programs (screening, financial support, counselling, outreach, palliative care, survivorship) each with an eligibility/how-it-works/contact modal
- **Gallery** — filterable by category (Research, Treatment, Community) with a lightbox modal
- **Patient Feedback** — star-rating display cards plus an interactive submission form (5-star radio input)
- **Blog** — filterable health & awareness articles with full-article modals
- **Appointments** — validated booking form (department, date, time, notes)
- **Contact** — clickable address (opens Google Maps), click-to-call phone modal, email modal, embedded map
- **Animated emergency button** — fixed, pulsing 24/7 button with a custom ambulance SVG (flashing red/blue sirens) that opens an emergency-contact modal
- **Accessibility features** — skip link, `prefers-reduced-motion` support, focus-visible outlines, ARIA labels/roles on interactive cards
- **Scroll-reveal animations** via `IntersectionObserver` throughout
- **Toast notification system** for form submission feedback

## Tech Stack

| Component | Details |
|---|---|
| CSS Framework | Bootstrap 5.3.2 (CDN) |
| Icons | Bootstrap Icons 1.11.3 (CDN) |
| Fonts | Google Fonts — Inter |
| JavaScript | Vanilla JS (no framework) |
| Email | EmailJS (appointments, feedback, contact form) |
| Maps | Google Maps embed (iframe) |

## File Structure

```
index.html          → the entire site (HTML + CSS + JS in one file)
```

### Required Image Assets

The following image files must sit alongside `index.html`, referenced via the `IMAGE_CONFIG` object near the top of the script:

**Doctors**
`Fo1.jpeg`, `Fo2.jpeg`, `Fo3.jpeg`, `Fo4.jpeg` (profile photos), `Fo.jpeg` (founder photo)

**Gallery**
`Mo.jpeg`, `Ra.jpeg`, `Che.jpeg`, `Su.jpeg`, `Ca.jpeg`, `Tri.jpeg`, `Wing.jpeg`, `Ca2.jpeg`

> All image paths are centralized in the `IMAGE_CONFIG` object in the `<script>` section, so swapping photos site-wide only requires editing that one object rather than hunting through the markup.

## Setup

### 1. EmailJS Configuration (required for live form submissions)

Near the top of the `<script>` block, replace the placeholder credentials:

```javascript
const EMAILJS_PUBLIC_KEY = "YOUR_PUBLIC_KEY";
const EMAILJS_SERVICE_ID = "YOUR_SERVICE_ID";
const EMAILJS_TEMPLATE_APPOINTMENT = "YOUR_APPOINTMENT_TEMPLATE_ID";
const EMAILJS_TEMPLATE_FEEDBACK = "YOUR_FEEDBACK_TEMPLATE_ID";
const EMAILJS_TEMPLATE_CONTACT = "YOUR_CONTACT_TEMPLATE_ID";
```

Sign up free at [emailjs.com](https://www.emailjs.com), create a service and three templates (appointment, feedback, contact), and drop the IDs in above. Until real credentials are added, all three forms run in **demo mode** — they validate and show a toast, but no email is actually sent.

### 2. Deploy

1. Place `index.html` and all image assets listed above in the same folder.
2. Open `index.html` directly in a browser, or upload the folder to any static host (Netlify, Vercel, GitHub Pages, cPanel, etc.).
3. No build step or server-side code required.

## Known Issues / TODO

- [ ] **EmailJS not yet configured** — all five credential constants are still placeholders (`YOUR_PUBLIC_KEY`, etc.); the Appointment, Feedback, and Contact forms currently only run in demo mode.
- [ ] **Founder name inconsistency** — the "Our Story" section header displays "Dr. Olumide Adebayo" while the surrounding narrative text refers to him as "Dr. MahPalm oil" / "Dr. Mahmud MahPalm" and the doctor remark on the Doctors page is signed "Dr. Mahmud MahPalm." Confirm the intended name and make it consistent throughout.
- [ ] Minor copy typo: "Dr. MahPalm oil" appears twice in the founder story paragraph (likely a stray autocomplete/edit artifact from "MahPalm Oil").
- [ ] **Doctor profile card zoom overlay** — not yet implemented; doctor cards currently only have a hover border/scale effect, unlike the gallery tiles which do have a working lightbox/zoom.
- [ ] Gallery images and captions are labeled as generic placeholders ("Molecular Research Lab," "Radiotherapy Suite," etc.) with a note in the lightbox stating they should be replaced with real hospital photography.
- [ ] Social media footer links (Facebook, X, Instagram, LinkedIn) are all `href="#"` placeholders.
- [ ] Consider double-checking the `&amp;` HTML entity used inside the `cancerTypes` JS data array (`"Blood &amp; Leukemia"`) — since this string is inserted via `innerHTML`, it renders correctly, but if the data is ever read as plain text/JSON elsewhere it will need decoding.

## Key Contact Info (as listed on site)

- **Address:** Ring Road, Benin City, Edo State, Nigeria
- **Phone / Emergency:** +234 704 943 7888 (24/7 emergency line)
- **Email:** Mahpamoil@gmail.com
- **Hours:** Mon–Sat, 8am–6pm · Emergency Department open 24/7

---
*Design system: navy (#0a2a4a), teal accent (#2a9d8f), gold (#e9b741) — a clinical, trustworthy palette with a Cancer Awareness Ribbon (♋ zodiac glyph used decoratively) motif throughout.*

