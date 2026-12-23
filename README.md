<img src="https://raw.githubusercontent.com/arpityadav-bst/arpityadav-bst/main/art/banner-hoichoi.webp" width="100%" alt="Hoichoi: why a loved streaming app leaks at the paywall, and a redesign you can click" />

**[Open the demo](https://hoichoi-nine.vercel.app)** &nbsp; **[The story](https://appyships.pages.dev/work/hoichoi)** &nbsp; **[More of my work](https://appyships.pages.dev)**

A working before/after demo built for a Hoichoi design assignment: *how do we increase conversions?*

Live pages (each has a **Current / Redesign / What changed** toggle):
- **`/home/`**, homepage, connected demo (hover a card → click → series overlay → Watch → plans)
- **`/plans/`**, pricing page
- **`/`**, redirects to `/home/`

## What this is
A faithful, live-measured replica of hoichoi.tv's homepage, series overlay, and plans page, paired with a redesign that:
- surfaces the free episode shelf hoichoi already runs on `/free`
- adds a monthly plan + per-month pricing framing
- fixes the moment of intent (trailer + free first episode in the overlay, instead of an immediate paywall)
- states cancellation policy plainly

Built on hoichoi's real brand tokens (`hoichoi-tokens.css`, colors, gradient, type, radius extracted live from hoichoi.tv) and real scraped assets (logo, hero art, poster art) so the "after" reads as unmistakably *hoichoi*, not a generic redesign.

## Notes
- Static HTML/CSS/vanilla JS, no build step, no dependencies.
- Every claim behind the redesign (pricing, reviews, competitor pricing) is sourced from live product review and public data as of July 2026, see the "What changed" panel on each page for the reasoning.
- Illustrative ratings/completion stats in the mockups are placeholders, not real hoichoi data.
