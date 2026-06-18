# NutriCheck JSON data package

Generated: 2026-06-18

This package is designed for the new `officialjivaro/NutriCheck` repo.

## Folder structure

```text
NutriCheck/
├── README.md
└── data/
    ├── daily-values.json
    ├── index.json
    ├── nutrients.json
    ├── schema.json
    ├── search-index.json
    └── ingredients/
        ├── a.json
        ├── b.json
        ├── c.json
        ├── d.json
        ├── e.json
        ├── f.json
        ├── g.json
        ├── h.json
        ├── i.json
        ├── j.json
        ├── k.json
        ├── l.json
        ├── m.json
        ├── n.json
        ├── o.json
        ├── p.json
        ├── q.json
        ├── r.json
        ├── s.json
        ├── t.json
        ├── u.json
        ├── v.json
        ├── w.json
        ├── x.json
        ├── y.json
        └── z.json
```

## Data design

- `data/index.json` is the lightweight manifest for the app.
- `data/search-index.json` contains only searchable names, aliases, categories, kinds, and file paths.
- `data/ingredients/a.json` through `data/ingredients/z.json` contain the full item records, split alphabetically by the first letter of the item name.
- `data/nutrients.json` defines labels, canonical units, display units, and which nutrients have Daily Values.
- `data/daily-values.json` stores FDA Daily Values as `amount_g` in grams for app calculations. Calories are stored separately as `calorie_reference_kcal`.
- `data/schema.json` documents the JSON shape.

## Nutrition value rules

Ingredient/product nutrition values are normalized per 100 g edible portion or 100 g product.
Mass nutrients are stored in grams. Calories are stored in kcal.

Example DV formula:

```js
const gramsEaten = 50;
const proteinPer100g = item.nutrients.protein;
const proteinDv = dailyValues.daily_values.protein.amount_g;
const percentDv = ((proteinPer100g * gramsEaten / 100) / proteinDv) * 100;
```

## Current counts

- Ingredient files: 26
- Items: 113
- Nutrients: 23

## Notes

- Meals are intentionally excluded.
- Single ingredients and common store-bought products are included.
- This is a starter/reference dataset. Review nutrition values against your preferred authoritative nutrition source before treating it as production-grade nutrition data.
