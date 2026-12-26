# The 1522 Helpline During the Pandemic

A data journalism project examining calls to Italy's 1522 helpline for gender-based violence and stalking during the COVID-19 pandemic.

**Published story:** [The 1522 Helpline During the Pandemic](https://susannacarta2.medium.com/the-1522-helpline-during-the-pandemic-ec01cbec7302)

## Project overview

This project explores how contacts with the 1522 helpline changed during the pandemic, comparing data from 2013 to 2020 and focusing on the March–October period. It investigates changes in the reasons for calls, the timing of contacts during 2020, the services to which callers were referred, and the reported locations of violent acts.

The analysis uses data published by the Italian National Institute of Statistics (ISTAT).

## Research questions

- How did calls to 1522 change in 2020 compared with previous years, and which reasons for calling accounted for the changes?
- How did calls evolve throughout 2020, and how did this pattern relate in time to the launch of the 1522 awareness campaign?
- Did the distribution of referrals to anti-violence centres and other services change?
- Did the reported locations of violent acts change between 2019 and 2020?

## Data and methods

The Jupyter notebook documents the data preparation and visualisation process. It works with four ISTAT datasets covering:

1. Valid and non-valid calls by reason for calling (March–October, 2013–2020).
2. Calls received during 2020, with daily observations and historical comparisons.
3. Referrals to other services, including anti-violence centres (March–October, 2013–2020).
4. Reported locations of violent acts (March–October, 2013–2020).

The analysis uses Python, pandas and Plotly to clean and reshape the data and create interactive visualisations.

## Repository contents

- `Final Data Project-Susanna Carta-2026-Github.ipynb` — the original analysis notebook.
- `story.md` — link to the published data story.

## Reproducing the analysis

The notebook reads an Excel file named `1522-dataset.xlsx`:

```python
allcalls = pd.read_excel('1522-dataset.xlsx')
```

Download the relevant source data from [ISTAT's 1522 data release](https://www.istat.it/en/archivio/250811) and place the required Excel file in the same directory as the notebook before running it.

The notebook also contains Plotly/Kaleido installation commands. Depending on your Python environment, you may need to install the required packages separately.

## Data source

Italian National Institute of Statistics (ISTAT), data on the 1522 helpline for gender-based violence and stalking: [ISTAT data release](https://www.istat.it/en/archivio/250811).

## Author

Susanna Carta
