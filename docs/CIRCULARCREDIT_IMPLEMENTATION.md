# CircularCredit — Implementation Guide for the AI Coding Agent

> **Audience:** an AI coding agent (Claude Code, Cursor, Codex, etc.) building this project end to end.
> **Source of truth for product intent:** `CircularCredit 24-Hour Hackathon MVP PRD v2.0` (attached/in repo as `docs/PRD.md`).
> **This file:** the exact build plan. Where the PRD left "Open Decisions", this file **makes the decision**. Follow this file; do not re-open those decisions.

---

## 0. How to use this document (read first)

### 0.1 Operating rules (non-negotiable)

1. **Build in phase order (Phase 1 → Phase 14).** Do not start a phase until the previous phase's *Done when* checks pass.
2. **After every phase:** run `npm run lint`, `npm run test`, and `npm run build`. Fix failures before moving on. Then `git commit -m "phase N: <title>"`.
3. **P0 only.** The feature set is frozen. Do not add auth, real payments, OCR, ML models, CO₂e figures, admin portals, or notifications. If something seems missing, check §1 and §2 first, then record the question in `docs/DECISIONS.md` and pick the simplest option.
4. **All business logic lives in `lib/analytics/`** as pure, unit-tested functions. UI components must never re-implement a formula or hard-code a derived number.
5. **All tunable numbers live in `lib/analytics/constants.ts`.** The Methodology page reads from this file so docs and code can never diverge.
6. **Honesty labelling is a feature.** Everywhere a score, rate, limit, wallet-like number, or estimate appears, it must be labelled (see §3.4). Never describe the product as a lender, loan approval, or payment product.
7. **Never expose secrets in the browser.** Only `NEXT_PUBLIC_*` variables are browser-safe. The Supabase **service-role key is never used anywhere in this project**. The AI API key is used only in a server route.
8. **The demo must work offline from the database.** If Supabase is unreachable, the seeded demo must still run end to end using the local fallback repository (Phase 6).
9. **Keep it simple.** Prefer fewer files and plain React state/context over extra libraries.
10. If you must deviate from this document, write a one-paragraph entry in `docs/DECISIONS.md` (what, why, impact).

### 0.2 Tech stack (fixed)

| Concern | Choice |
|---|---|
| Framework | Next.js (latest stable, App Router), TypeScript `strict: true` |
| Styling | Tailwind CSS (whatever `create-next-app` installs) |
| Charts | Recharts |
| Persistence | Supabase Postgres via `@supabase/supabase-js` (anon/publishable key only) |
| CSV parsing | `papaparse` |
| Validation | `zod` (API route input, form input) |
| Icons | `lucide-react` |
| Tests | `vitest` (unit); optional Playwright smoke test at the end |
| AI explanation | Server route `/api/explain` using `@anthropic-ai/sdk`; deterministic template fallback |
| Hosting | Vercel (frontend) + Supabase (DB) |

### 0.3 Glossary of units and conventions

- Currency: **NGN**, always formatted with `formatNgn()` → `₦1,234,567` (no decimals).
- Mass: **kg**, formatted to max 2 decimals.
- Dates: ISO `YYYY-MM-DD` in storage; display as `12 Nov 2026`.
- Percent rates are stored as **basis points (bps)** integers to avoid floating-point drift. 100 bps = 1.00 %.
- Money results are integers (NGN), rounded with `Math.round` at each line item.

---

## 1. Decisions that resolve the PRD's "Open Decisions" (§19)

These are final.

| PRD open decision | Resolution |
|---|---|
| Score component mapping | See §1.1 |
| Missing-data behavior | Component marked **unavailable**; total is a **provisional** score renormalized over available component weights, with a visible caveat. Never treat missing as 100 or 0. |
| Financing schedule & rate basis | See §1.2 (simple interest, monthly rate basis, no APR claim) |
| CO₂e | **Omitted entirely** from the MVP. Show kg collected and NGN estimates only. |
| Supabase persistence scope | Persist: handoffs, verification events, score snapshots, analyses, loan scenarios. Seed: merchants, inventory. Uploaded CSV rows are **not** persisted (privacy); only an input summary is. |
| CSV schema | Frozen in §1.3 |
| Demo dataset name | **"CircularCredit Demo Dataset v1 (fictional)"**. Shown in the footer and on the Methodology page. |
| Auth | None. Per-browser **demo session id** (UUID in `localStorage`) isolates each judge's writes (see Phase 4). |

### 1.1 Calculation method (exact)

All constants live in `lib/analytics/constants.ts`.

**Inventory formulas (per SKU)**

```
avgDailySales          = unitsSold30d / 30
daysOfCover            = quantityOnHand * 30 / unitsSold30d          (null if unitsSold30d == 0)
targetStock            = unitsSold30d * TARGET_STOCK_COVER_DAYS / 30  (TARGET_STOCK_COVER_DAYS = 30)
excessUnits            = min(qty, ceil(max(0, qty - targetStock)))
```

Expiry rule (only when `daysToExpiry` is provided **and** `< EXPIRY_THRESHOLD_DAYS` = 60):

```
sellableBeforeExpiry   = unitsSold30d * daysToExpiry / 30
expiryRiskUnits        = min(qty, ceil(max(0, qty - sellableBeforeExpiry)))
```

Overlap rule (no double counting):

```
atRiskUnits            = max(excessUnits, expiryRiskUnits)   // NOT the sum
valueAtRiskNgn         = atRiskUnits * unitCostNgn
```

Special cases:
- `unitsSold30d == 0` and `qty > 0` → reason `NO_SALES` (dead stock). `daysOfCover = null` (shown as "No sales in 30 days"). `targetStock = 0`, so all units are at risk.
- `daysToExpiry == 0` → treated as expiring today (`sellableBeforeExpiry = 0`, all units at risk).
- Floating-point guard: round every intermediate to 6 decimals (`r6`) **before** `ceil`.
- A SKU is flagged iff `atRiskUnits > 0`.

**Reasons & primary reason**
- Reasons array may contain `EXCESS_STOCK`, `EXPIRY_RISK`, `NO_SALES`.
- Primary: `NO_SALES` if no sales; else `EXPIRY_RISK` if `expiryRiskUnits >= excessUnits && expiryRiskUnits > 0`; else `EXCESS_STOCK`.

**Portfolio metrics**
```
totalInventoryValueNgn = Σ qty * unitCost
valueAtRiskNgn         = Σ valueAtRiskNgn (flagged SKUs)
inventoryRiskRatio     = valueAtRiskNgn / totalInventoryValueNgn   (null if total value == 0)
monthlyCogsNgn         = Σ unitsSold30d * unitCost
packagingGeneratedKg   = Σ unitsSold30d * packagingWeightKgPerUnit   (only SKUs with weight > 0; null if none)
```
**Assumption (must be labelled):** monthly restock units ≈ units sold in the last 30 days, so packaging generated per month ≈ `unitsSold30d × weight per unit`.

**Circular Score components (each 0–100, rounded to 1 decimal)**

| Component | Weight | Mapping |
|---|---|---|
| Operating proxy | 40 % | `operatingProxyPct` (demo "on-time supplier payment rate", 0–100) used directly. `null` → unavailable. |
| Inventory efficiency | 30 % | `100 × (1 − inventoryRiskRatio / 0.40)`, clamped 0–100. (0 % at-risk → 100; ≥ 40 % at-risk → 0.) `null` ratio → unavailable. |
| Verified circular activity | 30 % | `rate = confirmedKg / packagingGeneratedKg`; `100 × rate / 0.50`, clamped 0–100 (target diversion rate 50 % of generated packaging = 100). `packagingGeneratedKg` null/0 → unavailable. |

```
availableWeight  = Σ weights of available components
effectiveWeight  = weight / availableWeight
Total            = round1( Σ effectiveWeight_i × componentScore_i )
provisional      = (any component unavailable)
```
Only **confirmed** handoffs count toward `confirmedKg`. Pending/rejected = 0.

**Tiers (illustrative, not lender bands):** `<40 Starter`, `40–59.9 Developing`, `60–79.9 Established`, `≥80 Leading`.

### 1.2 Illustrative financing schedule (exact)

- **Simple interest, monthly rate basis.** Tenures are exactly 30/60/90 days = 1/2/3 periods (no partial months).
- `monthlyRateBps = round(450 − 1.5 × score)` → score 0 ⇒ 4.50 %/month; score 100 ⇒ 3.00 %/month.
- `interestNgn  = round(principal × monthlyRateBps × periods / 10_000)`
- `feeNgn       = round(principal × 100 / 10_000)` (flat 1.00 % processing fee, same in both scenarios, disclosed)
- `totalRepaymentNgn = principal + interestNgn + feeNgn`
- **Baseline scenario** = score computed with `confirmedKg = 0` (i.e., no verified circular activity credited).
- **Circular-improvement scenario** = current score (with confirmed handoffs).
- `savingsNgn = baseline.total − circular.total`.
- **Illustrative limit** (same in both scenarios): `floor(monthlyCogsNgn × 0.35 / 10_000) × 10_000`.
- Slider: min ₦50,000, step ₦10,000, max = illustrative limit. Tenure options: 30, 60, 90.
- Never use the word "APR". Say "monthly rate (simple interest)". Always show: **"Illustrative scenario — not a credit offer. No lender has approved this."**

**Golden example (use as a unit test):** principal 200,000; 60 days; score 80 → rate 330 bps; interest = 13,200; fee = 2,000; total = 215,200. Same with score 40 → 390 bps; interest 15,600; fee 2,000; total 217,600; savings = 2,400.

