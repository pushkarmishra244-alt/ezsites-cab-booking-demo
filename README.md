# Ezsites Cab Booking Demo

Live: https://ezsites-cab-booking-demo.vercel.app/
Personalised example: https://ezsites-cab-booking-demo.vercel.app/?b=Deep%20Travels&c=Ambala&p=919915686778&s=Local%20Ambala%20cabs,outstation/intercity%20taxis

One demo link, personalised per prospect via URL params:
- `b` business name · `c` city · `p` WhatsApp phone (10-digit auto-prefixed 91) · `s` comma-separated services (max 4 chips)
- Booking form + call/WhatsApp CTAs deep-link to the prospect's own number with a prefilled trip message.
- Concept sample labelling top strip + footer; sample per-km fare board clearly labelled.

## Design plan (web_design skill, two-pass, remade 25 Dec 2026)
Direction: **Highway sign-board** — the hero is an Indian highway direction board: deep green panel, white inset border, bolt dots, giant city name, animated asphalt road with dashed centre line and a driving cab. Booking form is a trip ticket with a dashed stub that updates live (route/date/car/sample rate). Fleet as spec rows, fare board like a toll rate chart, routes marquee + tap-to-fill route buttons.

Tokens: Highway Green #0E4D3C · Deep Green #083528 · Sign White #F7F5EE · Signal Yellow #F5B301 · Asphalt #1E2426 · Reflector Orange #E85D26 · Mist #DCE8E2
Type: Oswald (display, road-sign condensed) + Public Sans (body)
Dials: variance 7 · motion 6 · density 5
Critique pass: removed generic navy/amber gradient + emoji icons (SVG line icons instead), no identical grey cards, boldness spent on the sign-board hero + road, quiet elsewhere. AA contrast, 44px+ targets, reduced-motion respected, mobile sticky Call/WhatsApp bar.

## v2 (25 Dec 2026 night, Pushkar: use images + green colour)
Direction: **Emerald journey** — rich green palette (Deep Emerald #052E22, Emerald #0B6B4F, Leaf #16A34A, Mint #DFF5E7, Lime #B7E33C, Paper #F4FAF5), Bricolage Grotesque + Public Sans, dials variance 7 / motion 6 / density 5.
Real Unsplash imagery (verified 200): full-bleed driver hero with emerald overlay, fleet image cards (sedan/SUV/premium interior/tempo bus) with sample rates, destination image cards (Agra Taj, Jaipur Hawa Mahal, Manali peaks, airport) tap-to-fill booking, highway photo services split, sunset-road final CTA. Booking card overlaps hero; green trip summary panel.
Critique: v1 sign-board had no imagery and read flat; v2 spends boldness on photo hero + destination cards, green carries every section. Params/WhatsApp/sample labels preserved.

---
Built by Ezsites — pushkar@ezsites.tech
