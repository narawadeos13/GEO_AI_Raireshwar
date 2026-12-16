# ⛰️Raireshwar Plateau: Satellite-First Field Study

Seasonal Sentinel-2 analysis of Raireshwar Plateau (Bhor, Pune district), followed by a field visit that confirmed some satellite readings and corrected others.

Part of my **Sahyadri Ecosystem Research**, with Raireshwar as the pilot site.

📄 **Full report:** [REPORT.md](REPORT.md)
📓 **Analysis notebook:** [Raireshwar_study_notebook.ipynb](Raireshwar_study_notebook.ipynb)

---

## The idea

1. Compare satellite imagery across seasons before visiting and write down hypotheses.
2. Visit the site, log GPS-tagged points, talk to villagers.
3. Report what held up, what changed, and what was wrong.

## Headline results

Of 11 pre-visit hypotheses: 4 confirmed, 2 revised, 1 not supported, 1 unresolved, 3 partly verified or untested.

- **Seasonal water supported.** Villagers described 7 seasonal ponds on the east side. A pond point shows a strong open-water signal after the monsoon (NDWI +0.57) that vanishes in the dry season.
- **Seven soil colours** were found together at a single point.
- **The "ancient route" was a village road.** The bare south line is a route used by the nearby village as its main transport route.
- **A hypothesised historic boundary was not supported.** The plateau edge is a natural basalt escarpment, not a built fort wall.
- **The lake's drying is not shown by the satellite numbers at the sampled pixel.** It rests on field and villager information. The report explains why and how to test it properly.
- **A probable Kondana soft-furred rat sighting** (burrow GPS-marked). Unconfirmed, and the species is already documented elsewhere in the Sahyadri.

## Data

| | |
|---|---|
| Satellite (exploratory) | Sentinel-2 L2A, tile T43QCA, 10 m. Three scenes compared in QGIS |
| Satellite (quantified) | `COPERNICUS/S2_SR_HARMONIZED` via Google Earth Engine. Median composites: Oct–Nov 2024 and Apr–May 2025, cloud-masked with SCL |
| Indices | NDVI = (B8 − B4)/(B8 + B4), NDWI = (B3 − B8)/(B3 + B8) |
| Points | 20 total: 14 logged on site (27 June 2026), 6 added later (see report §4) |
| Tools | QGIS, Google Earth Engine (Python API), SW Maps, geopandas, matplotlib |

## Repository structure

```
raireshwar/
├── README.md
├── REPORT.md
├── Raireshwar_study_notebook.ipynb
├── data/
│   ├── Raireshwar_data.csv                 # 20 points
│   └── Raireshwar_seasonal_metrics.csv     # NDVI/NDWI at the points
├── figures/
│   ├── Raireshwar_seasonal_ndvi_comparison.png
│   └── Raireshwar_spectral_reflectance_curves.png
└── docs/
    └── field_notebook/                     # scans of the field notebook
```

## Honest status

This is a pilot: one field day and 20 points, six of which are weaker evidence. One finding (the central geometric patterns) is unresolved, and the notebook quantifies two seasons, not three. A monsoon revisit is planned. See *Limitations* in the report.

## Author

**Om Narawade**, BSc Data Science, SPPU Pune
[GitHub](https://github.com/narawadeos13) · [LinkedIn](https://www.linkedin.com/in/om-narawade-0a992a248)
