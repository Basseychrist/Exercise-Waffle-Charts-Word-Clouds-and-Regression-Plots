# Waffle Charts, Word Clouds, and Regression Plots – Walkthrough and Rationale

This project explores three visualization techniques in Python using a cleaned dataset of immigration to Canada (1980–2013):

- Waffle charts (built from scratch and with PyWaffle)
- Word clouds (plain and mask-shaped)
- Statistical plots with Seaborn (categorical plots and regression fits)

The companion notebook is `DV0101EN-Exercise-Waffle-Charts-Word-Clouds-and-Regression-Plots-v2.ipynb`.

## What you’ll learn

- How to transform categorical proportions into a Waffle chart grid and annotate it effectively
- How to generate word clouds from natural text and from programmatically generated text
- How to create categorical plots (countplot, barplot) and regression plots (regplot) with Seaborn, including customization

## Dataset

- Source: Immigration to Canada from 1980 to 2013 (cleaned CSV provided by the course)
- Loading: The notebook downloads the CSV and loads it into a Pandas DataFrame `df_can`
- Key preparation step: `df_can.set_index('Country', inplace=True)` to make country names the index for straightforward selection and grouping
- Important columns:
  - `Total`: total immigrants from a country (across 1980–2013)
  - Year columns `1980`–`2013`: per-year counts
  - `Continent`: continent categorization used in categorical plots

## Environment and requirements

Python 3.9+ is recommended. The notebook installs/uses:

- pandas, numpy, matplotlib, seaborn
- wordcloud, Pillow
- pywaffle (optional, for the simplified waffle chart)

If you run into missing-package errors, install the packages:

```powershell
# Optional – only if you see ImportError
pip install pandas numpy matplotlib seaborn wordcloud pillow pywaffle
```

## Notebook walkthrough and reasoning

### 1) Import libraries

Why: Each library serves a focused purpose.

- pandas: load and manipulate tabular data
- numpy: numerical operations and array management
- matplotlib: base plotting library (and grid control for waffle charts)
- seaborn: high-level statistical visualization (regression lines, categorical plots)
- wordcloud: generate word clouds from text
- Pillow (PIL): image handling for masks
- pywaffle: convenient Waffle chart API (optional alternative to the manual approach)

Notable: `%matplotlib inline` renders plots within the notebook.

### 2) Fetching data

Why: Centralizes data acquisition so downstream visualizations work off a consistent DataFrame.

- `pd.read_csv(<url>)` downloads the cleaned dataset
- `set_index('Country')` enables direct selection via `df_can.loc['India']`, multi-country selection with lists, and simple grouping by index

Tip: If download fails (network/proxy issues), download the CSV manually and load it from a local path.

### 3) Waffle charts

A waffle chart shows proportions by filling a grid of tiles with counts proportional to each category’s share of the total. It is effective for intuitive, discretized comparisons.

Two approaches are demonstrated:

#### 3A) Manual waffle (from scratch)

Reasoning steps (mirrored in code):

1. Compute category proportions: `category_proportions = totals / totals.sum()`
2. Decide grid size: e.g., `width=40`, `height=10` (400 tiles)
3. Convert proportions to tile counts: `round(prop * total_tiles)`
4. Populate a 2D matrix with category IDs across columns and rows
5. Render with `plt.matshow` (colormap aligns categories to colors)
6. Prettify: minor ticks + white gridlines for tile borders; hide axis tick labels
7. Legend: ordered and colored to match tile mapping; include labels like `Category (count)`

Outcome: This builds intuition for how waffle charts work under the hood and offers full control over the layout and styling.

#### 3B) PyWaffle shortcut

Why: Reduces boilerplate; easier labeling and layout.

- `fig = plt.figure(FigureClass=Waffle, rows=..., columns=..., values=...)`
- `legend` and `cmap_name` for labels and color theme

Exercise included: Proportion of total immigrants from China vs India

- Reason: Highlight a direct comparison between two major contributors
- Data: `data_CI = df_can.loc[['China', 'India'], 'Total']`
- Visualization: 20×30 grid (600 tiles) with a legend displaying counts; title clarifies timeframe

Interpretation: The relative filled area visually conveys the magnitude difference between China and India totals.

### 4) Word clouds

Why: Provide a fast, qualitative sense of which tokens are most frequent in a text corpus via font size and prominence.

Steps:

