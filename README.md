# 🏋️ CrossFit Games 2019 — End-to-End Power BI Analytics

An end-to-end Business Intelligence project analyzing athlete demographics, global representation, workout cut progression, and individual event performance across the **2019 CrossFit Games** (394 athletes, 114 countries, and 4,213 event score records).

---

## 📊 Dashboard Preview

### 1. Executive Overview — Global Reach & Athlete Density
![Executive Overview](assets/page1_overview.png)

### 2. Workouts & Cuts — Elimination Funnel & Body Profile
![Workouts and Cuts](assets/page2_workouts.png)

### 3. Athlete Explorer — Leaderboard & Event-by-Event Breakdown
![Athlete Explorer](assets/page3_explorer.png)

---

## 🎯 Key Insights

- **Brutal Cut Format:** **64.5%** of all competitors (**254 out of 394**) were eliminated (`CUT`) before reaching the Finals, while only **33.0%** (`130` athletes) completed the full competition. In the Individual divisions, nearly **50% of the field was cut after Event 1** (`142 → 76` Men; `131 → 75` Women), narrowing down to just **Top 10 Men & Top 10 Women** by Event 7.
- **Volume vs. Density (The Iceland Effect):** While the **United States** dominated in total headcount with **123 athletes (31.2% share)**, normalizing by population (among countries with 3+ athletes) reveals **Iceland as #1 globally with 25.0 athletes per 1M population — 67× higher than the U.S. (0.37)**.
- **Dominant Champions:** **Tia-Clair Toomey** (Australia, `1,071` pts) and **Mathew Fraser** (USA, `984` pts) led the Individual divisions, while **CrossFit Invictus** and **CrossFit Mayhem** tied as top-represented affiliates (4 athletes each).

---

## 🛠️ Data Cleaning & ETL Highlights (Power Query)

All transformations were performed reproducibly inside **Power Query** without manual edits to raw files:

| Challenge Identified in Raw Data | Resolution Applied |
| :--- | :--- |
| **Misaligned headers** between Men (10 junk rows) and Women (9 junk rows) files + empty leading column | Removed top rows separately, dropped empty columns, promoted headers, and appended into a unified `Dim_Athletes` table (394 unique IDs). |
| **119 Masters athletes labeled Gender = `"X"`** | Derived `Gender_Clean` and `Category` (Individual vs. Masters) from `division`. |
| **9 height outliers (`0.03m – 0.18m`)** skewing averages | Replaced implausible values (`< 1.0m`) with `null` in `Height_Clean`, restoring true average height (`1.69m`). |
| **3 duplicate literal `"nan"` strings** in `Country_Metadata.csv` blocking `1:*` relationship | Filtered out `"nan"` text rows to establish a valid primary key (238 countries). |
| **Namibia ISO code `"NA"`** misread as `null` | Restored `"NA"` in `countryoforigincode`. |
| **Tied rankings (`"92T"`, `"102T"`)** failing numeric conversion | Converted to Text, stripped `"T"` via `Replacer.ReplaceText`, then typed to Whole Number (`OverallRank_Num`). |
| **Excel duration values** rendering as `12/31/1899` timestamps in `scoredisplay` | Parsed time serials back to clean `mm:ss` format in `Result_Clean` while preserving `rep`, `lb`, and `CAP+` results. |

---

## 🗂️ Data Model & DAX

![Data Model](assets/data_model.png)

- `Dim_Countries[country]` (1) ➔ `Dim_Athletes[countryoforiginname]` (*)
- `Dim_Athletes[competitorid]` (1) ➔ `Fact_Scores[competitorid]` (*)

```dax
// Filters out small-sample bias (micro-nations with 1-2 athletes)
Athletes per 1M Pop (3+ Ath) =
IF([Total Athletes] >= 3, [Athletes per 1M Pop], BLANK())

// Counts only completed workout entries (excluding 2,513 CUT/WD rows)
Active Event Entries =
CALCULATE(
    COUNTROWS(Fact_Scores),
    Fact_Scores[Event_Status] = "Completed"
)
