# Project_2_EDA
# Project 2: Bahrain Sweet Biscuit Imports — Direct Import Feasibility Analysis

## Problem Statement

A local business currently relies on costly third-party distributors to source sweet biscuits, inflating operational costs and limiting margins. The procurement team needs to analyze five years of Bahrain import data (2021–2025) to identify historical volume trends, seasonal fluctuations, and the most cost-effective countries of origin to build a direct-import strategy and reduce overall procurement costs.

---

## Executive Summary

This project analyzes Bahrain's sweet biscuit import records from 2021 to 2025 to determine whether a direct-import strategy is feasible for a local business. Five separate yearly data files — each with different schemas, encoding issues, and formatting inconsistencies — were combined and cleaned into a unified dataset of over 1.6 million transaction records, then filtered to 2,412 sweet biscuit entries spanning 93 origin countries.

Three core analyses were conducted to build the business case. First, a year-over-year trend analysis revealed that import value grew from approximately 6.0M to 7.0M BD while import weight grew from 3.8M to 4.4M KG. Both metrics moved in parallel, confirming genuine demand expansion rather than price inflation. In 2025, import weight continued rising while value dipped slightly, suggesting per-kilogram prices are softening. Second, a monthly seasonality analysis found that sweet biscuits are a year-round staple with a modest Q4-Q1 uplift (December and January peak at ~9.7–9.8K KG average, while September is the lowest at ~6.8K KG), indicating that logistics planning is straightforward without extreme seasonal swings. Third, a country-level cost comparison across the top 10 suppliers identified a clear three-tier pricing structure: low-cost suppliers (Bangladesh at 0.54 BD/KG, Iran at 0.75 BD/KG, India at 0.85 BD/KG), mid-range suppliers (Oman at 1.25 BD/KG, Saudi Arabia at 1.30 BD/KG, Turkey at 1.41 BD/KG, UAE at 1.52 BD/KG), and premium suppliers (Indonesia at 1.56 BD/KG, United Kingdom at 2.09 BD/KG, Malaysia at 2.14 BD/KG).

