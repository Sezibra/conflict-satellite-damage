# Notebook 05: Integration and Findings

## Purpose

This notebook synthesizes all results into final figures, maps, and tables suitable for the README and portfolio presentation. It also places the findings in the context of conflict research and remote sensing methodology, connecting back to Project 1 and drawing out implications for conflict monitoring in data-scarce environments.

## What This Notebook Does

Unlike the previous four notebooks, which each perform a distinct analytical step, this notebook is primarily about synthesis, visualization, and interpretation. You bring together:
- The Mariupol calibration results (Notebook 02)
- The cross-context transfer analysis (Notebook 03)
- The multi-source triangulation findings (Notebook 04)

And you produce the final set of publication-quality figures, summary tables, and analytical conclusions.

## Final Figures

### Figure Set 1: Method Calibration (Mariupol)
- ROC curve showing threshold calibration performance
- Side-by-side map: SAR-detected damage vs. UNOSAT labels
- Accuracy statistics summary

### Figure Set 2: Transfer Performance
- Comparison bar chart: accuracy metrics on Mariupol vs. Tigray
- Map showing spatial distribution of errors (false positives, false negatives) in Tigray
- Analysis of factors driving accuracy differences (building type, terrain, conflict pattern)

### Figure Set 3: Tigray Damage Maps
- SAR damage maps for Mekelle and Axum (the primary output of the project)
- Temporal progression: damage accumulation across conflict phases
- High-confidence damage zones (triple agreement from triangulation)

### Figure Set 4: Triangulation Results
- Three-panel map showing SAR layer, UCDP layer, and optical layer side by side
- Agreement classification map (color-coded by agreement category)
- Temporal comparison: SAR damage timeline vs. UCDP event timeline

### Figure Set 5: Key Findings Summary
- Method comparison figure (analogous to your Project 5 method comparison chart)
- Summary statistics table for all study areas
- Damage estimates with confidence intervals based on triangulation

## Connecting to Project 1

In Project 1, you analyzed the same Tigray conflict using UCDP tabular event data. You produced spatial clustering (DBSCAN), monthly time series, and maps of violence by type. This notebook explicitly connects those earlier findings to the satellite imagery analysis:

- Do the DBSCAN spatial clusters from Project 1 correspond to the SAR-detected damage hotspots?
- Do the months with the highest event counts show the largest jumps in satellite-detected damage?
- Does one-sided violence (which you analyzed in detail in Project 1) leave a different satellite signature than state-based conflict?

These questions close the analytical loop across your portfolio. A reader who looks at Project 1 and Project 6 together sees the same conflict examined from two perspectives: ground-reported event data and space-based observation.

## Implications for Conflict Monitoring

The findings speak to a practical question in the field: how should conflict monitoring organizations combine different data sources to produce damage assessments in environments with limited ground access?

Your results provide evidence on:
- Which types of conflict damage are detectable from SAR and which are not
- How large the accuracy gap is when transferring methods from data-rich to data-poor contexts
- Where satellite-detected damage diverges from event databases, and what that tells us about the blind spots of each source
- Whether multi-source triangulation produces more reliable estimates than any single source

These are not abstract methodological points. UNOSAT, the World Bank, and humanitarian organizations face these questions every time they assess damage in a new conflict zone.

## Limitations Section

Every project has limitations. Documenting them clearly is a sign of methodological maturity. Key limitations for this project:

- Sentinel-1 resolution (10m) means small structures and internal damage are below detection threshold.
- Sentinel-1B failure in December 2021 reduced temporal resolution in the second year of the Tigray conflict.
- UCDP event data for Tigray is known to undercount due to the communications blackout.
- Building footprints from Google Open Buildings are ML-generated and contain errors (missing buildings, false detections).
- The Mariupol-to-Tigray transfer involves many simultaneous differences (building type, terrain, climate, conflict type), making it difficult to isolate which factor drives the accuracy change.
- Seasonal vegetation cycles in Tigray's highlands can create optical change signals unrelated to conflict.

## Key Operations in This Notebook

1. Load all results from Notebooks 02, 03, and 04.
2. Produce final publication-quality figures (consistent styling, clear labels).
3. Compute summary statistics across all study areas.
4. Load Project 1 DBSCAN clusters and overlay on Notebook 03 damage maps.
5. Write analytical summaries for each figure set.
6. Compile the limitations section.
7. Save all figures to the figures/ directory.
8. Prepare data for the README summary tables.

## Output

- All final figures saved as PNG files in figures/
- Summary statistics tables
- Cross-project comparison (Project 1 clusters vs. Project 6 damage maps)
- Complete findings narrative for the README

## Concepts You Will Learn

- Research synthesis and figure design for portfolio presentation
- Connecting findings across multiple analyses
- Writing a limitations section that adds credibility rather than undermining results
- Framing computational results in terms of their implications for the field
- Preparing a project for public presentation on GitHub
