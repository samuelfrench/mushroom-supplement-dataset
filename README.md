# Functional Mushroom Supplement Index

Bounded, source-labelled specification data for 46 mushroom supplement SKUs (lion's mane, reishi, cordyceps, turkey tail, chaga, blends; capsules, powders, tinctures). Published by Mushroom Explorer as a read-only open dataset. This repository is the canonical home of the dataset: https://github.com/samuelfrench/mushroom-supplement-dataset

## Files

- [`products.csv`](products.csv) — one row per SKU (46 rows, 40 columns).
- [`products.json`](products.json) — the same records as a JSON array.
- [`fields.json`](fields.json) — field dictionary: name, meaning, data type, unit, nullable, null semantics, formula, encoding.
- [`METHODOLOGY.md`](METHODOLOGY.md) — how values were sourced, tagged and calculated.

Direct downloads:

- https://raw.githubusercontent.com/samuelfrench/mushroom-supplement-dataset/main/products.csv
- https://raw.githubusercontent.com/samuelfrench/mushroom-supplement-dataset/main/products.json
- https://raw.githubusercontent.com/samuelfrench/mushroom-supplement-dataset/main/fields.json

## What the fields cover

Brand, product name, source URL, form, species, blend components, part used, extraction method and ratio, serving size (mg) and servings per container, beta-glucan % and mg per serving, alpha-glucan %, starch %, certificate-of-analysis (COA) URL/lot/report id/date, manufacture month, third-party and heavy-metals testing statements, certifications, one-time and subscription price (USD) with observation date, availability with observation date, derived price per serving and price per gram of beta-glucan, provenance tier, all source URLs, per-field observation receipts (source URL + date), last-verified timestamp, retailer links, and a rule-based transparency tier.

## Provenance rule

Recorded product inputs come from labels, brand pages, retailer listings, or COAs, with per-field sources and observation dates. Unknown or conflicting product inputs remain null. Calculated fields use the documented arithmetic below; transparency tiers use Mushroom Explorer's published rules. A missing value is a documentation limit, not a quality judgment. Provenance tiers: `third-party-COA`, `brand-COA`, `brand-claim`, `retailer-listing`. A COA, a brand statement, and a retailer listing are not treated as equivalent evidence.

Mushroom Explorer does not operate a laboratory and does not test products. Beta-glucan figures are sourced document fields, not independent lab results.

## Derived values

- `pricePerServing` = priceUsd / servingsPerContainer
- `pricePerGramBetaGlucan` = priceUsd / (servingsPerContainer * servingSizeMg / 1000 * betaGlucanPct / 100)
- `betaGlucanMgPerServing` = stated mg per serving, otherwise servingSizeMg * betaGlucanPct / 100

When any required input is missing or a required denominator is nonpositive, the derived value stays null. Price per serving uses each manufacturer's serving unit; serving sizes and formulations differ. These cost calculations do not establish an appropriate dose, effectiveness, safety, or product quality.

## Snapshot

Snapshot published 2026-08-20 on mushroomexplorer.com, which is being retired. sha256, verified equal to the files on the website on 2026-12-25:

- `products.csv` `38455d19ac93c4396d0995532b067977e63e8baa7a8d437a3a3940dcada175d7`
- `products.json` `afcd3d011c13f088d5933a0a63234a3bb7297fab991f392182ece2914d98b375`
- `fields.json` `b04d7110f1aab328f7beba6742d31fae25087f022267b55727de1627c537fc81`

No further updates are planned. This snapshot does not imply that every record was newly verified on publication; price and verification dates are recorded per row.

## License and attribution

CC BY 4.0. Required attribution: "Mushroom Explorer open product dataset", https://github.com/samuelfrench/mushroom-supplement-dataset

## Methodology and corrections

Methodology: [METHODOLOGY.md](METHODOLOGY.md)

Corrections and source disputes: open an issue at https://github.com/samuelfrench/mushroom-supplement-dataset/issues
