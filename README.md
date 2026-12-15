# Global Natural Disasters: Exploratory Data Analysis (EM-DAT)

Final project for **Lab in Data Analysis (course 62010)**, Braude College of Engineering.

**Authors:** _bashar ibrahim_, _lama khateeb_

**Presentation date:** _25/01/2027 or 01/02/2027_

## Overview

This project explores the international disasters database **EM-DAT** (about 17,000 events) and links it to
World Bank economic and population indicators. The goal is to understand how often disasters happen, which
types are the deadliest and the most costly, who is hit hardest, and how much of what we see reflects
reporting rather than reality.

## Data

| Source | What we use | Link | License |
|---|---|---|---|
| EM-DAT, the International Disaster Database (CRED / UCLouvain) | One row per disaster event: type, country (ISO), dates, deaths, people affected, damage (US$), declarations and appeals | <https://www.emdat.be/> | Free for non-commercial use after registration; redistribution not allowed |
| World Bank, World Development Indicators | GDP per capita and population by country and year | <https://data.worldbank.org/> | CC BY 4.0 |

The two sources are merged on **ISO3 country code + year**.

**Citation:** EM-DAT, CRED / UCLouvain, Brussels, Belgium, www.emdat.be (data downloaded on _YYYY-MM-DD_).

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
jupyter notebook notebooks/emdat_eda.ipynb
```

Run the notebook top to bottom (Kernel > Restart & Run All).

## Notebook outline

1. Data understanding
2. Data cleaning
3. Data transformation
4. Merging with World Bank data
5. Exploration
6. Visualization
7. Aggregation
8. Insights and conclusions

## AI use disclosure

As required by the course, we disclose our use of AI tools:

- **Tool:** Claude (Anthropic).
- **Used for:** setting up the repository structure, README and notebook skeleton; _add further uses here (for example code help, debugging, wording of slides)_.
- **Not used for:** _describe the parts done entirely by the team_.
- All analysis, results and conclusions were checked and are owned by the authors.
