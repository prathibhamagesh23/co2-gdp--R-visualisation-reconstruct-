# 🌱 CO₂ Emissions vs GDP per Capita — Deconstruct & Reconstruct

A critical analysis and redesign of an **Our World in Data** visualisation
comparing CO₂ emissions per capita against GDP per capita across countries.
Completed as Assignment 2 for MATH2270 (Data Visualisation and Communication)
at RMIT University.

## 📊 Original Visualisation

**Source:** [Our World in Data — The World's Energy Problem](https://ourworldindata.org/worlds-energy-problem)

The original chart plots per capita CO₂ emissions against GDP per capita,
highlighting the tension between economic development and carbon emissions,
and the concept of "energy poverty" in low-income nations.

## 🔧 Three Key Improvements

### 1. CO₂ Emission Labels for Clarity
The original relied solely on bubble position to convey emission values.
The reconstruction adds explicit numeric labels (in metric tonnes) using
`geom_text_repel()` to eliminate guesswork and improve accuracy.

### 2. Optimised Layout, Sizing & Readability
The original was visually compressed with overlapping labels and small fonts.
The revised version uses a larger figure size, improved typography, and
horizontal grid lines for better visual hierarchy.

### 3. Colour & Legend Redesign for Accessibility
The original used a muted palette with no clear income-group coding.
The reconstruction applies a colourblind-friendly, high-contrast colour scale
(dark blue → green → orange → red) mapped to World Bank income groups,
with a restructured legend.

## 🗂️ Data Sources

| Dataset | Source |
|---|---|
| CO₂ emissions per capita & population (2017) | [Our World in Data / OWID CO₂ Data](https://github.com/owid/co2-data) |
| GDP per capita, PPP-adjusted (2017) | [World Bank](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.CD) |

Data was cleaned and merged in Python, then visualised in R.
Final dataset: 109 complete country entries for 2017.

## 🛠️ Tools & Libraries

```r
library(ggplot2)
library(ggrepel)
library(scales)
```

Data preprocessing: Python (pandas)

## 📁 Repository Structure

├── report.Rmd         # R Markdown source
├── report.pdf
├── data/
│   ├── co2_data.csv        # OWID CO₂ emissions & population
│   └── gdp_data.csv        # World Bank GDP per capita
└── README.md

## 💡 Key Design Decisions

- Focused on the **top 30 countries** by CO₂ per capita for a clean, uncluttered chart
- Bubble size encodes **population**
- Income group classifications follow **World Bank thresholds**
- Annotations placed with `geom_text_repel()` to avoid label overlap

## 👩‍💻 Author

**Prathibha Magesh** — RMIT University, s3859590
