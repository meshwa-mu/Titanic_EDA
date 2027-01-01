

# Titanic Dataset – Exploratory Data Analysis (EDA)

## About the Project

This project explores the Titanic passenger dataset to identify patterns and relationships affecting passenger survival.

Developed as part of the **Syntecxhub Data Science Internship – Project 1**.

## Project Objectives

- Load and inspect the Titanic dataset.
- Identify and handle missing values.
- Analyze survival rates by gender, passenger class and age groups.
- Explore passenger fares and family sizes.
- Create meaningful visualizations.
- Generate insights from the analysis.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Information

- Total records: 891
- Original features: 15
- Source: [Titanic Dataset – Seaborn GitHub Repository](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv)

## Data Preprocessing

- Filled missing age values using median imputation.
- Filled missing embarkation values using mode imputation.
- Removed the deck column due to extensive missing data.
- Checked for duplicate records.
- Created additional features such as age groups and family size.

## Exploratory Data Analysis

The project includes:

1. Overall passenger survival analysis.
2. Survival comparison by gender.
3. Survival comparison by passenger class.
4. Age distribution analysis.
5. Boxplot and violin plot analysis.
6. Survival heatmap.
7. Ticket fare distribution.
8. Family-size analysis.
9. Correlation analysis.

## Key Findings

- Overall passenger survival rate was approximately 38.38%.
- Female passengers had a higher survival rate than male passengers.
- First-class passengers had a higher survival rate than third-class passengers.
- Survival patterns varied across passenger age groups.
- Ticket fares and family sizes showed interesting patterns for further analysis.

## Project Structure

```text
Syntecxhub_Titanic_EDA/
│
├── Titanic_EDA_Syntecxhub.ipynb
├── titanic_cleaned.csv
├── Titanic_EDA_Report.txt
├── README.md
│
└── Titanic_EDA_Charts/
    ├── survival_gender.png
    ├── survival_class.png
    ├── age_distribution.png
    ├── age_boxplot.png
    └── survival_heatmap.png
```

## Conclusion

This project demonstrates the application of Exploratory Data Analysis using Python. It highlights how data cleaning, statistical analysis and visualization can help discover meaningful patterns in real-world datasets.

## Internship

**Organization:** Syntecxhub  
**Domain:** Data Science  
**Project:** Titanic Dataset EDA

