# Energy performance certificates (DPE) in Paris: where are the thermal sieves?

Final project of the course Programming for Data Science (ESILV).

## Team members

- FirstName FamilyName (team head)
- FirstName FamilyName
- FirstName FamilyName

## Project goal

We analyse the energy performance certificates (DPE) of existing dwellings in Paris. A DPE gives a dwelling an energy label from A (very efficient) to G (very inefficient). Dwellings labelled F or G are called thermal sieves ("passoires thermiques").

We want to understand where thermal sieves are located, which dwellings are concerned and how their share evolves over time. We follow the KDD process (selection, cleaning, transformation, data mining, interpretation) and present the results in a Dash dashboard.

## Dataset

- File: `data/dpe03existant.zip` (zipped CSV, read directly by pandas)
- Source: ADEME, DPE of existing dwellings (since July 2021), filtered on Paris
- Size: 866,221 certificates, 16 columns
- Period: July 2021 to November 2026
- Dimensions: temporal (certificate date), spatial (postal code and Lambert 93 coordinates), analytical (energy label, building type, construction period, heating, living area, energy consumption)

## Repository structure

```
data/           dataset (zipped CSV)
results/        figures and dashboard export
*_notebook.ipynb   main notebook
requirements.txt   Python libraries
```

## How to run

1. Create the environment and install the libraries:
   ```
   conda create -n dpe_project python=3.11
   conda activate dpe_project
   pip install -r requirements.txt
   ```
2. Open the notebook in Jupyter and run all cells. The `main` function at the end runs the whole analysis and launches the dashboard.

## Methods

To be completed.

## Results

To be completed.
