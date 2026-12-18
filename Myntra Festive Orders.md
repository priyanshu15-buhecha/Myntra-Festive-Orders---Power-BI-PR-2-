# 🏥 Hospital Patient Analytics Dashboard — Healthcare BI Project

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop_2024-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Power Query](https://img.shields.io/badge/Power_Query-M_Engine-2C5E3B?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Dataset](https://img.shields.io/badge/Kaggle-Healthcare_Dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)
[![Status](https://img.shields.io/badge/Status-Completed_&_Optimized-success?style=for-the-badge)](#)

> **An enterprise-grade, end-to-end Healthcare Business Intelligence solution built in Microsoft Power BI Desktop.**  
> Transforms **55,500 patient records** using an advanced **Power Query (M) ETL pipeline**, data profiling, dimensional modeling, conditional risk flags, financial tiering, and an executive multi-page dashboard.

---

## 📑 Table of Contents

- [Executive Summary](#-executive-summary)
- [Video Demo & Walkthrough](#-video-demo--walkthrough)
- [Data Source & Architecture](#-data-source--architecture)
  - [Kaggle Source Dataset](#kaggle-source-dataset)
  - [Engineered Department Lookup](#engineered-department-lookup)
  - [ETL Pipeline Architecture (Mermaid Diagram)](#etl-pipeline-architecture)
- [Comprehensive Project Tasks (Tasks 1 – 12)](#-comprehensive-project-tasks)
  - [Task 1: Connect to Data Sources & Storage Mode Justification](#task-1-connect-to-data-sources--storage-mode-justification)
  - [Task 2: Power Query Data Profiling & Quality Assessment](#task-2-power-query-data-profiling--quality-assessment)
  - [Task 3: Text, Numeric & Date/Time ETL Transformations](#task-3-text-numeric--datetime-etl-transformations)
  - [Task 4: Surrogate Key & Conditional Feature Engineering](#task-4-surrogate-key--conditional-feature-engineering)
  - [Task 5: Aggregation Models & Summary Queries](#task-5-aggregation-models--summary-queries)
  - [Task 6: Query Merging, Pivoting & Unpivoting](#task-6-query-merging-pivoting--unpivoting)
  - [Task 7: Query Appends, Folder Connectors & Dynamic Parameters](#task-7-query-appends-folder-connectors--dynamic-parameters)
  - [Task 8: Applied Steps Pipeline & Model Loading](#task-8-applied-steps-pipeline--model-loading)
  - [Task 9: Core Visuals & Executive KPI Construction](#task-9-core-visuals--executive-kpi-construction)
  - [Task 10: Multi-Dimensional Slicers & Cross-Filtering Logic](#task-10-multi-dimensional-slicers--cross-filtering-logic)
  - [Task 11: Multi-Page Canvas Layout & Formatting](#task-11-multi-page-canvas-layout--formatting)
  - [Task 12: Visual Polish, Accessible Palette & Auditing Standards](#task-12-visual-polish-accessible-palette--auditing-standards)
- [Dashboard Screenshots & Visual Showcase](#-dashboard-screenshots--visual-showcase)
  - [Page 1: Executive Analytics Dashboard](#page-1-executive-analytics-dashboard)
  - [Page 2: Patient Detail & Clinical Risk Grid](#page-2-patient-detail--clinical-risk-grid)
  - [Page 3: Departmental & Financial Billing Matrix](#page-3-departmental--financial-billing-matrix)
- [Key Business Insights & Clinical Findings](#-key-business-insights--clinical-findings)
- [Tools & Technologies Used](#-tools--technologies-used)
- [Repository File Inventory](#-repository-file-inventory)
- [How to Run & Reproduce This Project](#-how-to-run--reproduce-this-project)
- [Author & Acknowledgments](#-author--acknowledgments)

---

## 💡 Executive Summary

Healthcare management requires balancing **clinical care efficacy**, **hospital bed capacity**, and **financial billing health**. Real-world Electronic Health Record (EHR) systems frequently output messy, disparate datasets characterized by inconsistent typography, negative accounting balances, unstandardized naming conventions, and missing organizational hierarchies.

This project delivers a **production-ready Power BI reporting suite** that systematically cleans, enriches, and models 55,500 admissions across 6 medical conditions, 5 major insurers, and hundreds of medical facilities. 

### Key Highlights
- **Data Volume**: 55,500 patient admission records spanning 2019 to 2024.
- **Total Revenue Modeled**: **$1.42 Billion** across all inpatient episodes.
- **Average Patient Stay**: **15.51 Days** with classification from Day Case to Long Stay.
- **Automated Data Quality Pipeline**: Rectified negative billing anomalies, standardized doctor and hospital strings, engineered date dimensions, and mapped clinical conditions to hospital specialty departments.
- **Interactive Multi-Page Experience**: High-level executive overview, granular patient record audit grid, and deep-dive revenue cross-tabulation.

---

## 🎥 Video Demo & Walkthrough

Watch the complete project demonstration and end-to-end Power Query walkthrough:

[![Google Drive](https://img.shields.io/badge/Google_Drive-Watch_Video_Demo-34A853?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1Thed4dJfj63LN1VS3UEtvk5PEMAUu6lS/view?usp=sharing)

> 🔗 **Video Demo Link**: [Watch Project Walkthrough on Google Drive](https://drive.google.com/file/d/1Thed4dJfj63LN1VS3UEtvk5PEMAUu6lS/view?usp=sharing)  
> *(Click above to access the full demonstration recording on Google Drive)*

> 📌 *Note: The full walkthrough video covers the Power Query Applied Steps pipeline, M code transformations, dynamic parameter filtering (`MinAge` and `AdmissionType`), query referencing/merging, and dashboard visual interactions. If viewing offline, open [PR2.pbix](./PR2.pbix) directly in Microsoft Power BI Desktop.*

---

## 🗄️ Data Source & Architecture

### Kaggle Source Dataset
- **Dataset Name**: Healthcare Dataset
- **Author**: Prasad Patil ([@prasad22 on Kaggle](https://www.kaggle.com/datasets/prasad22))
- **Direct Kaggle URL**: [https://www.kaggle.com/datasets/prasad22/healthcare-dataset](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)
- **Local Source File**: [`healthcare_dataset.csv`](./healthcare_dataset.csv) (8.4 MB)
- **Dimensions**: 55,500 Rows × 15 Raw Columns
- **Inherent Data Quality Challenges**:
  - Synthetic data generated via Python Faker.
  - Inconsistent casing in patient full names (e.g., `'Bobby JacksOn'`, `'LesLie TErRy'`, `'DaNnY sMitH'`).
  - Inconsistent casing across hospital and doctor strings.
  - Negative values in `Billing Amount` (accounting reversals/credit balances requiring absolute valuation).
  - Date attributes stored as raw text strings.
  - Lack of organizational department or clinical specialty hierarchy.

### Engineered Department Lookup
To enable departmental operational reporting, a secondary reference mapping table was engineered and stored as [`Condition_Dept_Lookup.csv`](./Condition_Dept_Lookup.csv):

| Medical Condition | Department | Specialty Focus |
| :--- | :--- | :--- |
| **Cancer** | Oncology | Cancer diagnosis, chemotherapy & surgical oncology |
| **Diabetes** | Endocrinology | Metabolic disorders & hormone regulation |
| **Hypertension** | Cardiology | Cardiovascular diseases & blood pressure management |
| **Obesity** | Bariatrics | Weight management, nutrition & metabolic surgery |
| **Asthma** | Pulmonology | Respiratory health & bronchial airway treatments |
| **Arthritis** | Rheumatology | Musculoskeletal disorders & joint health |

---

### ETL Pipeline Architecture

The end-to-end data engineering pipeline within Power Query follows a modular reference architecture:

```mermaid
flowchart TD
    subgraph Sources["Raw Data Sources"]
        A["healthcare_dataset.csv\n(55,500 Rows)"]
        B["Condition_Dept_Lookup.csv\n(6 Rows)"]
    end

    subgraph Cleaning["Task 3: Text & Numeric Cleaning"]
        A --> C["Text Transformations\n• Name: Capitalize Each Word, Trim, Clean\n• Hospital: UPPERCASE\n• Doctor: Capitalize Each Word, Trim, Clean"]
        C --> D["Financial Correction\n• Billing_Amount_Fixed = Number.Abs([Billing Amount])\n• Billing_Rounded = Number.Round([Billing_Amount_Fixed], 0)\n• Remove Original Billing Amount"]
        D --> E["Date & Stay Parsing\n• Cast Admission & Discharge to Date\n• Admission_Year, Month Name, Month Num\n• Length_of_Stay_Days = Duration.Days(Discharge - Admission)"]
    end

    subgraph FeatureEngineering["Task 4: Surrogate Key & Conditional Columns"]
        E --> F["Surrogate Key: Patient_ID (Index from 1)"]
        F --> G["Conditional Columns\n• Age_Category: Senior (>=65), Adult (>=18), Minor\n• Billing_Tier: Platinum (>=40k), Gold (>=25k), Silver, Standard\n• Stay_Category: Long Stay (>=20d), Med (>=10d), Short (>=3d), Day Case\n• Risk_Flag: High Risk (Abnormal), Monitor (Inconclusive), Low Risk (Normal)"]
    end

    subgraph Merging["Task 6: Lookup Enrichment"]
        G --> H["Left Outer Join Merge\non Medical Condition"]
        B --> H
        H --> I["Expanded Table: 'healthcare_dataset'\n(Enriched with 'Department')"]
    end

    subgraph Downstream["Tasks 5 & 7: Summaries & Modeling"]
        I --> J["Condition_Summary\n(Group By Medical Condition)"]
        I --> K["Hospital_Summary\n(Group By Hospital)"]
        I --> L["Insurance_Summary\n(Group By Insurance Provider)"]
        I --> M["Monthly_Admissions\n(Group By Year & Month)"]
        I --> N["Admissions_Full\n(Appended Pre2022 & 2022Plus)"]
    end

    subgraph Report["Tasks 9-12: Power BI Report Canvas"]
        I --> P1["Page 1: Executive Analytics Dashboard"]
        I --> P2["Page 2: Patient Detail Grid"]
        I --> P3["Page 3: Departmental & Billing Matrix"]
        J --> P1
        K --> P1
        L --> P1
        M --> P1
    end
```

---

## 🛠️ Comprehensive Project Tasks

### Task 1: Connect to Data Sources & Storage Mode Justification

#### 1.1 Source File Preparation
- Created [`Condition_Dept_Lookup.csv`](./Condition_Dept_Lookup.csv) containing the two-column schema `Medical_Condition` and `Department`. Saved adjacent to [`healthcare_dataset.csv`](./healthcare_dataset.csv).

#### 1.2 & 1.3 Loading via Power Query
- Connected to [`healthcare_dataset.csv`](./healthcare_dataset.csv) using **Get Data → Text/CSV**.
- Evaluated connection modes presented by Power BI: **Import Mode** vs. **DirectQuery Mode**.

#### 1.4 Technical Storage Mode Justification
```
========================================================================================
SELECTED STORAGE MODE: IMPORT
========================================================================================
JUSTIFICATION:
1. Nature of Source: healthcare_dataset.csv and Condition_Dept_Lookup.csv are flat CSV files 
   stored locally on disk. Flat files cannot execute server-side SQL queries; thus, DirectQuery 
   is technically unsupported and architecturally inapplicable for flat file endpoints.
2. In-Memory Performance: Import mode leverages the VertiPaq columnar analytical engine, 
   compressing data by up to 10x and delivering sub-second visual rendering for all 55,500 records.
3. Full M & DAX Expressiveness: Import mode supports the entire Power Query M transformation 
   suite (Unpivot, Pivot, Index, Merges) and unrestricted DAX calculations without the query 
   folding constraints imposed by DirectQuery.
========================================================================================
```

#### 1.5 & 1.6 Verification of Raw Schemas
- Loaded both tables into Power Query Editor. Confirmed `healthcare_dataset` and `Condition_Dept_Lookup` present in the Queries list.
- Verified raw 15-column schema: `Name`, `Age`, `Gender`, `Blood Type`, `Medical Condition`, `Date of Admission`, `Doctor`, `Hospital`, `Insurance Provider`, `Billing Amount`, `Room Number`, `Admission Type`, `Discharge Date`, `Medication`, `Test Results`.

---

### Task 2: Power Query Data Profiling & Quality Assessment

Data profiling tools were activated under **View Tab → Data Preview** to audit data hygiene:

| Profiling Tool | Applied Configuration | Findings & Observations |
| :--- | :--- | :--- |
| **Column Quality** | Checked across all 15 columns | **100% Valid**, **0% Error**, **0% Empty**. Confirmed zero missing records or corrupted rows across all 55,500 entries. |
| **Column Distribution** | Distinct & Unique counts | Confirmed discrete domain sizes: `Medical Condition` (6 distinct), `Gender` (2 distinct), `Insurance Provider` (5 distinct), `Admission Type` (3 distinct), `Test Results` (3 distinct), `Medication` (5 distinct), `Blood Type` (8 distinct). Indicates synthetic Faker generation. |
| **Column Profile** | Evaluated on `Age` | **Min**: 13 years | **Max**: 89 years | **Mean**: ~51.5 years. Covers pediatric/adolescent through geriatric populations. |
| **Column Profile** | Evaluated on `Billing Amount` | **Min**: Negative amounts identified (e.g., `-$1,240.50`) representing billing reversals | **Max**: ~$52,800. Mandated absolute value transformation. |
| **Entire Dataset Profiling** | Status Bar: Switched from "First 1,000 rows" to "Column profiling based on entire dataset" | Guaranteed that statistical bounds and data hygiene rules were assessed across the complete 55,500 record volume. |
| **Name Column Audit** | Inspected `Name` string values | Found erratic casing (e.g., `'Bobby JacksOn'`, `'LesLie TErRy'`, `'CHrisTInA MARtinez'`). Documented for standardization in Task 3. |

---

### Task 3: Text, Numeric & Date/Time ETL Transformations

All transformations were authored in Power Query using the formula language M:

#### 3.1 Patient Name Standardization
```powerquery
// Format Name to Proper Case, then strip leading/trailing spaces and non-printable characters
= Table.TransformColumns(#"Promoted Headers", {
    {"Name", each Text.Clean(Text.Trim(Text.Proper(_))), type text}
})
```
*Result: `'Bobby JacksOn'` → `'Bobby Jackson'`, `'LesLie TErRy'` → `'Leslie Terry'`.*

#### 3.2 Hospital Name Normalization
```powerquery
// Format Hospital to UPPERCASE for standardized institutional grouping
= Table.TransformColumns(#"Cleaned Name", {
    {"Hospital", Text.Upper, type text}
})
```
*Result: Ensures consistent grouping regardless of original data input case variations.*

#### 3.3 Doctor Name Normalization
```powerquery
// Format Doctor names to Proper Case with Trim and Clean
= Table.TransformColumns(#"Upper Hospital", {
    {"Doctor", each Text.Clean(Text.Trim(Text.Proper(_))), type text}
})
```

#### 3.4 Rectify Negative Billing Amounts
```powerquery
// Custom Column: Billing_Amount_Fixed converts accounting credit balances/negatives to positive
= Table.AddColumn(#"Cleaned Doctor", "Billing_Amount_Fixed", each Number.Abs([Billing Amount]), type number)
```

#### 3.5 Billing Currency Rounding
```powerquery
// Custom Column: Billing_Rounded strips decimal floating point noise for clean reporting
= Table.AddColumn(#"Added Billing_Fixed", "Billing_Rounded", each Number.Round([Billing_Amount_Fixed], 0), Int64.Type)
```

#### 3.6 Date Column Type Casting
```powerquery
// Cast Admission and Discharge date strings to true Date data types
= Table.TransformColumnTypes(#"Added Billing_Rounded", {
    {"Date of Admission", type date},
    {"Discharge Date", type date}
})
```

#### 3.7 Date Component Extraction
```powerquery
// Extract Admission Year
= Table.AddColumn(#"Changed Date Types", "Admission_Year", each Date.Year([Date of Admission]), Int64.Type)

// Extract Admission Month Name
= Table.AddColumn(#"Added Admission_Year", "Admission_Month", each Date.MonthName([Date of Admission]), type text)

// Extract Admission Month Number (for chronological visual sorting)
= Table.AddColumn(#"Added Admission_Month", "Admission_Month_Num", each Date.Month([Date of Admission]), Int64.Type)
```

#### 3.8 Length of Stay (LOS) Calculation
```powerquery
// Calculate hospital length of stay in days as an integer duration
= Table.AddColumn(#"Added Month_Num", "Length_of_Stay_Days", each Duration.Days([Discharge Date] - [Date of Admission]), Int64.Type)
```

#### 3.9 Deprecated Column Pruning
```powerquery
// Drop raw uncleaned Billing Amount column containing negative values
= Table.RemoveColumns(#"Added LOS", {"Billing Amount"})
```

---

### Task 4: Surrogate Key & Conditional Feature Engineering

#### 4.1 Surrogate Primary Key (`Patient_ID`)
- Added **Index Column (From 1)** and renamed to `Patient_ID` (`Int64.Type`). Serves as a unique identifier for row counting and transactional granularity across all 55,500 admissions.

#### 4.2 Age Categorization (`Age_Category`)
- Evaluated clinical age bands:
```powerquery
= Table.AddColumn(#"Added Index", "Age_Category", each 
    if [Age] >= 65 then "Senior" 
    else if [Age] >= 18 then "Adult" 
    else "Minor", 
    type text
)
```

#### 4.3 Financial Billing Tier (`Billing_Tier`)
- Stratified billing amounts into revenue tiers:
```powerquery
= Table.AddColumn(#"Added Age_Category", "Billing_Tier", each 
    if [Billing_Amount_Fixed] >= 40000 then "Platinum" 
    else if [Billing_Amount_Fixed] >= 25000 then "Gold" 
    else if [Billing_Amount_Fixed] >= 10000 then "Silver" 
    else "Standard", 
    type text
)
```

#### 4.4 Hospital Stay Classification (`Stay_Category`)
- Classified patient duration according to inpatient care standards:
```powerquery
= Table.AddColumn(#"Added Billing_Tier", "Stay_Category", each 
    if [Length_of_Stay_Days] >= 20 then "Long Stay" 
    else if [Length_of_Stay_Days] >= 10 then "Medium Stay" 
    else if [Length_of_Stay_Days] >= 3 then "Short Stay" 
    else "Day Case", 
    type text
)
```

#### 4.5 Clinical Diagnostic Risk Triage (`Risk_Flag`)
- Categorized clinical test outcomes into patient risk tiers:
```powerquery
= Table.AddColumn(#"Added Stay_Category", "Risk_Flag", each 
    if [Test Results] = "Abnormal" then "High Risk" 
    else if [Test Results] = "Inconclusive" then "Monitor" 
    else "Low Risk", 
    type text
)
```

#### 4.6 Schema & Data Type Verification
Confirmed the resulting enriched table schema prior to query aggregation:

| Column Name | Data Type | Role |
| :--- | :--- | :--- |
| `Patient_ID` | Whole Number (`Int64.Type`) | Primary Surrogate Key |
| `Name` | Text (`type text`) | Patient Identifier (Proper Case) |
| `Age` | Whole Number (`Int64.Type`) | Continuous Demography |
| `Age_Category` | Text (`type text`) | Demographic Dimension (`Senior`, `Adult`, `Minor`) |
| `Gender` | Text (`type text`) | Demographic Dimension (`Male`, `Female`) |
| `Blood Type` | Text (`type text`) | Clinical Attribute |
| `Medical Condition` | Text (`type text`) | Primary Diagnosis |
| `Department` | Text (`type text`) | Organizational Specialty (Merged) |
| `Billing_Amount_Fixed` | Decimal Number (`type number`) | Continuous Financial Metric |
| `Billing_Rounded` | Whole Number (`Int64.Type`) | Presentation Financial Metric |
| `Billing_Tier` | Text (`type text`) | Financial Segment (`Platinum`, `Gold`, `Silver`, `Standard`) |
| `Length_of_Stay_Days` | Whole Number (`Int64.Type`) | Operational Utilization Metric |
| `Stay_Category` | Text (`type text`) | Duration Segment (`Long`, `Medium`, `Short`, `Day Case`) |
| `Risk_Flag` | Text (`type text`) | Clinical Risk Priority (`High Risk`, `Monitor`, `Low Risk`) |

---

### Task 5: Aggregation Models & Summary Queries

Four dedicated summary queries were created by creating **Query References** off the primary query, isolating visual workloads and accelerating analytical aggregation:

```
Queries (Power Query Editor)
├── healthcare_dataset        (Primary Enriched Fact Table — 55,500 Rows)
├── Condition_Dept_Lookup     (Specialty Mapping Reference — 6 Rows)
├── Condition_Summary         (Grouped by Medical Condition — 6 Rows)
├── Hospital_Summary          (Grouped by Hospital — Aggregate Revenue & Volume)
├── Insurance_Summary         (Grouped by Insurance Provider — Payer Share)
└── Monthly_Admissions        (Grouped by Year & Month — Time Series Velocity)
```

#### 5.1 `Condition_Summary`
- **Grouping Key**: `Medical Condition`
- **Aggregations**:
  - `Patient_Count` = `Table.RowCount(_)`
  - `Avg_Billing` = `List.Average([Billing_Amount_Fixed])`
  - `Avg_LOS` = `List.Average([Length_of_Stay_Days])`

#### 5.2 `Hospital_Summary`
- **Grouping Key**: `Hospital`
- **Aggregations**:
  - `Total_Patients` = `Table.RowCount(_)`
  - `Total_Revenue` = `List.Sum([Billing_Amount_Fixed])`
  - `Avg_Billing` = `List.Average([Billing_Amount_Fixed])`

#### 5.3 `Insurance_Summary`
- **Grouping Key**: `Insurance Provider`
- **Aggregations**:
  - `Covered_Patients` = `Table.RowCount(_)`
  - `Total_Claims` = `List.Sum([Billing_Amount_Fixed])`
  - `Avg_Claim` = `List.Average([Billing_Amount_Fixed])`

#### 5.4 `Monthly_Admissions`
- **Grouping Keys**: `Admission_Year` + `Admission_Month_Num`
- **Aggregations**:
  - `Monthly_Count` = `Table.RowCount(_)`
  - `Monthly_Revenue` = `List.Sum([Billing_Amount_Fixed])`
- **Sorting**: Sorted ascending by `Admission_Year`, then `Admission_Month_Num`.

---

### Task 6: Query Merging, Pivoting & Unpivoting

#### 6.1 & 6.2 Left Outer Join Merge: Department Enrichment
- **Operation**: `Table.NestedJoin` between `healthcare_dataset` (Left) and `Condition_Dept_Lookup` (Right).
- **Join Condition**: `healthcare_dataset[Medical Condition] == Condition_Dept_Lookup[Medical_Condition]`.
- **Expanded Column**: `Department`.
- **Data Validation**: Verified 0 null values across all 55,500 records. All 6 medical conditions correctly resolved to their respective departments (Oncology, Endocrinology, Cardiology, Bariatrics, Pulmonology, Rheumatology).

#### 6.3 Wide Matrix Pivot: `Condition_Pivot`
- Created query reference off `Condition_Summary`.
- Grouped by `Medical Condition` and `Admission Type`.
- Executed **Pivot Column** on `Admission Type` with values from `Patient_Count` (Sum aggregation).
- **Result**: Transformed tall data into a wide matrix containing dedicated columns for `Elective`, `Emergency`, and `Urgent`.

#### 6.4 Normalization via Unpivot
- Selected the newly formed columns (`Elective`, `Emergency`, `Urgent`) and executed **Unpivot Selected Columns**.
- Collapsed wide attributes into:
  - `Attribute`: Contains admission type name.
  - `Value`: Contains patient count.
- **Architectural Takeaway**: Demonstrates how wide spreadsheet matrices can be normalized into tall tabular models required by Power BI's DAX engine for dynamic cross-filtering.

---

### Task 7: Query Appends, Folder Connectors & Dynamic Parameters

#### 7.1 & 7.2 Query Partitioning & Appending
1. **Partition 1 (`Admissions_Pre2022`)**: Filtered `Admission_Year < 2022`.
2. **Partition 2 (`Admissions_2022Plus`)**: Filtered `Admission_Year >= 2022`.
3. **Union Append (`Admissions_Full`)**: Executed **Append Queries as New** (`Table.Combine`).
4. **Reconciliation Audit**:
   $$\text{Rows}(\text{Pre2022}) + \text{Rows}(\text{2022Plus}) = 55,500 \text{ Rows}$$
   Confirmed zero record loss through the union operation.

#### 7.3 Folder Connector Architecture Demonstration
In hospital IT infrastructure, admission logs are generated as periodic batch exports (e.g., `2019.csv`, `2020.csv`, ..., `2024.csv`). Using Power BI's **Folder Connector** (`Folder.Files`):
- Automates ingestion of new annual or daily CSV drops without modifying M script queries.
- Combines disparate flat files into a single unified staging stream with automated schema validation.

#### 7.4 Data Source Settings Management
Configured dynamic relative/absolute path settings under **File → Options and Settings → Data Source Settings**. Allows seamless environment portability when sharing the `.pbix` between developer workstations and automated CI/CD refresh gateways.

#### 7.5 & 7.6 Dynamic M Parameters
Configured Power Query parameters to enable dynamic data modeling:
- **`MinAge` Parameter**:
  - Type: `Whole Number`
  - Default Value: `18`
  - Logic: Filters main table `[Age] >= MinAge`. Adjusting to `65` instantly subsets the entire model to senior care analytics.
- **`AdmissionType` Parameter**:
  - Type: `Text`
  - Suggested Values: `List` (`Elective`, `Emergency`, `Urgent`, `All`)
  - Default Value: `All`
  - Logic: Dynamically subsets the reporting pipeline by clinical acuity.

---

### Task 8: Applied Steps Pipeline & Model Loading

#### 8.1 & 8.2 Standardized Applied Steps Audit (Component A Compliance)
Every step in the Power Query M pipeline was renamed from default names to clear, self-documenting step descriptors for auditability:

```
Applied Steps (Main Pipeline)
├── 1. Source                             (Read CSV file from local disk)
├── 2. Promoted Headers                   (Promote row 1 to column titles)
├── 3. Changed Types Raw                  (Initial schema type casting)
├── 4. Standardize Patient Name Case      (Proper case, trim & clean on Name)
├── 5. Normalize Hospital String Case     (UPPERCASE on Hospital)
├── 6. Standardize Doctor Name Case       (Proper case, trim & clean on Doctor)
├── 7. Fix Negative Billing Amounts       (Abs value of Billing Amount)
├── 8. Round Billing Currency             (Round fixed billing to whole integers)
├── 9. Cast Date Formats                  (Convert Admission & Discharge to Date)
├── 10. Extract Admission Year            (Date.Year component)
├── 11. Extract Admission Month Name      (Date.MonthName component)
├── 12. Extract Admission Month Number    (Date.Month numerical component)
├── 13. Calculate Length of Stay Days     (Discharge Date minus Admission Date)
├── 14. Drop Uncleaned Billing Column     (Remove raw negative billing column)
├── 15. Generate Patient_ID Surrogate     (Add sequential index from 1)
├── 16. Segment Age Categories            (Conditional: Senior, Adult, Minor)
├── 17. Classify Billing Tiers            (Conditional: Platinum, Gold, Silver, Standard)
├── 18. Classify Stay Categories          (Conditional: Long, Medium, Short, Day Case)
├── 19. Triage Clinical Risk Flags        (Conditional: High Risk, Monitor, Low Risk)
└── 20. Merge Department Lookup           (Left Outer Join & expand Department)
```

#### 8.3 & 8.4 Model Loading & Schema Verification
Executed **Close & Apply**. Confirmed VertiPaq tabular model field assignments:
- **Numeric Fields ($\Sigma$)**: `Age`, `Billing_Amount_Fixed`, `Billing_Rounded`, `Length_of_Stay_Days`, `Room Number`, `Patient_ID`.
- **Temporal Fields ($\mathbf{📅}$)**: `Date of Admission`, `Discharge Date`.
- **Categorical Fields ($\text{Abc}$)**: `Name`, `Gender`, `Blood Type`, `Medical Condition`, `Department`, `Doctor`, `Hospital`, `Insurance Provider`, `Admission Type`, `Medication`, `Test Results`, `Age_Category`, `Billing_Tier`, `Stay_Category`, `Risk_Flag`.

---

### Task 9: Core Visuals & Executive KPI Construction

Constructed primary analytical visuals on Page 1 adhering to visual design standards:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│               HOSPITAL PATIENT ANALYTICS DASHBOARD — HEALTHCARE DATASET               │
│         Patient Demographics · Admissions · Billing · Condition Analysis · Power Query        │
├──────────────┬────────────────────────┬───────────────────────┬────────────────────────┤
│ TOTAL PATIENTS│     TOTAL BILLING      │   AVG BILLING / PT    │   AVG LENGTH OF STAY   │
│    55.5K     │        1.42bn          │        25.54K         │       15.51 Days       │
├──────────────┴───────────┬────────────┴───────────────────────┴──────────┬─────────────┤
│ PATIENT COUNT BY COND.   │ MONTHLY ADMISSIONS BY YEAR                    │ FILTERS     │
│ [===================]    │       /\    /\                                │ [Year     ] │
│ [===================]    │  ____/  \--/  \____                           │ [Condition] │
│ [===================]    │                                               │ [AdmisType] │
├──────────────────────────┼───────────────────────────────────────────────┤             │
│ TOP 10 HOSPITALS REVENUE │ PATIENT DISTRIBUTION BY INSURANCE PROVIDER    │             │
│ [==================]     │               (Donut Chart)                   │             │
│ [================= ]     │             ~20% Equal Share                  │             │
└──────────────────────────┴───────────────────────────────────────────────┴─────────────┘
```

1. **Card 1: Total Patients**: `Count([Patient_ID])` → **55,500 (55.5K)**.
2. **Card 2: Total Revenue**: `Sum([Billing_Amount_Fixed])` → **$1.42bn** formatted with comma separators.
3. **Card 3: Average Billing**: `Average([Billing_Amount_Fixed])` → **$25.54K** (2 decimal formatting).
4. **Card 4: Average Length of Stay**: `Average([Length_of_Stay_Days])` → **15.51 Days**.
5. **Bar Chart: Condition Volume**: Clustered horizontal bar chart sorted descending by patient count. Primary color: `#CC0000` Crimson.
6. **Bar Chart: Hospital Billing**: Clustered horizontal bar chart filtered to **Top 10** hospitals by `Total_Revenue`.
7. **Line Chart: Admissions Velocity**: Multi-year seasonal admissions tracking `Monthly_Count` across `Admission_Month_Num` with `Admission_Year` legend.
8. **Donut Chart: Insurance Share**: Proportion of patients covered by Aetna, Blue Cross, Cigna, Medicare, and UnitedHealthcare.

---

### Task 10: Multi-Dimensional Slicers & Cross-Filtering Logic

#### 10.1–10.3 Slicer Configuration
- **Admission Type Slicer**: Rendered as interactive **Tiles** (`Elective`, `Emergency`, `Urgent`).
- **Medical Condition Slicer**: Rendered as a space-efficient **Dropdown** containing the 6 diagnostic categories.
- **Admission Year Slicer**: Rendered as a continuous numeric **Between Slider** (2019 – 2024).

#### 10.4 Page-Level Filter
- Added `Age_Category` to **Filters on this page**.
- Excluded `'Minor'` by default to direct executive focus toward adult and senior populations (pediatric/minor records remain instantly selectable).

#### 10.5 Visual-Level Filter Guards
- **Top 10 Hospital Bar Chart**: Applied rule `Total_Revenue > 0` to filter out inactive facilities.
- **Monthly Admissions Line Chart**: Applied rule `Admission_Month is not blank` to safeguard against date parsing gaps.

#### 10.6 & 10.7 Visual Interaction Matrix (Edit Interactions)
- **Medical Condition Slicer**:
  - Configured to **Cross-Filter** the Condition Bar Chart, Hospital Bar Chart, Line Chart, and Donut Chart.
  - Set to **None** on KPI Cards where high-level institutional totals should remain static.
- **Cross-Filter Validation**: Selecting `'Cancer'` isolates oncological metrics across all hospital revenue bars, displays cancer patient insurance distributions, and recalculates monthly admissions.

---

### Task 11: Multi-Page Canvas Layout & Formatting

#### Canvas Standardization
- **Canvas Dimensions**: 16:9 Standard Widescreen (`1280 × 720 pixels`).
- **Canvas Background**: Light Grey `#F5F5F5` with `0%` transparency.
- **Grid Alignment**: **Snap to Grid** and **Gridlines** enabled for pixel-perfect card alignment and equal margins.

#### Multi-Page Information Architecture
- **Page 1: Executive Analytics Dashboard**: Macro-level hospital leadership overview.
- **Page 2: Patient Detail**: Granular 13-column operational audit table equipped with word wrap, risk formatting, and hierarchical disease/admission filters.
- **Page 3: Billing Analysis**: Clustered column chart tracking mean billing by department across financial tiers, paired with an insurer billing matrix.

---

### Task 12: Visual Polish, Accessible Palette & Auditing Standards

1. **Theme Consistency**: Applied the Power BI **Executive / Accessible Default** theme.
2. **Color Palette Tokens**:
   - **Primary Action / High Alert**: Crimson Red `#CC0000`
   - **Text & Headings**: Charcoal `#4A4A4A`
   - **Subheadings & Captions**: Slate Grey `#6B7280`
   - **Canvas Background**: Soft Light Grey `#F5F5F5`
   - **Card Background**: Crisp White `#FFFFFF` with light 1pt borders.
3. **Typography Hierarchy**:
   - Page Titles: 18 pt, Bold, Crimson `#CC0000`.
   - Subtitles: 11 pt, Regular, Grey `#6B7280`.
   - KPI Callout Values: 28 pt, Bold, Charcoal `#4A4A4A`.
   - Visual Titles: 12 pt, Bold, Charcoal `#4A4A4A`.
   - Data Labels: 10 pt.
4. **De-Cluttered Visuals**: Stripped redundant vertical gridlines from bar and column charts; retained subtle horizontal reference gridlines.

---

## 📸 Dashboard Screenshots & Visual Showcase

The Power BI report is structured into three dedicated reporting canvases configured in **16:9 widescreen (1280 × 720 px)** with high-contrast executive styling, light grey canvas backgrounds (`#F5F5F5`), and crimson red accent theming (`#CC0000`).

---

### Page 1: Executive Analytics Dashboard
*Provides top-level operational awareness, financial KPIs, disease prevalence distribution, monthly seasonal admission trends, top-billing hospital networks, and health insurance payer mix.*

![Page 1 - Executive Analytics Dashboard](./page1.png)

#### Visual Elements & Structure:
1. **Header Banner**: Crimson header (`#CC0000`, 18pt bold) with descriptive sub-header detailing demography, admissions, and financial scope.
2. **Executive KPI Cards**:
   - **Total Patients**: `55.5K` (55,500 unique patient encounters).
   - **Total Billing**: `$1.42bn` (cumulative hospital charges).
   - **Avg Billing per Patient**: `$25.54K` (mean revenue per stay).
   - **Avg Length of Stay**: `15.51 Days` (mean inpatient duration).
3. **Patients by Medical Condition**: Horizontal clustered bar chart highlighting patient load across Arthritis (9.3K), Diabetes (9.3K), Hypertension (9.2K), Obesity (9.2K), Cancer (9.2K), and Asthma (9.2K).
4. **Monthly Patient Admissions by Year**: Multi-series line chart tracking monthly seasonal admission velocity across 2019–2024 with peak admission spikes in late summer and Q4.
5. **Top 10 Hospitals by Total Billing**: Filtered clustered bar chart displaying top-grossing healthcare systems (e.g., `JOHNSON PLC`, `LLC SMITH`, `SMITH PLC`, each exceeding ~$0.9M–$1.0M).
6. **Patient Distribution by Insurance Provider**: Donut chart displaying balanced payer share (Medicare 20.27%, UnitedHealthcare 20.10%, Blue Cross 20.05%, Aetna 19.93%, Cigna 19.66%).
7. **Interactive Slicer Panel**:
   - **Admission Year**: Range slider (2019 – 2024).
   - **Medical Condition**: Dropdown selector for condition isolation.
   - **Admission Type**: Interactive multi-select tiles (`Elective`, `Emergency`, `Urgent`).

---

### Page 2: Patient Detail & Clinical Risk Grid
*A clinical audit view providing operational healthcare providers and billing auditors with granular row-level patient data, clinical test risk classifications, length of stay, and billing charges.*

![Page 2 - Patient Detail Grid](./page2.png)

#### Visual Elements & Structure:
1. **Granular Clinical Audit Table**:
   - `Name`: Properly capitalized patient full name.
   - `Age` & `Age_Category`: Patient age categorized into **Minor (<18)**, **Adult (18–64)**, and **Senior (65+)**.
   - `Gender`: Male / Female.
   - `Medical Condition`: Primary clinical diagnosis.
   - `Department`: Mapped specialty division (Oncology, Endocrinology, Cardiology, etc.).
   - `Admission Type`: Urgency classification (`Elective`, `Emergency`, `Urgent`).
   - `Stay_Category`: Duration band (`Day Case`, `Short Stay`, `Medium Stay`, `Long Stay`).
   - `Length_of_Stay_Days`: Exact calculated days between admission and discharge.
   - `Billing_Rounded`: Standardized positive financial bill rounded to whole currency units.
   - `Insurance Provider`: Assigned payer.
   - `Test Results`: Laboratory outcome (`Normal`, `Inconclusive`, `Abnormal`).
   - `Risk_Flag`: Automated clinical triage priority (`Low Risk`, `Monitor`, `High Risk`).
2. **Hierarchical Slicer**: Expandable tree filtering by **Medical Condition** and **Admission Type**.

---

### Page 3: Departmental & Financial Billing Matrix
*A financial intelligence canvas analyzing billing tier distribution across hospital departments and cross-tabulating insurer claim liabilities by medical condition.*

![Page 3 - Billing Analysis](./page3.png)

#### Visual Elements & Structure:
1. **Clustered Column Chart**: `Average of Billing_Amount_Fixed by Department and Billing_Tier`:
   - Evaluates billing intensity across **Bariatrics**, **Endocrinology**, **Pulmonology**, **Cardiology**, **Rheumatology**, and **Oncology**.
   - Subdivided by **Billing Tier**:
     - 🔵 **Platinum** (~$45K average)
     - 🔷 **Gold** (~$32K average)
     - 🟠 **Silver** (~$18K average)
     - 🟣 **Standard** (~$5K average)
2. **Financial Cross-Tabulation Matrix**:
   - **Rows**: Medical Condition (Arthritis, Asthma, Cancer, Diabetes, Hypertension, Obesity).
   - **Columns**: Insurance Providers (Aetna, Blue Cross, Cigna, Medicare, UnitedHealthcare).
   - **Values**: Sum of `Billing_Amount_Fixed` with row and column totals totaling **$1.42 Billion ($1,41,75,39,892.46)**.
3. **Temporal Slicer**: `Admission_Year` timeline slider (2019 – 2024).

---

## 📈 Key Business Insights & Clinical Findings

| Domain | Key Observation | Strategic Healthcare Implication |
| :--- | :--- | :--- |
| **Diagnostic Distribution** | Patient count is evenly distributed across conditions (~9.2K–9.3K each: Arthritis 9.3K, Diabetes 9.3K, Hypertension 9.2K, Obesity 9.2K, Cancer 9.2K, Asthma 9.2K). | Demonstrates synthetic data uniformity; hospital capacity must maintain balanced staffing across all 6 core specialty departments. |
| **Payer Mix Balance** | The 5 major insurance providers each capture approximately **20.0%** of total patient volume (Medicare 20.27%, UnitedHealthcare 20.10%, Blue Cross 20.05%, Aetna 19.93%, Cigna 19.66%). | Hospital revenue is not overly reliant on any single commercial payer, mitigating insurer contract renegotiation risks. |
| **Financial Exposure** | Cumulative billing surpasses **$1.417 Billion**, averaging **$25,540 per admission**. | Revenue variance is heavily governed by billing tier rather than medical condition alone, as each condition exhibits ~$23.2M–$23.8M in aggregate charges. |
| **Inpatient Bed Utilization** | Average Length of Stay (LOS) sits at **15.51 days**, ranging from short 1-day day cases to 30-day extended stays. | High average LOS points toward opportunities for bed-turnover optimization, enhanced post-acute discharge planning, and outpatient transition programs. |
| **Clinical Risk Stratification** | Abnormal test results categorize ~33% of patients into the **High Risk** flag. | Enables proactive clinical triage and early clinical nurse specialist intervention to prevent 30-day readmissions. |

---

## 💻 Tools & Technologies Used

- **Microsoft Power BI Desktop (2024 / 2026)**: Tabular modeling, visual design, slicer interactions, and dashboard compilation.
- **Power Query (M Formula Language)**: Comprehensive data transformation, conditional column logic, string sanitization, and table merging.
- **DAX (Data Analysis Expressions)**: Dynamic metric calculations, aggregations, and row-level context evaluations.
- **Microsoft Excel / CSV**: Flat file data storage and lookup table authoring.
- **Mermaid.js**: Pipeline workflow and dimensional relationship visualization.
- **Git & GitHub**: Version control, artifact tracking, and technical documentation.

---

## 📁 Repository File Inventory

```
d:\RD\weekly task\Power BI\PR 2\
│
├── healthcare_dataset.csv       # Primary Kaggle source dataset (55,500 patient records)
├── Condition_Dept_Lookup.csv    # Engineered 2-column condition-to-department lookup table
├── PR2.pbix                     # Complete Power BI Desktop report & data model file
├── page1.png                    # Screenshot: Page 1 Executive Analytics Dashboard
├── page2.png                    # Screenshot: Page 2 Patient Detail & Clinical Risk Grid
├── page3.png                    # Screenshot: Page 3 Departmental & Financial Billing Matrix
└── README.md                    # Project documentation & Power Query technical guide
```

---

## 🚀 How to Run & Reproduce This Project

### Prerequisites
- Windows 10/11
- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free download)

### Step-by-Step Instructions

1. **Clone or Download the Repository**:
   ```bash
   git clone https://github.com/krishpatel2985/PR-2-of-Power-BI
   ```
2. **Verify Data Source Paths**:
   - Open **Power BI Desktop**.
   - Open [`PR2.pbix`](./PR2.pbix).
   - If the file was moved to a new directory, navigate to:
     `Home → Transform Data → Data Source Settings`.
   - Click **Change Source** on both `healthcare_dataset.csv` and `Condition_Dept_Lookup.csv` and point to their local paths on your machine.
3. **Inspect the Power Query Pipeline**:
   - Click **Transform Data** to launch Power Query Editor.
   - Inspect the **Applied Steps** pane on `healthcare_dataset` to review all 20 standardized M transformation steps.
   - Explore the four summary queries: `Condition_Summary`, `Hospital_Summary`, `Insurance_Summary`, and `Monthly_Admissions`.
4. **Test Dynamic M Parameters**:
   - In Power Query, click **Manage Parameters**.
   - Change `MinAge` from `18` to `65` and click **Close & Apply** to dynamically filter the entire dashboard to geriatric analytics.
5. **Interact with the Dashboard**:
   - Toggle between **Page 1 (Analytics Dashboard)**, **Page 2 (Patient Detail)**, and **Page 3 (Billing Analysis)**.
   - Test cross-filtering by selecting tiles in the `Admission Type` slicer or clicking individual disease bars.

---

## 👨‍💻 Author & Acknowledgments

- **Project Developer**: Data Analytics & BI Engineering Team
- **Original Dataset**: Published on Kaggle by **Prasad Patil** ([@prasad22](https://www.kaggle.com/datasets/prasad22/healthcare-dataset))
- **Course / Assessment**: Power Query & Business Intelligence Practical Project (Component A Evaluation)

---

<p align="center">
  <b>Hospital Patient Analytics Dashboard</b> • Built with Power BI Desktop & Power Query (M)
</p>
