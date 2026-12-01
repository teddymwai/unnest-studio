# Unnest Studio UI Mantra & Design System

This directory houses the foundational design principles, component specifications, brand palette guidelines, and iconography standards for **Unnest Studio** (`flatJSON2csv`), aligned with the **TedCraft** luxury dual-mode design system.

---

## 1. Pillars of the UI Mantra

1. **[01. Brand Identity & Palette](01-brand-identity-and-palette.md)**
   - **Dark Default (Deep Obsidian & Brushed Champagne Gold):** `#0c0c0e` canvas, `#151518` cards, `#d4a853` accent, `#efe9de` primary text.
   - **Light Reading Mode (Warm Ivory Parchment & Deep Bronze-Gold):** `#f8f6f1` canvas, `#fdfbf7` cards, `#8c6218` accent, `#1f1b16` primary text.
   - **Typography:** `Newsreader` (display serif), `Instrument Sans` (UI & prose), `JetBrains Mono` (`tabular-nums` telemetry, JSON/CSV, and code).
   - **Product Name:** **`Unnest Studio`** | **Attribution:** *Ted Mwai · TedCraft, a publication of Edulis Secure Systems Hub Limited* (`DOSSIER-US // ESSH`).

2. **[02. Iconography & Zero Emojis](02-iconography-and-zero-emojis.md)**
   - Strict **ZERO EMOJIS** policy across all UI elements, labels, buttons, cards, and headers.
   - **Edulis Signet** SVG mark in header and footer + **Google Fonts Material Symbols Outlined** (`15px–20px` optical sizing).

3. **[03. UI Unslop Methodology](03-ui-unslop-methodology.md)**
   - Quiet Chrome: Navbars, sidebars, cards, and table borders remain calm and understated (`1px` hairlines at `8–9%` opacity).
   - One Bright Element: Reserve Champagne Gold / Bronze-Gold prominence for the primary focal action or telemetry metric.
   - Strict 4px Grid: All spacing, paddings, margins, gaps, and line heights follow multiples of 4 (`4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `48px`).
   - Ban on AI-slop tells: No purple gradients, glowing borders, glossy blobs, or pulsing elements.

4. **[04. Apple HIG Component Foundation](04-apple-hig-components/buttons.md)**
   - Component geometry: **Capsule** (`border-radius: 9999px`) for standalone actions, filter pills, and action rows.
   - Ergonomics: Mandatory minimum interactive hit region of **`44x44 px`** (using `::after` targets).
   - Tactile feedback: Mandatory press state (`transform: scale(0.975)` on `:active`).
