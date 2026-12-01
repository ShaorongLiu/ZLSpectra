# ZLSpectra user guide

This guide covers the full application: preparation of laboratory spectra, published mineral proxies, interactive review, adjustable smoothing, derived indices and configurable spectral processing. The two supplied validation datasets are worked examples, not the only supported use cases.

## Contents

- [Overview and module choice](#overview-and-module-choice)
- [Start the application](#1-start-the-application)
- [Prepare and import a batch](#2-prepare-and-import-a-batch)
- [Select mineral features](#3-review-the-spectrum-and-select-the-feature-pair)
- [Main SG settings and guide curves](#4-change-the-sg-window-or-add-guide-curves)
- [Review and save](#5-review-revise-and-stop)
- [Mineral outputs](#6-understand-mineral-outputs)
- [Derived calculations](#7-derived-proxy-calculation)
- [Configurable processing](#8-configurable-processing)
- [Troubleshooting](#9-common-problems)
- [File layouts](#10-input-file-layouts)
- [Mineral reference table](#11-mineral-reference-table)
- [Processing settings](#12-processing-settings-and-their-meaning)
- [Configurable operation reference](#13-configurable-operation-reference)
- [Derived-proxy input example](#14-derived-proxy-input-example)
- [Output interpretation and reporting](#15-output-interpretation-and-reporting)

## Overview and module choice

![ZLSpectra module and function overview](images/function-overview.png)

*Figure 1. Function overview reproduced from the ZLSpectra manuscript. Consult the reference table below for the current mineral coverage and settings; the overview image shows an earlier interface snapshot.*

| Your task | Select | What you obtain |
|---|---|---|
| Measure an implemented mineral band | Established Mineral Spectral Proxies → Mineral proxies | Selected extrema and a mineral-index series |
| Combine existing hematite and goethite intensities | Derived proxy calculation | RelHm+Gt and calculation records |
| Explore other features or compare preprocessing choices | Configurable Spectral Processing and Feature Extraction | Processed spectra, selected two-point features and workflow settings |

The following interface figures also come from the manuscript and illustrate the operation sequence. They are explanatory screenshots, not additional experimental validation data.


## 1. Start the application

Set the repository root as the MATLAB Current Folder and run `ZLSpectra`. Use the Established Mineral Spectral Proxies module for published mineral indices and derived calculations. Use Configurable Spectral Processing and Feature Extraction for parameter testing and feature exploration.

![Module selection](images/module-selection.png)

Screenshots illustrate the workflow; some show interface labels from an earlier program snapshot. Refer to the current source and the parameter descriptions below for the current settings.

## 2. Prepare and import a batch

Each spectrum uses a wavelength/reflectance column pair. Wavelengths are in nm. The included `data/*/spectra` files contain reflectance percentages and two header rows, followed by numeric observations. Select only the `spectra` subfolder of the required dataset. Original files, reference outputs and partial outputs are stored separately and must not be imported as raw spectra.

Select the target mineral, input folder and output workbook. Save the workbook outside the input folder. For the application examples, select Hematite or Calcium carbonate. All available samples in that folder are processed as a batch.

![Target and folder selection](images/input-selection.png)

## 3. Review the spectrum and select the feature pair

The sample plot displays the processed spectrum. Blue downward triangles mark candidate minima; red upward triangles mark candidate maxima. Reference markers guide interpretation; they are not automatic assignments of mineral identity. Select the feature pair according to the target band and actual spectral structure. The application prompts for the required selection order; chlorite and the 2:1 group support a maximum before a minimum in wavelength order.

Current nominal goethite references are 425 nm (minimum) and 455 nm (maximum). The displayed range and any candidate-search intervals serve different purposes from these nominal reference lines. The hematite display covers 500–625 nm. See METHODS.md for the reference provenance and processing choices.

![Feature-selection interface](images/feature-selection.png)

The confirmation dialog displays the selected wavelengths and amplitude. Save and continue, reselect, or skip the sample. A skipped sample has no confirmed feature pair; absence of a reliable feature should not be interpreted as a zero concentration.

![Selection confirmation](images/confirmation.png)

## 4. Change the SG window or add guide curves

- **SG window:** change the second-stage window of the main curve. Enter an odd integer greater than the polynomial order and within the available spectrum length. Changing this window changes the measurement curve and may require reselection. Follow the confirmation dialog for the affected samples; previously saved results must be reviewed if mixing settings is not intended.
- **SG guide curves:** enter odd windows separated by spaces, for example `39 59 99`. These curves support comparison of broader spectral structure. Select measurement points on the main curve, not on a guide curve.

The calculation grid is 1 nm. A window of 29 points spans 28 nm between its first and last point; changing the window does not change the grid spacing. Larger windows can alter amplitude and local shape. Record the settings used for comparisons.

## 5. Review, revise and stop

The batch plot displays accepted mineral intensities. Click a sample point to reopen its spectrum and revise the selection. The hematite interface also displays characteristic absorption-band positions. Its 550 nm dashed line is a contextual comparison reference, not a universal climate threshold.

Use **Stop and save** to end the session. Confirmed records are saved to the selected workbook. When returning to a saved workbook, follow the application prompts to resume or review saved samples. Retain a copy of the original workbook before extensive revision.

![Batch review](images/batch-review.png)

## 6. Understand mineral outputs

The mineral worksheet includes Sample ID, Minimum (nm), Maximum (nm), and the index amplitude. The amplitude is D2(maximum) minus D2(minimum), not a mineral weight percentage. The selected wavelengths are in nm; with fractional reflectance and derivatives with respect to nm, second-derivative amplitude has units of nm^-2. Current workflows also record SG parameters where supported. The older reference workbooks supplied with the validation case do not have a full per-sample parameter sheet.

Do not equate the 2:1 clay-group index with separate concentrations of its member minerals or add it to individual illite/chlorite indices. Mineral concentration estimation requires an applicable calibration.

## 7. Derived proxy calculation

Choose Derived proxy calculation and import hematite and goethite band intensities. Select the matching identifier and intensity columns. The software matches sample identifiers, retains finite nonnegative pairs and calculates RelHm+Gt relative to the shared valid sample population. The sum of each mineral's intensities must be positive. Changing the included population can change the normalized values. RelHm+Gt is dimensionless and is not an absolute dust concentration or flux.

![Derived proxy selection](images/derived-proxy.png)

## 8. Configurable processing

Import a batch, choose a wavelength interval and sampling grid, and select operations and parameters. The program applies enabled operations in its defined order; it does not support arbitrary rearrangement. Inspect the first-sample preview before applying the settings to the batch. Compare original and processed spectra, select two-point features and export results.

The workbook contains `Processed_long`, `Selected_points`, and `Workflow`. These store processed spectra, feature coordinates/differences, and the processing sequence and settings, respectively. A new spectral feature requires validation before interpreting it as a mineral-content proxy.

![Configurable module](images/configurable-processing.png)

## 9. Common problems

| Symptom | Check |
|---|---|
| MATLAB cannot find ZLSpectra | Set the Current Folder to the repository root or add it to the MATLAB path. |
| No valid spectra | Select the spectra subfolder, check numeric wavelength/reflectance columns and coverage. |
| No usable extrema | Check coverage, main SG window and feature visibility; inspect the raw spectrum. |
| SG window rejected | Use an odd integer greater than the polynomial order; reduce it if the spectrum is too short. |
| Legacy CSV header encoding problems | Use the supplied UTF-8 spectra CSV files rather than re-encoding originals in place. |
| Output cannot be written | Close the workbook in Excel and select a writable output location. |

See VALIDATION.md for the two complete application cases and the reference plotting script.

## 10. Input file layouts

### Single spectrum

A CSV example is:

```csv
Sample ID,Sample_01
Wavelength_nm,Reflectance_percent
400,52.4
400.5,52.6
401,52.5
```

The text-file importer skips the first two rows. Keep two header rows when preparing CSV/TXT-like inputs for the current release. The finite numeric rows below the headers represent one spectrum. For XLSX/XLS input, use numeric wavelength and reflectance column pairs with clear column labels; avoid placing unrelated numeric tables in the same sheet.

### Multiple spectra in one file

```csv
Sample IDs,Sample_01,,Sample_02
Wavelength_nm,Reflectance_percent,Wavelength_nm,Reflectance_percent
400,52.4,400,61.2
400.5,52.6,400.5,61.0
401,52.5,401,60.8
```

Columns 1–2 contain the first spectrum, columns 3–4 the second, and so on. Use paired columns rather than a single shared wavelength column followed by many reflectance columns. Use unique sample identifiers. A folder may contain single- and multiple-spectrum files. Verify imported sample labels in the interface, particularly when headers differ from the supplied examples.

The established module prepares a 1 nm grid. Original measurements at 0.5 nm are accepted but are not retained at 0.5 nm for that calculation. Do not confuse wavelength sampling with the instrument's optical resolution. Keep original measurement files unchanged outside the working output directory.

## 11. Mineral reference table

The positions below are nominal guides on the K–M second-derivative curves, not fixed-wavelength concentration measurements. Display intervals show the local selection view; the calculation uses a broader available interval.

| Mineral / index | Nominal minimum (nm) | Nominal maximum (nm) | Display interval (nm) | Default SG D2 window / polynomial order |
|---|---:|---:|---|---|
| Hematite, I_Hm | 535 | 580 | 500–625 | 29 / 2 |
| Goethite, I_Gt | 425 | 455 | 400–500 | 29 / 2 |
| Gypsum, I_Gy1540 | 1540 | 1566 | 1500–1600 | 39 / 2 |
| Gypsum, I_Gy1942 | 1942 | 1965 | 1900–2000 | 39 / 2 |
| Calcium carbonate, I_Cc | 2340 | 2370 | 2300–2400 | 39 / 2 |
| Kaolinite, I_Kt | 2205 | 2225 | 2160–2260 | 41 / 2; alternative Rosin preset 25 / 3 |
| Illite, I_Il | 2344 | 2372 | 2300–2400 | 41 / 2 |
| Chlorite, I_Ch | 2395 | 2372 | 2320–2420 | 41 / 2 |
| 2:1 clay group, I_2:1 | 1900–1925 | 1870–1895 | 1840–1960 | 41 / 2 |
| Gibbsite, I_Gb | 2265 | 2295 | 2250–2305 | 25 / 3 |

For chlorite and the 2:1 group, the nominal maximum lies at a shorter wavelength than the minimum. Follow the screen prompts and candidate colors rather than assuming that every mineral has a minimum first along the wavelength axis. The 2:1 intervals are displayed as shaded bands.

The hematite/goethite calculation interval is 380 < wavelength ≤ 900 nm; remaining minerals use 350 < wavelength ≤ 2600 nm within actual data coverage. A file does not need to extend to every theoretical endpoint, but must contain the target band and enough neighboring points for the full smoothing windows. The literature and local implementation choices are explained in METHODS.md; several clay reference boundaries and windows are local settings rather than exact published reproductions.

## 12. Processing settings and their meaning

The established workflow follows:

```text
Reflectance → 5-point quadratic SG smoothing → K–M transformation
            → SG second derivative → candidate extrema → user confirmation
```

| Parameter | Meaning | Practical consequence |
|---|---|---|
| First-stage window | 5 points in the standard mineral workflow | Smooths reflectance before conversion |
| Polynomial order | Degree of the local fitting polynomial | Distinct from derivative order and window length |
| Second-stage window | Odd number of grid points for SG differentiation | Controls local averaging during derivative estimation |
| Derivative order | 2 for the implemented mineral-amplitude workflow | Measures spectral curvature; it is not the polynomial order |
| Grid spacing | 1 nm in the established module | Sets the wavelength spacing used in numerical differentiation |
| Guide windows | Additional derivative windows displayed for comparison | Do not replace the main curve used for measurement |

To compare samples, keep the main processing settings consistent or retain and report their differences. The 5/29 or 5/39 notation represents two operations separated by K–M conversion, not a single window of 34 or 44 points. Calculations use only complete windows; no padding is added at the ends. A long window can remove candidate points near the boundary if the input coverage is insufficient.

A larger SG window may clarify broad structure but can attenuate amplitudes or merge neighboring features. Compare the main and guide curves, check the relevant band and retain the actual selected coordinates. A nominal reference line does not force a valid feature to exist at that wavelength.

## 13. Configurable operation reference

| Operation family | Available choices | What to inspect |
|---|---|---|
| Wavelength setup | Analysis interval; retained sampling or uniform interpolation | Coverage and grid spacing |
| Ordinate | Reflectance R, K–M F(R), apparent absorbance −ln(R) | Positive reflectance for logarithmic/K–M operations |
| Baseline correction | Linear detrending, continuum removal | Whether the operation preserves the intended band structure |
| Scatter correction | Standard normal variate (SNV) | Change in offset and scale |
| Normalization | Min–max, vector (L2), area, mean centering | The resulting ordinate no longer necessarily retains the original amplitude scale |
| Smoothing | SG, moving mean, moving median, Gaussian | Window choice and loss of local detail |
| Derivatives | First, second, or two sequential first derivatives | Numerical settings, boundary loss and ordinate units |

The program applies selected operations in the implemented order. A derivative cannot generally be interchanged with a nonlinear transformation without changing the result. The two sequential first-derivative option is a separate processing choice and should not be described as numerically identical to a direct second derivative.

The preview initially uses the first sample. Check other samples after batch processing, especially those with weak features or unusual wavelength coverage. In the review view, select two points to obtain their coordinates, ordinate difference and wavelength separation. These are general features; they do not automatically acquire the concentration interpretation of a published mineral index.

### Configurable export fields

- `Processed_long`: processed points indexed by sample and wavelength.
- `Selected_points`: selected coordinates, ordinate difference and wavelength separation.
- `Workflow`: enabled operations, order and parameter settings.

Save the workbook with the associated original input files. When changing settings for a comparison, use a distinct output name so earlier results remain available.

## 14. Derived-proxy input example

Prepare tables containing a sample identifier and a measured intensity. For example:

```text
Sample ID    I_Hm
A01          0.00012
A02          0.00018
```

```text
Sample ID    I_Gt
A01          0.00021
A02          0.00025
```

These numbers illustrate the column layout only. Import the actual workbooks, select identifier and intensity columns, and verify that matching identifiers refer to the same sample. The two tables may be in one workbook or separate files. Do not substitute mineral percentages for band intensities.

For the common valid set of n pairs, the calculation is:

```text
RelHm+Gt(i) = I_Hm(i) / mean(I_Hm) + I_Gt(i) / mean(I_Gt)
```

Both means use the same retained sample population. The source calculation also has an equivalent form using n times each intensity divided by its corresponding sum. Keep the included sample population fixed when comparing normalized values. Inspect unmatched samples and invalid values before interpreting the combined series.

## 15. Output interpretation and reporting

| Quantity | Interpretation |
|---|---|
| Minimum / Maximum wavelength | Actual selected positions, not necessarily the nominal markers |
| Mineral-band intensity | Difference of second-derivative values at the selected maximum and minimum |
| Hematite band-position series | Selected characteristic-band position across samples |
| General two-point ordinate difference | Feature defined by the configured processing workflow |
| Wavelength separation | Difference in the selected wavelengths, in nm |
| RelHm+Gt | Relative combined proxy normalized within a sample population |

For a reproducible report, retain the original spectra, processing grid, SG windows and polynomial orders, transformation, selected coordinates, output workbook and software version or Git commit. To reproduce a published figure, use its final accepted selections rather than assuming another user will choose exactly the same pair. Refer to VALIDATION.md for the supplied 24-sample carbonate and 30-sample hematite examples.

## 16. User support and references

When reporting a problem, provide the MATLAB version, operating system, selected module/mineral, processing settings, exact error text and a small input example that reproduces the problem. Do not include private data without permission. Report issues through https://github.com/ShaorongLiu/ZLSpectra/issues .

See INSTALLATION.md for the author-reported macOS and Windows environments, METHODS.md for literature and parameter provenance, and data/README.md for data attribution. The screenshots are from the ZLSpectra manuscript and should remain with the documentation when redistributed.
