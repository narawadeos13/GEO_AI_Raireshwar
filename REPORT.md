# Raireshwar Plateau: Satellite-First Ecosystem Study with Field Verification

**Author:** Om Narawade, BSc Data Science, SPPU Pune
**Status:** Pilot study. First field visit complete (27 June 2026). Monsoon revisit planned.
**Part of:** Sahyadri Ecosystem Research
**Code:** [`Raireshwar_study_notebook.ipynb`](Raireshwar_study_notebook.ipynb) · **Data:** [`data/Raireshwar_data.csv`](data/Raireshwar_data.csv)

---

## 1. Summary

Before visiting Raireshwar Plateau (Bhor taluka, Pune district), I analysed Sentinel-2 imagery and wrote down 11 hypotheses about what was on the plateau: water bodies, land use, soil, vegetation and a possible historic route. I then visited the site, logged 14 GPS-tagged field points, and later added 6 more points (see section 4). Seasonal NDVI and NDWI were measured at the points in a Google Earth Engine notebook.

Outcome of the 11 pre-visit hypotheses (section 5):

- **Confirmed:** 4 (seasonal water, west square features, multi-colour soil, settlement)
- **Revised by field evidence:** 2 (east vegetation strip, south "route")
- **Not supported:** 1 (Machi boundary signature)
- **Unresolved:** 1 (central geometric patterns: my own records disagree, see 6.2)
- **Partly verified or not tested:** 3

The satellite pointed to places worth visiting, but it misread several of them. Not every hypothesis survived the visit, and that is the reason for checking.

---

## 2. Study area

Raireshwar is an elevated basalt plateau in the northern Western Ghats, near Bhor, about 85 km from Pune. It is not a typical trekking fort: there is an active settlement, a temple, and a seasonal lake on the plateau.

| | |
|---|---|
| Analysis-area centroid | 18.04157° N, 73.69602° E |
| Analysis area | 21.14 km² (see 3.3 for how this was defined) |
| Field-checked area | 1.79 km² |
| Elevation range (SRTM) | 754 m to 1425 m, mean 1164.4 m  **[ADD the code that computes this, see note below]** |

> The elevation figures are currently typed into the notebook header and are not computed by any code cell. Either add a short SRTM cell or remove the numbers.

---

## 3. Data and methods

### 3.1 Exploratory satellite analysis (QGIS)

Sentinel-2 L2A, tile T43QCA, 10 m. Three scenes were compared visually as NDVI maps: 30 Oct 2024 (post-monsoon), **[ADD exact date]** Jan 2025 (winter), and 3 May 2025 (pre-monsoon). This is where the pre-visit hypotheses came from.

### 3.2 Quantitative analysis (Google Earth Engine notebook)

| Item | Detail |
|---|---|
| Collection | `COPERNICUS/S2_SR_HARMONIZED` |
| Cloud mask | Scene Classification (SCL) classes 3, 8, 9, 10, 11 removed (cloud shadow, clouds, thin cirrus, snow/ice) |
| Composites | Median. **Post-monsoon:** 1 Oct to 30 Nov 2024. **Dry season:** 1 Apr to 30 May 2025 |
| NDVI | (B8 − B4) / (B8 + B4) |
| NDWI | (B3 − B8) / (B3 + B8) |
| Sampling | Mean value at each point, 10 m scale. Spectral curves use a 20 m buffer. |

The notebook quantifies two seasons. The January scene was used only in the QGIS stage.

### 3.3 Analysis area

The analysis area is the **convex hull of all 20 points plus a 300 m buffer** (21.14 km²). The field-checked area is the hull of the field-source points plus 200 m (1.79 km²). This is a working boundary for analysis, not a mapped plateau boundary, and it includes slopes below the plateau edge.

### 3.4 Field survey

| Item | Detail |
|---|---|
| Date | 27 June 2026 |
| Points logged on site | 14 (P001 to P014), each with time, coordinates, photo and note |
| Tools | Phone GPS and camera, SW Maps, field notebook |
| Local input | Conversations with villagers on the plateau |
| Not reached | Several planned targets (Pandav caves, exact river origin) |

Category codes: STR structure, BIO wildlife, WAT water, TRL trail, GEO geology/soil, SET settlement, VEG vegetation, AGR agriculture.

---

## 4. Point dataset (20 points)

