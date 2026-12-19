# Critical-mineral-screening
# US Critical-Mineral Screening

A Python screening of USGS data on U.S. critical-mineral deposits, asking where critical-mineral resources have been documented but no critical-mineral production is reported.

**Notebook:** `US_Critical_Mineral_Screening.ipynb` (run in Google Colab)

## Data
USGS, *Critical mineral deposits of the United States* (ver. 3.0, September 2026), by Hammarstrom, Woodruff and Dicken. Public domain (CC0). https://doi.org/10.5066/P9K1HBNT

The `2026_CM_deposits` table has 1,271 deposits, each with a state, coordinates, mineral system, deposit type, critical minerals and a USGS production/resource category.

## Method
- Grouped deposits by the USGS category (`DepCat`):
  - **Untapped (429):** "CM resources" and "Past producer + CM resources" (no critical-mineral production reported, but critical-mineral resources or reserves are reported)
  - **Producer (842):** all other categories (past or recent critical-mineral production reported)
- Summarised by commodity, state and deposit type, and mapped locations.

## Findings
- **Nickel and cobalt show the largest untapped share:** 44 of 51 nickel deposits (86%) and 40 of 51 cobalt deposits (78%) have reported resources but no reported production. Platinum (74%), palladium (76%) and rare earths (65%) show the same pattern. Uranium sits at 58% (47 of 81).
- **Copper has the most untapped deposits (173) but is mostly developed** (30% untapped).
- **Minnesota:** 13 of its 18 untapped deposits are nickel-copper-PGE sulfide, and it has no producing deposits in this dataset.
- **Wyoming:** 15 of its 25 untapped deposits are sandstone uranium.
- **Alaska** has the largest untapped inventory (84 deposits), led by porphyry/skarn copper.

## Limitations
- These are counts of deposits, not tonnage, grade or economics. A documented resource does not mean a deposit is economic to mine.
- "Untapped" means no critical-mineral production is reported in this dataset, not that the site was never mined.
- Deposits listing several minerals count once per mineral, so commodity totals exceed the deposit count.
- Percentages for small groups (for example palladium, 21 deposits) are sensitive to small changes.
- One record's rank does not match its category; grouping uses the category.

## Link to environmental remediation
Opening new mineral resources raises groundwater and contamination questions. See my companion project, a groundwater plume and pump-and-treat simulation: https://github.com/prosperanamanya/plume-remediation-model

## Tools
Python, pandas, matplotlib, USGS ScienceBase
