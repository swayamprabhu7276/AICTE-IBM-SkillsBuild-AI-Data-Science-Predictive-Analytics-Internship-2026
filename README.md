# AICTE–IBM SkillsBuild AI, Data Science & Predictive Analytics Internship (2026)

Structured project workspace documenting completed masterclasses, cleaned datasets, spreadsheet analytics, and reports.

---

## Repository Structure

```text
.
├── README.md
└── Masterclass1/
    ├── Masterclass1_Workbook.pdf                  # Original Masterclass 1 instructions (6 Laps, 18 Prompts)
    ├── F1_Race_Intelligence_Dataset.xlsx          # Original raw dataset (untouched)
    ├── F1_Race_Intelligence_Dataset_Completed.xlsx# Completed workbook with all 5 tabs, formulas & chart
    └── Masterclass1_Report.md                     # Full responses for Prompts 01–18
```

---

## Masterclass 1 — *Lights Out: Reading the Race Data*

### Objective & Scenario
Acting as the data team for **Scuderia Rossa**, inspect raw Formula 1 race results across four seasons (**2022–2025**, 22 rounds per season, 20 drivers), audit and clean every data-quality defect in a separate working tab, summarize Constructors' performance and team metrics, visualize the results in team colours, and define measurable business questions for **Masterclass 2** (which connects Python directly to the workbook).

---

### Completed Workbook Tabs (`Masterclass1/F1_Race_Intelligence_Dataset_Completed.xlsx`)

| Tab | Description |
|---|---|
| `Race_Data` | Untouched raw copy of the original dataset (**1,776** data rows × **30** columns, `A`–`AD`) |
| `Race_Data_Clean` | Cleaned dataset (**1,760** data rows = 88 races × 20 drivers × **31** columns, `A`–`AE`), including live `Podium` formula in `AE` |
| `Championship_View` | Live `SUMIFS` Constructors' table (`A1:K5`, no grand totals) + season winners summary + styled line chart (*Constructors' points by season*) |
| `Pit_Wall_Notes` | Live `COUNTIFS` / `SUMIFS` table for Scuderia Rossa (`A1:E5`) + Prompt 16 observations, hypotheses, and recommendations |
| `Business_Questions` | 12 measurable questions across 4 categories (`A1:C13`) + Top 3 priorities for next season (`A16:C19`) |

---

### 7-Point Data Quality Audit & Cleaning Summary

| # | Issue | Raw Count (`Race_Data`) | Post-Clean Count (`Race_Data_Clean`) | Fix Applied |
|---|---|---:|---:|---|
| 1 | Duplicate rows | **16** extra rows | **0** | Removed exact duplicates (`1,776 → 1,760` rows) |
| 2 | Inconsistent `Team` names | **22** rows (21 raw values) | **0** (10 teams) | Standardized Scuderia Rossa aliases to `"Scuderia Rossa"`; Title Case others keeping `"GP"` uppercase |
| 3 | Capitals / spaces in `Driver` & `Weather` | **20** driver (10 case + 10 trailing spaces), **25** weather | **0** (20 drivers, 3 weather values) | Trimmed whitespace and applied Title Case |
| 4 | Wrong-format / impossible `Race_Date` | **21** rows | **0** | Replaced invalid/text dates using valid date from the matching `Race_ID`; formatted as `yyyy-mm-dd` |
| 5 | Numbers stored as text | **14** `Points`, **9** `Fastest_Lap_Sec` *(8 post-dedup)* | **0** | Converted `"25 pts"` → numeric points and `"1:48.624"` → total seconds |
| 6 | Impossible numeric values | **5** `Top_Speed_KPH` > 400, **4** negative `Laps_Completed`, **6** `Avg_Pit_Stop_Sec` (< 1 s or > 30 s) | **0** | Divided speeds > 400 by 10; applied `ABS()` to negative laps; cleared unbelievable pit-stop times |
| 7 | Expected blank cells | **22** `Track_Temp_C`, **29** `Avg_Pit_Stop_Sec` | **22** `Track_Temp_C`, **34** `Avg_Pit_Stop_Sec` | Kept blank intentionally (no invented data; includes 6 cleared impossible pit-stop times) |

