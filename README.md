# RIA Prime Palette

The Angular UI design system for **RIA Advisory** products. Prime Palette V2.0 is the internal component library that powers RIA's enterprise data & reporting applications (MC Billing, reports, SQL Runner, user management, etc.). It is a traditional enterprise-SaaS system: dense, neutral, information-first, with a deep navy primary that reads as trustworthy and institutional.

---

## Sources

This design system was extracted from:

- **Figma file**: _Prime Pallete 2.0.fig_ — a 66-page library containing all foundations (colors, typography, spacing, border-radius, elevation), 60+ component pages (buttons, tables, navigation, modals, forms, etc.), a sample dashboard layout, and a full set of Tabler-style icons.
- **Products represented**: RIA product surfaces referenced in the Figma (the `sample-Layout` frame shows an `MC Billing` shell with a left nav for Home / Project / Reports / SQL Runner / User List / User Roles and a footer `Copyright © 2026 RIA Advisory`). The library is product-agnostic — it serves all RIA Angular apps.
- **No codebase was attached.** Components are reconstructed from Figma pseudocode, not from the Angular source. Values (colors, sizes, spacing) are faithful; exact behavior (focus order, ARIA, animation curves) is inferred.

---

## Index

| File / folder | What's in it |
|---|---|
| `README.md` | This file — brand context, content & visual foundations, iconography |
| `SKILL.md` | Agent-skill entrypoint. Describes how to invoke this system |
| `colors_and_type.css` | All design tokens (colors, type scale, spacing, radius, elevation) as CSS variables + base typography rules |
| `fonts/` | Lato (webfont) and Roboto Mono (code font) |
| `assets/` | Logo marks, brand illustration placeholders |
| `preview/` | Small HTML specimens that populate the Design System tab — color swatches, type specimens, spacing, buttons, form controls, etc. |
| `ui_kits/prime-dashboard/` | Pixel-faithful recreation of the enterprise dashboard shell (top-bar + left-nav + content area). Use as a starting point for any RIA Angular product mock. |

---

## Brand at a glance

RIA Prime Palette is **navy-forward, neutral-heavy, data-dense**. It reads as the UI for a serious enterprise tool — think Salesforce, Workday, Oracle Cloud — not a consumer app.

- **Primary**: `#143362` (Prime Navy) — all primary CTAs, active nav, brand moments
- **Accent**: `#005EEA` (Bright Blue) — links, info states, focus rings
- **Danger**: `#D1242F` (used on destructive CTAs, error banners) — also a brand-level accent for the RIA "dot"
- **Success**: `#1A7F37`
- **Warning**: `#A06C00`
- **Neutrals**: 9-step grey scale from `#FAFAFA` → `#2B2C2D`
- **Type**: Lato (regular / medium / semibold / bold) for all UI; Roboto Mono for code
- **Radius**: conservative — 4 / 8 / 12 / 16 / 20 / pill. Most components use 4px or 8px.
- **Elevation**: four levels, very soft — shadows are subtle (`rgba(0,0,0,0.04–0.1)`), never dramatic

---

## Content Fundamentals

Copywriting in Prime Palette is **terse, system-voiced, and neutral**. It is written for people doing their jobs, not being delighted.

- **Voice**: third-person / imperative. "Select a project", "Add user", "Generate report". No "you" unless necessary, no "we", no "Let's…".
- **Casing**: **Title Case for all UI labels, headings, column headers, nav items, button labels, modal titles, section titles.** Every content-word capitalized — this is the single most distinctive copy rule. Examples from the Figma: "User List", "User Roles", "SQL Runner", "Billing Account", "Primary Blues", "Border Radius", "Frame Header".
  - Sentence case is reserved for long-form body copy (descriptions, help text, paragraphs).
  - Example: title **"Primitive Colors"** is followed by the sentence-case description "Primitive colors are the base colors of the system. They are raw values…"
