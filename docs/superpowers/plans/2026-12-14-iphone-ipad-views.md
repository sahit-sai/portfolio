# iPhone and iPad Views Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make phones (≤ 760px) look like an iPhone and tablets (761–1199px) look like an iPad, leaving desktop (≥ 1200px) unchanged.

**Architecture:** Everything stays in `index.html`. The two existing `@media (max-width:760px)` blocks become the shared "touch" layout at `max-width:1199px`. A new phone-only block holds iPhone specifics, and a new `761–1199px` block holds iPad overrides. A single JS helper `isTouch()` replaces the scattered `innerWidth <= 760` checks.

**Tech Stack:** Static HTML/CSS/vanilla JS, no build step. Verified in the browser pane at 375×812, 768×1024, 1024×768 and 1280×800.

**Spec:** `docs/superpowers/specs/2026-12-14-iphone-ipad-views-design.md`

## Global Constraints
- Breakpoints: phone `max-width:760px`; tablet `min-width:761px and max-width:1199px`; desktop `min-width:1200px` untouched.
- Respect `prefers-reduced-motion` and `env(safe-area-inset-*)`.
- No content removed; the Mail badge reads "1".

## Review Focus
- Rotating an iPad (1024×768 landscape) must still fit the home screen without overlapping the dock.
- Opening the Mail dialog from the iPhone tab bar must keep the tab bar usable after it closes.
- Status bar text must stay readable on every wallpaper (Studio, Night, Minimal, Signal) and in Light/Dark.
- Resizing a desktop window down through 1199px must not leave dragged widgets stuck at desktop positions.
- Opening and closing apps quickly must leave the status bar and tab bar in the right state (`app-open` class in sync).

---

### Task 1: Shared touch layout up to 1199px
**Files:** Modify `index.html` (the two mobile `@media` blocks, the script's width checks, `about.titleFor`).
**Interfaces:** Produces `const TOUCH_MAX = 1199` and `isTouch(): boolean`; adds `body.app-open` (a non-dialog window is open), set in `syncDock()`.
- [ ] Change both `@media (max-width:760px)` blocks to `max-width:1199px`, moving phone-only sizing into a new `max-width:760px` block.
- [ ] Replace every `innerWidth <= 760` and the `matchMedia('(max-width:760px)')` in `about.titleFor` with `isTouch()`.
- [ ] Verify: at 768×1024 there's no menu bar, desk icons or Mac windows; apps open full screen. At 1280×800, desktop looks the same as before.

### Task 2: iOS chrome
**Files:** Modify `index.html` (markup after `.wall`, the dock Mail item, CSS, a small script block).
**Interfaces:** Consumes `isTouch()` and `body.app-open`. Produces the elements `.ios-status` (with `#iosTime` and `#iosDate`), `.island`, `.pagedots`, `.homebar` and `.tabbar`.
- [ ] Status bar shows the visitor's live time, plus the date on iPad. It has white text on the home screen and dark text when `body.app-open` is set. It's hidden on desktop.
- [ ] Dynamic Island and the phone home layout (Ps, Pr, Book a call, Settings row under Featured work), the page dots, and the home bar. Tapping the home bar or swiping up on it closes the top window.
- [ ] Mail dock badge "1" on touch only.
- [ ] iPhone tab bar (Work, About, CV, Contact) shows only when `body.app-open` is set, highlights the active app, and Contact opens the Mail dialog.
- [ ] Verify at 375×812 against the mockup.

### Task 3: iPad layout
**Files:** Modify `index.html` (new `@media (min-width:761px) and (max-width:1199px)` block).
- [ ] Home: 6-column grid; profile spans 3 columns with its rows shown; clock spans 3 columns with three cities and the pitch; Featured spans all 6 with seven brands and their names; 76px icons; a centred floating dock with the Ps/Pr divider.
- [ ] Apps: Finder, Photos and Notes keep their sidebar (about 300px) next to a 3-column grid; the back control reads ✕.
- [ ] Verify at 768×1024 and 1024×768.

### Task 4: Full check
- [ ] Recheck every app at phone, tablet portrait, tablet landscape and desktop sizes; no console errors.
