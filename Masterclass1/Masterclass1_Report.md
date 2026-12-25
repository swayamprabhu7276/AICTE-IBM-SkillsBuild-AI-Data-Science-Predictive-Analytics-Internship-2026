# Masterclass 1 — Lights Out: Reading the Race Data

Complete walkthrough and answers for all 18 prompts in [Masterclass1_Workbook.pdf](Masterclass1_Workbook.pdf), paired with the completed spreadsheet [F1_Race_Intelligence_Dataset_Completed.xlsx](F1_Race_Intelligence_Dataset_Completed.xlsx).

The original file [F1_Race_Intelligence_Dataset.xlsx](F1_Race_Intelligence_Dataset.xlsx) was left completely untouched.

---

## Workbook Tabs Created

| Tab | Contents |
|---|---|
| `Race_Data` | Untouched raw copy (1,776 data rows × 30 columns, `A`–`AD`) |
| `Race_Data_Clean` | Cleaned dataset (1,760 data rows × 31 columns, `A`–`AE`, including live `Podium` formula in `AE`) |
| `Championship_View` | Live `SUMIFS` Constructors' Championship table (`A1:K5`, no grand totals) + styled line chart (*Constructors' points by season*) + season winners summary |
| `Pit_Wall_Notes` | Live Scuderia Rossa 2022–2025 formulas (`A1:E5`) + Prompt 16 story, hypotheses, and recommendations |
| `Business_Questions` | 12 measurable questions (`A1:C13`) + Top 3 priorities for next season (`A16:C19`) |

---

## Lap 1 — Set Up

### Prompt 01 — Get oriented
1. **What this dataset helps a racing team decide:** It tracks every driver's weekend from Friday long-run pace through qualifying, pit strategy, overtaking, reliability, and finishing points across four seasons (2022–2025). Scuderia Rossa can use it to compare qualifying vs. race pace, evaluate pit-stop execution and tyre strategies, monitor DNF causes, benchmark both drivers, and identify where points are won or lost against rival constructors.
2. **Rows and columns (raw):** **1,776 data rows** (1,777 including the header row) and **30 columns** (`A`–`AD`). Because there are 4 seasons × 22 rounds × 20 drivers = **1,760** expected rows, the 16 extra rows immediately point to duplicates.
3. **Three things to check before trusting it:**
   - **Duplicates:** Check for repeated driver-race rows that would double-count points and wins.
   - **Inconsistent names, dates, and formats:** Verify team/driver/weather spelling and capitalization, check for invalid/text dates, and confirm numeric columns do not contain text strings like `"25 pts"` or `"1:31.420"`.
   - **Missing and impossible values:** Check for negative laps, impossible top speeds (> 400 km/h), unbelievable pit-stop times (< 1 s or > 30 s), and blank cells.

---

## Lap 2 — Understand the Data

### Prompt 02 — Explain every column

