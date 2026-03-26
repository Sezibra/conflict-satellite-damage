# Satellite Imagery for Conflict Damage Assessment

## Research Question

How reliably do satellite-based damage detection methods transfer from well-documented conflict zones to data-scarce environments, and what do multiple independent data sources reveal about the spatial pattern of destruction in the Tigray conflict?

## Navigation

| Section | Description |
|---------|-------------|
| [Motivation](#motivation) | Why satellite-based damage detection matters for conflict research |
| [Key Findings](#key-findings) | Main results across all methods and study areas |
| [Data](#data-sources) | Six data sources covering three cities across two conflicts |
| [Methods](#methods) | Pixel-Wise T-Test, cross-context transfer, multi-source triangulation |
| [Results in Detail](#results-in-detail) | Figures and interpretation for each analytical step |
| [Limitations](#limitations) | Honest assessment of constraints |
| [Notebooks](#notebooks) | Five-notebook analytical progression |
| [How to Reproduce](#how-to-reproduce) | Setup and replication instructions |
| [References](#key-references) | Academic sources |

## Motivation

Most SAR-based damage detection methods are developed and validated on well-documented conflict zones like Ukraine, where UNOSAT provides verified building-level damage labels. Few researchers have tested whether these methods work when transferred to conflict zones without such labels. Yet data-scarce environments are precisely where satellite-based damage detection is most needed: places with communications blackouts, restricted humanitarian access, and incomplete event databases.

This project tests that transfer. It calibrates a Pixel-Wise T-Test (PWTT) damage detection pipeline on Mariupol, Ukraine (where UNOSAT labels exist), then applies the same pipeline to Mekelle and Axum in Tigray, Ethiopia (where no labels exist). It measures the performance gap, analyzes what drives it, and triangulates the SAR results against UCDP conflict events and Sentinel-2 optical change to identify high-confidence damage zones.

## Key Findings

**The Mariupol threshold does not transfer to Tigray.** Direct application of the calibrated threshold (1.10) classifies 65-68% of Tigray buildings as damaged, roughly double Mariupol's verified 31.4%. The threshold needs to increase 2.5-3.5x to produce plausible damage rates. Building size, construction materials, and terrain drive this gap.

**The Pixel-Wise T-Test outperforms simple log-ratio change detection.** On 18,441 labeled Mariupol buildings, the PWTT achieves AUC 0.62 vs 0.50 for the log-ratio of median composites.

**Multi-source triangulation identifies high-confidence damage zones.** SAR and optical sensors agree on change in 11-13% of urban grid cells. These dual-agreement zones are the most reliable damage indicators when ground truth is unavailable.

**UCDP event data is too sparse for spatial damage assessment.** With 36 events across two Tigray cities (during a communications blackout), the event database contributes almost nothing to grid-level spatial analysis. Satellite imagery detects structural change at 2,267 building locations where UCDP records only 36 events.

**Recalibrated damage estimates are plausible.** Mekelle at 8.1% and Axum at 14.5% align with documented conflict intensity: Axum experienced concentrated destruction in November 2020, while Mekelle saw more dispersed shelling over a longer period.

![Transfer Gap](figures/fig1_transfer_gap.png)

## Data Sources

| Dataset | Source | Role |
|---------|--------|------|
| Sentinel-1 SAR | Copernicus / Google Earth Engine | Primary damage detection sensor (C-band, VV/VH, 10m resolution) |
| Sentinel-2 Optical | Copernicus / Google Earth Engine | Optical change layer: NDVI, NBR, NDBI indices |
| Ballinger Benchmark | Ballinger (2024), UNOSAT + Microsoft Footprints | 18,446 labeled Mariupol buildings for calibration |
| Google Open Buildings V3 | Google | Building footprints for Mekelle (172,571) and Axum (34,870) |
| UCDP GED v25.1 | Uppsala University | Conflict events: 23 Mekelle, 13 Axum (Nov 2020 - Nov 2022) |
| UCDP GED v25.1 (Tigray) | Uppsala University | Regional context: 693 events, 19,560 fatalities across Tigray |

**SAR image counts:**

| Study Area | Pre-Conflict | Post-Conflict | Period |
|------------|-------------|---------------|--------|
| Mariupol | 62 images | 17 images | Jan 2021 - Dec 2022 |
| Mekelle | 56 images | 118 images | Nov 2019 - Nov 2022 |
| Axum | 26 images | 60 images | Nov 2019 - Nov 2022 |

## Methods

- **Pixel-Wise T-Test (PWTT)**: For each pixel, computes a t-statistic comparing the distribution of SAR backscatter values before and after the conflict. Large absolute t-values indicate statistically significant change. Calibrated on Mariupol using 18,441 UNOSAT-labeled buildings (Ballinger 2024 benchmark dataset).

- **Cross-Context Transfer**: Applies the Mariupol-calibrated pipeline to Tigray without modification, measures the performance gap, recalibrates thresholds using plausible damage rate assumptions from external reporting.

- **Multi-Source Triangulation**: Overlays three independent damage layers (SAR structural change, UCDP events, Sentinel-2 optical change) on a 500m grid. Classifies cells by which sources agree, identifying high-confidence zones and measurement gaps.

## Results in Detail

### Calibration: Method Comparison on Mariupol

The PWTT significantly outperforms simple log-ratio change detection on 18,441 labeled buildings. Ballinger's optimized PWTT achieves AUC 0.71; my implementation achieves 0.62. The log-ratio of median composites produces near-random classification (AUC 0.50).

![Method Comparison](figures/method_comparison_mariupol.png)

### Calibration: ROC Curves and Confusion Matrix

The PWTT combined metric (average of absolute VV and VH t-statistics) performs best, with a calibrated threshold of 1.10. At this threshold: precision 0.34, recall 0.87, F1 0.49.

![ROC Curves](figures/roc_pwtt_calibration.png)

![Confusion Matrix](figures/confusion_matrix_pwtt.png)

### Transfer: PWTT Distributions Across Contexts

Tigray buildings produce systematically lower PWTT values than Mariupol buildings. The Mekelle mean (1.88) and Axum mean (1.67) sit below even Mariupol's undamaged mean (2.46). The Mariupol threshold at 1.10 falls in the middle of the Tigray distributions, classifying most buildings as "damaged."

![Distribution Comparison](figures/pwtt_distribution_comparison.png)

### Transfer: Threshold Recalibration

To reach plausible damage rates, thresholds need to increase from 1.10 to 3.80 (Mekelle) and 2.70 (Axum). The recalibrated rates are 8.1% and 14.5% respectively.

![Threshold Recalibration](figures/threshold_recalibration.png)

### Transfer: UCDP Proximity Validation

In Axum, buildings near UCDP events show higher PWTT values (p < 0.001), confirming the SAR signal captures conflict-related change. In Mekelle, the relationship reverses, likely because UCDP events are coded to the city center rather than precise damage locations.

![UCDP Proximity](figures/pwtt_by_event_proximity.png)

### Triangulation: Source Agreement Maps

SAR + Optical agreement zones (orange) are the highest-confidence damage areas. SAR-only cells dominate (37-47%), indicating potential structural change without surface-level optical evidence. UCDP contributes to only 1-2 cells total across both cities.

![Agreement Maps](figures/fig2_agreement_maps.png)

### Final Damage Estimates

Mariupol (UNOSAT verified): 31.4%. Mekelle (recalibrated): 8.1%. Axum (recalibrated): 14.5%. Dual-source agreement covers 11-13% of urban grid cells with high confidence.

![Damage Estimates](figures/fig4_damage_estimates.png)

### Pipeline Performance Summary

![Pipeline Summary](figures/fig3_pipeline_summary.png)

### The Transfer Gap

| Metric | Mariupol | Mekelle | Axum |
|--------|----------|---------|------|
| PWTT mean (all buildings) | 2.46 (undamaged) / 3.48 (damaged) | 1.88 | 1.67 |
| Baseline shift from Mariupol | — | -0.58 | -0.79 |
| Direct transfer damage rate (threshold 1.10) | 31.4% (verified) | 68.0% | 64.8% |
| Recalibrated threshold | 1.10 | 3.80 | 2.70 |
| Recalibrated damage rate | 31.4% | 8.1% | 14.5% |
| Threshold multiplier | 1.0x | 3.5x | 2.5x |

### Triangulation Results

| Metric | Mekelle | Axum |
|--------|---------|------|
| Urban grid cells | 414 | 200 |
| Triple agreement (SAR + UCDP + Optical) | 1 (0.2%) | 0 (0.0%) |
| SAR + Optical (high confidence) | 47 (11.4%) | 26 (13.0%) |
| SAR only (moderate confidence) | 196 (47.3%) | 75 (37.5%) |
| Optical only (moderate confidence) | 40 (9.7%) | 19 (9.5%) |
| No signal | 129 (31.2%) | 79 (39.5%) |
| PWTT vs NDVI correlation | -0.026 | -0.047 |

## Limitations

1. **Sentinel-1 resolution (10m) limits detection of small structures.** Median building size in Tigray is 41 m2, smaller than a single SAR pixel (100 m2). Damage to individual small buildings is below the detection threshold.

2. **No ground truth labels exist for Tigray.** Recalibrated thresholds depend on assumptions about plausible damage rates, not verified building-level labels.

3. **UCDP undercounts due to the Tigray communications blackout.** Only 36 events across two cities over two years of conflict. This limits UCDP's value as a validation source.

4. **Sentinel-1B failure (December 2021) reduced temporal resolution** in the second year of the conflict from 6-day to 12-day revisit.

5. **Seasonal vegetation cycles create optical change signals unrelated to conflict.** The NDVI change layer mixes conflict-related and agricultural/seasonal variation.

6. **Multiple factors change simultaneously in the transfer.** Building type, terrain, climate, conflict tactics, and SAR coverage density all differ between Mariupol and Tigray. Isolating individual drivers is not possible.

7. **Building footprints are ML-generated** (Google Open Buildings) and contain detection errors. A random sample of 10,000 per city introduces sampling variability.

## Project Structure

```
conflict-satellite-damage/
├── data/
│   ├── raw/              # Original downloaded files (not tracked)
│   └── processed/        # Cleaned, merged outputs (not tracked)
├── notebooks/
│   ├── 01_imagery_acquisition.ipynb
│   ├── 02_calibrated_change_detection.ipynb
│   ├── 03_cross_context_transfer.ipynb
│   ├── 04_multi_source_triangulation.ipynb
│   └── 05_integration_findings.ipynb
├── docs/                 # Explanatory guides for each notebook
├── figures/              # Saved plots
├── requirements.txt
└── README.md
```

## Notebooks

| Notebook | Description | Key Output |
|----------|-------------|------------|
| 01 Imagery Acquisition | Collect Sentinel-1 SAR, Sentinel-2 optical, building footprints, UCDP events for three study areas | 10 GeoTIFF exports, UCDP GeoJSONs |
| 02 Calibrated Change Detection | Build and calibrate PWTT on Mariupol using 18,441 labeled buildings | AUC 0.62, threshold 1.10 |
| 03 Cross-Context Transfer | Apply Mariupol pipeline to Tigray, measure transfer gap, recalibrate | Thresholds 3.80 / 2.70, damage rates 8.1% / 14.5% |
| 04 Multi-Source Triangulation | Overlay SAR, UCDP, and optical on 500m grid, classify agreement | 11-13% dual-source agreement, UCDP too sparse |
| 05 Integration and Findings | Final figures, Project 1 connection, implications | 4 publication figures, portfolio synthesis |

## How to Reproduce

1. Register a Google Earth Engine account at https://signup.earthengine.google.com (free for research)
2. Download UCDP GED v25.1 from https://ucdp.uu.se/downloads/ and place in `data/raw/`
3. Install dependencies: `pip install -r requirements.txt`
4. Run notebooks in order: 01, 02, 03, 04, 05

Notebook 01 downloads satellite imagery via Google Earth Engine (requires internet and GEE authentication). Notebook 02 downloads the Ballinger benchmark dataset from Google Drive. Building footprints are queried from GEE in Notebooks 01 and 03.

## Key References

- Ballinger, O. (2024). Open Access Battle Damage Detection via Pixel-Wise T-Test on Sentinel-1 Imagery. *Remote Sensing of Environment*.
- Mueller, H. et al. (2025). An Open-Source Tool for Mapping War Destruction at Scale in Ukraine Using Sentinel-1 Time Series. *Nature Communications Earth and Environment*.
- Weldegebriel, L. et al. (2024). Eyes in the Sky on Tigray: Monitoring the Impact of Armed Conflict on Cultivated Highlands Using Satellite Imagery. *Science of Remote Sensing*.
- Warnke, A. and Runfola, D. (2024). Predicting Protests and Riots in Urban Environments With Satellite Imagery and Deep Learning. *Transactions in GIS*.
- Law, T. and Roberto, E. (2025). Generative Multimodal Models for Social Science. *Sociological Methods and Research*.
- Gupta, R. et al. (2019). xBD: A Dataset for Assessing Building Damage from Satellite Imagery. *arXiv:1911.09296*.

## Skills Demonstrated

Satellite radar (SAR) imagery processing, Google Earth Engine for cloud-based geospatial analysis, Pixel-Wise T-Test change detection, cross-context method transfer and validation, multi-source data triangulation, building-level damage classification, integration of remote sensing with conflict event data (UCDP), threshold calibration with ROC analysis, working with labeled benchmark datasets.

## Portfolio Context

| Project | Topic | Status |
|---------|-------|--------|
| 1 | [Conflict Event Data Analysis and Geospatial Visualization](https://github.com/Sezibra/conflict-event-analysis) | Complete |
| 2 | [LLM-Powered Conflict Text Analysis](https://github.com/Sezibra/conflict-text-analysis) | Complete |
| 3 | [Conflict Actor Network Analysis](https://github.com/Sezibra/conflict-network-analysis) | Complete |
| 4 | [Conflict Forecasting with Machine Learning](https://github.com/Sezibra/conflict-forecasting-ml) | Complete |
| 5 | [Causal Inference for Conflict with ML](https://github.com/Sezibra/conflict-causal-inference) | Complete |
| 6 | **Satellite Imagery for Conflict Damage Assessment** (this repo) | **Complete** |
| 7 | [Agent-Based Modeling for Conflict Dynamics](https://github.com/Sezibra/conflict-abm-simulation) | Complete |
| 8 | [Digital Trace Data Collection](https://github.com/Sezibra/conflict-data-collection) | Complete |
