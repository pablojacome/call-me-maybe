# 📞 Telecom Operator Performance Analysis – CallMeMaybe

This project analyzes **telecom operator performance data** to identify inefficiencies and provide actionable insights for **CallMeMaybe**, a virtual telephony company.  
The analysis focuses on **call handling metrics**, **wait times**, and **outbound call volumes** to improve customer service quality and operational performance.

---

## 🎯 Objective

To identify inefficient operators and develop **data-driven strategies** for:

- Reducing missed calls  
- Optimizing wait times  
- Improving overall operational efficiency  

---

## 🛠️ Technologies Used

- **Python:** pandas, numpy, seaborn, matplotlib, plotly  
- **Statistical Analysis:** scipy.stats, statsmodels  
- **Jupyter Notebook:** Interactive analysis environment  
- **CSV Datasets:** Telecom call logs and client information  

---

## 🔑 Key Steps

### 1. Data Cleaning & Preparation
- Removed **4,900 duplicate records** and handled missing values  
- Created a new `waiting_time` metric and merged multiple datasets  
- Filtered outliers using **95th percentile thresholds**

### 2. Efficiency Metrics Definition
- **Missed Call Rate:** threshold > 33%  
- **Average Waiting Time:** threshold > 145.68 seconds  
- **Outbound Call Volume:** threshold < 84.5 calls  

### 3. Operator Classification
- Built an **inefficiency score (0–3 scale)**  
- Categorized operators as: *Efficient, Regular, Inefficient,* and *Critical*

### 4. Statistical Hypothesis Testing
- **Mann-Whitney U tests** for non-normal distributions  
- **Chi-square tests** for categorical relationships  

---

## 📈 Results

### Operator Performance Distribution
- **Efficient:** 306 operators (28%)  
- **Regular:** 369 operators (34%)  
- **Inefficient:** 400 operators (37%)  
- **Critical:** 17 operators (1%)  

### Key Findings
- **31.6%** average missed call rate across all operators  
- **534 operators** exceed acceptable missed call thresholds  
- **Maximum wait time:** 1,146 seconds (≈19 minutes)  
- **Seasonal trend:** Call volume and inefficiency increased from **August to November 2019**

### Statistical Validation
- Operators with fewer attended calls have **higher missed call rates** *(p = 0.005)*  
- **Internal vs. external calls** show significant wait time differences *(p < 0.001)*  
- **Client tariff type** correlates significantly with operator efficiency *(p < 0.001)*  

### Critical Insights
- **Tariff C** operators perform better than **Tariff A/B** operators  
- **External calls** require 40% longer wait times than internal ones  
- Evidence of **system scalability issues** in temporal patterns  

---

