📌 Project Overview
This project presents a comprehensive deep-dive into the Zomato Dataset. The goal was to uncover restaurant industry insights, analyze customer behavior, and transform raw, messy data into a high-signal asset ready for Machine Learning.

Through rigorous Exploratory Data Analysis (EDA) and Feature Engineering, I’ve mapped out the factors that contribute to a restaurant's success, such as location, price, and online ordering availability.
**🔍 Key Phases of Analysis**
**1. Exploratory Data Analysis (EDA)**
I "listened" to the data to find hidden stories. Key steps included:

Univariate Analysis: Identifying the most popular cuisines and restaurant types.

Geographical Insights: Mapping restaurant density across different cities.

Rating vs. Cost: Analyzing if higher-priced restaurants truly receive better reviews.

Outlier Detection: Identifying anomalies in pricing and vote counts using Box Plots.



**2. Feature Engineering & Preprocessing**
Data is rarely clean. I sculpted the raw features to improve model signal:

Data Cleaning: Handled missing values in Rate and Cuisines using median and mode imputation.

String Cleaning: Extracted numerical ratings from strings (e.g., transforming "4.1/5" into 4.1).

Categorical Encoding: Converted Online Order and Book Table into binary formats.

Cost Normalization: Handled the "Cost for two" feature by removing commas and scaling values.
