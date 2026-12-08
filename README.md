# Energy performance certificates (DPE) in Paris: where are the thermal sieves?

Final project of the course Programming for Data Science (ESILV).

## Team members

- Najib Adamo (team head)
- Arthur Dandolo

## Project goal

We analyse the energy performance certificates (DPE) of existing dwellings in Paris. A DPE gives a dwelling an energy label from A (very efficient) to G (very inefficient). Dwellings labelled F or G are called thermal sieves ("passoires thermiques").

We want to understand where thermal sieves are located, which dwellings are concerned and how their share evolves over time. We follow the KDD process (selection, cleaning, transformation, data mining, interpretation) and present the results in a Dash dashboard.

## Dataset

- File: `data/dpe03existant.zip` (zipped CSV, read directly by pandas)
- Source: ADEME, DPE of existing dwellings (since July 2021), Paris
- Size: 866,221 certificates, 16 columns
- Period: July 2021 to November 2026
- Dimensions: temporal (certificate date), spatial (postal code and Lambert 93 coordinates), analytical (energy label, building type, construction period, heating, living area, energy consumption)

## Repository structure

```
data/dpe03existant.zip        dataset (zipped CSV)
Adamo_notebook.ipynb          main notebook (all steps, functions and main function)
results/dbscan_map.html       interactive map of the DBSCAN clusters
results/Adamo_dashboard.pdf   export of the running dashboard (proof that it works)
requirements.txt              Python libraries
```

## How to run

1. Create the environment and install the libraries:
   ```
   conda create -n dpe_project python=3.11
   conda activate dpe_project
   pip install -r requirements.txt
   python -m ipykernel install --user --name dpe_project --display-name "Python (dpe_project)"
   ```
2. Open `Adamo_notebook.ipynb` in Jupyter with the kernel "Python (dpe_project)" and run all cells (Kernel > Restart Kernel and Run All Cells).
3. The `main` function at the end of the notebook runs the whole analysis and launches the dashboard. Open http://127.0.0.1:8050/ in a browser.

## Methods

1. Exploration: number of rows and columns, data types, missing values and range of each variable.
2. Cleaning and transformation: we removed three unusable columns (too many missing values or constant), the certificates of whole buildings, one row with coordinates in the wrong system and 192 rows without living area (97.8% of the rows are kept). We created the variables arrondissement, passoire (1 if label F or G) and surface_class.
3. Query 1, grouping query: share of thermal sieves by arrondissement, construction period, living area, heating energy, building type and heating installation type (pandas groupby).
4. Query 2, frequent pattern mining: Apriori and association rules {characteristics} -> {thermal sieve}, with support, confidence and lift (mlxtend). Energy consumption and the greenhouse gas label are not used, because the energy label is computed from them (data leakage).
5. Query 3, spatial clustering: addresses with at least 5 diagnosed dwellings and at least 50% of thermal sieves, grouped with DBSCAN (eps = 150 m, min_samples = 10) on Lambert 93 coordinates, then shown on an interactive map.
6. Query 4, temporal analysis: monthly share of thermal sieves (resample), 3-month rolling mean and 12-month forecast with Prophet, evaluated on the last 12 months against a naive forecast.
7. Dashboard: Dash and Plotly, with the results of the 4 queries, the team members and the dataset name.

## Results

- 18.1% of the diagnosed dwellings are thermal sieves (11.1% F and 7.0% G).
- The construction period has the strongest effect: 25.8% of thermal sieves before 1948 against less than 4% after 1975. Dwellings built before 1948 represent 59% of the diagnosed dwellings but 85% of the thermal sieves.
- Small dwellings are more often thermal sieves (30.2% below 20 m² against 7.0% between 70 and 100 m²). Dwellings built before 1948 and smaller than 40 m² represent 31% of the diagnosed dwellings but 55% of the thermal sieves.
- Fuel oil heating has the highest share of thermal sieves (62.4%), but it concerns few dwellings.
- Central and western arrondissements have the highest shares (26.3% in the 6th), eastern arrondissements the lowest (10.8% in the 13th).
- DBSCAN finds 92 clusters of addresses with a majority of thermal sieves. They contain about 20% of all thermal sieves, mainly in the 17th, 15th, 16th and 18th arrondissements.
- The monthly share fell from more than 30% in 2021 to about 10% at the end of 2024, then rose again to about 21% in 2026. Prophet (mean absolute error of 1.49 points against 2.71 for a naive forecast) continues this increase in 2027.

## Limits

- The data describe dwellings diagnosed since July 2021 (sold or rented), not all dwellings in Paris.
- The DPE method changed during the period (new thresholds for dwellings below 40 m² in July 2024, lower electricity conversion coefficient in January 2026, and again in January 2027), and the mix of diagnosed dwellings changes over time.
- All results are associations, not causes.
