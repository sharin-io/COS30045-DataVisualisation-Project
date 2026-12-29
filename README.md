# ASEAN Health Insights (COS30045)

[![GitHub license](https://img.shields.io/github/license/sharin-io/COS30045-DataVisualisation-Project)](https://github.com/sharin-io/COS30045-DataVisualisation-Project/blob/main/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/sharin-io/COS30045-DataVisualisation-Project)](https://github.com/sharin-io/COS30045-DataVisualisation-Project/issues)
![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen)

A data analysis and visualization project on ASEAN life expectancy, birth rates, and population. The dashboard uses maps, heatmaps, and charts to compare health and demographic indicators across 10 Southeast Asian countries.

Built by students at Swinburne University of Technology for COS30045 Data Visualisation.

Live site: https://sharin-io.github.io/COS30045-DataVisualisation-Project/

## Analysis objective

The goal is to turn public health and demographic tables into a form that policymakers, researchers, and the public can compare quickly.

The analysis asks:

- How does life expectancy differ across ASEAN countries, and how did it change from 2013 to 2022?
- Where are male and female life expectancy patterns different?
- How have birth rates moved from 1990 to 2023?
- How is population distributed, and which countries grew fastest from 2003 to 2023?

Countries in scope: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, Philippines, Singapore, Thailand, and Vietnam.

## Data sources

Primary source:

- OECD Health Statistics, used for life expectancy and related health indicators

Supporting sources:

- World Bank, Life Expectancy at Birth, Total (Years)
- Statista and Macrotrends, ASEAN life expectancy series
- ASEAN population and demographic data

Local analysis files:

| File | Grain | Measure | Period |
|---|---|---|---|
| `data/LET.csv` | Country-year | Total life expectancy (years) | 2013-2022 |
| `data/LEM.csv` | Country-year | Male life expectancy (years) | 2013-2022 |
| `data/LEF.csv` | Country-year | Female life expectancy (years) | 2013-2022 |
| `data/BR.csv` | Country-year | Birth rate | 1990-2023 |
| `data/POP.csv` | Country-year | Population | 2003-2023 |
| `asia.geojson` | Country polygon | Map geometry, including Singapore | Current boundaries |

## Data preparation notes

- Life expectancy files use `NA` or `-` for missing country-year values. The heatmap skips those cells instead of treating them as zero.
- Philippines total life expectancy is present only for 2015. Thailand total life expectancy is present for 2016-2020.
- Birth-rate records use ISO-style country codes (`BRN`, `SGP`, and so on) and are joined to map features by country id.
- The original GeoJSON omitted Singapore. The boundaries were reconstructed so Singapore and Malaysia appear on the choropleth. Singapore remains a small polygon on a full regional view, so the map supports zoom and country search.
- Population and life expectancy charts are built for comparison, not for forecasting.

## Methods and views

| View | Analytical use |
|---|---|
| Life expectancy heatmap | Compare countries and years in one matrix; colour bands mark below 70, 70-75, and above 75 years |
| Male radial chart | Show male life expectancy patterns by country |
| Female line chart | Track female life expectancy over time |
| Birth-rate choropleth | Map fertility levels by year, with a 1990-2023 slider |
| Population circle pack | Compare relative population size and growth rate |

These views support ranking, trend checks, missing-data awareness, and geographic comparison. They do not replace official statistical releases.

## Findings from the project tables

Life expectancy:

- Singapore remains the highest in the total series, at 82.4 years in 2013 and 83.0 years in 2022.
- In 2022, total life expectancy is 76.4 in Brunei, 73.6 in Vietnam, 73.3 in Cambodia, 71.9 in Indonesia, 67.1 in Myanmar, and 67.0 in Laos.
- Female life expectancy is higher than male life expectancy in every country with comparable 2022 values. Singapore is 85.2 for females and 80.7 for males.

Birth rates:

- Every ASEAN country in `data/BR.csv` has a lower birth rate in 2023 than in 1990.
- The steepest declines include Cambodia (46.37 to 20.75), Laos (42.49 to 21.27), and the Philippines (34.52 to 16.02).
- Singapore and Thailand are already near 8 births per 1,000 people in 2023 (8.20 and 8.24).

Population:

- Indonesia is the largest population in the 2023 extract, at about 281.2 million.
- From 2003 to 2023, Malaysia grew by 42.3 percent and Singapore by 39.9 percent. Thailand grew by 10.5 percent, the slowest change in this table.

## Limitations

- Coverage is uneven. Some life expectancy years are missing, especially for the Philippines and Thailand.
- Source tables were compiled from public OECD, World Bank, and related series; definitions and update cycles can differ by publisher.
- The dashboard is descriptive. It does not estimate causal effects of policy, healthcare spending, or COVID-19.
- Landing-page summary cards are presentation values and should not be used as calculated regional totals.

## Tools

- D3.js v7 for the heatmap, charts, and choropleth
- HTML, CSS, and JavaScript for the analysis pages
- CSV and GeoJSON for the analysis extracts
- GitHub for version control

## Development process

1. Initial setup
   - Collected and organised the OECD, World Bank, and related source tables into CSV extracts
   - Built the landing-page layout and linked analysis pages

2. Visualization development
   - Implemented the heatmap, gender charts, population chart, and birth-rate map in D3.js
   - Encoded the health and demographic measures for country and year comparison

3. Interactivity
   - Added tooltips, hover states, year controls, map zoom, and country search

4. Data and map fixes
   - Reconstructed missing Singapore and Malaysia boundaries in the GeoJSON
   - Joined birth-rate values to map features and handled missing life-expectancy cells

The original notes also listed cross-device testing and large-dataset performance work. Those checks are not documented in this repository, so they are left out of the completion claims.

## File structure

```
.
├── index.html
├── asia.geojson
├── html/          # analysis pages
├── script/        # D3.js chart logic
├── data/          # CSV extracts
├── style/
├── README.md
└── LICENSE
```

## Run locally

Serve the folder over HTTP so the map can load the GeoJSON and birth-rate CSV.

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Team

- Shin Thant Thi Ri - [@sharin-io](https://github.com/sharin-io)
- Yadanar Theint - [@Treasure-Mei-box](https://github.com/Treasure-Mei-box)

## Contributing

See [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md).

## License

MIT License. See [LICENSE](LICENSE).

## Security

See [`.github/SECURITY.md`](.github/SECURITY.md).

## Resources

- [D3.js documentation](https://d3js.org/documentation)
- [OECD Health Statistics](https://www.oecd.org/health/health-statistics/)
- [World Bank data](https://data.worldbank.org/)
- [Statista](https://www.statista.com/)
- [Macrotrends](https://www.macrotrends.net/)

## Status

Completed, November 2024. Version 1.0.0.
