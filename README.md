# TuniStreet

![TuniStreet](logo.png)

**What do Tunisian street names tell us about the country's history and identity?**

TuniStreet is a data science project on Tunisian urban toponymy. It extracts every named road in Tunisia from OpenStreetMap, cleans and groups the street and avenue names, then finds the most honored names, personalities and historical dates.

## Key findings

### Most frequent street names
Scholars and poets lead the list: **Ibn Khaldoun**, **Abou El Kacem Chebbi** and **Avicenne**. Next come national independence figures and names tied to the Arab world, such as Algeria, Cairo, Palestine and El Qods.

![Most frequent street names](images/top_streets.png)

### Most frequent avenue names
**Avenue Habib Bourguiba** is by far the most common avenue name. It is followed by Avenue de l'Environnement, Avenue de la République and Avenue Farhat Hached.

![Most frequent avenue names](images/top_avenues.png)

### Most represented personalities
Leaders of the national movement dominate: Habib Bourguiba, Farhat Hached, Taïeb Mhiri, Hédi Chaker, Habib Thameur and Ali Belhouane. Thinkers such as Ibn Khaldoun, Chebbi and Avicenne also rank high.

![Most represented personalities](images/top_personalities.png)

### Most represented historical dates
Four dates clearly dominate, with 28 to 32 occurrences each: **20 March 1956** (independence), **2 March 1934** (Neo-Destour congress in Ksar Hellal), **14 January 2011** (revolution) and **9 April 1938** (Martyrs' Day).

![Most represented historical dates](images/top_dates.png)

## Data coverage

OpenStreetMap coverage is uneven: only 179 of the 350 Tunisian municipalities have at least one named street or avenue, and 71 have 20 or more. The counts are therefore minimum values and mostly describe the best mapped towns.

![Street names available in OpenStreetMap by municipality](images/map_coverage.png)

## Pipeline

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | `1-data_extraction.ipynb` | Queries the Overpass API for every named `highway` way in Tunisia (29,085 segments) and checks how complete the names are. 80.8% of segments have the generic, Arabic and French names. |
| 2 | `2-data_cleaning.ipynb` | Fills in missing Arabic or French names, normalizes Arabic spelling variants (hamza, ة, ابن/بن, honorific titles, years), keeps only streets and avenues, and groups segments by normalized name, then by French name. Result: 6,437 street names and 537 avenue names. |
| 3 | `3-data_processing.ipynb` | Counts the distinct occurrences of each name (segments more than 3 km apart count as different roads), then extracts personalities and historical dates from the names. |
| 4 | `4-data_visualization.ipynb` | Plots the top streets, avenues, personalities and dates. |
| 5 | `5-coverage_map.ipynb` | Maps the number of street names available in each municipality and checks that the ranking does not depend on the 3 km threshold. |

## Project structure

```
TuniStreet/
├── notebooks/        # the 5 notebooks above
├── data/             # raw_data_tn.json, cleaned_data_tn.json, municipalities_tn.geojson
├── exports/          # streets, avenues, personalities and dates (.xlsx)
└── images/           # charts used in this README
```

## Getting started

```bash
pip install pandas requests openpyxl seaborn matplotlib geopandas jupyter
```

Run the notebooks in order (1 → 5). Notebook 1 downloads fresh data from OpenStreetMap, so your counts may differ slightly from the ones shown here (data extracted on 25 December 2026).

## Limitations (v1)

- Results depend on how complete and up to date OpenStreetMap is in Tunisia.
- One "occurrence" is approximated with a 3 km distance threshold between segments. The totals change with this threshold, but a count by municipality gives the same first nine personalities.
- Personalities and dates are extracted from French names with rules. Spelling variants and short names of the same person are merged with a hand-made table (`SAME_PERSON` in notebook 3); rare variants may remain. A few ambiguous names (e.g. "Ibn Badis") were assigned by the author.

## Roadmap

- A more robust definition of an occurrence (connected segments or municipality)
- Linking names to Wikidata (gender, period, profession of the people honored)
- Maps and analysis by region
- A research paper on Tunisian urban toponymy

## Data and license

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).

Municipality boundaries: OpenGovTN, [data4tunisia.org](https://www.data4tunisia.org/en/datasets/decoupage-de-la-tunisie-en-municipalites-geojson/) (2018, ODbL).
