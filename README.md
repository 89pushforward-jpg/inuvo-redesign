# INUVO™ — Website Redesign (Conversion Funnel)

Modern, conversion-focused redesign of [inuvo.co.uk](https://www.inuvo.co.uk/) — the INUVO™ Ultrasonic Plaque Remover.

## Structure of the funnel

1. **Hero** — video placeholder + headline + price anchor + CTA above the fold
2. **Proof strip** — scrolling trust marquee
3. **Problem** — hygienist cost, plaque stats (agitation)
4. **Solution** — 6 feature cards (42 kHz, gum sensor, LED, IPX5, battery, modes)
5. **Stats band** — animated counters
6. **How it works** — 3 steps
7. **Comparison table** — INUVO vs hygienist vs scraper vs strips
8. **Testimonials** — verified-buyer reviews
9. **What's in the box**
10. **Offer / paywall** — price, countdown, benefit stack, guarantee, CTA → product page
11. **FAQ** — objection handling (from original site)
12. **Final CTA + footer**
13. **Sticky mobile buy bar**

## To do before launch

- [ ] **Hero video**: replace the placeholder in `index.html` (search for `HERO VIDEO`) with `assets/hero.mp4` + poster
- [ ] **Price**: `£49.99` / `£79.99` are placeholders — original site does not display a price; confirm with client (appears in hero, offer card, comparison table, buy bar)
- [x] Product photos — original photos from inuvo.co.uk placed across the page (hero, features, before/after results, unboxing kit, offer splash, final couple)
- [ ] Hook up real checkout (buttons currently link to the existing product page)

## Design

See [DESIGN-PHILOSOPHY.md](DESIGN-PHILOSOPHY.md) — "Clinical Lightness": airy white space, single mint-teal action colour, coral urgency accents, Sora + Inter typography.

Single self-contained `index.html` — no build step, deployable anywhere (GitHub Pages ready).
