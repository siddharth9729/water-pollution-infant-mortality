# Global Water Pollution and Infant Mortality Analysis

Exploratory analysis of water quality and public health data across 3,000 region-year records (10 countries, 25 years, 2000–2024). The project looks at whether lead contamination in water is the main driver of infant mortality, or whether socio-economic factors like healthcare access matter more.

## Data

- `water_pollution_disease.csv` - raw dataset with water quality indicators and public health outcomes for 3,000 region-year records
- `cleaned_water_pollution_data.csv` - cleaned dataset saved by the notebook

## What the notebook does

- Cleans the data: standardizes inconsistent column names and handles missing values in water treatment fields
- Plots the distribution of lead concentration, lead concentration vs infant mortality, and a correlation heatmap of the numeric columns
- Compares lead concentration and infant mortality by year, and healthcare access index vs infant mortality
- Exports the cleaned dataset

## Findings

- Mean lead concentration is 10.05 µg/L, right at the WHO guideline of 10 µg/L; 50.4% of records exceed it
- Lead concentration has essentially no linear correlation with infant mortality (Pearson r = -0.01)
- Across all 18 numeric variables tested against infant mortality, none showed a strong correlation — the largest absolute correlation is 0.04 (nitrate level), and the healthcare access index is also close to zero (r = +0.02)
- Main result: this is a null finding — in this dataset, no single water-quality or socio-economic variable explains infant mortality on its own

Note: a few chart titles in the original notebook overstate the healthcare-access relationship; the correlation computed on the full dataset is close to zero (r = +0.02).

## Files

- `FINAL_PROJECT.ipynb` - data cleaning, EDA and correlation analysis
- `Infant_Mortality_Presentation.pptx` - presentation summary
- `water_pollution_disease.csv` - raw data
- `cleaned_water_pollution_data.csv` - cleaned data

The capstone also had a Power BI dashboard, which is not in this repo.

## How to run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook FINAL_PROJECT.ipynb
```

## Author

Siddharth Singh
- Kaggle: https://www.kaggle.com/siddharthsingh431
- LinkedIn: https://www.linkedin.com/in/siddharthsinghworkk
