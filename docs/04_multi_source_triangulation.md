# Notebook 04: Multi-Source Triangulation (Tigray)

## Purpose

This notebook produces three independent damage layers for Tigray and systematically compares where they agree and disagree. Each data source captures a different dimension of conflict destruction. SAR detects structural collapse. UCDP records violent events reported through media and organizations. Sentinel-2 optical imagery captures visible surface changes (burned areas, cleared vegetation, rubble). By triangulating across sources, you identify high-confidence damage zones where all three converge and measurement gaps where sources diverge.

## The Three Damage Layers

### Layer 1: SAR Structural Change (from Notebook 03)
Your recalibrated SAR damage map for Mekelle and Axum. This captures changes in radar backscatter consistent with building destruction or structural damage. Strengths: works through clouds, consistent temporal coverage, physically grounded in scattering changes. Weaknesses: 10m resolution limits detection of small structures, terrain effects introduce noise, non-conflict changes (construction, seasonal vegetation) create false positives.

### Layer 2: UCDP Conflict Events
Geolocated conflict events from the UCDP GED v25.1, the same dataset you used in Project 1. Filtered to Mekelle and Axum for the study period (November 2020 to November 2022). Each event has coordinates, date, event type, parties involved, and fatality estimates. Strengths: records who did what to whom, includes events that leave no structural trace (massacres, displacement). Weaknesses: depends on media and organizational reporting, which was severely limited by the Tigray communications blackout. Coordinates have varying precision (some are exact locations, others are coded to town centroids). Undercounts violence in areas with restricted access.

### Layer 3: Sentinel-2 Optical Change
Satellite optical imagery captures visible surface changes between pre-conflict and post-conflict periods. You compute several spectral indices:
- NDVI (Normalized Difference Vegetation Index): detects vegetation loss, which can indicate agricultural disruption, cleared areas, or fire damage.
- NBR (Normalized Burn Ratio): specifically sensitive to burned areas.
- NDBI (Normalized Difference Built-Up Index): sensitive to changes in built-up areas.

Change in these indices between pre-conflict and post-conflict composites creates a map of surface-level transformation. Strengths: captures damage types SAR may miss (fire, vegetation clearance, agricultural disruption). Visually interpretable. Weaknesses: cloud cover creates data gaps (this is why SAR is the primary sensor), seasonal vegetation cycles can mimic conflict-related changes, and the 10m resolution has the same small-structure limitations as SAR.

## The Grid-Cell Agreement Framework

To compare the three layers systematically, you overlay a regular grid (e.g., 500m x 500m cells) on each study area. For each grid cell, you compute:
- SAR damage intensity: proportion of pixels or buildings classified as damaged.
- UCDP event density: number of events (or fatalities) within the cell.
- Optical change intensity: mean change in spectral indices.

Then you classify each cell into agreement categories:

**Triple agreement (high confidence):** All three sources indicate damage. These are the most reliable damage zones.

**SAR + Optical, no UCDP:** Satellite sensors detect change, but no events are recorded. Possible explanations: UCDP missed the event due to the communications blackout, or the change is non-conflict related (construction, seasonal).

**SAR + UCDP, no Optical:** Structural damage detected by radar and events recorded, but optical imagery shows no visible surface change. Possible explanations: cloud cover obscured the optical composite, damage is internal (looted but structurally intact buildings), or the damage affected radar-reflective structures but not surface vegetation.

**UCDP only, no satellite signal:** Violence recorded but neither satellite sensor detects physical change. This is expected for massacres, displacement events, and small-arms violence that does not destroy structures.

**Satellite only, no UCDP:** Physical change detected but no recorded events. In Tigray, this is particularly informative given the well-documented communications blackout and restricted humanitarian access. These locations may represent unreported destruction.

## Temporal Analysis

The conflict had distinct phases that you track across the data sources:

- Phase 1 (November 2020): Ethiopian federal offensive, capture of major cities, Axum massacre. Rapid, intense destruction in a short window.
- Phase 2 (December 2020 to June 2021): Federal/Eritrean occupation. Ongoing but lower-intensity violence, targeted destruction of infrastructure and cultural sites.
- Phase 3 (June to December 2021): TDF counteroffensive, recapture of Mekelle. Fighting shifts, new damage patterns.
- Phase 4 (2022): Renewed federal offensive, airstrikes on Mekelle, eventual ceasefire in November 2022.

For each phase, you produce separate SAR composites and compare the damage accumulation pattern with the UCDP event timeline. This reveals whether satellite-detected damage precedes, coincides with, or lags behind recorded events.

## Key Operations in This Notebook

1. Load SAR damage maps from Notebook 03 (recalibrated version).
2. Load UCDP events for Mekelle and Axum, filtered by conflict phase.
3. Compute Sentinel-2 spectral change indices (NDVI, NBR, NDBI) between pre-conflict and post-conflict composites.
4. Create the analysis grid (500m cells) over each study area.
5. Aggregate all three layers to the grid level.
6. Classify grid cells into agreement categories.
7. Map agreement and disagreement zones.
8. Compute agreement statistics (proportion of cells in each category, correlation between layers).
9. Temporal phase analysis: damage accumulation across the four conflict phases.
10. Case studies: select 3-5 specific locations where sources diverge and investigate why.
11. Produce summary figures.

## Output

- Three-layer overlay maps for Mekelle and Axum
- Grid-cell agreement classification maps
- Agreement statistics table
- Temporal damage accumulation timeline (SAR damage area vs. UCDP event count over time)
- Correlation matrix between the three damage layers at the grid-cell level
- Case study analyses of divergence locations
- Sentinel-2 optical change maps (NDVI change, NBR change)

## Concepts You Will Learn

- Multi-source data triangulation for measurement validation
- Spectral indices for optical change detection (NDVI, NBR, NDBI)
- Spatial aggregation and grid-cell analysis
- Agreement analysis across heterogeneous data sources
- How communications blackouts and access restrictions affect conflict data completeness
- The difference between measurement convergence and measurement independence
