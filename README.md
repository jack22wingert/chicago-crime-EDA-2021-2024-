# Chicago Crime Analysis (2021–2024)

## Project Overview
This project explores crime data in the city of Chicago from 2021 through 2024. Using Python and data visualization libraries, it provides insights into crime patterns, trends, and distributions across the city.

## Objective
The primary goal of this analysis is to understand temporal and spatial patterns of crime in Chicago, identify high-risk areas, and provide a foundation for further data-driven decision making.

## Dataset
- **Source:** [City of Chicago Data Portal](https://data.cityofchicago.org/)  
- **Rows:** 970,000+ crime reports  
- **Columns:** Includes `Date`, `Specific Crime`, `Location Description`, `Neighborhood`, `District`, and more.  
- **Notes:** Data cleaned and categorized into broad crime categories (Violent, Property, Drug/Weapon, etc.) for analysis.

## Tools & Libraries
- Python
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn (for preprocessing and clustering)

## Key Analyses
- **Temporal Analysis:** Identified trends and seasonal patterns in crime over the years.  
- **Spatial Analysis:** Mapped high-crime areas across Chicago neighborhoods.  
- **Category Insights:** Examined distributions of violent, property, and drug-related crimes.  
- **Interactive Dashboard:** Created a dashboard allowing filtering by year, crime type, and location for dynamic exploration.

## Visualizations
- Time-series plots of crime trends  
- Heatmaps of crime hotspots by location  
- Interactive Plotly dashboard with filters for specific crime types and locations  

---

## Analytical Framework & Approach

The analytical process followed a structured workflow:

- **Data Preparation:** Comprehensive cleaning, normalization, and feature engineering ensured analytical reliability.
- **Segmentation:** Specific crimes were consolidated into broader analytical categories—**Violent, Property, Drug/Weapon, Public Order, and Sex-Related**—while detailed **location descriptions** were aggregated into higher-level **location categories** such as **Residential, Street/Public Way, Commercial, Transit/Transport, Public Facility, and Other/Unspecified**. The **date and time** of each incident were further decomposed into multiple **temporal dimensions**, including **hour of occurrence, time period (morning, afternoon, evening, overnight), day of week, month, and year**, enabling nuanced trend analysis across **spatial, categorical, and temporal axes**.
- **Guided Inquiry:** Each research and policy question targeted a specific aspect of crime behavior, from temporal patterns to enforcement disparities, enabling a holistic view of citywide trends.
- **Visualization & Communication:** Findings were communicated through Python-generated visuals and **13 Tableau dashboards**, each tailored to answer a specific question and support data-informed decision-making.

---

## Conclusions & Policy Implications

The analysis indicates that Chicago’s reported crime volume has **increased since 2021**, with **property-related offenses** accounting for a substantial share of this growth, while **violent crimes** remain spatially concentrated in specific neighborhoods.

**Arrest rate patterns** varied significantly across crime categories and police districts, reflecting differences in incident characteristics and case types. These patterns highlight potential areas for further operational review and data-driven prioritization.

For decision-makers, this analysis provides:

- A **quantitative foundation** for evaluating citywide crime trends.
- Insights into **neighborhood-level and category-specific patterns**.
- Empirical evidence to support **resource planning and community safety initiatives**.
- **Policy Implications:** City and district policymakers could leverage these insights to **optimize patrol allocations**, **prioritize high-risk areas**, and **coordinate social programs** in neighborhoods exhibiting persistent hotspots.
- **Stakeholder Value:** Beyond law enforcement, these findings can inform **community organizations**, **urban planners**, and **local policymakers** seeking **data-driven perspectives** on public safety investments and resource distribution.
