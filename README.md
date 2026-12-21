# Raireshwar Plateau: Satellite Analysis and Field Verification

A geospatial pilot study combining seasonal Sentinel-2 imagery, GIS analysis and on-site observations at Raireshwar Plateau, Bhor, Pune district, Maharashtra.

**Research focus:** understanding how satellite-derived patterns compare with conditions observed on the ground, and documenting where the evidence supports, changes or fails to support an initial interpretation.

 > **Project status:** Independent geospatial research pilot. This is not a completed GeoAI application or a comprehensive ecological assessment.

---

## At a glance

| Item | Current scope |
|---|---|
| Study area | Raireshwar Plateau, Bhor, Pune district, Maharashtra |
| Remote-sensing data | Sentinel-2 Level-2A surface reflectance |
| GIS and analysis | QGIS, Google Earth Engine Python API, GeoPandas, pandas, Matplotlib |
| Satellite analysis | Seasonal NDVI and NDWI comparison |
| Field verification | 14 GPS-tagged observations recorded during the 27 June 2026 visit |
| Working point dataset | 20 locations; 6 were added after the field visit and have weaker verification |
| Research design | 11 pre-visit hypotheses compared with satellite and field evidence |
| Main outputs | Research report, analysis notebook, point data, GeoJSON layers and figures |

## Research question

**How reliably can seasonal satellite imagery help identify and interpret environmental, land-use and landscape features on Raireshwar Plateau—and what changes when those interpretations are checked in the field?**

The workflow was designed to avoid treating a satellite classification or visual pattern as ground truth.

## Study workflow

1. **Remote-sensing reconnaissance** — compare Sentinel-2 scenes across seasons in QGIS and identify features that warrant investigation.
2. **Hypothesis formation** — record 11 pre-visit interpretations before field verification.
3. **Field observation** — visit the plateau, record GPS locations, photographs and notes, and speak with local residents.
4. **Seasonal measurement** — use Google Earth Engine to create cloud-masked seasonal composites and calculate NDVI and NDWI.
5. **Evidence comparison** — compare the original interpretations with field observations and point-level satellite measurements.
6. **Limitations and next steps** — distinguish verified observations from partial, unresolved and untested claims.

## Selected findings

The current report classifies the 11 initial hypotheses as follows:

- **4 confirmed**
- **2 revised after field observations**
- **1 not supported**
- **1 unresolved**
- **3 partly verified or not tested**

Examples:

