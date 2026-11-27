# ELIJAH Grooming Address (`lifestyle-master`) — Image Asset Guide

Place your real lounge and grooming photography into this `assets/images/` directory using the **exact filenames** listed below before deploying.

Until local photos are placed here, `index.html` automatically falls back to curated, high-resolution Unsplash dark-mode heritage barbershop photography (and a bespoke tracked-serif `ELIJAH` burnished-brass SVG monogram for the brand mark) so the site renders 100% finished immediately.

## Required Filenames & Recommended Dimensions

| Filename | Where It Appears | Recommended Aspect / Resolution | Notes |
| --- | --- | --- | --- |
| `logo.png` | Sticky header & footer brand mark | Square or horizontal transparent PNG, min `400px` wide | Automatically falls back to the bespoke tracked-serif `ELIJAH` (`#C59B4E`) SVG monogram if not yet placed. |
| `hero-lounge.jpg` | Editorial Hero lounge showcase card | Portrait `4:5` or `3:4`, min `1200×1500px` | Warm dark-mode interior shot of the ELIJAH barber chairs, leather, or VIP grooming lounge in Umm Uthaina. |
| `grooming-showcase.jpg` | Lounge Experience & Craftsmanship section | Landscape `4:3` or `16:10`, min `1400×1050px` | Precision beard sculpting, hot-towel ritual, or signature styling showcase shot. |

## Pre-Launch Contact Placeholders (Edit Once in `BRAND_CONFIG`)

Before launching live, replace the four placeholder strings in `BRAND_CONFIG` inside `index.html` (all WhatsApp CTAs, 3-step slot booking builder links, phone links, Instagram links, and Google Maps buttons update automatically):

- `BRAND_CONFIG.whatsapp`: replace `[INSERT_WHATSAPP_9627XXXXXXXX]` with the lounge's WhatsApp digits (e.g., `96279XXXXXXX`).
- `BRAND_CONFIG.contact.phoneDisplay`: replace `[INSERT_PHONE_DISPLAY]` with the formatted phone number (e.g., `+962 7 9XXX XXXX`).
- `BRAND_CONFIG.contact.instagramUrl`: replace `[INSERT_INSTAGRAM_URL]` with the verified Instagram URL.
- `BRAND_CONFIG.contact.googleMapsUrl`: replace `[INSERT_MAPS_URL]` with the verified Google Maps link.

## Cloning `lifestyle-master` for Another Grooming / Lifestyle Brand (60-Second Workflow)

1. Duplicate this folder.
2. Update the `:root` design tokens (`--brand-bg`, `--brand-surface`, `--brand-primary`, `--brand-secondary`, `--brand-accent`, `--brand-border`).
3. Edit the single `BRAND_CONFIG` JavaScript object at the top of `<script>`.
4. Replace `logo.png`, `hero-lounge.jpg`, and `grooming-showcase.jpg` in `assets/images/`.
5. Switch `<meta name="robots" content="noindex, nofollow" />` to `index, follow` upon production launch, then deploy directly to **Netlify Drop** or **Cloudflare Pages** (zero build steps).
