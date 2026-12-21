# Raireshwar Plateau: Satellite Analysis and Field Verification

**Author:** Om Narawade  
**Programme:** BSc Data Science, Savitribai Phule Pune University  
**Study area:** Raireshwar Plateau, Bhor taluka, Pune district, Maharashtra  
**Field visit:** 27 June 2026  
**Status:** Exploratory pilot study; further field verification required

## 1. Executive summary

This study examines how seasonal satellite imagery can support the interpretation of landscape, water, vegetation and human-use features at Raireshwar Plateau. The work began with a satellite-led reconnaissance, followed by a field visit intended to test the interpretations made before travelling to the site.

Eleven pre-visit hypotheses were recorded. The current assessment classifies four as confirmed, two as revised, one as not supported, one as unresolved, and three as partly verified or not tested. These categories describe the present state of evidence, not statistical validation.

The field visit produced 14 GPS-tagged observations. Six additional locations were later added from satellite interpretation or other notes, giving a working dataset of 20 points. The distinction matters: the six later points do not have the same level of field verification as the 14 observations recorded during the visit.

A central lesson is that satellite patterns are useful for directing investigation, but they do not identify the cause of a pattern by themselves. Field observations and local accounts changed or qualified several initial interpretations.

## 2. Objectives

1. Compare Sentinel-2 imagery across seasonal conditions.
2. Identify landscape features that warrant field investigation.
3. Record hypotheses before field verification.
4. document GPS-tagged observations and local context.
5. Compare field observations with seasonal NDVI and NDWI measurements.
6. Record uncertainty and identify the additional evidence needed.

## 3. Study area and spatial scope

Raireshwar is a basalt plateau in the northern Western Ghats near Bhor, Pune district. The study uses a working analysis area derived from the study points: the convex hull of all 20 points with a 300 m buffer, reported as approximately 21.14 km². A smaller field-observation area was defined from field-source points with a 200 m buffer, reported as approximately 1.79 km².

These are analytical working extents, not official administrative, ecological or geomorphological boundaries of Raireshwar Plateau. They include terrain beyond the plateau top.

The report previously included an elevation range and mean derived from SRTM. Those figures are not retained here as verified results because the current notebook header contains them as typed values rather than a reproducible calculation.

## 4. Data and methods

### 4.1 Exploratory imagery review

Sentinel-2 Level-2A imagery (tile T43QCA, 10 m bands) was visually compared in QGIS. The report records scenes from 30 October 2024 and 3 May 2025, as well as a January 2025 winter scene. The exact January acquisition date should be added to the project records if it is available.

This stage was exploratory. Visual patterns were used to formulate hypotheses, not treated as confirmed land-cover classifications.

### 4.2 Quantitative seasonal analysis

The analysis notebook uses the Google Earth Engine collection:

`COPERNICUS/S2_SR_HARMONIZED`

| Parameter | Description |
|---|---|
| Post-monsoon window | 1 October–30 November 2024 |
| Dry-season window | 1 April–30 May 2025 |
| Composite | Median |
| Cloud/shadow screening | Scene Classification Layer (SCL) classes 3, 8, 9, 10 and 11 removed |
| Sampling scale | 10 m |
| Point measurements | Mean index value sampled at each point |
| Spectral curves | 20 m buffer, as documented in the notebook |

The notebook quantifies two seasonal composites. The January scene belongs to the earlier QGIS visual review and is not a third quantified seasonal composite.

Indices:

```text
NDVI = (B8 - B4) / (B8 + B4)
NDWI = (B3 - B8) / (B3 + B8)
```

NDVI is used here as a spectral indicator related to vegetation greenness. NDWI is used as a water-related spectral indicator. Neither index alone establishes the identity, permanence, ecological condition or cause of a feature.

### 4.3 Field survey

The field visit took place on 27 June 2026. Fourteen locations (P001–P014) were recorded using a phone GPS/camera, SW Maps and field notes. The study also incorporates conversations with residents.

Six further points (P015–P020) were added later. Their sources and verification status differ. They should not be described collectively as 20 field-verified points.

## 5. Hypotheses and current assessment