### 1.3 CSV schema (frozen)

Header row (case-insensitive, trimmed; extra columns ignored with a warning):

```
sku,product_name,category,quantity_on_hand,units_sold_30d,unit_cost_ngn,days_to_expiry,packaging_material,packaging_weight_kg_per_unit
```

| Column | Required | Rule |
|---|---|---|
| sku | yes | non-empty string, unique within file (duplicates rejected, first kept) |
| product_name | yes | non-empty |
| category | yes | non-empty |
| quantity_on_hand | yes | integer ≥ 0 |
| units_sold_30d | yes | integer ≥ 0 |
| unit_cost_ngn | yes | number > 0 |
| days_to_expiry | no | integer ≥ 0, or blank |
| packaging_material | no | one of `Cardboard/Cartons`, `PET Plastics`, `HDPE Containers`, `Glass`, or blank |
| packaging_weight_kg_per_unit | no | number > 0, or blank |

Limits: file ≤ 1 MB; ≤ 2,000 rows. Fatal errors (empty file, missing required headers, too large) block analysis. Row errors reject only that row. If only one of material/weight is given, accept the row but skip its packaging estimate (warning).

---

## 2. Target repository structure

```
circularcredit/
├─ app/
│  ├─ layout.tsx                      # root layout, fonts, metadata
│  ├─ page.tsx                        # redirect → /overview
│  ├─ api/explain/route.ts            # server-side AI explanation (Phase 10)
│  └─ (dashboard)/
│     ├─ layout.tsx                   # <DemoProvider>, header, nav, banners
│     ├─ overview/page.tsx
│     ├─ analyzer/page.tsx
│     ├─ circular-actions/page.tsx
│     ├─ financing/page.tsx
│     └─ impact/page.tsx
├─ components/
│  ├─ layout/ (AppHeader, NavTabs, DemoBanner, PersistenceChip, MerchantSwitcher, Footer)
│  ├─ ui/ (Card, Button, Badge, StatusBadge, Stat, EmptyState, ErrorState, Spinner, Toast, Tooltip, Disclosure)
│  ├─ overview/ (ScoreGauge, ScoreBreakdown, KpiGrid, NextActions, ActivityFeed)
│  ├─ analyzer/ (CsvUpload, CsvPreview, RiskTable, RecommendationCards, AiExplanation)
│  ├─ actions/ (HandoffForm, HandoffList, ScoreDeltaCard)
│  ├─ financing/ (LoanControls, ScenarioCard, ComparisonSummary, FormulaDisclosure)
│  └─ impact/ (LedgerTable, MaterialChart, MethodologySections, AssumptionsTable)
├─ lib/
│  ├─ analytics/
│  │  ├─ constants.ts
│  │  ├─ inventory.ts        # analyzeInventory()
│  │  ├─ score.ts            # computeScore()
│  │  ├─ loan.ts             # calculateLoan(), creditLimit()
│  │  ├─ financing.ts        # buildFinancingView()
│  │  ├─ csv.ts              # parseAndValidateCsv()
│  │  ├─ explain-template.ts # deterministic explanation fallback
│  │  ├─ format.ts           # formatNgn(), formatKg(), formatDate()
│  │  └─ __tests__/ (*.test.ts)
│  ├─ data/
│  │  ├─ repository.ts       # Repository interface + factory
│  │  ├─ supabase-repo.ts
│  │  ├─ local-repo.ts
│  │  └─ session.ts          # demo session id
│  ├─ supabase/client.ts
│  ├─ demo-data/ (merchants.ts, inventory-lekki.ts, inventory-ibadan.ts, handoffs.ts, index.ts)
│  └─ state/DemoProvider.tsx
├─ types/index.ts
├─ supabase/
│  ├─ migrations/0001_schema.sql
│  ├─ migrations/0002_rls_and_rpc.sql
│  └─ seed.sql                       # generated by scripts/generate-seed.ts
├─ scripts/generate-seed.ts
├─ data/ (sample-lekki-mini-mart.csv, sample-ibadan-care-pharmacy.csv, sample-invalid.csv)
├─ docs/ (PRD.md, METHODOLOGY.md, ARCHITECTURE.md, DEMO_SCRIPT.md, DECISIONS.md)
├─ .env.example
└─ README.md
```

---

## 3. Global UX / design requirements

### 3.1 Visual system
- **Palette (CSS variables in `globals.css`, mapped into Tailwind theme):** primary green `#0F766E`, primary-dark `#115E59`, accent amber `#D97706`, surface `#FFFFFF`, canvas `#F6F8F7`, text `#0F172A`, muted `#475569`, border `#E2E8F0`, danger `#B91C1C`, success `#15803D`. All text/background pairs must meet WCAG AA (4.5:1).
- **Font:** system UI stack or `next/font` Inter. Numbers in tables use `tabular-nums`.
- Cards: `rounded-xl`, 1 px border, subtle shadow. Max content width `max-w-6xl`, centered, `px-4 sm:px-6`.
- Responsive: single column < 768 px; nav becomes horizontally scrollable tabs on mobile. Tables become scrollable containers (`overflow-x-auto`) with sticky first column.

### 3.2 Accessibility
- Every input has a visible `<label>`; errors use `aria-describedby` and `role="alert"`.
- Score changes announce via an `aria-live="polite"` region.
- All interactive elements keyboard reachable with visible focus rings.
- Don't rely on color alone for status — always include text.

### 3.3 Plain-language copy (use these labels)
- `EXPIRY_RISK` → "Stock may not sell before expiry"
- `EXCESS_STOCK` → "More stock than you usually sell in 30 days"
- `NO_SALES` → "No sales recorded in 30 days"
- Circular Score component names: "Payment consistency (demo proxy)", "Inventory efficiency", "Verified packaging recovery".

### 3.4 Mandatory labels (create `<StatusBadge variant=…>`)
Variants: `pending`, `confirmed`, `rejected`, `recorded`, `estimate`, `simulated`, `illustrative`, `demo`, `provisional`.
- Persistent **DemoBanner** on every page: *"Prototype with fictional demo data. Scores, limits and rates are illustrative — not a credit offer. No real loans, payments or verified recycling."*
- **Simulated** badge on: recycler confirmation button, verification events, any ledger-like entry.
- **Estimate** badge on: value at risk, excess units, packaging generated, savings.
- **Recorded** badge on: confirmed/pending kg actually logged by the user.
- **Illustrative** badge on: financing limit, rates, repayments.
- Footer on every page: *"CircularCredit Demo Dataset v1 (fictional). Methodology v{METHODOLOGY_VERSION}. Hackathon prototype — 10Alytics Global Hackathon 2026."*

---

## PHASE 1 — Project setup (≈ 20 min)

**Goal:** a running skeleton with tooling.

**Steps**
1. `npx create-next-app@latest circularcredit --typescript --tailwind --eslint --app --no-src-dir --import-alias "@/*"`
2. Install deps:
   ```bash
   npm i @supabase/supabase-js papaparse zod lucide-react recharts clsx @anthropic-ai/sdk
   npm i -D @types/papaparse vitest @vitest/coverage-v8 tsx
   ```
3. `package.json` scripts: `"test": "vitest run"`, `"test:watch": "vitest"`, `"typecheck": "tsc --noEmit"`, `"seed:generate": "tsx scripts/generate-seed.ts"`.
4. `vitest.config.ts` with the `@` alias (`resolve.alias: { "@": path.resolve(__dirname, ".") }`), `environment: "node"`.
5. `tsconfig.json`: ensure `"strict": true`, `"noUncheckedIndexedAccess": true`.
6. Create `.env.example`:
   ```
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=        # publishable/anon key ONLY
   ANTHROPIC_API_KEY=                    # server-only, never NEXT_PUBLIC_
   AI_MODEL=                             # e.g. a current Claude Sonnet model id
   ```
7. Add `.env.local` to `.gitignore` (already default). Create empty folder skeleton from §2 (add `.gitkeep` where needed).
8. Copy the PRD into `docs/PRD.md`. Create `docs/DECISIONS.md` with a heading only.

**Done when:** `npm run dev` serves the default page; `npm run test` runs (no tests yet is OK — use `--passWithNoTests`); `npm run build` passes.

---

## PHASE 2 — Types and constants (≈ 20 min)

### 2.1 `types/index.ts`

