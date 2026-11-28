# CircularCredit — Design System v1.0

> **For:** the AI coding agent (and any human contributor) building the CircularCredit UI.
> **Pairs with:** `CIRCULARCREDIT_IMPLEMENTATION.md` (build plan) and the PRD.
> **Stack:** Next.js App Router · TypeScript · Tailwind CSS · Recharts · lucide-react.
> **Rule:** components consume **tokens**, never raw hex values or ad-hoc pixel numbers. If a style is needed twice, it becomes a component or a token.

---

## 1. Design principles

1. **Show the work.** Numbers always sit next to their label, unit, and status badge. Nothing looks "official" unless it is.
2. **Calm, trustworthy, finance-grade.** Teal-green primary, generous whitespace, quiet shadows. Never alarmist: risk is amber/neutral, not red.
3. **Honesty is visible.** Demo, Simulated, Estimate, Illustrative, Provisional are first-class UI elements with their own badge styles.
4. **Plain language over jargon.** Short labels, one idea per card.
5. **Accessible by default.** WCAG AA contrast, visible focus, keyboard-first, never color-only meaning.
6. **Mobile-first.** The core journey must work at 375 px.

---

## 2. Design tokens

### 2.1 Color

All colors below are Tailwind default palette values, listed explicitly so the agent can verify them. Brand = Tailwind `teal`.

#### Brand (teal)
| Token | Hex | Typical use |
|---|---|---|
| `brand-50` | `#F0FDFA` | Tinted backgrounds, selected rows, info panels |
| `brand-100` | `#CCFBF1` | Subtle fills, badge backgrounds |
| `brand-200` | `#99F6E4` | Borders on tinted areas |
| `brand-300` | `#5EEAD4` | Chart secondary series |
| `brand-400` | `#2DD4BF` | Chart tertiary, decorative |
| `brand-500` | `#14B8A6` | Chart series, progress highlights |
| `brand-600` | `#0D9488` | Hover on primary (light surfaces), links hover |
| **`brand-700`** | **`#0F766E`** | **Primary buttons, links, active nav, focus ring base** |
| `brand-800` | `#115E59` | Primary hover/pressed, headings accent |
| `brand-900` | `#134E4A` | Dark accents, hero text on brand-50 |

#### Neutrals (slate)
| Token | Hex | Use |
|---|---|---|
| `canvas` | `#F6F8F7` | Page background |
| `surface` | `#FFFFFF` | Cards, inputs, popovers |
| `slate-50` | `#F8FAFC` | Table header background, zebra rows |
| `slate-100` | `#F1F5F9` | Skeletons, disabled backgrounds, track fills |
| `slate-200` | `#E2E8F0` | **Default border**, dividers |
| `slate-300` | `#CBD5E1` | Input border, hover border |
| `slate-400` | `#94A3B8` | Placeholder text (large only), icons idle |
| `slate-500` | `#64748B` | Tertiary text (≥ 14 px only) |
| `slate-600` | `#475569` | **Muted/secondary text** |
| `slate-700` | `#334155` | Body emphasis |
| `slate-800` | `#1E293B` | Headings in dense areas |
| **`slate-900`** | **`#0F172A`** | **Primary text** |

#### Semantic palettes (each has bg / border / text / solid)
| Intent | bg | border | text (on bg) | solid | Used for |
|---|---|---|---|---|---|
| **Success** (green) | `#F0FDF4` | `#BBF7D0` | `#166534` | `#15803D` | Confirmed, positive score delta |
| **Warning** (amber) | `#FFFBEB` | `#FDE68A` | `#92400E` | `#B45309` | Pending, Provisional, cautions, risk flags |
| **Danger** (red) | `#FEF2F2` | `#FECACA` | `#991B1B` | `#B91C1C` | Validation errors, Rejected, destructive actions **only** |
| **Info** (sky) | `#F0F9FF` | `#BAE6FD` | `#075985` | `#0369A1` | Estimate badge, neutral info |
| **Simulated** (indigo) | `#EEF2FF` | `#C7D2FE` | `#3730A3` | `#4338CA` | Simulated actions/events |
| **Illustrative** (purple) | `#FAF5FF` | `#E9D5FF` | `#6B21A8` | `#7E22CE` | Illustrative financing figures |
| **Demo** (slate) | `#F1F5F9` | `#CBD5E1` | `#334155` | `#475569` | Demo-data labels |

> **Amber text rule:** `#D97706` (amber-600) fails 4.5:1 on white. **Never use amber-600 for text.** Use `#B45309` (amber-700) or `#92400E` (amber-800). amber-600 is allowed for chart fills, icons ≥ 20 px, and the gauge "Starter" stroke only.

#### Required contrast pairs (all ≥ 4.5:1 for body text — verify with a checker in CI/manual QA)
- `slate-900` on `canvas`/`surface` ✔
- `slate-600` on `surface` ✔
- white on `brand-700` ✔ (primary button)
- `brand-700` on `surface` ✔ (links)
- each semantic *text* color on its *bg* ✔
- Placeholder (`slate-500`) on `surface` ✔ — do not go lighter than `slate-500` for any text.

#### Chart palette (colorblind-considerate ordering)
`#0F766E` (teal-700), `#D97706` (amber-600), `#4338CA` (indigo-700), `#0369A1` (sky-700), `#7E22CE` (purple-700), `#475569` (slate-600). Material mapping (fixed across all charts so users learn it):
| Material | Color |
|---|---|
| Cardboard/Cartons | `#B45309` |
| PET Plastics | `#0369A1` |
| HDPE Containers | `#4338CA` |
| Glass | `#0F766E` |
Always add direct value labels or a data table; never rely on color alone.

#### Tier colors (ScoreGauge / tier badge)
| Tier | Stroke | Badge |
|---|---|---|
| Starter (<40) | `#D97706` | warning |
| Developing (40–59.9) | `#14B8A6` | brand-100 / brand-800 |
| Established (60–79.9) | `#0F766E` | brand-100 / brand-800 |
| Leading (≥80) | `#115E59` | brand-700 solid / white |

### 2.2 Typography