| ID | Initial interpretation | Current evidence and assessment |
|---|---|---|
| F001 | Seasonal water on the north-east side | Residents described seven seasonal ponds. A satellite-selected sample point has a strong post-monsoon NDWI signal that is close to zero in the dry-season composite. Supports seasonal water at the sampled location; the seven ponds were not individually surveyed. |
| F002 | Square features in the west | Field notes describe square and circular features as associated with seasonal ponds. Confirm the exact feature descriptions against photographs and notes before making a more specific classification. |
| F003 | Central geometric patterns are farmland | Unresolved. The field notebook and point dataset contain conflicting descriptions: erosion-control structures versus agricultural fields. No conclusion is presented. |
| F004 | Multi-colour soil patches | Seven soil colours were recorded at one field location. This is a field observation, not a laboratory soil classification. |
| F005 | Low-vegetation strip on the east | Revised as a natural terrain feature: a horizontal surface meeting a slope, reportedly connected towards the base of Kenjalgad. |
| F006 | Bare line on the south is an old route | Revised. Field notes describe a route serving the nearby village; no heritage-route claim is made. |
| F007 | Micro-vegetation on bare basalt | Not adequately surveyed. Field notes mention two dominant tree types and a possible dominant shrub, but the plant identification and distribution require verification. |
| F008 | NDVI transition marks a historic Machi boundary | Not supported by the field observations. No continuous fort wall was recorded; the plateau edge was interpreted as a natural basalt escarpment. |
| F009 | Settlement on the plateau | Houses and an active local settlement were recorded during the visit. Community descriptions should be attributed to the field notes/local conversations rather than inferred from imagery. |
| F010 | River origin on the west edge | Partly verified: a river was photographed, but its source was not GPS-marked. |
| F011 | Plateau forms a district boundary | Not tested. This remains an unverified statement and should not be repeated as a finding. |

## 6. Selected satellite measurements

The following values are sampled at individual points from the two seasonal composites. They are not area-wide statistics.

| Point | Description | NDVI post-monsoon | NDVI dry season | NDWI post-monsoon | NDWI dry season |
|---|---|---:|---:|---:|---:|
| P003 | Raireshwar Lake | 0.302 | 0.109 | -0.426 | -0.291 |
| P008 | Temple location | 0.286 | 0.183 | -0.355 | -0.319 |
| P011 | Soil observation | 0.516 | 0.239 | -0.560 | -0.392 |
| P015 | Reported seasonal ponds | -0.553 | -0.041 | 0.568 | 0.001 |

### 6.1 Seasonal ponds (P015)

The sampled location has a positive NDWI value in the post-monsoon composite and a value close to zero in the dry-season composite. This is consistent with a seasonal water signal at that location.

However, P015 was selected from satellite interpretation and the reported count of seven comes from local accounts. The ponds were not individually mapped and surveyed. This is therefore a consistency check, not independent confirmation of all seven ponds.

### 6.2 Raireshwar Lake (P003)

The sampled pixel has negative NDWI values in both seasonal composites. These point-level values do not demonstrate that the lake dries by the end of January. The seasonal drying description comes from field notes and local accounts.

A single 10 m pixel may not represent the entire lake, particularly where the sample falls on a shallow, vegetated or mixed shoreline. A stronger test would delineate the lake polygon and compare water extent across multiple dates, including January or February.

### 6.3 Vegetation-related values

NDVI is lower in the dry-season composite at P003, P008 and P011. This indicates a difference in the sampled spectral response between the selected seasonal windows. It does not, by itself, establish the cause of the difference or prove a specific vegetation change at each site.

## 7. Field observations

### 7.1 Water

The field record identifies Raireshwar Lake, Gomukh kund, a tank, a dead stream and reported seasonal ponds. Local accounts describe seven seasonal ponds on the eastern side and report that the main lake dries towards the end of January. These accounts have not yet been independently measured through repeated water-level or water-extent observations.

### 7.2 Soil and geology

Seven soil colours were noted at one location. The field notes also describe exposed horizontal basalt layers and a relatively flat plateau surface. No laboratory soil analysis or formal geological sampling is claimed.

### 7.3 Settlement and access

The field record documents houses and an active settlement. A south-side route was described as serving a nearby village. The route should be understood as a present-day access feature unless further historical evidence establishes otherwise.

