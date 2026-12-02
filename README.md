# Keep Up: The Burden of Rent

[View the visualization](https://dr.eamer.dev/datavis/poems/keep-up/)

*How much does it cost to keep up with the Joneses?*

I plot rent burden across US counties and county equivalents, including Puerto Rico municipalities, using Census ACS 2022 data. Each of the 3,221 dots represents one area with usable income data; dots where more than 40% of renters pay at least 30% of income toward rent glow.

## What It Shows

The question driving this is simple: how many hours at minimum wage does it take to cover rent?

Each dot encodes:

| Encoding | Variable |
|----------|---------|
| X axis | Median household income (log scale) |
| Y axis | Percentage of renters paying 30%+ of income toward rent; higher percentages appear lower before canvas rotation |
| Size | Renter households (sqrt scale) |
| Color/glow | Rent burden severity, from blue through red to orange; values over 40% glow |

Hover any dot to see the county name, rent burden percentage, median income, and estimated hours at minimum wage to cover one month's rent. Open **County data** for the same information in a keyboard-reachable table.

The canvas rotates dynamically to match your viewport's diagonal angle, so the data always aligns with the corner-to-corner axis regardless of screen size.

## Controls

| Input | Action |
|-------|--------|
| Mouse move | Highlight nearest county |
| Click | Toggle UI element lock |
| Touch | Highlight nearest county |
| Tab, then Enter or Space | Open County data or pause/resume animation |

Browser zoom is enabled. Animation starts paused when the browser requests reduced motion; the pause/resume button also controls it directly.

## Data

- **Source**: US Census Bureau, American Community Survey 2022 (ACS 5-Year Estimates)
- **File**: `data/housing_crisis_merged.csv`
- **Coverage**: 3,222 records across all 50 states, DC, and 78 Puerto Rico municipalities
- **Plotted**: 3,221 points. Loving County, Texas has the missing-income sentinel `-666666666` and fails the positive-income filter. The plot also requires a rent burden value and a positive renter count.
- **Fields used**: `median_household_income`, `pct_rent_burdened_30plus`, `total_renters`, and `hours_at_min_wage_for_rent`. `total_renters` matches `renter_occupied` in the CSV and counts households, not individual people.
- **Wage assumption**: Every stored hours value equals `median_gross_rent / 7.25`, rounded to whole hours. I use this as an estimate at a uniform $7.25 hourly wage, before taxes, without state or local wage differences.

The repository contains the merged CSV, but no extraction script, ACS variable IDs, or formula for the rent burden denominator. I cannot confirm the original ACS variable mapping from these files alone. The percentages describe the share of renters paying 30%+ of income toward rent, not the percentage of income a typical household spends on rent.

## Files

```
keep-up/
├── index.html                      # Full visualization, inline JS/CSS
├── data/
│   └── housing_crisis_merged.csv   # 3,222 county-level records, Census ACS 2022
└── social-cards/
    └── keep-up.png                 # 1200x630 Open Graph image
```

## Tech Stack

D3.js v7 (scales and data loading), Canvas 2D, vanilla JavaScript.

D3.js loads from an external host and must be available for the visualization and data table. Fonts also load externally, with system fallbacks. There is no build step or automated test suite in this repository. The data is a static 2022 snapshot; it does not reflect current rents or wages.

## Running Locally

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

Part of the [data poems collection](https://dr.eamer.dev/datavis/poems/) at dr.eamer.dev.

## License

[MIT](LICENSE).
