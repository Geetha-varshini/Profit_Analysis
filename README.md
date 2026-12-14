# PRDA – 01: Profit Analysis

## Project Overview
This project analyzes financial performance across **50 startups** operating in **California, Florida, and New York** to determine how expenditure allocation across Research & Development (`RD_Spend`), `Administration`, and `Marketing_Spend` impacts net `Profit`.

## Key Dashboard KPIs
| Metric | Value |
| :--- | :--- |
| **Total Startups** | 50 |
| **Total Profit** | 5.60M |
| **Total R&D Spend** | 3.69M |
| **Total Administration Spend** | 6.07M |
| **Total Marketing Spend** | 10.55M |

## Tools & Workflow
- **Power Query:** Cleaned and standardized numeric spend and profit fields along with state categories.
- **DAX Modeling:** Created KPI summary cards for Total Startups, Total Profit, Total R&D Spend, Total Administration Spend, and Total Marketing Spend.
- **Power BI Visualization:** Built an interactive dashboard featuring a `State` slicer, three scatter plots comparing expenditure categories against Profit, and a horizontal bar chart ranking Profit by State.

## Key Insights
- **R&D Spend Drives Profitability (`RD_Spend vs Sum of Profit`):** Exhibits the strongest positive linear relationship with Profit across all three states, delivering the highest return despite having the lowest cumulative spend (`3.69M`).
- **Marketing Spend Amplifies Growth (`Marketing_Spend vs Sum of Profit`):** Shows a positive upward correlation with Profit, though with wider dispersion than R&D (`10.55M` total spend).
- **Administration Spend is Fixed Overhead (`Administration vs Profit`):** Displays no direct linear correlation with Profit (`6.07M` total spend), confirming that higher administrative overhead does not drive higher returns.
- **Regional Performance (`Profit by State`):** New York leads cumulative profit slightly, followed closely by Florida and California, showing that capital allocation matters more than location.

## Recommendations
- **Prioritize R&D Investment:** Direct incremental growth capital toward R&D initiatives, which consistently yield the highest profit lift.
- **Optimize Marketing ROI:** Audit marketing campaigns (`10.55M`) to focus spend on high-converting channels aligned with R&D product launches.
- **Keep Administration Lean:** Control administrative overhead (`6.07M`) through process automation and redirect savings into R&D.

## Repository Contents
- `Profit_Analytics.pbix` — Power BI dashboard file
- `Profit_Analytics.png` — Dashboard screenshot
- `PRDA_01_Profit_Analysis_Report.docx` — Written insights and recommendations report
- `PRDA_01_Profit_Analysis_Presentation.pptx` — Project presentation deck
