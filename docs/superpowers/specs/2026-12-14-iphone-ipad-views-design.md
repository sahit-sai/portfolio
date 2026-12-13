# iPhone and iPad views: design

Approved 2026-12-14 from the mockup (`mockups/index.html` in the session folder).

## Intent
On a phone the site should feel like holding an iPhone; on a tablet, like an iPad home screen. Today phones get a partial iOS look and tablets get the Mac desktop squeezed into portrait. Desktop and laptop stay exactly as they are.

## Goals
- **iPhone (≤ 760px):** status bar (live time, signal, Wi‑Fi, battery), Dynamic Island, page dots, home bar, red "1" badge on Mail. Icon rows: Work, About, CV, LinkedIn beside the clock; Photoshop, Premiere, Book a call, Settings under Featured work.
- **iPhone apps:** dark status bar on white, large title, brand filter chips in Work, and a tab bar (Work, About, CV, Contact) at the bottom.
- **iPad (761–1199px):** status bar with time and date, larger profile widget (with rows), three-city clock widget with pitch, Featured work showing all seven brands with names, 6‑column icon grid, floating dock with Photos, Notes, Mail, Instagram | Photoshop, Premiere.
- **iPad apps:** open full screen; Work has a sidebar (All work + seven brands with counts) and a 3‑column grid; Notes uses its existing sidebar layout; ✕ / home bar closes.

## Non-goals
- No drawn device bezel on the real site.
- No change to the desktop (≥ 1200px) Mac experience.
- No content removed; no new content beyond the Mail badge.

## Constraints
- Single static `index.html`, no build step; extend the existing `@media` blocks and window manager.
- Respect `prefers-reduced-motion` and safe-area insets.

## Approaches
1. **Extend the existing CSS breakpoints and window manager (chosen).** Add iOS chrome elements once in the HTML, hidden on desktop; widen the phone rules into a tablet range. Smallest change, reuses everything.
2. Separate mobile/tablet page. Duplicates content and JS; rejected.
3. Device-frame showcase on desktop. Not what was asked; rejected.

## Left to the builder
Exact spacing, how the status bar colour switches between home (light text) and apps (dark text), the touch swipe on the home bar, the tablet tab-bar question (iPad uses the sidebar instead).
