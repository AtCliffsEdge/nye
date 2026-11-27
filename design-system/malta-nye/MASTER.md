# Design System Master — Valletta Midnight Atlas

> **Product:** Malta Direct · Thu 31 Dec 2026 NYE Departure & 1-Hour European Rail Atlas  
> **Workflow:** 5-Step Stacked UI Design Process (Design System → Visual Plan & Application → Critique & Polish → Usability/Accessibility Audit → Real Browser Verification)

---

## 1. Visual Concept & Personality
- **Theme Name:** *Valletta Midnight Atlas*
- **Mood:** Crisp, confident, warm editorial travel — inspired by classic Mediterranean boarding passes, luxury brass-accented railway timetables, and bespoke architectural atlas plates.
- **Shift from Previous Look:** Moves away from generic floaty dark-glass AI gradients (`rgba(...)` haze + oversized `22px` corners + washed-out grey labels) toward crisp architectural hairline borders, deep solid slate surfaces with subtle limestone grain, high-contrast warm brass accents, and unmistakable emerald rail cues.

---

## 2. Color Palette & Contrast Targets

| Token Role | Name | Hex Code | Usage | Contrast vs `#0B101B` |
| --- | --- | --- | --- | --- |
| Page Canvas | **Canvas Obsidian** | `#0B101B` | Global background, drawer canvas | — |
| Card / Panel | **Slate Card Surface** | `#121A2A` | Destination cards, map frame, modal panels | — |
| Active / Elevated | **Elevated Slate** | `#182236` | Hover cards, filter dock surface, radio rows | — |
| Hairline Rule | **Structural Border** | `#243047` | Dividers, card outlines, input borders | — |
| Active Border | **Highlight Border** | `#364663` | Hover/focused interactive outlines | — |
| Primary Text | **Valletta Limestone** | `#F4EFE6` | Headlines, city titles, primary values | **~15.8 : 1** |
| Secondary Text | **Harbor Mist** | `#B8C2D6` | Country labels, subtitles, summary text | **~9.7 : 1** |
| Captions / Meta | **Caption Silver** | `#9BA8C0` | Field labels, airline policies, minor hints | **~6.8 : 1** |
| Primary Accent | **Champagne Brass** | `#E4B45E` | Active pills, CTAs, highlights, origin beacon | **~9.2 : 1** |
| Bright Accent | **Gilded Gold** | `#F5D28C` | Price figures, IATA badges, selected labels | **~12.1 : 1** |
| Brass Button Ink | **Obsidian Ink** | `#0B101B` | Text placed directly on Champagne Brass fills | **~10.6 : 1** vs `#E4B45E` |
| Train Route Accent | **Rail Emerald** | `#3EC9A7` | ≤ 1h rail spurs, train nodes, rail badges & filter | **~8.7 : 1** |
| Morning Slot | **Sunrise Apricot** | `#F2A365` | 06:00–11:59 departure arcs & kickers | **~8.2 : 1** |
| Afternoon Slot | **Aegean Cyan** | `#58C4DD` | 12:00–17:59 departure arcs & kickers | **~9.5 : 1** |
| Evening Slot | **Evening Champagne** | `#E4B45E` | 18:00–22:55 departure arcs & kickers | **~9.2 : 1** |

> **Accessibility Guardrail:** Every body text, metadata caption, and control label meets WCAG AA (`>= 4.5:1`). No washed-out low-contrast greys below `#9BA8C0` on dark surfaces.

---

## 3. Typography & Readable Numbers

| Role | Web Typeface (`index.html`) | Safe Artifact Stack (`malta-nye-flights.html`) | Weights & Rules |
| --- | --- | --- | --- |
| **Display / Cities** | `Fraunces` (optical editorial serif) | `Georgia, 'Times New Roman', serif` | `600–700`, normal tight letter-spacing (`-0.015em`); sturdier stroke weight than thin serif fonts |
| **Body & Controls** | `Plus Jakarta Sans` | `system-ui, -apple-system, 'Segoe UI', sans-serif` | `400–600`, minimum `12px` everywhere, `14–16px` body copy |
| **Times, Codes & Prices** | `JetBrains Mono` | `ui-monospace, Consolas, monospace` | `500–600` with `font-variant-numeric: tabular-nums` so departure times (`07:10`, `14:25`), flight numbers, and `€` prices align in straight vertical columns |

