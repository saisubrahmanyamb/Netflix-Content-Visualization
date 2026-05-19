# Netflix Content Visualization Dashboard

## Internship Details

- **Internship Domain:** Data Science  
- **Project Title:** Netflix Content Visualization Dashboard  
- **Intern ID:** CITS801  

---

# Project Overview

This project focuses on analyzing and visualizing Netflix content data using Python and Power BI. The project includes data preprocessing, exploratory data analysis (EDA), visualization generation, and dashboard creation.

The dashboard provides meaningful insights into:
- Movies vs TV Shows distribution
- Netflix content growth over years
- Top genres available on Netflix
- Top countries producing Netflix content
- Content rating distribution

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI
- VS Code

---

# Dataset Information

Dataset used:

```plaintext
netflix_titles.csv
```

## Dataset Columns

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
- description

---

# Project Structure

```plaintext
Netflix-Content-Visualization/
│
├── data/
│   └── netflix_titles.csv
│
├── images/
│   ├── content_growth.png
│   ├── movies_vs_tvshows.png
│   ├── ratings_distribution_fixed.png
│   ├── top_countries.png
│   └── top_genres.png
│
├── notebook/
│   └── netflix_analysis.ipynb
│
├── DashBoard_ScreenShot.png
├── netflix_Dashboard.pbix
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Data Cleaning & Transformation

The following preprocessing steps were performed:

- Removed error rows
- Handled missing values
- Fixed datatype mismatches
- Cleaned country and genre columns
- Converted date formats
- Created `Year_Added` column
- Split genres into rows for better analysis
- Removed invalid records causing loading errors in Power BI

---

# Exploratory Data Analysis (EDA)

The following analysis was performed:

- Movies vs TV Shows comparison
- Content growth analysis over years
- Country-wise content production analysis
- Genre distribution analysis
- Ratings distribution analysis

---

# Visualizations

## Movies vs TV Shows

![Movies vs TV Shows](images/movies_vs_tvshows.png)

Shows that Movies dominate Netflix content compared to TV Shows.

---

## Netflix Content Growth Over Years

![Content Growth](images/content_growth.png)

Displays rapid growth in Netflix content after 2015, peaking around 2019.

---

## Ratings Distribution

![Ratings Distribution](images/ratings_distribution_fixed.png)

Shows that TV-MA and TV-14 are the most common Netflix content ratings.

---

## Top Countries Producing Netflix Content

![Top Countries](images/top_countries.png)

Highlights the United States and India as the top contributors of Netflix content.

---

## Top Genres on Netflix

![Top Genres](images/top_genres.png)

Shows that International Movies, Dramas, and Comedies are highly popular genres.

---

# Power BI Dashboard

An interactive Power BI dashboard was created to visualize and explore Netflix content insights.

## Dashboard Features

- Interactive filtering
- Dynamic visualizations
- Genre-wise analysis
- Country-wise analysis
- Content trend analysis

## Dashboard File

```plaintext
netflix_Dashboard.pbix
```

## Dashboard Preview

![Dashboard Screenshot](DashBoard_ScreenShot.png)

---

# Key Insights

- Movies dominate Netflix content compared to TV Shows.
- Netflix content increased rapidly after 2015.
- Content additions peaked around 2019.
- United States produces the highest Netflix content.
- India is the second-largest content contributor.
- International Movies are the most popular genre on Netflix.
- Dramas and Comedies are among the most watched genres.
- TV-MA is the most common content rating.
- Netflix strongly focuses on global and mature audience content.

---

# How to Run the Project

## Clone Repository

```bash
git clone https://github.com/saisubrahmanyamb/Netflix-Content-Visualization.git
```

## Install Required Libraries

```bash
pip install -r requirements.txt
```

## Run Jupyter Notebook

Open:

```plaintext
notebook/netflix_analysis.ipynb
```

---

# Conclusion

This project demonstrates practical implementation of:

- Data Cleaning
- Data Transformation
- Exploratory Data Analysis
- Data Visualization
- Dashboard Development
- Business Insight Generation

using real-world Netflix data with Python and Power BI.