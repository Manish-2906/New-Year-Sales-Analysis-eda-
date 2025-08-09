# 🛍️ New Year Sales Analysis

## 📌 Objective
The aim of this project was to conduct a comprehensive sales analysis for a **New Year promotional event** to uncover purchasing patterns, segment customers by demographics, and identify high-revenue opportunities.

---

## 📂 Project Workflow

### 1️⃣ Data Acquisition & Loading
- Imported raw CSV datasets into **Python** using `pandas`.
- Applied correct encoding (`ISO-8859-1` when necessary) to avoid character misreads.
- Verified dataset integrity before further processing.

### 2️⃣ Data Cleaning & Preprocessing
- Removed irrelevant columns with **low correlation** to sales performance.
- Standardized **column names**, removed extra spaces, and unified casing for categorical variables.
- Converted the `Amount` column from string to **integer** for accurate calculations.
- Handled **null values**:
  - Removed rows with critical missing information.
  - Imputed missing values for non-critical columns.

### 3️⃣ Exploratory Data Analysis (EDA)
- **Gender Analysis**: Count plots and bar charts to highlight gender-based purchase trends.
- **Age Group Profiling**: Grouped customers by age range; analyzed cross-segments by gender.
- **Geographical Analysis**: Identified top-performing states by orders and revenue — *Maharashtra* emerged as the leader.
- **Marital Status & Occupation**: Compared purchase patterns between married and unmarried customers; identified top-spending professions like IT and Healthcare.
- **Category Trends**: Analyzed best-selling categories and high-revenue SKUs.

### 4️⃣ Data Visualization
- Created **publication-quality charts** using Matplotlib & Seaborn.
- Added **annotations** to highlight key insights.
- Used **color palettes** for better readability and storytelling.

---

## 📊 Key Insights
- **Top Customer Segment**: Married women aged 26–35 from Maharashtra in IT, purchasing clothing products.
- Recommended **targeted marketing campaigns** for this segment.
- Suggested **inventory optimization** for clothing products during similar promotions.

---

## 🛠️ Tools & Technologies
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **IDE:** Jupyter Notebook

---

## 📎 Outcome
The analysis enabled **data-driven decision making** by:
- Identifying high-value customer segments.
- Suggesting focused advertising strategies.
- Improving product stocking efficiency during promotional events.

