# Qawam-Studio Deployment & Polish Pass Handoff

Qawam-Studio is live on GitHub Pages with three distinct commerce worlds (`RAWNAQ`, `MIQYAS`, `MADAR`), verified against `impeccable detect` (`0` findings) and Playwright E2E (`100% PASS`).

## 1. Repository & Live Deployment

- **GitHub Repository:** `https://github.com/Eng-Saeed-Ali/Qawam-Studio`
- **Live Demo (GitHub Pages):** `https://eng-saeed-ali.github.io/Qawam-Studio/`
- **Core Tracked Files:** `index.html`, `styles.css`, `app.js`, `assets/images/*.jpg` (14 images), `design-system/qawam-studio/MASTER.md`, `verify_qawam.py`, `README.md`, `LICENSE`, `HANDOFF.md`, `.gitignore`.

## 2. Stage 2 Surgical Visual, RTL Micro-Craft & Copy Polish Pass

- **2+1 Focal Dominance (Squint Test):** Quieted `.vertical-tab.is-active` (surface + `2px` accent bar), `.cat-pill.is-active` (monochrome ink on light worlds; bordered tint on `MIQYAS`), and `.cart-badge` so the Hero/Workbench CTA stands as the single focal anchor under `blur(8px)`.
- **Arabic RTL Typography & Bidi Precision:** Enforced `letter-spacing: 0` on all Arabic headings and captions (`0` bad-tracking elements across all 3 worlds), raised Arabic `h1` `line-height` to `1.26–1.30`, and isolated `dir="ltr"` numerals from RTL Arabic units (`ر.س`, `لوح`, `قطعة`, `+5 جملة`) with `align-items: baseline` and a `12px` unit floor.
- **1-Row Catalog Toolbars & Card Restraint:** Fixed `.catalog-controls` to a crisp single desktop row in `MIQYAS` and `MADAR`; trimmed cards from 3 buttons to 2 clean actions (`Primary + Secondary`) and surfaced Quick View via a hover/focus photo badge (`opacity: 0.92` on touch/`data-view="mobile"`).
- **RAWNAQ Warm Alabaster, Layered Shadows & Mobile Fixes:** Shifted `RAWNAQ` neutrals to warm alabaster/stone (`#FAF8F5` / `#F1ECE4` / `#E5DDD2`), added 2-layer shadows with `@media (hover: hover)` guards and `::after` 60fps card hover shadows, fixed `.madar-blueprint-bay` to `100%` width on mobile, and applied `order: -1` on `.miqyas-inspection-bay` so mobile simulator opens directly on the live glowing signage canvas.
- **Composed Hero Fold & 60fps Transitions:** Added single-screen desktop hero framing (`clamp(680px, calc(100svh - 80px), 820px)`) with 3-fact proof strips on `RAWNAQ` & `MADAR`, tightened `MIQYAS` topband so Pre-Flight controls fit cleanly inside `1440×900`, and added `@starting-style` + `transition-behavior: allow-discrete` transitions on drawers, modals, and toasts.
- **Empty Cart Recovery & Proforma Quote Polish:** Added empty-cart recovery CTA (`تصفّح المختارات`), disabled Quote/Clear when cart is empty, separated destructive `تفريغ السلة` into a ghost-danger footer row, localized clipboard quote export with `تم النسخ ✓` state + one-click Quote Ref copy, purged all AR English leaks (`مختبر التسعير`, `فحص ما قبل الطباعة`, `+12 ر.س`, `300 DPI مثالي`, `رَوْنَق/مِقْيَاس/مَدَار`), and stripped input borders inside `@media print`.

## 3. Verification Telemetry

- **Tier 1 (`impeccable detect --json`):** `0` primary findings across Desktop (`1440×900`) and Mobile (`390×844`) for `rawnaq`, `miqyas`, and `madar`; WCAG AA contrast `>= 5.94:1` on all primary CTAs (`RAWNAQ 6.61:1`, `MIQYAS 7.08:1`, `MADAR 5.94:1`).
- **Tier 2 (`python verify_qawam.py`):** `PASS` (`imgRawnaq: 6`, `imgMiqyas: 5`, `imgMadar: 9`), `quoteRows: 4`, `0` console/page/network errors, `0` desktop/mobile overflow, Arabic `letter-spacing: 0` and empty-cart guard assertions passing, and visual `blur(8px)` + desktop/mobile screenshot parity confirmed.

## 4. Mostaql 5-Shot Portfolio Gallery (`mostaql_gallery/`, local/gitignored)

- `01_cover_miqyas_studio.png`, `02_miqyas_production_ledger.png`, `03_rawnaq_luxury_atelier.png`, `04_madar_hardware_and_invoice.png`, `05_mobile_app_simulator.png`.