**Sanity checks passed:**
- Total `Points` per season = exactly **2,222** for 2022, 2023, 2024, and 2025 (22 races × 101 points).
- Live `Podium` formula (`=IF(AND(ISNUMBER(R2),R2>=1,R2<=3),1,0)`) sums to **264** (= 88 races × 3 podiums).
- Zero duplicate `(Race_ID, Driver)` pairs remain.

---

### Key Results (2022–2025)

#### Constructors' Championship & Scuderia Rossa Pit Wall Summary

| Season | Champion | Champion Pts | Scuderia Rossa Finish | Gap | SR Poles | SR Wins | SR Podiums | SR Points |
|---:|---|---:|---|---:|---:|---:|---:|---:|
| 2022 | Azure Bull Racing | 781 | 2nd | -143 | 9 | 6 | 26 | 638 |
| 2023 | Azure Bull Racing | 803 | 2nd | -363 | 2 | 0 | 15 | 440 |
| 2024 | Papaya Racing | 679 | 3rd | -187 | 8 | 4 | 14 | 492 |
| 2025 | **Scuderia Rossa** | **652** | **1st (Champion)** | **0** | **12** | **8** | **27** | **652** |

#### Story Highlights (Prompt 16)
- **2023 slump:** Scuderia Rossa dropped from 638 pts (6 wins, 26 podiums) to 440 pts (0 wins, 15 podiums), barely holding 2nd (+5 pts over Silver Star Motorsport's 435).
- **2024 rebound overtaken:** Points climbed to 492 (+52) with 4 wins and 8 poles, but Papaya Racing surged from 255 to 679 pts (+424) to claim the title.
- **2025 title breakthrough:** Scuderia Rossa posted four-year highs across poles (12), wins (8), podiums (27), and points (652), beating Papaya Racing by **83 pts**.
- **Top takeaway:** Competitive swings are steep (Azure Bull dropped 803 → 534 → 437 pts after 2023), so protecting pole-to-win conversion and sustaining development speed are critical.

#### Styled Chart Specification (`Championship_View`, Prompt 14)
- **Title:** `Constructors' points by season`
- **Background:** `#141414` · **Text:** `#F2F0EC` · **Gridlines:** `#2B2B2B`
- **Scuderia Rossa:** `#DC0000`, 4px line with circle markers (rendered on top)
- **All other teams:** `#8C8C8C`, 2px line, no markers

---

### Top 3 Business Questions for Masterclass 2 (Prompt 18)

1. **Performance:** *How did Scuderia Rossa's average `Quali_Gap_To_Pole_Sec` and `Finish_Position` change by `Season` on `Permanent` vs. `Street` circuits?* — Guides next season's aerodynamic and suspension focus.
2. **Strategy and pit stops:** *Which `Tyre_Strategy` yields the lowest `Avg_Lap_Time_Sec` and highest average `Points` per race on `Permanent` vs. `Street` circuits in `Dry` weather?* — A zero-hardware lever that directly impacts race wins and points.
3. **Reliability and conditions:** *What is Scuderia Rossa's DNF rate by `Status` category compared with Azure Bull, Papaya Racing, and Silver Star Motorsport?* — Directs engineering toward the single largest preventable point loss.

Full prompt-by-prompt answers, formulas, and tables are available in [Masterclass1/Masterclass1_Report.md](Masterclass1/Masterclass1_Report.md).

---

### Validation
- Recalculated with **Microsoft Excel** — **0 formula errors** across all 5 sheets.
- All formula cached values are saved inside the `.xlsx` so `pandas.read_excel()` / `openpyxl(..., data_only=True)` in Masterclass 2 reads real numeric results (`Podium` sum = `264`, `K5` = `652`, `Pit_Wall_Notes` exact).
- Chart exported from Excel and visually inspected for exact colors, line weights, markers, and non-overlapping text.

---

### How to Use
- **Excel / LibreOffice:** Open [Masterclass1/F1_Race_Intelligence_Dataset_Completed.xlsx](Masterclass1/F1_Race_Intelligence_Dataset_Completed.xlsx) directly.
- **Google Sheets:** Upload the completed `.xlsx` to Google Drive and open with Google Sheets — all tabs, cleaned data, and live formulas convert cleanly.
- **Python (Masterclass 2):** Read `Race_Data_Clean` directly with `pandas.read_excel("Masterclass1/F1_Race_Intelligence_Dataset_Completed.xlsx", sheet_name="Race_Data_Clean")`.
