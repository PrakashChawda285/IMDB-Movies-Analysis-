# IMDB-Movies-Analysis-

[A].IMDb Movies Dataset Analysis

An exploratory data analysis (EDA) project built using Python to analyze IMDb movie data and uncover patterns related to genres, movie scores, budgets, revenue, and yearly trends. The project focuses on identifying factors that influence movie success and audience engagement using statistical analysis and visualizations.

[B].Project Overview

This project analyzes over 10,000 IMDb movie records to discover trends in:

Genre popularity
IMDb score distribution
Budget vs revenue relationships
Movie release trends
Audience engagement patterns

The goal is to transform raw movie data into actionable insights that can support decision-making in the entertainment industry.

[C].Problem Statement

The IMDb dataset contains significant variability in:

Movie revenue
IMDb scores
Genre popularity
Budget allocation

Without structured analysis, these patterns are difficult to interpret. This project helps identify measurable factors that contribute to movie success and audience engagement.

[D].Project Objectives
Analyze genre-wise movie performance
Study relationships between score, budget, and revenue
Identify yearly trends in movie releases
Evaluate genre popularity over time
Detect patterns influencing commercial success
Build visual insights using EDA techniques
Dataset Information
Dataset Overview
Feature	Details
Total Records	10,178
Total Columns	12
Time Period	1903–2023
Missing Values	Genre, Crew
Key Columns
names → Movie title
genre → Movie genre
score → IMDb score
budget_x → Production budget
revenue → Movie revenue
year → Release year
country → Country
orig_lang → Original language
status → Movie status
Tools & Technologies
Python
Pandas
NumPy
Matplotlib
Seaborn
Analysis Workflow
Data Loading
Data Cleaning
Missing Value Handling
Data Type Conversion
Exploratory Data Analysis
Visualization
Correlation Analysis
Trend Analysis




Folder Structure
IMDb-Movies-Analysis/
│
├── Dataset/
│   └── imdb_movies.csv
│
├── Notebook/
│   └── imdb_analysis.ipynb
│
├── Images/
│   ├── score_distribution.png
│   ├── genre_analysis.png
│   ├── budget_vs_revenue.png
│   ├── yearly_trends.png
│   └── correlation_heatmap.png
│
├── Presentation/
│   └── IMDB_presentation.pdf
│
├── README.md
└── requirements.txt




[E].Key Analyses Performed
1. Data Cleaning
Handled missing values
Converted date columns
Removed outliers using IQR method
2. Univariate Analysis
Score distribution
Top genres frequency
Revenue distribution
3. Bivariate Analysis
Budget vs Revenue
Score vs Revenue
Genre vs Score
4. Genre-Specific Analysis
Top genres by average score
Genre popularity over time
Budget distribution by genre
5. Time-Based Analysis
Movies released per year
Average score trends
Revenue trends over decades
6. Multivariate Analysis
Correlation heatmap
Genre dominance by decade
Budget, score, and revenue relationships

[F].Key Insights
Drama is the most dominant genre by volume
Budget and revenue show strong positive correlation
IMDb score has weak correlation with revenue
Hybrid genres perform strongly in audience ratings
Movie production increased rapidly after the 1990s
Documentary genre showed highest average revenue
Higher budget does not guarantee movie success

[G].Key Takeaways
Genre selection significantly impacts performance
Revenue is influenced more by market dynamics than IMDb score
Drama-based genres consistently achieve strong ratings
Budget efficiency matters more than excessive spending
Audience engagement varies widely across genres

[H].Limitations
Missing runtime and rating-related fields
Revenue not adjusted for inflation
Multi-value genres complicate aggregation
No predictive modeling included

[I].Future Improvements
Add machine learning prediction models
Build recommendation systems
Apply NLP on movie descriptions
Forecast box office revenue
Perform sentiment analysis

[J]Results
Analysis Area	Outcome
Genre Analysis	Top-performing genres identified
Revenue Analysis	Budget-revenue relationship measured
Trend Analysis	Year-wise movie patterns discovered
Correlation Study	Key feature relationships identified
Visualization	Interactive analytical insights created
Learning Outcomes

This project demonstrates:

Exploratory Data Analysis (EDA)
Data Cleaning Techniques
Data Visualization
Correlation Analysis
Statistical Interpretation
Trend Analysis using Python 
