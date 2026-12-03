# Hospitalised Injury Insights: First Nations Australians

An interactive data visualisation project for **COS30045 Data Visualisation**, Tutorial 3 Group 15 (DV03-T15).

The website explores hospitalised road traffic injury counts in Australia from 2011 to 2021. It compares First Nations peoples with non-Indigenous Australians and examines changes over time, road-user groups, age groups, geographic remoteness, and states and territories.

**Live project:** https://dv03-t15.vercel.app/

**GitHub repository:** https://github.com/Yurou413/DV03-T15

## Visualisations

The project contains five interactive sections:

1. **Q1 — National Trend:** Line and bar chart comparing annual injury hospitalisations and percentage changes from 2011.
2. **Q2 — Road Users:** Multi-line chart comparing injury counts across different road-user groups.
3. **Q3 — Age Demographics:** Butterfly chart and heat map comparing injury counts across age groups and Indigenous status.
4. **Q4 — Geographic Remoteness and Equity:** Interactive pie/donut chart showing major cities, regional areas, and remote areas by reporting year.
5. **Q5 — State and Territory Comparison:** Jurisdiction trend line, absolute-change bar chart, and choropleth map.

## Data Sources

- **Bureau of Infrastructure and Transport Research Economics (BITRE)**
  - [Hospitalised injury (2023)](https://www.bitre.gov.au/resource/road-safety/hospitalised-injury)
- **Australian Bureau of Statistics (ABS)**
  - Australian Statistical Geography Standard Edition 3 (2021) state and territory boundaries

The prepared datasets cover the reporting period from 2011 to 2021.

Links:

- [ABS digital boundary files](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs/edition-3-july-2021-june-2026/access-and-downloads/digital-boundary-files)

## Technologies

- HTML5
- CSS3
- JavaScript
- D3.js v7
- CSV and GeoJSON datasets

No package installation or build step is required.

## Run Locally

### Open the deployed website

To view the project without setting it up locally, open the [Vercel website](https://dv03-t15.vercel.app/).

### Run on your computer

Because the visualisations load local CSV and GeoJSON files, use a local web server rather than opening `index.html` directly.

1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and select **Open with Live Server**.

## Project Structure

```text
DV03-T15/
|-- index.html
|-- style.css
|-- loadData.js
|-- wireframe.svg
|-- README.md
|-- charts/
|   |-- Q1.css / Q1.js
|   |-- Q2.css / Q2.js
|   |-- Q3.css / Q3.js
|   |-- Q4.css / Q4.js
|   `-- Q5.css / Q5.js
|-- Final Data/
|   |-- First Nation Hospitalised Injuries/
|   |   |-- Q1.csv
|   |   |-- Q2.csv
|   |   |-- Q3.csv
|   |   `-- Q4.csv
|   `-- State and Territory Hospitalisation Injury Publication/
|       |-- state_territory_annual_injuries.csv
|       `-- state_territory_change_2011_2021.csv
`-- Data/
    |-- australia-states-territories-2021.geojson
    `-- Raw Data/
        |-- First-Nations-hospitalised-injuries-2023.xlsx
        |-- hospitalisation_injury_publication_sep2023.xlsx
        |-- hospitalised-injury-data-dictionary-september-2023.pdf
        `-- state-and-territory-hospitalisation-injury-publication-2023.xlsx
```

## Accessibility and Interaction

- Chart marks support keyboard focus where implemented.
- Interactive filters provide a text label.
- Tooltips display detailed values on hover or focus.
- Responsive SVG containers adapt to smaller screens.
- Reduced-motion and mobile styles are included in the project stylesheets.

## Course

- Unit: COS30045 Data Visualisation
- Semester: Semester 2, 2026
- Group: DV03-T15