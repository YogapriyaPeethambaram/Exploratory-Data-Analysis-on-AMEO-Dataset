# Exploratory Data Analysis: AMEO Employment Outcomes

An analysis of the Aspiring Minds Employment Outcome (AMEO) dataset of engineering graduates, looking at salary and the factors related to it.

## Data

3,998 records and 39 columns, including salary, job title, location, academic scores and cognitive, technical and personality scores.

## What the analysis covers

- Data cleaning: date conversion, data types, an `Age` column and invalid job titles
- Univariate analysis: distributions, count plots and box plots for outliers
- Bivariate analysis: salary against gender, age and college GPA
- Chi-square test of gender against specialization

## Key result

Gender and specialization are associated (chi-square = 104.47, 45 degrees of freedom, p ≈ 1.25e-06). Many specializations have very few students, so treat this result as approximate.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy

## Files

- `Exploratory Data Analysis on AMEO Dataset.ipynb`: the analysis
- `data.csv`: the dataset
- `Exploratory Data Analysis on AMEO Dataset - Report.pdf`: the report