- **Font:** Inter via `next/font/google` (`variable: "--font-sans"`), fallback `ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Mono (`ui-monospace, SFMono-Regular, Menlo, monospace`) only for formulas/calculation traces.
- **Numbers:** apply `tabular-nums` (`font-variant-numeric: tabular-nums`) to every numeric cell, KPI, and money value.
- **Base:** 16 px, line-height 1.5, color `slate-900`.

| Style | Size / line-height | Weight | Tracking | Tailwind | Use |
|---|---|---|---|---|---|
| Display | 36/40 (mobile 30/36) | 700 | −0.02em | `text-4xl md:text-4xl font-bold tracking-tight` | Score value in gauge only |
| H1 | 30/36 (mobile 24/32) | 700 | −0.015em | `text-2xl md:text-3xl font-bold tracking-tight` | Page title |
| H2 | 20/28 | 600 | −0.01em | `text-xl font-semibold` | Section/card group title |
| H3 | 16/24 | 600 | 0 | `text-base font-semibold` | Card title |
| Body | 16/24 | 400 | 0 | `text-base` | Default |
| Body-sm | 14/20 | 400 | 0 | `text-sm` | Table cells, helper text |
| Caption | 12/16 | 500 | 0.01em | `text-xs font-medium` | Badges, footnotes, axis labels |
| Overline | 12/16 | 600 | 0.08em uppercase | `text-xs font-semibold uppercase tracking-wider text-slate-600` | KPI labels, section eyebrows |
| Money-lg | 28/32 | 700 | −0.01em | `text-3xl font-bold tabular-nums` | Total repayment |
| Mono | 13/20 | 400 | 0 | `font-mono text-[13px]` | Formula traces |

Rules: max line length 70 ch for paragraphs (`max-w-prose`); never go below 12 px; no all-caps beyond Overline; sentence case everywhere.

### 2.3 Spacing (4 px base)
Scale: `0, 1(4), 2(8), 3(12), 4(16), 5(20), 6(24), 8(32), 10(40), 12(48), 16(64)`.
- Card padding: `p-5` (20) mobile `p-4` (16).
- Gap between cards: `gap-4` mobile, `gap-6` ≥ md.
- Section vertical rhythm: `space-y-6` (mobile) / `space-y-8` (desktop).
- Form field vertical gap: `space-y-4`; label→input gap `mt-1.5`.
- Page padding: `px-4 sm:px-6 lg:px-8`; content `mx-auto max-w-6xl`.
- Minimum touch target: **44 × 44 px** (buttons `h-11` on mobile).

### 2.4 Radius
| Token | Value | Tailwind | Use |
|---|---|---|---|
| `radius-sm` | 6 px | `rounded-md` | Badges (non-pill), tooltips, chips |
| `radius-md` | 8 px | `rounded-lg` | Buttons, inputs, selects |
| `radius-lg` | 12 px | `rounded-xl` | **Cards**, tables container, alerts |
| `radius-xl` | 16 px | `rounded-2xl` | Modals, hero/score card |
| `radius-full` | 9999 px | `rounded-full` | Pills, status badges, avatars, toggles |

### 2.5 Borders
- Default: `1px solid slate-200` (`border border-slate-200`).
- Input: `1px solid slate-300`; hover `slate-400`; focus → ring (see 2.7), border `brand-700`.
- Divider: `border-t border-slate-200` / `divide-y divide-slate-200`.
- Dashed border (`border-dashed border-slate-300`) is reserved for **demo/illustrative** containers and the CSV dropzone.

### 2.6 Elevation / shadows
Shadows use slate-tinted black (`15, 23, 42`) for a soft, cool look. **Surfaces rely on borders first, shadows second.**

| Token | CSS value | Tailwind alias | Use |
|---|---|---|---|
| `shadow-xs` | `0 1px 2px 0 rgb(15 23 42 / 0.05)` | `shadow-xs` | **Default card**, inputs, buttons (secondary) |
| `shadow-sm` | `0 1px 3px 0 rgb(15 23 42 / 0.08), 0 1px 2px -1px rgb(15 23 42 / 0.06)` | `shadow-sm` | Interactive card hover, sticky header |
| `shadow-md` | `0 4px 8px -2px rgb(15 23 42 / 0.08), 0 2px 4px -2px rgb(15 23 42 / 0.05)` | `shadow-md` | Elevated/hero cards (ScoreCard), dropdown menus |
| `shadow-lg` | `0 12px 24px -6px rgb(15 23 42 / 0.12), 0 4px 8px -4px rgb(15 23 42 / 0.06)` | `shadow-lg` | Popovers, toasts, tooltips |
| `shadow-xl` | `0 24px 48px -12px rgb(15 23 42 / 0.20)` | `shadow-xl` | Modal dialogs |
| `shadow-focus` | `0 0 0 3px rgb(15 118 110 / 0.35)` | (ring) | Keyboard focus |
| `shadow-inset` | `inset 0 1px 2px 0 rgb(15 23 42 / 0.06)` | `shadow-inner` | Sliders track, pressed buttons |

Elevation levels: **0** canvas → **1** card (`border + shadow-xs`) → **2** hero/hover (`shadow-md`) → **3** popover/toast (`shadow-lg`) → **4** modal (`shadow-xl` + scrim).

### 2.7 Focus
Every interactive element: `focus-visible:outline-none focus-visible:ring-[3px] focus-visible:ring-brand-700/35 focus-visible:ring-offset-2 focus-visible:ring-offset-white`. On brand-700 backgrounds the offset ring still shows because of the offset gap. Never remove focus styles. Use `:focus-visible`, not `:focus`.

### 2.8 Motion
| Token | Value | Use |
|---|---|---|
| `duration-fast` | 120 ms | Hover color, press |
| `duration-base` | 180 ms | Disclosure, tab underline, toast in |
| `duration-slow` | 700 ms | Gauge fill, bar fill (once on mount / change) |
| easing | `cubic-bezier(0.2, 0, 0, 1)` (ease-out) | All |

Rules: animate only `opacity`, `transform`, `stroke-dashoffset`, `width` of bars. Respect reduced motion:
```css
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }
```

### 2.9 Z-index scale
`base 0 · sticky header 30 · dropdown/popover 40 · toast 50 · modal scrim 60 · modal 70 · tooltip 80`.

### 2.10 Breakpoints & layout grid
| Name | Min width | Behavior |
|---|---|---|
| default | 0 | 1 column, stacked cards, nav = scrollable tabs |
| `sm` | 640 | 2-col KPI grid |
| `md` | 768 | Side-by-side scenario cards, 2-col layouts |
| `lg` | 1024 | 3–4 col KPI grid, 12-col dashboard grid |
| `xl` | 1280 | Same as lg; container capped at `max-w-6xl` (1152 px) |

Dashboard grid: `grid grid-cols-1 gap-4 md:gap-6 lg:grid-cols-12`. Example Overview: Score card `lg:col-span-5`, Breakdown `lg:col-span-7`, KPI grid full width (`grid-cols-2 lg:grid-cols-4`), Financing snapshot `lg:col-span-5`, Next actions `lg:col-span-7`.

### 2.11 Iconography
`lucide-react`, `strokeWidth={1.75}`, sizes: 16 (inline/badge), 20 (buttons/nav), 24 (feature/empty states). Icons inherit `currentColor`. Decorative icons `aria-hidden="true"`; icon-only buttons need `aria-label`.
Standard icon map: Overview `LayoutDashboard` · Analyzer `ScanSearch` · Actions `Recycle` · Financing `Calculator` · Impact `BarChart3` · Pending `Clock` · Confirmed `CheckCircle2` · Rejected `XCircle` · Recorded `ClipboardCheck` · Estimate `Sigma` · Simulated `FlaskConical` · Illustrative `Lightbulb` · Demo `Beaker` · Provisional `CircleDashed` · Upload `Upload` · Download `Download` · Info `Info` · Warning `AlertTriangle` · Error `AlertCircle` · Reset `RotateCcw` · Offline `CloudOff` · Online `Cloud`.

---

## 3. Base CSS (`app/globals.css`)

Works with Tailwind v4 (`@import "tailwindcss"` + `@theme`). If the project is on Tailwind v3, put the same values into `tailwind.config.ts` (`theme.extend`) and keep the `:root` variables + base layer.

```css
@import "tailwindcss";

