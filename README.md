# Seattle Food Safety Inspection Analysis

## Background

I spent 20 years working as a chef and wanted to explore Seattle food establishment inspection data to better understand food safety patterns and inspection outcomes.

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
- The number of unique businesses inspected nearly doubled during the study period.
- Inspection grouth exceeded business growth, increasing inspections per business from 1.09 to 1.50.
- A sharp increase in educational inspections occurred in 2026, suggesting a change in inspection practices or outreach efforts.

## Recommendations

- Focus on the most common violations.
- Monitor repeat offenders.
- Prioritize inspections for higher-risk establishments.


## Tools

- Python
- Pandas
- Jupyter Notebook
- Matplotlib

## Project Structure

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