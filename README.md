# Algerian Wilayas Dashboard — ArcGIS + D3.js

Practical work (TP) in geographic data visualization: an interactive dashboard that links an
ArcGIS map with D3.js charts of Algerian wilayas.

**Live demo (original TP):** https://oussa29-dev.github.io/GeoVis-D3/ArcGIS_D3.html

**Live demo (enhanced with the course principles):** https://oussa29-dev.github.io/GeoVis-D3/ArcGIS_D3_enhanced.html

Everything (HTML, CSS and JavaScript) is in a single file, [`ArcGIS_D3.html`](ArcGIS_D3.html), as required
by the assignment. It loads the ArcGIS Maps SDK for JavaScript and D3.js from their CDNs, so it needs an
internet connection.

## Tasks completed

| Task | What was done |
|---|---|
| 1. Extend the dataset | Added two wilayas, **Batna** and **Ouargla** (10 wilayas in total). |
| 2. Different colors | One color per wilaya with `d3.schemeTableau10`, shared by the map, the bar chart, the pie chart and the bubble chart. The palette choice is justified in the code. The selection uses a neutral dark outline. |
| 3. Pie chart | Population distribution built with `d3.pie()` and `d3.arc()`, labelled directly on the slices. |
| 4. Bar chart | Population or unemployment, switched with the indicator dropdown, with axis labels and readable wilaya names. |
| 5. Linked views | Selecting a wilaya in any view highlights it in all the others; selecting it in a chart zooms the map to it. |

## Extra features

- **Bubble chart:** population (x) against unemployment rate (y), with the average unemployment rate as a dashed line.
- **Chart switch:** shows the bar, pie or bubble chart, one at a time, next to the map.
- **Fisheye lens on the map:** a flat-top lens (Carpendale) that follows the mouse, rectangular or circular.
  It shows the map rendered at a higher zoom level, so it reveals real extra detail (roads, place names),
  not just enlarged pixels.
- **Full-screen layout:** the page fits the screen without scrolling.

## Enhanced version

[`ArcGIS_D3_enhanced.html`](ArcGIS_D3_enhanced.html) applies the principles of the information
visualization course to the same data: Shneiderman's mantra (overview, zoom & filter, details on demand),
a proportional-symbol map (circle area ∝ population, colour = unemployment rate), sequential colour scales
for quantitative data, direct labels, message titles and an average annotation.
[`CHANGES.md`](CHANGES.md) lists which course principle drove each change.

## Running it locally

Open the folder in Visual Studio Code and use **Open with Live Server** on `ArcGIS_D3.html`.

## Data

Teaching dataset only: population and unemployment values are illustrative, not official statistics.
Coordinates are approximate city-centre locations.