:root {
  --canvas: #F6F8F7;
  --surface: #FFFFFF;
  --ink: #0F172A;
  --ink-muted: #475569;
  --line: #E2E8F0;

  --shadow-xs: 0 1px 2px 0 rgb(15 23 42 / 0.05);
  --shadow-sm: 0 1px 3px 0 rgb(15 23 42 / 0.08), 0 1px 2px -1px rgb(15 23 42 / 0.06);
  --shadow-md: 0 4px 8px -2px rgb(15 23 42 / 0.08), 0 2px 4px -2px rgb(15 23 42 / 0.05);
  --shadow-lg: 0 12px 24px -6px rgb(15 23 42 / 0.12), 0 4px 8px -4px rgb(15 23 42 / 0.06);
  --shadow-xl: 0 24px 48px -12px rgb(15 23 42 / 0.20);

  --ease-out: cubic-bezier(0.2, 0, 0, 1);
}

@theme inline {
  --font-sans: var(--font-inter), ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, monospace;

  --color-canvas: var(--canvas);
  --color-surface: var(--surface);
  --color-ink: var(--ink);

  /* Brand = teal */
  --color-brand-50: #F0FDFA;  --color-brand-100: #CCFBF1; --color-brand-200: #99F6E4;
  --color-brand-300: #5EEAD4; --color-brand-400: #2DD4BF; --color-brand-500: #14B8A6;
  --color-brand-600: #0D9488; --color-brand-700: #0F766E; --color-brand-800: #115E59;
  --color-brand-900: #134E4A;

  /* Semantic */
  --color-success-bg: #F0FDF4; --color-success-border: #BBF7D0; --color-success-text: #166534; --color-success-solid: #15803D;
  --color-warning-bg: #FFFBEB; --color-warning-border: #FDE68A; --color-warning-text: #92400E; --color-warning-solid: #B45309;
  --color-danger-bg:  #FEF2F2; --color-danger-border:  #FECACA; --color-danger-text:  #991B1B; --color-danger-solid:  #B91C1C;
  --color-info-bg:    #F0F9FF; --color-info-border:    #BAE6FD; --color-info-text:    #075985; --color-info-solid:    #0369A1;
  --color-sim-bg:     #EEF2FF; --color-sim-border:     #C7D2FE; --color-sim-text:     #3730A3; --color-sim-solid:     #4338CA;
  --color-illus-bg:   #FAF5FF; --color-illus-border:   #E9D5FF; --color-illus-text:   #6B21A8; --color-illus-solid:   #7E22CE;
  --color-demo-bg:    #F1F5F9; --color-demo-border:    #CBD5E1; --color-demo-text:    #334155; --color-demo-solid:    #475569;

  --shadow-xs: var(--shadow-xs); --shadow-sm: var(--shadow-sm); --shadow-md: var(--shadow-md);
  --shadow-lg: var(--shadow-lg); --shadow-xl: var(--shadow-xl);
}
/* Slate, red, amber etc. come from Tailwind defaults; use the semantic tokens above in components. */

