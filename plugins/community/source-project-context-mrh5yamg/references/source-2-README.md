# pf-frontend Design System

Reusable Open Design design-system package extracted from **OEF (`pf-frontend`)**. Every token is extracted verbatim from `pf-frontend/styles.css` — not invented. See `context/provenance.md`.

## Product Overview

This package **provides** the design system of **OEF (`pf-frontend`)**, a Vietnamese **personal-finance web app** — the source product it is lifted from. It **includes** tokens, component contracts, focused preview cards, and an applied UI kit, and is **built** entirely from values extracted verbatim from the source.

- **Primary surfaces:** portfolio overview / dashboard, holdings, goals (projected vs actual), market data (VN-Index, P/E, P/B, TCCA, funds, gold).
- **Core capabilities:** net-worth tracking, allocation breakdown, goal progress, dense holdings tables, market metrics.
- **Stack:** React 19 · TypeScript · Vite 7 · Tailwind v4 (`@theme`) · TanStack Query v5 · shadcn/ui. Class-based dark mode; linked source dir `/Users/huyenpm/chitq/codes/oef-king/pf-frontend`.
- **Visual character:** quiet, data-forward, trustworthy. Slate canvas, rationed emerald accent, IBM Plex Mono numbers, Inter UI, pill buttons, hairline structure. Two themes (`emerald` default, `flexoki` alt), full light/dark parity.

## Source & context references

- `context/source-context.md` — how this workspace was created from the source project.
- `context/provenance.md` — where every token came from + fidelity notes.
- `brand-spec.md` — preserved verbatim source token tables.
- `index.html` — preserved full source styleguide render (the reference specimen).
- `DESIGN.md` — the authoritative spec.

## Package contents

```
DESIGN.md              Full spec — context, color, type, spacing, layout, components, motion, voice, anti-patterns
SKILL.md               Agent-facing usage skill (frontmatter + reuse sections)
colors_and_type.css    Reusable tokens: color (emerald + flexoki, light/dark), type, radius, spacing, shadow
README.md              This guide
index.html             Preserved source specimen (interactive styleguide, theme toggle)
brand-spec.md          Preserved source brand spec (verbatim token tables)

assets/                Brand assets — logo mark (₫ SVG) + favicon
context/               source-context.md · provenance.md
preview/               Focused review cards (below)
ui_kits/app/           Applied interface kit (dashboard shell + component gallery + README)
```

### Preserved assets / fonts / build

- **Preserved brand assets** — `assets/logo.svg` + `assets/favicon.svg` (the ₫ dong glyph on emerald, the only brand mark in the source).
- **fonts/** — none vendored. Inter + IBM Plex Mono load from Google Fonts / `@fontsource` in the source; no font binaries existed to preserve.
- **build/** — none. The source had no runtime icon binaries. Both gaps are documented in `context/provenance.md` rather than filled with guesses.

## Preview manifest

Each card loads the real `colors_and_type.css` tokens. Launcher: `preview/index.html`.

| Card | File | Inspects |
|---|---|---|
| Brand & core surfaces | `preview/colors-primary.html` | primary, background, card, muted, accent, border |
| Status & market series | `preview/colors-status.html` | success/warn/destructive, market-*, chart ramp |
| Typography specimens | `preview/typography-specimens.html` | Inter UI + IBM Plex Mono data scale |
| Spacing tokens | `preview/spacing-tokens.html` | 0.25rem step + named sidebar/input tokens |
| Radius & shadows | `preview/radius-shadows.html` | 0.5rem base, pill buttons, xs/md elevation |
| Buttons | `preview/components-buttons.html` | cva variants, sizes, states |
| Form controls | `preview/components-forms.html` | inputs, select, switch, check, badges |
| Cards & data-viz | `preview/components-cards.html` | stat tile, allocation donut, goal chart |
| Brand assets | `preview/brand-assets.html` | ₫ logo mark, favicon, lockup |
| Applied UI surface | `preview/applied-ui.html` | embeds the portfolio dashboard kit |

## ui_kits/app

Applied interface kit reflecting the OEF product — `ui_kits/app/index.html` (portfolio dashboard shell: sidebar + stat row + net-worth chart + allocation + holdings + goals + market) and `ui_kits/app/components.html` (in-context gallery). See `ui_kits/app/README.md`.

## Reuse workflow

1. Copy `colors_and_type.css` into your project and link it first.
2. Light emerald is on `:root`; add `class="dark"` on `<html>` for dark, `data-theme="flexoki"` for the alt palette.
3. Reference **semantic tokens only** (`var(--primary)`, never `#10b981`).
4. Numbers/money/tables → `.num` (mono, tabular). UI/prose → `.sans` (Inter).
5. Start OEF-style screens from `ui_kits/app/` instead of a blank page.
6. Read `DESIGN.md` §6 for component contracts and `SKILL.md` for build rules.

## Review workflow

1. Open `preview/index.html`, then walk the cards top to bottom (foundations → components → applied).
2. Toggle dark on each card to confirm light/dark parity.
3. Open `ui_kits/app/index.html` to check the applied surface.
4. Audit against `DESIGN.md` §9 anti-patterns; run `design-system-package-audit` for structural checks.

## First previews to inspect

`preview/index.html` → `preview/colors-primary.html`, `preview/typography-specimens.html`, then `ui_kits/app/index.html`.