| Col | Column | What it represents | Type | Known | One decision a racing team could make with it |
|---|---|---|---|---|---|
| A | `Race_ID` | Unique identifier for each Grand Prix (e.g., `2022-R01`) | Identifier | Before | Group and join all drivers competing in the exact same race |
| B | `Season` | Championship year (2022–2025) | Number (year) | Before | Track multi-year development trends and budget impact |
| C | `Round` | Race sequence number within the season (1–22) | Number | Before | Measure early-season vs. late-season upgrade momentum |
| D | `Race_Date` | Calendar date of the race | Date | Before | Order events chronologically and check spacing between upgrades |
| E | `Grand_Prix` | Official name of the Grand Prix | Category | Before | Target setup preparation for specific high-value events |
| F | `Circuit` | Track name | Category | Before | Reuse circuit-specific baseline setups across seasons |
| G | `Country` | Host country | Category | Before | Plan logistics, travel, and regional testing windows |
| H | `Circuit_Type` | `Permanent` or `Street` | Category | Before | Allocate aero/suspension development by track type |
| I | `Weather` | Track weather condition (`Dry`, `Mixed`, `Wet`) | Category | Before* | Select dry vs. wet tyre allocations and strategy plans |
| J | `Air_Temp_C` | Ambient air temperature (°C) | Number | Before* | Tune engine cooling levels |
| K | `Track_Temp_C` | Track surface temperature (°C) | Number | Before* | Predict tyre warm-up and thermal degradation |
| L | `Team` | Constructor/team name | Category | Before | Benchmark Scuderia Rossa against each rival constructor |
| M | `Driver` | Driver name | Category | Before | Compare teammate execution and plan driver lineups |
| N | `Car_No` | Permanent car number | Identifier | Before | Distinguish specific chassis/entries cleanly |
| O | `Practice_Long_Run_Rank` | Ranking from Friday long-run simulations | Number | Before | Estimate race pace relative to rivals before qualifying |
| P | `Grid_Position` | Starting position on the race grid | Number | Before | Choose aggressive vs. conservative start/first-stint strategy |
| Q | `Quali_Gap_To_Pole_Sec` | Seconds behind pole position in qualifying | Number | Before | Prioritize one-lap aero/qualifying performance upgrades |
| R | `Finish_Position` | Classified finishing position (blank if DNF) | Number | After | Evaluate overall weekend execution |
| S | `Status` | `Finished` or DNF cause (`Collision`, `Mechanical`, `Power Unit`, `Hydraulics`) | Category | After | Direct engineering effort toward the top failure modes |
| T | `Points` | Championship points scored in the race | Number | After | Measure Constructors' Championship standing and targets |
| U | `Laps_Completed` | Number of laps the driver completed | Number | After | Quantify lost race distance from DNFs |
| V | `Total_Laps` | Scheduled race distance in laps | Number | Before | Plan fuel load and pit-window lap targets |
| W | `Positions_Gained` | Grid position minus finish position (blank if DNF) | Number | After | Assess racecraft and strategy gains vs. qualifying |
| X | `Overtakes` | On-track overtakes completed | Number | After | Evaluate straight-line speed and track overtaking difficulty |
| Y | `Pit_Stops` | Number of pit stops made | Number | After | Compare 1-stop, 2-stop, and multi-stop race outcomes |
| Z | `Avg_Pit_Stop_Sec` | Average stationary pit-stop time in seconds | Number | After | Set pit-crew training benchmarks vs. fastest teams |
| AA | `Tyre_Strategy` | Sequence of tyre compounds used (e.g., `S-M`, `M-H-M`) | Category | After | Choose the fastest baseline compound sequence per track |
| AB | `Fastest_Lap_Sec` | Driver's fastest lap time in seconds | Number | After | Benchmark peak race pace against rivals |
| AC | `Avg_Lap_Time_Sec` | Driver's average race lap time in seconds | Number | After | Measure sustained stint pace and tyre management |
| AD | `Top_Speed_KPH` | Peak speed trap figure (km/h) | Number | After | Tune wing/drag level for straights vs. corners |

*\*Forecast/start-of-race conditions can be estimated before lights out, though final observed values reflect race conditions.*

### Prompt 03 — Group the columns

| Group | Columns |
|---|---|
| **Race context** | `Race_ID`, `Season`, `Round`, `Race_Date`, `Grand_Prix`, `Circuit`, `Country`, `Circuit_Type`, `Total_Laps` |
| **Conditions** | `Weather`, `Air_Temp_C`, `Track_Temp_C` |
| **Team and driver** | `Team`, `Driver`, `Car_No` |
| **Before the race** | `Practice_Long_Run_Rank`, `Grid_Position`, `Quali_Gap_To_Pole_Sec` |
| **Race result** | `Finish_Position`, `Status`, `Points`, `Laps_Completed`, `Positions_Gained`, `Podium` *(added in Lap 5)* |
| **Strategy and pace** | `Overtakes`, `Pit_Stops`, `Avg_Pit_Stop_Sec`, `Tyre_Strategy`, `Fastest_Lap_Sec`, `Avg_Lap_Time_Sec`, `Top_Speed_KPH` |

---

## Lap 3 — Audit (Raw `Race_Data`: 1,776 rows)

### Prompt 04 — 7-Point Data Quality Audit

