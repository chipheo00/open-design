---
name: pf-frontend-design-system
description: Use when generating or reviewing web UI for OEF / pf-frontend or any finance-adjacent product that should match its visual language — slate canvas, rationed emerald brand, IBM Plex Mono numbers, Inter UI, pill buttons, hairline structure, full light/dark parity. Provides semantic tokens (emerald + flexoki themes), typography, spacing, component contracts, and anti-patterns.
user-invocable: true
---

# pf-frontend Design System — usage

Data-forward personal-finance web system extracted verbatim from `pf-frontend/styles.css`. Build like a serious money tool: quiet surfaces, numbers as the content, one rationed accent.

## What is inside

- `DESIGN.md` — authoritative spec (context, color, type, spacing, layout, components, motion, voice, anti-patterns).
- `colors_and_type.css` — reusable tokens: color (emerald + flexoki, light/dark), type, radius, spacing, shadow.
- `README.md` — product overview + package guide + preview manifest.
- `index.html` — preserved source styleguide specimen (the reference render).
- `brand-spec.md` — preserved verbatim source token tables.
- `assets/` — ₫ logo mark + favicon (the only source brand mark).
- `context/` — source context + provenance (where every token came from).
- `preview/` — focused review cards for colors, type, spacing, radius/shadow, components, brand assets, applied UI.
- `ui_kits/app/` — applied portfolio-dashboard kit + component gallery.

## Source context

Extracted from **OEF (`pf-frontend`)**, a Vietnamese personal-finance web app (React 19 · Tailwind v4 · shadcn/ui), source-of-truth `pf-frontend/styles.css`. Every value is verbatim — see `context/provenance.md`. Two themes ship: `emerald` (default) and `flexoki` (alt), both full light/dark parity.

## When to use

- Building or reviewing any OEF / pf-frontend web screen.
- Building a finance/dashboard/data-forward product that should read like a serious money tool.
- Auditing a PR for token, typography, or component-contract drift against this system.

## Design-system highlights

- Slate canvas + a single **rationed emerald** brand accent (CTA + active/focus only).
- **IBM Plex Mono for every number** (tabular), Inter for UI/prose; `<body>` defaults to mono.
- **Pill buttons** (999px), height 2.75rem; hairline borders over shadows (`xs`/`md` only).
- Finance-specific tokens: market series (`--market-*`) + 5-series categorical chart ramp + projected-vs-actual goal semantics.

## How to use

## Read first

1. `DESIGN.md` — the authoritative spec (all 9 sections).
2. `colors_and_type.css` — paste this into your first `<style>`/stylesheet; it defines every token.
3. `index.html` — preserved source specimen; the reference render.

## Binding the system

- Link/inline `colors_and_type.css`. Light **emerald** is on `:root`.
- Dark mode: `class="dark"` on `<html>`. Alt palette: `data-theme="flexoki"`.
- Load fonts: Inter 400/500/600/700 + IBM Plex Mono 400/500/600.

## Hard rules

- **Semantic tokens only.** Never a raw hue in a component — `var(--primary)`, not `#10b981` or `emerald-500`.
- **Mono for every number.** Money, deltas, table cells, captions → `font-mono` + `tabular-nums` (`.num`). Prose/UI/labels/buttons → Inter (`.sans`). `<body>` defaults to mono.
- **Pill buttons.** All actions `border-radius: 999px`, height `2.75rem` (default/lg), `sm h-9`, `xs h-8`.
- **Ration the accent.** Emerald = CTA + active/focus only. Not decoration.
- **Hairline structure.** `1px var(--border)` + whitespace over shadows. Only `--shadow-xs` (controls) and `--shadow-md` (overlays).
- **Full parity.** Any new token gets both a light and a dark value.
- **Signed, colored deltas.** Positive → `--success`, negative → `--destructive`. Absent data → `—`, never a fabricated figure.
- **Keep focus rings** — 3px `--ring` box-shadow on `:focus-visible`.

## Component quick reference

- **Button** — `.btn` + `.btn-default|secondary|outline|ghost|destructive|link`, sizes `.btn-xs|sm|lg|icon`.
- **Input/select** — height 2.75rem, `--input` border, `--radius`, mono value, ring focus.
- **Switch/checkbox** — pill switch / square `--radius-sm` check, primary when on.
- **Badge** — pill, `color-mix` status tint + colored text + 35% border.
- **Card** — `--card` bg, hairline border, `--radius-lg`, `--shadow-xs`.
- **Stat tile** — uppercase mono key + 26px mono value + delta badge + sparkline.
- **Table** — mono `tabular-nums` cells, Inter uppercase micro headers, hairline dividers.
- **Data-viz** — `--chart-1..5` categorical; `--market-*` for market metrics; projected (dashed) vs actual (solid) for goals.

## Reuse the applied kit

`ui_kits/app/index.html` is the portfolio dashboard shell (sidebar + surfaces) in the real product idiom; `ui_kits/app/components.html` is the in-context gallery. Start from these instead of a blank page for OEF-style screens.

## Anti-patterns

See `DESIGN.md` §9. In short: no raw hues in components, no Inter numbers, no square buttons, no heavy shadows, no accent decoration, no single-theme tokens, no purple gradients / beige canvas / emoji icons.
