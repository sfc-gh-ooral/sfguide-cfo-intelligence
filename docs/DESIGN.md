# Design: CFO Intelligence

A monthly board pack, not a BI dashboard. The reader is a CFO or a controller who wants to know
three things fast: did we make plan, why not, and can they trust the consolidated number.

## Palette

| Token | Light | Dark | Use |
|---|---|---|---|
| `--page` | `#EEF0E6` | `#11140C` | Page (pale sage paper) |
| `--sheet` | `#FFFFFF` | `#191D12` | Cards, tables |
| `--sheet-2` | `#F4F5EE` | `#21261A` | Table heads, wells |
| `--rule` | `#D8DCCB` | `#30372A` | Hairlines |
| `--ink` | `#1E2414` | `#ECEFE3` | Primary text |
| `--ink-2` | `#4A5340` | `#B3BBA6` | Secondary text |
| `--rail` | `#263016` | `#0B0E07` | Left rail, landing hero band (deep olive) |
| `--lime` | `#C9DB6A` | `#C9DB6A` | Active nav, logo mark, chart "actual" on dark |
| `--fav` | `#3D6E1F` | `#9BCF6E` | Favorable variance |
| `--unfav` | `#B9361E` | `#FF8A6E` | Unfavorable variance (tomato) |
| `--plan` | `#7A8466` | `#8D977A` | Plan ticks and budget series |
| `--sample` | `#8A5A00` | `#F2C46B` | Sample-mode labels |

One accent pair carries meaning everywhere: moss for favorable, tomato for unfavorable. Lime is
only for navigation and the mark, never for data.

## Type

- **Spectral** (serif) for page titles and the commentary draft, so the narrative reads like a
  board memo.
- **Hanken Grotesk** for UI text.
- **Azeret Mono** with tabular figures for every amount.

## Layout and motion

- Left olive rail with the five screens; a period switch (October, Q3, YTD) and a
  "Viewing as" switch (Group CFO, UK controller) sit in the top bar next to the Sample/Live chip.
- Signature element: the **variance bar**, a horizontal bar of actual against a plan tick,
  colored by favorable/unfavorable. Used in KPI tiles, the consolidation table and the ranked
  variance list.
- Consolidation is read left to right: entity columns, then Eliminations, then Consolidated.
- Motion is limited to a 160 ms fade on page change, skeleton shimmer while loading and staged
  progress steps on AI actions. Entry animations use `animation-fill-mode: backwards`.

## What it avoids from live packs

No dark full-bleed app (real-time payments, governed context), no indigo/teal/blue rails
(reconciliation, dispute, loan file review), no espresso/plum/oxblood rails (Javier packs), and
none of their font pairs. No coined product name: the app is titled "CFO Intelligence".
