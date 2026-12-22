# Medicare Inpatient Cost Analysis

![tests](https://github.com/RUY-AI/medicare-cost-analysis/actions/workflows/tests.yml/badge.svg)

Status: In progress (started December 2026)

## Business question
Why does Medicare pay so differently for the same inpatient treatment across states and hospitals, and how large is the gap between what hospitals charge and what Medicare pays?

## Data
CMS Medicare Inpatient Hospitals – by Provider and Service (data.cms.gov): about 150K rows with hospital, state, diagnosis group (DRG), discharges, average covered charges and average payments.

## Approach
- SQL (DuckDB): top diagnosis groups, average payment by state, highest vs. lowest paying hospital for the same DRG, charge-to-payment ratio
- Excel: pivot tables, XLOOKUP, conditional formatting and a KPI dashboard with slicers
- Tableau Public: interactive U.S. map of average payment by state with a DRG filter
- Quality: core logic in src/, tested with pytest and GitHub Actions

## Tools
Python, pandas, DuckDB SQL, Excel, Tableau Public, pytest, GitHub Actions

## Project structure
- data/ — raw data (not tracked in Git)
- notebooks/ — analysis notebooks
- src/ — reusable cleaning and analysis code
- tests/ — pytest tests

## Results
To be added when the analysis is complete.

## How to run
pip install -r requirements.txt
pytest
