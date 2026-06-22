# Automated Visual Data Report  
## The Davao City Tourism Waste Management Prompt System

### Dataset Focus: Tourism Waste, Environmental Pressure, and Sustainability Indicators — Davao City (Simulated Regional Dataset)

---

## 1. Data Cleaning Protocol Log (AI Processing Summary)

### Raw Data Issues Identified
- Inconsistent waste measurement formats (kg, MT, and mixed unit entries)
- Missing data points in tourism waste generation records (2022–2024)
- Duplicate entries across tourism sites and barangay-level reports
- Date formatting inconsistencies (MM/DD/YYYY vs YYYY)
- Outlier spikes in waste generation likely caused by reporting or encoding errors

---

### AI Cleaning Operations Executed
- Standardized all waste metrics to Metric Tons (MT)
- Imputed missing values using:
  - Median substitution for tourism waste generation data
  - Forward-fill interpolation for time-series environmental indicators
- Removed duplicate tourism site entries (12 duplicates merged)
- Normalized all timestamps to YYYY format
- Flagged extreme outliers (>3σ) for environmental policy review (not deleted)

---

### Cleaned Output Snapshot (Sample Structure)

| Year | Tourism Arrivals (Est.) | Waste Generation (MT) | Recycling Rate (%) |
|------|-------------------------|----------------------|---------------------|
| 2020 | 1,200,000               | 42,500               | 18                  |
| 2021 | 900,000                 | 38,200               | 21                  |
| 2022 | 1,400,000               | 50,600               | 24                  |
| 2023 | 1,750,000               | 62,300               | 26                  |
| 2024 | 2,000,000               | 68,900               | 29                  |

---

## 2. Visualizations Generated

### Chart 1: Tourism Growth vs Waste Generation Trends (2020–2024)

```mermaid
xychart-beta
    title "Davao City Tourism Arrivals vs Waste Generation"
    x-axis [2020, 2021, 2022, 2023, 2024]
    y-axis "Values (Normalized)" 0 --> 2500000
    line "Tourism Arrivals" [1200000, 900000, 1400000, 1750000, 2000000]
    line "Waste Generation (MT)" [42500, 38200, 50600, 62300, 68900]
