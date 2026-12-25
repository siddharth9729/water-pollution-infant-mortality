# Global Water Pollution and Infant Mortality Analysis

Exploratory analysis of water quality and public health data across 3,000 global regions. The project looks at whether lead contamination in water is the main driver of infant mortality, or whether socio-economic factors like healthcare access matter more.

## Data

- `water_pollution_disease.csv` - raw dataset with water quality indicators and public health outcomes for 3,000 regions
- `cleaned_water_pollution_data.csv` - cleaned dataset saved by the notebook

## What the notebook does

- Cleans the data: standardizes inconsistent column names and handles missing values in water treatment fields
- Plots the distribution of lead concentration, lead concentration vs infant mortality, and a correlation heatmap of the numeric columns
- Compares lead concentration and infant mortality by year, and healthcare access index vs infant mortality
- Exports the cleaned dataset

## Findings

- Most regions exceed the WHO safe limit of 10 µg/L for lead in water
- Lead concentration has near-zero correlation with infant mortality
- Healthcare Access Index has a strong inverse correlation with infant mortality
- In the regions studied, healthcare access is a stronger predictor of infant survival than lead levels in water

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
