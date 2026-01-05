# 📊 Digital Payment Penetration and SME Growth Analysis

## 📌 Project Overview
This project analyzes the relationship between **digital payment adoption** and **small and medium enterprise (SME) growth** across different regions.  
Using statistical and exploratory data analysis techniques in **R**, the study investigates whether increased digital transaction usage contributes to SME expansion.

---

## 🎯 Objectives
- Analyze trends in digital payment adoption over time
- Measure SME growth across regions
- Examine the statistical relationship between digitalization and SME growth
- Build regression models to quantify impact

---

## 🧠 Methodology

### Phase 1: Data Cleaning & Transformation
- Removed duplicate region–year records
- Handled missing values
- Computed:
  - **Digital Growth (%)**
  - **SME Growth Ratio**

### Phase 2: Exploratory Data Analysis (EDA)
- Trend analysis using line plots
- Distribution analysis using histograms and boxplots
- Correlation heatmap
- Regional comparison visualizations

### Phase 3: Statistical Analysis
- Pearson correlation analysis
- Linear regression modeling
- Model diagnostics
- SME growth prediction

---

## 📂 Project Structure
DataScience-project/
│
├── data/
│ ├── digital_data_clean.csv
│ ├── sme_data_clean.csv
│ └── merged_data.csv
│
├── plots/
│ ├── Scatter_Digital_vs_SME.png
│ ├── Digital_Growth_Histogram.png
│ ├── SME_Growth_Boxplot.png
│ └── Correlation_Heatmap.png
│
├── results/
│ ├── Regression_Summary.txt
│ └── merged_data_with_predictions.csv
│
├── scripts/
│ └── analysis.R
│
├── .gitignore
└── README.md 
---

## 📈 Key Findings
- A **positive correlation** exists between digital payment growth and SME growth
- Digital adoption is a **statistically significant predictor** of SME expansion
- Regions with faster digital adoption show higher SME growth rates

---

## 🛠️ Tools & Technologies
- **R**
- `dplyr`, `ggplot2`, `tidyr`
- Git & GitHub

---

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/alimuratza/DataScience-project.git