- **Tone**: matter-of-fact, descriptive. Describe what a thing is, not why it matters.
- **Buttons**: verb-led, short. "Save", "Cancel", "Add", "Delete", "Generate", "Run Query", "Export".
- **Empty / error states**: direct, no apology. "No results found.", "Select a project to continue."
- **Numbers & data**: show raw values. Counters use 2-digit padding ("01", "02") when tight — seen in the button counter badge.
- **Emoji**: **never**. Emoji are not part of the Prime Palette vocabulary. All iconography is line-style SVG.
- **Exclamation marks**: avoid. The system is calm.
- **Product names** are Title Case with no stylization: `MC Billing`, `SQL Runner`, `Prime Palette`.
- **Legal / footer**: `Copyright © YYYY RIA Advisory. Terms of Service | Privacy Policy` — note the pipe separator, no bullets.

**Example strings (extracted from the Figma):**
- Heading: "Typography"
- Description: "Base Font and reusable text styles for our system."
- Heading: "Spacing Scale"
- Description: "Base units that define spacing values in layouts."
- Heading: "Border Radius"
- Description: "Defines the corner roundness to be used across components."
- Heading: "Elevation"
- Description: "Defines the depth and shadow levels to be used across components."

---

## Visual Foundations

### Colors
Navy primary (`#143362`) is the anchor of the system. It sits on top of a generous neutral greyscale (9 steps), with a small set of semantic accents. There's a second bright-blue (`#005EEA`) used specifically for links and informational moments — it is NOT interchangeable with the navy. The deep-red brand accent (`#D1242F`) doubles as danger; the brand intentionally lets a warning color do that double duty.

Backgrounds are almost always **flat white (`#FFFFFF`) or near-white (`#FAFAFA`)**. Page shells are `#FAFAFA`, content cards are `#FFFFFF`. There are **no gradients, no glass, no tinted backgrounds** in production surfaces. Section wrappers in the documentation pages use pure white cards on a pale bluish-grey `#E3E7EC` canvas.

### Typography
Lato is the single UI typeface. It has a friendly humanist warmth that softens the navy/grey palette without feeling casual. The scale is a tight 7-step set (12 / 13 / 14 / 16 / 20 / 24 / 36 / 48). Body default is **14px / 20px line-height**. Weights used: Regular (400), Medium (500), SemiBold (600), Bold (700). Roboto Mono is used for code and monospaced data cells.

### Spacing
4-based scale: **4, 6, 8, 12, 16, 24, 32, 40, 48, 64**. Most component internal padding is 8 or 12. Section gaps are 24, 32, 40. Page padding is 40.

### Borders & corners
Corners are **restrained**: 4, 8, 12, 16, 20, and pill (9999). Buttons, inputs, chips, badges → **4px**. Cards, modals, containers → **8px** or **12px**. Documentation sheets → **32px** (oversized, specific to documentation pages — do not reuse in product). Avatar and some status dots → pill.

Borders are 1px solid, almost always in the neutral grey `#E1E2E3` or `#CDD0D5`. Focus rings are a 2–3px `#005EEA` ring at 25% opacity.

### Elevation
Four steps, all very soft:
- **S**: `0 2px 4px rgba(0,0,0,0.10)` — buttons, chips
- **M**: `0 4px 8px rgba(0,0,0,0.08)` — dropdowns, popovers
- **L**: `0 8px 20px rgba(0,0,0,0.08)` — modals
- **XL**: `0 16px 32px -4px rgba(0,0,0,0.06)` — documentation sheets
Shadows never go opaque; they never use color tints.

### Backgrounds & imagery
The system is **image-light by design**. No hero photography, no illustrations, no patterns, no textures. The only "imagery" is:
- the RIA wordmark (in the top-bar),
- Tabler-style line icons,
- data visualization (charts, tables) — the actual content.
Any decorative imagery in a marketing or onboarding surface should be avoided; if needed, use flat line illustration in the navy/neutral palette, never photos.

### Animation
Subtle and fast. Fade + small offset (4px) at ~150ms, `ease-out`. Hover transitions are 100ms. No bounces, no springs, no parallax. Modals fade in with a 4px rise. Skeletons pulse at 1.2s. **No scroll-linked motion.**

### Hover / press / focus states
- **Hover** on filled buttons: darken primary by ~6% (navy → `#0E2750`). On ghost/secondary: neutral background fill `#F1F1F1`.
- **Press**: darken further (navy → `#0B2046`) or 2% inset overlay. **No shrinking / scale transforms.**
- **Focus**: 2–3px ring of `rgba(0, 94, 234, 0.25)` offset 2px. Always visible on keyboard focus.
- **Disabled**: 40% opacity, `cursor: not-allowed`, no color change.

