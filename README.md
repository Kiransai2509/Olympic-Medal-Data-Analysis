# Olympic Medal Data Analysis Using Python

An exploratory data analysis (EDA) project focused on analyzing historical Olympic Games data to uncover patterns in athlete participation, medal achievements, sporting events, and performance trends across countries and genders.

## Project Overview

This project explores historical Olympic athlete and medal data using Python. It investigates how Olympic participation and medal distributions have evolved over time, identifies countries with the highest medal counts, and examines relationships between athlete characteristics and medal achievements.

The analysis combines data preprocessing, statistical exploration, feature engineering, visualization, and hypothesis testing to derive meaningful insights from Olympic history.

## Objectives

- Analyze historical Olympic participation and medal trends.
- Identify the top-performing countries based on medal counts.
- Compare Gold, Silver, and Bronze medal distributions.
- Explore athlete demographics, including age, height, weight, and gender.
- Investigate relationships between physical attributes and medal achievements.
- Compare Summer and Winter Olympic participation patterns.
- Apply statistical hypothesis testing to validate observed differences.

## Dataset

**Dataset:** Olympic Athlete Events Dataset (`athlete_events.csv`)

The dataset contains historical Olympic athlete participation records, including:

- Athlete ID and name
- Sex and age
- Height and weight
- Team and National Olympic Committee (NOC)
- Sport and event
- Olympic year and season
- Medal category

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook / Google Colab

## Project Workflow

### 1. Data Loading and Exploration
- Imported the Olympic dataset.
- Examined dataset dimensions, columns, data types, and descriptive statistics.
- Identified missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Removed duplicate records.
- Handled missing Age, Height, and Weight values using grouped median imputation.
- Replaced missing medal values with "No Medal".
- Checked the dataset after preprocessing.

### 3. Feature Engineering
Created additional features:
- **BMI:** Calculated using weight and height.
- **Medal_Won:** Binary indicator representing medal achievement.
- **Age_Group:** Categorized athletes into age groups.

### 4. Exploratory Data Analysis

Performed three levels of analysis:

**Univariate Analysis**
- Age and BMI distributions.
- Medal distribution.
- Gender distribution.
- Outlier identification.

**Bivariate Analysis**
- Height versus weight.
- Age versus medal category.
- BMI comparison by gender.
- Athlete participation trends.

**Multivariate Analysis**
- Correlation heatmap.
- Pairplots of physical attributes.
- Age distribution across sports.
- Relationships between physical characteristics and medal categories.

### 5. Statistical Analysis and Hypothesis Testing

Conducted independent two-sample t-tests:

**Test 1: Age Difference Between Medal Winners and Non-Winners**

- Null hypothesis: No significant difference in average age.
- Observed mean age of medal winners: 25.93 years.
- Observed mean age of non-winners: 25.41 years.
- Result: Statistically significant difference (p < 0.05).

**Test 2: Height Difference Between Male and Female Athletes**

- Null hypothesis: No significant difference in average height.
- Observed mean male athlete height: 178.58 cm.
- Observed mean female athlete height: 167.65 cm.
- Result: Statistically significant difference (p < 0.05).

### 6. Sampling Distribution

- Generated 1,000 random samples.
- Used a sample size of 50.
- Examined the sampling distribution of mean athlete age.
- Compared sample means with the population mean.

## Key Findings

- Medal achievements vary considerably across participating countries.
- Gold, Silver, and Bronze medal distributions reveal differences in national sporting performance.
- Athlete participation patterns have evolved across Olympic years and seasons.
- Physical characteristics such as age, height, and weight provide useful dimensions for comparative analysis.
- Statistical testing identified significant differences in average athlete age between medal winners and non-winners, and in average height between male and female athletes.
- The analysis demonstrates how exploratory data analysis and statistical methods can uncover meaningful patterns in historical sports data.

## Project Structure

```text
Olympic-Medal-Data-Analysis/
│
├── EDA_ENDTERM.ipynb
├── README.md
├── athlete_events.csv
└── .gitignore
```

*Note: The dataset should be downloaded separately and placed in the appropriate location before executing the notebook.*

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Kiransai2509/Olympic-Medal-Data-Analysis.git
```

2. Navigate to the project directory:

```bash
cd Olympic-Medal-Data-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

4. Download the Olympic athlete events dataset and make it accessible to the notebook.

5. Open `EDA_ENDTERM.ipynb` using Jupyter Notebook or Google Colab.

6. Execute the notebook cells sequentially.

## Conclusion

This project demonstrates the practical application of Python-based exploratory data analysis and statistical techniques to historical Olympic data. Through systematic preprocessing, feature engineering, visualization, and hypothesis testing, it provides insights into athlete demographics, medal distributions, and participation patterns.

The project strengthened practical skills in data manipulation, statistical reasoning, data visualization, and extracting meaningful insights from real-world datasets.

---

**Developed using Python, Pandas, NumPy, Matplotlib, Seaborn, and SciPy.**
## Visualizations

### Athlete Distributions and Medal Analysis

![Athlete distributions](visualizations/athlete_distributions_and_medal_gender.png)

### Participation and Bivariate Analysis

![Participation analysis](visualizations/athlete_participation_and_bivariate_analysis.png)

### Correlation Heatmap

![Correlation heatmap](visualizations/correlation_heatmap.png)

### Age Distribution Across Sports

![Age by sport](visualizations/age_by_top_sports.png)

### Multivariate Analysis

![Feature pairplot](visualizations/athlete_feature_pairplot.png)

### Medal Trends Over Time

![Medal trends](visualizations/medal_trends_over_time.png)

### Sampling Distribution

![Sampling distribution](visualizations/sampling_distribution_mean_age.png)
