# Nutrition Bot

Offline-first, adherence-neutral adaptive calorie and macronutrient tracker designed for GitHub Pages (single-file `index.html` + companion PWA shell files).

## Deploy on GitHub Pages (Same Origin as MissionBig)

1. Create a new GitHub repository under the **same account** as MissionBig (for example, `nutrition-bot`).
2. Upload the contents of this ZIP (`index.html`, `manifest.json`, `sw.js`, `icon.svg`).
3. In GitHub: **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**.
4. Open `https://<your-username>.github.io/nutrition-bot/` on Chrome for Android (Pixel 9 Pro) and tap **⋮ → Add to home screen / Install app**.
   - Note: If Chrome does not show an automatic install banner for a second subpath PWA on the same origin, install manually from the **⋮** menu or add a bookmark/link inside MissionBig pointing to `../nutrition-bot/`.

## MissionBig Read-Only Bridge

Because both apps live on `<your-username>.github.io`, they share the same browser origin:
- **MissionBig key (read-only):** `ironcoach_db_v1` (customizable inside **Settings**).
- Reads `bwHistory` (`[{date, weight}]`) and `cardioHistory` (`netKcal`, `grossKcal`, `modality`, `minutes`, `avgHr`, etc.).
- **Never modifies** MissionBig storage.
- Nutrition Bot writes strictly to its own isolated storage:
  - `localStorage`: `nutrition_bot_v1`
  - `IndexedDB`: `nutrition_bot_foods_db`

## Data Sources & Privacy

- **Barcode lookup:** `world.openfoodfacts.org/api/v2/product/{barcode}.json` (cached locally in IndexedDB after first lookup).
- **Food search:** Button-tap-only query to `world.openfoodfacts.org/cgi/search.pl` (never search-as-you-type, respecting Open Food Facts rate limits). Optional **USDA FoodData Central** key field in Settings for reference whole foods.
- **Offline whole-foods library:** Built-in starter catalog (Canadian-relevant staples) available immediately offline.
- **Attribution:** Packaged food data powered by [Open Food Facts](https://world.openfoodfacts.org) under the Open Database License (ODbL).
- **No servers, no accounts, no AI keys required.** Back up anytime from **Settings → Export JSON**.