| # | Problem type | Column(s) | Raw count | Example value(s) | Why it would mislead the team | Suggested fix |
|---|---|---|---:|---|---|---|
| 1 | Duplicate rows | All (`A:AD`) | **16 extra rows** | `2022-R08`, Liam Foster (×2); `2022-R10`, Oliver Grant (×2) | Double-counts points, podiums, and wins in totals and averages | `Data > Data cleanup > Remove duplicates` (with header row) |
| 2 | Inconsistent team names | `Team` (`L`) | **22 rows** (21 unique raw values instead of 10) | `"S. Rossa"`, `"Scuderia Rosa"`, `"scuderia rossa"`, `"NAVY WINGS GP"` | Splits one constructor across multiple rows in pivot tables and charts, understating Scuderia Rossa's points | Standardize Scuderia Rossa aliases to `"Scuderia Rossa"`; Title Case others keeping `"GP"` uppercase |
| 3 | Inconsistent capitals / extra spaces | `Driver` (`M`), `Weather` (`I`) | **20 driver rows** (10 case + 10 trailing spaces), **25 weather rows** | `"luca moretti"`, `"Liam Foster  "`, `"DRY"`, `"mixed"` | Splits drivers (34 raw values instead of 20) and weather (7 raw values instead of 3) in filters and summaries | Trim whitespace + Title Case |
| 4 | Wrong format / impossible dates | `Race_Date` (`D`) | **21 rows** (17 unique text strings) | `"19-06-2022"`, `"30-02-2023"`, `"2025-13-07"` | Breaks chronological sorting, time-series charts, and date formulas | Pull the valid Excel date from another row with the same `Race_ID` and format as `yyyy-mm-dd` |
| 5 | Numbers stored as text | `Points` (`T`), `Fastest_Lap_Sec` (`AB`) | **14 `Points`**, **9 `Fastest_Lap_Sec`** *(8 after dedup)* | `"15 pts"`, `"2 pts"`, `"1:48.624"` | Spreadsheets ignore text inside `SUM`/`AVERAGE`, silently undercounting championship points and skewing lap-time stats | Strip `" pts"` to numeric points; convert `m:ss.sss` to total seconds |
| 6 | Impossible numeric values | `Top_Speed_KPH` (`AD`), `Laps_Completed` (`U`), `Avg_Pit_Stop_Sec` (`Z`) | **5 speeds**, **4 laps**, **6 pit stops** | `3253.0` km/h, `-24` laps, `0.0` s, `0.4` s, `45.2` s | Severely distorts average top speed, total distance completed, and pit-crew benchmarks | Divide speeds > 400 by 10; apply `ABS()` to negative laps; blank pit stops `< 1` or `> 30` s |
| 7 | Blank cells | `Track_Temp_C` (`K`), `Avg_Pit_Stop_Sec` (`Z`) | **22 `Track_Temp_C`**, **29 `Avg_Pit_Stop_Sec`** *(+5–6 after clearing bad pit stops)* | Empty cell | Leaving them out silently lowers sample sizes; filling with `0` or invented averages corrupts real correlations | Keep blank (do not invent data); note DNFs with `Pit_Stops = 0` account for 13 of the 29 raw pit-stop blanks |

*(Other expected blanks observed: 100 raw `Finish_Position` / `Positions_Gained` on DNFs, and 2 `Fastest_Lap_Sec` / `Avg_Lap_Time_Sec` on Lap-1 collision DNFs with 0 laps completed.)*

### Prompt 05 — How to verify all 7 checks yourself

