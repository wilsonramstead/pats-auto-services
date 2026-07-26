# Pat's Auto Services Inc — Demo Site

Single-page demo built for **Pat's Auto Services Inc**, an auto repair shop at
154 Patricia Ave, Dunedin, FL 34698. Rated **4.6★ across 100 Google reviews**.
Phone: **(727) 734-8488**. No existing website.

Live demo URL (GitHub Pages): https://wilsonramstead.github.io/pats-auto-services/

## Pitch angle

**The overnight-tow safety net.** Have the car towed to Pat's lot overnight and get a
call in the morning with the *real* answer — a feared big repair that turns out to be
just a battery. The build leans on three proof points from real reviews:

1. **Overnight drop-off → honest morning call** (Pete M. — towed in, "just a battery,"
   quick and reasonable).
2. **Rescue from other shops' fear-mongering** — the right repair at a lower price
   (David Sowinski — years of family service).
3. **Custom tire sourcing that beats the dealership** — sourced in a day vs a week
   online (Alex Lehine).

Team framing throughout ("Pat and the team, including tech Evan") — no owner-shrine section.

## Design

- **Fonts:** Alice (display, storybook-classic serif) + Rosario (body) — Google Fonts.
- **Palette:** warm espresso-brown `#241a12` + roasted chestnut `#3c2b1c` + sunrise
  marigold `#e0891f` / `#c46f12` on a warm parchment canvas `#f7efe0`. Deliberately
  distinct from the other Dunedin demos (dick-carroll-auto runs harbor slate-blue /
  brass / sage; this one is warm brown + marigold).
- Sticky header with an always-visible click-to-call button (no fixed bottom call bar).
- Single self-contained `index.html`, inline CSS + minimal JS, works from `file://`
  and with JS disabled. IntersectionObserver fade-ins respect `prefers-reduced-motion`.
- `noindex` while in demo; LocalBusiness/AutoRepair JSON-LD with aggregateRating;
  absolute og:image for iMessage/SMS link previews.

## Images (Unsplash — all globally unique across the demo portfolio)

| Use | Unsplash photo ID |
| --- | --- |
| Hero (tools on shop wall) | `photo-1761074342668-c38fc2e62e67` |
| Overnight story (battery/jumper cables) | `photo-1597766321604-9de3ff9e93e2` |
| Tires feature (tread / tire stack) | `photo-1578844251758-2f71da64c96f` |
| *(Available, not currently placed — hands on carburetor)* | `photo-1661745797378-7b204b476303` |

Real photos of the shop should be swapped in after the sale. Reviewer photos are never used.

## Contact facts used (nothing invented)

- Business name, address, phone, and 4.6★ / 100-review rating are the only hard facts.
- **No** invented hours (site says "Call or text to check availability"), emails,
  license numbers, founding year, certifications, or 24/7 claims.
- CTAs are `tel:+17277348488` and `sms:+17277348488` (E.164). No contact form.

## Domain

`patsautoservices.com` — **exact-match, available (~$11)**. Strong recommendation to
register it and point it at this site after the sale.

## Deploy notes

Not deployed / not committed yet. When it goes live: remove the `noindex` meta (see the
`<!-- DEMO -->` comment), swap in real shop photos, register the domain, and point it here.

---
Website by [Wilson Innovations](https://wilsoninnovations.net).
