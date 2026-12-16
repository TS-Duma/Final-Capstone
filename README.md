# Sizwe Coffee: where should the next R5 million go?
 
Final capstone for the **Witle Academy Data Analytics Bootcamp** (November 2026). The brief: Sizwe Coffee (Pty) Ltd grew revenue 8.8% to R480.0m in FY2025, yet gross margin fell and the overdraft was drawn twice. Find out what is happening, then recommend where R5m should go.
 
**Tools:** Databricks (PySpark and Spark SQL), Power BI (DAX, Power Query), Excel, Python.
 
## Recommendation
 
Release **R5.0m in two tranches of R2.5m** to win about **88 new Subscription customers**. Base case: payback in **1.8 years**, NPV **R6.0m** (12%), R15.4m of contribution over five years. The downside case does not pay back in five years, which is why the money is staged and gated. In parallel, recover the **R32.7m** that wholesale customers hold beyond their payment terms.
 
## What the data shows
 
| Question | Finding |
|---|---|
| Why did gross margin fall from 34.7% to 33.0%? | **Mix, not discounting.** Bulk Commercial (19.9% margin) rose from 25.0% to 33.6% of sales. Discounts were 5.1% of list value in both years. |
| Why did cash run short? | Wholesale terms doubled from 30 to 60 days on 1 January 2024, and customers then paid at about 85 days. Debtors rose R28.3m to R88.6m (R23.0m of that is slower collection). |
| What does gross margin hide? | Wholesale carries R30.2m of listing fees, promotions, sales team and debtor financing outside COGS. Subscription carries R3.7m. |
| Which part is better? | **Subscription**: fully-loaded contribution margin (FLCM) of 21.2% against 14.9% for Wholesale, with closing debtor days of 1.9 against 95.6 for Wholesale. |
| What limits growth? | Winning customers: best year on record is 90 new subscribers, 2024 stands at 59. The plan needs 88. |
 
**FLCM** = (gross profit - listing fees - trade promotions - sales team - distribution and warehousing - debtor financing) / revenue.
 
Wholesale remains the largest profit pool (R50.0m contribution); the proposal changes where *new* growth goes and does not shrink it.
 
## Repository map
 
| Path | Contents |
|---|---|
| `docs/06_board_paper.pdf` | Board paper (3 pages) |
| `docs/phases/` | Written answers for Phases 1 to 4 (scope and data quality, margin diagnosis, cash, venture case) |
| `docs/figures/` | ERD and charts |
| `docs/07_speaker_notes.md` | 15-minute script, timings, audience notes |
| `presentation/07_presentation.pptx` | 11-slide deck with native charts |
| `sql/02_analysis.sql` | Every query, commented, in Databricks SQL, in phase order |
| `notebooks/03_analysis.ipynb` | PySpark notebook for Phases 1 to 4 |
| `model/04_model.xlsx` | Venture model: assumptions on their own sheet, live formulas, three scenarios |
| `powerbi/` | Dashboard kit: Power Query, DAX, TMDL script, theme, report spec, PBIP project |
| `data/` | Where to put the (confidential) CSVs |
 
## How to reproduce
 
**1. Data.** Place the CSVs in `data/` (see `data/README.md`).
 
**2. Databricks (SQL and notebook).**
- Upload the CSVs to a Unity Catalog Volume, e.g. `/Volumes/main/sizwe/raw/`.
- `sql/02_analysis.sql`: import as a Databricks notebook; cell 0 loads the CSVs as typed views. Change the Volume path if yours differs.
- `notebooks/03_analysis.ipynb`: set `BASE` in the first cell and run all cells. Assumptions (financing rate, ramp, attrition) are in cell 0b only.
 
**3. Power BI.**
- Easiest route: open a new Power BI Desktop file, open **TMDL view**, paste `powerbi/model_script.tmdl` and apply, set `FolderPath` to your CSV folder, refresh. Then build the pages from `powerbi/report_spec.md`.
- Alternative: paste `powerbi/queries.pq` into blank queries, then add relationships, calculated tables and columns, and the measures from `powerbi/measures_raw_csv.dax`.
- Check figures: run the `EVALUATE` check query at the end of the DAX file. Revenue FY25 should read R480,000,023.35.
 
**4. Excel model.** Open `model/04_model.xlsx`. Change any yellow cell on the *Assumptions* sheet and everything recalculates.
 
## Assumptions and limits
 
These are **not in the data** and are flagged where used: the 11% financing rate (the ledger has no debt balances); the cost to win a subscriber (R44.5k, derived from sales-team cost and onboarding history); year-1 ramp (60%) and annual attrition (10%). The data shows no churn at all, which cannot be true of any customer base.
 
Data-quality findings (see `docs/phases/phase1_understand_the_business.md`): R4.8m of listing fees is not posted to the general ledger; 102 subscribers order before their recorded onboarding date; one unbalanced GL journal (R14,820); 23 supplier payments (R3.7m) have no matching invoice.
 
Distribution and warehousing cost is allocated by kilograms shipped. Allocated by order count the Subscription advantage narrows from 6.3 to 2.1 points; the case still pays back in 2.0 years.
 
## Testing status (honest note)
 
- The SQL parses as Databricks SQL, and the same logic was run in SQLite against the data.
- The notebook was run end to end in local PySpark 3.5 and reproduces the figures above. It has not been run on a Databricks workspace.
- The Power BI files (DAX, Power Query, TMDL script, PBIP project) were not run in Power BI Desktop. Use the check query to confirm the numbers after loading.
 
## Author
 
Thobile Siyabonga Duma.
 
 
