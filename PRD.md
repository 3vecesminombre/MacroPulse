# PRD: MacroPulse v0.1 (PWA)

## 1. Executive Summary & KPIs
- **Product:** MacroPulse v0.1 — A unified Progressive Web App (PWA) combining **Cronometer-style** macro tracking and **Caliber-style** strength workout logging.
- **Problem:** Users quit tracking because switching between bloated nutrition and workout apps is slow and noisy.
- **Solution:** A single, Apple-style Dark Mode PWA built offline-first on 100% free-tier tooling.
- **KPIs:**
  - Meal log time: < 15 seconds
  - Infrastructure cost: $0/month (GitHub + Vercel Free Tier)
  - Offline availability: 100% (IndexedDB / local-first)
  - Data transparency: 3 explicit `source` reliability badges

## 2. User Experience & User Stories
- **US-01 (Nutrition - Cronometer-style):** As a user, I want to see my remaining Calories, Protein, Carbs, and Fats at a glance so I can decide what to eat in 5 seconds.
  - *AC:* Color-coded bars (Green = kcal, Blue = Protein, Orange = Carbs, Pink = Fats). Every food displays a `source` badge (`verified`, `user`, `ai_estimate`).
- **US-02 (Fitness - Caliber-style):** As a lifter, I want to log exercises, sets, reps, and weight in the same app to track strength alongside nutrition.
  - *AC:* Simple set logger and total daily workout volume summary on the Today tab.
- **Non-Goals (Out of Scope for v0.1):** Auth/login (Supabase), smartwatch/Health Connect sync, native app store builds, live camera barcode scanning.

## 3. AI System Requirements & Eval Strategy
- **Contract:** Future natural-language meal parsing (v1.1+) must output strict JSON matching `FoodItem` and tag `source: 'ai_estimate'`.
- **Guardrail:** Human-in-the-loop confirmation before saving AI estimates.
- **Eval:** Validate against a 20-meal golden set (±10% calorie variance vs USDA/Open Food Facts).

## 4. Technical Specifications & Architecture
- **Repository Pattern:**
  - `FoodRepository` interface (`search`, `getById`, `saveCustom`)
  - `LocalCatalogRepository` (Seed Data + IndexedDB / web equivalent of Room) — **Default v0.1**
  - `RemoteFoodRepository` (Open Food Facts HTTP API) — **Optional plug-in v1.1**
- **FoodItem Schema:**
```ts
type DataSource = 'verified' | 'user' | 'ai_estimate';

interface FoodItem {
  id: string;
  name: string;
  servingGrams: number;
  calories: number;
  protein: number;
  carbs: number;
  fat: number;
  source: DataSource;
}
```

## 5. Risks & Phased Roadmap
- **Risks:** Local cache clearing (mitigate with JSON export/import); scope creep (mitigate with strict version gates).
- **v0.1 (Now):** Local-first macro dashboard, simple workout logger, `LocalCatalogRepository`, `source` badges, Vercel deploy.
- **v1.1:** `RemoteFoodRepository` (Open Food Facts API), AI meal parser, progress charts.
- **v2.0:** Supabase cloud sync, Health Connect/smartwatch sync, progressive overload coaching.