| ID | Cat. | Record | Source | Verified |
|---|---|---|---|---|
| P001 | STR | Old carved stairs, poor condition, metal stairs added alongside | Field | Yes |
| P002 | BIO | Probable Kondana rat habitat (burrow), see 7.4 | Field | Yes |
| P003 | WAT | Raireshwar Lake, largest on the plateau; dries by end of January | Field | Yes |
| P004 | TRL | Camping point run by locals (chargeable) | Field | Yes |
| P005 | WAT | Gomukh kund, main water source, **not seasonal** | Field | Yes |
| P006 | BIO | Snake, black and yellow striped | Field | Yes |
| P007 | STR | Structured stone wall | Field | Yes |
| P008 | STR | Raireshwar temple, well restored | Field | Yes |
| P009 | STR | Shivaji Maharaj statue, built early 2022 | Field | Yes |
| P010 | WAT | Dead stream, probably seasonal | Field | Yes |
| P011 | GEO | Seven soil colours at one point | Field | Yes |
| P012 | GEO | Peak of the plateau | Field | Yes |
| P013 | SET | Houses, Lingayat community | Field | Yes |
| P014 | VEG | Two tree types hold most of the vegetation | Field | Yes |
| P015 | WAT | 7 seasonal ponds (hold water only in monsoon) | Satellite location, villager count | **[FIX, see below]** |
| P016 | TRL | South-side route serving the nearby village, its main transport route | Field | Yes |
| P017 | AGR | Central area, square-shaped fields | Field | **[CONFLICT, see 6.2]** |
| P018 | GEO | End of plateau (Nakhind) | Satellite | No |
| P019 | SET | Houses, farms and a Ganesh temple | Satellite | No |
| P020 | GEO | Steep valley, local name "Ramyacha Dara" | Satellite | No |

**Notes on data quality:**

1. Earlier coordinate outliers (P001, P005, P010, P014) have been corrected. All 20 points now lie within about 5 km of the centroid.
2. Three pairs share identical coordinates: P001/P002 (stairs and burrow), P005/P006 (tank and snake), P003/P014 (lake and trees). The first two make sense on site. **Confirm P014 is really at the lake.**
3. **P015** is recorded as Source = Satellite but Verified = Yes, with no photo. The ponds were located on satellite and counted by villagers, so "Partly verified" describes it better.
4. **P016 and P017** are Source = Field but have no time and no photo. State how they were observed, or change the source.
5. The column header `Confidance` and several descriptions (`Tample`, `Reptille`, `platue`, `Religon`) contain typos. P002's note ("we need the rat image") is a to-do and should be removed before publishing.

---

## 5. Pre-visit hypotheses vs outcome

| ID | Pre-visit reading | Outcome | Status |
|---|---|---|---|
| F001 | Seasonal water body on the NE side | Villagers described 7 seasonal ponds on the east side. P015 shows strong water signal post-monsoon (NDWI +0.568) and none in the dry season (+0.001). The ponds were not individually surveyed. | Confirmed |
| F002 | Unidentified square feature in the west | Square and circular patches are mostly seasonal ponds (field notes) | Confirmed in kind |
| F003 | Central geometric patterns = farmland | **My records conflict** (see 6.2) | Unresolved |
| F004 | Multi-colour soil patches | Seven soil colours at one point (P011) | Confirmed |
| F005 | Long low-vegetation strip on the east | A horizontal plane meeting a direct slope, connected to the base of Kenjalgad. Natural terrain. | Revised |
| F006 | Permanently bare south line read as an old route | A route serving the nearby village (P016), used as its main transport route. Not a heritage route. | Revised |
| F007 | Micro-vegetation on bare basalt | Not surveyed. Notes record two dominant tree types and a probable dominant shrub (Karvel). | Not tested |
| F008 | NDVI transition = historic Machi boundary | No continuous fort wall seen. Plateau edge is a natural basalt escarpment. One stone wall segment (P007). | Not supported |
| F009 | Settlement on the plateau | Lingayat/Jangam houses (P013) | Confirmed |
| F010 | River origin on the west edge | River photographed. Origin not GPS-marked. | Partial |
| F011 | Plateau forms a district boundary | Stated by me, not checked | Not tested |

---

## 6. Satellite measurements at the points

Values from the notebook (post-monsoon composite = Oct to Nov 2024, dry-season composite = Apr to May 2025).

