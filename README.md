# Sentinel-2 Forest Phenology & Drought Stress Monitoring (2018–2023)
Cloud-native multi-temporal remote sensing analysis of the 2022 summer drought impact and 2023 recovery on European beech forests (*Fagus sylvatica*) in the Cansiglio Plateau (Italian Prealps).

## 1. Context & Objective
During Summer 2022, Europe experienced record-breaking heatwaves and severe soil and atmospheric dryness—the second-lowest surface soil moisture anomaly in 50 years, following a persistent winter snowfall deficit across the Italian Alps (Copernicus Climate Change Service, 2023). Recent continental-scale remote sensing studies show that deciduous broadleaf forests suffered the strongest photosynthetic and canopy browning anomalies among European forest types during the 2022 drought, with declines 30% more widespread than in 2018 and 60% more widespread than in 2003 (Gharun et al., 2024).

Because European beech (*Fagus sylvatica* L.) is particularly sensitive to high vapor pressure deficit (VPD) and soil water depletion (Leuschner, 2020), tracking its multi-temporal response is critical for assessing forest resilience under climate change (Dalponte et al., 2023). 

This project implements an end-to-end, reproducible cloud-native Python workflow built on open standards (STAC and Cloud-Optimized GeoTIFFs). The scientific goal is to **quantify canopy water stress and phenological anomalies** in a European beech-dominated ecosystem (Cansiglio Forest, Venetian/Friulian Prealps) by:
1. Establishing a multi-year climatic baseline (2018–2021).
2. Mapping and quantifying the severity of the Summer 2022 drought anomaly via pixel-wise Z-Scores.
3. Assessing post-drought canopy recovery during the 2023 growing season.

## 2. Study Area
The analysis focuses on the Cansiglio Forest (approx. 46.07° N, 12.42° E), a ~7,000 ha karst plateau located in the South-Eastern Prealps straddling the Veneto and Friuli-Venezia Giulia regions (NE Italy), at an elevation between 900 and 1,300 m a.s.l.

![Study Area Locator](figures/00_study_area_locator.png)

## 3. Data & Cloud-Native Methodology
* **Satellite Imagery & Radiometric Harmonization:** Sentinel-2 Level-2A (Bottom-of-Atmosphere reflectance, 20 m resolution) accessed via the Microsoft Planetary Computer STAC API (`pystac-client`, `planetary-computer`). All growing-season acquisitions (April–October, 2018–2023) with scene cloud cover `< 40%` (482 scenes) were lazy-stacked into a 4D Dask data cube (`stackstac`, `xarray`). To maintain radiometric consistency across ESA's **Processing Baseline 04.00** transition (25 January 2022), the fixed `+1000` DN offset was subtracted from all post-transition spectral bands prior to index calculation.
* **Cloud & Forest Masking:** Native Sentinel-2 Scene Classification Layer (`SCL`) was used to mask clouds, cloud shadows, and snow. ESA WorldCover 10m (2021) (Class `10` – *Tree cover*) was aligned to the Sentinel-2 grid to isolate forest canopy pixels and exclude surrounding alpine pastures.
* **Spectral Indices & Monthly Composites:**
  * **NDVI** `= (B08 - B04) / (B08 + B04)` — tracks canopy greenness and structural phenology.
  * **NDMI** `= (B08 - B11) / (B08 + B11)` — leverages the Short-Wave Infrared (`SWIR-1`, `B11`) band, which is highly sensitive to leaf water content and detects early drought stress before visible leaf yellowing occurs.
  * Irregular observations were aggregated into regular monthly median composites.
* **Standardized Anomaly (Z-Score):** For each month of the 2022 growing season, standardized anomalies were computed pixel-wise against the 2018–2021 climatology: $Z = (X_{2022} - \mu_{baseline}) / \sigma_{baseline}$.

## 4. Key Findings

### Spatial Distribution of Summer 2022 Drought Stress
Harmonized July–August 2022 NDMI anomalies reveal marked spatial heterogeneity in drought vulnerability across the study area:
* **Central Plateau Core:** The inner beech stands surrounding the central basin largely remained within normal moisture variability (`-1.0 < Z < +1.0`, white to light blue).
* **South-Eastern Sector:** Severe negative NDMI anomalies (`Z ≤ -1.5`, dark red) are heavily concentrated across the south-eastern portion of the study area, indicating acute localized foliar water deficit.

![Summer 2022 NDMI Z-Score](figures/01_cansiglio_ndmi_zscore_summer2022.png)

