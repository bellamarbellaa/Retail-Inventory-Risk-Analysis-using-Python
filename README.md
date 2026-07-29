## Overview
This project uses Python libraries, including **Pandas**, **Matplotlib**, and **Seaborn**, to explore how retailers can prioritize inventory replenishment when sales data is unavailable. Using a real-world ASOS e-commerce dataset from Kaggle containing over **15,000 products**, the analysis examines stock availability, pricing, brands, and product categories to identify inventory shortages that may have the greatest business impact.

To support decision-making without access to sales data, this project introduces an estimated business metric called **Potential Revenue at Risk (PRR)**. Rather than measuring actual revenue loss, PRR estimates the potential financial impact of stock shortages by combining product pricing with stock availability. This provides a practical framework for prioritizing inventory replenishment based on estimated business value.

## Project Workflow

### 1. Data Cleaning

* Cleaned missing values and inconsistent product information
* Extracted brand names from product descriptions using keyword matching
* Standardized product categories for consistent analysis

### 2. Exploratory Data Analysis

* Analyzed product price, brand, and product type distribution
* Calculated stockout counts and stockout rates per categories
* Compared inventory risk across product categories and brands 

### 3. Inventory Risk Analysis

* Developed a **Category Inventory Risk Matrix** using average price, stockout rate, and **Potential Revenue at Risk (PRR)**
* Developed a **Brand Inventory Risk Matrix** using average price, stockout rate, and **Potential Revenue at Risk (PRR)**
* Identified high-priority categories and brands where inventory shortages are likely to have the greatest estimated business impact

This project demonstrates how exploratory data analysis and business-oriented metrics can support inventory prioritization when historical sales data is unavailable, providing actionable insights for inventory management

