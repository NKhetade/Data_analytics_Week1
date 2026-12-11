# Netflix Data Collection and Cleaning — Week 1

A beginner-friendly **Data Analytics Internship Project** focused on collecting, inspecting, cleaning, and preparing the Netflix Movies and TV Shows dataset for further analysis.

## 1. Project Overview

The objective of this project is to understand the fundamentals of data collection and data cleaning using Python.

The project uses a publicly available Netflix dataset containing information about movies and television shows. The dataset is inspected, cleaned, standardised, and exported for future exploratory data analysis (EDA).

### Main Objectives

- Collect a publicly available dataset.
- Understand its rows, columns, and data types.
- Identify missing values and duplicate records.
- Standardise inconsistent text values.
- Convert date and numeric columns into appropriate formats.
- Export a cleaned dataset.
- Document the cleaning process.

## 2. Dataset Information

- **Dataset:** Netflix Movies and TV Shows
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Format:** CSV
- **Input file:** `netflix_titles.csv`

The dataset contains information about Netflix titles, including:

| Column | Description |
|---|---|
| show_id | Unique title identifier |
| type | Movie or TV Show |
| title | Title name |
| director | Director information |
| cast | Cast members |
| country | Country information |
| date_added | Date added to Netflix |
| release_year | Original release year |
| rating | Content rating |
| duration | Movie duration or TV-show seasons |
| listed_in | Genres or categories |
| description | Title description |

**Note:** Confirm the actual row and column counts using the downloaded dataset. Dataset versions may differ.

## 3. Technologies Used

- Python
- pandas
- Jupyter Notebook
- CSV
- Git and GitHub

## 4. Project Structure

```text
Netflix-Data-Collection-and-Cleaning/
│
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   │
│   └── cleaned/
│       └── netflix_titles_cleaned.csv
│
├── notebooks/
│   └── Netflix_Week1_Data_Cleaning.ipynb
│
├── reports/
│   ├── Week1_Data_Cleaning.docx
│   └── cleaning_log.csv
│
├── screenshots/

└── README.md
```

## 5. Data Cleaning Process

The following operations are included in the project:

1. Load the CSV dataset using pandas.
2. Inspect the first few rows.
3. Check dataset dimensions and data types.
4. Identify missing values.
5. Detect and remove exact duplicate rows.
6. Remove unnecessary spaces from text fields.
7. Standardise selected text values.
8. Handle missing director, cast, and country values using `Unknown`.
9. Convert `date_added` into a date format.
10. Convert `release_year` into a nullable integer.
11. Export the cleaned dataset.
12. Generate a cleaning log.

Missing information is not automatically replaced with invented values. The process removes exact duplicate rows, not all records with similar titles.


## 6. Questions for Further Analysis

The cleaned dataset can be used to answer these questions:

1. Are there more movies or TV shows on Netflix?
2. Which countries contribute the largest number of titles?
3. Which genres or categories appear most frequently?
4. How has the number of titles released changed over time?
5. Which content ratings are most common?

## 7. Expected Outputs

- `netflix_titles_cleaned.csv` — cleaned dataset.
- `cleaning_log.csv` — record of cleaning operations.
- Jupyter Notebook — source code and execution results.
- Screenshots — evidence of the cleaning process.
- Internship report — project documentation.

## 8. Learning Outcomes

Through this project, I learned:

- How to collect and download a public dataset.
- How to work with CSV files using Python.
- How to use pandas DataFrames.
- How to identify missing values and duplicates.
- How to clean and standardise text data.
- How to convert date and numeric columns.
- How to export cleaned datasets.
- Why data cleaning is important before analysis.

## 9. Limitations

This dataset contains Netflix catalogue information. It does not provide actual viewing figures, revenue, watch time, or audience preferences. Therefore, the analysis can describe catalogue patterns but cannot determine which titles were watched the most.

## 10. References

- [Netflix Dataset — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- [pandas Documentation](https://pandas.pydata.org/docs/)
