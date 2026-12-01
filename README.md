# 📊 Data Exploration & Visualization

This repository contains a Jupyter Notebook mini project using a trends dataset. The notebook focuses on loading, inspecting, and exploring data with pandas.

## Repository files

| File | Purpose |
|---|---|
| `Mini Project 3.ipynb` | Notebook for dataset inspection and exploratory analysis |
| `DV.xlsx` | Excel workbook included in the repository |

## Work demonstrated in the notebook

- Load tabular data with pandas
- Preview records with `head()` and `tail()`
- Inspect dataset structure and data types
- Check missing values and duplicate records
- Review unique-value counts
- Generate descriptive statistics

## Dataset observations in the saved notebook

- The loaded dataset contains **26,955 rows and 5 columns**.
- The columns shown are `location`, `year`, `category`, `rank`, and `query`.
- The saved output reports no missing values in these five columns.
- The notebook includes a duplicate-removal step.

These are observations from saved notebook outputs; rerun the notebook to reproduce them.

## Input-file setup: action required

The notebook currently loads a file named `trends.csv`, but the repository contains `DV.xlsx` instead. The required `trends.csv` file is not currently present.

Before running the notebook, either add the intended `trends.csv` file, or update the loading cell to read the correct Excel workbook. Confirm the workbook's sheet name and columns first.

## How to run

1. Clone or download this repository.
2. Open `Mini Project 3.ipynb` in Jupyter Notebook or Google Colab.
3. Place the required input file in the notebook's working directory.
4. Install dependencies if needed:

```bash
pip install pandas numpy openpyxl
```

5. Run the notebook cells in order.

## Suggested next improvements

- Add and document the correct source dataset.
- Add year-wise and category-wise charts.
- Include short insights below each chart.
- Save representative chart outputs in an `assets/` folder.

## Author

**Siva** — [GitHub profile](https://github.com/Siva4266)

*Explore • Analyze • Visualize • Improve*
