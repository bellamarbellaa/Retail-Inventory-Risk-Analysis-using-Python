## Overview
This project explores how retailers can prioritize inventory replenishment when sales data is unavailable. 
Using a real-world ASOS e-commerce dataset from Kaggle containing over 15,000 products, I analyzed pricing, stock availability, 
brands, and product categories to identify where inventory shortages may have the greatest business impact.

Instead of treating every stockout equally, this project introduces an estimated business metric called Potential Revenue at Risk 
to prioritize inventory decisions. Although this does not represent actual revenue loss, it provides a practical way to estimate
which inventory shortages may have the greatest financial impact.

## Project Workflow

- Data Cleaning
  - Handled missing values and inconsistent product information
  - Extracted brands from product descriptions using keyword matching
  - Standardized product categories

- Exploratory Data Analysis
  - Analyzed product price distribution
  - Calculated stockout count and stockout rate
  - Compared inventory risk across product categories
  - Compared inventory risk across brands

- Inventory Risk Analysis
  - Developed a Category Inventory Risk Matrix based on average price and stockout rate
  - Developed a Brand Inventory Risk Matrix using average price, stockout rate, and estimated Potential Revenue at Risk
