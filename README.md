# Nutrition Bot (v1.2)

Offline-first, adherence-neutral adaptive calorie and macronutrient tracker for GitHub Pages.

## Priority Layout (v1.2)
- **Top 3 hero metrics:** Calories, **Protein**, and **Fiber** (with configurable Fixed g/day [default **38 g**] or Auto `14 g / 1,000 kcal` rule under **Strategy → Goal & Macro Rules**).
- **Secondary:** Carbs (compact bar) and Fat (low-emphasis readout, tucked neatly below).
- **Quick-Add, Log Food, Edit Entry, Custom Foods, Favorites Chips & Search** all elevate Protein and Fiber ahead of Carbs/Fat.

## Deploy ALL Files to GitHub Pages
Upload **all 9 files** from this ZIP directly into your repo root (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `icon.svg`, `README.md`), then hard-refresh once (`sw.js` bumps cache to `nutrition-bot-shell-v3`).

## MissionBig Read-Only Bridge
- Key: `ironcoach_db_v1` (read-only) · Link: `../mission-big/`
- Isolated Nutrition Bot storage: `nutrition_bot_v1` (`localStorage`) + `nutrition_bot_foods_db` (`IndexedDB`)
