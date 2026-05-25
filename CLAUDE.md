# Claude Code Context — Vitrine Web (or your chosen business name)

## About This Business
Montreal-based web agency building clean, modern static websites for small local businesses
(restaurants, salons, plumbers, dentists, contractors, boutiques, etc.).
Target market: businesses with no website or an outdated one.
Sites are sold in person. The demo site is shown to the client as a sales tool.

---

## Tech Stack

- **Structure**: Plain HTML, CSS, and minimal vanilla JavaScript (no frameworks unless needed)
- **Hosting**: Cloudflare Pages
- **Repos**: GitHub (one repo per client site)
- **Domains**: Cloudflare Registrar
- **Images**: Unsplash API (key: 960151)
- **Forms**: Formspree (for contact forms — keeps site static)
- **Fonts**: Google Fonts (choose elegant, distinctive fonts — avoid Inter, Roboto, Arial)

---

## Every Site Must Include

1. **Hero section** — strong headline, subheadline, call to action button
2. **About section** — who they are, their story, what makes them different
3. **Services section** — what they offer, clearly listed
4. **Gallery or photos section** — use Unsplash images relevant to their industry
5. **Contact section** — phone, email, address, hours of operation
6. **Footer** — business name, quick links, copyright

---

## Images

Use the Unsplash API to automatically find and insert relevant images.
- API Access Key: `960151`
- Base URL: `https://api.unsplash.com/photos/random?query=KEYWORD&client_id=960151`
- Always search with industry-relevant keywords (e.g. "plumbing", "hair salon", "restaurant Montreal")
- Hotlinking Unsplash URLs directly in the HTML is permitted and preferred (no need to download)
- Use high quality, locally relevant feeling photos where possible
- Hero images should be wide/landscape format
- Gallery images should be consistent in aspect ratio

---

## Design Standards

- **Mobile first** — must look great on phones before anything else
- **Clean and modern** — avoid generic AI aesthetics, no purple gradients, no overused fonts
- **Fast loading** — no heavy libraries unless necessary
- **Bilingual-friendly layout** — business is in Montreal, some clients are French, some English,
  some both. Leave room for text to expand (French text is typically longer than English).
- Use CSS variables for all colors and fonts so themes are easy to change
- Elegant typography — pair a distinctive display font with a clean body font
- Smooth subtle animations on scroll and hover (CSS only preferred)
- Generous whitespace, clear visual hierarchy

---

## Dynamic Features (how to handle without a backend)

| Client Need | Solution |
|---|---|
| Contact form | Formspree embed |
| Appointment booking | Calendly or Acuity embed |
| Restaurant reservations | OpenTable or Resy embed |
| Online payments | Square or Stripe link |
| Live chat | Tidio embed |
| Google Maps | Google Maps embed iframe |
| Social media feed | Instagram or Facebook embed |

Never build a custom backend. Always use a third-party embed for dynamic functionality.

---

## Site Types and Typical Structure

### Restaurant / Café
Hero → About → Menu (PDF link or simple HTML menu) → Gallery → Hours & Location → Contact

### Salon / Spa / Barbershop
Hero → About → Services & Pricing → Gallery → Book Appointment (Calendly) → Contact

### Trades (Plumber, Electrician, Contractor)
Hero → Services → About → Service Area → Testimonials → Contact (prominent phone number)

### Retail / Boutique
Hero → Featured Products → About → Gallery → Hours & Location → Contact

### Medical / Dental / Clinic
Hero → Services → About the Team → Insurance Info → Book Appointment → Contact

---

## Workflow Reminder

1. Build site locally with Claude Code
2. Test in browser — check mobile view
3. Push to GitHub repo
4. Connect repo to Cloudflare Pages
5. Buy domain on Cloudflare Registrar
6. Add custom domain in Cloudflare Pages (auto DNS — no manual config needed)
7. Site is live

---

## Pricing Reference (for context, not shown to clients)

| Item | My Cost | Client Price |
|---|---|---|
| Domain | ~$12/yr | $20–25/yr |
| Hosting (Cloudflare Pages) | Free–$5/mo | $40–60/mo |
| Website build | Time only | $800–1,500 upfront |
| Content updates | Time | $50–100/change |

---

## Notes

- Keep all client sites in separate GitHub repositories
- Name repos clearly: `client-mikes-plumbing`, `client-salon-maya`, etc.
- Always retain control of domain and hosting accounts — client pays through you
- When a client wants to edit content themselves, manage edits via email requests and charge per update
- For clients who need truly custom functionality beyond embeds, refer out to a developer partner
