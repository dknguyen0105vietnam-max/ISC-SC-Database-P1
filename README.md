# ISC SCM Tool (Supply Chain Management)

A Google Apps Script-based Supply Chain Management system that integrates Google Sheets with Google BigQuery. It facilitates planning, sourcing, order management, and execution monitoring.

## 🏗️ Architecture

*   **Frontend:** Google Sheets (User Interface for data entry and reporting).
*   **Backend:** Google Apps Script (Orchestration logic, API wrappers).
*   **Database:** BigQuery (Data warehousing, complex transformations via Stored Procedures).
*   **Zones Concept:**
    *   **Zone A (Green):** System Data (Clean/Read-Only).
    *   **Zone B (Blue):** User Input (Raw Data).
    *   **Zone C (Yellow):** Helper Formulas.

## 📦 Modules

### 1. Module 1: Planning Engine (M1)
**Purpose:** Ingests production plans and BOM data.

**Key Features:**
*   **Uploads:** Production Order drafts and BOM Order lists.
*   **Validation:** Splits batches and validates data against system rules.
*   **Fetch Skeletons:** Fetches pending "skeletons" (missing master data) for completion.

**Input Sheets:** `Production_Order_Draft`, `BOM_Order_List_Draft`, `BOM_Data_Staging`.

### 2. Module 2: Balancing Engine (M2)
**Purpose:** Matches demand with supply to identify shortages.

**Key Features:**
*   **Nightly Freeze:** Runs a regenerative MRP to allocate stock (Scheduled at 04:00 AM).
*   **Shortage List:** Generates `PR_Draft` based on supply/demand matching.

**Input Sheets:** None (Orchestrator).

### 3. Module 3: Procurement Master Data (M3)
**Purpose:** Manages supplier info, capacity, and procurement decisions.

**Key Features:**
*   **Master Data:** Updates Supplier Master Data and Capacity.
*   **PR Management:** Converts Shortages (PR Drafts) into Purchase Requests (PRs).
*   **Boomerang Logic:** Returns validation errors directly to the sheet for correction.

**Input Sheets:** `Supplier_Information_Staging`, `Supplier_Capacity_Staging`, `PR_Staging`.

### 4. Module 4: Execution Engine (M4)
**Purpose:** Tracks inventory and PO execution.

**Key Features:**
*   **Stock Counts:** Uploads "Trash Bin" inventory counts.
*   **Monday Protocol:** Synchronizes inventory truth and calculates variances.
*   **Regex Cleaning:** Normalizes unit codes during ingestion.

**Input Sheets:** `Stock_Count_Upload`.

## ⚙️ Setup & Installation

### Requirements
*   Google Workspace Account.
*   Google Cloud Platform Project with BigQuery enabled.
*   `ISC_SCM_Core_Lib` library installed.

### Configuration
1.  **Environment:** Set `PROJECT_ID` and `DATASET_ID` in `Config_Env.txt`.
2.  **Schema:** Define table schemas and layouts in `Config_Schema.txt`.

### Deployment
1.  Deploy as a Google Apps Script project attached to a Spreadsheet.
2.  Run `admin_InstallTrigger` in M2 to set up the nightly scheduler.

## 🚀 Usage

1.  **Rebuild:** Admin tools can rebuild sheets to ensure correct formatting (Zone A/B/C).
2.  **Input:** User enters data in Zone B (Blue).
3.  **Upload:** User clicks "Push Data" (or similar) in the custom menu (e.g., "ISC Menu", "ISC Module 2").
4.  **Validation:** System pushes to BigQuery, runs stored procedures, and alerts success/failure.
5.  **Feedback:** Errors are returned to the sheet or logged.

## 🛠️ Technical Details

*   **Libraries:** Uses `ISC_SCM_Core_Lib` for core functionality.
*   **BigQuery:** Uses Stored Procedures (e.g., `SP_SPLIT_BATCH_GATE`, `SP_RUN_MATCHING_ENGINE`) for heavy processing.
*   **Timezone:** Asia/Ho_Chi_Minh.
