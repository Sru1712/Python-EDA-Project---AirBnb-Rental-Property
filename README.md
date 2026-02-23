# 🏠 Airbnb Rental Property Analysis – Exploratory Data Analysis (EDA)
## 📌 Project Overview

This project performs an end-to-end Exploratory Data Analysis (EDA) on Airbnb rental property data to uncover insights related to pricing trends, listing growth, host behavior, availability patterns, and market distribution.

The analysis transforms raw rental data into meaningful business insights that can support hosts, travelers, and real estate analysts in making data-driven decisions.

## 📊 Dataset Summary

Initial Records: 2,61,894 listings

Final Cleaned Records: 2,51,230 listings

Total Columns After Cleaning: 30

Total Hosts: 1,66,887

Cities Covered: 100+ global cities

The dataset includes:

Property details (room type, property type, beds, bathrooms, amenities)

Pricing data

Availability information

Review metrics

Host details (experience, response rate, superhost status)

## 🛠 Tech Stack

Python – Core programming language

Pandas & NumPy – Data cleaning and transformation

Matplotlib & Seaborn – Data visualization

Jupyter Notebook – Development environment

## 🔄 Project Workflow
- 1️⃣ Data Cleaning & Preprocessing

Removed columns with >40% missing values

Imputed mean values for numerical columns with 4–40% nulls

Filled categorical nulls with "unknown"

Removed remaining rows with <4% null values

Converted date formats and engineered new features:

host_experience_years

year (derived from host_since)

Final dataset: Fully cleaned with 0% null values

- 2️⃣ Exploratory Data Analysis

Performed detailed analysis on:

Listing growth trends (2008–2025)

City-wise property distribution

Room type distribution

Host response behavior

Superhost vs Non-superhost pricing

High-price and low-rating outliers

Reviews and engagement patterns

## 📈 Key Insights
- 🏘 Rental Market Insights

Total Listings: 2,51,230

Entire homes/apartments: 1,96,143 listings (major market share)

Average Listing Price: $207

77,749 listings priced above average

Highest recorded price: $1000

Listings showed rapid growth from 2010 to 2016, followed by gradual stabilization.

- 👤 Host Insights

Total Hosts: 1,66,887

64% of hosts respond within an hour

Verified hosts: 2,32,953 listings

Superhosts charge ~3% higher average prices

Most experienced hosts have up to 17 years of hosting experience

- ⭐ Review & Engagement Insights

Top properties have 3,000+ reviews

Only 582 listings have ratings below 2

Most properties maintain ratings above 4

## 💼 Business Impact

This analysis helps:

📌 Hosts optimize pricing strategies

📌 Identify high-performing property segments

📌 Understand demand and availability patterns

📌 Detect underperforming listings

📌 Support data-driven rental market decisions

## 📌 Conclusion

This project demonstrates a complete EDA lifecycle — from data cleaning and transformation to visualization and insight generation — on a large-scale real-world dataset (2.5L+ records).

It reflects strong analytical skills in handling messy data, engineering features, extracting business insights, and presenting results clearly.
