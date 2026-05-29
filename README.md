# 📺 Netflix Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-purple)

---

# 📌 Project Overview

This project was completed as part of the CodeAlpha Data Analytics Internship.

The objective of this project is to perform Exploratory Data Analysis (EDA) on Netflix's content catalog and uncover meaningful insights related to content distribution, production trends, genre popularity, and country-wise contributions.

The analysis follows a structured data analytics workflow involving data understanding, cleaning, visualization, hypothesis testing, anomaly detection, and business insight generation.

---

# 🎯 Business Problem

Netflix hosts thousands of Movies and TV Shows across different countries and genres.

Understanding content trends can help answer important business questions such as:

- What type of content dominates Netflix?
- Which countries contribute the most content?
- How has content production evolved over time?
- What genres are most popular?
- Are there noticeable trends or anomalies in content releases?

---

# ❓ Analytical Questions

1. Does Netflix contain more Movies or TV Shows?
2. Which countries contribute the most content?
3. How has Netflix's content library grown over time?
4. What are the most common genres on Netflix?
5. Are there any unusual trends or anomalies?
6. Is Netflix primarily focused on Movies?
7. What data quality issues exist in the dataset?

---

# 📂 Dataset Information

Dataset: Netflix Titles Dataset

Features analyzed:

- show_id
- type
- title
- director
- cast
- country
- date_added
- release_year
- rating
- duration
- listed_in

---

# ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# 🔄 Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Visualization
6. Hypothesis Testing
7. Anomaly Detection
8. Business Insights

---

# 📊 Visualizations

## Movies vs TV Shows

![Movies vs TV Shows](visuals/movies_vs_tvshows.png)

## Top Content Producing Countries

![Top Countries](visuals/top_countries.png)

## Content Release Trend

![Release Trend](visuals/release_trend.png)

## Top Genres

![Top Genres](visuals/top_genres.png)

---

# 🔍 Key Findings

## 🎬 Movies vs TV Shows

Netflix has significantly more Movies than TV Shows, indicating that the platform primarily focuses on movie-based entertainment content. Movies account for approximately 69.6% of the total catalog, while TV Shows represent 30.4%.

---

## 🌍 Top Content Producing Countries

The United States is the highest contributor of Netflix content, followed by India and the United Kingdom. This demonstrates Netflix's strong international presence and its strategy of sourcing content from multiple regions worldwide.

---

## 📈 Content Release Trend

Netflix content releases increased rapidly after 2015 and reached their highest levels between 2018 and 2020. This period reflects Netflix's aggressive global expansion strategy and increased investment in original and licensed content.

---

## 🎭 Genre Analysis

International Movies and Dramas are among the most common genres on Netflix. This suggests that Netflix prioritizes globally diverse content and focuses on genres with broad audience appeal.

---

# 📈 Hypothesis Testing

## Hypothesis

Netflix primarily focuses on Movies rather than TV Shows.

## Result

The analysis supports this hypothesis.

Approximately 69.6% of Netflix content consists of Movies, while only 30.4% consists of TV Shows.

## Conclusion

✅ Hypothesis Supported

Netflix's content strategy is predominantly movie-focused.

---

# 🚨 Anomaly Detection

The highest amount of Netflix content was released in 2018, followed by 2017 and 2019.

This unusual concentration of releases indicates a period of accelerated content acquisition and production.

The findings suggest that Netflix underwent substantial growth between 2016 and 2020 through increased investment in original programming and international content expansion.

---

# ✅ Final Conclusion

Netflix maintains a predominantly movie-focused content strategy, with Movies accounting for nearly 70% of its catalog.

The platform's content ecosystem is heavily influenced by contributions from the United States, India, and the United Kingdom, highlighting its global reach.

The analysis revealed a significant surge in content releases between 2016 and 2020, peaking in 2018, which reflects Netflix's rapid expansion and investment in original productions.

Additionally, International Movies and Dramas emerged as the most prominent genres, demonstrating Netflix's emphasis on globally diverse and widely appealing entertainment.

Data quality assessment also identified missing values in several fields, emphasizing the importance of preprocessing before conducting advanced analytics or predictive modeling.

Overall, this project successfully demonstrates the application of Exploratory Data Analysis (EDA) techniques to uncover meaningful business insights from real-world streaming platform data.

---

# 📁 Project Structure

```text
CodeAlpha_EDA_NetflixAnalysis/
│
├── data/
│   └── netflix_titles.csv
│
├── notebook/
│   └── netflix_eda.ipynb
│
├── visuals/
│   ├── movies_vs_tvshows.png
│   ├── top_countries.png
│   ├── release_trend.png
│   └── top_genres.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---