| Point | What it is | NDVI post | NDVI dry | NDWI post | NDWI dry |
|---|---|---|---|---|---|
| P003 | Lake | 0.302 | 0.109 | −0.426 | −0.291 |
| P008 | Temple | 0.286 | 0.183 | n/a | n/a |
| P011 | Seven soils | 0.516 | 0.239 | n/a | n/a |
| P015 | Seven ponds | −0.551 | −0.040 | +0.568 | +0.001 |

*(P015 NDVI values are from the notebook text; confirm against `Raireshwar_seasonal_metrics.csv`.)*

### 6.1 What these numbers show and do not show

- **P015 (ponds):** a strong open-water signal after the monsoon that disappears in the dry season, consistent with monsoon-only ponds. This is a consistency check, not independent proof, because the point was chosen from the satellite imagery in the first place. The count of seven comes from villagers.
- **P003 (lake):** neither composite shows open water at the sampled pixel. NDWI is negative in both seasons and post-monsoon NDVI is 0.302. So these numbers **do not demonstrate that the lake dries**. That claim rests on the field note and villager information (dry by end of January). The pixel may sit on a shallow or vegetated margin. A sediment-and-aquatic-weed explanation is possible but untested. A next step is to sample the whole lake polygon and add a January or February scene.
- **P008 and P011:** NDVI falls between the two seasons, which is consistent with seasonal greenness change. This is a satellite measurement only. In the field I confirmed the temple and the soil colours, not the greenness change.

### 6.2 Central geometric patterns (decision needed)

My records disagree:

- My field notebook says the farm-like structures are **not farms** and are structures to prevent soil erosion.
- The data table (P017) records **"square shaped farms"** and labels them agricultural encroachment, with Source = Field.

**[DECIDE which is correct from what you saw on the ground, then rewrite this paragraph. Describe what you actually observed (stone or earth bunds? height? spacing? any crops?) and whether a villager told you the purpose. Until this is settled, do not publish either version as a finding.]**

---

## 7. Field observations

### 7.1 Water
Villagers reported seven seasonal ponds on the east side. The main lake is seasonal and dries by the end of January. Year-round supply comes from the Gomukh kund (P005, not seasonal), a government pipeline, and one tank that holds water in every season.

### 7.2 Soil and geology
Seven distinct soil colours were found at a single point. The plateau top is flat, with horizontal basalt layers visible at the edge and vegetation above them.

### 7.3 People and land use
An active Lingayat/Jangam community lives on the plateau. The south route (P016) serves the nearby village as its main transport route. The plateau is lived in and used.

### 7.4 Wildlife
- **Snake** (P006): black and yellow striped, not identified to species.
- **Possible Kondana soft-furred rat** (P002): a small brown-golden rodent with a long tail and large eyes, seen briefly leaving a burrow at about 08:30. The burrow (1 to 2 inch opening) was GPS-marked and photographed. The animal was not photographed.

**Caveat:** the Kondana rat resembles the common soft-furred field rat. This is a probable sighting in habitat that fits the species, not a confirmed record. The species is already documented at other Sahyadri forts, so this is not claimed as a new discovery.
### 7.5 Vegetation
Two tree types hold most of the vegetation (P014), which is simpler than the satellite greenness suggested. Karvel is a probable dominant plant (my notes say "should be", so unconfirmed).And in Monsoon the platue has 300+ diffrent flowers.

---

## 8. Limitations

- One field day. 14 points were visited; 6 were added later and are weaker evidence (section 4).
- Several planned targets were not reached.
- The notebook quantifies two seasonal composites, not three.
- Point values are single 10 m pixels. A lake or pond is better measured as a polygon.
- Some points were chosen from the satellite and then measured on the satellite, which makes the check circular.
- The analysis area is a convex hull of the points, not a mapped plateau boundary.
- Late June only. Monsoon and winter ground conditions were not seen.
- Villager information is reported, not independently measured.
- The Kondana rat sighting is unconfirmed.

---

## 9. Next visit

- Pandav caves
- GPS-mark the river origin
- Visit and GPS each of the seven ponds while full
- Settle the central-patterns question on the ground
- Visit the three satellite-only points (P018 to P020)
- Check the Kenjalgad connection from the plateau
- Try to photograph the rodent, not just the burrow

---

## 10. References

- Singh, R.K. & Singh, R.J. (2025). Mapping Hill and Mountain Ecosystems in India: A Review and Framework for Ecological Production Units (EPUs). *Indian Journal of Soil Conservation*, 53(3), 195–203.