```ts
export const MATERIALS = ["Cardboard/Cartons", "PET Plastics", "HDPE Containers", "Glass"] as const;
export type MaterialType = (typeof MATERIALS)[number];

export interface Merchant {
  id: string;                        // slug, e.g. "lekki-mini-mart"
  name: string;
  businessType: string;
  locationLabel: string;             // demo label only
  operatingProxyPct: number | null;  // 0-100 or null = not enough data
  operatingProxyLabel: string | null;
  dataPeriodStart: string;           // YYYY-MM-DD
  dataPeriodEnd: string;
}

export interface InventoryItem {
  sku: string;
  productName: string;
  category: string;
  quantityOnHand: number;
  unitsSold30d: number;
  unitCostNgn: number;
  daysToExpiry: number | null;
  packagingMaterial: MaterialType | null;
  packagingWeightKgPerUnit: number | null;
}

export type RiskReason = "EXCESS_STOCK" | "EXPIRY_RISK" | "NO_SALES";

export interface RiskItem {
  sku: string;
  productName: string;
  category: string;
  quantityOnHand: number;
  unitCostNgn: number;
  avgDailySales: number;
  daysOfCover: number | null;
  targetStock: number;
  excessUnits: number;
  sellableBeforeExpiry: number | null;
  expiryRiskUnits: number;
  atRiskUnits: number;
  valueAtRiskNgn: number;
  primaryReason: RiskReason;
  reasons: RiskReason[];
  explanation: string;               // deterministic, plain-language, includes the numbers
}

export interface Recommendation {
  sku: string;
  productName: string;
  type: RiskReason;
  action: string;                    // deterministic sentence
  facts: Record<string, number | string | null>;
}

export interface AnalysisMetrics {
  totalSkus: number;
  flaggedCount: number;
  totalInventoryValueNgn: number;
  valueAtRiskNgn: number;
  inventoryRiskRatio: number | null;
  monthlyCogsNgn: number;
  packagingGeneratedKg: number | null;
  packagingCoveredSkus: number;
}

export interface AnalysisResult {
  methodologyVersion: string;
  summary: string;
  riskItems: RiskItem[];             // sorted by valueAtRiskNgn desc
  recommendations: Recommendation[]; // top 5
  metrics: AnalysisMetrics;
  assumptions: string[];
}

export type HandoffStatus = "pending" | "confirmed" | "rejected";

export interface Handoff {
  id: string;
  merchantId: string;
  materialType: MaterialType;
  weightKg: number;
  handoffDate: string;
  status: HandoffStatus;
  note: string | null;
  isSeed: boolean;
  createdAt: string;
  confirmedAt: string | null;
  verifierLabel: string | null;
  isSimulatedVerification: boolean;
}

export interface ScoreComponent {
  key: "operating" | "inventory" | "circularity";
  label: string;
  weight: number;                    // nominal, e.g. 0.4
  effectiveWeight: number | null;    // renormalized; null if unavailable
  score: number | null;
  contribution: number | null;
  status: "available" | "unavailable";
  unavailableReason?: string;
}

export interface ScoreResult {
  total: number | null;
  tier: "Starter" | "Developing" | "Established" | "Leading" | null;
  provisional: boolean;
  components: ScoreComponent[];
  methodologyVersion: string;
}

export interface LoanQuote {
  principalNgn: number;
  tenureDays: 30 | 60 | 90;
  periods: number;
  scoreUsed: number;
  monthlyRateBps: number;
  interestNgn: number;
  feeNgn: number;
  totalRepaymentNgn: number;
}
```

### 2.2 `lib/analytics/constants.ts`

```ts
export const METHODOLOGY_VERSION = "1.0.0";

export const ANALYSIS = {
  TARGET_STOCK_COVER_DAYS: 30,   // demo assumption
  EXPIRY_THRESHOLD_DAYS: 60,     // demo assumption
  PERIOD_DAYS: 30,
  TOP_RECOMMENDATIONS: 5,
} as const;

export const SCORE = {
  WEIGHTS: { operating: 0.4, inventory: 0.3, circularity: 0.3 },
  INVENTORY_RISK_RATIO_FOR_ZERO: 0.4,
  TARGET_DIVERSION_RATE: 0.5,
  TIERS: [
    { min: 80, name: "Leading" },
    { min: 60, name: "Established" },
    { min: 40, name: "Developing" },
    { min: 0, name: "Starter" },
  ],
} as const;

export const LOAN = {
  BASE_RATE_BPS: 450,
  MAX_DISCOUNT_BPS: 150,
  FEE_BPS: 100,
  TENURES: [30, 60, 90] as const,
  MIN_PRINCIPAL_NGN: 50_000,
  STEP_NGN: 10_000,
  LIMIT_COGS_MULTIPLIER: 0.35,
  LIMIT_ROUND_NGN: 10_000,
} as const;

export const HANDOFF = {
  MAX_WEIGHT_KG: 10_000,
  MAX_BACKDATE_DAYS: 90,
  MAX_NOTE_LENGTH: 280,
  SIMULATED_VERIFIER_LABEL: "Demo Recycler (simulated)",
} as const;

export const CSV_LIMITS = { MAX_BYTES: 1_000_000, MAX_ROWS: 2000 } as const;
```

### 2.3 `lib/analytics/format.ts`
Implement `formatNgn(n)` using `Intl.NumberFormat("en-NG", { style: "currency", currency: "NGN", maximumFractionDigits: 0 })`; `formatKg(n)` (max 2 decimals + " kg"); `formatDate(iso)` (`12 Nov 2026`); `formatBps(bps)` → `3.30 %`; `formatNumber`.

**Done when:** types compile; constants import cleanly anywhere via `@/lib/analytics/constants`.

---

## PHASE 3 — Core analytics engine (pure functions + tests) (≈ 2 h)

> Write the tests **first** (or alongside). These modules are the credibility of the project.

### 3.1 `lib/analytics/inventory.ts`

```ts
import { ANALYSIS, METHODOLOGY_VERSION } from "./constants";
import type { InventoryItem, RiskItem, RiskReason, AnalysisResult, Recommendation } from "@/types";

const r6 = (n: number) => Math.round(n * 1e6) / 1e6;
const toUnits = (n: number) => Math.ceil(r6(n));

export function analyzeItem(item: InventoryItem, cfg = ANALYSIS): RiskItem | null {
  const qty = item.quantityOnHand;
  const sold = item.unitsSold30d;
  const dte = item.daysToExpiry;
  const noSales = sold === 0;

  const avgDailySales = r6(sold / 30);
  const daysOfCover = noSales ? null : r6((qty * 30) / sold);
  const targetStock = r6((sold * cfg.TARGET_STOCK_COVER_DAYS) / 30);
  const excessUnits = Math.min(qty, toUnits(Math.max(0, qty - targetStock)));

  let sellableBeforeExpiry: number | null = null;
  let expiryRiskUnits = 0;
  if (dte !== null && dte < cfg.EXPIRY_THRESHOLD_DAYS) {
    sellableBeforeExpiry = r6((sold * dte) / 30);
    expiryRiskUnits = Math.min(qty, toUnits(Math.max(0, qty - sellableBeforeExpiry)));
  }

  const atRiskUnits = Math.max(excessUnits, expiryRiskUnits);
  if (atRiskUnits === 0) return null;

  const reasons: RiskReason[] = [];
  if (noSales) reasons.push("NO_SALES");
  else if (excessUnits > 0) reasons.push("EXCESS_STOCK");
  if (expiryRiskUnits > 0) reasons.push("EXPIRY_RISK");

  const primaryReason: RiskReason = noSales
    ? "NO_SALES"
    : expiryRiskUnits > 0 && expiryRiskUnits >= excessUnits
      ? "EXPIRY_RISK"
      : "EXCESS_STOCK";

  const valueAtRiskNgn = Math.round(atRiskUnits * item.unitCostNgn);

  return {
    sku: item.sku, productName: item.productName, category: item.category,
    quantityOnHand: qty, unitCostNgn: item.unitCostNgn,
    avgDailySales, daysOfCover, targetStock, excessUnits,
    sellableBeforeExpiry, expiryRiskUnits, atRiskUnits, valueAtRiskNgn,
    primaryReason, reasons,
    explanation: "", // filled by buildExplanation(), see below
  };
}
```

Then implement in the same file:
- `buildExplanation(risk, cfg)` — returns deterministic text containing the numbers, e.g.
  - `EXCESS_STOCK`: `"You hold 960 units but sell about 24 per day (≈ 40 days of stock vs a 30-day target). About 240 units exceed the target, worth ₦31,200 at cost."`
  - `EXPIRY_RISK`: `"Expires in 28 days. At about 3 units/day you can sell ≈ 84 before expiry, leaving ≈ 96 units (₦105,600 at cost) unlikely to sell in time."`
  - `NO_SALES`: `"No sales were recorded in the last 30 days, so all 100 units (₦70,000 at cost) are treated as at risk."`
- `buildRecommendation(risk)` — top-5 by value. Templates:
  - `EXCESS_STOCK` → `"Pause or reduce the next order of {name}. Skip about {excessUnits} units of reorders to free ≈ {value} of cash."`
  - `EXPIRY_RISK` → `"Move {name} first (promote, bundle, or discount) — about {expiryRiskUnits} units may not sell in {dte} days."`
  - `NO_SALES` → `"Review {name}: no sales in 30 days. Consider return-to-supplier, a clearance price, or stopping reorders."`
  - `facts` must carry the raw numbers used.
- `analyzeInventory(items, cfg = ANALYSIS): AnalysisResult`:
  - Map → filter null → sort desc by `valueAtRiskNgn` (tie-break by sku).
  - Compute `metrics` per §1.1 (`packagingGeneratedKg` = `null` when no SKU has `packagingWeightKgPerUnit > 0`; round to 3 decimals).
  - `summary`: e.g. `"12 of 16 SKUs are flagged. About ₦640,000 (36 %) of inventory value is at risk."` (build from numbers only).
  - `assumptions`: array of strings generated from constants, e.g. `"Target stock cover is 30 days (demo assumption)."`, `"Expiry check applies to items expiring in under 60 days."`, `"Packaging per month is estimated as units sold in 30 days × weight per unit."`, `"Estimates are based on supplied data, not guaranteed outcomes."`
  - Empty `items` → return zeroed metrics, empty arrays, summary "No inventory data."

### 3.2 `lib/analytics/score.ts`

