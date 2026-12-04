# Chicago City Spending: Power BI Dashboard

A Power BI report that puts Chicago's vendor payments, contracts and budget side by side, for the City's budget office and procurement managers. Final project for *Data Visualization & Dashboard Design* at Tunis Business School (2026–2027).

## What it found (data as of 25 Nov 2026)

- **$5.22bn** paid to contract vendors this year, **+7.8%** on the same date last year.
- Operating contracts grew **+5.2%** while the recurring budget that funds them fell **1.7%**.
- **1,133** contracts have used 90% or more of their award, worth **$449M**.
- The 10 largest vendors take **27.7%** of procurement spending, up from **22.1%**.

## How it was built

- **Data:** City of Chicago Data Portal, loaded live through its CSV API. Datasets: [Payments](https://data.cityofchicago.org/d/s4vu-giwb), [Contracts](https://data.cityofchicago.org/d/rsxa-ify5), and Budget Ordinance [2025](https://data.cityofchicago.org/d/t59y-fr3k) and [2026](https://data.cityofchicago.org/d/6694-f78c).
- **Cleaning:** in Power Query, 189k contract revisions were collapsed into 90k contracts, department names written many ways were standardised, open-ended contracts were flagged, and the payments and budget were made comparable so they could be set side by side.
- **Model:** a star schema with two fact tables (payments and budget), a marked date table and 56 documented DAX measures.

The full method is in `ChicagoSpending_M4_ProcessDocument.pdf`: every cleaning step, every measure and how it was checked, and every design choice.

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (latest version).
2. Open `ChicagoSpending_M4_Final.pbix`.
3. Optional: click **Refresh** to load the latest data from the portal. Figures may then differ slightly from those above.

## Team

Shayma Khiari · Ameni Jabeur · Amina Romdhane · Achref Khaled. Instructor: Ghada Ben Belgacem.
