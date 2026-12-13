# PakHealth Atlas: Healthcare Access & Disease Burden Analysis (2015–2024)

## Project Overview

PakHealth Atlas is a data analytics project focused on exploring healthcare infrastructure, disease burden, and public health outcomes across Pakistan from 2015 to 2024.

The project analyzes district-level health indicators to identify regional inequalities, examine relationships between healthcare investment and health outcomes, and understand disease and mortality trends over time.

Using Python, statistical analysis, and data visualization, the project transforms healthcare data into meaningful insights that can support better understanding of public health challenges and resource allocation.

**Important:** The dataset used in this project is synthetic and was generated for portfolio and analytical demonstration purposes. It does not represent official Pakistani healthcare statistics and should not be used for real-world policy decisions.

## Project Objectives

- Analyze healthcare infrastructure across districts and provinces.
- Examine dengue, tuberculosis (TB), hepatitis, and diabetes indicators.
- Investigate infant and maternal mortality patterns.
- Compare healthcare outcomes between urban and rural areas.
- Explore relationships between healthcare spending, vaccination coverage, and mortality.
- Identify geographical differences in disease burden.
- Analyze disease seasonality and long-term trends.
- Develop data-driven insights through statistical analysis.

## Technology Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Interactive Visualization | Plotly |
| Development Environment | Jupyter Notebook |
| Version Control | Git and GitHub |

## Project Workflow

### 1. Data Understanding

- Inspected dataset structure, dimensions, and data types.
- Examined descriptive statistics.
- Identified numerical and categorical variables.
- Reviewed missing-value patterns.

### 2. Data Cleaning

- Removed duplicate records.
- Standardized district names.
- Identified and handled missing values.
- Corrected invalid literacy-rate values.
- Investigated and corrected extreme diabetes-prevalence values.
- Optimized data types for analysis.

### 3. Feature Engineering

Created additional indicators to make comparisons between districts more meaningful.

Key engineered features include:

- Infant Mortality Rate per 1,000 live births.
- Maternal Mortality Ratio per 100,000 live births.
- Dengue Incidence per 100,000 population.
- TB Incidence per 100,000 population.
- Hepatitis Incidence per 100,000 population.
- Disease Burden Index.
- Healthcare Capacity Index.

### 4. Exploratory Data Analysis

Performed multiple types of analysis:

- Distribution analysis.
- Outlier detection.
- Provincial and urban-rural comparisons.
- Relationship analysis.
- Correlation analysis.
- Time-series analysis.
- Geographical analysis.
- Disease composition analysis.

Visualizations include histograms, box plots, violin plots, scatter plots, heatmaps, line charts, area charts, bar charts, treemaps, and sunburst charts.

### 5. Statistical Analysis

Applied statistical techniques to investigate health indicators and relationships.

- Descriptive statistics.
- Z-score-based outlier detection.
- Pearson correlation.
- Covariance analysis.
- Confidence intervals.
- Welch's independent t-test.

The analysis uses infant mortality rate as its primary outcome variable for several statistical comparisons.

### 6. Business and Analytical Questions

Developed 52 analytical questions covering different public health themes, including:

- Disease burden and district rankings.
- Healthcare spending and mortality.
- Vaccination coverage.
- Healthcare infrastructure.
- Urban-rural inequalities.
- Provincial comparisons.
- Disease and mortality trends.

### 7. KPI Analysis

Developed a KPI snapshot covering:

- Total district-month observations.
- Total dengue cases.
- Total TB cases.
- Total hepatitis cases.
- Total infant deaths.
- Average infant mortality rate.
- Average maternal mortality ratio.
- Average vaccination coverage.
- Average healthcare spending per capita.

## Key Findings

The notebook highlights several important patterns:

1. **Geographical Inequality:** Disease and mortality burdens are concentrated in particular districts, especially areas with comparatively limited healthcare capacity.

2. **Urban-Rural Differences:** Urban and rural areas show substantial differences in healthcare spending, infrastructure, and mortality outcomes. The notebook uses Welch's t-test to examine the statistical significance of the infant mortality gap.

3. **Healthcare Infrastructure:** Vaccination coverage and healthcare capacity indicators show strong associations with health outcomes in the analyzed dataset.

4. **Disease Seasonality:** Dengue cases display recurring seasonal increases, particularly between August and November.

5. **Provincial Disease Patterns:** Dengue contributes substantially to the disease burden in Punjab and Sindh, while TB and hepatitis represent important parts of the disease mix in Balochistan and KPK.

6. **Mortality Trends:** The analysis indicates a gradual improvement in national infant mortality indicators over the 2015–2024 period.

These findings describe patterns in the synthetic dataset and should not be interpreted as verified public health conditions in Pakistan.

## Repository Structure

```text
PakHealth-Atlas/
│
├── data/
│   ├── pak_health_raw.csv
│   └── pak_health_clean.csv
│
├── notebooks/
│   └── pak_health_analysis.ipynb
│
├── README.md
└── requirements.txt
```

The structure above is a suggested organization for the project. Adjust the paths and filenames to match your actual repository.

## Installation and Usage

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd PakHealth-Atlas
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scipy plotly jupyter
```

### 4. Add the Dataset

Place the original dataset in the project directory using the expected filename:

```text
pak_health_raw.csv
```

The notebook reads the dataset using:

```python
df = pd.read_csv('pak_health_raw.csv')
```

If the dataset is not included in GitHub, provide a download link in this README and instruct users to place it in the correct location.

### 5. Run the Notebook

```bash
jupyter notebook
```

Open `pak_health_analysis.ipynb` and execute the notebook cells in order.

## Limitations

- The dataset is synthetic and does not represent official healthcare statistics.
- District-level aggregation may hide inequalities within individual districts.
- Correlation does not establish causation.
- Additional factors such as geographical accessibility, security conditions, and administrative capacity are not fully modeled.

## Future Improvements

- Integrate verified public healthcare datasets.
- Extend analysis to tehsil and union-council levels.
- Incorporate geographical and accessibility indicators.
- Develop causal analysis around real healthcare interventions.
- Build an interactive public health dashboard.
- Explore predictive models for disease burden and healthcare outcomes.

## Author

**Muhammad Naveed Ahmad**

Data Analyst | Data Scientist | Aspiring AI Engineer

BS Mathematics with Data Science

---

This project demonstrates practical skills in data cleaning, feature engineering, exploratory data analysis, statistical testing, data visualization, and analytical problem-solving using Python.