@layer base {
  html { color-scheme: light; scroll-behavior: smooth; }
  body { background: var(--canvas); color: var(--ink); font-family: var(--font-sans); -webkit-font-smoothing: antialiased; text-rendering: optimizeLegibility; }
  h1,h2,h3 { text-wrap: balance; }
  p { text-wrap: pretty; }
  ::selection { background: #99F6E4; color: #134E4A; }
  :focus-visible { outline: none; }
  table { font-variant-numeric: tabular-nums; }
  .tnum { font-variant-numeric: tabular-nums; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; scroll-behavior: auto !important; }
}

@keyframes cc-fade-in { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: none; } }
@keyframes cc-shimmer { 100% { transform: translateX(100%); } }
@keyframes cc-spin { to { transform: rotate(360deg); } }
```

Utility helper (`lib/cn.ts`): `npm i tailwind-merge`, then
```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";
export const cn = (...i: ClassValue[]) => twMerge(clsx(i));
```

---

## 4. Components

> Class strings below are the **reference implementation**. Keep component APIs small (variant, size, children, className passthrough). All components forward `className` and rest props, and expose `data-testid` where useful.

### 4.1 Button
**Variants**
| Variant | Classes |
|---|---|
| `primary` | `bg-brand-700 text-white shadow-xs hover:bg-brand-800 active:bg-brand-900` |
| `secondary` | `bg-white text-slate-900 border border-slate-300 shadow-xs hover:bg-slate-50 hover:border-slate-400 active:bg-slate-100` |
| `tertiary` (ghost) | `bg-transparent text-brand-700 hover:bg-brand-50 active:bg-brand-100` |
| `simulated` | `bg-sim-bg text-sim-text border border-sim-border hover:bg-indigo-100` — used **only** for "Simulate recycler confirmation" |
| `danger` | `bg-danger-solid text-white hover:bg-red-800` — Reset demo confirm only |
| `link` | `text-brand-700 underline underline-offset-4 hover:text-brand-800 px-0` |

**Sizes:** `sm` `h-9 px-3 text-sm gap-1.5` · `md` `h-10 px-4 text-sm gap-2` (default) · `lg` `h-11 px-5 text-base gap-2` (mobile primary CTAs and form submits). Icon-only: square (`h-10 w-10 p-0`) with `aria-label`.

**Base:** `inline-flex items-center justify-center rounded-lg font-medium whitespace-nowrap transition-colors duration-[120ms] focus-visible:ring-[3px] focus-visible:ring-brand-700/35 focus-visible:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none`.
**Loading:** replace leading icon with `<Spinner size={16}/>`, keep width (use `aria-busy="true"`, `disabled`). Label changes to a verb-ing ("Saving…").
**Pressed:** `active:translate-y-px` on primary/secondary only.
**Rule:** one primary button per card/section.

### 4.2 Card
| Variant | Classes | Use |
|---|---|---|
| `default` | `bg-surface border border-slate-200 rounded-xl shadow-xs` | Everything |
| `interactive` | default + `transition-shadow hover:shadow-sm hover:border-slate-300 focus-within:ring-[3px] focus-within:ring-brand-700/35 cursor-pointer` | Clickable next-action cards |
| `elevated` | `bg-surface border border-slate-200 rounded-2xl shadow-md` | ScoreCard, ComparisonSummary |
| `tinted` | `bg-brand-50 border border-brand-200 rounded-xl` | Highlight / "what changed" |
| `demo` | `bg-white border border-dashed border-slate-300 rounded-xl` | Illustrative/demo-only containers |
| `flat` | `bg-slate-50 border border-slate-200 rounded-lg` | Nested panels inside cards |

**Anatomy:** `Card` → `CardHeader` (`px-5 pt-5 pb-3`, optional right-side actions, bottom border `border-b border-slate-100` only when the body is dense) → `CardBody` (`px-5 pb-5`) → `CardFooter` (`px-5 py-3 bg-slate-50 border-t border-slate-200 rounded-b-xl text-sm text-slate-600`, used for disclaimers/footnotes).
Title: H3; optional description `text-sm text-slate-600 mt-0.5`. Mobile padding `px-4`.
Never nest more than one level of bordered cards; use `flat` variant inside.

### 4.3 Badge (generic) and StatusBadge
Base: `inline-flex items-center gap-1 rounded-full border px-2.5 py-0.5 text-xs font-medium leading-5 whitespace-nowrap`. Icon 14 px before text (`aria-hidden`). Always include text.

| `StatusBadge` variant | Label | Icon | Classes |
|---|---|---|---|
| `pending` | Pending | `Clock` | `bg-warning-bg text-warning-text border-warning-border` |
| `confirmed` | Confirmed | `CheckCircle2` | `bg-success-bg text-success-text border-success-border` |
| `rejected` | Rejected | `XCircle` | `bg-danger-bg text-danger-text border-danger-border` |
| `recorded` | Recorded | `ClipboardCheck` | `bg-brand-50 text-brand-800 border-brand-200` |
| `estimate` | Estimate | `Sigma` | `bg-info-bg text-info-text border-info-border` |
| `simulated` | Simulated | `FlaskConical` | `bg-sim-bg text-sim-text border-sim-border` |
| `illustrative` | Illustrative | `Lightbulb` | `bg-illus-bg text-illus-text border-illus-border border-dashed` |
| `demo` | Demo data | `Beaker` | `bg-demo-bg text-demo-text border-demo-border border-dashed` |
| `provisional` | Provisional | `CircleDashed` | `bg-warning-bg text-warning-text border-warning-border border-dashed` |

Reason badges (risk): `EXPIRY_RISK` → "May not sell before expiry" (`warning`), `EXCESS_STOCK` → "Overstocked" (`info`), `NO_SALES` → "No sales in 30 days" (`demo`). Tier badges follow §2.1.
Optional `tooltip` prop: explanatory text on hover/focus (e.g., Simulated → "Demo only. No real recycler verified this.").

### 4.4 Stat / KPI tile
Container: `Card default`, `p-4`. Layout: Overline label (top) → value (`text-2xl font-bold tabular-nums text-slate-900`, `text-3xl` on lg) → sub-line (`text-sm text-slate-600`) → badge row. Optional delta chip: positive `text-success-text bg-success-bg`, negative `text-danger-text`, neutral `text-slate-600`, with arrow icon (`ArrowUpRight` / `ArrowDownRight`) and text ("+6.5").
Unavailable value: show `—` in `text-slate-400` plus caption "Not available" (never `0`).
Grid: `grid grid-cols-2 gap-3 lg:grid-cols-4 lg:gap-4`.

### 4.5 Form controls
**Field wrapper (`Field`)**: `<div class="space-y-1.5">` → `Label` (`text-sm font-medium text-slate-900`, required marker `<span class="text-danger-solid" aria-hidden>*</span>` + visually hidden "required") → control → helper (`text-xs text-slate-600`, id linked via `aria-describedby`) → error (`text-sm text-danger-text flex items-start gap-1.5`, `role="alert"`, with `AlertCircle` icon).

**Text / number / date input:** `h-10 w-full rounded-lg border border-slate-300 bg-white px-3 text-sm text-slate-900 shadow-xs placeholder:text-slate-500 hover:border-slate-400 focus-visible:border-brand-700 focus-visible:ring-[3px] focus-visible:ring-brand-700/35 disabled:bg-slate-100 disabled:text-slate-500`
Error state: `border-danger-solid focus-visible:ring-red-600/30` + `aria-invalid="true"`.
Number inputs with units: wrap with right adornment ("kg", "₦" prefix) — adornment container `absolute inset-y-0 right-3 flex items-center text-sm text-slate-600 pointer-events-none`; input gets `pr-12`.
**Select:** same as input + chevron icon right; native `<select>` styled with `appearance-none`.
**Textarea:** same + `min-h-[88px] py-2 resize-y`; character counter `text-xs text-slate-600 text-right tabular-nums` (turns `text-danger-text` over limit).
**Checkbox/radio:** 18 px, `border-slate-300`, checked `bg-brand-700 border-brand-700`, label to the right, whole row is the hit area (≥ 44 px).
**Slider (loan amount):** track `h-2 rounded-full bg-slate-200 shadow-inner`; filled `bg-brand-700`; thumb `h-6 w-6 rounded-full bg-white border-2 border-brand-700 shadow-sm`, thumb focus ring per §2.7. Show min/max labels beneath (`text-xs text-slate-600`), and a synced numeric input above. Step ₦10,000. Use native `<input type="range">` styled via `accent-color: #0F766E` plus custom CSS; keep it keyboard-operable (arrow keys).
**Segmented control (tenure 30/60/90):** container `inline-flex rounded-lg bg-slate-100 p-1`; segment `h-9 px-4 rounded-md text-sm font-medium text-slate-700`; selected `bg-white text-slate-900 shadow-xs`; implemented as `role="radiogroup"` with `role="radio"` buttons, arrow-key navigation.
**File dropzone (CSV):** `rounded-xl border-2 border-dashed border-slate-300 bg-white p-6 text-center hover:border-brand-500 hover:bg-brand-50/50`; drag-over `border-brand-700 bg-brand-50`; contains `Upload` icon (24, `text-brand-700`), "Drop a CSV here or **browse**", helper "Max 1 MB, up to 2,000 rows". The `<input type="file">` is real and focusable (visually hidden, label wraps the area; focus-within ring on the container).

### 4.6 Alert / Banner
Base: `flex gap-3 rounded-xl border p-4 text-sm`. Icon 20 px left; title `font-semibold`, body `mt-0.5`.
| Variant | Classes | Use |
|---|---|---|
| info | `bg-info-bg border-info-border text-info-text` | Neutral guidance |
| success | `bg-success-bg border-success-border text-success-text` | Saved/confirmed inline |
| warning | `bg-warning-bg border-warning-border text-warning-text` | Provisional score caveat, offline mode |
| danger | `bg-danger-bg border-danger-border text-danger-text` | Fatal CSV error |
| demo | `bg-demo-bg border-demo-border border-dashed text-demo-text` | Demo disclaimers |

**DemoBanner (global, every page, not dismissible):** full-width strip above the header: `bg-slate-900 text-slate-100 text-xs sm:text-sm px-4 py-2 text-center`, icon `Beaker`, text: *"Prototype with fictional demo data. Scores, limits and rates are illustrative — not a credit offer. No real loans, payments or verified recycling."* Link/“Learn more” → `/impact#methodology` in `text-brand-200 underline`.
**Financing disclaimer (permanent on /financing):** `Alert` illustrative variant → `bg-illus-bg border-illus-border border-dashed text-illus-text`, bold **"Illustrative scenario — not a credit offer."**

### 4.7 Table (RiskTable, HandoffList, CSV preview)
Wrapper: `Card` with `overflow-hidden`; inner `overflow-x-auto`. Table: `w-full text-sm`.
- Header row: `bg-slate-50 text-left text-xs font-semibold uppercase tracking-wider text-slate-600 border-b border-slate-200`, cell `px-4 py-3`, sticky header (`sticky top-0`) when the wrapper has a max height.
- Body cell: `px-4 py-3 text-slate-900 border-b border-slate-100 align-middle`; numeric cells `text-right tabular-nums`; secondary text `text-slate-600`.
- Row hover: `hover:bg-slate-50`; selected/expanded: `bg-brand-50`.
- First column sticky on mobile (`sticky left-0 bg-inherit`), with right shadow `shadow-[1px_0_0_0_#E2E8F0]`.
- Sortable header: button with `ArrowUpDown` icon, `aria-sort` on `th`.
- Expand row (calculation trace): chevron button (`aria-expanded`), expanded panel `bg-slate-50 border-t border-slate-200 px-4 py-4` containing a `Mono` block: `font-mono text-[13px] leading-5 text-slate-800 bg-white border border-slate-200 rounded-lg p-3`, header chip "Calculated (deterministic)".
- Empty: `EmptyState` inside the card.
- Mobile (< md): render each row as a stacked card (`Card flat p-4`) with label/value pairs — do not force horizontal scrolling for the primary Risk list.
- Footer: pagination or "Showing N of M" `text-xs text-slate-600 px-4 py-3 border-t`.

