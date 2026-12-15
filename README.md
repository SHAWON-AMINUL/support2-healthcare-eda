# SUPPORT2 Healthcare Exploratory Data Analysis

This project explores the SUPPORT2 healthcare dataset using Python and Jupyter. The notebook focuses on data quality and exploratory analysis, including missing values, missingness patterns, outliers, variable distributions, correlations, and comparisons by death status.

## Repository contents

- `CI7340_SUPPORT2_Data_Analysis.ipynb` — the analysis notebook. Saved cell outputs have been cleared.

The dataset is not included in this repository. The notebook expects an Excel file named `support2-1_7817868.xlsx` in the same directory as the notebook. Obtain and use the dataset only if you have the appropriate authorization. Do not commit patient-level or otherwise sensitive data.

## Requirements

- Python 3
- JupyterLab or Jupyter Notebook
- pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, pyampute, and openpyxl

Install the required packages:

```bash
python -m pip install pandas numpy matplotlib seaborn scipy statsmodels pyampute openpyxl jupyterlab
```

## Run the notebook

1. Place the authorized dataset file, `support2-1_7817868.xlsx`, next to the notebook.
2. Install the requirements above.
3. Start JupyterLab:

   ```bash
   jupyter lab
   ```

4. Open `CI7340_SUPPORT2_Data_Analysis.ipynb` and run the cells in order.

## Scope and limitations

This is an educational exploratory data analysis project. Statistical associations and descriptive findings are not evidence of causation and should not be used for clinical decision-making.