| # | Problem | Quickest spreadsheet check (Google Sheets / Excel) |
|---|---|---|
| 1 | Duplicate rows | Helper column `=COUNTIFS($A$2:$A$1777,A2,$M$2:$M$1777,M2)>1`, or `=COUNTA(A2:A1777)-COUNTA(UNIQUE(A2:AD1777))` (Google Sheets) |
| 2 | Inconsistent `Team` | Click filter on `L` (`Team`) to inspect unique items, or run `=COUNTA(UNIQUE(L2:L1777))` (should be **10**, raw shows **21**) |
| 3 | Capitals / extra spaces in `Driver` & `Weather` | Filter `M` and `I`, or use `=COUNTIF(M2:M1777,"*  ")` for trailing spaces and `=COUNTA(UNIQUE(I2:I1777))` for weather (**3** clean vs **7** raw) |
| 4 | Bad `Race_Date` | `=SUMPRODUCT(--NOT(ISNUMBER(D2:D1777)))` counts text/non-date cells (raw = **21**) |
| 5 | Numbers stored as text | Press `Ctrl+F` for `pts` in column `T` (`=COUNTIF(T2:T1777,"*pts*")`) and `:` in column `AB` (`=COUNTIF(AB2:AB1777,"*:*")`) |
| 6 | Impossible values | `=COUNTIF(AD2:AD1777,">400")`, `=COUNTIF(U2:U1777,"<0")`, `=COUNTIF(Z2:Z1777,"<1")+COUNTIF(Z2:Z1777,">30")` *(note: `COUNTIF` ignores blanks)* |
| 7 | Blanks in `Track_Temp_C` & `Avg_Pit_Stop_Sec` | `=COUNTBLANK(K2:K1777)` and `=COUNTBLANK(Z2:Z1777)` |

---

## Lap 4 — Clean (Applied to `Race_Data_Clean`)

### Menu fixes
1. **Remove duplicates** (with header row): removed **16 exact duplicate rows** (`1,776 → 1,760` data rows = 88 races × 20 drivers).
2. **Trim whitespace**: removed leading/trailing/double spaces across text fields (**10 driver cells** fixed).

### Helper-column formulas (paste in `AE2`, fill down, Paste Values over target column, clear `AE`)

- **Prompt 06 — Fix team names (`L2`):**
  ```excel
  =IF(OR(LOWER(TRIM(L2))="s. rossa",LOWER(TRIM(L2))="scuderia rosa",LOWER(TRIM(L2))="scuderia rossa"),"Scuderia Rossa",SUBSTITUTE(PROPER(TRIM(L2))," Gp"," GP"))
  ```
  *Simple explanation:* First checks if the row is any spelling variant of Scuderia Rossa and returns `"Scuderia Rossa"`. Otherwise, trims extra spaces, converts to Title Case with `PROPER`, and restores `" GP"` to uppercase `"GP"`.

- **Prompt 07 — Fix drivers (`M2`) and weather (`I2`):**
  ```excel
  =PROPER(TRIM(M2))
  =PROPER(TRIM(I2))
  ```

- **Prompt 08 — Repair `Race_Date` (`D2`, matching `Race_ID` in `A2`):**
  ```excel
  =IF(ISNUMBER(D2),D2,INDEX($D$2:$D$1761,MATCH(1,INDEX(($A$2:$A$1761=A2)*ISNUMBER($D$2:$D$1761),0),0)))
  ```
  *(In Google Sheets, press `Ctrl+Shift+Enter` or wrap with `ARRAYFORMULA`, or simply use `=IF(ISNUMBER(D2),D2,FILTER($D$2:$D$1761,$A$2:$A$1761=A2,ISNUMBER($D$2:$D$1761)))` wrapped in `INDEX(...,1)`.)*  
  Then select column `D` → **Format > Number > Custom date and time** (or `yyyy-mm-dd`).

- **Prompt 09 — Turn text into numbers:**
  - `Points` (`T2`):
    ```excel
    =IF(T2="","",IF(ISNUMBER(T2),T2,VALUE(TRIM(SUBSTITUTE(LOWER(T2),"pts","")))))
    ```
  - `Fastest_Lap_Sec` (`AB2`):
    ```excel
    =IF(AB2="","",IF(ISNUMBER(AB2),AB2,ROUND(VALUE(LEFT(AB2,FIND(":",AB2)-1))*60+VALUE(MID(AB2,FIND(":",AB2)+1,10)),3)))
    ```

