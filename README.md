# ✈️ Flight Delays and Cancellations Analysis (Power BI)

> **Acknowledgement:** This repository is an authorized copy/adaptation of the project originally created by [Nikhil Ratagal](https://github.com/nikhilratagal03/Flight-Delays-and-Cancellations-Analysis). Shared with the author's permission. Original project: https://github.com/nikhilratagal03/Flight-Delays-and-Cancellations-Analysis

## 📌 Overview
This project analyzes flight delays and cancellations (2019–2023) to identify common causes of flight disruptions and evaluate airline performance using an interactive Power BI dashboard.

## 🎯 Objectives
- Identify major causes of flight delays
- Analyze cancellation patterns by airline
- Compare airlines based on delay minutes and punctuality
- Visualize trends over time using Power BI

## 📂 Dataset
- **Source:** Kaggle – Flight Delay & Cancellation Dataset
- **Period:** 2019–2023
- **Data includes:** flight dates, airlines, airports, arrival and departure delays, cancellation status and reasons, and delay minutes by cause (Carrier, Weather, NAS, Security, Late Aircraft).

## 🧹 Data Preparation
- Corrected data types (date, time, numeric)
- Replaced missing delay values with 0
- Created DAX measures for delay minutes and KPIs
- Removed incorrect calculated columns
- Optimized the model for performance and analysis

## 📊 Key KPIs
- Total Flights
- Delayed Flights
- Cancelled Flights
- On-Time Performance (%)
- Average Arrival Delay (Minutes)
- Total Delay Minutes

## 📈 Dashboard Visuals
- KPI cards for high-level insights
- Stacked bar chart: Total Delay Minutes by Airline & Cause (Top 10)
- Stacked column chart: Delay Minutes Trend by Cause over Time
- Donut chart: Cancelled vs Non-Cancelled Flights
- Bar chart: Top 10 Airlines by Average Arrival Delay

## 🎛 Slicers Used
- Flight Date
- Airline
- Departure Airport
- Arrival Airport
- Delay Status
- Cancellation Status

## 🔍 Key Insights
- Late aircraft and carrier-related issues are leading causes of flight delays
- Weather and air traffic control delays show seasonal patterns
- A small number of airlines contribute to most total delay minutes
- Cancellations are relatively low compared to delays and are mainly weather- and operation-driven

## 🛠 Tools Used
- Power BI
- DAX
- Power Query

## 👤 Original Project Author
**Nikhil Ratagal** — [GitHub profile](https://github.com/nikhilratagal03)

## 👤 Repository Maintainer
**Harsha Bidarakoppa**

---
*This README documents the original project and its attribution. Update it with your own analysis, dashboard work, and findings before presenting it as your independent portfolio project.*
