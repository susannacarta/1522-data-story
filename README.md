# The 1522 Helpline During the Pandemic

A data journalism project examining calls to Italy's 1522 helpline for gender-based violence and stalking during the COVID-19 pandemic.

**Published story:** [The 1522 Helpline During the Pandemic](https://susannacarta2.medium.com/the-1522-helpline-during-the-pandemic-ec01cbec7302)

## Project overview

This project examines how the COVID-19 lockdown affected requests for help to Italy's 1522 helpline for victims of gender-based violence and stalking. Drawing on ISTAT data from March to October 2020 and comparing them with figures from previous years, the analysis explores the sharp increase in valid calls during the pandemic, the timing of this increase in relation to awareness-raising initiatives, and what the data reveal about victims' access to support services.

The project also considers the broader context behind these figures, including the role of anti-violence centres and the persistence of domestic violence during the pandemic. It uses data published by the Italian National Institute of Statistics (ISTAT), alongside reporting on the institutional response to gender-based violence during lockdown.

## Data and methods

The Jupyter notebook documents the data preparation and visualisation process. It works with four ISTAT datasets covering:

1. Valid and non-valid calls by reason for calling (2013–2020).
2. Daily calls between 1 March and 31 October in each year from 2013 to 2020.
3. Referrals to other services, including anti-violence centres (2013-2020).
4. Reported locations of violent acts (2019/2020).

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

The notebook also contains Plotly installation commands. Depending on your Python environment, you may need to install the required packages separately.

## Data source

Italian National Institute of Statistics (ISTAT), data on the 1522 helpline for gender-based violence and stalking: [ISTAT data release](https://www.istat.it/en/archivio/250811).
