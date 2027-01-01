# Analyzing the World Happiness (2015-2018) 📊🌍

An end-to-end Data Science project that explores the World Happiness Report datasets from 2015 to 2018. The goal is to investigate and extract the primary socio-economic factors driving national happiness levels across ~600 global records using Python.

---

## 📌 Key Questions Addressed
1. What macroeconomic and social factors most strongly influence a country's happiness?
2. How do global happiness scores evolve and fluctuate over the years?
3. Is there a statistically significant happiness gap between Arab and European nations?

---

## 🛠️ Data Science Pipeline Breakdown

### 1. Data Loading & Harmonization
* **Source:** World Happiness Report datasets from Kaggle.
* **Challenge:** Overcoming inconsistent column names across different years and handling missing values.
* **Solution:** Consolidated individual CSV files (`2015.csv` to `2018.csv`), standardized schemas, engineered a tracking `Year` column, and merged them into a unified Pandas DataFrame.

### 2. Data Cleaning & Preprocessing
* **Missing Values:** Imputed missing values in critical fields like `Perceptions of corruption` using column mean values.
* **Outliers:** Detected and capped extreme value outliers in the happiness `Score` using the Interquartile Range (IQR) method.
* **Scaling:** Manually implemented **Min-Max Scaling** to normalize numeric metrics for unbiased statistical analysis.

### 3. Exploratory Data Analysis (EDA) & Visualization
Generated insightful data visualizations utilizing `matplotlib` and `seaborn`:
* **Distribution Histograms:** Evaluated the overall distribution of happiness scores.
* **Scatter Plots:** Explored the strong positive linear relationship between GDP per Capita and Happiness.
* **Correlation Heatmaps:** Highlighted that GDP, social support, and healthy life expectancy are the strongest drivers of global well-being.
* **Statistical Hypothesis Testing:** Conducted a manual **t-test** which statistically confirmed a significant happiness gap between European countries ($\text{avg} \approx 0.8$) and Arab countries ($\text{avg} \approx 0.5$).

### 4. Feature Engineering
* Developed a custom **"Happiness Composite"** metric by evaluating and averaging three distinct dimensions: GDP per capita, Social support, and Freedom to make life choices.

### 5. Statistical Modeling (Built from Scratch)
* Coded **Linear Regression Models** manually using **NumPy** to predict national happiness scores.
* Compared a baseline GDP model against the engineered *Happiness Composite Model*, where the composite model yielded higher $R^2$ accuracy and a lower RMSE.

### 6. Classification
* Categorized countries into defined structural tiers based on normalized scores: **Happy** ($\ge 0.6$), **Medium** ($\ge 0.4$), and **Not Happy** ($< 0.4$).

---

## 💡 Key Insights
* Economic prosperity (GDP) and strong social support systems are the primary foundations of national happiness.
* While European nations dominate the top tiers, interesting exceptions occur where lower-income countries show high happiness levels, indicating that social cohesion can sometimes balance economic constraints.

---

## 📄 Project Context & Outputs
* **Institution:** University College of Applied Sciences (UCAS)
* **Course:** Programming Language for Data Science Lab
* **Instructor:** Eng. Abd Elkarim Abu Samra
* **Developer:** Amal Ahmed Abu Elba
* **Cleaned Dataset Output:** Saved as `Happiness_Combined_Cleaned.csv`
* **Project Report:** Full analysis available in [`programming language(lab)-Report.pdf`](./programming%20language\(lab\)-Report.pdf)

## Visualizations

### Correlation heatmap

GDP per capita shows the strongest correlation with happiness score, at about 0.79.

![Correlation heatmap](docs/images/correlation-heatmap.jpg)

### GDP per capita vs happiness

![GDP per capita vs happiness score](docs/images/gdp-vs-happiness.png)

### Economic Happiness Index regression

The composite index model reached an R² of about 0.72, up from about 0.59 for GDP alone.

![Economic Happiness Index regression](docs/images/economic-index-regression.jpg)

## Key results

- Combined about 600 country-year records from 2015 to 2018.
- GDP per capita showed a strong positive correlation with happiness, about 0.79.
- A composite model improved regression R² from about 0.59 to about 0.72 compared with the baseline.

## How to run

Open the project notebook in Jupyter Notebook or Google Colab and run the cells in order. Required libraries: pandas, NumPy, matplotlib, and seaborn.
