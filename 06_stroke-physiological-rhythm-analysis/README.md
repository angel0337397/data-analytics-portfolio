# Physiological Rhythm Analysis for Stroke Readmission Research

Research prototype using **fully synthetic data**, developed in the context of undergraduate research at Emory's Center for Data Science. These notebooks illustrate a methodological workflow, not a clinically validated stroke prediction system.

## Research objective
Compare complementary representations of physiological rhythms and investigate how extracted features can be used in a downstream classification pipeline.

## Notebooks

| Notebook | Purpose |
|---|---|
| [Time-series feature extraction](timeseries_feature_extraction.ipynb) | Simulate a seven-day signal; estimate circadian parameters, harmonic amplitudes and local wavelet activity; export illustrative feature vectors. |
| [Signal reconstruction comparison](signal_reconstruction_comparison.ipynb) | Compare 24-hour cosinor, truncated Fourier reconstruction and Haar wavelet denoising against a known synthetic signal; visualize Morlet-style time-frequency localization. |
| [Synthetic readmission benchmark](synthetic_readmission_benchmark.ipynb) | Generate 150 simulated patient trajectories and artificial outcome labels; compare cosinor, Fourier, wavelet and combined feature sets using the same logistic regression pipeline and stratified cross-validation. |

## Methods
- Cosinor regression: MESOR, amplitude, acrophase, residual variation.
- Fourier analysis: frequency-domain power and multi-harmonic regression.
- Wavelet analysis: localized time-frequency activity and multiscale detail coefficients.
- Predictive benchmark: logistic regression, stratified cross-validation, ROC AUC, average precision and balanced accuracy.

## Mathematical approach
- Construct a custom sinusoidal design matrix with intercept, sine and cosine columns; estimate coefficients with NumPy least squares and convert them to amplitude and acrophase. Extend the matrix with additional harmonics and a trend.
- Use library FFT routines to identify dominant frequencies; implement normalized complex Morlet-style convolution and Haar decomposition/reconstruction to examine localized and multiscale signal structure.
- Compare reconstructed signals against known synthetic ground truth using RMSE. These experiments evaluate numerical methods rather than clinical outcomes.

## Run locally
Create a Python environment, install dependencies with `pip install -r requirements.txt`, and open the notebooks in Jupyter or VS Code. The benchmark includes a Colab installation cell.

## Limitations
All inputs and outcome labels are simulated; no real patient data are included. Artificial outcomes are intentionally linked to the simulated signal characteristics, so classification metrics cannot be interpreted as clinical performance. Future work requires approved patient data, handling irregular sampling and missingness, pre-outcome feature windows, and patient-disjoint validation. Notebooks are shared as source with outputs cleared for portability.
