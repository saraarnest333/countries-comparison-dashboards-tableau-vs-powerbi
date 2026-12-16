<div align="center">

# 🌍 Countries Comparison Dashboards

### One dataset. Two tools. Two complete dashboards.

**Tableau** · **Power BI** · **DAX** · **Data Cleaning**

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0b1f3a?style=for-the-badge)

*What does the world look like when you put population, economy and health side by side?*

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Dashboard Preview](#-dashboard-preview)
3. [Dataset](#-dataset)
4. [Data Cleaning](#-data-cleaning)
5. [Tableau Dashboard](#-tableau-dashboard)
6. [Power BI Dashboard](#-power-bi-dashboard)
7. [Key Insights](#-key-insights)
8. [Tableau vs Power BI](#-tableau-vs-power-bi)
9. [Repository Structure](#-repository-structure)
10. [How to Run](#-how-to-run)
11. [What I Learned](#-what-i-learned)
12. [Acknowledgments](#-acknowledgments)
13. [Author](#-author)

---

## 🎯 Project Overview

This project analyzes **262 countries and territories** across three themes: **population, economy and health**.

I took the data from a raw file to finished, interactive dashboards, and I built it **twice**:

| Step | What I did |
|------|-----------|
| 🧹 **1. Clean** | Checked duplicates and missing values, fixed country names, removed non-country rows |
| 📈 **2. Tableau** | Built a 2-page interactive dashboard with parameters, calculated fields and filters |
| ⚡ **3. Power BI** | Rebuilt it as a 3-page dashboard with DAX measures, navigation, toggles and a custom tooltip |

**Why twice?** Building the same analysis in two tools makes you think less about the tool and more about the question each chart answers.

### Questions the dashboards answer

- Which countries hold most of the world's population?
- How do economies compare in GDP, trade and energy production?
- How does military spending vary across countries?
- How do life expectancy, infant mortality and HIV/AIDS differ between countries?
- Who has a trade surplus, and who has a deficit?

---

## 🖼️ Dashboard Preview

### Power BI

| Overview | Economy | Health & Population |
|:---:|:---:|:---:|
| ![Overview](power-bi/screenshots/overview.png) | ![Economy](power-bi/screenshots/economy.png) | ![Health](power-bi/screenshots/health-population.png) |

### Tableau

| Overview | Health & Details |
|:---:|:---:|
| ![Overview](tableau/screenshots/overview.png) | ![Health](tableau/screenshots/health-details.png) |

📄 **Full slides (PDF):** [`docs/Countries Comparison Dashboard.pdf`](docs/Countries%20Comparison%20Dashboard.pdf)

---

## 📊 Dataset

| Property | Value |
|----------|-------|
| **File** | `Country Data Comparison.csv` |
| **Rows** | 262 countries and territories |
| **Columns** | 45 (one country per row) |
| **Themes** | Population, economy, trade, energy, military, health, communications |

**Examples of fields used:** Population, GDP per capita, Labor force, Imports, Exports, Electricity production, Military spending category, Life expectancy at birth, Infant mortality, Birth rate, Death rate, HIV/AIDS (prevalence, people living with, deaths), Internet users.

### Headline numbers

| Metric | Value |
|--------|------:|
| Countries and territories | 262 |
| Total population | 6,446,145,223 |
| Total trade | 17,639,018,938,200 |
| Median GDP per capita | 5,900 |
| Total labor force | 2,933,016,025 |
| Average infant mortality (per 1,000 births) | 35.49 |
| Total HIV/AIDS deaths | 2,835,808 |

---

## 🧹 Data Cleaning

Before building any chart, I made sure the numbers could be trusted.

| Problem | What I did | Why |
|---------|-----------|-----|
| **Duplicate records** | Checked and handled duplicates | Duplicates inflate totals and counts |
| **Missing values** | Reviewed every column and kept unknowns as blanks | Inventing numbers would distort averages and rankings |
| **Non-country rows** | Removed rows such as uninhabited islands | They are not comparable to countries |
| **European Union row** | Filtered it out | It is not a country and would double count its members |
| **Country names** | Fixed names so they appear correctly on the map (for example, *Congo, Republic of the* mapped to *Congo*) | Mismatched names show up as unknown on a map |
| **Data types and inconsistencies** | Fixed types and standardized values | Needed for correct sorting, grouping and calculations |

**Known limitation:** a few historical entries (for example *Serbia and Montenegro* and *Netherlands Antilles*) no longer exist as countries, so they appear as unknown on the Tableau map.

---

## 📈 Tableau Dashboard

**2 interactive pages**, connected by navigation buttons.

### Page 1: Countries Comparison Dashboard

| Visual | Purpose |
|--------|---------|
| **KPI cards** | Number of countries, total population, total trade, median GDP per capita, total labor force |
| **Population map** | Where people live, shaded by population |
| **Top 50 by population** | Ranked bar chart, with the number of countries controlled by a parameter |
| **Imports & Exports** | Stacked bars comparing trade by country |
| **Treemap** | Country share of electricity production (or another metric, via parameter) |
| **Pie chart** | Share of countries by military spending category |
| **Country filter** | Filter the whole dashboard by country |

### Page 2: Health & Details

| Visual | Purpose |
|--------|---------|
| **KPI cards** | Average life expectancy, total internet users, average infant mortality, total HIV/AIDS deaths |
| **Life expectancy histogram** | Distribution of life expectancy across countries |
| **HIV/AIDS bubble chart** | Prevalence rate vs deaths, sized by people living with HIV/AIDS, with a trend line |
| **Detail table** | Country, military spending, GDP per capita, population, labor force, life expectancy, internet users |

### Interactivity

- ✅ **Parameters:** metric switching and Top N
- ✅ **Calculated fields**
- ✅ **Trend lines**
- ✅ **Filters**
- ✅ **Navigation buttons** between pages

---

## ⚡ Power BI Dashboard

**3 pages**, with a consistent navy theme and navigation between pages.

### Page 1: Overview
Population, GDP, life expectancy and internet penetration, with a population map.

### Page 2: Economy
Trade, energy production (oil, gas and electricity), military spending and trade balance.

### Page 3: Health & Population
Infant mortality, fertility, HIV/AIDS and natural population increase.

### Features

| Feature | Description |
|---------|-------------|
| **DAX measures** | Custom measures for the KPIs and calculations (see [`power-bi/dax-measures.md`](power-bi/dax-measures.md)) |
| **Parameters** | A metric switcher and a Top N slider |
| **Navigation buttons** | Move between pages |
| **Toggle buttons** | Switch between chart and table, and between oil, gas and electricity |
| **Slicers** | Filter by country and category |
| **Custom map tooltip** | Hover over a country for more detail |
| **Donut chart** | Countries by military spending level: High 115 (43.89%), Low 86 (32.82%), Medium 61 (23.28%) |

> Data model: a single table named `Countries comparision` (kept as in the source file).

---

## 💡 Key Insights

### 👥 People
- The dataset covers about **6.45 billion** people.
- **China and India** alone hold around **37%** of them.
- Only about **11%** were internet users.

### 💰 Economy
- Total GDP is about **$55.6T**, and total trade about **$17.6T**.
- Half of the countries with data have a **GDP per capita of $5,900 or less**.
- **154 countries** run a trade deficit, and only **69** a surplus.
- The **United States** has the largest deficit (around **$0.7T**) and leads in electricity production, followed by China.

### ❤️ Health
- **118 countries** have a life expectancy of 70 to 79, **50** are below 60, and only **12** reach 80 or more.
- About **63%** of countries are at or below **30 infant deaths per 1,000 births**.
- Around **38 million** people are living with HIV.
- The highest HIV prevalence rates do not mean the highest death counts, because **country size matters**.

### 🌱 Population growth
- On average there are **22.2 births** vs **9.4 deaths** per 1,000 people.
- Natural increase ranges from about **36 per 1,000** in the Gaza Strip to about **-6** in Ukraine.

> 📌 Figures reflect the dataset's time period, not today's values.

---

## ⚖️ Tableau vs Power BI

| | Tableau | Power BI |
|---|---|---|
| **Pages** | 2 | 3 |
| **Strength in this project** | Fast, flexible exploration and visual design | Data modeling, DAX measures and interactivity |
| **Calculations** | Calculated fields and parameters | DAX measures and parameters |
| **Navigation** | Navigation buttons | Navigation, toggle and bookmark-style buttons |
| **Tooltips** | Standard | Custom map tooltip |

Same data, same questions. The difference is mostly in how each tool lets you model, calculate and interact.

---

## 📁 Repository Structure

```
countries-comparison-dashboards/
├── README.md
├── data/
│   ├── raw/
│   │   └── Country Data Comparison.csv
│   └── cleaned/
│       └── Country_Data_Comparison_cleaned.xlsx
├── tableau/
│   ├── Countries_Comparison.twbx
│   └── screenshots/
├── power-bi/
│   ├── Countries_Comparison.pbix
│   ├── dax-measures.md
│   └── screenshots/
└── docs/
    └── Countries Comparison Dashboard.pdf
```

---

## 🚀 How to Run

### Tableau
1. Install [Tableau Desktop](https://www.tableau.com/products/desktop) or open the file in Tableau Public.
2. Open `tableau/Countries_Comparison.twbx`.
3. The data is packaged inside the workbook.

### Power BI
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `power-bi/Countries_Comparison.pbix`.
3. If it asks for the data source, point it to `data/cleaned/` and click **Refresh**.

---

## 📚 What I Learned

- **Cleaning is not the boring step.** It decides whether the dashboard can be trusted.
- **The right chart answers a question in seconds.**
- **The same average can change depending on how you calculate it.** A plain average and a population-weighted average tell different stories.
- **Rebuilding a project in a second tool** shows you what you can do better.

---

## 🙏 Acknowledgments

Done under the supervision of **Eng. Abdelrahman Ashour**, as part of the **Digital Egypt Pioneers Initiative (DEPI)**.

---

## 👩‍💻 Author

**Sara Arnest Ebrahim**
Computer Science student specializing in Data Analysis, aiming to become a Junior Data Analyst.

🔗 LinkedIn: [Linkedin profile](https://www.linkedin.com/in/sara-arnest-352559360/)
📧 Email: saraarnest55@gmail.com

---

<div align="center">

⭐ If you found this project useful, consider giving it a star.

</div>
