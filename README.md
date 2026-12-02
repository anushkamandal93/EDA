[README (1).md](https://github.com/user-attachments/files/35753494/README.1.md)
# EDA Project: Gapminder World Development Dataset 🌍

An exploratory data analysis (EDA) of the **Gapminder** dataset, covering **population, life expectancy, and GDP per capita** for 142 countries, recorded every 5 years from 1952 to 2007.

The notebook is a hands-on learning project for the core Python data-visualization stack: NumPy, Pandas, Matplotlib and Seaborn.

## Dataset

- **Source:** [Plotly datasets repository](https://github.com/plotly/datasets) — `gapminderDataFiveYear.csv`
- **Loaded from:** `https://raw.githubusercontent.com/plotly/datasets/master/gapminderDataFiveYear.csv`
- **Not a built-in Seaborn dataset** — it is downloaded at runtime with `pandas.read_csv()`, so an internet connection is required.

| Column      | Description                          |
|-------------|--------------------------------------|
| `country`   | Country name                         |
| `year`      | Year of record (1952–2007, every 5 years) |
| `pop`       | Population                           |
| `continent` | Continent                            |
| `lifeExp`   | Life expectancy (years)              |
| `gdpPercap` | GDP per capita ($)                   |

## Libraries Used

- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`

Install with:

```bash
pip install numpy pandas matplotlib seaborn
```

## How to Run

1. Open `EDA_Gapminder.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or [Google Colab](https://colab.research.google.com/).
2. Make sure you have an internet connection (the CSV is fetched from GitHub).
3. Run all cells from top to bottom.

## Notebook Roadmap

1. Import libraries
2. Download & load the dataset
3. Basic exploration (life expectancy gain per continent, 1952 → 2007)
4. Missing values check
5. Filter to the latest year (2007) for country-level comparison
6. Univariate analysis — numeric (histogram + KDE)
7. Univariate analysis — categorical (count plot)
8. Bivariate analysis — scatter plot
9. Bivariate analysis — joint plot
10. Categorical vs numeric — bar, box and violin plots
11. Multivariate analysis — pair plot
12. Correlation heatmap
13. Trend over time — line plots
14. Conclusions & exercises

## Visualizations Included

- **Bubble scatter plot:** GDP per capita vs life expectancy (1952), sized by population and colored by continent (log-scaled x-axis)
- **Violin plot:** GDP per capita distribution by continent (2007, log scale)
- **Hexbin joint plot:** GDP per capita vs population (2007)
- **Line plot:** life expectancy trend for selected countries (India, Brazil, Japan, Germany, South Africa)
- **Box plot:** life expectancy by continent (2007)
- **Correlation heatmap** of `pop`, `lifeExp`, `gdpPercap` (2007)
- **Line plot:** GDP per capita growth of the top 3 economies (log scale)
- **Bar plot:** average GDP per capita by continent (2007)
- **Line plot:** global population growth (1952–2007)

## Key Findings

1. **GDP per capita and life expectancy are positively related** (correlation ≈ 0.68 in 2007) — richer countries tend to live longer, though the relationship flattens at higher income levels.
2. **Africa** has the lowest average life expectancy in 2007, while **Oceania and Europe** are the highest.
3. **Asia gained the most life expectancy** between 1952 and 2007 (≈ +24.4 years, ≈ +52.7%), followed by the Americas and Africa.
4. Global average life expectancy was highest in **2007** (≈ 67.01 years).
5. **Population size** shows almost no correlation with life expectancy or GDP per capita.
6. Top GDP per capita in 2007: Norway, Kuwait, Singapore, United States, Ireland.

## Exercises

1. Filter to `year == 1952` and repeat the scatter plot — how different does the world look?
2. Make a violin plot of `gdpPercap` by continent using `plt.yscale("log")`.
3. Use `groupby("continent")["lifeExp"].mean()` to find which continent improved most from 1952 to 2007.
4. Create a joint plot of `gdpPercap` vs `pop` with `kind="hex"`.
5. Pick your own 5 countries and redraw the life expectancy line plot.

## Project Structure

```
.
├── EDA_Gapminder.ipynb   # Main analysis notebook
└── README.md             # This file
```

## Credits

- Data: [Gapminder](https://www.gapminder.org/), distributed via the [Plotly datasets repo](https://github.com/plotly/datasets).
