# How the product index is sourced and scored

Saved from the methodology page of mushroomexplorer.com on December 25, 2026. That website is being retired, and this repository is now the home of the dataset. The text is unchanged except that links to other pages of the website, and one sentence that pointed to its cost calculator, were removed. Where the text says "the index", it means the product index that `products.csv` and `products.json` hold.

The product index is a spec-first comparison of mushroom supplement SKUs. Every number in it is aggregated from data that a brand or an independent laboratory has already published — Certificates of Analysis (COAs), brand specification sheets, and retailer listings. We do not operate a laboratory and do not test products ourselves. Each specification is tagged with the strongest real source behind it, links to that source, or is marked as not disclosed. We never carry a number we cannot point at.

## Provenance tags

Every specification carries a provenance tag that records the strongest evidence behind it. Two products can both list a beta-glucan percentage, but a value from an independent lab report and a value printed on a label are not the same quality of evidence, and the index makes that difference visible rather than hiding it.

- **Third-party COA** (Strongest). The value comes from a Certificate of Analysis produced by an independent laboratory (for example, Eurofins) that assayed a specific batch. This is measured data, not a claim.
- **Brand COA** (Strong). The value comes from a COA the brand published, but the assay was run in-house or the testing lab is not independently identifiable. Documented, but not independently verified.
- **Brand-claimed** (Weak). The value is stated by the brand on its label or product page with no COA to back it. Treat it as a claim, not a measurement.
- **Retailer listing** (Weakest). The value is taken from a marketplace listing (for example, an Amazon detail page) and is not corroborated by the brand or a lab.

Where a spec has a real source, the value links to it. Where a brand does not disclose a value, the field is left blank and shown as "Not disclosed" — it is never filled with an estimate.

## Beta-glucan %

The index records a beta-glucan percentage only when a product label, brand page, or brand-published certificate of analysis states one. The displayed number is a sourced label or document field, not a laboratory result produced or independently verified by Mushroom Explorer.

If the current source does not state an exact value, the record says "Not disclosed." A missing value is a documentation limit; it is not converted into a product-quality judgment or an estimated percentage.

Alpha-glucan and starch are separate fields. They appear only when the cited source states them; one is never substituted for the other.

**COA result vs. guaranteed minimum.** A lot-specific COA result and a label guarantee are different source types. The record names the source type and links the current public document when one exists. Source type does not change the value formula.

## Price per gram of beta-glucan

For records with all four required inputs, the index computes price per gram of label- or COA-stated beta-glucan. Records missing price, servings per container, serving size, or beta-glucan percentage remain visible but unranked.

It is computed as: price per gram of beta-glucan = price ÷ servings per container ÷ serving grams ÷ beta-glucan fraction.

`priceUsd / (servingsPerContainer × servingSizeMg / 1000 × betaGlucanPct / 100)`

This is a normalization of published inputs, not an effectiveness, safety, or product-quality score. When any required input is absent, the result stays null rather than being estimated.

## What we don't do

- **No paid placements.** Product ordering and the normalization formula do not use compensation. Retailer links are currently untagged; if affiliate links are introduced later, they will be disclosed next to the link and will not change the data or formula.
- **No invented specs.** When a brand does not disclose a value, the field is null. We do not estimate, infer, or fill a gap with a plausible-looking number.
- **No reviews or verdicts.** Product pages display stored fields, missing-data states, sources, and deterministic calculations rather than a recommendation.
- **No lab of our own.** We aggregate published COAs and brand specifications. We do not claim first-hand testing of any product.