- **Kondana soft-furred rat (*Millardia kondana*) — tentative field observation:** at P002, a small brown-golden rodent was briefly seen leaving a burrow on the stairs at the top of the plateau. The burrow opening was estimated at 1–2 inches, GPS-marked and photographed; the animal itself was not photographed. The appearance and burrow context prompted a tentative comparison with *M. kondana*. A 2021 small-mammal study describes the species as endemic to the northern Western Ghats, known from four forts—Sinhgad, Torna, Rajgad and Raireshwar—and identifies it as Critically Endangered. This is a plausible but unconfirmed field identification—not a confirmed species record or a new locality record. Follow-up should involve a mammal specialist and diagnostic evidence. [Bajaru et al. (2021), Journal of Threatened Taxa](https://doi.org/10.11609/jott.5710.13.2.17619-17629).
- **Seasonal ponds:** villagers described seven seasonal ponds on the eastern side. A satellite-selected sample location shows a stronger post-monsoon water signal than in the dry-season composite. The individual ponds were not all surveyed, so this is supporting evidence rather than independent confirmation of the count.
- **South-side route:** a feature initially interpreted as a possible historic route was identified during the visit as a route serving a nearby village.
- **Plateau edge:** the hypothesised continuous fortification boundary was not supported by the field observations; the edge is described in the report as a natural basalt escarpment.
- **Lake seasonality:** the sampled satellite pixel does not independently demonstrate that the lake dries. That observation currently rests on field notes and local accounts and needs polygon-level and additional seasonal analysis.
- **Central geometric patterns:** the field notebook and point table contain conflicting interpretations. This remains unresolved and should not be presented as a confirmed finding.

These results are deliberately reported with uncertainty. The purpose of field verification is to correct interpretations, not to make every initial hypothesis appear successful.

## Satellite data and indices

The quantitative notebook uses the Google Earth Engine collection:

`COPERNICUS/S2_SR_HARMONIZED`

- **Post-monsoon composite:** 1 October–30 November 2024
- **Dry-season composite:** 1 April–30 May 2025
- **Composite method:** median
- **Cloud/shadow screening:** Scene Classification Layer (SCL)
- **Spatial scale:** 10 m for point sampling

Indices:

```text
NDVI = (B8 - B4) / (B8 + B4)
NDWI = (B3 - B8) / (B3 + B8)
```

The notebook quantifies two seasonal composites. A January scene was used during the earlier visual QGIS stage; it is not a third quantified composite.

## Repository contents

```text
Raireshwar_Research/
├── README.md
├── REPORT.md
├── Raireshwar_study_notebook.ipynb
├── Data/
│   ├── Raireshwar_data_csv.csv
│   ├── raireshwar(nri)QGIS_may.qgz
│   └── targets_on_raireshwar.kml
├── Figures/
│   ├── Raireshwar_plateau_boundary.geojson
│   ├── Raireshwar_points_all.geojson
│   ├── Raireshwar_seasonal_metrics.csv
│   ├── Raireshwar_seasonal_ndvi_comparison.png
│   └── Raireshwar_spectral_reflectance_curves.png
├── Findings_images/
│   └── RAI001.jpg ... RAI014.jpg
└── LICENSE
```

## Key files

| File | Purpose |
|---|---|
| [Full research report](REPORT.md) | Study context, methods, field observations, hypothesis outcomes and limitations |
| [Analysis notebook](Raireshwar_study_notebook.ipynb) | Google Earth Engine and Python-based seasonal analysis |
| [Point dataset](Data/Raireshwar_data_csv.csv) | Field and interpreted location records |
| [Seasonal metrics](Figures/Raireshwar_seasonal_metrics.csv) | NDVI/NDWI values used in the report |
| [Spatial points](Figures/Raireshwar_points_all.geojson) | Point features for GIS inspection |
| [Working boundary](Figures/Raireshwar_plateau_boundary.geojson) | Analysis-area geometry; not an official plateau boundary |
| [QGIS project](Data/raireshwar(nri)QGIS_may.qgz) | Desktop GIS project |
| [Field photographs](Findings_images/) | Photographic records associated with the field investigation |

## Limitations and evidence quality

This is a pilot study, not a complete ecological inventory or a validated land-management assessment.

- The field visit covered one day (27 June 2026).
- Fourteen locations were recorded during the visit; six additional points were added later and have weaker field verification.
- The seven-pond count is based on local accounts; the ponds were not individually surveyed.
- Point-level measurements can miss the behaviour of larger or mixed land-cover features. The lake should be assessed using a mapped water polygon and additional dates.
- Some locations were selected after reviewing satellite imagery, so measuring those same locations in the imagery is not independent validation.
- The working analysis area is derived from the study points and a buffer. It is not an official plateau boundary.
- The central geometric-pattern interpretation remains unresolved.
- The *Millardia kondana* field identification is tentative: a rodent was briefly seen leaving a photographed, GPS-marked burrow, but the animal itself was not photographed or examined by a mammal specialist. Raireshwar is already a published locality for the species, so this project does not claim a new locality or confirmed species record.

Read the limitations in [REPORT.md](REPORT.md) before reusing any result.

## Reproducibility and use

The notebook and supporting files are provided for inspection and further analysis. Re-running the Earth Engine workflow may require a Google account with Earth Engine access and appropriate Python dependencies. The QGIS project may require local path repair depending on where the repository is downloaded.

Suggested next steps include a monsoon revisit, GPS survey of the reported seasonal ponds, resolving the central-pattern observation, and analysing the lake as a polygon across additional dates.


## Skills and competencies demonstrated

This project provides evidence of the following research and problem-solving capabilities:

- **Problem framing:** translating an initial area of curiosity into a research question and 11 testable pre-visit hypotheses.
- **Research planning:** organising satellite reconnaissance, field observations and seasonal comparison into a defined investigation.
- **Evidence-based reasoning:** comparing remote-sensing outputs with GPS observations, photographs and local accounts rather than treating one source as conclusive.
- **Analytical thinking:** interpreting seasonal NDVI and NDWI patterns and recognising the limits of point-level measurements.
- **Field research and community engagement:** collecting on-site observations and incorporating information shared by local residents.
- **Decision-making under uncertainty:** revising, qualifying or leaving interpretations unresolved when the available evidence is insufficient.
- **Project ownership:** independently developing the study, maintaining its working datasets and documenting its limitations.

**Technical skills applied:** Remote Sensing, GIS, Spatial Analysis, Sentinel-2, Google Earth Engine, QGIS, Python, GeoPandas, pandas and Data Visualisation.

**Broader areas of interest:** Strategic Research, Evidence-Based Decision-Making, Sustainable Development and Systems Thinking. These are areas of interest informed by the project, not claims of professional strategy or management experience.

## About this project

This repository documents the Raireshwar study as a standalone geospatial field-research project. Its scope is the research investigation and supporting evidence, not a software platform.

The project demonstrates a research process: form a question, inspect spatial evidence, test interpretations in the field, document uncertainty and identify what further evidence is needed.

**Author:** Om Narawade  
BSc Data Science, Savitribai Phule Pune University

- [GitHub profile](https://github.com/narawadeos13)
- [LinkedIn](https://www.linkedin.com/in/om-narawade-0a992a248)