### 4.8 Navigation
**AppHeader:** `sticky top-0 z-30 bg-white/90 backdrop-blur border-b border-slate-200`; shadow-sm after scroll. Height 56 px (`h-14`). Left: logo mark (24 px rounded-md `bg-brand-700` square with white `Recycle` icon) + wordmark "CircularCredit" (`font-semibold tracking-tight`). Right: `MerchantSwitcher` (select-styled button, shows name + `Demo` mini-badge), `PersistenceChip`, "Reset demo" (tertiary button, icon `RotateCcw`).
**NavTabs:** under header on desktop (`border-b border-slate-200 bg-white`), items `h-12 px-4 text-sm font-medium text-slate-600 hover:text-slate-900`; active: `text-brand-800` with a 2 px underline `after:absolute after:inset-x-3 after:-bottom-px after:h-0.5 after:bg-brand-700` and `aria-current="page"`. Mobile: same list in a horizontally scrollable row (`overflow-x-auto flex gap-1 px-2`, hide scrollbar, fade edges via mask), items `shrink-0`, icon + label.
**PersistenceChip:** online → `bg-success-bg text-success-text border-success-border` + `Cloud` "Saved to database (demo)"; offline → warning + `CloudOff` "Offline demo mode — changes stay in this browser". Rounded-full, `text-xs`, with tooltip.
**Footer:** `border-t border-slate-200 bg-white mt-12 py-6 text-xs text-slate-600` with the dataset/methodology line (see implementation guide §3.4).

### 4.9 Tooltip & Popover
Tooltip: `bg-slate-900 text-white text-xs rounded-md px-2.5 py-1.5 shadow-lg max-w-[240px]`, 8 px offset, arrow optional, 300 ms open delay, opens on hover **and** focus, `role="tooltip"`, linked via `aria-describedby`. Never place essential info only in a tooltip (touch devices): use an adjacent "info" button that toggles a popover on tap.
Popover/menu: `bg-white border border-slate-200 rounded-xl shadow-lg p-2 z-40`, items `h-9 px-3 rounded-lg text-sm hover:bg-slate-50`.

### 4.10 Toast
Position: bottom-center on mobile (`bottom-4 inset-x-4`), bottom-right ≥ md (`right-6 bottom-6 w-[380px]`), `z-50`. Card: `bg-white border border-slate-200 rounded-xl shadow-lg p-4 flex gap-3`, left 4 px status stripe via `border-l-4` (success `#15803D`, warning `#B45309`, danger `#B91C1C`, info `#0369A1`). Enter: `cc-fade-in 180ms`. Auto-dismiss 5 s (8 s for errors), pause on hover/focus, close button (`X`, `aria-label="Dismiss"`). Container `role="status" aria-live="polite"` (errors `role="alert"`). Max 3 stacked.

### 4.11 Dialog (Reset demo confirm)
Scrim `bg-slate-900/50 backdrop-blur-[2px] z-60`; panel `bg-white rounded-2xl shadow-xl w-[calc(100%-2rem)] max-w-md p-6 z-70`. Title H2, body `text-sm text-slate-600`, actions right-aligned (`secondary` Cancel, `danger` Reset). Focus trapped, `Esc` closes, focus returns to trigger, `role="dialog" aria-modal="true" aria-labelledby`. Use native `<dialog>` where possible.

### 4.12 Disclosure / Accordion (Methodology, Formula disclosure)
Container `Card default divide-y divide-slate-200`. Trigger: full-width button `flex w-full items-center justify-between px-5 py-4 text-left text-base font-semibold hover:bg-slate-50`, chevron rotates 180° (`duration-base`), `aria-expanded`/`aria-controls`. Panel `px-5 pb-5 text-sm text-slate-700 space-y-3`, height animation via `grid-rows-[0fr]→[1fr]` transition. Keep first FormulaDisclosure open by default.

### 4.13 Skeleton, Spinner, Empty, Error
- **Skeleton:** `relative overflow-hidden rounded-md bg-slate-100` with shimmer overlay `before:absolute before:inset-0 before:-translate-x-full before:animate-[cc-shimmer_1.4s_infinite] before:bg-gradient-to-r before:from-transparent before:via-white/70 before:to-transparent`. Provide shape-matched skeletons for KPI tiles, table rows, gauge.
- **Spinner:** SVG ring 16/20/24 px, `animate-[cc-spin_0.8s_linear_infinite]`, `text-current`, `aria-hidden` (status text elsewhere).
- **EmptyState:** centered inside a `Card demo`-style area: icon in `h-12 w-12 rounded-full bg-brand-50 text-brand-700` circle, H3, one-sentence help `text-sm text-slate-600 max-w-sm`, single primary/secondary action.
- **ErrorState:** same layout with `bg-danger-bg text-danger-solid` icon circle; message states *what happened* and *what to do*; always offers the escape hatch ("Use sample data").

### 4.14 Progress bar (score components)
Track `h-2 rounded-full bg-slate-100`; fill `h-2 rounded-full bg-brand-600` (width = score %, transition `width 700ms ease-out`); unavailable: striped track `bg-[repeating-linear-gradient(45deg,#E2E8F0,#E2E8F0_6px,#F1F5F9_6px,#F1F5F9_12px)]` + "Not enough data". Always show the numeric value on the right (`tabular-nums`) and set `role="progressbar" aria-valuenow aria-valuemin=0 aria-valuemax=100 aria-label="Inventory efficiency score"`.

---

## 5. Domain components (CircularCredit-specific)

### 5.1 ScoreGauge (hero)
- Container: `Card elevated` (`rounded-2xl shadow-md`), `p-6`, centered content.
- SVG `viewBox="0 0 200 120"`, `width 100%`, `max-w-[280px]`. Semicircle path `M 20 100 A 80 80 0 0 1 180 100`.
- Track: stroke `#E2E8F0`, width 14, `stroke-linecap="round"`.
- Progress: same path, stroke = tier color (§2.1), width 14, round cap, `stroke-dasharray = 251.33` (π×80), `stroke-dashoffset = 251.33 × (1 − score/100)`, transition `stroke-dashoffset 700ms cubic-bezier(0.2,0,0,1)`.
- Ticks (optional): at 40, 60, 80 as small 2 px lines `#CBD5E1` with captions below the arc (`text-xs text-slate-500`, marked `aria-hidden`).
- Center text (absolute over SVG): score in Display style (`text-4xl font-bold tabular-nums`), beneath `/ 100` in `text-sm text-slate-600`.
- Below: tier badge, then `Provisional` badge when applicable, then caption "Prototype indicator — not a validated credit score" (`text-xs text-slate-600`).
- `total === null`: gauge track only, center text "—", caption "Not enough data".
- A11y: wrapper `role="img" aria-label="Circular Score 68.9 out of 100, tier Established, provisional"`. Value text is also present in DOM for screen readers.
- Provisional caveat: `Alert warning` below the gauge on the card: "Some data is missing for this demo profile, so this score uses the available components only."

