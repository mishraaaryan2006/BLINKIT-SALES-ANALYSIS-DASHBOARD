# Blinkit: Sales Analysis Dashboard 🛒📊

This repository contains a Power BI dashboard of Blinkit Sales Analysis to answer key questions about retail sales performance, customer satisfaction (ratings), and outlet characteristics. This repository can be used as a starting point for anyone who wants to learn how to use Power BI to analyze quick-commerce retail data.

---

### 🏷️ Skills-Tags
`Strategic Insights` | `DAX` | `Power BI` | `Data Cleaning` | `Data Visualization`

---

### 🔗 Quick Links
* **Power BI Dashboard**: [Blinkit.pbix](Blinkit.pbix)
* **Presentation Deck**: [Blinkit Analysis.pptx](Blinkit Analysis.pptx)
* **Dataset File**: [BlinkIT Grocery Data.csv](BlinkIT%20Grocery%20Data.csv)

---

## 📖 Table of Contents
1. [Introduction](#1-introduction)
2. [Process](#2-process)
   * [Data Cleaning & Standardization](#data-cleaning--standardization)
   * [Data Modeling & DAX](#data-modeling--dax)
   * [Visualizations & Dashboard Design](#visualizations--dashboard-design)
3. [Finished Project Preview](#3-finished-project-preview)
4. [Overview of Data](#4-overview-of-data)
5. [Questions to Answer](#5-questions-to-answer)
6. [Insights & Findings](#6-insights--findings)
7. [Recommendations & Business Strategies](#7-recommendations--business-strategies)
8. [Project Learnings](#8-project-learnings)
9. [How to Run / Installation](#9-how-to-run--installation)

---

## 1. Introduction

### About Blinkit
Blinkit (formerly Grofers) is India's pioneer instant commerce platform, delivering groceries, fresh fruits, vegetables, and daily essentials to customers' doorsteps in minutes. 

### Why I Chose This Project
Retail and quick-commerce industries generate massive transaction volumes. I chose this project to improve my dashboard creation, data cleaning, and business analysis skills. Using transactional and outlet data, I focused on extracting actionable metrics to recommend optimization strategies for sales and customer satisfaction.

* **Overall Goal**: "Identify key sales drivers, evaluate outlet characteristics, and recommend strategies to maximize revenue and customer satisfaction."

---

## 2. Process

### Data Cleaning & Standardization
The source dataset (`BlinkIT Grocery Data.csv`) had minor inconsistencies that required cleaning before building visuals:
* **Fat Content Inconsistency**: Checked and resolved variants like `LF`, `low fat`, and `reg` into standardized values (`Low Fat` and `Regular`).
* **Missing Value Resolution**: Inspected missing columns like `Item Weight` to ensure they did not skew average pricing or rating metrics.

### Data Modeling & DAX
* Formulated key performance indicators (KPIs) to calculate aggregate stats such as total sales, average sales, number of items sold, and average rating.
* Created custom filters and conditional groups to segment items dynamically.

### Visualizations & Dashboard Design
* Implemented a clean, user-friendly layout with primary KPI cards on top.
* Integrated dynamic slicers (Fat Content, Outlet Size, Outlet Location) allowing users to query data interactively.

---

## 3. Finished Project Preview

Below is the layout of the primary KPI metrics from the completed dashboard:

| Total Sales | Average Sales | Number of Items | Average Rating |
| :---: | :---: | :---: | :---: |
| ![Total Sales](Images/Sales.png) | ![Average Sales](Images/Avg%20Sales.png) | ![Total Items](Images/Items.png) | ![Average Rating](Images/rating%20(1).png) |

*For the full interactive visual layout, check the [Images/](Images/) directory.*

---

## 4. Overview of Data

The analysis utilizes a dataset of **8,523 retail transactions** containing the following attributes:

* **Item Identifier**: Unique SKU representing the item.
* **Item Weight & Visibility**: Physical metrics and visual display share in-store.
* **Item Type & Fat Content**: Product classifications (16 types; Low Fat vs. Regular).
* **Outlet Details**: Identifier, size (Small, Medium, High), location tier (Tier 1/2/3), and establishment year.
* **Total Sales & Rating**: Financial and customer feedback outcomes.

---

## 5. Questions to Answer

1. What is the total revenue generated, and what is the average value per item transaction?
2. Which product categories (Item Types) drive the highest sales volume?
3. Do consumers prefer Low Fat products over Regular fat options, and how does this affect revenue share?
4. How do store size, location tier, and store type affect outlet sales performance?
5. How does the age/establishment year of an outlet correlate with its sales performance?

---

## 6. Insights & Findings

### Executive KPI Summary
* **Total Sales**: $1,201,681.48
* **Average Sales per Transaction**: $140.99
* **Total Items Sold**: 8,523
* **Average Customer Rating**: 3.97 / 5.00

### Detailed Breakdowns

#### Sales by Item Type (Top Categories)
* **Fruits and Vegetables** leads with **$178.1K** in sales across 1,232 items.
* **Snack Foods** follows closely with **$175.4K** across 1,200 items.
* **Household** ($136.0K) and **Frozen Foods** ($118.6K) also represent primary revenue pillars.
* **Meat** has the highest average rating at **4.02 / 5.00**, while Breads have the lowest at **3.88 / 5.00**.

#### Consumer Fat Content Preference
* **Low Fat** items dominate purchasing behavior, contributing **$776.3K (64.6%)** of total sales.
* **Regular** items contribute **$425.4K (35.4%)** of sales.
* Transaction sizes are uniform across both groups: Low Fat averages $140.71, while Regular averages $141.50.

#### Outlet Characteristics & Performance
* **Location Tier**: Tier 3 outlets generate the highest sales at **$472.1K (39.3%)**, followed by Tier 2 ($393.2K) and Tier 1 ($336.4K).
* **Format**: Supermarket Type 1 is the high-performing layout driver, generating **$787.5K (65.5%)** of total revenue.
* **Establishment Age**: Outlets established in **1998** generated the highest sales ($204.5K), while newer outlets established between 2000 and 2022 generated a stable ~$130K each.

---

## 7. Recommendations & Business Strategies

1. **Promote Low Fat Offerings**: Since Low Fat items contribute nearly two-thirds of total sales, increase inventory space and visibility for Low Fat SKUs across key food categories.
2. **Optimize Tier 3 Outlets**: Tier 3 locations generate the largest share of revenue. Establish marketing campaigns or inventory assortments tailored to regional demands in these areas.
3. **Replicate Supermarket Type 1 Layout**: Because Supermarket Type 1 drives 65%+ of sales, analyze and apply its layout, product placement, and operational standards to other outlet formats.
4. **Leverage Top Categories**: Ensure Fruits & Vegetables and Snack Foods have optimal stock levels to prevent stockouts of high-demand items.

---

## 8. Project Learnings

* **Interactive Dashboard Construction**: Designed and built a clean retail analysis dashboard featuring multiple slicers and KPI indicators.
* **Data Standardization**: Handled inconsistent categorical values to build reliable data visualizations.
* **DAX & Modeling**: Formulated aggregate calculations to slice data across multiple parameters.
* **Business Translation**: Translated raw transactional metrics into clear recommendations for inventory and store optimization.

---

## 9. How to Run / Installation

### To view the Interactive Power BI Dashboard:
1. Download and install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone this repository or download the files.
3. Open the file [Blinkit.pbix](Blinkit.pbix).
4. Interact with the slicers on the left/top panel to filter metrics dynamically.

### To view the Presentation Slides:
* Open [Blinkit Analysis.pptx](Blinkit Analysis.pptx) in PowerPoint or Google Slides to review key takeaways and charts.
