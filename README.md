# Demographic Data Analyzer

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![freeCodeCamp](https://img.shields.io/badge/freeCodeCamp-Data%20Analysis%20with%20Python-0A0A23?style=flat-square&logo=freecodecamp&logoColor=white) ![License](https://img.shields.io/github/license/PL0e/Demographic-Data-Analyzer?style=flat-square)

Analyzes 1994 U.S. Census demographic data with **pandas** to answer questions such as:

- How many people of each race are in the dataset, and what is the average age of men?
- What percentage of people have a Bachelor's degree?
- What percentage of people with and without advanced education (Bachelors, Masters, Doctorate) earn more than 50K?
- What is the minimum number of hours worked per week, and what percentage of those workers earn more than 50K?
- Which country has the highest share of people earning more than 50K, and what is the most popular occupation for high earners in India?

Built for the freeCodeCamp *Data Analysis with Python* certification.

## Run

```bash
pip install pandas
python scripts/demographic_data_analyzer.py
```

The main logic is in `calculate_demographic_data()` in `scripts/demographic_data_analyzer.py`.
