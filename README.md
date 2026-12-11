# Video Games Sales Exploratory Data Analysis

Exploratory data analysis and visualization notebook (`VideoGamesProject.ipynb`) analyzing **5,909** video game sales records (`VideoGamesSales.csv`) across platforms, genres, regions, and release years (`2010–2017`) using **Python**, **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-EDA%20%26%20Cleaning-150458?logo=pandas&logoColor=white)
![Tests](https://img.shields.io/badge/Automated%20Tests-None-9CA3AF)

---

## Dataset & Cleaning Steps (`VideoGamesProject.ipynb`)

- **Dataset (`VideoGamesSales.csv`):** `5,909` rows × `15` columns (`Rank`, `Name`, `Platform`, `Year`, `Month`, `Genre`, `Publisher`, `Country`, `City`, `State`, `Region`, `NA_Sales`, `Global_Sales`, `NA_Profit`, `Global_Profit`) spanning `2010–2017`, `12` genres, and `26` platforms.
- **Cleaning & Standardization Implemented:**
  1. Removes `16` exact duplicate rows via `drop_duplicates()`.
  2. Imputes missing `Region` values (`27` rows) with `'North'`.
  3. Strips currency `$` prefixes from `NA_Sales`, coerces to numeric, and standardizes `Country` naming (`'USA'` → `'United States'`, `.str.title()`).
  4. Renames sales and profit columns (`NA_Sales` → `National Sales`, `Global_Sales` → `Global Sales`, `NA_Profit` → `National Profit`, `Global_Profit` → `Global Profit`).
  5. Caps `National Sales` outliers at the 95th percentile using `np.where(...)`.

---

## Implemented Visualizations

1. **Regional & Country Sales Bar Plot:** `sns.barplot` comparing summed `National Sales` across `Region` and `Country`.
2. **Genre & Country Distribution Box Plot:** `sns.boxplot` of `National Sales` grouped by `Country` and `Genre` (`showmeans=True`).
3. **National vs. Global Share Pie Charts:** Side-by-side `matplotlib` pie charts comparing `National Sales` and `Global Sales` split by `Country`.
4. **Yearly Sales Plot:** `plt.plot` rendering `National Sales` and `Global Sales` series against `Year`.

---

## Project Structure

```text
VideoGamesSalesAnalysis/
├── VideoGamesProject.ipynb    # 7-cell cleaning & visualization notebook
├── VideoGamesSales.csv        # 5,909-row sales dataset
└── README.md
```

---

## Running Locally

```bash
git clone https://github.com/ramritheesh/VideoGamesSalesAnalysis.git
cd VideoGamesSalesAnalysis

python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn jupyter
```

Before running all cells, update Cell 1 in `VideoGamesProject.ipynb` from `'D:/Jupyter/VideoGamesSales.csv'` to `'VideoGamesSales.csv'`, then launch Jupyter:

```bash
jupyter notebook VideoGamesProject.ipynb
```

---

## Limitations & Notes

- **Hardcoded Local CSV Path:** Cell 1 loads `'D:/Jupyter/VideoGamesSales.csv'`, which must be switched to `'VideoGamesSales.csv'` for cross-platform execution.
- **Saved Cell Outputs vs. Committed CSV:** Cached cell outputs inside `VideoGamesProject.ipynb` reflect an earlier local CSV state (where `Rank 2` showed `1140.0` `National Sales`), whereas the committed `VideoGamesSales.csv` begins with `Wii Sports` (`NA_Sales $41.49`, `Global_Sales 82.74`). Re-running all cells regenerates outputs directly against `VideoGamesSales.csv`.
- **Line Chart Granularity & Tooling:** Cell 5 plots row-level sales directly against `Year` without prior `.groupby('Year').sum()` aggregation; no `requirements.txt`, automated tests, CI workflows, or `LICENSE` file are present.

---

## Author

**Ram Ritheesh**
- GitHub: [github.com/ramritheesh](https://github.com/ramritheesh)
- LinkedIn: [linkedin.com/in/k-v-ram-ritheesh](https://www.linkedin.com/in/k-v-ram-ritheesh/)
