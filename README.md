# 🥪 Subway Menu Nutrition Analysis — Exploratory Data Analysis

A comprehensive data analysis of Subway's full restaurant menu, exploring nutritional patterns, calorie risks, protein efficiency, sodium dangers, and key correlations — with actionable insights for healthier menu choices.

---

## 📌 Project Overview

| Detail | Info |
|---|---|
| **Dataset** | Subway Restaurant Nutrition Data (Kaggle) |
| **Items Analysed** | 135 menu items across 12 categories |
| **Tools** | Python, Pandas, Matplotlib, Seaborn, NumPy |
| **Notebook** | Jupyter Notebook (`.ipynb`) |

---

## 📊 Key Findings

| Metric | Value |
|---|---|
| Average Calories (all items) | **290 cal** |
| Highest Calorie Item | Chicken & Bacon Ranch Melt (**1,590 cal**) |
| Items Exceeding 600 cal (WHO limit) | **15 items (11.1%)** |
| Most Protein-Efficient Item | Parmesan Cheese (**20.0% score**) |
| Items > 1,150mg Sodium (single meal) | **34 items** |
| Items > 2,300mg Sodium (full day FDA limit!) | **7 items** |
| Highest Sodium Item | Chicken & Bacon Ranch Melt (**3,930mg**) |
| Strongest Calorie Predictor | Total Fat (**r = 0.92**) |

> 💡 **Insight:** Reducing fat content has the biggest impact on creating a lighter menu.

---

## 📈 Charts & Visualisations

The analysis produces **6 publication-ready charts**:

| # | Chart | Description |
|---|---|---|
| 1 | Average Calories by Category | Horizontal bar chart with WHO 600-cal reference line |
| 2 | Top 10 Highest Calorie Items | Flagged items exceeding safe thresholds |
| 3 | Protein Efficiency Score | Best protein-per-calorie items for health-conscious customers |
| 4 | Sodium Distribution | Histogram with FDA daily limit markers |
| 5 | Fat vs Calories Scatter | Regression plot showing strong linear correlation |
| 6 | Nutritional Correlation Heatmap | Full correlation matrix of all nutrients |

### Sample Charts

<p align="center">
  <img src="subway_eda/charts_light_theme/chart1_avg_calories_by_category.png" width="48%" />
  <img src="subway_eda/charts_light_theme/chart2_top10_highest_calorie.png" width="48%" />
</p>
<p align="center">
  <img src="subway_eda/charts_light_theme/chart5_fat_vs_calories.png" width="48%" />
  <img src="subway_eda/charts_light_theme/chart6_nutritional_heatmap.png" width="48%" />
</p>

---

## 🗂️ Project Structure

```
subway-nutrition-eda/
├── data/
│   └── subway.csv                  # Raw dataset (135 items × 17 columns)
├── subway_eda/
│   ├── subway_eda.ipynb            # Main analysis notebook (light theme)
│   ├── subway_eda_darktheme.ipynb  # Dark theme version
│   ├── charts_light_theme/         # All 6 charts (light background)
│   │   ├── chart1_avg_calories_by_category.png
│   │   ├── chart2_top10_highest_calorie.png
│   │   ├── chart3_protein_efficiency.png
│   │   ├── chart4_sodium_distribution.png
│   │   ├── chart5_fat_vs_calories.png
│   │   └── chart6_nutritional_heatmap.png
│   └── charts_dark_theme/          # All 6 charts (dark background)
│       ├── chart1_avg_calories_by_category.png
│       ├── chart2_top10_highest_calorie.png
│       ├── chart3_protein_efficiency.png
│       ├── chart4_sodium_distribution.png
│       ├── chart5_fat_vs_calories.png
│       └── chart6_nutritional_heatmap.png
└── README.md
```

---

## 🚀 How to Run

### Prerequisites
```bash
pip install jupyter pandas matplotlib seaborn numpy
```

### Run the Notebook
```bash
# Clone the repository
git clone https://github.com/ayush7AM/subway-nutrition-eda.git
cd subway-nutrition-eda

# Launch Jupyter
jupyter notebook subway_eda/subway_eda.ipynb
```

Or open the `.ipynb` file directly in **VS Code** (with the Jupyter extension).

---

## 📋 Analysis Sections

1. **Imports & Setup** — Load libraries and configure plot styles
2. **Load & Explore Data** — Inspect dataset shape, types, and categories
3. **Data Cleaning** — Handle missing values, rename columns, verify dtypes
4. **Calorie Analysis** — Average calories by category + Top 10 highest items
5. **Nutritional Value Analysis** — Protein efficiency scoring
6. **Sodium Risk Analysis** — Flag items exceeding FDA daily limits
7. **Correlation Analysis** — Fat vs Calories scatter + full heatmap
8. **Summary Report** — Final business insights

---

## 🛠️ Tech Stack

- **Python 3.13**
- **Pandas** — Data manipulation & analysis
- **Matplotlib** — Core plotting library
- **Seaborn** — Statistical data visualisation
- **NumPy** — Numerical computing
- **Jupyter Notebook** — Interactive analysis environment

---

## 📄 License

This project is for educational and portfolio purposes. Dataset sourced from [Kaggle](https://www.kaggle.com/).

---

## 👤 Author

**Ayush**

---
