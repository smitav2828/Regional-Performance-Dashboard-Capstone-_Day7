# Regional-Performance-Dashboard-Capstone-_Day7
## 📍 Regional Operations Command Center Dashboard

## 📌 Project Overview

This project delivers a Command Center–style Excel Dashboard designed for senior leadership to evaluate regional performance ahead of end-of-year reviews.

The dashboard transforms raw, misleading operational data into clear, decision-ready insights, helping executives instantly identify:

* Profitable vs costly regions
* Shipping inefficiencies
* Financial impact of product returns
* Promotion effectiveness across customer types

## 🧠 Business Context

From: Maria, VP of Sales & Operations
Audience: Senior Analyst Team
Deadline: End of Day

Leadership suspects that some regions are meeting sales targets while quietly losing money due to:

* High product returns
* Slow shipping times
* Inefficient promotions

A 1,500-row spreadsheet is not usable.
This dashboard acts as a Regional Operations Command Center.

## 🎯 Project Objective

To build a dynamic, executive-ready dashboard that:

1. Fixes critical data errors
2. Calculates true performance metrics
3. Enables instant insights using interactive controls

## 🧹 Data Preparation (Critical Step)

The raw dataset was misleading and required transformation before visualization.

### 1️⃣ Net Revenue (Corrected Metric)

A new column Net Revenue was created.
Rule:
* If `Returned = Yes` → Net Revenue = 0
* Else → Net Revenue = TotalPrice

### 2️⃣ Days to Ship

A new column Days to Ship was calculated.
Rule:
Days to Ship = Delivery Date − Order Date
This metric enables accurate shipping performance analysis.

## 📊 Dashboard Components

### 🟩 A. Executive Scorecards (“Big Three”)

Displayed at the top of the dashboard using live tiles (Shapes linked to Pivot calculations):

1. Total Net Revenue
   * Excludes returned orders
     
2. Average Shipping Time
   * In days (1 decimal place)
     
3. Total Refund Cost
   * Revenue lost due to returned items

### 📈 B. Core Visuals

#### 1️⃣ Manager Leaderboard (Bar Chart)

* Metric: Net Revenue
* Dimension: Region Manager
* Identifies who is *actually* driving revenue

#### 2️⃣ “Slow Pokes” Shipping Analysis (Bar / Map)

* Metric: Average Days to Ship
* Dimension: Region
* Slowest region highlighted in red for instant attention

#### 3️⃣ Promotion Impact Analysis (Stacked Column)

* Metric: Quantity Sold
* **Breakdown: Customer Type
* Dimension: Promotion Name
* Reveals which promotions truly perform and for whom.

## 🛠 Tools & Skills Used

* Microsoft Excel
  * Data Cleaning & Transformation
  * Calculated Columns
  * Pivot Tables & Pivot Charts
  * Slicers & Timelines
  * Shape-linked KPI Tiles

## 📈 Business Value Delivered

* Exposed hidden losses from product returns
* Identified slow shipping regions instantly
* Enabled fair, data-driven regional manager reviews
* Improved promotion performance analysis
* Reduced decision time from hours to minutes


