# ui_kits/app — Applied interface kit

The pf-frontend design system applied to real OEF product surfaces. Start here instead of a blank page when building OEF-style finance screens.

## Structure

```
ui_kits/app/
  index.html            Portfolio dashboard shell (applied surface, self-contained)
  components.html        In-context component gallery (HTML)
  components/            Reusable React (JSX) component sources, pf-frontend idiom
    StatTile.jsx
    HoldingsTable.jsx
    GoalProgress.jsx
    Button.jsx
  README.md              This guide
```

The `index.html` shell and `components/` sources consume tokens **only** from the package root `../../colors_and_type.css` (and the JSX uses the equivalent Tailwind v4 semantic classes: `bg-card`, `text-muted-foreground`, `border-border`, `--success`, `--market-*`). No hardcoded hues.

## Components

| Source | What it renders |
|---|---|
| `components/StatTile.jsx` | Dashboard KPI tile — mono/tabular value + signed, colored delta pill. |
| `components/HoldingsTable.jsx` | Dense holdings table — mono cells, uppercase micro headers, colored 1D deltas, `—` for absent data. |
| `components/GoalProgress.jsx` | Per-goal progress rows — pill track colored by status (on / review / off track). |
| `components/Button.jsx` | shadcn/ui `cva` button — pill, all variants + sizes from `brand-spec.md` §5. |
| `index.html` | The `App` shell composing them: `Sidebar` nav + sticky header + stat row + net-worth chart + allocation donut + `HoldingsTable` + `GoalProgress` + market metrics. |
| `components.html` | Static HTML gallery of buttons, badges, inputs, stat tiles, and toasts. |

## Usage

1. **Copy** the `App` shell structure (sidebar + `.main`) for any OEF screen; keep the sticky translucent header and ~1180px content column.
2. **Use** the `components/*.jsx` sources directly in a React 19 + Tailwind v4 project, or mirror their class contracts in plain HTML (as `components.html` does).
3. **Build** new modules by swapping the dashboard cards while keeping the card / stat-tile / table / badge contracts.
4. Reference semantic tokens only; extend via `oklch()` / `color-mix()` from existing tokens — never a raw hue.
5. Verify light **and** dark via the `.dark` class before shipping.

## Design Notes

- **Source** basis: reflects the OEF (`pf-frontend`) portfolio product; every color/typography/token comes verbatim from `pf-frontend/styles.css` (see `../../context/provenance.md`).
- **Tokens**: numbers/money/tables → mono + `tabular-nums`; UI/labels/buttons → Inter. Pill buttons (999px), hairline `1px var(--border)` structure, `--shadow-xs` / `--shadow-md` only.
- **Layout**: fixed 240px sidebar (`--spacing-sidebar`), sticky translucent header, responsive collapse below ~760px.
- **Color**: emerald accent rationed to CTA + active/focus; deltas signed and colored; finance modules use `--market-*` and `--chart-*`.

See the package `DESIGN.md` §5–6 for the full layout + component contracts and `SKILL.md` for the build rules.