### Transparency & blur
Used rarely. White overlays for scrims (`rgba(255,255,255,0.8)` over modal backdrops). **No backdrop-filter blur** in production — modals sit on a flat `rgba(20,51,98,0.4)` navy scrim. Transparency is for state (hover overlay `rgba(255,255,255,0.1)` on primary buttons), not decoration.

### Cards
A card is: white background, `border: 1px solid #E1E2E3`, `border-radius: 8px`, **no shadow by default**. Elevated cards (dropdowns, modals) add shadow-M. Cards do NOT use coloured left-border accent stripes. Cards do NOT use gradient backgrounds. Internal padding is typically 24px.

### Layout rules
- Top bar is a fixed 70px. Left nav is a fixed 64px (collapsed) or 240px (expanded).
- Content area has 40px page padding.
- Footer is 48px, always visible at the bottom with the RIA copyright line.
- Max content width inside dashboards: unconstrained (full-bleed) — this is an enterprise data tool.
- Tables go edge-to-edge inside their card.

### What to AVOID (brand anti-patterns)
- Purple/blue gradient backgrounds
- Emoji in UI
- Rounded "soft" cards (radius > 16)
- Left-border-only coloured accent cards
- Hand-drawn illustrations, isometrics, 3D renders
- Dark mode (not defined in this system)
- Glassmorphism, backdrop-blur, neon glows
- Inter / Roboto / system-ui as UI font — it's Lato

---

## Iconography

**All icons are [Tabler Icons](https://tabler.io/icons) line style, 24×24, 1.5–2px stroke, black (`#2B2C2D`) by default.** The Figma page `/Icons` contains a handpicked subset named with the exact Tabler names (`AerialLift`, `Butterfly`, `CloudBolt`, `Alpha`, `Aperture`, `GenderAgender`, `ZodiacAquarius`, `HandClick`, `GitBranchDeleted`, etc. — these are all Tabler icon IDs). The most-used primitive component in the whole file is a `circle` (3,205 usages), used as a decorative bullet / avatar placeholder / icon-slot filler.

**Delivery**: In production, Tabler Icons is imported via the `@tabler/icons-angular` package. For design artifacts in this project, we load Tabler via CDN:

```html
<script src="https://unpkg.com/@tabler/icons@3.17.0/dist/umd/tabler-icons.min.js"></script>
```

Or reference individual SVGs from the Tabler CDN:
```
https://cdn.jsdelivr.net/npm/@tabler/icons@3.17.0/icons/outline/{icon-name}.svg
```

### Icon rules
- **Stroke** style only. No filled / duotone icons. Stroke weight 1.5px (at 24px render size).
- **Colors**: `#2B2C2D` on white; `#FFFFFF` on navy/primary fills; `#005EEA` for active/selected nav; `#D1242F` for destructive.
- **Sizes**: 16 (in buttons, tight chips), 20 (inline text), 24 (default UI icon, nav items), 32 (large empty states).
- **Alignment**: icons in buttons sit with 8px gap to the label, centered vertically.
- **Never** use emoji or unicode symbols as icons. Never use filled/solid icon sets (Material Symbols filled, Font Awesome solid). Never use multicolor / gradient icons.

### Substitutions flagged
- The RIA corporate logo/wordmark is **not included in the Figma file** — the logo slot is a 142×36 transparent PNG placeholder. We ship a typographic `RIA` wordmark (Lato Bold, navy) with a red accent dot as a stand-in. **Please provide the real RIA Advisory logo SVG** and we'll drop it in.

---

## Font substitutions

Lato and Roboto Mono are both on Google Fonts; we load them from there. No substitution flag needed — these ARE the brand fonts.

- Lato: https://fonts.google.com/specimen/Lato (400 / 500 / 700 / 900)
- Roboto Mono: https://fonts.google.com/specimen/Roboto+Mono

If local font files are preferred over Google Fonts, drop `.woff2` files into `fonts/` and the `@font-face` declarations in `colors_and_type.css` will pick them up.