### Multi-Annual Phenological & Moisture Trajectory (2018–2023)
Comparing the harmonized seasonal trajectories highlights the complementary sensitivity of structural (NDVI) and moisture-based (NDMI) spectral indices in *Fagus sylvatica* forests:

* **Greenness vs. Moisture Decoupling (Summer 2022):** While NDVI (top panel) remained within or slightly above the 2018–2021 baseline envelope (`0.80–0.85`) throughout June–August 2022, NDMI (bottom panel) dropped below the `-1 SD` baseline threshold during **June (`0.33`) and July (`0.32`) 2022**. Although spatial averaging across the entire study area attenuates the localized extremes visible in the Z-Score map, this divergence confirms that SWIR-sensitive indices detect early foliar dehydration weeks before visible canopy browning occurs.
* **Post-Drought Trajectory (2023):** During the 2023 growing season (blue curve), early-summer NDMI rebounded strongly in June (`0.38`) and remained within the 2018–2021 climatological variability range (`±1 SD`) across July–September, while NDVI maintained normal canopy greenness (`~0.79–0.86`).
* **Autumn Senescence:** Both indices declined sharply in October 2022 as leaf senescence progressed (whereas April and October 2023 lacked cloud-free scenes meeting the `< 40%` scene cloud filter).

![Multi-Annual Phenology](figures/02_cansiglio_phenology_2018_2023.png)

### Summary Statistics (Summer 2022 Forest Area Affected)

| Month | Moderate Stress (`-1.5 < Z ≤ -1.0`) [%] | Severe Stress (`Z ≤ -1.5`) [%] | Total Stressed Forest [%] | Severe Stress Area [ha] |
| :--- | :---: | :---: | :---: | :---: |
| **June 2022** | 13.0% | 32.5% | **45.6%** | 3,166.7 ha |
| **July 2022** | 10.7% | 28.7% | **39.4%** | 2,723.4 ha |
| **August 2022** | 8.5% | 19.2% | **27.7%** | 1,909.8 ha |

* **Early-Summer Peak (June 2022):** Canopy water stress peaked in June, affecting **45.6%** of the forested area, with **32.5%** (~3,167 ha) experiencing severe foliar moisture deficit (`Z ≤ -1.5`) driven by spring precipitation deficits combined with early-summer heatwaves.
* **Mid-to-Late Summer Attenuation (July–August 2022):** The total stressed area progressively declined to **39.4%** in July and **27.7%** in August, reflecting partial mid-to-late summer relief while ~1,910 ha remained under severe water stress through August.

## 5. Takeaways & Conclusions
* **Early Drought Detection:** Moisture-sensitive indices (**NDMI**) proved far more effective than **NDVI** at capturing acute Summer 2022 water stress in *Fagus sylvatica*, detecting severe moisture deficits across up to **32.5%** of the forest before visible canopy browning occurred.
* **Spatial Heterogeneity & Resilience:** Stress intensity varied substantially across the massif—with stronger negative anomalies concentrated along the south-eastern sector of the study area—while the forest showed substantial canopy moisture recovery during the **2023** growing season.
* **Future Work:** Integrating a Digital Elevation Model (DEM) to analyze elevation, slope, and aspect controls—alongside gridded meteorological drought indices (e.g., SPEI)—would further clarify the topographic drivers of this spatial variability.

## 6. Tech Stack & Reproducibility
* **Core Libraries:** `Python 3.11`, `pystac-client`, `planetary-computer`, `stackstac`, `xarray`, `dask`, `rioxarray`, `geopandas`, `matplotlib`, `pandas`

## 7. References
* **Copernicus Climate Change Service (C3S) (2023).** *European State of the Climate 2022: Extreme heat and widespread drought*. ECMWF.
* **Dalponte, M., Andreatta, D., Belelli Marchesini, L., Marinelli, D., Vescovo, L., & Gianelle, D. (2023).** Assessing the impact of the 2022 summer drought on forests of the Italian Alps through remote sensing vegetation indices. *Remote Sensing*, 15(21), 5152.
* **Gharun, M., Shekhar, A., Xiao, J., Li, X., & Buchmann, N. (2024).** Effect of the 2022 summer drought across forest types in Europe. *Biogeosciences*, 21, 5481–5496.
* **Leuschner, C. (2020).** Drought response of European beech (*Fagus sylvatica* L.)—A review. *Perspectives in Plant Ecology, Evolution and Systematics*, 47, 125576.
