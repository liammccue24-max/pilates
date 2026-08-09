# [Your Studio Name] — Private Pilates Events Website

A simple static website for a private Pilates events business — no build step, no framework, just HTML/CSS/JS. Pages: Home, About, Services & Experience Add-Ons, and Booking.

## Structure

```
index.html      Home page
about.html      About Us / instructor bio
services.html   Services, event packages, and experience add-ons
booking.html    Booking inquiry form + FAQ
css/style.css   Shared design system (colors, typography, components)
js/main.js      Mobile nav toggle, footer year, booking form handling
```

## Before you launch — things to customize

Everything below is marked with `[bracketed placeholder text]` in the HTML so it's easy to find and replace.

1. **Brand name** — replace every `[Your Studio Name]` (nav logo, footer, page titles) with your actual business name once you've picked one.
2. **Contact info** — replace:
   - `liam.mccue.24@gmail.com` with your business email (used in the footer, booking page, and `mailto:` links)
   - `[Your Phone Number]` / `tel:+10000000000` with your real phone number
   - `[@yourhandle]` with your Instagram handle
3. **About page** — fill in your name, training background (where you trained, specialties, years of experience), and a real bio in `about.html`.
4. **Photos** — the site currently uses soft gradient placeholders (`.photo-placeholder`) instead of real photos. Replace these `<div class="photo-placeholder">...</div>` blocks with `<img>` tags pointing to real photos once you have them (studio shots, event photos, a headshot for About).
5. **FAQ policies** — in `booking.html`, fill in your actual deposit and cancellation policies (currently placeholder text).
6. **Pricing** — the site intentionally doesn't list fixed prices (packages vary by group size/location/add-ons). If you'd rather publish set pricing, add it to the package cards in `services.html`.

## Wiring up the booking form

The form in `booking.html` is built to work out of the box with **Netlify Forms** (it already has the `data-netlify="true"` attribute and a honeypot field for spam protection) — if you deploy to Netlify, submissions will just work and appear in your Netlify dashboard, no extra setup needed.

If you deploy elsewhere (GitHub Pages, Vercel, your own host, etc.), Netlify Forms won't work since it's a Netlify-specific feature. Easiest options:

- **[Formspree](https://formspree.io)** — change the form's `action` attribute to your Formspree endpoint (e.g. `action="https://formspree.io/f/xxxxxxx"`) and remove the `data-netlify`/`netlify-honeypot` attributes. No code changes needed beyond that.
- **[EmailJS](https://www.emailjs.com)** — sends form submissions straight to your inbox via client-side JS; requires adding their script and a bit of config in `js/main.js`.

Until you wire up a real backend, form submissions will show an error message directing visitors to email you directly — the direct contact section on the booking page (email/phone/Instagram) works regardless of form backend.

## Deploying

Since this is a static site, you can deploy it for free on any of these with no build step:

- **Netlify** — drag-and-drop the folder into the Netlify dashboard, or connect this repo. Forms work automatically (see above).
- **GitHub Pages** — enable Pages on this repo (Settings → Pages → deploy from branch), site will be live at `https://<username>.github.io/<repo>/`.
- **Vercel** — import the repo, no build settings needed (it's a static site).

## Local preview

No build step required — just open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
