# Medicare Inpatient Cost Analysis

![tests](https://github.com/RUY-AI/medicare-cost-analysis/actions/workflows/tests.yml/badge.svg)

Status: In progress 

## Business question
Why does Medicare pay so differently for the same inpatient treatment across states and hospitals, and how large is the gap between what hospitals charge and what Medicare pays?

## Data
CMS Medicare Inpatient Hospitals – by Provider and Service (data.cms.gov): about 150K rows with hospital, state, diagnosis group (DRG), discharges, average covered charges and average payments.

## Approach
- SQL (DuckDB): top diagnosis groups, average payment by state, highest vs. lowest paying hospital for the same DRG, charge-to-payment ratio
- Excel: pivot tables, XLOOKUP, conditional formatting and a KPI dashboard with slicers
- Tableau Public: interactive U.S. map of average payment by state with a DRG filter
- Quality: core logic in src/, tested with pytest and GitHub Actions

## Methodology note: weighted averages
Each row in the data is one hospital's **average** payment for a diagnosis group, not one patient. Hospitals treat very different numbers of patients, so a simple average of hospital averages would count a hospital with 15 patients the same as one with 500.

To get the true average payment per patient, I weight each hospital by its number of discharges:

**Weighted average = Σ (average payment × discharges) / Σ (discharges)**

Example for one state and one diagnosis group:

| Hospital | Discharges | Average payment |
| --- | --- | --- |
| A | 500 | $10,000 |
| B | 15 | $30,000 |

- Simple average: ($10,000 + $30,000) / 2 = **$20,000** (misleading)
- Weighted average: ($10,000 × 500 + $30,000 × 15) / 515 = **≈ $10,583** (true average per patient)

In SQL:

```sql
SUM(Avg_Tot_Pymt_Amt * Tot_Dschrgs) / SUM(Tot_Dschrgs)
```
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
‘’'bash
pip install -r requirements.txt
pytest
‘''
