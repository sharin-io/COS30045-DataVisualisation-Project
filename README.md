# ASEAN Health Insights (COS30045)

[![GitHub license](https://img.shields.io/github/license/sharin-io/COS30045-DataVisualisation-Project)](https://github.com/sharin-io/COS30045-DataVisualisation-Project/blob/main/LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/sharin-io/COS30045-DataVisualisation-Project)](https://github.com/sharin-io/COS30045-DataVisualisation-Project/issues)
![Project Status](https://img.shields.io/badge/Status-Completed-brightgreen)

Interactive D3.js visualization of life expectancy, birth rates, and population across ASEAN countries. The site uses maps, heatmaps, and charts built from OECD, World Bank, and related public datasets.

Built by students at Swinburne University of Technology for COS30045 Data Visualisation.

Live site: https://sharin-io.github.io/COS30045-DataVisualisation-Project/

## About the project

The project presents ASEAN health and demographic trends for policymakers, researchers, and the general public. Static tables made it difficult to compare countries or see change over time, so the site uses interactive views instead.

The visualization covers:

- Total life expectancy, 2013-2022
- Male and female life expectancy, 2013-2022
- Birth rates, 1990-2023
- Population and growth across ASEAN countries

Countries included: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, Philippines, Singapore, Thailand, and Vietnam.

## Target audience

- Policymakers, for healthcare and demographic planning
- Researchers, for regional health and population analysis
- General public, for a clearer view of ASEAN health trends

## Data sources

Primary:

- OECD Health Statistics: life expectancy, healthcare, and demographic statistics

Additional:

- World Bank: Life Expectancy at Birth, Total (Years) - ASEAN
- Statista: Life Expectancy in ASEAN Countries
- Macrotrends: Life Expectancy in ASEAN Countries
- ASEAN population and demographic data

Map geometry is stored locally in `asia.geojson`. The original map file omitted Singapore; the boundaries were reconstructed so Singapore and Malaysia render correctly. Birth-rate values are joined to the map from `data/BR.csv`.

## Visualizations

| Page | Chart | What it shows |
|---|---|---|
| `index.html` | Landing page | Overview, embedded charts, gender analysis links, and key insights |
| `html/LET.html` | Heatmap | Total life expectancy by country and year, with hover tooltips |
| `html/LEM.html` | Radial chart | Male life expectancy trends |
| `html/LEF.html` | Line chart | Female life expectancy trends |
| `html/POP.html` | Circle pack | Population size grouped by country tier, with growth-rate tooltips |
| `html/BR.html` | Choropleth map | Birth rates by year, with slider, play control, zoom, and country search |

The landing page also embeds a birth-rate map preview, the life-expectancy heatmap, and the population chart.

## Interactions

- Hover tooltips on charts and the map
- Year slider and play/pause animation on the birth-rate map
- Map zoom and click-to-focus for small countries such as Singapore
- Country search on the birth-rate page
- Intro guidance and chart notes on the detail pages

## Technologies

- D3.js v7 for charts and the choropleth map
- HTML and CSS for page structure and styling
- Tailwind CSS (CDN) on the landing page
- JavaScript for data loading, filtering, and interaction
- CSV and GeoJSON for local data
- GitHub for version control

## File structure

```
.
├── index.html
├── asia.geojson
├── html/
│   ├── BR.html
│   ├── LET.html
│   ├── LEM.html
│   ├── LEF.html
│   └── POP.html
├── script/
│   ├── BR.js
│   ├── LET.js
│   ├── LEM.js
│   ├── LEF.js
│   └── POP.js
├── data/
│   ├── BR.csv
│   ├── LET.csv
│   ├── LEM.csv
│   ├── LEF.csv
│   └── POP.csv
├── style/
│   ├── main.css
│   ├── BR.css
│   ├── LE.css
│   ├── POP.css
│   └── HF.css
├── chartpic/
├── README.md
└── LICENSE
```

## Run locally

This is a static site. Serve the project folder over HTTP so the map can load `asia.geojson` and `data/BR.csv`.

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
