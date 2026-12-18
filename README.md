# When the Seafloor Becomes Mountains

**30DayMapChallenge 2026 · Day 15 · Inside Out**  
Ananda Dewi (Geonoryx)

## [Explore the interactive map ↗](https://anddewii.github.io/Inside-Out/web/static/)

What would the Java Trench look like if its deepest point became a summit?

This WebGIS turns the seafloor south of Java, Indonesia, upside down. Each underwater cell keeps its latitude and longitude while its elevation changes sign. The deeper the trench, the higher the ridge in the inverted landscape.

**Try it near 110.515° E, 10.265° S.** Hover over the deepest sample on the web map. Switch from **Original depth** to **Inverted height** and watch the same point go from **−7,177 m** to **+7,177 m**.

## Trace a path across the trench

1. In **2D**, select **Original depth** and click **Draw A–B**.
2. Pick two ocean cells on opposite sides of the trench. The cross-section plots elevation in metres against distance from A in kilometres.
3. Select **Inverted height** to flip the same profile. Follow the deepest dip as it becomes a peak.
4. Switch to **3D** to rotate the terrain. Adjust **Vertical exaggeration** to bring out smaller ridges. The slider changes the shape on screen while the values stay in metres.

The map opens in 2D when WebGL is unavailable. Both relief modes and the profile tool work in 2D.

## Why the map shows two depths

The original GEBCO grid covers **105°–115.5° E** and **6.5°–13° S** in WGS84. To keep the map responsive, the web version samples evenly spaced rows and columns from the original 15-arc-second grid. The deepest original cell falls between samples.

| Grid within the study area | Rows × columns | Lowest elevation |
| --- | ---: | ---: |
| Original GEBCO subset | 1,560 × 2,520 | −7,242 m |
| Interactive web map | 260 × 260 | −7,177 m |

The map masks land, cells at sea level and missing data. The inverted heights are an artistic interpretation of bathymetry. They do not represent actual mountain elevations.

## How it works

The [Google Colab notebook](https://github.com/anddewii/Inside-Out/blob/main/Day15_InsideOut_Colab.ipynb) extracts the study area and prepares the sampled grid. The [web app](https://github.com/anddewii/Inside-Out/tree/main/web/static) loads `terrain.json`, calculates the inverted heights in JavaScript and renders the map and profiles with Plotly.js. GitHub Pages hosts the static files.

To preview the published version locally, run this command from the repository root with Python 3 installed.

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory web/static
```

Open [localhost:8000](http://127.0.0.1:8000/). The included terrain grid lets you explore the map without a Google Drive login.

## Credits

**Map and WebGIS** · Ananda Dewi (Geonoryx)  
**Bathymetry** · GEBCO Bathymetric Compilation Group (2026). [*The GEBCO_2026 Grid*](https://doi.org/10.5285/4f68d5c7-45eb-f999-e063-7086abc036fa). NERC EDS British Oceanographic Data Centre NOC.  
**Visualization** · [Plotly.js license](https://github.com/anddewii/Inside-Out/blob/main/web/PLOTLY-LICENSE.txt)

For artistic and educational use. Do not use this map for navigation or safety at sea. [GEBCO terms of use](https://www.gebco.net/data-products/gridded-bathymetry/terms-of-use)
