# Customer Behavior Analysis Project

Customer Shopping Behaviour Analysis using Python, MySQL, and Power BI. This project includes data cleaning, exploratory data analysis (EDA), SQL-based business analysis, and an interactive Power BI dashboard to identify customer purchasing trends and generate business insights.

## Overview

This project focuses on analysing customer shopping behaviour to understand purchasing patterns, product preferences, subscription trends and customer spending habits.

The project follows a complete data analytics workflow, starting with data loading and cleaning in Python, performing business analysis using MySQL, and presenting the results through an interactive Power BI dashboard.

## Dataset

- **Dataset:** Customer Shopping Behaviour
- **Total Records:** 3,900
- **Original Columns:** 18
- **Cleaned Columns:** 19
- **Data Type:** Customer and purchase-related information

The dataset includes details such as customer age, gender, product category, purchase amount, review ratings, subscription status, shipping type, discounts and purchase frequency.

## Tools and Technologies

- **Python (Pandas):** Data loading, exploration and cleaning.
- **Google Colab:** Python development environment.
- **MySQL:** SQL queries and business analysis.
- **Power BI:** Interactive dashboard creation.

## Project Workflow

### 1. Data Loading and Exploration
- Imported the dataset into Google Colab using Pandas.
- Explored the dataset using `head()`, `info()` and `describe()`.
- Checked column names, data types and missing values.

### 2. Data Cleaning and Preparation
- Identified 37 missing values in the Review Rating column.
- Filled missing ratings using the median rating of the corresponding product category.
- Checked and confirmed that no duplicate records were present.
- Standardised column names.
- Created an `age_group` column using age-based segmentation.
- Removed the redundant `Promo Code Used` column because its values were identical to `Discount Applied`.
- Created a `purchase_frequency_days` column.
- Exported the cleaned dataset for further analysis.

### 3. SQL Business Analysis
Imported the cleaned dataset into MySQL and performed SQL analysis to answer business-related questions, including:

- Total purchase amount by gender.
- Discounted purchases above the average purchase amount.
- Top five products based on average review ratings.
- Comparison of average purchase amounts by shipping type.
- Spending comparison between subscribers and non-subscribers.
- Products with the highest discount rates.
- Customer segmentation into New, Returning and Loyal customers.
- Top three products within each category.
- Repeat buyers based on subscription status.
- Revenue contribution by age group.

### 4. Power BI Dashboard
Created an interactive dashboard to present the key findings.

The dashboard includes:
- KPI cards for total customers, average purchase amount and average review rating.
- Subscription status distribution.
- Revenue by product category.
- Sales by product category.
- Revenue by age group.
- Sales by age group.
- Interactive slicers for subscription status, gender, category and shipping type.

## Key Results and Insights

- **Total Purchase Amount:** $233,081
- **Average Purchase Amount:** $59.76
- **Average Review Rating:** 3.75 / 5
- **Highest Revenue Category:** Clothing ($104,264)
- **Highest Revenue Age Group:** Young ($62,143)
- **Subscription Rate:** 27%

Additional analysis showed that subscribers and non-subscribers have similar average purchase amounts. Express shipping also had a slightly higher average purchase amount than Standard shipping in this dataset.

## Business Recommendations

- Explore loyalty programmes and subscription benefits to improve customer engagement.
- Focus on maintaining stock availability for high-performing product categories.
- Review customer feedback to identify products that need improvement.
- Use age-group trends to plan targeted marketing campaigns.
- Analyse discount patterns to understand their relationship with purchase value.

## How to Run

1. Download the original dataset and project files.
2. Open the Python notebook in Google Colab.
3. Upload `customer_shopping_behavior.csv` to Colab.
4. Run the notebook cells to explore, clean and prepare the dataset.
5. Export the cleaned dataset as `customer_behavior_cleaned.csv`.
6. Open MySQL Workbench and create a database.
7. Import the cleaned CSV file into MySQL.
8. Execute the SQL queries from `Business Analysis (SQL).sql`.
9. Open the Power BI dashboard file (`.pbix`) to explore the visualisations and interact with the filters.

## Project Outcome

This project provided practical experience in data analytics, including data preparation, exploratory data analysis, SQL-based business analysis and dashboard development.

It demonstrates how raw customer data can be transformed into meaningful insights that support better business understanding and decision-making.
