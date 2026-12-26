# Nutrition Bot (v1.3)

Offline-first, adherence-neutral adaptive calorie and macronutrient tracker for GitHub Pages.

## What's New in v1.3
- **136 built-in offline staples** with fiber-accurate whole foods and Canadian grocery staples (no almonds).
- **Fixed & merged online search:** Includes French/Quebec `product_name_fr` listings, sorts Open Food Facts results by popularity (`sort_by=unique_scans_n`), adds a `CA / Global` chip with automatic Global retry when CA returns `< 5` hits, adds `Load more` pagination, and merges **OFF + USDA FoodData Central** in parallel when a USDA API key is saved in Settings.
- **Built-in CNF 2026 & USDA bulk importer:** Go to **Settings → Offline Food Database** to import Health Canada **Canadian Nutrient File (CNF) 2026** CSVs (`FOOD NAME.csv` + `NUTRIENT AMOUNT.csv`, optionally `CONVERSION FACTOR.csv` + `MEASURE NAME.csv`) or **USDA FoodData Central** bulk JSON (`FoundationFoods` / `SRLegacyFoods`). Uses streaming CSV parsing to keep memory low on phones.
- **Compact `foods-core.json` workflow:** Import CNF/USDA once on a computer, click **Export foods-core.json**, upload `foods-core.json` right beside `index.html` on GitHub Pages, and tap **Load** on your Pixel 9 Pro for instant offline access.

## Deploy ALL Files to GitHub Pages
Upload all 9 files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `icon.svg`, `README.md`) to your repo root and hard-refresh once (`sw.js` bumps cache to `nutrition-bot-shell-v4`).
