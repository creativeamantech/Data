# Loan Collection & EMI Payment Tracking Tool — SKILL.md

## ⚠️ CRITICAL: Dynamic Column Mapping Rule

**NEVER hardcode column letters (A, B, R, AA, etc.).**
Always locate columns by their **header name** at runtime.
Columns may be added, removed, or reordered across different file versions.
At the start of every operation, scan row 1 to build a header → column mapping dynamically.

```python
# Always do this first before any calculation
import pandas as pd
df = pd.read_excel('file.xlsx')
# Access columns by header name only
# df['emi_amt'], df['principal_outstanding'], df['DAC'], etc.
```

---

## 1. Input Columns (User-Provided / Hardcoded Data)

These columns are provided in the main data file and are never auto-calculated:

| Header Name | Description |
|-------------|-------------|
| `agreementid` | Unique Loan ID (primary key) |
| `bom_bkt` | Bucket number (1 = 1 EMI overdue, 2 = 2 EMIs overdue, etc.) |
| `emi_amt` | Monthly EMI amount |
| `principal_outstanding` | Outstanding principal (POS) |
| `bcc_pending` | Bounce charges pending |
| `penal_pending` | Penal charges pending |
| `Approx Forclosure` | Total to close loan (principal_outstanding + bcc_pending + penal_pending) |
| `State` | State name (for pivot grouping & target calculation) |
| `City` | City name (for citywise pivot) |
| `Executive Name` | Team member name |
| `Remove` | Manual flag to exclude a record from calculations |
| `Date` | Date of collection |
| `DAC` | Direct/Cash collection (SFDC + Online from paid file) |
| `ECS` | ECS auto-debit payment |
| `Special` | Special/extra payment |
| `New Total` | Manually adjusted total (optional override) |
| `Settlement Approved Amount` | Negotiated settlement amount (if applicable) |
| `Last Month Paid Flag` | Manual flag — marked paid without any collection this month |

---

## 2. Calculated Columns (Auto-Derived)

All calculated columns must be derived from input columns using header names only:

| Header Name | Formula Logic |
|-------------|---------------|
| `1 EMI` | `emi_amt × 1` |
| `2 EMI` | `emi_amt × 2` |
| `3 EMI` | `emi_amt × 3` |
| `4 EMI` | `emi_amt × 4` |
| `Total` | `DAC + ECS + Special` |
| `Remaining` | `Total − New Total` |
| `Total/EMI` | `Total ÷ emi_amt` |
| `Short in 1` | If Total = 0 or Approx Forclosure = 0 → blank; If Total < 1 EMI → (1 EMI − Total); else 0 |
| `Short in 2` | If Total = 0 or Approx Forclosure = 0 → blank; If Total > 1 EMI and < 2 EMI → (2 EMI − Total); else blank |
| `ECS Count` | If DAC ≥ 1 EMI → blank; If (ECS + Special) ≥ 1 EMI → 1; else blank |
| `ECS POS` | If DAC ≥ 1 EMI → blank; If (ECS + Special) ≥ 1 EMI → principal_outstanding; else blank |
| `RB Condition check for 2 emi` | `2 EMI − Total` |
| `POS Cleared` | `principal_outstanding − Total` |
| `Forclosure Cleared` | `Approx Forclosure − Total` |
| `EMI Count` | See Section 3 |
| `Team Paid Count` | See Section 4 |
| `Team Unpaid` | 1 if `Team Paid Count` is blank; else blank |
| `Team Paid POS` | `principal_outstanding` if `Team Paid Count` = 1; else blank |
| `Team RB POS` | `principal_outstanding` if `RB Condition check for 2 emi` ≤ 0; else blank |
| `Main Paid Count` | See Section 4 |
| `Unpaid` | 1 if `Main Paid Count` is blank; else 0 |
| `Main unpaid POS` | `principal_outstanding` if `Unpaid` ≥ 1; else blank |
| `Main Paid POS` | `principal_outstanding` if `Main Paid Count` = 1; else blank |
| `RollBack POS` | `principal_outstanding` if (`RB Condition check for 2 emi` ≤ 0 OR `POS Cleared` ≤ 0); else blank |