### 5.2 ScoreBreakdown
`Card default`. Header: "How your score is built". Table-like list, one row per component (3 rows), each row: label (H3-sm `text-sm font-medium`) + weight caption ("40% weight · effective 50%") → progress bar (4.14) → right column: score (`font-semibold tabular-nums`), contribution (`text-xs text-slate-600` "+34.0 pts"). Unavailable row: `bg-slate-50` + `CircleDashed` icon + reason text. Footer (card footer): "Contributions may differ by 0.1 due to rounding."

### 5.3 ScoreDeltaCard (after confirmation)
`Card tinted` (`bg-brand-50 border-brand-200`) with `animate-[cc-fade-in_180ms]`, `role="status" aria-live="polite"`. Layout: left icon in `h-10 w-10 rounded-full bg-brand-700 text-white` (`TrendingUp`), center: line 1 "Circular Score **62.4 → 68.9**" (`text-lg font-semibold`, arrow `ArrowRight`), delta chip (`+6.5`, success style), line 2 explanation (`text-sm text-slate-700`): "Verified packaging recovery rose because 18.0 kg was confirmed. Other components did not change." Right: dismiss `X`. Include `Simulated` badge top-right to signal the confirmation was simulated.
No-change variant (already confirmed): `Alert info` "Already confirmed — score unchanged."

### 5.4 RiskTable row & reason cell
Reason cell: reason badge (4.3) + secondary line `text-xs text-slate-600` ("≈ 40 days of stock vs 30-day target"). Value-at-risk cell: bold, right-aligned, with tiny `Estimate` caption on header (not per row). Row expand shows the calculation trace (see 4.7) in the Mono style with labels left and values right, plus an "Assumptions used" chip row (`Badge demo`: "Target cover 30 days", "Expiry window 60 days").

### 5.5 RecommendationCard
`Card default p-4`, left accent `border-l-4 border-l-brand-700` (changes to `border-l-warning-solid` for expiry type). Header: product name (H3) + reason badge. Body: action sentence `text-sm text-slate-800`. "Based on" mini list: `dl` with 2–3 facts (`text-xs text-slate-600`, values `tabular-nums text-slate-900`). Footer chip `Estimate`. Grid: `grid gap-4 md:grid-cols-2`.

### 5.6 AiExplanation panel
`Card default`; header with sparkle icon `Sparkles` + "Plain-language explanation"; button `secondary` "Explain in plain language". Result area `bg-slate-50 rounded-lg p-4 text-sm leading-6`. Source badge: AI → `Badge` `bg-sim-bg text-sim-text` "AI-written from calculated results"; template → `demo` badge "Template explanation". Disclaimer `text-xs text-slate-600`: "Informational only. Please check against your own records." Loading: 3 skeleton lines. Visually separated from calculated findings by a divider and different background.

### 5.7 HandoffForm card
`Card default`, two-column grid on md (`md:grid-cols-2 gap-4`): Material select, Weight (kg) with "kg" adornment, Date, Note (spans 2 columns). Submit `primary lg` right-aligned. On success: form resets (except material), new row highlighted for 2 s (`bg-brand-50` fade out), toast success "Handoff recorded as Pending."

### 5.8 Handoff row/card
Layout: date · material (with 8 px color dot from the material map) · weight (`font-semibold tabular-nums`, `Recorded` badge in header only) · status badge · action. Pending action: `simulated` button "Simulate recycler confirmation" with `FlaskConical` icon + helper text under row on mobile "Demo only". Confirmed: `text-xs text-slate-600` "Verified by Demo Recycler (simulated) · 12 Nov 2026, 14:03" + `Simulated` badge. Pending rows use a subtle left border `border-l-2 border-l-warning-solid`; confirmed rows `border-l-success-solid`.

### 5.9 Financing — LoanControls
`Card default`. Amount: large numeric (Money-lg) with ₦ prefix input, slider below, min/max captions. Tenure: segmented control. Helper "Illustrative limit: ₦620,000" with `Illustrative` badge.

### 5.10 Financing — ScenarioCard (two side by side)
- Baseline: `Card default`. Circular: `Card elevated` + 2 px top border `border-t-2 border-t-brand-700` (differentiates without implying "better = real").
- Header: scenario name (H3), score chip ("Score 52.1"), `Provisional` badge if needed, `Illustrative` badge.
- Body rows (`dl` with `flex justify-between py-2 border-b border-slate-100`): Principal · Monthly rate (simple interest) `3.30% / month` · Interest · Processing fee (1%) · **Total repayment** (last row: `text-2xl font-bold tabular-nums`, no border, `pt-3`).
- Footer: "Illustrative — not a credit offer." caption.
- Grid: `grid gap-4 md:grid-cols-2`; on mobile Circular card comes **second** (after Baseline).

### 5.11 Financing — ComparisonSummary
`Card elevated` full width: left big delta (`text-3xl font-bold text-success-text` when savings > 0 e.g. "₦2,400 lower"), sub "total repayment vs baseline (illustrative)". Right: rate delta "−0.30 percentage points / month". Zero-delta state: neutral slate text and guidance "Confirm a packaging handoff to see the circular scenario change." Always include `Illustrative` badge.

### 5.12 FormulaDisclosure
`Disclosure` with Mono block showing substituted numbers:
```
interest = ₦200,000 × 3.30% × 2 months = ₦13,200
fee      = ₦200,000 × 1.00%            = ₦2,000
total    = ₦200,000 + ₦13,200 + ₦2,000 = ₦215,200
```
Right-align numbers using `tabular-nums` and a grid (`grid grid-cols-[auto_1fr_auto]`). Footnote: "Simple interest, monthly rate basis, 30-day periods. This is not an APR."

### 5.13 Impact ledger
Three stacked `Card`s, each with a colored 4 px top accent and badge in the header:
| Section | Accent | Badge |
|---|---|---|
| Recorded | `border-t-brand-700` | `recorded` |
| Calculated estimate | `border-t-info-solid` | `estimate` |
| Illustrative projection | `border-t-illus-solid` + dashed border | `illustrative` |
Inside: compact table or KPI row. Final note card (`Alert demo`): "No CO₂e figures are shown because no reviewed emission factor is included in this prototype."

### 5.14 MaterialChart (Recharts)
`ResponsiveContainer height 240`; `BarChart` with `barSize 28`, `radius [6,6,0,0]`; grid `stroke="#E2E8F0" strokeDasharray="3 3" vertical={false}`; axis text `fill="#475569" fontSize={12}`; axis lines `#CBD5E1`; value labels on top of bars (`fill #0F172A`, 12 px, `tabular-nums`); tooltip custom: `bg-white border border-slate-200 rounded-lg shadow-lg px-3 py-2 text-xs`. Colors from material map. Accessible: wrapper `role="img" aria-label="Confirmed packaging by material, kg"` + a visually-hidden table (`sr-only`) with the same data. Empty: `EmptyState` "No confirmed handoffs yet."

### 5.15 ActivityFeed
Vertical list `divide-y`; each item: 32 px circle icon (status color bg/text), text line `text-sm`, timestamp `text-xs text-slate-600`; `Simulated` badge on verification events.

