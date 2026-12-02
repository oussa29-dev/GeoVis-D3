# ArcGIS + D3 dashboard: what changed, and which course principle drove it

The data, the three linked charts, and the fisheye lens are unchanged in purpose (the lens code is untouched).

| Change | Course principle (page) |
|---|---|
| Toolbar labelled **1 Overview · 2 Zoom & filter · 3 Details on demand**: key numbers (count, total population, average unemployment), two range sliders (population ≥, unemployment ≥) that filter **every** view live, and the map zooms to what remains | Shneiderman's mantra; interaction = filtering, "transformable" views (C3) |
| One shared hover tooltip (rank, share of total, gap to average) on map, bars, slices, bubbles; hovering one view highlights the same wilaya in all others | Details on demand; linked views / brushing (C3) |
| Map becomes a **proportional-symbol (bubble) map**: circle **area ∝ population** (r ∝ √value), biggest drawn first, light transparency, size key | "La carte à bulles", surface ∝ valeur (Geo) |
| Map circle **colour = unemployment rate** with a sequential ramp + colour key | Quantitative data → luminance, hue for categories; ColorBrewer (C3); choropleth logic: rates, not raw totals (Geo) |
| Default colour is **one sequential single-hue ramp** (unemployment rate, light → dark) shared by the map, bars, pie and bubbles, so one legend reads for every view; the old one-colour-per-wilaya palette is kept as a "Colour shows: Wilaya" toggle | Data types → visual variables (C3); colour-blind-safe lightness ramps (C2) |
| Wilaya names written **directly on the map**, placed by a no-overlap algorithm | Direct labelling instead of legends (C1); 10 identity colours exceed short-term memory of 5–9 items (C2) |
| Light grey basemap instead of streets | Luminance contrast: context recedes, data stands out (C2/C3) |
| **Message titles** computed from the data (e.g. "Algiers is the most populous (3.00 M), 1.9× Oran"), updated by the filters | "A title that says the message" (C1) |
| Dashed **average line** with label on the bar chart; bar x-scale fixed on all 10 so filtering never rescales | Annotate on the chart (C1); same scale for comparison (Geo, small multiples) |
| Pie sorted largest → smallest from 12 o'clock, rebuilt for the filtered subset | Reordering by value (C3) |
| Selection = dark outline + others faded (map too); popup removed (the tooltip does that job) | Preattentive pop-out via luminance contrast (C2, diapo 21 "faire ressortir l'important") |
