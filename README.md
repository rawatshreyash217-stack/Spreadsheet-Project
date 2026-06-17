# 🍽️ Zomato Restaurants Analysis

## 📝 Project Overview

This project involves a comprehensive Exploratory Data Analysis (EDA) of a massive Zomato dataset comprising **~50K+ restaurant records across 15 countries**. The primary objective is to transform raw geographical and customer feedback data into actionable intelligence for strategic market expansion. By engineering a custom scoring model, this project prescribes data-driven, country-level restaurant expansion strategies to key stakeholders.

<img width="1127" height="816" alt="Screenshot 2026-02-02 001018" src="https://github.com/user-attachments/assets/2698a657-6215-4611-b46a-562ca99b6b40" />

## 🛠️ Tech Stack & Skills Demonstrated

* **Tool:** Microsoft Excel
* **Data Processing:** Data Cleaning, Structural Standardization, Data Modeling.
* **Analytical Techniques:** Exploratory Data Analysis (EDA), Composite Metric Engineering, Normalization.
* **Business Intelligence:** Interactive Dashboard Design, Geographical Performance Tracking, Strategic Market Prioritization.

## 🗄️ Dataset Architecture

The dataset encompasses extensive global restaurant data, including:

* **Geographical Data:** Country, City, and Locality mapping for density analysis.
* **Restaurant Metadata:** Cuisines offered, average cost for two, and price range.
* **Customer Sentiment:** Aggregate ratings, rating text (Excellent, Good, Average), and total vote volume.

> *Note: Comprehensive data cleaning was performed prior to EDA to handle missing values, correct currency discrepancies, and ensure structural accuracy for strategic modeling.*

## 💡 Key Insights & Strategic Engineering

### 1. The "Opportunity Score" Model

* **Concept:** Engineered a custom, composite **Opportunity Score** to objectively evaluate market viability.
* **Mechanics:** This score was calculated by normalizing three critical business metrics:
1. **Market Competition:** Measured by regional restaurant density.
2. **Customer Engagement:** Measured by average vote volume.
3. **Customer Satisfaction:** Measured by aggregate rating scores.


* **Impact:** This mathematical model removes subjective bias, allowing stakeholders to instantly identify low-competition, high-engagement markets.

### 2. Global Expansion Strategy

* **Insight:** Leveraged the Opportunity Score to isolate the **Top 5 countries** primed for immediate priority expansion.
* **Strategy:** Prescribed specific, data-driven recommendations for each target country based on prevailing local cuisine preferences and historical price-point success.

### 3. Dynamic Visual Dashboard

* Designed an interactive Excel dashboard to visualize geographical performance trends.
* Empowered stakeholders with intuitive slicers and dynamic charts to seamlessly explore expansion metrics, drill down by specific countries, and filter by cuisine types.

## 📂 Repository Structure

* `Zomato Restaurant Analysis`: This contains a master Google Spreadsheet link containing the raw dataset, cleaned dataset, calculation sheets, pivot tables, and the final interactive dashboard. (https://docs.google.com/spreadsheets/d/1qDGaRQYCH5RzVNK1lbbnInzUr_NdTm97l8Wsm_EcIHQ/edit?usp=sharing)
* `Zomato Restaurant Analysis-Shreyash Final.pptx`: A high-level slide deck summarizing the top 5 expansion markets and the methodology behind the Opportunity Score.
* `Zomato Restaurant Analysis-Shreyash Final.docx`: A detailed written report breaking down the EDA process, the mathematics behind the Opportunity Score, and strategic recommendations.

## 👨‍💻 Author

**Shreyash Rawat**

* Aspiring Data Scientist & Analyst
* LinkedIn: https://www.linkedin.com/in/shreyash-rawat-21a07b2002c
* GitHub: https://github.com/rawatshreyash217-stack