- **Prompt 10 — Fix impossible values:**
  - `Top_Speed_KPH` (`AD2`): `=IF(AD2="","",IF(AD2>400,AD2/10,AD2))`
  - `Laps_Completed` (`U2`): `=IF(U2="","",ABS(U2))`
  - `Avg_Pit_Stop_Sec` (`Z2`): `=IF(Z2="","",IF(OR(Z2<1,Z2>30),"",Z2))`

### Prompt 11 — Post-cleaning 7-point re-audit (`Race_Data_Clean`, 1,760 rows)

| Check | Remaining issues | Notes |
|---|---|---|
| 1. Duplicate rows | **0** | 0 exact duplicates, 0 duplicate `(Race_ID, Driver)` pairs |
| 2. Inconsistent `Team` | **0** | Exactly 10 standardized teams |
| 3. Capitals / spaces in `Driver` & `Weather` | **0** | Exactly 20 drivers, 3 weather values (`Dry`, `Mixed`, `Wet`) |
| 4. Bad `Race_Date` | **0** | All 1,760 cells are true Excel dates (`yyyy-mm-dd`) |
| 5. Numbers stored as text | **0** | All `Points` and non-blank `Fastest_Lap_Sec` are numeric |
| 6. Impossible values | **0** | `Top_Speed_KPH`: 268.1–357.3; `Laps_Completed`: ≥ 0; `Avg_Pit_Stop_Sec`: all within 1–30 s |
| 7. Expected blanks | `Track_Temp_C`: **22**, `Avg_Pit_Stop_Sec`: **34** | Preserved intentionally (28 post-dedup blanks + 6 cleared impossible values); no data invented |

*(Sanity check: total points in each of 2022, 2023, 2024, and 2025 equals exactly **2,222 pts** = 22 races × 101 points per race.)*

---

## Lap 5 — Explore

### Prompt 12 — `Podium` column (`AE`)
Formula placed in `AE2:AE1761` in `Race_Data_Clean`:
```excel
=IF(AND(ISNUMBER(R2),R2>=1,R2<=3),1,0)
```
Quick verification: `=SUM(Race_Data_Clean!AE2:AE1761)` = **264** (= 88 races × 3 podiums per race).

### Prompt 13 — Championship view (pivot table clicks & winners)
To create a native Pivot Table in Google Sheets / Excel:
1. Select `Race_Data_Clean!A1:AE1761` → **Insert > Pivot table** → New sheet.
2. **Rows:** Add `Season` (untick *Show totals*).
3. **Columns:** Add `Team` (untick *Show totals*).
4. **Values:** Add `Points` summarized by **SUM**.

*(Implemented in `Championship_View` using live `SUMIFS` so it recalculates identically in both Excel and Google Sheets with no broken pivot cache.)*

| Season | Champion | Points | Scuderia Rossa | SR Position | Gap to Champion |
|---:|---|---:|---:|---:|---:|
| 2022 | **Azure Bull Racing** | 781 | 638 | 2nd | -143 |
| 2023 | **Azure Bull Racing** | 803 | 440 | 2nd | -363 |
| 2024 | **Papaya Racing** | 679 | 492 | 3rd | -187 |
| 2025 | **Scuderia Rossa** | 652 | **652** | **1st** | **0** |

### Prompt 14 — Styled line chart (*Constructors' points by season*)
Exact Google Sheets Chart Editor clicks (already applied natively to the chart in `Championship_View`):
1. Select the pivot table → **Insert > Chart** → **Setup > Chart type > Line chart**.
2. **Customize > Chart style:** Background color `#141414`.
3. **Customize > Chart & axis titles:** Title `"Constructors' points by season"`, color `#F2F0EC`.
4. **Customize > Series:**
   - Select **Scuderia Rossa**: Line color `#DC0000`, Thickness `4px`, Point size `7px` (Circle).
   - Select each other team: Line color `#8C8C8C`, Thickness `2px`, Point size `None`.
5. **Customize > Legend / Horizontal axis / Vertical axis:** Text color `#F2F0EC`.
6. **Customize > Gridlines and ticks:** Major gridline color `#2B2B2B`.

