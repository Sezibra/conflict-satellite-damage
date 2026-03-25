# Notebook 03: Cross-Context Transfer (Mariupol to Tigray)

## Purpose

This notebook applies the Mariupol-calibrated SAR damage detection pipeline to Tigray and systematically measures where and why performance changes. The performance gap between contexts is the finding, not a limitation to apologize for. You are documenting the transferability boundary of SAR damage detection methods across conflict environments with different building types, terrain, and military tactics.

## Why This Matters

Most SAR damage detection papers validate their methods on the same geographic context they develop them in. The few that test generalization report significant accuracy drops. Ballinger's PWTT paper noted that a model trained on Aleppo lost up to 29% accuracy when applied to other Syrian cities, and those cities shared similar building types and climate. Transferring from Mariupol (European urban, concrete/steel construction, flat terrain) to Tigray (East African urban, mixed stone/corrugated metal construction, highland terrain above 2,000m) is a much larger domain shift. Documenting how and why methods degrade across these contexts is a question the conflict monitoring community needs answered.

## The Transfer Experiment

The experiment has three stages:

### Stage 1: Direct Transfer
Apply the Mariupol-calibrated threshold and pipeline to Tigray without any modification. Compute the damage map for Mekelle and Axum. Compare against available validation sources (see below). This gives you the raw transfer performance.

### Stage 2: Error Analysis
Where does the pipeline produce results that contradict known information? You examine:
- False positives: locations flagged as damaged where no conflict events or damage reports exist. What land cover or terrain features cause these? Agricultural fields, seasonal vegetation changes, and construction sites can all produce SAR backscatter changes unrelated to conflict.
- False negatives: locations where UCDP events or HRW documentation record destruction but SAR detects no change. What types of damage does SAR miss? Looting (internal damage without structural collapse), burning (which may not change the radar signature of a building shell), and damage to small structures below the 10m pixel resolution.

### Stage 3: Recalibration
Using the sparse validation data available for Tigray, adjust the classification threshold. Test whether recalibrating on local data improves agreement with known damage locations. Report the improvement (or lack thereof). This tells you whether the problem is threshold miscalibration (fixable) or fundamental signal differences (a deeper methodological challenge).

## Validation Sources for Tigray

Since Tigray has no UNOSAT labels, you assemble validation from multiple imperfect sources:

### UCDP GED Events
Your Project 1 dataset provides geolocated conflict events with coordinates. You filter to events coded as "one-sided violence" and "state-based conflict" within the urban boundaries of Mekelle and Axum. The assumption: locations with recorded violent events are more likely to have structural damage. This is a noisy proxy (not all violence destroys buildings, and UCDP coordinates have precision codes indicating location accuracy), but it provides spatial coverage.

### Human Rights Watch Documentation
HRW published a February 2021 report documenting specific shelling sites in Mekelle, Shire, and Humera with satellite imagery evidence. These are high-confidence damage locations. The number of sites is small (a handful of documented impacts), but each one is individually verified.

### Tghat Database
The Tghat project documented 444 geolocated sites of violence across Tigray. Coverage is incomplete but provides additional validation points beyond UCDP.

### Mekelle University Cultural Heritage Institute
Documented at least 200 damaged religious and cultural sites. Many of these are large structures (churches, mosques, university buildings) that would be detectable at 10m SAR resolution.

### Qualitative Visual Inspection
For locations where multiple sources agree, you compare the SAR change signal with Sentinel-2 optical imagery (before and after) to visually confirm whether structural change is visible. This is not automated validation but provides case-by-case verification for your most important findings.

## What Drives the Performance Gap?

You analyze the transfer gap along several dimensions:

### Building Characteristics
- Mariupol: predominantly multi-story reinforced concrete and brick apartment blocks. Strong radar corner reflectors. Large footprints (easy to detect at 10m resolution).
- Tigray: mixed construction. Mekelle has some multi-story concrete buildings, but much of the urban fabric is single-story stone or corrugated metal structures. Smaller footprints, weaker radar signatures, and more diverse scattering behavior.

### Terrain
- Mariupol: flat coastal terrain. Minimal SAR geometric distortion.
- Tigray: highland plateau above 2,000m with significant topographic relief around Axum and parts of Mekelle. SAR signals are affected by terrain (foreshortening, layover, shadow), which can mimic or mask damage signatures.

### Conflict Type
- Mariupol: sustained urban siege with heavy artillery and aerial bombardment concentrated in a bounded area over 83 days. Damage pattern: dense, contiguous destruction.
- Tigray: more dispersed violence including shelling, ground combat, and targeted destruction of specific sites (cultural, infrastructure), spread across a wider area over two years. Damage pattern: scattered, episodic.

### Temporal Dynamics
- Mariupol: clear before/after boundary (pre-invasion vs. post-siege).
- Tigray: conflict ebbed and flowed with the TDF counteroffensive (June 2021), government recapture, and eventual ceasefire. No single clean before/after cut. You test multiple temporal windows.

## Key Operations in This Notebook

1. Load pre-conflict and post-conflict SAR composites for Mekelle and Axum.
2. Apply the Mariupol-calibrated pipeline (log-ratio, PWTT, same threshold).
3. Produce initial damage maps for both Tigray cities.
4. Load all validation sources (UCDP, HRW, Tghat, cultural heritage sites).
5. Overlay validation points on damage maps.
6. Compute agreement rates between SAR-detected damage and each validation source.
7. Classify and map false positive and false negative locations.
8. Analyze error patterns by land cover, terrain, building type.
9. Recalibrate thresholds using sparse Tigray validation data.
10. Compare accuracy before and after recalibration.
11. Produce summary figures showing transfer performance.

## Output

- SAR damage maps for Mekelle and Axum (direct transfer and recalibrated)
- Overlay maps: SAR damage vs. validation source locations
- Agreement statistics table (by validation source)
- Error analysis: classified false positives and false negatives
- Performance comparison table: Mariupol accuracy vs. Tigray accuracy
- Analysis of factors driving the performance gap
- Recalibration improvement assessment

## Concepts You Will Learn

- Domain shift / transfer learning in geospatial analysis
- Working with imperfect and multi-source validation data
- Error analysis beyond aggregate accuracy statistics
- How building materials, terrain, and conflict type affect SAR damage detection
- The practical limits of transferring methods across geographic contexts
