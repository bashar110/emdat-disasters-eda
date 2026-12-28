# Global Disasters 1900-2026: Exploratory Data Analysis (EM-DAT)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bashar110/emdat-disasters-eda/blob/main/notebooks/emdat_eda.ipynb)

Final project for **Lab in Data Analysis (course 62010)**, Braude College of Engineering.

**Authors:** Bashar Ibrahim, Lama Khateeb

## Overview

This project explores the international disasters database **EM-DAT**: **28,122 events from 1900 to 2026**, all
classifications (18,148 natural disasters and 9,974 technological accidents in 232 countries and territories), and links
it to World Bank economic and population indicators. The goal is to understand how often disasters happen, which
types are the deadliest and the most costly, who is hit hardest, and how much of what we see reflects
reporting rather than reality.

## Data

| Source | What we use | Link | License |
|---|---|---|---|
| EM-DAT, the International Disaster Database (CRED / UCLouvain) | One row per disaster event: type, country (ISO), dates, deaths, people affected, damage (US$), declarations and appeals | <https://www.emdat.be/> | Free for non-commercial use after registration; redistribution not allowed |
| World Bank, World Development Indicators | GDP in current US$ (`NY.GDP.MKTP.CD`) and population (`SP.POP.TOTL`) by country and year, 1960-2025; GDP per capita = GDP / population. Files taken from the DataHub packages [datasets/gdp](https://github.com/datasets/gdp) and [datasets/population](https://github.com/datasets/population) | <https://data.worldbank.org/> | CC BY 4.0 |

The two sources are merged on **ISO3 country code + year**.

**Citation:** EM-DAT, CRED / UCLouvain, Brussels, Belgium, www.emdat.be (data downloaded on 2026-12-14).

### Why the raw EM-DAT file is not in this repository
The [EM-DAT terms of use](https://doc.emdat.be/docs/legal/terms-of-use/) forbid redistributing the database
or a substantial part of it, including sharing it over the Internet. So `data/raw/` and the processed files
built from it are excluded through `.gitignore`. See [`data/raw/README.md`](data/raw/README.md) for how to
download the file (free registration). The World Bank data is openly licensed and is stored in `data/external/`.

## Research questions

1. **Frequency and reporting bias:** Is the number of recorded disasters really rising, or does the trend reflect better reporting over time?
2. **Deadliest vs costliest:** Which disaster types kill the most people, and are they the same types that cause the most economic damage?
3. **Wealth and mortality:** Do poorer countries (lower GDP per capita) suffer more deaths per disaster?
4. **Hardest-hit regions:** Which regions and countries are hit hardest, in absolute numbers and per capita?
5. **Seasonality:** Do disaster types follow seasonal patterns by month and hemisphere?
6. **Mortality vs damage over time:** Are deaths per disaster falling while economic damage is rising?
7. **Declarations and appeals:** Do national declarations and international appeals follow the actual impact of a disaster?
8. **Missing data:** Which fields are missing most often, and does missingness depend on country income, region or period?
9. **Bonus, natural vs technological:** How do natural disasters and technological accidents differ in impact and geography?

## Main findings

1. **The rise in disasters is mostly a rise in reporting.** Records grew ×3.2 between 1950-1999 and 2000-2025, but events with 100+ deaths only ×1.4; since 2000 natural events per year are roughly flat.
2. **Deadliest ≠ costliest.** Drought, earthquakes and storms kill the most people (1960-2025); storms, floods and earthquakes cause the most reported damage.
3. **Wealth protects lives.** In the poorest quartile of countries 19.8% of natural disasters kill 100+ people, vs 6.0% in the richest (Spearman ρ = −0.37 between GDP per capita and deaths). An independent-samples t-test on log deaths confirms it (t = 30.0, p < 0.001): a typical disaster kills about 4 times more people in the poorest countries.
4. **Absolute vs per capita:** Asia has the most deaths, Africa the most deaths per inhabitant; Haiti leads large countries per capita.
5. **Seasonality** with a mirror between hemispheres for storms and floods; earthquakes are flat.
6. **Fewer deaths, more damage:** median deaths per natural disaster fell from 56 (1960s) to 10 (2020s); median reported damage rose from US$52 M to US$233 M (constant dollars).
7. **Responses:** international appeals and US aid follow the death toll; national declarations follow the number of people affected.
8. **Missing data is not random:** damage is missing for 92% of events in the poorest countries vs 57% in the richest.

## Repository structure

```
emdat-disasters-eda/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/          # EM-DAT download (local only, not committed)
│   ├── external/     # World Bank GDP per capita and population
│   └── processed/    # cleaned and merged data (local only)
├── notebooks/
│   └── emdat_eda.ipynb
├── figures/          # charts exported from the notebook
└── presentation/     # final slides (English)
```

## How to run

```bash
git clone https://github.com/bashar110/emdat-disasters-eda.git
cd emdat-disasters-eda
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# download EM-DAT into data/raw/emdat_raw.xlsx (see data/raw/README.md)
# (in Google Colab, use the badge above: the first cell asks you to upload the file)
jupyter notebook notebooks/emdat_eda.ipynb
```

Run the notebook top to bottom (Kernel > Restart & Run All).

## Notebook outline

1. Data understanding
2. Data cleaning
3. Data transformation
4. Merging with World Bank data
5. Exploration
6. Answering the research questions (visualization)
7. Aggregation and time series
8. Insights, limitations and summary

## AI use disclosure

As required by the course, we disclose our use of AI tools:

- **Tool:** Claude (Anthropic).
- **Used for:** setting up the repository structure and README; writing the analysis notebook (`notebooks/emdat_eda.ipynb`) end to end: cleaning, transformation, the World Bank merge, the imputation and outlier steps (following the helper functions and style of lectures 1-6), all charts in `figures/`, and a first draft of the findings and limitations text; finding an openly licensed copy of the World Bank data.
- **Not used for:** choosing the topic and the dataset (approved by the lecturer), downloading the EM-DAT data, and presenting the project. We ran the notebook ourselves and reviewed every result before using it.
- All analysis, results and conclusions were checked and are owned by the authors.
