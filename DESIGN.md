# DESIGN.md: Crunch Street

The design system for this site. Read this before changing the look, so every page stays consistent.

## Concept
- Business: Crunch Street, Karachi (Food).
- Job of the site: order on whatsapp through WhatsApp.
- Signature moment: Steam drifting over the hero dish (canvas) and a printed-menu list with dotted leaders.
- Motion verb: rise like steam.

## Tokens (styles.css :root)
| Role | Value |
|---|---|
| ground (page) | #fff8e7 |
| ink (text) | #1b1b1b |
| accent (one signal colour) | #e2421f |
| soft (quiet panels) | #ffd84d |
| text on accent | #111111 |

Type: display "Young Serif", body "Figtree" (Google Fonts). Body at least 16px. Headings use one weight and one colour.
Shape: radius 28px for blocks; buttons follow --radius-btn.

## Rules (from Impeccable, Hallmark, Awwwards, Taste)
- One idea per screen; the hero headline stays at 7 words or fewer.
- One primary button style (.btn). Secondary actions are text links (.link).
- Accent is a signal, not a background: buttons, small marks, the signature.
- No eyebrow labels in tracked capitals, no emoji icons, no purple-blue gradients, no card inside a card.
- Never invent reviews, ratings, client logos or numbers. Add real ones only.
- Motion: transform and opacity only, never `transition: all`. Everything respects prefers-reduced-motion.
- Phones are designed, not squeezed: check 390px wide after every change.

## Skills used here
- Animate: procedural steam canvas
- React Bits idea: marquee strip
- Oil Motion: scroll-scrubbed hero image
- Impeccable and Hallmark: type scale, contrast, spacing rhythm, anti-generic rules above.
- Jury: screenshots reviewed at 1366, 820 and 390px before release.
- Awesome DESIGN.md: this file.

## Files
- index.html: the home page. shop.html: the order page.
- styles.css: tokens at the top, then shared parts, then this layout family (food).
- app.js: BUSINESS (name, city, WhatsApp number) and ITEMS (prices) at the top; then forms, cart and the signature animation.

## Photos
Free CC0 photos from StockSnap, hosted by CodeAIBC. Replace them with real photos of the business when you have them.