```ts
import { SCORE, METHODOLOGY_VERSION } from "./constants";
import type { ScoreResult, ScoreComponent } from "@/types";

const round1 = (n: number) => Math.round(n * 10) / 10;
const clamp = (n: number, lo = 0, hi = 100) => Math.min(hi, Math.max(lo, n));

export const operatingComponent = (pct: number | null) =>
  pct === null ? null : round1(clamp(pct));

export const inventoryComponent = (ratio: number | null) =>
  ratio === null ? null : round1(clamp(100 * (1 - ratio / SCORE.INVENTORY_RISK_RATIO_FOR_ZERO)));

export const circularityComponent = (confirmedKg: number, generatedKg: number | null) =>
  generatedKg === null || generatedKg <= 0
    ? null
    : round1(clamp((100 * (confirmedKg / generatedKg)) / SCORE.TARGET_DIVERSION_RATE));

export function tierFor(total: number) {
  return SCORE.TIERS.find((t) => total >= t.min)!.name;
}

export interface ScoreInput {
  operatingPct: number | null;
  inventoryRiskRatio: number | null;
  confirmedKg: number;               // ONLY confirmed handoffs
  packagingGeneratedKg: number | null;
}

export function computeScore(input: ScoreInput): ScoreResult { /* implement per §1.1 */ }
```

Implementation notes for `computeScore`:
- Build the three `ScoreComponent`s with labels from §3.3 and unavailable reasons: operating → `"Not enough payment history in this demo profile"`; inventory → `"No inventory value to evaluate"`; circularity → `"No packaging weight data to set a baseline"`.
- `availableWeight = Σ weight of available`. If `0` → `total: null, tier: null, provisional: true`.
- `effectiveWeight = weight / availableWeight`; `contribution = round1(effectiveWeight × score)`; `total = round1(Σ effectiveWeight × score)` (compute from the unrounded effectiveWeight × rounded component score).
- `provisional = components.some(c => c.status === "unavailable")`.
- Never default a missing component to 0 or 100.

### 3.3 `lib/analytics/loan.ts`

```ts
import { LOAN } from "./constants";
import type { LoanQuote } from "@/types";

export const monthlyRateBps = (score: number) =>
  Math.round(LOAN.BASE_RATE_BPS - (LOAN.MAX_DISCOUNT_BPS * score) / 100);

export function calculateLoan(principal: number, tenureDays: 30 | 60 | 90, score: number): LoanQuote {
  if (!Number.isFinite(principal) || principal <= 0) throw new Error("Principal must be positive");
  if (!LOAN.TENURES.includes(tenureDays)) throw new Error("Unsupported tenure");
  const periods = tenureDays / 30;
  const rate = monthlyRateBps(score);
  const interestNgn = Math.round((principal * rate * periods) / 10_000);
  const feeNgn = Math.round((principal * LOAN.FEE_BPS) / 10_000);
  return { principalNgn: principal, tenureDays, periods, scoreUsed: score, monthlyRateBps: rate,
           interestNgn, feeNgn, totalRepaymentNgn: principal + interestNgn + feeNgn };
}

export function creditLimit(monthlyCogsNgn: number) {
  const raw = Math.floor((monthlyCogsNgn * LOAN.LIMIT_COGS_MULTIPLIER) / LOAN.LIMIT_ROUND_NGN) * LOAN.LIMIT_ROUND_NGN;
  return Math.max(0, raw);
}
```

### 3.4 `lib/analytics/financing.ts`
`buildFinancingView({ merchant, analysis, confirmedKg, principal, tenureDays })` returns:
```ts
{
  available: boolean,                // false if circular score total is null
  limitNgn, minPrincipalNgn, stepNgn,
  baselineScore: ScoreResult,        // computeScore with confirmedKg = 0
  circularScore: ScoreResult,        // computeScore with actual confirmedKg
  baselineQuote: LoanQuote, circularQuote: LoanQuote,
  savingsNgn: number,                // baseline.total - circular.total
  rateDiffBps: number,
  notes: string[]                    // e.g. "No verified packaging yet, so both scenarios are identical."
}
```
Clamp `principal` into `[min, limit]`. If `limit < min`, return `available: false` with a note.

### 3.5 `lib/analytics/csv.ts`
`parseAndValidateCsv(text: string, byteSize: number)` using PapaParse (`header: true, skipEmptyLines: "greedy"`, header transform `trim().toLowerCase()`). Return:
```ts
{ fatalError: string | null, accepted: InventoryItem[], rejected: { row: number; sku: string | null; errors: string[] }[], warnings: string[], totalRows: number }
```
Rules exactly as §1.3. Row numbers are 1-based **excluding** the header, plus a note that the spreadsheet row = `row + 1`. Never throw — catch parser errors into `fatalError`. Strip a UTF-8 BOM. Accept `,` delimiter (let PapaParse auto-detect `;` too).

### 3.6 `lib/analytics/explain-template.ts`
`buildTemplateExplanation(analysis: AnalysisResult): string` — 3–5 short sentences: overall summary, top three flagged SKUs with reasons and numbers, one next action. Must only use numbers from `analysis`.

### 3.7 Unit tests (`lib/analytics/__tests__`)

**inventory.test.ts**
| Case | Input | Expected |
|---|---|---|
| Excess | qty 120, sold 30, cost 200, no expiry | avg 1, cover 120, target 30, excess 90, value ₦18,000, primary `EXCESS_STOCK` |
| Healthy | qty 40, sold 60 | `analyzeItem` returns `null` |
| Expiry | qty 50, sold 30, dte 20, cost 500 | sellable 20, expiryUnits 30, excess 20, atRisk **30** (max, not 50), value ₦15,000, primary `EXPIRY_RISK` |
| Expiry ignored | qty 50, sold 30, dte 90 | only excess (20) counted; no expiry units |
| Dead stock | qty 24, sold 0, cost 1000 | cover `null`, atRisk 24, value ₦24,000, `NO_SALES` |
| Expired today | qty 10, sold 30, dte 0, cost 100 | expiryUnits 10 |
| Float guard | qty 140, sold 140 (target exactly 140) | not flagged for excess |
| Empty list | `[]` | zero metrics, no throw |
| Packaging | 2 SKUs with weights, 1 without | generated kg sums only weighted SKUs; covered SKUs = 2 |
| Sorting | multiple | sorted by value desc |

**score.test.ts**
| Case | Expected |
|---|---|
| op 90, inv comp 80, circ 50 | total **75.0**, not provisional |
| op `null`, inv 80, circ 50 | total **65.0**, provisional, operating unavailable, effective weights 0.5/0.5 |
| ratio 0 → 100; 0.2 → 50; 0.4 → 0; 0.9 → 0 (clamp) | inventoryComponent |
| confirmed 25 / generated 100 → 50; 60/100 → 100 (clamp); generated `null` → `null` | circularityComponent |
| Pending ignored | caller passes only confirmed kg; test via integration helper |
| Tiers | 39.9 Starter, 40 Developing, 59.9 Developing, 60 Established, 80 Leading |
| All unavailable | total `null` |

**loan.test.ts**
- Golden example from §1.2 (score 80 and score 40).
- 30/60/90 days scale interest 1×/2×/3×.
- Fee identical across scores.
- Throws for ≤ 0 principal and tenure 45.
- `creditLimit(1_777_300)` → `620_000`.

**csv.test.ts**
- Valid file → all accepted. Empty string → `fatalError`. Missing `unit_cost_ngn` header → `fatalError` naming the column. Negative quantity row rejected with row number. Non-numeric cost rejected. Duplicate SKU rejected. Bad material rejected. Blank optional fields accepted. Extra column → warning. Header case/space variants accepted.

**financing.test.ts**
- With `confirmedKg = 0` baseline == circular (savings 0).
- With confirmed kg > 0 the circular rate is lower and `savingsNgn > 0`.
- Principal clamped to limit.

**Done when:** all tests pass; `npm run test -- --coverage` shows ≥ 90 % coverage on `lib/analytics`.

---

## PHASE 4 — Database schema, RLS, RPC (Supabase) (≈ 1 h)

> Create a Supabase project. Run the SQL below in the SQL editor (also save it as migration files). The agent should write these files; the human runs them.

### 4.1 `supabase/migrations/0001_schema.sql`

