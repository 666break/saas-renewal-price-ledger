# SaaS Renewal Price Ledger

A small, reproducible dataset of what six hosting and website-builder vendors actually print on their official pricing pages, checked on 2026-12-09. It exists because "coupon code" search results rarely say whether a discount is a code, an automatic banner, or simply a longer billing term.

## What is here

- `data/annual-plan-ledger.csv` — plan, billing term as printed, term total, monthly equivalent, renewal price, source URL. Blank cells mean the official page did not print the value; they are not estimates.
- `data/coupon-code-checks.csv` — for each brand, whether a public code string exists, what the page shows instead, the conditions, and whether an end date is printed.
- `data/renewal-gaps.csv` — two prices and their arithmetic difference. The `gap_type` column distinguishes a first-term-to-renewal jump from a monthly-view-to-yearly-view saving; the two must not be read as the same thing.

## How the numbers were collected

Official pricing pages were read once on 2026-12-09 in a USD / English locale session. Prices are copied as printed. Where a provider prints only a monthly equivalent, the term total is left blank. Where no renewal field exists, the renewal price is left blank. No hours-per-month assumption, currency conversion, or rounding was applied.

Note on method: Hostinger sells a 48-month term, not a 12-month annual plan. The "12 months" text on that page appears only in the renewal sentence. Cloudways prints monthly and hourly prices only, with no annual term and no renewal price. Namecheap prints monthly and yearly views but no term total and no renewal price. These are recorded as absences, not filled in.

## Known limits

Single-session snapshot. Prices change and promotions expire; the checked date travels with every row. The dataset records what was printed, not what a specific account would be charged at checkout. Nothing here is an endorsement of a provider.

## Source of the working tables

The dated, page-by-page versions of these tables are published at https://couponbun.com/ .