---

## 4. Spacing Scale, Radii & Motion

- **Spacing Scale:** Strict multiples of 4 (`4px`, `8px`, `12px`, `16px`, `24px`, `32px`, `48px`, `64px`).
- **Architectural Radii (less bubbly, more structured):**
  - Small pills / segmented buttons: `8px`
  - Inputs, rail callouts, inner boxes: `12px`
  - Destination cards, map frame, sticky dock, drawer panels: `16px`
- **Touch Ergonomics:** Interactive buttons, tabs, and filter controls have minimum `44px` tap height on touch / mobile viewports (`<= 680px`).
- **Motion Discipline:** Fast, purposeful `150ms–200ms` transitions (`cubic-bezier(0.22, 1, 0.36, 1)`); live radar arcs pause cleanly when `prefers-reduced-motion: reduce` is enabled.

---

## 5. Component Blueprints

1. **Topbar:** Clean single-row header on `#0B101B` with hairline `#243047` bottom rule, crisp brass compass crest, live `89 Flights · 60 Airports + 30 Rail Cities (≤1h)` status pill, NYE countdown, and `★ Shortlist` trigger.
2. **Hero & Flight Atlas Grid:** Left column holds headline, concise value proposition, 4-period sky selector (`All Day | Morning | Afternoon | Evening`), and scannable explore chips (`3-Night NYE Bundle`, `Flight + Train ≤ 1h`, `Under 2h Hop`, `NYE Fireworks Icons`, `KM Malta`, `Warm & Med`, `Base < €95`). Right column frames the `920×590` Europe/Med SVG map inside a `#121A2A` plate with `#243047` hairline border, interactive hover tooltip, and emerald rail spurs.
3. **Compact Sticky Trip Bar (No Towering 3-Row Stack):**
   - Centered cleanly inside the container (`margin: 12px auto 28px`).
   - Organized cleanly into 2 balanced rows on desktop (Stay length + Luggage + Mode/Time on compact segmented groups; Search + Region + Sort alongside), and unpinned (`position: static`) or cleanly collapsible on mobile (`<= 680px`) so filters never hog the phone screen.
4. **Boarding-Pass Destination Cards:**
   - Crisp `#121A2A` card with `1px solid #243047` border (`#E4B45E` / `#3EC9A7` border highlight on hover).
   - 16:9 / 172px Nano Banana Pro illustration header with bottom scrim for legible limestone `#F4EFE6` city name + tabular duration badge.
   - Distinct top-left route tag: Brass/Obsidian IATA tag for direct airports vs. Emerald (`#3EC9A7`) `🚆 HUB + XXm` badge for train cities.
   - Body with tabular departure time rows (`07:45 · FR1234 · Ryanair · +€21`), clear operator line for train destinations, and prominent footer price + `Plan Trip →` CTA.
5. **Slide-Over Trip Builder Drawer & Shortlist Modal:**
   - Structured 4-step itinerary builder: (1) Outbound 31 Dec Flight, (2) Luggage Tier, (3) Hotel Tier & Stay Nights (`0N–7N` stepper), (4) Car Rental (`1D–7D` stepper), plus dedicated Rail Emerald transfer box for `<= 1h` train cities, itemized EUR receipt, and deep booking links (Google Flights, Trainline, Booking, Kayak).

---

## 6. Anti-Patterns Ruled Out
- **NO** generic purple/magenta AI gradients or multi-layer neon blobs washing out content.
- **NO** blurry low-contrast translucent overlays where card borders disappear.
- **NO** text smaller than `12px` anywhere in the interface (including map legends, price sublabels, or drawer hints).
- **NO** low-contrast dark-on-dark labels (`#7f8ca6` replaced with `#9BA8C0` / `#B8C2D6`).
- **NO** uneven column jitter on numbers — tabular monospace numbers enforced everywhere.
- **NO** horizontal overflow or cramped un-tappable buttons on `390px` phone screens.
- **PRESERVE 100% DATA INTEGRITY:** Keep all `89` verified 31 Dec direct flights (`40` morning / `33` afternoon / `16` evening), `60` destination airports across `25` countries and `15` airlines, `30` ≤1h train destinations (`90` total options), `13` embedded Nano Banana Pro artworks, the `3N (NYE)` stay configurator, and all filter/shortlist features intact across both `index.html` and `malta-nye-flights.html`.
