# ASEAN Health Insights (COS30045)

[![GitHub license](https://img.shields.io/github/license/sharin-io/COS30045-DataVisualisation-Project)](https://github.com/sharin-io/COS30045-DataVisualisation-Project/blob/main/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/sharin-io/COS30045-DataVisualisation-Project)](https://github.com/sharin-io/COS30045-DataVisualisation-Project/issues)
![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen)

An interactive D3.js analysis of ASEAN life expectancy, birth rates, and population. The dashboard uses maps, heatmaps, and charts to compare health indicators across 10 Southeast Asian countries.

🔗 Live site: [sharin-io.github.io/COS30045-DataVisualisation-Project](https://sharin-io.github.io/COS30045-DataVisualisation-Project/)

COS30045 Data Visualisation, Swinburne University of Technology, 2024.

## Contents

- [About the project](#about-the-project)
- [Preview](#preview)
- [Data](#data)
- [Charts](#charts)
- [Key findings](#key-findings)
- [Features](#features)
- [Development process](#development-process)
- [Run locally](#run-locally)
- [Team](#team)

## About the project

This project turns public health tables into interactive views that policymakers, researchers, and the public can compare quickly.

The analysis asks how life expectancy, birth rates, and population differ across ASEAN countries, and how those measures have changed over time.

Countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, Philippines, Singapore, Thailand, Vietnam.

### Purpose

- Life expectancy trends
- Birth-rate change
- Population demographics
- Future implications of these health patterns

### Target audience

- Policymakers, for healthcare and demographic planning
- Researchers, for regional health and population analysis
- General public, for a clearer view of ASEAN health trends

## Preview

Birth-rate map

![ASEAN birth-rate choropleth map](chartpic/map.png)

Life expectancy heatmap

![Total life expectancy heatmap, 2013-2022](chartpic/total-heatmap.png)

Population circle pack

![ASEAN population circle pack chart](chartpic/population.png)

## Data

Primary source:

- OECD Health Statistics: life expectancy, healthcare, and demographic statistics

Additional sources:

- World Bank: Life Expectancy at Birth, Total (Years) - ASEAN
- Statista: Life Expectancy in ASEAN Countries
- Macrotrends: Life Expectancy in ASEAN Countries
- ASEAN population and demographic data

| File | Measure | Period |
|---|---|---|
| `data/LET.csv` | Total life expectancy | 2013-2022 |
| `data/LEM.csv` | Male life expectancy | 2013-2022 |
| `data/LEF.csv` | Female life expectancy | 2013-2022 |
| `data/BR.csv` | Birth rate | 1990-2023 |
| `data/POP.csv` | Population | 2003-2023 |
| `asia.geojson` | Map boundaries, including Singapore | Current |

## Charts

| Page | View | Use |
|---|---|---|
| `html/LET.html` | Heatmap | Compare total life expectancy by country and year |
| `html/LEM.html` | Radial chart | Review male life expectancy |
| `html/LEF.html` | Line chart | Track female life expectancy |
| `html/BR.html` | Choropleth | Map birth rates from 1990 to 2023 |
| `html/POP.html` | Circle pack | Compare population size and growth |

`index.html` is the landing page, with chart previews and key insights.

## Features

- Hover tooltips on the charts and map
- Year slider and play control on the birth-rate map
- Map zoom and country search, including small countries such as Singapore
- Chart notes and key observations on each analysis page

## Key findings

- Singapore has the highest total life expectancy in the series: 82.4 years in 2013 and 83.0 years in 2022.
- Birth rates fell in every ASEAN country from 1990 to 2023. Singapore and Thailand are near 8 births per 1,000 people in 2023.
- Indonesia is the largest population in the 2023 extract. From 2003 to 2023, Malaysia and Singapore grew fastest in this table.

## Storytelling approach

1. Guided narrative flow: introduce ASEAN health trends, then move into life expectancy, birth rates, and population.
2. Context-rich explanations: chart pages include descriptions and key observations.
3. Progressive disclosure: users start with the overview, then open a chart for tooltips, year controls, and country detail.

## Development process

1. Initial setup
   - Established the OECD, World Bank, and related data sources
   - Built the landing-page layout and linked analysis pages

2. Visualization development
   - Implemented the heatmap, gender charts, population chart, and birth-rate map in D3.js
   - Encoded health and demographic measures for country and year comparison

3. Interactivity
   - Added tooltips, hover effects, year controls, map zoom, and country search

4. Data and map fixes
   - Reconstructed Singapore and Malaysia boundaries in the GeoJSON
   - Joined birth-rate values to map features and skipped missing life-expectancy cells

## User experience

- Simple navigation from the landing page to each chart
- Clear hierarchy between overview, charts, and insights
- Consistent colour, type, and layout across pages
- Colour scales chosen so country differences are easy to read

## Tools

- D3.js v7 for charts and the choropleth map
- HTML and CSS for page structure and styling
- JavaScript for data loading and interaction
- CSV and GeoJSON for local analysis files
- GitHub for version control

## File structure

```
.
├── index.html
├── asia.geojson
├── html/
├── script/
├── data/
├── style/
├── README.md
└── LICENSE
```

## Run locally

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000)

## Team

- Shin Thant Thi Ri - [@sharin-io](https://github.com/sharin-io)
- Yadanar Theint - [@Treasure-Mei-box](https://github.com/Treasure-Mei-box)

## Contributing

See [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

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
