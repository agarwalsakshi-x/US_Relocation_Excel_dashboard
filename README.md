# 🗺️ U.S. State Relocation Decision Dashboard

An interactive Excel dashboard built to support a **data-driven relocation decision for work**, integrating four independent datasets across all 50 U.S. states into a single, filterable decision-support tool.


## 📌 Project Overview

Relocating for work involves weighing multiple competing factors — affordability, safety, climate, and housing costs. This project consolidates all of those variables into one structured Excel workbook, allowing a user to filter and rank states based on their personal priorities without any manual data re-entry.


## 📂 Datasets Used

| Dataset | Source | What It Covers |
|---|---|---|
| **Cost of Living Index** | Kaggle (MERIC) | Grocery, Housing, Utilities, Transportation, Health, Misc. — indexed across all 50 states |
| **Weather Data** | Collected & cleaned | Seasonal avg temperatures (Spring, Summer, Fall, Winter) + climate classification |
| **Violent Crime Statistics** | U.S. Crime Data | Murder, Assault, and Rape rates per 100,000 residents by state |
| **Housing Index** | Kaggle | Housing cost index by state |

## 🛠️ Excel Features Used

- **Power Query** - imported and cleaned multiple raw data sources
- **XLOOKUP** - dynamically pulls weather and crime data into the Summary layer based on selected state, across sheets
- **Nested IF formulas** - classifies climate type (Warm / Moderate / Cold) based on yearly average temperature thresholds
- **IFERROR** - clean error handling across all cross-sheet lookups
- **SUM / AVERAGE formulas** - computes composite cost-of-living scores across 6 sub-indices per state
- **Pivot Tables** - aggregates and summarizes crime and cost data for comparison
- **Slicers** - enables interactive filtering by state priority (affordability, safety, climate)
- **Dynamic Charts** - visualizes rankings and category breakdowns interactively

## 🗂️ Workbook Structure

| Sheet | Purpose |
|---|---|
| `Cost_of_living` | Raw cost of living index data - all 50 states, 6 sub-categories |
| `Weather_Dataset` | Raw seasonal temperature data + computed yearly avg + climate classification |
| `US_violent_crime` | Raw violent crime rates by state (murder, assault, rape) |
| `Concised Table` | Cleaned, banded summary of cost of living for easy comparison |
| `State Code Mapping` | Lookup table mapping state abbreviations to full names |
| `Summary` | Data integration layer - XLOOKUP pulls across all source sheets based on Dashboard selection |
| `Dashboard` | Interactive front end - slicers, charts, filters, ranked output |
| `Information` | Data sources, bibliography, and video demo link |


## 💡 Key Design Decisions

- **Multi-layer architecture** - raw data sheets are kept separate from the Summary (integration) layer and the Dashboard (presentation) layer, ensuring clean data flow and no manual re-entry
- **Composite scoring** - cost of living ranked across 6 weighted sub-indices (grocery, housing, utilities, transportation, health, miscellaneous)
- **Climate classification logic** - yearly average temperature bucketed into Warm / Moderate / Cold using nested IF thresholds, with emoji indicators for quick visual scanning
- **IFERROR wrappers** - all cross-sheet lookups wrapped in IFERROR to handle missing state data gracefully

## 📊 How to Use

1. Open `US_Relocation Dashboard` in Microsoft Excel (enable macros if prompted)
2. Navigate to the **Dashboard** sheet
3. Use the **slicers** to filter by your priorities — cost of living range, climate preference, crime tolerance
4. The dashboard dynamically updates to show ranked states matching your criteria
5. Click into the **Summary** sheet to see the full data pull for any selected state

## 👥 Team

Built as a group project for **Data Management using Spreadsheets** - Isenberg School of Management, UMass Amherst (Spring 2025)

## 🔗 Video Demo

[Watch the dashboard walkthrough](https://drive.google.com/file/d/13OcNBFAWx4IQDdtMtq8EE0O940CudMCg/view?usp=drive_link)
