# Notebook 01: Imagery Acquisition

## Purpose

This notebook sets up the data foundation for the entire project. You collect satellite imagery for two study areas (Mariupol, Ukraine and Tigray, Ethiopia), download building footprint data, and retrieve conflict event records. Everything downstream depends on getting this step right.

## Why Two Study Areas?

The project uses Mariupol as a calibration site and Tigray as the primary case study. Mariupol has UNOSAT building-level damage labels, which means you can measure how well your SAR change detection pipeline performs against verified ground truth. Tigray has no such labels. By building and validating the method on Mariupol first, you establish a performance baseline before applying the same pipeline to a data-scarce environment. The comparison between the two contexts is itself a research contribution.

## Study Areas

### Mariupol, Ukraine (Calibration Site)
- Siege period: February 24 to May 20, 2022 (83 days)
- Pre-conflict SAR window: January 2021 to January 2022 (12 months of baseline imagery)
- Post-conflict SAR window: June 2022 to December 2022 (post-siege imagery)
- UNOSAT damage labels available for validation
- Microsoft Building Footprints available

### Tigray, Ethiopia (Primary Case Study)
- Conflict onset: November 4, 2020
- Study period end: November 2, 2022 (Cessation of Hostilities Agreement)
- Pre-conflict SAR window: November 2019 to October 2020 (12 months of baseline)
- Post-conflict SAR windows: multiple snapshots across the two-year conflict
- Focus cities: Mekelle (regional capital) and Axum (site of documented destruction)
- Google Open Buildings for footprints
- UCDP GED events from Project 1 for validation

## Data Sources

### Sentinel-1 SAR (Both Sites)
Synthetic Aperture Radar from the Copernicus program, accessed through Google Earth Engine. SAR works through clouds and at night, making it the primary sensor for conflict zone monitoring. You collect Ground Range Detected (GRD) products in Interferometric Wide Swath (IW) mode, with VV and VH polarizations, at 10-meter resolution.

Key technical detail: SAR measures backscatter, the intensity of radar signal reflected back to the satellite. Intact buildings produce strong, consistent backscatter because their walls and roofs create corner reflectors. Destroyed buildings scatter radar differently (weaker, more diffuse), which is the physical basis for damage detection.

For temporal composites, you take the median of all images within a time window (e.g., 3 months). The median reduces speckle noise (the grainy appearance of individual SAR images) and produces a cleaner baseline for change detection.

### Sentinel-2 Optical (Tigray Only)
Multispectral optical imagery at 10-meter resolution. Used in Notebook 04 for the optical change layer (vegetation and land cover disruption). You collect cloud-free composites for pre-conflict and post-conflict periods using GEE's cloud masking algorithms. Not needed for Mariupol because the optical analysis is specific to the Tigray triangulation exercise.

### Building Footprints
- Mariupol: Microsoft Building Footprints, freely available, high coverage in Ukraine.
- Tigray: Google Open Buildings V3, which covers Africa with ML-detected building polygons. These footprints define the spatial units for building-level damage assessment.

### UNOSAT Damage Labels (Mariupol Only)
Point annotations classifying buildings as destroyed, severely damaged, or moderately damaged. Downloaded from UNOSAT's data portal or the Humanitarian Data Exchange (HDX). These serve as supervised labels for calibrating the change detection threshold in Notebook 02.

### UCDP GED Events (Tigray)
The same dataset from Project 1 (UCDP GED v25.1), filtered to the Tigray study area and period. Provides geolocated conflict events with fatality estimates. Used in Notebooks 04 and 05 for spatial comparison with satellite-detected damage.

## What Google Earth Engine Does

Google Earth Engine (GEE) is a cloud-based platform that stores petabytes of satellite imagery and lets you process it without downloading raw files to your computer. This is essential because the Sentinel-1 archive for two study areas across multiple years would be hundreds of gigabytes. GEE handles the heavy computation on Google's servers. You write Python code using the earthengine-api and geemap libraries, which send processing instructions to GEE and return the results.

You need a GEE account (free for research). Registration at signup.earthengine.google.com may take a few days to approve.

## Key Operations in This Notebook

1. Authenticate and initialize GEE in the notebook.
2. Define study area geometries (bounding boxes for Mariupol, Mekelle, Axum).
3. Filter the Sentinel-1 GRD collection by area, date, and orbit properties.
4. Compute temporal median composites for pre-conflict and post-conflict windows.
5. Export processed composites as GeoTIFF files (or keep in GEE for later analysis).
6. Collect Sentinel-2 optical composites for Tigray (cloud-masked median).
7. Download building footprints for both areas.
8. Download and format UNOSAT labels for Mariupol.
9. Load UCDP GED events for Tigray from Project 1 data.

## Output

- Pre-conflict and post-conflict SAR composites for Mariupol (VV and VH bands)
- Pre-conflict and multiple post-conflict SAR composites for Mekelle and Axum
- Pre-conflict and post-conflict Sentinel-2 optical composites for Tigray
- Building footprint GeoDataFrames for all study areas
- UNOSAT damage labels GeoDataFrame for Mariupol
- UCDP event GeoDataFrame for Tigray
- Summary statistics: number of images per composite, temporal coverage, building counts

## Concepts You Will Learn

- SAR fundamentals: backscatter, polarization (VV vs VH), speckle noise, temporal composites
- Google Earth Engine Python API: image collections, filtering, reducing, exporting
- Sentinel-1 orbit properties: ascending vs descending passes, why this matters for consistency
- Geospatial data management: coordinate reference systems, bounding boxes, GeoTIFF format
