# Nutrition Bot (v1.3.1)

Offline-first, adherence-neutral adaptive calorie and macronutrient tracker for GitHub Pages.

## What's New in v1.3.1
- **Native CNF 2026 CSV schema support:** `parseCnfCsvFiles` now supports Health Canada's updated 2026 headers (`Food_Code`, `Food_Description_EN`, `Food_Description_FR`, `Alternate_Description_EN`, `Nutrient_Code`, `Nutrient_Amount`, `Measure_Code`, `Measure_Description_and_Unit_EN`, `Measure_Weight_Conversion` in grams filtered to `Measure_Type_Code === 6` with density/label sanity checks), while remaining backward-compatible with legacy CNF 2015 headers.
- **Bilingual & synonym search:** `matchAndRankFoods` now searches `alt` (French names + English synonyms such as `Cool Whip`, `emmental`).
- **Preserves `fibMissing` flag** when importing `foods-core.json`.

## Load `foods-core.json` (Instant Offline CNF 2026)
1. Upload `foods-core.json` right next to `index.html` in your GitHub Pages repo root.
2. Open Nutrition Bot on your phone → **Foods → Library**, and tap **Load** on the green `foods-core.json detected` banner (or **Settings → Load ./foods-core.json**).
