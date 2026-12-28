ASTER Project – Reproducibility Crisis

Independent Analysis of EpCAM Expression in Colorectal Cancer

Module: Open Science & Free Software

Academic Year: 2026–2027

Master: M1 Sciences Pharmacologiques

Case: CASE 3

Group: 18

⸻

Reproducibility is a rule in science.

This project looks at how reproducible the results from two labsre in the ASTER program.

The Northbridge Institute for Experimental Pharmacology and the Westhaven Centre for Scientific Reproducibility studied simulated cancer images, paying special attention to EpCAM expression.

We reexamined the images by ourselves using Fiji/ImageJ and Python, to check if the measurements stayed the same.

All images and conditions are simulations for learning. They are not biological experiments.

Scientific Objective

Our main goal was to check the measurements and conclusions that both labs reported, on our own.

We focused on:

- EpCAM- staining area measured with immunohistochemistry (IHC).

- Red fluorescence intensity measured with immunofluorescence (IF).

- Counts of live and dead cells before and after treatment.

- Differences between the labs measurements and our independent results.

We wanted to find out which conclusions are backed by the data we had.

Team Contributions

We worked together to finish the project.

Member 1: Selmane meriem imane 

Member 2: Ayoune bouchra

Member 3: Bzzouh ikram

Member 4: Abidi melissa lydia 

Our team did image analysis, data processing, statistical comparisons, made graphs and wrote the scientific report.

Fiji/ImageJ Methodology

We used Fiji/ImageJ to analyze the images on our own.

Immunohistochemistry (IHC)

We looked at nine images: three negatives, three positives and three treated.

We measured the percentage of DAB- area (dab_area_pct) for each image.

Immunofluorescence (IF)

We studied three images for negative, positive and treated.

We measured the mean red‑channel intensity (mean_red) to see the EpCAM fluorescence.

Live/Dead Cell Counting

For BEFORE and AFTER images, we counted living cells and red dead cells separately.

We noted the counts as live_count and dead_count.

Apparent viability (% ) =

\frac{Live cells}{Live. Dead cells}\times 100 = Before treatment: 93.51% cell viability.
After treatment: 51.79% cell viability.
Observed decrease: 41.72 percentage points.

We saved the Fiji measurements and exports in the project results folder.

Data Cleaning and Quality Control

We kept the measurements_raw.csv as the raw data.

We used Python and Pandas to arrange and check the measurements.

The supplied consolidated measurements file was. The following quality‑control issues were identified:

- A missing value for Northbridge IHC_NEG_02.

- A Northbridge IHC_NEG_01 measurement – the same value 0.138 appears twice.

- A Westhaven treated IHC value of 140%, which is beyond the valid 0–100% area range.

- Differences between the labs measurements.

The file measurements_clean.csv is a working dataset, not fully validated.

It still holds the missing value, duplicated entry and the odd 140% value.

These problems must stay noted. Should be fixed or removed only with a clear, justified rule before we claim a final clean set.

We did not invent any missing value. We did not quietly correct the suspicious number.

Results

6.1 IHC Results

Our Fiji analysis gave these DAB‑positive area numbers:

Condition Independent mean (%)

Negative 0.0013

Positive 53.5670

Treated 30.4387

samples had much higher staining than negatives.

Treated samples had a level.

6.2 Immunofluorescence Results

Condition Independent mean red intensity

Negative 1.578

Positive 64.045

Treated 28.813

The fluorescence data showed the trend: highest in positives, moderate in treated.

6.3 Cell Viability Results

Condition Live cells  cells Apparent viability

Before 72 5 93.51%

After 29 27 51.79%

Our counts show lower apparent viability after treatment and more dead cells.

These counts come from images. Should not be taken as true biological replicate data.

Comparison Between Laboratories

7.1 IHC Comparison

Condition Northbridge (%) Westhaven (%) Independent (%)

Negative 0.0693 0.0012 0.0013

Positive 66.6064 55.5091 53.5670

Treated 47.9796 52.4770* 30.4387

The Westhaven treated mean contains the reported value of 140%. Because this value is outside the range for an area percentage, Westhaven treated mean is shown only to report the supplied summary and must not be interpreted as a validated estimate.

7.2 IF Comparison

Condition Northbridge Westhaven Independent

Negative 1.5784 0.0000 1.578

Positive 64.0450 135.5730 64.045

Treated 28.8132 42.1931 28.813

Measurements show differences between laboratories, in fluorescence intensity and treated IHC samples.

7.3 Viability Comparison

Condition Northbridge viability Westhaven apparent viability Independent apparent viability

Before 86.05% 91.23% 93.51%

After 50.00% 50.91% 51.79%

Overall, results show agreement in some general trends, especially the decrease in apparent viability after treatment, but differences remain between quantitative measurements.

Graphical Representation

Graphs were generated using Python to visualize the comparisons:

IHC comparison: results/figures/ihc_comparison.png

Viability comparison: results/figures/viability_comparison.png

Graphs illustrate differences between laboratory measurements and independent results across conditions.

FAIR Evaluation

Findable: Project files are organized in a repository.

Accessible: Project resources are intended to be accessible through the repository. Confirm the repository visibility and access settings before submission.

Interoperable: Standard formats such as CSV, TIFF and Jupyter Notebook are used.

Reusable: Documented methods, datasets, scripts and results can support verification.

Incomplete metadata and differences in measurement documentation may limit reproducibility.

Scientific Verdict

Independent analysis supports EpCAM staining levels between negative and positive samples. Treated samples showed IHC and fluorescence measurements. Apparent viability was also lower after treatment.

However, differences between laboratories, missing data, a duplicated measurement and a questionable reported value prevent us from claiming reproducibility.

Available evidence supports some experimental trends but does not establish that all laboratory measurements or conclusions are reliable.

Limitations

Several limitations must be considered:

The images are simulated materials.

The dataset contains a number of images.

Image processing and threshold selection may influence measurements.

Manual cell counting can introduce error.

Some laboratory measurements contain inconsistencies.

The images are not biological replicates.

Some acquisition and measurement parameters may not be fully documented.

Standardized analyses and independent biological experiments would be required to strengthen the conclusions.

Reproducibility

The project workflow was organized using open-source tools:

Fiji/ImageJ was used for image quantification.

Python and Pandas were used for data inspection organization and comparison.

Jupyter Notebook / Google Colab was used to document and run the workflow.

GitHub was used to organize and share the project files.

The repository should contain the images, raw measurements, independent Fiji results, analysis notebook, working/consolidated dataset, comparison tables and graphical outputs.

Important project resources include:

measurements (measurements_raw.csv)

Independent Fiji measurements

Working/consolidated measurements (measurements_clean.csv)

Comparison dataset and summary tables

IHC and viability graphs

Analysis notebook

Fiji exports and visual evidence are stored in the results directory. Before submission, verify that every file named above is present, that the notebook runs from beginning to end and that the paths in this README match the repository structure.

AI Use Disclosure