---

## 3. EMI Count Logic

EMI Count measures how many EMIs are covered by payment, capped by POS and Bucket.

### Step 1 — Determine Payment Amount to Use
- **Regular Case:** Use `Total` (DAC + ECS + Special)
- **Settlement Case:** Use `Settlement Approved Amount` (only if `DAC` ≥ `Settlement Approved Amount`)

### Step 2 — Raw EMI Count
```
payment = Total (regular) or Settlement Approved Amount (settlement)

If payment >= 4 EMI → Raw Count = 4
If payment >= 3 EMI → Raw Count = 3
If payment >= 2 EMI → Raw Count = 2
If payment >= 1 EMI → Raw Count = 1
If payment <  1 EMI → Raw Count = 0
```

### Step 3 — Minimum Override Rules
```
If Raw Count = 0:
  Case A: Forclosure Cleared <= 0 → Count = 1 (loan fully closed)
  Case B: Settlement Approved Amount < 1 EMI
          AND DAC >= Settlement Approved Amount → Count = 1
  Else: Count = 0

If Raw Count > 0:
  If principal_outstanding < (Raw Count × emi_amt):
    → Count = 1 (POS is less than what raw count implies, cap at 1)
```

### Step 4 — Bucket Cap
```
Max EMI Count = bom_bkt + 1

Bucket 1 → Max = 2
Bucket 2 → Max = 3
Bucket 3 → Max = 4
... and so on

Final EMI Count = MIN(Count after Step 3, bom_bkt + 1)
```

### Step 5 — Last Month Paid Override
```
If Last Month Paid Flag is set → EMI Count = 1 (bypass all above steps)
```

### Full EMI Count Decision Tree
```
Is Last Month Paid Flag set?
├── YES → EMI Count = 1 ✅ STOP
└── NO  →
        Is Settlement Approved Amount present?
        ├── YES → Is DAC >= Settlement Approved Amount?
        │         ├── NO  → EMI Count = 0 ❌ STOP
        │         └── YES → Use Settlement Approved Amount
        │                    → Apply Steps 2, 3, 4
        └── NO  → Use Total
                   → Apply Steps 2, 3, 4
```

---

## 4. Paid Classification Logic

### 4.1 Team Paid Count
```
If ANY of the following is true → Team Paid Count = 1 (Paid)
  ✅ Total >= 1 EMI
  ✅ Forclosure Cleared <= 0

Otherwise → Team Paid Count = blank (Unpaid)
```

### 4.2 Main Paid Count
```
If ANY of the following is true → Main Paid Count = 1 (Paid)
  ✅ Total >= 1 EMI
  ✅ POS Cleared <= 0
  ✅ Forclosure Cleared <= 0

Otherwise → Main Paid Count = blank (Unpaid)
```

### Key Difference — Team vs Main
| Condition | Team Level | Main Level |
|-----------|-----------|------------|
| Total ≥ 1 EMI | ✅ Counts | ✅ Counts |
| POS Cleared ≤ 0 | ❌ Not checked | ✅ Counts |
| Foreclosure Cleared ≤ 0 | ✅ Counts | ✅ Counts |

**Main Level is more lenient** — also marks Paid when only POS is cleared.
**Team Level is stricter** — requires full EMI payment or full foreclosure closure.

### 4.3 Last Month Paid Override
```
If Last Month Paid Flag is set:
  Team Paid Count = 1
  Main Paid Count = 1
  (No collection amount required, DAC/ECS/Special can be 0)
```

---

## 5. Data Input Flow

### 5.1 Paid File Structure
The paid file is uploaded separately and matched into the main file using `agreementid`.

| Paid File Header | Maps To Main File Header | Logic |
|-----------------|--------------------------|-------|
| `AGREEMENTID` | `agreementid` | Lookup key |
| `SFDC` + `Online` | `DAC` | Sum of both |
| `ECS` | `ECS` | Direct map |
| `Special Pres` | `Special` | Direct map |