### 7.4 Wildlife

A snake described as black and yellow was observed but not identified to species. At P002, a small brown-golden rodent with a long tail and large eyes was briefly seen leaving a burrow at approximately 08:30. The burrow was located on the stairs at the top of the plateau; its opening was estimated at 1–2 inches, GPS-marked and photographed. The animal itself was not photographed. Its appearance and the burrow context prompted a tentative comparison with the Kondana soft-furred rat (*Millardia kondana*). This is a plausible field identification, but it remains unconfirmed: the burrow is not diagnostic, and no specimen, diagnostic measurements or mammal-specialist identification is available. A 2021 small-mammal study describes *M. kondana* as endemic to the northern Western Ghats, known from four forts—Sinhgad, Torna, Rajgad and Raireshwar—and identifies it as Critically Endangered. Raireshwar is therefore already a published locality; this project does not claim a new locality or confirmed species record. A follow-up should use specialist-led, non-invasive methods and avoid disturbing the burrow. [Bajaru et al. (2021). “Small mammals in northern Western Ghats.” *Journal of Threatened Taxa*, 13(2), 17619–17629. https://doi.org/10.11609/jott.5710.13.2.17619-17629.

### 7.5 Vegetation

The field notes mention two dominant tree types and a possible dominant shrub. The notes also refer to high flower diversity during the monsoon, but no systematic species inventory or count was conducted. These observations should be treated as leads for a future botanical survey.

## 8. Data quality and limitations

- The study is based on one field day and a limited number of observations.
- Fourteen points were recorded during the visit; six additional points were added later and have weaker verification.
- P015 is satellite-located and supported by local accounts; it was not individually field-surveyed.
- P016 and P017 have no recorded observation time or linked field photograph in the current CSV, despite being labelled as field-source points. Their provenance should be clarified.
- P017 has conflicting descriptions across the field notebook and point dataset. Its interpretation remains unresolved.
- P014 shares coordinates with P003 (the lake). Confirm whether this is intentional before treating it as an independent vegetation location.
- Some points were selected after reviewing imagery and then sampled in the same imagery. This introduces selection dependence and is not independent validation.
- Point-level index values may not represent heterogeneous features such as lakes, ponds or settlement edges.
- The working study extent is not an official plateau boundary.
- Local accounts are valuable contextual evidence but have not been independently measured in this study.
- Wildlife and plant identifications are tentative where photographs, diagnostic measurements or expert verification are unavailable. At P002, the rodent was briefly observed but not photographed; the *M. kondana* identification remains unconfirmed.
- The current quantitative analysis compares two seasonal composites, not a complete annual time series.

## 9. Recommended next steps

1. Revisit during the monsoon and GPS-map each reported seasonal pond.
2. Delineate the lake as a polygon and compare its water extent across multiple dates, including January/February.
3. Revisit P017 and resolve whether the geometric patterns are erosion-control structures, agricultural fields or another feature.
4. Confirm the location and description of P014.
5. Clarify the source and observation method for P016 and P017.
6. Visit the satellite-only locations P018–P020 and record field evidence.
7. GPS-mark the river origin if it can be safely and reliably reached.
8. Record plant identifications with photographs and, where appropriate, expert review.
9. Add reproducible code for any elevation statistics retained in the report.
10. Preserve a distinction between observed facts, local accounts, satellite-derived indicators and interpretations.

## 10. Conclusion

The pilot demonstrates the value of combining satellite reconnaissance with field verification. Satellite imagery helped identify locations and formulate questions, while field observations changed or qualified several initial interpretations.

The strongest outcome is not that every hypothesis was confirmed. It is that the study records where the evidence agrees, where it does not, and where additional work is necessary. The next stage should focus on resolving the known data-quality issues and collecting repeat observations rather than expanding the number of claims.

## 11. Repository resources

- [Analysis notebook](Raireshwar_study_notebook.ipynb)
- [Point dataset](Data/Raireshwar_data_csv.csv)
- [Seasonal metrics](Figures/Raireshwar_seasonal_metrics.csv)
- [Spatial point layer](Figures/Raireshwar_points_all.geojson)
- [Working analysis boundary](Figures/Raireshwar_plateau_boundary.geojson)

