# UK-Police-Crime-Trends-Analysis
Big Data Analytics project using Apache Spark and Spark SQL to analyse 81,994 UK police crime records across four police forces and identify crime trends, hotspots, seasonal patterns, and resolution rates.
## Project Overview

This project explores crime patterns across four UK police force areas (Dorset, Kent, North Wales, and Surrey) using Apache Spark and Spark SQL.

The analysis was conducted on 81,994 crime records collected between January 2023 and December 2024. The objective was to identify crime trends, geographic hotspots, seasonal variations, and crime resolution patterns using large-scale data processing techniques.

---

## Dataset

The dataset was obtained from the UK Police Open Data Portal:

https://data.police.uk/data/

Police Forces Analysed:
- Dorset
- Kent
- North Wales
- Surrey

Period Covered:
- January 2023 – December 2024

Total Records:
- 81,994

---

## Technologies Used

- Python
- PySpark
- Apache Spark
- Spark SQL
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Key Analysis Performed

### Data Preparation
- Loaded multiple crime datasets into PySpark DataFrames
- Applied schema inference
- Added force identifiers
- Merged datasets using unionByName()

### Crime Trend Analysis
- Monthly crime trends
- Year-on-year crime comparison
- Seasonal crime analysis

### Crime Pattern Analysis
- Crime distribution by police force
- Crime distribution by crime type
- Top 5 crime categories

### Geographic Analysis
- Top 10 crime hotspots by region
- Geographic hotspot mapping using latitude and longitude coordinates

### Resolution Analysis
- Resolved vs unresolved crime comparison
- Resolution rate analysis by police force

---

## Key Findings

- Kent recorded the highest number of reported crimes across the study period.
- Crime levels generally peaked during summer months and declined during winter.
- Violence and Sexual Offences represented the largest crime category.
- Urban areas consistently appeared as major crime hotspots.
- Unresolved cases significantly outnumbered resolved cases across all police forces.
- Crime levels showed an overall decline in 2024 compared to 2023.

---

## Skills Demonstrated

- Big Data Analytics
- Apache Spark
- Spark SQL
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis
- Data Visualisation
- Geospatial Analysis
- Trend Analysis
- Statistical Reporting
- Business Insight Generation

---

## What I Learned

This project helped me understand that analysing large datasets is not just about writing queries.

I learned how to structure large-scale datasets, write efficient Spark SQL queries, identify meaningful trends from raw data, and translate analytical findings into practical insights. It also gave me hands-on experience working with distributed data processing tools and analysing real-world public datasets.
