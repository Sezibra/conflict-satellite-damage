# Notebook 02: Calibrated Change Detection (Mariupol)

## Purpose

This notebook builds and validates the core SAR change detection pipeline using Mariupol as the calibration site. Because Mariupol has UNOSAT building-level damage labels, you can measure exactly how well your method performs before applying it to Tigray where no such labels exist. By the end of this notebook, you have a tested, calibrated damage detection method with known accuracy statistics.

## Why Mariupol First?

Applying a method to a new context without first testing it on known data is poor scientific practice. Mariupol gives you a controlled environment: you know which buildings were destroyed, so you can compute precision, recall, F1 score, and AUC. If the method performs poorly on Mariupol, you fix it before moving to Tigray. If it performs well on Mariupol but poorly on Tigray (Notebook 03), that performance gap becomes a finding about cross-context transferability rather than an undetected error in your pipeline.

## The Log-Ratio Change Detection Method

This is the standard approach for SAR-based damage detection. The logic is straightforward:

1. Take the pre-conflict SAR composite (median backscatter from the baseline period).
2. Take the post-conflict SAR composite (median backscatter from the damage period).
3. Compute the log ratio: ln(post / pre) for each pixel.
4. A log ratio near zero means no change. A large negative value means backscatter decreased (potential structural collapse). A large positive value means backscatter increased (rubble piles, new scattering surfaces).

The log transform is used because SAR backscatter values are multiplicative (not additive), so the ratio is the appropriate comparison, and the logarithm makes the distribution approximately normal, which enables statistical thresholding.

## The Pixel-Wise T-Test (PWTT) Approach

In addition to the simple log-ratio, you implement a version of Ballinger's Pixel-Wise T-Test. Instead of comparing two single composites, the PWTT compares the distributions of backscatter values before and after the conflict at each pixel using a statistical t-test. This is more robust because it uses all available images rather than collapsing them into a single composite.

For each pixel:
- Collect all pre-conflict backscatter values (one per Sentinel-1 pass).
- Collect all post-conflict backscatter values.
- Run a t-test comparing the two distributions.
- The t-statistic magnitude indicates the strength of change.
- The p-value indicates whether the change is statistically significant.

You implement both methods and compare their performance on Mariupol.

## Speckle Filtering

Individual SAR images have a grainy, salt-and-pepper appearance called speckle noise. This is inherent to coherent imaging systems. You reduce speckle through two mechanisms:
- Temporal compositing (median of multiple images), which you already did in Notebook 01.
- Spatial filtering (applying a smoothing kernel to the change map). A Lee filter or simple median filter over a small window (e.g., 3x3 pixels) reduces noise while preserving edges.

Too much filtering blurs real damage signals. Too little leaves false positives from speckle. You test multiple filter settings and evaluate the effect on accuracy.

## Threshold Calibration

The log-ratio or t-statistic produces a continuous change map. To classify pixels as damaged or undamaged, you need a threshold. This is where UNOSAT labels become essential.

You overlay the UNOSAT damage points on your change map, extract the change values at damaged and undamaged building locations, and find the threshold that maximizes the F1 score (the harmonic mean of precision and recall). You also plot the ROC curve (receiver operating characteristic) to visualize the trade-off between true positive rate and false positive rate across all possible thresholds.

This calibrated threshold is what you carry forward to Tigray in Notebook 03.

## Building-Level Aggregation

SAR analysis produces pixel-level results (each pixel is roughly 10m x 10m). But damage assessment is most useful at the building level. You aggregate pixel-level change values to buildings using the Microsoft Building Footprints:
- For each building polygon, extract all pixels that fall within it.
- Compute summary statistics (mean, median, maximum change value).
- Classify the building as damaged or undamaged based on the calibrated threshold applied to the summary statistic.

This gives you a final count of damaged buildings that you compare directly to the UNOSAT building count.

## Key Operations in This Notebook

1. Load pre-conflict and post-conflict SAR composites for Mariupol.
2. Compute the log-ratio change map (VV and VH bands separately).
3. Implement the Pixel-Wise T-Test change detection.
4. Apply speckle filtering (test multiple kernel sizes).
5. Load UNOSAT damage labels and building footprints.
6. Extract change values at labeled building locations.
7. Plot distributions of change values for damaged vs undamaged buildings.
8. Calibrate the classification threshold using ROC analysis.
9. Produce the binary damage map at pixel and building levels.
10. Compute accuracy metrics: precision, recall, F1, AUC, confusion matrix.
11. Visualize the damage map alongside UNOSAT labels for qualitative comparison.

## Output

- Log-ratio change maps for Mariupol (VV, VH, and combined)
- PWTT change maps for Mariupol
- Calibrated threshold values for each method and polarization
- ROC curves and accuracy statistics table
- Confusion matrix
- Building-level damage classification for Mariupol
- Comparison figure: detected damage vs UNOSAT labels
- Summary: total buildings analyzed, total classified as damaged, accuracy metrics

## Concepts You Will Learn

- SAR change detection: log-ratio, statistical testing, threshold selection
- Speckle noise and filtering strategies
- ROC analysis and threshold calibration
- Building-level aggregation from raster to vector data
- Classification metrics: precision, recall, F1, AUC, confusion matrix
- The difference between pixel-level and object-level accuracy assessment