```sql
create extension if not exists "pgcrypto";

create table if not exists public.demo_merchants (
  id text primary key,                       -- slug
  name text not null,
  business_type text not null,
  location_label text not null,              -- demo label only
  operating_proxy_pct numeric check (operating_proxy_pct between 0 and 100),
  operating_proxy_label text,
  data_period_start date not null,
  data_period_end date not null,
  is_demo boolean not null default true,
  created_at timestamptz not null default now()
);

create table if not exists public.inventory_items (
  id uuid primary key default gen_random_uuid(),
  merchant_id text not null references public.demo_merchants(id) on delete cascade,
  sku text not null,
  product_name text not null,
  category text not null,
  quantity_on_hand integer not null check (quantity_on_hand >= 0),
  units_sold_30d integer not null check (units_sold_30d >= 0),
  unit_cost_ngn numeric not null check (unit_cost_ngn > 0),
  days_to_expiry integer check (days_to_expiry >= 0),
  packaging_material text check (packaging_material in ('Cardboard/Cartons','PET Plastics','HDPE Containers','Glass')),
  packaging_weight_kg_per_unit numeric check (packaging_weight_kg_per_unit > 0),
  unique (merchant_id, sku)
);

create table if not exists public.analyses (
  id uuid primary key default gen_random_uuid(),
  merchant_id text not null references public.demo_merchants(id) on delete cascade,
  session_id text not null,
  source_type text not null check (source_type in ('seeded','csv_upload')),
  input_summary_json jsonb not null,
  result_json jsonb not null,
  methodology_version text not null,
  created_at timestamptz not null default now()
);

create table if not exists public.packaging_handoffs (
  id uuid primary key default gen_random_uuid(),
  merchant_id text not null references public.demo_merchants(id) on delete cascade,
  session_id text,                           -- null = seeded record visible to all
  material_type text not null check (material_type in ('Cardboard/Cartons','PET Plastics','HDPE Containers','Glass')),
  weight_kg numeric(10,2) not null check (weight_kg > 0 and weight_kg <= 10000),
  handoff_date date not null,
  status text not null default 'pending' check (status in ('pending','confirmed','rejected')),
  note text check (char_length(note) <= 280),
  is_seed boolean not null default false,
  created_at timestamptz not null default now()
);
create index on public.packaging_handoffs (merchant_id, session_id);

create table if not exists public.verification_events (
  id uuid primary key default gen_random_uuid(),
  handoff_id uuid not null references public.packaging_handoffs(id) on delete cascade,
  action text not null check (action in ('confirmed','rejected')),
  verifier_label text not null,
  confirmed_at timestamptz not null default now(),
  is_simulated boolean not null default true check (is_simulated = true)
);
-- one terminal verification event per handoff => idempotent confirmation
create unique index if not exists verification_events_one_per_handoff on public.verification_events (handoff_id);

create table if not exists public.score_snapshots (
  id uuid primary key default gen_random_uuid(),
  merchant_id text not null references public.demo_merchants(id) on delete cascade,
  session_id text not null,
  total_score numeric,
  operating_score numeric,
  inventory_score numeric,
  circularity_score numeric,
  provisional boolean not null default false,
  trigger text not null,                     -- 'initial' | 'handoff_confirmed' | 'csv_analysis'
  methodology_version text not null,
  created_at timestamptz not null default now()
);

create table if not exists public.loan_scenarios (
  id uuid primary key default gen_random_uuid(),
  merchant_id text not null references public.demo_merchants(id) on delete cascade,
  session_id text not null,
  principal_ngn integer not null,
  tenure_days integer not null check (tenure_days in (30,60,90)),
  base_rate_bps integer not null,
  circular_rate_bps integer not null,
  total_base_repayment integer not null,
  total_circular_repayment integer not null,
  created_at timestamptz not null default now()
);
```
> `demo_ledger_entries` is intentionally **not created** (PRD marks it optional; no wallet/payout simulation in this build).

### 4.2 `supabase/migrations/0002_rls_and_rpc.sql`

Per-session isolation uses a request header `x-demo-session` that the browser client sends (see Phase 6). This is a **demo-grade** isolation, not security — document that in the README.

```sql
create or replace function public.current_demo_session() returns text
language sql stable as $$
  select nullif(coalesce(current_setting('request.headers', true), '{}')::json ->> 'x-demo-session', '')
$$;

alter table public.demo_merchants      enable row level security;
alter table public.inventory_items     enable row level security;
alter table public.analyses            enable row level security;
alter table public.packaging_handoffs  enable row level security;
alter table public.verification_events enable row level security;
alter table public.score_snapshots     enable row level security;
alter table public.loan_scenarios      enable row level security;

-- Read-only seeded reference data
create policy merchants_read  on public.demo_merchants  for select to anon using (true);
create policy inventory_read  on public.inventory_items for select to anon using (true);

-- Handoffs: read seeded + own; insert own pending only; NO direct update/delete
create policy handoffs_read on public.packaging_handoffs for select to anon
  using (session_id is null or session_id = public.current_demo_session());
create policy handoffs_insert on public.packaging_handoffs for insert to anon
  with check (session_id = public.current_demo_session() and status = 'pending' and is_seed = false);

-- Verification events: read those belonging to visible handoffs; inserts only via RPC
create policy events_read on public.verification_events for select to anon
  using (exists (select 1 from public.packaging_handoffs h
                 where h.id = handoff_id
                   and (h.session_id is null or h.session_id = public.current_demo_session())));

-- Own-session rows for analyses / snapshots / scenarios
create policy analyses_rw on public.analyses for select to anon using (session_id = public.current_demo_session());
create policy analyses_ins on public.analyses for insert to anon with check (session_id = public.current_demo_session());
create policy snapshots_rw on public.score_snapshots for select to anon using (session_id = public.current_demo_session());
create policy snapshots_ins on public.score_snapshots for insert to anon with check (session_id = public.current_demo_session());
create policy scenarios_rw on public.loan_scenarios for select to anon using (session_id = public.current_demo_session());
create policy scenarios_ins on public.loan_scenarios for insert to anon with check (session_id = public.current_demo_session());

-- Idempotent confirmation (simulated)
create or replace function public.confirm_handoff(p_handoff_id uuid, p_session_id text)
returns jsonb language plpgsql security definer set search_path = public as $$
declare v_row public.packaging_handoffs; v_changed boolean := false;
begin
  update public.packaging_handoffs
     set status = 'confirmed'
   where id = p_handoff_id and status = 'pending' and session_id = p_session_id
   returning * into v_row;
  if found then
    insert into public.verification_events (handoff_id, action, verifier_label, is_simulated)
    values (p_handoff_id, 'confirmed', 'Demo Recycler (simulated)', true)
    on conflict (handoff_id) do nothing;
    v_changed := true;
  else
    select * into v_row from public.packaging_handoffs
     where id = p_handoff_id and (session_id = p_session_id or session_id is null);
  end if;
  return jsonb_build_object('changed', v_changed, 'handoff', to_jsonb(v_row));
end $$;

-- Reset only this visitor's demo state
create or replace function public.reset_demo_session(p_session_id text)
returns void language plpgsql security definer set search_path = public as $$
begin
  delete from public.packaging_handoffs where session_id = p_session_id;  -- cascades events
  delete from public.score_snapshots   where session_id = p_session_id;
  delete from public.analyses          where session_id = p_session_id;
  delete from public.loan_scenarios    where session_id = p_session_id;
end $$;

revoke all on function public.confirm_handoff(uuid, text) from public;
revoke all on function public.reset_demo_session(text) from public;
grant execute on function public.confirm_handoff(uuid, text) to anon;
grant execute on function public.reset_demo_session(text) to anon;
```

### 4.3 Seed data
Create `scripts/generate-seed.ts`: reads `data/sample-*.csv` and the merchant definitions in `lib/demo-data/merchants.ts` and writes `supabase/seed.sql` with `insert … on conflict do nothing` statements for `demo_merchants`, `inventory_items`, plus the seeded handoff(s) from `lib/demo-data/handoffs.ts` (`session_id = null`, `is_seed = true`, `status = 'confirmed'`) and their `verification_events`. **One source of truth:** the CSVs. Escape single quotes. Run with `npm run seed:generate`, then the human runs `seed.sql` in Supabase.

**Done when (human + agent):** tables exist; `select count(*) from inventory_items` = 32; anon key can `select` merchants; anon **cannot** `update packaging_handoffs` directly (verify in the Supabase API docs/curl); `confirm_handoff` called twice returns `changed:true` then `changed:false`.

---

## PHASE 5 — Demo data (≈ 30 min)

### 5.1 `lib/demo-data/merchants.ts`

| id | name | business_type | location_label | operating_proxy_pct | operating_proxy_label |
|---|---|---|---|---|---|
| `lekki-mini-mart` | Lekki Mini-Mart (demo) | Mini-mart / provision store | Lagos — demo label | **88** | "On-time supplier payments, last 6 purchase cycles (demo proxy)" |
| `ibadan-care-pharmacy` | Ibadan Care Pharmacy (demo) | Community pharmacy | Ibadan — demo label | **null** | null |

Both: `dataPeriodStart = 2026-10-29`, `dataPeriodEnd = 2026-11-27`.

The pharmacy intentionally has **no operating data**, so the app demonstrates the *provisional score* path. The mini-mart demonstrates the *full score* path.

### 5.2 Sample CSVs (create exactly; these are fictional)

**`data/sample-lekki-mini-mart.csv`**
```csv
sku,product_name,category,quantity_on_hand,units_sold_30d,unit_cost_ngn,days_to_expiry,packaging_material,packaging_weight_kg_per_unit
LK-001,Table Water 75cl,Beverages,960,720,130,365,PET Plastics,0.03
LK-002,Cola 50cl PET,Beverages,300,540,220,180,PET Plastics,0.028
LK-003,Malt Drink Can,Beverages,400,120,450,90,,
LK-004,UHT Milk 1L,Dairy,180,90,1100,28,Cardboard/Cartons,0.04
LK-005,Yoghurt Cup 150ml,Dairy,120,150,280,12,PET Plastics,0.012
LK-006,Instant Noodles Pack,Staples,800,900,160,200,Cardboard/Cartons,0.015
LK-007,Rice 5kg Bag,Staples,90,60,7500,300,,
LK-008,Vegetable Oil 1L,Staples,200,160,2300,240,HDPE Containers,0.06
LK-009,Tomato Paste Tin 70g,Canned,600,420,120,400,,
LK-010,Sardines Tin,Canned,100,0,700,500,,
LK-011,Biscuits Pack,Snacks,500,450,150,75,Cardboard/Cartons,0.01
LK-012,Chocolate Bar,Snacks,260,90,350,50,,
LK-013,Detergent Sachet,Toiletries,700,650,60,700,,
LK-014,Toothpaste 100ml,Toiletries,80,70,650,500,,
LK-015,Bath Soap,Toiletries,300,330,300,600,,
LK-016,Soft Drink Glass Bottle 35cl,Beverages,240,300,250,150,Glass,0.35
```

