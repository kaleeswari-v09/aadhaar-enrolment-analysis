
# Aadhaar Enrolment Data Analytics

## 📌 Project Overview
This project analyzes Aadhaar enrolment data across India for the year 2025. It covers the complete data analytics lifecycle — from raw data cleaning to interactive visualization — to uncover trends in enrolment across states, districts, age groups, and time.

## 🎯 Objectives
- Clean and prepare raw Aadhaar enrolment data for analysis
- Identify enrolment trends over time (daily and monthly)
- Compare enrolment numbers across states and districts
- Analyze enrolment distribution across age groups (0-5, 5-17, 18+)
- Identify the states with the highest and lowest enrolment
- Determine the peak enrolment month for specific states (e.g., Tamil Nadu)

## 🗂️ Dataset
- **Source file:** `api_data_aadhar_enrolment.csv`
- **Records:** ~1,000,000 rows (raw) → 983,051 rows (cleaned)
- **Columns:**
  | Column | Description |
  |---|---|
  | `date` | Date of enrolment (DD-MM-YYYY) |
  | `state` | State/Union Territory name |
  | `district` | District name |
  | `pincode` | Postal code of enrolment location |
  | `age_0_5` | Enrolment count for age group 0–5 |
  | `age_5_17` | Enrolment count for age group 5–17 |
  | `age_18_greater` | Enrolment count for age group 18+ |

## 🧹 Data Cleaning Process
Performed using **Python (Pandas)** in a Jupyter Notebook (`aadhaar_analysis.ipynb`):

1. **Removed duplicate rows** — 22,957 exact duplicate records removed
2. **Removed junk/invalid rows** — 22 rows containing placeholder value `100000` in state, district, and pincode fields
3. **Standardized state names** — Merged inconsistent spellings/casing (e.g., `WEST BENGAL`, `West bengal`, `Westbengal` → `West Bengal`), reducing 55 inconsistent state labels down to 38 accurate states/UTs
4. **Checked for null values** — Confirmed no missing data in any column
5. **Added derived columns:**
   - `total_enrolment` = `age_0_5 + age_5_17 + age_18_greater`
   - `month_name`, `month_num`, `year` — extracted from `date` for time-based analysis

**Result:** A clean, analysis-ready dataset — `aadhar_enrolment_cleaned.csv`

## 📊 Power BI Dashboard
Built using **Microsoft Power BI Desktop**, the dashboard includes:

| Visual | Description |
|---|---|
| **Card** | Total Aadhaar enrolment count (5M) |
| **Line Chart** | Daily Aadhaar enrolment trend across 2025 |
| **Bar Chart** | Top 10 districts by total enrolment |
| **Bar Chart** | State-wise enrolment comparison (all 38 states) |
| **Donut Chart** | Age-group wise contribution to total enrolment |
| **Table** | State-wise enrolment breakdown |
| **Clustered Column Chart** | Month-wise enrolment trend by age group |
| **Bar Chart** | Bottom 5 states with lowest enrolment |

All visuals are interconnected — selecting any state filters the related charts and updates the total enrolment figures accordingly (cross-filtering).

## 🔍 Key Insights
- Total Aadhaar enrolments recorded in 2025: **~5 million**
- **Tamil Nadu** recorded its **highest enrolment activity in September 2025**
- A small number of states/UTs account for the majority of enrolments, while several states show comparatively low enrolment activity
- Age group `5–17` and `18+` contribute the largest share of total enrolments

## 🛠️ Tools & Technologies
- **Python** (Pandas) — data cleaning and preprocessing
- **Jupyter Notebook** — step-by-step data exploration
- **Microsoft Power BI** — data visualization and dashboard creation
- **GitHub** — project version control and portfolio hosting

## 📁 Repository Structure
```
├── api_data_aadhar_enrolment.csv     # Raw dataset
├── aadhaar_analysis.ipynb            # Data cleaning notebook (Python)
├── aadhar_enrolment_cleaned.csv      # Cleaned dataset
├── aadhaar_dashboard.pbix            # Power BI dashboard file
├── screenshots/                      # Dashboard preview images
└── README.md                         # Project documentation
```

## 🚀 How to Use
1. Clone this repository
2. Open `aadhaar_analysis.ipynb` in Jupyter Notebook to view the data cleaning steps
3. Open `aadhaar_dashboard.pbix` in Power BI Desktop to explore the interactive dashboard

## 👤 Author
Data Analytics Project — Aadhaar Enrolment Analysis (2025)
