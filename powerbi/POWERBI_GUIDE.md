# Power BI Dashboard Guide (Phase 3)

File to deliver: `powerbi/Student_Performance_Dashboard.pbix` and an exported PNG of each page in `images/`.

## 1. Load the data
1. Run `01_EDA.ipynb` and `02_ML_Models.ipynb` first. They create `data/students_scored.csv`.
2. Power BI Desktop: **Home > Get data > Text/CSV** > choose `students_scored.csv` > **Transform Data**.
3. In Power Query check the types: numeric columns as Whole Number, `Fail_Probability` as Decimal Number, text columns as Text.
4. Rename the table to `Students`. Close and apply.

## 2. Sorting helper columns (so bands appear in the right order)
In **Table view**, select the column, then **Column tools > Sort by column**:
- `Study_Time` sorted by `studytime`
- `Mother_Education` sorted by `Medu`, `Father_Education` sorted by `Fedu`
- `Risk_Level`: add a column `Risk_Order = SWITCH(Students[Risk_Level], "Low", 1, "Medium", 2, "High", 3)` and sort by it
- `Grade_Band` and `Absences_Band`: add `Grade_Band_Order` / `Absences_Band_Order` the same way

## 3. DAX measures
Create a table for measures (**Home > Enter data**, name it `_Measures`), then **New measure** for each:

```DAX
Total Students = COUNTROWS(Students)

Pass Rate % = DIVIDE(CALCULATE(COUNTROWS(Students), Students[Result] = "Pass"), [Total Students])

Fail Rate % = 1 - [Pass Rate %]

Avg Final Grade = AVERAGE(Students[G3])

Avg Absences = AVERAGE(Students[absences])

Failing Students = CALCULATE(COUNTROWS(Students), Students[Result] = "Fail")

High Risk Students = CALCULATE(COUNTROWS(Students), Students[Risk_Level] = "High")

Avg Grade Change = AVERAGE(Students[Grade_Change])

Avg Fail Probability = AVERAGE(Students[Fail_Probability])
```

## 4. Page layout
Use a plain white background, dark gray titles, and a gray / black palette (View > Themes) to match the documentation.

### Page 1: Executive Overview
| Zone | Visual | Fields |
|------|--------|--------|
| Top row, 5 KPI **Card** visuals | Cards | Total Students, Pass Rate %, Avg Final Grade, Avg Absences, High Risk Students |
| Left | Clustered column chart | Axis: `Subject`; Values: Pass Rate % |
| Middle | Donut chart | Legend: `Result`; Values: Total Students |
| Right | Column chart | Axis: `Grade_Band`; Values: Total Students |
| Bottom | Text box | Analytical commentary (3 to 4 bullet sentences, see section 5) |
| Slicers | Slicer (tile style) | `Subject`, `Gender`, `Area`, `school` |

### Page 2: Drivers of Performance
| Visual | Fields |
|--------|--------|
| Clustered column | Axis: `Study_Time`; Values: Avg Final Grade |
| Clustered column | Axis: `Mother_Education`; Values: Avg Final Grade |
| Column chart | Axis: `failures`; Values: Fail Rate % |
| Line and column | Axis: `Absences_Band`; Values: Avg Final Grade |
| Clustered bar | Axis: `higher`; Values: Pass Rate % |
| Scatter | X: `G2`; Y: `G3`; Legend: `Result` |

### Page 3: At-Risk Students (from the ML model)
| Visual | Fields |
|--------|--------|
| Card | High Risk Students, Avg Fail Probability |
| Stacked column | Axis: `Risk_Level`; Values: Total Students; Legend: `Subject` |
| Table | `Student_ID`, `Subject`, `G1`, `G2`, `failures`, `absences`, `Fail_Probability`, `Risk_Level` (filter Risk_Level = High, sort by Fail_Probability descending; add data bars on `Fail_Probability`) |
| Matrix | Rows: `Study_Time`; Columns: `Risk_Level`; Values: Total Students |

## 5. Commentary text (edit the numbers after you see the real values)
- "X% of students pass the final exam; the pass rate is lower in Math than in Portuguese."
- "Students with previous failures show the highest failure rate, making failures the strongest warning sign."
- "Higher study time and the wish to pursue higher education are linked with better final grades."
- "The model flags N students as high risk, allowing early support before the final exam."

## 6. Formatting checklist
- Same font and font size across all visuals, titles in sentence case.
- Conditional formatting: Pass Rate card in black, red only for Fail-related values.
- Add `Edit interactions` so slicers filter all visuals on the page.
- Tooltip pages are optional.

## 7. Export
**File > Export > Export to PDF**, then take PNGs of each page (**File > Export > Export to PDF** and convert, or use *View > Full screen* and a screenshot) and save them as:
`images/dashboard_page1_overview.png`, `images/dashboard_page2_drivers.png`, `images/dashboard_page3_risk.png`.
Save the Power BI file as `powerbi/Student_Performance_Dashboard.pbix`.