**`data/sample-ibadan-care-pharmacy.csv`**
```csv
sku,product_name,category,quantity_on_hand,units_sold_30d,unit_cost_ngn,days_to_expiry,packaging_material,packaging_weight_kg_per_unit
IB-001,Paracetamol 500mg Strip,Analgesics,900,600,90,240,Cardboard/Cartons,0.005
IB-002,Amoxicillin 500mg Strip,Antibiotics,300,150,450,45,Cardboard/Cartons,0.006
IB-003,ACT Antimalarial Pack,Antimalarials,200,180,1200,30,Cardboard/Cartons,0.02
IB-004,ORS Sachet,Rehydration,300,100,120,20,,
IB-005,Vitamin C 1000mg Tube,Vitamins,150,140,1800,180,HDPE Containers,0.05
IB-006,Cough Syrup 100ml,Syrups,220,80,800,120,Glass,0.18
IB-007,Hand Sanitizer 250ml,First Aid,160,110,950,365,HDPE Containers,0.04
IB-008,Crepe Bandage,First Aid,90,45,600,730,,
IB-009,Multivitamin Tablets Bottle,Vitamins,120,120,2500,55,PET Plastics,0.06
IB-010,Ibuprofen 400mg Strip,Analgesics,400,380,150,300,Cardboard/Cartons,0.005
IB-011,Antacid Suspension 200ml,Digestive,140,60,1100,25,PET Plastics,0.02
IB-012,Cotton Wool 100g,First Aid,100,90,500,900,,
IB-013,Zinc Tablets Strip,Vitamins,80,0,700,400,,
IB-014,Glucose Test Strips Box,Diagnostics,40,36,6500,58,,
IB-015,Body Lotion 400ml,Skincare,130,100,1400,500,HDPE Containers,0.05
IB-016,Eye Drops 10ml,Eye Care,60,40,1600,210,PET Plastics,0.01
```

**`data/sample-invalid.csv`** (for the invalid-upload test — create it with: a valid header, one row with a negative `quantity_on_hand`, one with non-numeric `unit_cost_ngn`, one duplicate `sku`, one with `packaging_material` = `Metal`, plus two valid rows). Also provide a second tiny file `data/sample-missing-header.csv` that omits `unit_cost_ngn` to test the fatal-error path.

### 5.3 Seed handoff (`lib/demo-data/handoffs.ts`)
One confirmed seeded handoff for Lekki: `Cardboard/Cartons`, `6.0 kg`, `2026-11-05`, note `"Seed record (demo)"`, `isSeed: true`, `verifierLabel: "Demo Recycler (simulated)"`, `isSimulatedVerification: true`. Pharmacy: none.

### 5.4 `lib/demo-data/index.ts`
Export `DEMO_MERCHANTS`, `getDemoInventory(merchantId)`, `getSeedHandoffs(merchantId)`. Inventory TypeScript files should be generated or hand-mirrored from the CSVs — **prefer parsing the CSV text at build time** (import as raw string via a small script that writes `inventory-*.ts`, or hard-code arrays and add a unit test asserting they equal the parsed CSVs).

**Sanity expectations** (do not hard-code in UI; use as a QA reference after running the engine): Lekki flagged SKUs include LK-001, LK-003, LK-004, LK-005, LK-007, LK-008, LK-009, LK-010, LK-012; its approximate monthly packaging generated ≈ 175 kg and approximate monthly COGS ≈ ₦1.78 M (illustrative limit ≈ ₦620,000). Pharmacy approximate packaging generated ≈ 49 kg; approximate COGS ≈ ₦1.70 M; its dominant risks are expiry-driven (IB-003, IB-004, IB-011) and dead stock (IB-013). Record the exact computed values in `docs/METHODOLOGY.md` after Phase 12.

**Done when:** a test (`demo-data.test.ts`) loads both CSVs through `parseAndValidateCsv`, gets 16 accepted / 0 rejected each, and each produces ≥ 1 risk flag and ≥ 1 recommendation.

---

## PHASE 6 — Data layer: repository, Supabase client, local fallback (≈ 1.5 h)

### 6.1 `lib/data/session.ts`
`getSessionId()` — returns `localStorage["cc_session"]`, creating a `crypto.randomUUID()` on first call. Must be safe under SSR (return `"ssr"` if `window` undefined; only call in effects/handlers).

### 6.2 `lib/supabase/client.ts`
```ts
import { createClient } from "@supabase/supabase-js";
export function createSupabase(sessionId: string) {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL;
  const key = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY;
  if (!url || !key) return null;
  return createClient(url, key, {
    global: { headers: { "x-demo-session": sessionId } },
    auth: { persistSession: false },
  });
}
```

### 6.3 `lib/data/repository.ts`

```ts
export interface Repository {
  mode: "online" | "offline";
  listMerchants(): Promise<Merchant[]>;
  getInventory(merchantId: string): Promise<InventoryItem[]>;
  listHandoffs(merchantId: string): Promise<Handoff[]>;
  createHandoff(input: { merchantId: string; materialType: MaterialType; weightKg: number; handoffDate: string; note?: string }): Promise<Handoff>;
  confirmHandoff(handoffId: string): Promise<{ changed: boolean; handoff: Handoff }>;
  saveAnalysis(a: { merchantId: string; sourceType: "seeded" | "csv_upload"; inputSummary: unknown; result: AnalysisResult }): Promise<void>;
  saveScoreSnapshot(s: { merchantId: string; score: ScoreResult; trigger: string }): Promise<void>;
  listScoreSnapshots(merchantId: string): Promise<ScoreSnapshot[]>;
  saveLoanScenario(s: {...}): Promise<void>;
  resetSession(): Promise<void>;
}
export async function createRepository(): Promise<Repository>;
```

`createRepository()`:
1. Read session id; create Supabase client; if null → return `localRepo` (mode `offline`).
2. Health check: `select id from demo_merchants limit 1` with a **4-second timeout** (`AbortController` / `Promise.race`). Success → `supabaseRepo` (mode `online`). Any error → `localRepo` (mode `offline`).
3. Wrap each `supabaseRepo` write: on network/Supabase error, **do not crash** — surface a toast ("Database unavailable — switched to offline demo mode"), switch the provider to `localRepo`, and re-run the operation locally.

### 6.4 `supabase-repo.ts`
- Map DB snake_case ↔ domain camelCase in one mapper file section.
- `listHandoffs` joins `verification_events` (`select('*, verification_events(*)')`) to fill `confirmedAt`, `verifierLabel`, `isSimulatedVerification`.
- `createHandoff` inserts with `session_id`, `status: 'pending'`, `is_seed: false`.
- `confirmHandoff` calls `supabase.rpc("confirm_handoff", { p_handoff_id, p_session_id })`.
- Include seeded rows automatically via RLS (`session_id is null`).

### 6.5 `local-repo.ts`
- Merchants/inventory from `lib/demo-data`.
- Handoffs: seed handoffs + user handoffs stored in `localStorage["cc_handoffs_v1"]` as a JSON array (wrap in try/catch; fall back to in-memory if storage is blocked).
- `confirmHandoff`: if status already `confirmed` → `{ changed: false }`; else set `confirmed`, `confirmedAt = now`, verifier label constant. **Identical semantics to the RPC.**
- Snapshots/scenarios/analyses: kept in memory + localStorage.
- `resetSession()` clears user entries only.

### 6.6 Tests
`local-repo.test.ts` (use a simple in-memory `localStorage` shim): create → pending; confirm → confirmed (`changed: true`); confirm again → `changed: false` and the handoff list is unchanged; reset removes user rows but keeps seed rows.

**Done when:** repository tests pass; with env vars **unset**, the repository resolves to offline mode without throwing.

---

## PHASE 7 — App state and shell (≈ 1.5 h)

### 7.1 `lib/state/DemoProvider.tsx` (client component)
Responsibilities:
- On mount: `createRepository()`, load merchants, restore selected merchant from `localStorage["cc_merchant"]` (default `lekki-mini-mart`).
- State: `repo`, `mode`, `merchants`, `merchantId`, `inventory` (active dataset), `dataSource: "seeded" | "csv_upload"`, `uploadSummary`, `handoffs`, `loading`, `error`.
- **Derived (via `useMemo`, never stored):**
  ```ts
  analysis   = analyzeInventory(inventory)
  confirmedKg = Σ weightKg of handoffs where status === "confirmed"
  score      = computeScore({ operatingPct: merchant.operatingProxyPct, inventoryRiskRatio: analysis.metrics.inventoryRiskRatio, confirmedKg, packagingGeneratedKg: analysis.metrics.packagingGeneratedKg })
  baselineScore = computeScore({ …same, confirmedKg: 0 })
  ```
- Actions (all return promises and update state): `selectMerchant`, `useUploadedInventory(items, summary)`, `resetToSampleData`, `addHandoff`, `confirmHandoff`, `resetDemo`.
- `confirmHandoff` must: capture `scoreBefore` → call repo → reload handoffs → compute `scoreAfter` → if `changed`, save a `score_snapshot` (trigger `handoff_confirmed`) and expose `lastScoreChange = { before, after, changedComponent: "circularity", confirmedKgAdded }` for the UI. If `changed === false`, show an info toast "Already confirmed — no change."
- On first load of a merchant in a session, save an `initial` score snapshot (best effort; ignore failures).
- Provide hooks: `useDemo()`.

