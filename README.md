![Quantium Data Analytics Job Simulation: Customer segmentation and store trial assessment for chips](docs/assets/banner.svg)

# Quantium Data Analytics Job Simulation

**Customer segmentation and store trial assessment for chips**

![Python](https://img.shields.io/badge/Python-0D1B2E?style=flat-square&logo=python&logoColor=22D3EE) ![Pandas](https://img.shields.io/badge/Pandas-0D1B2E?style=flat-square) ![SciPy](https://img.shields.io/badge/SciPy-0D1B2E?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib-0D1B2E?style=flat-square)

> A [Forage job simulation](https://www.theforage.com/simulations/quantium/data-analytics-rqkb), **not employment** with Quantium.

| At a glance |  |
|---|---|
| **What it is** | Segmentation of chip buyers and an assessment of a new store layout trial. |
| **Why it matters** | A rollout decision needs evidence that an apparent uplift is more than chance. |
| **Skills shown** | Data cleaning, segmentation, control-store design, hypothesis testing, presentation. |
| **What was achieved** | Positive uplifts in all three trial stores, **none statistically significant at the 5% level**. |

## Task 1: customer analytics

Cleaned transaction and customer data, extracted pack size and brand, and compared segments.

| Insight | Finding |
|---|---|
| Top revenue segment | Budget, older families |
| Growth potential | Mainstream, young singles/couples |
| Price per unit, target segment vs rest | $4.07 vs $3.81 (two-sample t-test, p < 0.05) |
| Brand affinity | Tyrrells (affinity 1.24) |
| Pack size | About 25% more likely to buy 270g, 380g or 330g packs |

![Sales by segment](Outputs/plot_sales_by_segment.png)

![Brand affinity](Outputs/plot_brand_affinity.png)

## Task 2: trial store assessment

Trial stores 77, 86 and 88 were matched to control stores on correlation and magnitude, controls were scaled to the pre-trial baseline, and paired t-tests compared February to April 2019.

| Trial vs control | Metric | Uplift | p-value |
|---|---|---|---|
| 77 vs 233 | Sales | +27.8% | 0.293 |
| 77 vs 233 | Customers | +25.2% | 0.303 |
| 86 vs 155 | Sales | +11.6% | 0.241 |
| 86 vs 155 | Customers | +12.7% | 0.068 |
| 88 vs 7 | Sales | +9.4% | 0.053 |
| 88 vs 7 | Customers | +6.9% | 0.371 |

**No result is significant at p < 0.05.** With three trial months the tests have little power, so this is inconclusive rather than evidence of no effect. A longer trial would be needed before recommending rollout.

![Pre-trial alignment](Outputs/plot_pretrial_alignment.png)

![Uplift summary](Outputs/plot_uplift_summary.png)

## Task 3: client presentation

A 13-slide deck in Pyramid Principle structure: [Quantium_Task3.pptx](Quantium_Task3.pptx).

> **Revision note (December 2026):** the deck and notebook summaries were reworded to match the recorded p-values, and placeholder charts and figures in the deck were replaced with the notebook outputs. Calculations are unchanged.

## Workflow

```mermaid
flowchart TD
  A[Transactions and customer data] --> B[Cleaning and feature extraction]
  B --> C[Segment analysis]
  C --> D[Control store matching]
  D --> E[Uplift tests]
  E --> F[Client deck]
```

## Repository structure

```
Quantium_task1.ipynb     segmentation
Quantium task 2.ipynb    trial assessment
Quantium_Task3.pptx      presentation
Outputs/                 charts
```

## Getting started

Open the notebooks in Jupyter with Python, pandas, NumPy, Matplotlib, Seaborn and SciPy. The source data files come from the simulation and are not included.

## Skills demonstrated

- Data cleaning and regex feature extraction.
- Segment and affinity analysis.
- Control-store design and reading p-values correctly.
- Stakeholder reporting.

## Author

**Dinesh Navaneethan**<br>
MSc Artificial Intelligence with Business Strategy — Aston University

[Portfolio](https://dinesh-0707.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/dineshnavaneethan/)