### 5.16 CSV preview
Two summary chips: "Accepted 16" (success style) and "Rejected 3" (danger style, hidden if 0). Accepted rows: Table (4.7) limited to 10 rows with "Showing 10 of N". Rejected rows: separate table with a `bg-danger-bg/40` header tint and error list per row (`ul` `text-sm text-danger-text`). Warnings in a warning `Alert`. Sticky action bar at the bottom on mobile (`fixed inset-x-0 bottom-0 bg-white border-t shadow-lg p-3`) with the "Run analysis" primary button.

---

## 6. Page layout templates

**Page shell:** `DemoBanner` → `AppHeader` → `NavTabs` → `<main class="mx-auto w-full max-w-6xl px-4 sm:px-6 lg:px-8 py-6 md:py-8 space-y-6 md:space-y-8">` → `Footer`.
**Page header block:** H1 + one-line description (`text-slate-600 max-w-prose`) + right-side actions; bottom margin `mb-2`.
**Section header:** Overline eyebrow (optional) + H2 + optional right action link.
**Overview grid:** see §2.10. **Analyzer:** data-source card → (preview) → summary strip → RiskTable → recommendations → AI panel. **Actions:** form (left, `lg:col-span-5`) + list (right, `lg:col-span-7`); delta card above both when present. **Financing:** disclaimer → controls → two scenarios → comparison → formula. **Impact:** ledger → chart → methodology accordions (`id="methodology"` anchor).

---

## 7. Content & voice

- Tone: friendly, plain, precise. "Stock may not sell before expiry," not "Expiry-adjusted velocity risk."
- Currency `₦1,234,567`; weights `18.0 kg`; rates `3.30% / month`; dates `12 Nov 2026`.
- Verbs on buttons: "Record handoff", "Run analysis", "Simulate recycler confirmation", "Reset demo", "Explain in plain language".
- Forbidden words/phrases: "APR", "approved", "loan offer", "you qualify", "wallet balance", "verified by recycler" (say "confirmed (simulated)"), any CO₂e claim.
- Error messages: say what happened + what to do. e.g. "Row 7: quantity_on_hand must be 0 or more. Fix the value and upload again, or use the sample data."
- Empty states: one sentence + one action.

---

## 8. Accessibility checklist (component level)
- Contrast ≥ 4.5:1 text, ≥ 3:1 for UI boundaries (inputs use `slate-300` borders on white = 1.6:1 — **compensate** with the `slate-400` hover and always-visible labels; for form controls that rely on the border alone (slider track, checkbox) use `slate-400` (`#94A3B8`) to reach 3:1).
- All interactive elements ≥ 44 × 44 px on touch widths (use padding, not size, where visual weight must stay small).
- Keyboard: tab order follows visual order; Esc closes dialogs/tooltips/menus; arrow keys on segmented control and slider.
- Live regions: toasts (`status`/`alert`), score delta (`status`), CSV parse results (`status`).
- Tables: `<caption class="sr-only">`, `scope` on headers, `aria-sort` on sortable columns.
- Charts: text alternative + data table.
- Don't convey status by color alone: every badge has icon + text.
- Respect `prefers-reduced-motion`.
- Language: `<html lang="en">`.

---

## 9. Reference code (copy/adapt)

### 9.1 `components/ui/Button.tsx`
```tsx
import * as React from "react";
import { cn } from "@/lib/cn";
import { Spinner } from "./Spinner";

type Variant = "primary" | "secondary" | "tertiary" | "simulated" | "danger" | "link";
type Size = "sm" | "md" | "lg";

const variants: Record<Variant, string> = {
  primary: "bg-brand-700 text-white shadow-xs hover:bg-brand-800 active:bg-brand-900 active:translate-y-px",
  secondary: "bg-white text-slate-900 border border-slate-300 shadow-xs hover:bg-slate-50 hover:border-slate-400 active:bg-slate-100 active:translate-y-px",
  tertiary: "bg-transparent text-brand-700 hover:bg-brand-50 active:bg-brand-100",
  simulated: "bg-sim-bg text-sim-text border border-sim-border hover:bg-indigo-100",
  danger: "bg-danger-solid text-white shadow-xs hover:bg-red-800",
  link: "text-brand-700 underline underline-offset-4 hover:text-brand-800 px-0 h-auto",
};
const sizes: Record<Size, string> = {
  sm: "h-9 px-3 text-sm gap-1.5",
  md: "h-10 px-4 text-sm gap-2",
  lg: "h-11 px-5 text-base gap-2",
};

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: Variant; size?: Size; loading?: boolean; iconOnly?: boolean;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant = "primary", size = "md", loading, iconOnly, disabled, children, ...props }, ref) => (
    <button
      ref={ref}
      disabled={disabled || loading}
      aria-busy={loading || undefined}
      className={cn(
        "inline-flex items-center justify-center rounded-lg font-medium whitespace-nowrap select-none",
        "transition-colors duration-[120ms] ease-out",
        "focus-visible:outline-none focus-visible:ring-[3px] focus-visible:ring-brand-700/35 focus-visible:ring-offset-2 focus-visible:ring-offset-white",
        "disabled:opacity-50 disabled:pointer-events-none",
        variants[variant], variant !== "link" && sizes[size],
        iconOnly && "px-0 aspect-square",
        className
      )}
      {...props}
    >
      {loading && <Spinner size={16} />}
      {children}
    </button>
  )
);
Button.displayName = "Button";
```

### 9.2 `components/ui/Card.tsx`
```tsx
import * as React from "react";
import { cn } from "@/lib/cn";

type CardVariant = "default" | "interactive" | "elevated" | "tinted" | "demo" | "flat";
const variants: Record<CardVariant, string> = {
  default: "bg-surface border border-slate-200 rounded-xl shadow-xs",
  interactive: "bg-surface border border-slate-200 rounded-xl shadow-xs transition-shadow duration-[180ms] hover:shadow-sm hover:border-slate-300 focus-within:ring-[3px] focus-within:ring-brand-700/35 cursor-pointer",
  elevated: "bg-surface border border-slate-200 rounded-2xl shadow-md",
  tinted: "bg-brand-50 border border-brand-200 rounded-xl",
  demo: "bg-white border border-dashed border-slate-300 rounded-xl",
  flat: "bg-slate-50 border border-slate-200 rounded-lg",
};

export function Card({ variant = "default", className, ...p }: React.HTMLAttributes<HTMLDivElement> & { variant?: CardVariant }) {
  return <div className={cn(variants[variant], className)} {...p} />;
}
export const CardHeader = ({ className, ...p }: React.HTMLAttributes<HTMLDivElement>) =>
  <div className={cn("flex items-start justify-between gap-3 px-4 pt-4 sm:px-5 sm:pt-5 pb-3", className)} {...p} />;
export const CardTitle = ({ className, ...p }: React.HTMLAttributes<HTMLHeadingElement>) =>
  <h3 className={cn("text-base font-semibold text-slate-900", className)} {...p} />;
export const CardDescription = ({ className, ...p }: React.HTMLAttributes<HTMLParagraphElement>) =>
  <p className={cn("mt-0.5 text-sm text-slate-600", className)} {...p} />;
export const CardBody = ({ className, ...p }: React.HTMLAttributes<HTMLDivElement>) =>
  <div className={cn("px-4 pb-4 sm:px-5 sm:pb-5", className)} {...p} />;
export const CardFooter = ({ className, ...p }: React.HTMLAttributes<HTMLDivElement>) =>
  <div className={cn("px-4 py-3 sm:px-5 bg-slate-50 border-t border-slate-200 rounded-b-xl text-sm text-slate-600", className)} {...p} />;
```