### 5.2 Manual Entry & Override Priority
```
Priority Logic (evaluated in this exact order):
1. agreementid found in Paid File → Use Paid File amount (auto override) ✅
2. agreementid NOT in Paid File   → Keep existing manual entry locked 🔒
3. No manual entry & not in file  → Blank (open for manual input)

Persistence Rules:
- Manual entries SURVIVE paid file re-uploads when agreementid is absent
- When Paid File eventually contains the agreementid → Auto override manual entry
- NEVER wipe a manual entry unless Paid File explicitly has that agreementid
```

### 5.3 Settlement Cases
```
Validation Rule:
  DAC >= Settlement Approved Amount → Settlement Valid ✅
  DAC <  Settlement Approved Amount → Not Settled ❌ (EMI Count = 0)

EMI Count for Settlement:
  Uses Settlement Approved Amount (not DAC) for raw EMI count calculation
  Minimum override: If Settlement Approved Amount < 1 EMI → EMI Count = 1
  POS cap still applies (Section 3, Step 3)
  Bucket cap still applies (Section 3, Step 4)
```

### 5.4 Last Month Paid Cases
```
- Manually flagged via Last Month Paid Flag column
- Auto classified as Paid (Team & Main) with no collection amount
- EMI Count = 1 automatically
- DAC, ECS, Special remain 0 or blank
```

---

## 6. Pivot Reports

### 6.1 Citywise Performance Pivot

**Grouping:** Each row = one City
**Target:** Configured per State (X%), applied to all cities in that state
**No State subtotal rows — flat city list only**

| Column Header | Calculation |
|---------------|-------------|
| `Collection` | SUM of `DAC` for that city |
| `Sum of %` | SUM(`Main Paid POS`) / SUM(`principal_outstanding`) |
| `Rollback %` | SUM(`RollBack POS`) / SUM(`principal_outstanding`) |
| `Total Count` | COUNT of `agreementid` |
| `Total POS` | SUM of `principal_outstanding` |
| `Total Paid` | COUNT where `Main Paid Count` = 1 |
| `Total Paid POS` | SUM of `Main Paid POS` |
| `Sum of Target` | (SUM(`principal_outstanding`) × State X%) − SUM(`Main Paid POS`) |

**Target Configuration:**
```
Each State has its own X% → manually set in software settings
City Target = (City Total POS × Parent State X%) − City Main Paid POS
Target is dynamic — recalculates automatically as collections update
```

---

### 6.2 Team Overall Pivot

**Grouping:** `bom_bkt` (outer) → `Executive Name` (inner)
**No Target column | No Rollback % column**

| Column Header | Calculation |
|---------------|-------------|
| `Collection` | SUM of `DAC` |
| `Total Count` | COUNT of `agreementid` |
| `Paid Count` | COUNT where `Team Paid Count` = 1 |
| `Total POS` | SUM of `principal_outstanding` |
| `Paid POS` | SUM of `Team Paid POS` |
| `Total %` | SUM(`Team Paid POS`) / SUM(`principal_outstanding`) |

---

### 6.3 City × Team Cross-Tab Pivot

**Type:** Matrix (cross-tab)
**Filter:** By `bom_bkt` — one separate view per bucket
**Rows:** `City`
**Columns:** `Executive Name` values (dynamic — one column per unique executive)
**Cell Value:** `Total %` = SUM(`Team Paid POS`) / SUM(`principal_outstanding`)
               for that Executive × City combination

```
Example (Bucket 1 filtered):
          Aarti    Ankita   Bharti   Grand Total
ANAND     44.39%                     44.39%
INDORE             45.28%             45.28%
NAGPUR    41.88%   38.00%   45.25%   41.70%

Blank cell = Executive has no accounts in that city
Grand Total row    = Executive overall % across all cities in that bucket
Grand Total column = City overall % across all executives in that bucket
```

---

## 7. Edge Cases & Examples

