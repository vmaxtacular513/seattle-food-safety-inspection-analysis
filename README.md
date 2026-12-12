# Seattle Food Safety Inspection Analysis

## Background

I spent 20 years working as a chef and wanted my first analytics project to connect with an industry I know well. Using Seattle food establishment inspection data, I explored inspection outcomes, violation patterns, and factors associated with follow-up inspections across more tha 12,000 businesses.

## Dataset

Seattle Food Establishment Inspection Data

Date Range: 2021 - 2026

Businesses: 12,486

Inspections: 76,360

## Questions

    1. How have inspection volumes changed over time?
    2. What inspection outcomes occur most frequently?
    3. What violations appear most often?
    4. How do outcomes differ by establishment type and risk category?

## Key Findings

- Inspection activity increased from 6,378 inspections in 2021 to 17,255 inspections in 2026.
- The number of unique businesses inspected nearly doubled during the study period, increasing from 5,842 to 11,519 businesses.
- Inspection grouth exceeded business growth, increasing inspections per business from 1.09 to 1.50.
- RED violations (foodborne illness risk factors) accounted for approximately 72% of violations observed durning return inspections, compared with approximately 49% during routine inspections.
- RED violations were also strongly associated with unsatisfactory inspection outcomes, accounting for approximately 64% of violations in unsatisfactory inspections.
- Educational inspections increases sharply in 2026, suggesting a potential change in inspection practices or public health outreach efforts.

## Recommendations

- Focus on the most common violations.
- Monitor repeat offenders.
- Prioritize inspections for higher-risk establishments.


## Tools

- Python
- Pandas
- Jupyter Notebook
- Matplotlib

## Methodology
- Cleaned and transformed inspection records using Python and Pandas.
- Created separate inspection-level and violation-level datasets.
- Analyzed inspection trends, inspection outcomes, violation types, and inspection frequency.
- Calculated inspection rates and violation distributions.
- Visualized findings using Matplotlib.

## Project Structure

```text
Seattle-Food-Safety-Inspections/
│
├── data/
│   ├── Food_Establishment_Inspection_Data_20261208.xls
│   ├── clean_inspection_level.csv
│   └── clean_violation_level.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_analysis.ipynb
│   └── 04_key_findings.ipynb
│
├── visualizations/
│   ├── inspections_by_year.png
│   ├── inspection_results.png
│   ├── top_violations.png
│   └── classification_comparison.png
│
├── notes/
│   ├── project_brief.md
│   └── executive_summary.md
│
├── sql/
│
└── README.md
```

### Folder Descriptions

- **data/** contains the original dataset and cleaned datasets used for analysis.
- **notebooks/** contains Jupyter notebooks used for data exploration, cleaning, analysis, and documenting findings.
- **visualizations/** contains charts and graphics created during the project.
- **notes/** contains project planning documents and business summaries.
- **sql/** is reserved for SQL queries used to analyze the data.
- **README.md** provides an overview of the project, methodology, findings, and recommendations.

## Limitations
- This analysis identifies associations within the dataset but does not establish causation.
- The dataset only includes inspected establishments and does not represent all Seattle food businesses.
- External factors such as restaurant openings, closures, staffing levels and policy changes were not included in the analysis.