### 7.2 `app/(dashboard)/layout.tsx`
Server layout rendering `<DemoProvider>` around: `DemoBanner`, `AppHeader` (logo text "CircularCredit", `MerchantSwitcher`, `PersistenceChip`, "Reset demo" button with confirm dialog), `NavTabs` (Overview, Waste Analyzer, Circular Actions, Financing Simulator, Impact & Methodology; `aria-current="page"`), `<main>`, `Footer`.

- `PersistenceChip`: "Saved to database (demo)" (green) or "Offline demo mode — changes stay in this browser" (amber).
- `app/page.tsx`: `redirect("/overview")`.
- Create `ui/` primitives with the labels from §3.4. `Toast` provider for messages.

**Done when:** the shell renders on desktop and 375 px widths; switching merchants updates the header; the chip shows offline when env vars are missing.

---

## PHASE 8 — Pages (≈ 5–6 h total). Build in this order.

### 8.1 Overview (`/overview`)
Layout top → bottom:
1. **Merchant header:** name, business type, location label ("demo"), data period, `Demo` badge.
2. **ScoreGauge** (semi-circle or ring using SVG, no external lib): total score `0–100`, tier badge, `Provisional` badge + caveat text when `provisional` ("Some data is missing for this demo profile, so the score is based on the available components only."). If `total === null` → "Not enough data".
3. **ScoreBreakdown:** three rows (component, weight, effective weight, score, contribution) with horizontal bars; unavailable components show "Not enough data" and the reason. Footnote: "Prototype indicator of operating consistency and circular actions. Not a validated credit score."
4. **KpiGrid** (each with Estimate/Recorded badge): Flagged SKUs (`flaggedCount / totalSkus`), Estimated value at risk (NGN, % of inventory), Packaging generated (est. kg/month, or "Not available"), Verified packaging diverted (confirmed kg, **Recorded**), Pending handoffs (kg).
5. **Financing snapshot:** illustrative limit + circular rate; always shows **"Not a real credit offer"**.
6. **NextActions:** three buttons → `/analyzer`, `/circular-actions`, `/financing`.
7. **ActivityFeed:** latest analysis summary line + last 5 handoff events (status badges, `Simulated` on verification).
States: loading skeletons; empty (no handoffs) message; error panel with "Use sample data" button.

