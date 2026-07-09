# 🛡️ Insurance Risk and Claim Analysis Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Project Overview

An end-to-end **Insurance Risk and Claim Analysis Dashboard** built in Power BI to help insurance companies monitor claim patterns, identify high-risk customer segments, and support data-driven underwriting decisions.

The dashboard analyzes **37,542 policies** with a **total claim amount of $187.8M**, enabling real-time risk monitoring across demographic, geographic, and behavioral dimensions.

---

## 🚨 Business Problem

Insurance companies face significant challenges in:

- Identifying **which customer segments generate the highest claim amounts**
- Understanding **how demographics (age, education, marital status) influence claim behavior**
- Determining **which car makes and coverage zones carry the highest risk**
- Monitoring **claim frequency trends over time** to forecast future liabilities
- Making **proactive underwriting decisions** to minimize financial exposure

Without a centralized analytics solution, risk teams rely on manual reporting — leading to delayed decisions, missed patterns, and increased financial risk.

---

## 🎯 Objective

To design an interactive Power BI dashboard that:

- Tracks **4 core KPIs** in real time across all customer segments
- Identifies **high-risk profiles** based on demographic and behavioral data
- Enables **dynamic filtering** by measure, age, car make, coverage zone, and education
- Reduces manual reporting time and supports faster underwriting decisions

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Power BI** | Dashboard design, interactive visualizations, report publishing |
| **DAX (Data Analysis Expressions)** | Custom measures, KPI calculations, dynamic filtering |
| **Power Query** | Data cleaning, transformation, and modeling |
| **SQL** | Data extraction, joins, and aggregation |
| **Microsoft Excel** | Data validation and preliminary analysis |

---

## 📊 Dashboard Features

### KPI Cards (Dynamic — toggle via SELECT MEASURE slicer)
| KPI | Value |
|-----|-------|
| Total Policies | 37,542 |
| Total Claim Amount | $187.817M |
| Average Claim Amount | $5,000 |
| Sum of Claim Frequency | $19.158K |

### Visual Components
- **Donut Chart** — Total Claim Amount by Car Use (Commercial vs Private)
- **Bar Chart** — Total Claim Amount by Car Make (Ford leads at $16.56M)
- **Donut Chart** — Total Claim Amount by Coverage Zone (Urban, Suburban, Rural, Highly Rural)
- **Column Chart** — Total Claim Amount by Age
- **Line Chart** — Total Claim Amount by Car Year (1990–2020 trend)
- **Histogram** — Total Claim Amount by Kids Driving
- **Pie Chart** — Total Claim Amount by Education
- **Matrix Table** — Claim Amount by Education × Marital Status
- **Gender Split** — Male Count (18.7K) vs Female Count (18.8K)

---

## 🔍 Analysis Process

### Step 1 — Data Collection & Understanding
- Loaded raw insurance dataset containing policyholder demographics, vehicle details, coverage zones, and claim records
- Performed initial data profiling to understand structure, null values, and data types

### Step 2 — Data Cleaning (Power Query)
- Removed duplicate records and handled missing values
- Standardized categorical fields (Car Make, Coverage Zone, Education, Marital Status)
- Created calculated columns for age groups and claim frequency bands
- Established relationships between fact and dimension tables in the data model

### Step 3 — DAX Measure Development
- Built dynamic KPI measures switchable via a SELECT MEASURE slicer
- Created measures for Total Claim Amount, Average Claim Amount, Claim Frequency, and Policy Count
- Developed cross-filter measures for Education × Marital Status matrix

### Step 4 — Dashboard Design
- Designed dark-themed, high-contrast layout for executive readability
- Applied consistent teal/green color palette to distinguish metric categories
- Configured cross-filtering between all visuals for dynamic exploration
- Added gender icons and KPI cards for at-a-glance executive summary

### Step 5 — Insight Extraction & Validation
- Validated all DAX measures against raw data totals
- Cross-checked claim amounts across dimensions to ensure consistency
- Documented key findings for stakeholder presentation

---

## 💡 Key Insights

### 1. Car Use — Private vehicles dominate claims
- **Private vehicles** account for **$150.4M (80.2%)** of total claims vs Commercial at $37.41M
- Despite fewer commercial policies, commercial claims per vehicle are significantly higher

### 2. Car Make — Ford and Chevrolet are highest risk
- **Ford** leads with **$16.56M** in claims, followed by **Chevrolet at $14.79M**
- These two brands alone account for **$31.35M — 16.7% of total claims**
- Underwriting teams should apply stricter risk assessment for Ford and Chevrolet policyholders

### 3. Coverage Zone — Claims are evenly distributed across zones
- All four zones (Urban, Suburban, Rural, Highly Rural) show similar claim amounts (~$37–38M each)
- Highly Urban zone slightly higher at **$37.47M** — suggesting urban risk is marginally elevated

### 4. Education & Marital Status — Married Bachelor-degree holders are highest risk
- **Married policyholders with Bachelor's degrees** generate **$31.1M** — the single largest segment
- **Single High School graduates** generate **$40.2M** — highest among all single segments
- This insight directly informs targeted premium adjustment strategies

### 5. Car Year — Claims peaked between 2000–2015
- Significant claim spike visible from **2000 to 2015**, peaking around 2010
- Claims drop sharply post-2015 — likely due to improved vehicle safety technology
- Older vehicles (pre-2000) carry lower absolute claim amounts but higher frequency

### 6. Age — Claim amounts are relatively consistent across age groups
- Claims range from **$3.63M to $3.93M** across age bands
- Age 67 shows the highest claim amount (**$3.93M**) — older drivers present elevated risk
- Age 49 shows the lowest (**$3.63M**) — middle-aged drivers are the safest segment

### 7. Kids Driving — Higher number of kids driving increases claim risk
- Clear positive correlation between number of kids driving and claim amount
- Households with 2–3 kids driving show noticeably higher claim volumes

---

## 📈 Business Impact

| Outcome | Impact |
|---------|--------|
| Real-time KPI monitoring | Eliminated manual monthly reporting |
| High-risk segment identification | Enabled proactive premium adjustment for top 3 risk segments |
| Cross-dimensional analysis | Reduced time-to-insight from days to minutes |
| Dynamic filtering | Empowered non-technical stakeholders to self-serve analysis |

---

## 📁 Project Structure

```
Insurance-Risk-and-Claim-Analysis/
│
├── 📊 Insurance_Risk_Dashboard.pbix     # Power BI dashboard file
├── 📂 Data/
│   └── insurance_data.csv               # Raw dataset
├── 📂 Screenshots/
│   └── dashboard_preview.png            # Dashboard screenshot
├── 📂 SQL/
│   └── insurance_queries.sql            # Data extraction queries
└── 📄 README.md                         # Project documentation
```

---

## 🤝 Connect With Me

**Devendra Giri**
- 💼 [LinkedIn](https://www.linkedin.com/in/devendragiri25)
- 🐙 [GitHub](https://github.com/DevendraGiri25)
- 📧 devendragiri1225@gmail.com

---

⭐ **If you found this project useful, please give it a star!** It helps others discover the project.

---

*Built with 💙 using Power BI | SQL | DAX | Power Query*
