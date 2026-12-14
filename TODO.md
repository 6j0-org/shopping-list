# TODO

Ideas under consideration, not yet planned or started.

## Nutrition for recipes (calories and macros)

Show calories, protein, carbs, and fat (maybe fiber and sodium) per serving for each recipe in the recipe book.

### Data sources

- **USDA FoodData Central** (best fit). Public domain (CC0). Free API (key from api.data.gov) or a full download.
  The "SR Legacy" and "Foundation Foods" sets cover about 8,000 basic foods ("flour, all-purpose", "chicken thigh,
  raw"), which is what recipe ingredients usually are. They also include gram weights for household measures
  ("1 cup = 125 g", "1 clove = 3 g"). Trimmed to the nutrients we want, it's a few MB in SQLite, small enough to ship
  with the app and skip the API.
- **Open Food Facts.** Already used for barcode lookup (`server.py`, `lookup_barcode`). Per-100 g nutrients for
  packaged products; patchy for raw ingredients. Useful as a fallback for barcoded pantry items. ODbL, so it needs
  attribution.
- **The recipe page itself.** Many recipe sites publish schema.org `nutrition` (calories, protein, and so on, per
  serving). The importer currently drops it: `nutrition` is in `_JSONLD_DROP` in `recipes.py`. Only helps imported
  recipes, and the numbers are whatever the site claims.

### The hard part: ingredient to grams of a known food

1. **Matching names to foods.** `normalize()` and `SYNONYMS` already reduce names to plain shopper terms. Some will
   still be ambiguous ("stock", "cheese"). Plan: search the local USDA table for candidates, have Claude pick one
   during the import it already does, and save each name-to-food match in a table so every recipe using that name
   benefits and a bad match can be fixed once.
2. **Converting quantities to grams.** Use USDA portion data where it exists, a small table of unit conversions (cup,
   tbsp, oz, and lb), and Claude's estimate as a last resort ("1 large onion"). Skip "to taste" and "for serving"
   items, as `STAPLES` does.

Expect results within roughly 10–20% of the true values: good for "about 550 kcal and 35 g protein per serving", not
for exact tracking. Cooking losses, drained fat, and fuzzy quantities all add error. Label the numbers as estimates
and list any ingredients that couldn't be matched.

### Suggested order

1. Keep schema.org `nutrition` on import and show it per serving. Small change.
2. Add the trimmed USDA table and the saved name matches, and calculate totals for every recipe, including ones typed
   in by hand.

## Calorie counter and food tracker

Log what you eat each day and total the calories and macros, with daily goals. Builds on the nutrition work above:

- Log a recipe serving (using its computed nutrition), a pantry item (Open Food Facts data for barcoded items), or a
  plain food from the USDA table with a quantity.
- Taking a recipe's ingredients out of the pantry could offer to log servings eaten.
- Daily totals against goals, and a history view.
- Per-user, private data, unlike the shared recipe book.