Based on these findings, India is recommended as the primary direct-import candidate. It offers competitive pricing (0.85 BD/KG) combined with proven high-volume supply capacity (1.47M KG over 5 years — Bahrain's 5th-largest supplier). Bangladesh is recommended as a secondary option worth exploring through a pilot order. However, price differences across tiers may reflect variations in product quality, brand positioning, or product mix, so product sampling and quality assessment should precede any sourcing decision.

---

## File Directory

| File / Folder | Description |
|:---|:---|
| `Code/EDA_Report_Template.ipynb` | Main analysis notebook containing data collection, 
| `Data/Bahrain_import_2021.csv` | Raw import data for 2021. |
| `Data/Bahrain_import_2022.csv` | Raw import data for 2022. |
| `Data/Bahrain_import_2023.csv` | Raw import data for 2023. |
| `Data/Bahrain_import_2024.csv` | Raw import data for 2024. |
| `Data/Bahrain_import_2025.csv` | Raw import data for 2025. |
| `Data/Bahrain_import_clean.csv` | Cleaned and combined dataset (all 5 years, all commodities). |
| `Data/sweet_biscuits_clean.csv` | Filtered dataset for sweet biscuits only (2,412 records). |
| `Presentation/EDA_presentation_Sayed Ali Mahmood` | Presentation slides (PDF format). |
| `README.md` | Project overview and executive summary . |

---

## Data & Data Dictionary

**Source:** Bahrain Open Data Portal (https://www.data.gov.bh) — monthly transaction-level import records published by Bahrain Customs Affairs, covering 2021–2025.

**Scope:** 1.6 million total import records across all commodity categories. Filtered to 2,412 sweet biscuit transactions from 93 origin countries for the focused analysis.

| Feature / Column | Data Type | Source | Description |
|:---|:---|:---|:---|
| Year | int64 | Original | Calendar year the import was recorded (2021–2025). |
| Month | str | Engineered | Calendar month name, standardized from three different formats across yearly files ("January", "01 January", "01-January") into a single clean format using a custom function. |
| Commodity No | str | Original | Harmonized System (HS) commodity code identifying the imported product. Read as string to preserve leading zeros. |
| Commodity | str | Original | Text description of the commodity corresponding to the Commodity No. |
| UN code | str | Original | 2-letter country code of the trading partner (origin of import). |
| Country Name | str | Original | Full name of the trading partner country. |
| Import Value (BD) | float64 | Original | Value of the imported goods in Bahraini Dinars (BHD). |
| Import Value (USA $) | float64 | Original | Value of the imported goods in US Dollars. |
| Import Weight (KG) | float64 | Original | Weight of the imported goods in kilograms. |
| Import Quantity | float64 | Original | Quantity of the imported goods in the unit given by the UM column. |
| UM | str | Original | Unit of measure for Import Quantity (L, KG, T, NO, SQM, CUM, G, MTR). |
| Date | datetime64 | Engineered | Combined Year and Month into a datetime column (set to 1st of each month) for time-series analysis. |

---

## Conclusions & Recommendations

### Key Findings

1. **Growing Market:** Import value and weight grew together over 5 years, confirming genuine demand expansion rather than price inflation. In 2025, weight continued rising while value dipped slightly, suggesting per-kilogram prices are softening — a favorable environment for new sourcing strategies.

2. **Stable Demand:** Sweet biscuits are a year-round staple with a modest Q4-Q1 seasonal uplift (~44% peak-to-trough spread). December and January are the peak months; September is the lowest. Logistics planning is straightforward without extreme seasonal volatility.

3. **Significant Cost Variation:** A three-tier pricing structure exists among the top 10 suppliers: low-cost (Bangladesh 0.54, Iran 0.75, India 0.85 BD/KG), mid-range (1.25–1.52 BD/KG), and premium (1.56–2.14 BD/KG). Supply is heavily concentrated among a few countries, with the top 4 accounting for the majority of imports.

### Recommendations

- **Source from India:** Competitive pricing (0.85 BD/KG) with proven supply reliability (1.47M KG over 5 years).
- **Test Bangladesh:** Lowest cost at 0.54 BD/KG — run a pilot order to assess quality and delivery consistency.
- **Time it right:** Plan bulk shipments for October-November ahead of the December-January peak. Negotiate contracts in September when demand is lowest.
- **Transition gradually:** Start small alongside current suppliers. Scale up once quality and logistics are confirmed.
- **Quality assessment required:** Price differences across tiers may reflect product quality, brand positioning, or product mix variations. Product sampling should precede any sourcing decision.

---

## Important Visualizations

### 1. Value vs Weight Trend (2021–2025)
![Trend Chart](./Scratch/trend_chart.png)

*Import value and weight grew in parallel over 5 years, confirming demand-driven growth. The 2025 divergence (rising weight, falling value) suggests softening prices.*

### 2. Monthly Seasonality Pattern
![Seasonality Chart](./Scratch/seasonality_chart.png)

*December and January are peak months (~9.7–9.8K KG average). September is the lowest (~6.8K KG). The ~44% spread confirms sweet biscuits are a year-round staple with modest seasonality.*

### 3. Top 10 Suppliers by Volume
![Volume Chart](./Scratch/volume_chart.png)

*Sultanate Oman leads at 3.87M KG, followed by UK (3.08M KG) and Saudi Arabia (2.49M KG). Supply is heavily concentrated among the top 4 countries.*

### 4. Cost per KG by Origin Country
![Cost Chart](./Scratch/cost_chart.png)

*A 4x price difference exists across the top 10 suppliers — from Bangladesh (0.54 BD/KG) to Malaysia (2.14 BD/KG). Three clear pricing tiers emerge, with Bahrain's largest suppliers falling in the mid-range.*

---

## Limitations & Areas for Further Research

- **Product granularity:** The HS code "sweet biscuits" covers a broad range — from plain crackers to premium butter cookies. Sub-category analysis at a more granular HS code level would strengthen cost comparisons across countries.

- **Landed cost not captured:** Declared import values do not include freight, insurance, customs duties, or warehousing, which vary significantly by origin country and distance. A full landed-cost analysis is needed before finalizing a sourcing decision.

- **No consumer preference data:** This dataset captures supply-side data only. Understanding whether Bahraini consumers prefer specific brands, origins, or product types would inform whether switching suppliers could affect sales.

- **Supplier reliability unknown:** Import volume data shows what was shipped, not delivery consistency, lead times, defect rates, or minimum order requirements. Direct engagement with potential suppliers is needed to assess operational reliability.

- **Single commodity focus:** This analysis examined only sweet biscuits. A broader procurement review might identify additional product categories where direct import yields even greater savings.

---

## Sources

- Bahrain Open Data Portal — https://www.data.gov.bh — Primary data source
- Bahrain Customs Affairs — https://www.customs.gov.bh — Source authority for trade data
- HS Code Reference — https://www.foreign-trade.com/reference/hscode.htm — Commodity classification reference
- Source 2025: - https://www.data.gov.bh/explore/dataset/import-1-2025/table/?disjunctive.month&sort=-n
- Source 2024: - https://www.data.gov.bh/explore/dataset/import-2024/table/?disjunctive.month&sort=-n
- Source 2023: - https://www.data.gov.bh/explore/dataset/01-import-non-oil-classified-by-commodity-and-country-for-2023/table/?disjunctive.month&disjunctive.country_name
- Source 2022: - https://www.data.gov.bh/explore/dataset/04-import-2022/table/
- Source 2021: - https://www.data.gov.bh/explore/dataset/05-import-2021/table/?sort=-n