### 8.2 Waste Analyzer (`/analyzer`)
1. **Data source card:** shows "Using: Sample data — {merchant}" or "Using: Uploaded CSV ({n} rows)". Buttons: "Download sample CSV" (link to `/data/…csv` — copy CSVs into `public/data/` in a build step or place them there directly and reference from `scripts`), "Upload CSV", "Reset to sample data".
2. **CsvUpload:** `<input type="file" accept=".csv">` with label + drag/drop area. States: idle → parsing → preview → error. Reject files > 1 MB before reading.
3. **CsvPreview:** counts "Accepted N • Rejected M"; first 10 accepted rows table; rejected rows table (row #, sku, errors). Warnings list. If `fatalError` → `ErrorState` with message and a "Back to sample data" button (the seeded path is never lost). Buttons: "Run analysis with accepted rows" (disabled if 0 accepted).
4. **Summary strip:** `analysis.summary` + KPI chips (value at risk, ratio, flagged count) with Estimate badge.
5. **RiskTable:** columns — SKU, Product, Qty, Days of cover, Reason badge (plain-language), At-risk units, Value at risk (NGN). Sortable by value (default desc) and filter by reason. Row expand (or side drawer) shows the **calculation trace**: each formula with substituted numbers, e.g. `target = 720 × 30 / 30 = 720 units; excess = 960 − 720 = 240; value = 240 × ₦130 = ₦31,200`. Mark section "Calculated (deterministic)". On mobile, render rows as cards.
6. **RecommendationCards:** top 5 `analysis.recommendations`, each with the facts it is based on and an "Estimate" badge.
7. **AiExplanation:** button "Explain in plain language". Calls `/api/explain` (Phase 10). Shows result with badge **"AI-written explanation of the calculated results"** or **"Template explanation"** (fallback). Short disclaimer: "Recommendations are informational. Please check them against your own records." Keep calculated findings and AI text visually separate.
8. On "Run analysis": persist via `repo.saveAnalysis` (summary only — counts, totals, `source_type`; do **not** store uploaded rows) and, for CSV, an `csv_analysis` score snapshot.
Empty state (no inventory) → prompt to pick sample data. Missing sales data rows were already rejected by CSV validation; seeded data always has it.

### 8.3 Circular Actions (`/circular-actions`)
1. **Explainer** (2 lines): "Log packaging you hand to a recycler. Only *confirmed* handoffs count toward your Circular Score."
2. **HandoffForm** (`zod` validation, inline errors, preserve input on failure):
   - Material: select of 4 materials. Weight (kg): number input, step 0.1, **must be > 0 and ≤ 10,000**, max 2 decimals. Date: date input, default today, not in the future, not older than 90 days. Note: optional textarea ≤ 280 chars with counter and hint "Do not enter personal data."
   - Submit → `Pending` handoff appears. Disable submit while saving (prevents double submit).
3. **HandoffList:** table/cards with date, material, kg (**Recorded**), status badge, note. For `pending` rows: button **"Simulate recycler confirmation"** with `Simulated` badge and tooltip "Demo only. No real recycler has verified this." For `confirmed` rows: show verifier label + timestamp + `Simulated` badge; no button. Rejected (if ever present) shows a badge only.
4. **ScoreDeltaCard** (shown after a confirmation, `aria-live="polite"`): "Circular Score: 62.4 → 68.9 (+6.5). Verified packaging recovery rose from 20.0 to 33.0 because 18.0 kg was confirmed. Other components did not change." Use `lastScoreChange`. If the second click happens or status already confirmed → toast "Already confirmed — score unchanged."
5. **Totals strip:** Confirmed kg, Pending kg (not counted), by-material mini bar chart (Recharts) of **confirmed** kg only.
Errors: validation messages for 0/negative/blank weight; if DB write fails → toast + offline fallback (handled in the repo wrapper).

### 8.4 Financing Simulator (`/financing`)
1. Permanent banner: **"Illustrative scenario — not a credit offer. No lender has approved this. No money moves in this demo."**
2. **LoanControls:** amount slider (min ₦50,000, step ₦10,000, max = illustrative limit) + numeric input synced; tenure segmented control (30/60/90 days). Default principal: 50 % of limit rounded to step; default tenure 60.
3. **Two ScenarioCards side-by-side** (stacked on mobile): "Baseline (no verified circular activity)" and "With verified circular activity". Each shows: score used (with provisional badge if applicable), monthly rate (simple interest) as `3.30 % / month`, principal, interest, fee, **total repayment**.
4. **ComparisonSummary:** "Difference: ₦X lower total repayment" (or "No difference yet — confirm a packaging handoff to see the circular scenario change"). Rate difference in percentage points.
5. **FormulaDisclosure** (expanded by default): show the exact formulas from §1.2 with the *current numbers substituted*, e.g. `interest = ₦200,000 × 3.30 % × 2 months = ₦13,200`. State "Simple interest, monthly rate basis, 30-day periods, flat 1 % processing fee. This is not an APR."
6. Persist scenario on a debounced (800 ms) change via `repo.saveLoanScenario` (best effort).
7. If financing unavailable (`score.total === null` or `limit < min`) → `EmptyState` explaining why.
Recalculation must be instant (no network dependency): derive everything from `buildFinancingView`.

### 8.5 Impact & Methodology (`/impact`)
**Part A — Impact ledger** with three clearly separated sections, each with its own badge:
- **Recorded:** confirmed kg by material and by week/month (table + bar chart); pending kg shown separately and labelled "not counted".
- **Calculated estimate:** estimated value at risk, estimated avoidable cost if flagged units are not reordered (= value at risk, labelled as an upper-bound estimate), estimated packaging generated per month.
- **Illustrative projection:** financing difference (from §8.4) — "Illustrative only".
- Explicit note: **"No CO₂e figures are shown because no reviewed emission factor is included in this prototype."** No extrapolation to other merchants.

**Part B — Methodology** (rendered from `constants.ts` + `docs/METHODOLOGY.md` content; build `MethodologySections` with collapsible `Disclosure`s):
1. What is deterministic vs AI-written.
2. Inventory formulas (with the assumptions table: target cover days, expiry threshold) and overlap rule.
3. Circular Score: weights, mappings, tiers, missing-data behavior (provisional), "not a credit score".
4. Financing simulator formulas and golden example.
5. Data: fictional dataset name/version, what is seeded vs persisted, what each Supabase table holds, what is **not** done (no real loans, no verification, no causal claims).
6. Limitations.
`AssumptionsTable` reads values from `constants.ts` (single source of truth).

**Done when (Phase 8):** the full PRD §6 journey works on the seeded Lekki profile with the DB **offline** and **online**.

---

## PHASE 9 — Charts and polish (≈ 1 h)
- Recharts bar chart for confirmed kg by material (Actions + Impact pages) with accessible title/desc and a data table alternative.
- Optional small trend of score snapshots (line chart) on Overview if ≥ 2 snapshots exist.
- Loading skeletons, empty states, error boundaries (`error.tsx` in `(dashboard)` with a "Use sample data" recovery button).
- Verify keyboard navigation and focus order; verify contrast.

---

## PHASE 10 — AI explanation route (≈ 1 h)

### 10.1 `app/api/explain/route.ts` (server only)
- `POST` body validated with `zod`: `{ summary: string, metrics: {...numbers}, riskItems: [{ sku, productName, primaryReason, quantityOnHand, daysOfCover, excessUnits, expiryRiskUnits, atRiskUnits, valueAtRiskNgn }] (max 5), assumptions: string[] }`. Reject larger payloads (> 20 KB) with 413.
- Light in-memory rate limit: 10 requests / minute / IP (best effort; note it resets per server instance).
- If `ANTHROPIC_API_KEY` or `AI_MODEL` is missing → respond `{ source: "template", text: buildTemplateExplanation(...) }` (the route accepts the same structure; or have the client call the template builder directly on any non-200).
- Otherwise call `@anthropic-ai/sdk` `messages.create` with `max_tokens ≈ 450`, an **8-second timeout**, and this **system prompt**:

  > You explain inventory-waste analysis results to a small retail shop owner in plain, friendly English. You will receive a JSON object of results that were already calculated. Use ONLY numbers that appear in that JSON. Never invent savings, expiry dates, weights, interest rates, credit eligibility, or lender approvals. Do not mention credit scores or loans. Write 4–6 short sentences: one overall summary, then for the top three flagged items say why each was flagged using its numbers, then one practical next step. Do not use markdown headings.

  User message: `JSON.stringify(payload)`.
- **Grounding guard:** extract every number token from the AI text with `/\d[\d,]*\.?\d*/g`, normalise (strip commas), and require each to appear in the set of numbers collected from the payload (also accept integers 1–10 for counting words like "top 3"). If any number is not grounded → discard the AI text and return the template explanation with `source: "template"`.
- Response: `{ source: "ai" | "template", text: string }`. Never return raw error details; log server-side only.

### 10.2 Client behaviour
`AiExplanation` shows a loading state, then the text with the correct source badge. On any error/timeout → silently use `buildTemplateExplanation` and show "Template explanation". The Analyzer page must remain fully useful with the route disabled.

**Done when:** with `ANTHROPIC_API_KEY` unset the button still produces a useful template explanation; with it set the text only contains grounded numbers; the key never appears in the client bundle (`grep` the `.next/static` output).

---

## PHASE 11 — Optional P1: export summary (only if all P0 acceptance passes)
"Download summary (CSV/JSON)" on the Analyzer page: flagged SKUs, reasons, value at risk, assumptions, methodology version, and a header line "Demo data — fictional". **CSV-injection guard:** prefix any cell beginning with `=`, `+`, `-`, `@` with a single quote. Skip this phase if time is short.

---

## PHASE 12 — Documentation (≈ 1 h)

**`README.md`** must include: product summary + tagline; **prominent disclaimer** (prototype, fictional data, no real loans/credit decisions/verification); screenshots (add after deploy); live URL; features by priority; tech stack; setup (`npm i`, env vars, run migrations 0001/0002, run `seed.sql`, `npm run dev`); scripts; project structure; how offline fallback works; how per-session isolation works and its limits (demo-grade, not security); test instructions; AI usage (what is deterministic vs generated; fallback); team and contributors section; license.

**`docs/METHODOLOGY.md`:** §1.1 and §1.2 of this file in prose + tables, the computed sanity values for both demo merchants (run the engine and paste exact outputs), the limitations list from PRD §2 ("what the prototype can and cannot prove"), and version `1.0.0`.

**`docs/ARCHITECTURE.md`:** diagram (Mermaid) of Browser → DemoProvider → Repository (Supabase | Local) and `/api/explain`; module map; data-flow for "confirm handoff → score update".

**`docs/DEMO_SCRIPT.md`** (3–5 minute script):
1. (0:00) Pick **Lekki Mini-Mart** → show provisional-free full score, value at risk, "Not a real credit offer".
2. (0:40) **Waste Analyzer** → open UM milk (expiry) row → show calculation trace → click "Explain in plain language".
3. (1:30) Upload `sample-invalid.csv` → show helpful errors; return to sample data.
4. (2:00) **Circular Actions** → log 40 kg Glass handoff (shows **Pending**, score unchanged) → click **Simulate recycler confirmation** → show score delta card.
5. (3:00) Click confirm again/no button → show idempotence message.
6. (3:15) **Financing Simulator** → change amount/tenure → show baseline vs circular, formula disclosure.
7. (4:00) **Impact & Methodology** → recorded vs estimate vs illustrative; no CO₂e claim.
8. (4:30) Switch to **Ibadan Care Pharmacy** → show provisional score path and expiry-heavy risks.
Note any expected numbers *after* running the engine.

---

## PHASE 13 — QA against the PRD acceptance table (≈ 1.5 h)

Run every check; fix defects only (no new features).

| # | Test | Expected |
|---|---|---|
| 1 | Load each demo merchant | Correct profile, KPIs, score; pharmacy shows **Provisional** |
| 2 | Upload valid CSV (`data/sample-*.csv`) | Preview shown (16 accepted), analysis completes |
| 3 | Upload `sample-invalid.csv` | Row-level errors with row numbers; no crash; seeded path intact |
| 4 | Upload `sample-missing-header.csv` / empty file / > 1 MB | Fatal error message; "Back to sample data" works |
| 5 | Analyze slow-moving SKU | Flag has reason + reproducible trace matching formulas |
| 6 | Handoff 0 kg, −5 kg, blank, 10,001 kg, future date | Blocked with messages; form input preserved |
| 7 | Confirm pending handoff | Status → Confirmed once; verification event saved (Supabase table row exists) |
| 8 | Confirm again (double-click, second tab, or direct RPC) | `changed:false`; no extra score change; one event row |
| 9 | Score recalculation | Components + total equal values from the unit-tested formula; only circularity changes |
| 10 | Pending handoffs | Not counted in confirmed kg or score |
| 11 | Change loan amount/tenure | Totals update instantly and match golden math |
| 12 | Compare scenarios | Same rate basis, fee, and limit; disclosure visible |
| 13 | Disable AI (unset key) | Template explanation shown |
| 14 | AI hallucination guard | Force a fake number in the mocked AI reply → falls back to template |
| 15 | Disable Supabase (bad URL/offline) | Offline chip; whole journey works locally; no unhandled errors |
| 16 | Session isolation | Handoff created in browser A is not visible in an incognito browser B |
| 17 | Reset demo | Clears this session's handoffs/snapshots; seed data remains |
| 18 | Responsive | 375 px and 1280 px: no horizontal page scroll; tables scroll inside containers |
| 19 | Accessibility | Keyboard-only run of the full journey; focus visible; `aria-live` announces score change |
| 20 | Labelling audit | Every score/rate/limit/estimate/simulated action carries the correct badge; DemoBanner on every page; no use of "APR", "approved", "loan offer", "wallet balance" |
| 21 | Secrets audit | `grep -r "service_role" .` returns nothing; no `ANTHROPIC_API_KEY` in client bundle |
| 22 | Repo inspection | README, setup, assumptions, sample data, deployment URL present |

Optional: one Playwright smoke test automating checks 2, 6, 7, 8 and 11.

---

## PHASE 14 — Deployment (≈ 45 min)
1. Push to a **public GitHub repo** (no secrets committed; `.env.example` only).
2. Import into **Vercel**; set env vars: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `ANTHROPIC_API_KEY`, `AI_MODEL`.
3. Confirm Supabase migrations + seed ran against the production project; confirm RLS is **enabled** on all tables (Table editor shows the shield).
4. Smoke-test the **live URL** on desktop and a phone: run the full demo script twice (second run after "Reset demo").
5. Test the offline fallback on the live build (block `*.supabase.co` in devtools → app still works).
6. Add the live URL and screenshots to the README. Tag the release `v1.0.0-hackathon`.

---

## Appendix A — Pitch/demo support tasks (non-code, for the team)
- Pitch deck ≤ 12 slides; title slide lists team name and **all** contributing members. Suggested flow follows PRD §18. Use only numbers produced by the app and labelled as demo outputs.
- Demo video must be under the organizer's **10 MB** limit: record 1280×720 at ~4–5 fps-friendly settings, compress with H.264, keep ≤ 3 minutes, cover the full before/after journey.

## Appendix B — Final Definition of Done
- [ ] All PRD P0 features work end to end on the deployed URL.
- [ ] Both demo merchants load; one full score, one provisional score.
- [ ] CSV validation handles empty, malformed, negative, duplicate, bad-material, and oversize inputs.
- [ ] Confirmation is idempotent at the **database** level and in the local fallback.
- [ ] Score and loan outputs match the unit-tested formulas exactly; no formulas in components.
- [ ] Offline fallback and AI fallback both demonstrably work.
- [ ] No CO₂e claims, no "APR", no implication of real lending or verified recycling.
- [ ] Tests pass, lint passes, build passes; ≥ 90 % coverage on `lib/analytics`.
- [ ] README, methodology, architecture, demo script, and sample data are in the repo.

## Appendix C — Guiding principle (from the PRD)
**CircularCredit wins trust by showing its work.** Every score change, flag, estimate, and financing comparison must trace back to a record, a formula, or an explicitly labelled assumption. A small, reliable prototype with a clear causal story beats a broad platform that implies capabilities it cannot demonstrate.