### 7.1 Foreclosure Amount < 1 EMI — Minimum Override
```
EMI = 2000, POS = 1500, Approx Forclosure = 1500, Payment = 1500
  Raw EMI Count     = 0 (1500 < 2000)
  Forclosure Cleared = 1500 - 1500 = 0 ≤ 0 ✅
  → EMI Count = 1 (minimum override)
  → Team Paid = 1 ✅ (Forclosure Cleared)
  → Main Paid = 1 ✅ (Forclosure Cleared)
```

### 7.2 POS Less Than 1 EMI — Always Count 1
```
EMI = 2000, POS = 1500, Payment = 3200
  Raw EMI Count = 1 (3200 >= 2000 but 3200 < 4000)
  POS (1500) < 1 EMI (2000)
  → EMI Count = 1 (POS cap forces count to 1)
```

### 7.3 POS Cleared but Foreclosure Not Cleared
```
EMI = 2000, POS = 3000, Approx Forclosure = 5000, Payment = 3200
  POS Cleared        = 3000 - 3200 = -200 ≤ 0 ✅
  Forclosure Cleared = 5000 - 3200 = 1800 > 0 ❌

  Team Paid → ❌ Unpaid (POS cleared alone not sufficient for Team)
  Main Paid → ✅ Paid   (POS cleared is sufficient for Main)
```

### 7.4 Settlement — Approved Less Than 1 EMI, Payment Valid
```
EMI = 2000, POS = 5000, Settlement Approved = 1500, DAC = 1600
  DAC >= Settlement Approved? → 1600 >= 1500 ✅ (Valid settlement)
  Settlement Approved < 1 EMI? → 1500 < 2000 ✅
  → EMI Count = 1 (minimum override for settlement)
```

### 7.5 Settlement — Payment Less Than Approved
```
EMI = 2000, Settlement Approved = 3000, DAC = 2500
  DAC >= Settlement Approved? → 2500 >= 3000 ❌ (Invalid settlement)
  → EMI Count = 0, Not counted as Paid
```

---

## 8. Complete Rules Summary

```
DATA ENTRY RULES:
  Paid File (VLOOKUP by agreementid) → DAC, ECS, Special
  Manual Entry → persists if agreementid absent from paid file
  Paid File auto-overrides manual when agreementid is present
  Settlement → validate DAC >= Approved Amount, use Approved for EMI count
  Last Month Paid → manual flag, auto Paid, EMI Count = 1

EMI COUNT RULES:
  Use Total for regular; Settlement Approved Amount for settlement cases
  Raw count: compare payment to 1/2/3/4 EMI thresholds
  If POS < (Raw Count × emi_amt) → Count = 1
  If Foreclosure Cleared (≤ 0) → Count = min 1
  If Settlement Approved < 1 EMI and valid → Count = 1
  Bucket cap = bom_bkt + 1
  Last Month Paid flag → always 1, skip all checks

TEAM PAID RULES:
  Total >= 1 EMI OR Foreclosure Cleared

MAIN PAID RULES (more lenient):
  Total >= 1 EMI OR POS Cleared OR Foreclosure Cleared

PIVOT RULES:
  City Pivot   → Main Paid logic; State X% target per city
  Team Pivot   → Team Paid logic; Bucket → Executive grouping; no target
  City×Team    → Cross-tab matrix; filtered by Bucket; Total % only
```

---

## 9. Software Requirements

### Core Features
- Upload main data file (Excel/CSV) — detect columns dynamically by header name
- Upload paid file → auto VLOOKUP/match by `agreementid`
- Manual entry for `DAC`, `ECS`, `Special` per agreement
- Manual entry persistence (never overwrite unless paid file has the same ID)
- Settlement amount entry (VLOOKUP or manual per agreement)
- Last Month Paid manual flag per agreement
- State-wise X% target configuration (manually set, saved in software)
- All 3 pivot reports with bucket filter
- Export/download of processed data and reports

### Dynamic Column Detection (MANDATORY)
```
At runtime, always:
1. Read row 1 of uploaded file as headers
2. Build a dynamic { headerName: columnIndex } map
3. Use header names exclusively for all lookups and calculations
4. Never assume any column is in a fixed position
5. Gracefully handle missing optional columns (Settlement, Last Month Paid, etc.)
```
