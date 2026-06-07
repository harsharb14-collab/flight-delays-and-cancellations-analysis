# ✈️ Flight Delays and Cancellations Analysis (Power BI)

![Flight Delay Analysis](Flight%20delay%20analysis%20screenshot.png)

---

## 📌 Overview
This project analyzes **flight delays and cancellations (2019–2023)** to identify the **most common causes of flight disruptions** and evaluate **airline performance** using an interactive **Power BI dashboard**.

---

## 🎯 Objectives
- Identify major causes of flight delays  
- Analyze cancellation patterns by airline  
- Compare airlines based on delay minutes and punctuality  
- Visualize trends over time using Power BI  

---

## 📂 Dataset
- **Source:** Kaggle – Flight Delay & Cancellation Dataset  
- **Period:** 2019–2023  
- **Data Includes:**
  - Flight dates, airlines, airports  
  - Arrival & departure delays  
  - Cancellation status & reasons  
  - Delay minutes by cause (Carrier, Weather, NAS, Security, Late Aircraft)

---

## 🧹 Data Preparation
- Corrected data types (Date, Time, Numeric)
- Replaced missing delay values with `0`
- Created DAX measures for delay minutes and KPIs
- Removed incorrect calculated columns
- Optimized model for performance and analysis

---

## 📊 Key KPIs
- Total Flights  
- Delayed Flights  
- Cancelled Flights  
- On-Time Performance (%)  
- Average Arrival Delay (Minutes)  
- Total Delay Minutes  

---

## 📈 Dashboard Visuals
- KPI Cards for high-level insights  
- Stacked Bar Chart: **Total Delay Minutes by Airline & Cause (Top 10)**  
- Stacked Column Chart: **Delay Minutes Trend by Cause over Time**  
- Donut Chart: **Cancelled vs Non-Cancelled Flights**  
- Bar Chart: **Top 10 Airlines by Average Arrival Delay**  

---

## 🎛 Slicers Used
- Flight Date  
- Airline  
- Departure Airport  
- Arrival Airport  
- Delay Status  
- Cancellation Status  

---

## 🔍 Key Insights
- **Late aircraft** and **carrier-related issues** are the leading causes of flight delays  
- Weather and air traffic control delays show seasonal patterns  
- A small number of airlines contribute to most total delay minutes  
- Cancellations are relatively low compared to delays and are mainly weather- and operation-driven  

---

## 🛠 Tools Used
- Power BI  
- DAX  
- Power Query  

---

## 👤 Author
**Nikhil Ratagal**  
_Data Analyst_

---

⭐ If you find this project useful, feel free to star the repository!
`
