# 03. UI Unslop Methodology

Based on the **TedCraft** unslopping design architecture, every interface in **Unnest Studio** is designed with clear character, calm structure, and high legibility.

---

## 1. Core Principles

1. **Quiet Chrome:**
   - Navbars, sidebars, headers, cards, and borders stay calm and understated (`1px` hairlines at `8–9%` opacity). Chrome frames content without competing with it.
2. **One Bright Element:**
   - Each view highlights one deliberate focal point (the primary Champagne Gold / Bronze-Gold action or telemetry metric).
3. **Strict 4px Grid Rhythm:**
   - All spatial dimensions—paddings, margins, gaps, line heights, and icon sizes—follow multiples of 4 (`4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `48px`).
4. **Elimination of AI-Slop Tells:**
   - No purple, violet, or cyan glowing backgrounds.
   - No neon outer glow drop-shadows.
   - No gradient text or rainbow gradient fills.
   - No uppercase tracked shouting labels (use sentence-case labels).
   - No pulsing or bouncing dots/badges.

---

## 2. Nine-Pass Execution Order

1. **Spacing:** Align all padding, margins, and gaps to the `4px` grid.
2. **Color:** Ground the view in Deep Obsidian / Warm Ivory Parchment neutrals with Champagne Gold / Bronze-Gold focal accents.
3. **Icons:** Use the Edulis Signet SVG mark and Google Fonts Material Symbols Outlined; strictly zero emojis.
4. **Copy:** Eliminate hype and verbose phrasing; use crisp, sentence-case labels.
5. **Typography:** `Newsreader` display serif (`400–500`), `Instrument Sans` UI/prose (`400–500`), `JetBrains Mono` `tabular-nums` for figures and code.
6. **Layout:** Structure clear visual containers (`.mantra-card`) without excessive nesting.
7. **Details:** Add hairline borders, subtle pointer sheen, and `DOSSIER-US // ESSH` dossier index stamps.
8. **Visuals:** Clean telemetry meters, structured tables, and crisp indicators.
9. **Motion:** Restrained micro-transitions (`120ms–150ms` `cubic-bezier(0.22, 1, 0.36, 1)`); circular view transition on theme toggle; respect `prefers-reduced-motion`.
