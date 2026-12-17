# 🌍 Energy Atlas – Global Energy Transition & Electricity Analytics

An interactive Power BI dashboard exploring global electricity generation, energy sources, and renewable energy trends.

## 📊 Project Overview

Energy Atlas is a data analytics and visualization project developed using Microsoft Power BI. It explores global electricity generation patterns, compares countries and regions, and analyzes the contribution of different energy sources.

The dashboard transforms energy data into interactive visualizations and meaningful insights to support a better understanding of global electricity trends and the transition towards renewable energy.

## 🖥️ Dashboard Preview

### 01. Energy Atlas – Cover Page

![Energy Atlas Cover](Screenshots/01-Energy-Atlas-Cover.png)

### 02. Global Electricity Overview

![Global Electricity Overview](Screenshots/02-Global-Electricity-Overview.png)

### 03. Regional & Country Analysis

![Regional and Country Analysis](Screenshots/03-Regional-Country-Analysis.png)

### 04. Energy Source Analysis

![Energy Source Analysis](Screenshots/04-Energy-Source-Analysis.png)

### 05. Executive Insights

![Executive Insights](Screenshots/05-Executive-Insights.png)

## 🎯 Project Objectives

- Explore global electricity generation patterns.
- Analyze electricity generation across different countries and regions.
- Compare electricity generation from renewable and non-renewable sources.
- Identify trends in different energy sources over time.
- Present key findings through interactive Power BI visualizations.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Cleaning and Transformation
- Data Modeling
- Data Visualization

## 📁 Dataset

The project uses the **Our World in Data (OWID) Energy Dataset**.

Original dataset files:

- `owid_energy.csv`
- `owid_energy.codebook.csv`
- `owid_energy.sources.csv`

**Dataset Source:** [Our World in Data – Energy](https://ourworldindata.org/energy)

## 🗂️ Data Model

The Power BI data model consists of four main tables:

| Table | Description |
|---|---|
| `Dim_Geography` | Geographic information |
| `Dim_Year` | Year dimension |
| `Fact_Country_Year` | Country-level electricity data |
| `Fact_Energy_Source` | Electricity generation by energy source |

Data preparation and transformations were performed using Power Query within Power BI.

## 📈 Key Dashboard Features

- Interactive KPI cards and visualizations.
- Global electricity generation analysis.
- Country and regional comparisons.
- Renewable and non-renewable energy analysis.
- Energy source comparisons.
- Executive-level analytical summaries.

## 🚀 How to Explore the Project

1. Open the `Dashboard` folder.
2. Download `Energy-Atlas.pbix`.
3. Open the file using Microsoft Power BI Desktop.
4. Explore the five interactive dashboard pages.

## 📂 Repository Structure

```text
energy-atlas-power-bi/
│
├── Dashboard/
│   ├── README.md
│   └── Energy-Atlas.pbix
│
├── Data/
│   ├── README.md
│   └── Raw/
│       ├── README.md
│       ├── owid_energy.csv
│       ├── owid_energy.codebook.csv
│       └── owid_energy.sources.csv
│
├── Screenshots/
│   ├── README.md
│   ├── 01-Energy-Atlas-Cover.png
│   ├── 02-Global-Electricity-Overview.png
│   ├── 03-Regional-Country-Analysis.png
│   ├── 04-Energy-Source-Analysis.png
│   └── 05-Executive-Insights.png
│
└── README.md
```

## 🙌 Acknowledgements

Dataset provided by [Our World in Data](https://ourworldindata.org/).

---

**Project:** Energy Atlas – Global Energy Transition & Electricity Analytics  
**Platform:** Microsoft Power BI  
**Category:** Data Analytics & Visualization