- Load a text (example: “Alice’s Adventures in Wonderland”) using `urllib.request.urlopen(...).read().decode('utf-8')`
- Create a `WordCloud()` and `.generate(text)`
- Visualize with `plt.imshow(...); plt.axis('off')`
- Add/remove stopwords as needed for more informative clouds (e.g., remove “said”)

Mask-shaped word clouds:

- Use a mask image (NumPy array) to constrain the layout
- `WordCloud(background_color='white', max_words=2000, mask=alice_mask, stopwords=stopwords)`
- Result: themed clouds that increase visual appeal without changing frequency logic

Network note: If URL fetches fail (URLError), download the text or mask locally and load from your filesystem:

```python
# Example local fallback
with open('alice_novel.txt', 'r', encoding='utf-8') as f:
    alice_novel = f.read()
```

### 5) Generating text from the immigration data

Why: The immigration dataset is numeric; to demo word clouds from data, we synthesize a text corpus where country names are repeated in proportion to their total immigration.

Logic:

- For each one-word country name, compute `repeat_count = int(Total / grand_total * max_words)`
- Concatenate the country name that many times with spaces
- Generate a word cloud from this synthesized text

Interpretation: A qualitative visual of which countries dominate; larger country names correspond to higher totals.

### 6) Plotting with Seaborn (categorical and regression plots)

#### 6A) Categorical plots

- `countplot(x='Continent', data=df_can)` shows counts of entries per continent (i.e., number of countries per continent in the dataset), not totals

  - Reason: Quick categorical distribution of records
  - Label cleanup: Replace long names (e.g., “Latin America and the Caribbean” → “L-America”) to improve readability

- `barplot(x='Continent', y='Total', data=df_can)` (with default estimator=mean) shows the average total immigrants per country by continent
  - Reason: Summarize central tendency with CIs
  - Verification: `df_can.groupby('Continent')['Total'].mean()` to corroborate values

Tips:

- Use larger figure sizes for readability: `plt.figure(figsize=(15, 10))`
- Customize styles: `sns.set_style('whitegrid')` or `'ticks'`

#### 6B) Regression plots (time series total)

Goal: Visualize total immigration per year (1980–2013) and fit a regression line.

Steps:

1. Sum across all countries per year: `df_tot = df_can[years].sum(axis=0)`
2. Reset index and rename columns to `['year', 'total']`
3. Convert `year` to numeric for regression
4. `sns.regplot(x='year', y='total', data=df_tot)` to show the trend and fit
5. Customize: color, marker style, point size (`scatter_kws`), font scale, and styles

Interpretation: A rising trend indicates growth in total immigration to Canada over the period; outliers or curvature suggest more complex dynamics.

## Extending the analysis

- Add per-continent regression plots by summing totals per year within each continent
- Explore rolling averages to smooth year-to-year variability
- Use `statsmodels` to fit more sophisticated time-series models
- Build interactive charts (e.g., Plotly) for richer exploration

## Troubleshooting and tips

- Network errors (URLError, getaddrinfo failed):

  - Use a stable connection or set proxy env vars
  - Download remote resources (CSV, text, mask images) locally and load from disk

- WordCloud AttributeError or font issues:

  - Upgrade dependencies: `pip install --upgrade Pillow numpy`

- PyWaffle not found:

  - `pip install pywaffle` and restart the kernel if needed

- Mixed versions/missing kernels in VS Code:

  - Select the correct Python interpreter (Command Palette → Python: Select Interpreter)

- Long labels overlapping on axes:
  - Replace or abbreviate long categorical labels; rotate x-tick labels if helpful

## Project structure

- `DV0101EN-Exercise-Waffle-Charts-Word-Clouds-and-Regression-Plots-v2.ipynb` – main notebook with all analyses
- `README.md` – this documentation

## How to run

1. Open the notebook in VS Code (Jupyter extension) or Jupyter Lab
2. Select a Python environment with the listed dependencies installed
3. Run cells in order. If a package is missing, install it and re-run the cell
4. If a URL fetch fails, switch to a local file path for that resource

## Acknowledgements

- IBM Developer Skills Network – original lab scaffolding and data links
- `wordcloud` by Andreas Mueller
- `pywaffle` by Yi Li (and contributors)
- Matplotlib and Seaborn communities for foundational plotting tools
#   E x e r c i s e - W a f f l e - C h a r t s - W o r d - C l o u d s - a n d - R e g r e s s i o n - P l o t s  
 