### 9.3 `components/ui/StatusBadge.tsx`
```tsx
import { Clock, CheckCircle2, XCircle, ClipboardCheck, Sigma, FlaskConical, Lightbulb, Beaker, CircleDashed } from "lucide-react";
import { cn } from "@/lib/cn";

const map = {
  pending:      { label: "Pending",      Icon: Clock,          cls: "bg-warning-bg text-warning-text border-warning-border" },
  confirmed:    { label: "Confirmed",    Icon: CheckCircle2,   cls: "bg-success-bg text-success-text border-success-border" },
  rejected:     { label: "Rejected",     Icon: XCircle,        cls: "bg-danger-bg text-danger-text border-danger-border" },
  recorded:     { label: "Recorded",     Icon: ClipboardCheck, cls: "bg-brand-50 text-brand-800 border-brand-200" },
  estimate:     { label: "Estimate",     Icon: Sigma,          cls: "bg-info-bg text-info-text border-info-border" },
  simulated:    { label: "Simulated",    Icon: FlaskConical,   cls: "bg-sim-bg text-sim-text border-sim-border" },
  illustrative: { label: "Illustrative", Icon: Lightbulb,      cls: "bg-illus-bg text-illus-text border-illus-border border-dashed" },
  demo:         { label: "Demo data",    Icon: Beaker,         cls: "bg-demo-bg text-demo-text border-demo-border border-dashed" },
  provisional:  { label: "Provisional",  Icon: CircleDashed,   cls: "bg-warning-bg text-warning-text border-warning-border border-dashed" },
} as const;

export type StatusVariant = keyof typeof map;

export function StatusBadge({ variant, label, className }: { variant: StatusVariant; label?: string; className?: string }) {
  const { label: defaultLabel, Icon, cls } = map[variant];
  return (
    <span className={cn("inline-flex items-center gap-1 rounded-full border px-2.5 py-0.5 text-xs font-medium leading-5 whitespace-nowrap", cls, className)}>
      <Icon size={14} strokeWidth={1.75} aria-hidden="true" />
      {label ?? defaultLabel}
    </span>
  );
}
```

### 9.4 `components/ui/Field.tsx` (+ input style constant)
```tsx
import * as React from "react";
import { AlertCircle } from "lucide-react";
import { cn } from "@/lib/cn";

export const inputCls =
  "h-10 w-full rounded-lg border border-slate-300 bg-white px-3 text-sm text-slate-900 shadow-xs " +
  "placeholder:text-slate-500 hover:border-slate-400 " +
  "focus-visible:outline-none focus-visible:border-brand-700 focus-visible:ring-[3px] focus-visible:ring-brand-700/35 " +
  "disabled:bg-slate-100 disabled:text-slate-500 aria-[invalid=true]:border-danger-solid aria-[invalid=true]:ring-red-600/30";

export function Field({ id, label, required, helper, error, children, className }: {
  id: string; label: string; required?: boolean; helper?: string; error?: string;
  children: React.ReactNode; className?: string;
}) {
  return (
    <div className={cn("space-y-1.5", className)}>
      <label htmlFor={id} className="block text-sm font-medium text-slate-900">
        {label}
        {required && (<><span aria-hidden className="ml-0.5 text-danger-solid">*</span><span className="sr-only"> (required)</span></>)}
      </label>
      {children}
      {helper && !error && <p id={`${id}-help`} className="text-xs text-slate-600">{helper}</p>}
      {error && (
        <p id={`${id}-err`} role="alert" className="flex items-start gap-1.5 text-sm text-danger-text">
          <AlertCircle size={16} className="mt-0.5 shrink-0" aria-hidden /> {error}
        </p>
      )}
    </div>
  );
}
```
Usage: `<input id="weight" className={inputCls} aria-invalid={!!err} aria-describedby={err ? "weight-err" : "weight-help"} />`.

### 9.5 `components/overview/ScoreGauge.tsx` (arc math)
```tsx
const L = Math.PI * 80; // 251.33
export function ScoreGauge({ score, tierColor }: { score: number | null; tierColor: string }) {
  const offset = score === null ? L : L * (1 - Math.min(100, Math.max(0, score)) / 100);
  return (
    <div className="relative mx-auto w-full max-w-[280px]">
      <svg viewBox="0 0 200 120" className="w-full" aria-hidden="true">
        <path d="M 20 100 A 80 80 0 0 1 180 100" fill="none" stroke="#E2E8F0" strokeWidth="14" strokeLinecap="round" />
        <path d="M 20 100 A 80 80 0 0 1 180 100" fill="none" stroke={tierColor} strokeWidth="14" strokeLinecap="round"
              strokeDasharray={L} strokeDashoffset={offset}
              style={{ transition: "stroke-dashoffset 700ms cubic-bezier(0.2,0,0,1)" }} />
      </svg>
      <div className="absolute inset-x-0 bottom-1 text-center">
        <div className="text-4xl font-bold tracking-tight tabular-nums text-slate-900">{score === null ? "—" : score.toFixed(1)}</div>
        <div className="text-sm text-slate-600">{score === null ? "Not enough data" : "/ 100"}</div>
      </div>
    </div>
  );
}
```

---

## 10. Do / Don't

| Do | Don't |
|---|---|
| Use `border + shadow-xs` for cards | Stack heavy shadows or use shadow-lg on cards |
| Use amber/slate for risk and caution | Use red for risk flags or low scores |
| Put a badge next to every estimate/simulated value | Show a number without its status |
| Use `tabular-nums` on all figures | Mix proportional digits in tables |
| Keep one primary button per section | Fill a screen with teal buttons |
| Show "Not enough data" for missing values | Show `0` or `100` for missing values |
| Use tokens (`bg-brand-700`) | Hard-code hex values in components |
| Pair color with icon + text | Convey status by color alone |
| Keep copy plain and short | Use sustainability/finance jargon |

---

## 11. Implementation order for the agent
1. Add fonts (`next/font` Inter), `globals.css` (§3), `lib/cn.ts`.
2. Build primitives: `Button`, `Card*`, `StatusBadge`, `Badge`, `Field`+inputs, `Alert`, `Spinner`, `Skeleton`, `Tooltip`, `Toast`, `Dialog`, `Disclosure`, `Table` helpers, `EmptyState`, `ErrorState`, `Progress`.
3. Build layout: `DemoBanner`, `AppHeader`, `NavTabs`, `PersistenceChip`, `MerchantSwitcher`, `Footer`.
4. Create a hidden `/design` route (dev-only, `notFound()` in production) that renders every component in every state — use it as the visual QA page and for screenshot checks at 375 px and 1280 px.
5. Build domain components (§5) against the real data layer from the implementation guide.
6. Run the accessibility checklist (§8) before the final QA phase.

**Done when:** the `/design` page shows all components in default/hover/focus/disabled/loading/error states; every text/background pair passes AA; no component contains a raw hex value except the chart/gauge constants defined in §2.1; the full journey is usable at 375 px width with keyboard only.