### Prompt 15 — `Pit_Wall_Notes` formulas & results
Seasons `2022`–`2025` in `A2:A5`:
- `B2` (Poles): `=COUNTIFS(Race_Data_Clean!$B$2:$B$1761,$A2,Race_Data_Clean!$L$2:$L$1761,"Scuderia Rossa",Race_Data_Clean!$P$2:$P$1761,1)`
- `C2` (Wins): `=COUNTIFS(Race_Data_Clean!$B$2:$B$1761,$A2,Race_Data_Clean!$L$2:$L$1761,"Scuderia Rossa",Race_Data_Clean!$R$2:$R$1761,1)`
- `D2` (Podiums): `=COUNTIFS(Race_Data_Clean!$B$2:$B$1761,$A2,Race_Data_Clean!$L$2:$L$1761,"Scuderia Rossa",Race_Data_Clean!$AE$2:$AE$1761,1)`
- `E2` (Points): `=SUMIFS(Race_Data_Clean!$T$2:$T$1761,Race_Data_Clean!$B$2:$B$1761,$A2,Race_Data_Clean!$L$2:$L$1761,"Scuderia Rossa")`

| Season | Pole Positions | Wins | Podiums | Total Points |
|---:|---:|---:|---:|---:|
| 2022 | 9 | 6 | 26 | 638 |
| 2023 | 2 | 0 | 15 | 440 |
| 2024 | 8 | 4 | 14 | 492 |
| 2025 | 12 | 8 | 27 | 652 |

### Prompt 16 — Find the story (using ONLY Championship & Pit Wall tables)
1. **Observations & meanings:**
   - **2023 slump:** Scuderia Rossa fell from 638 pts (9 poles, 6 wins, 26 podiums) in 2022 to 440 pts (2 poles, 0 wins, 15 podiums) in 2023—363 pts behind Azure Bull (803) and only 5 pts ahead of Silver Star (435). *Meaning:* The team lost both winning pace and podium consistency, barely holding 2nd.
   - **2024 rebound overtaken:** Points rose to 492 (+52), poles to 8 (+6), and wins to 4 (+4), yet podiums dipped from 15 to 14 and the team slipped to 3rd behind Papaya Racing (679) and Azure Bull (534). *Meaning:* Modest gains were overtaken by Papaya Racing's +424-pt jump (255 → 679).
   - **2025 championship peak:** Scuderia Rossa won the title with 652 pts (+160), setting four-year highs in poles (12), wins (8), and podiums (27), 83 pts ahead of Papaya Racing (569). *Meaning:* Strong qualifying pace converted into full-season results ahead of both main rivals.
   - **Volatile conversion & rivals:** Pole-to-win rate was 66.7% (2022), 0.0% (2023), 50.0% (2024), and 66.7% (2025), while Azure Bull fell from 803 (2023) → 534 (2024) → 437 (2025). *Meaning:* Past dominance offers no guarantee next season.
2. **Three hypotheses:**
   - Scuderia Rossa's 2023 drop *might* reflect a car-concept or upgrade setback relative to Azure Bull Racing.
   - The jump from 14 podiums (2024) to 27 podiums (2025) *may* indicate improved race-day consistency, reliability, or fewer missed scoring chances across both cars.
   - Papaya Racing's surge from 255 to 679 pts followed by a dip to 569 pts *could* signal rapid year-to-year competitive swings that expose any defending champion.
3. **Three practical recommendations:**
   - Benchmark the 4 unconverted poles in 2025 (and 4 in 2024) in race-level data to protect pole-to-win conversion.
   - Treat the 83-pt 2025 margin as vulnerable and keep development targets aggressive rather than defending the status quo.
   - Commission a race-by-race review in Masterclass 2 comparing 2023 (440 pts) to 2025 (652 pts) across pace, pit stops, reliability, and driver consistency.

---

## Lap 6 — Questions for Next Session

### Prompt 17 — 12 Business Questions (stored in `Business_Questions!A1:C13`)

