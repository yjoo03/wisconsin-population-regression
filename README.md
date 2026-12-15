# Predicting Wisconsin Population with Regression

**English** | [한국어](README.ko.md)

How well can a county's or census tract's population be predicted from its land area, its housing units, or how its land is used? This project joins four kinds of data into feature tables and compares scikit-learn regression models.

Built with Python, pandas, GeoPandas, SQLite, rasterio and scikit-learn.

## What I did

1. **Combined four data sources:** county boundaries and population (GeoJSON), county and tract tables in a SQLite database (joined with SQL), tract boundaries (shapefile), and a land-cover raster for Wisconsin.
2. **Engineered features:** land area from the database, housing units summed over each county's tracts with a SQL join, and, for every census tract, the number of raster cells of each land-cover type (water, forest, crops, developed land and more).
3. **Trained and compared models** with train/test splits and 5-fold cross-validation.

## Results

| Model | Features | Score (R²) |
|---|---|---|
| County population | Land area only | 0.02 on the test set |
| County population | Housing units | 0.97 in cross-validation, 0.996 on the test set |
| Tract population | Counts of 20 land-cover types | 0.52 in cross-validation, 0.39 on the test set |

- Land area alone explains almost nothing. Housing units explain almost everything: population ≈ 2.39 × housing units − 7,910.
- For tracts, adding degree-2 polynomial features made the model much worse (cross-validation R² of −3.12 with a standard deviation of 2.58), so the plain linear regression was kept.
- 46.7% of Dane County's land is cropland.

Population of each county:

![County population map](images/county_population_map.png)

Housing units vs. population, with the fitted line:

![Housing units vs population](images/housing_vs_population.png)

Land cover in Dane County:

![Dane County land cover](images/dane_county_land.png)

## Run it

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

Counting land-cover cells for every tract reads the whole raster and takes several minutes.

## Data

U.S. Census Bureau county and tract boundaries and census counts (`POP100`, `HU100`), and a Wisconsin land-cover raster (`land.zip`, National Land Cover Database classes).