| Category | Question | Why it matters |
|---|---|---|
| Performance | How did Scuderia Rossa's average `Quali_Gap_To_Pole_Sec` and average `Finish_Position` change by `Season` (2022–2025) on `Permanent` vs. `Street` circuits? | Reveals whether our 2025 title came from all-around pace gains or mainly from one circuit type, guiding next year's aero focus. |
| Performance | How accurately does `Practice_Long_Run_Rank` predict final `Finish_Position` and `Avg_Lap_Time_Sec` for Scuderia Rossa compared with the top 3 rivals? | Determines whether Friday long-run pace is a reliable setup signal we should trust for race strategy decisions. |
| Performance | In races where a driver starts in `Grid_Position` 1–3, how often do they hold or improve position (`Positions_Gained >= 0`), and how does Scuderia Rossa's `Top_Speed_KPH` compare in those races? | Quantifies whether straight-line speed or race pace limits our ability to convert front-row starts into wins. |
| Strategy and pit stops | Which `Tyre_Strategy` yields the lowest `Avg_Lap_Time_Sec` and highest average `Points` per race on `Permanent` vs. `Street` circuits in `Dry` weather? | Helps strategists pick the fastest baseline compound plan for each track type before race weekend. |
| Strategy and pit stops | How strongly does `Avg_Pit_Stop_Sec` correlate with `Positions_Gained` and `Finish_Position` across each `Team`, and how many seconds behind the fastest team is Scuderia Rossa? | Shows whether investing in faster pit crew execution would meaningfully improve finishing positions and championship points. |
| Strategy and pit stops | In `Dry` races, how do average `Points`, `Overtakes`, and `Finish_Position` compare between 1-stop, 2-stop, and 3+-stop races (`Pit_Stops`)? | Evaluates whether aggressive multi-stop strategies actually pay off through overtaking or cost too much track position. |
| Drivers | Between Scuderia Rossa's drivers, how do average `Grid_Position`, `Finish_Position`, `Podium` rate, and `Points` per race compare across each `Season` (2022–2025)? | Measures each driver's contribution to the Constructors' Championship and highlights qualifying vs. race-day strengths. |
| Drivers | Which drivers across the grid generate the highest average `Positions_Gained` and `Overtakes` per race when starting outside the top 10 (`Grid_Position > 10`)? | Benchmarks recovery-drive ability and racecraft for driver development, contract planning, and race-simulation targets. |
| Drivers | How much do Scuderia Rossa's two drivers differ in `Fastest_Lap_Sec` and `Avg_Lap_Time_Sec` consistency on the same `Race_ID`? | Isolates driver execution gaps from car performance because both drivers share the exact same race, circuit, and weather. |
| Reliability and conditions | What is Scuderia Rossa's DNF rate by `Status` category (Collision, Mechanical, Power Unit, Hydraulics) compared with Azure Bull, Papaya Racing, and Silver Star Motorsport? | Pinpoints whether lost points come mainly from preventable technical failures or on-track incidents so engineering targets the right fault. |
| Reliability and conditions | How many total `Points` and `Laps_Completed` were lost in non-Finished races (`Status <> 'Finished'`) per `Season` and per `Team`? | Quantifies the exact championship cost of unreliability relative to the 83-point 2025 winning margin. |
| Reliability and conditions | How do average `Points`, `Overtakes`, DNF rate, and `Pit_Stops` shift across `Weather` conditions (`Dry`, `Mixed`, `Wet`) and high `Track_Temp_C` bands? | Reveals which conditions create opportunity or vulnerability for Scuderia Rossa so we prepare tailored wet-weather and high-temp plans. |

### Prompt 18 — Top 3 Questions for Next Season
1. **Performance (`Quali_Gap_To_Pole_Sec` & `Finish_Position` on Permanent vs. Street circuits):** Knowing whether our advantage lies on Permanent or Street circuits directly determines where next season's aerodynamic and suspension development budget should go.
2. **Strategy and pit stops (Best `Tyre_Strategy` in Dry weather by circuit type):** Optimizing the default tyre strategy across 22 races is a zero-hardware lever that can immediately swing race wins and Constructors' points without waiting for car upgrades.
3. **Reliability and conditions (DNF rate by `Status` vs. top rivals):** Identifying our single biggest failure mode tells engineering exactly which reliability fixes prevent the largest championship point losses before the next season begins.
