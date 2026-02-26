# Frontend Build Prompt — Loan Collection & EMI Tracking Web App

## ROLE
You are a senior React frontend developer building a **production-grade Loan Collection & EMI Payment Tracking Web Application**. Your job is ONLY the frontend. The backend API is already built and documented below. Build a polished, dark-themed, data-dense dashboard application that feels like a professional fintech tool — not a generic admin panel.

---

## TECH STACK (Frontend Only)

```
Framework     : React 18 + Vite
Styling       : Tailwind CSS (utility classes only, no custom CSS files)
Routing       : React Router v6
HTTP Client   : Axios (with interceptors for JWT refresh)
Charts        : Recharts
Excel Export  : SheetJS (xlsx)
File Parsing  : SheetJS (xlsx) — for client-side preview before upload
Notifications : React Hot Toast
Icons         : Lucide React
State         : React Context + useReducer (no Redux needed)
Forms         : React Hook Form
Date          : date-fns
Fonts         : Google Fonts — Syne (headings) + DM Mono (data/numbers)
```

---

## DESIGN SYSTEM

### Color Palette (use as Tailwind CSS variables or inline styles)

```css
--bg-base      : #0B0F1A   /* Page background */
--bg-card      : #111827   /* Card / panel background */
--bg-hover     : #1a2236   /* Table row hover, input focus bg */
--border       : #1E2A3B   /* All borders */
--border-light : #263548   /* Subtle dividers */

--text-primary : #E2E8F0   /* Main text */
--text-dim     : #64748B   /* Labels, secondary info */
--text-muted   : #374151   /* Disabled, placeholders */

--accent        : #F59E0B  /* Amber — primary accent, CTAs, highlights */
--accent-dim    : #78350F  /* Amber background tint */
--accent-text   : #000000  /* Text on amber backgrounds */

--success       : #10B981  /* Paid, positive, achieved */
--success-dim   : #064E3B  /* Success background tint */
--danger        : #EF4444  /* Unpaid, error, overdue */
--danger-dim    : #7F1D1D  /* Danger background tint */
--warning       : #F59E0B  /* Targets pending, caution */
--info          : #3B82F6  /* Informational, rollback */
--purple        : #A855F7  /* Rollback POS highlight */
```

### Typography

```css
/* Headings, tab labels, section titles */
font-family: 'Syne', sans-serif;
font-weight: 700 or 800;

/* All data, numbers, table content, inputs */
font-family: 'DM Mono', monospace;
font-weight: 400 or 500;
```

### Spacing & Sizing

```
Page padding     : 24px
Card padding     : 20px
Table cell pad   : 10px 12px
Input height     : 32px
Button height    : 34px
Border radius    : 8px (cards), 6px (buttons/inputs), 4px (badges)
Sidebar width    : 220px (expanded), 60px (collapsed)
Header height    : 56px
```

### Component Patterns

**Stat Card:**
```
- Background: bg-card
- Top border accent (3px, colored per metric type)
- Label: 10px, dim, UPPERCASE, letter-spacing: 2
- Value: 22px, Syne bold, colored
- Sub-label: 11px, dim
```

**Data Table:**
```
- Sticky header row with dim colored text
- Alternating row background: #ffffff05 / transparent
- Row hover: bg-hover
- Numbers: right-aligned, DM Mono
- Text: left-aligned
- Color-coded status cells (paid=green, unpaid=red)
- Sortable headers: show ↑↓ arrows on hover, filled on active sort
```

**Badge:**
```
- PAID   : bg green/20, text green, rounded-sm
- UNPAID : bg red/20, text red
- Bucket : bg amber/20, text amber
- Manual : bg blue/20, text blue (🔒 locked manual entry)
- File   : bg purple/20, text purple (📁 from paid file)
```

**Input Fields:**
```
- Background: #0d1421
- Border: border-color
- Focus: 1px amber outline
- Font: DM Mono
- Highlight: amber border if manually overridden
- Green border if value from paid file
```

---

## PROJECT STRUCTURE

```
src/
├── main.jsx
├── App.jsx                    # Router setup + auth guard
├── contexts/
│   ├── AuthContext.jsx        # User session, login/logout
│   └── DataContext.jsx        # Global records state + calculations
├── hooks/
│   ├── useAuth.js
│   ├── useRecords.js
│   └── usePivots.js
├── lib/
│   ├── api.js                 # Axios instance + interceptors
│   ├── calculations.js        # calculateRow() — pure function
│   ├── pivots.js              # buildCityPivot(), buildTeamPivot(), buildCrossTab()
│   ├── fileParser.js          # parseMainFile(), parsePaidFile() using SheetJS
│   ├── exporter.js            # exportToExcel() for all tables
│   └── formatters.js          # fmtCur(), fmtPct(), fmtNum()
├── components/
│   ├── layout/
│   │   ├── Sidebar.jsx
│   │   ├── Header.jsx
│   │   └── Layout.jsx
│   ├── ui/
│   │   ├── StatCard.jsx
│   │   ├── Badge.jsx
│   │   ├── DataTable.jsx      # Reusable sortable table
│   │   ├── Modal.jsx
│   │   ├── UploadZone.jsx
│   │   ├── Spinner.jsx
│   │   ├── SkeletonRow.jsx
│   │   └── PermissionGate.jsx # Hides children if no permission
│   └── charts/
│       ├── CollectionBarChart.jsx
│       ├── PaidDonutChart.jsx
│       └── BucketDistribution.jsx
├── pages/
│   ├── Login.jsx
│   ├── Dashboard.jsx
│   ├── DataEntry.jsx
│   ├── CityPivot.jsx
│   ├── TeamPivot.jsx
│   ├── CityTeamMatrix.jsx
│   ├── Settings.jsx
│   └── AuditLog.jsx
└── constants/
    └── permissions.js         # View keys and default role mappings
```

---

## CALCULATION ENGINE (lib/calculations.js)

**This must be implemented exactly. Copy this into `lib/calculations.js`:**

```javascript
export function calculateRow(row) {
  const e   = Number(row.emi_amt) || 0;
  const pos = Number(row.principal_outstanding) || 0;
  const dac = Number(row.DAC) || 0;
  const ecs = Number(row.ECS) || 0;
  const special  = Number(row.Special) || 0;
  const approxFC = Number(row['Approx Forclosure']) || 0;
  const bkt      = Number(row.bom_bkt) || 1;
  const settlement    = row['Settlement Approved Amount'] != null ? Number(row['Settlement Approved Amount']) : null;
  const lastMonthPaid = Boolean(row['Last Month Paid Flag']);

  const emi1 = e, emi2 = e * 2, emi3 = e * 3, emi4 = e * 4;
  const total        = dac + ecs + special;
  const newTotal     = Number(row['New Total']) || 0;
  const remaining    = total - newTotal;
  const totalPerEmi  = e > 0 ? total / e : 0;
  const posCleared   = pos - total;
  const fcCleared    = approxFC - total;
  const rbCondition  = emi2 - total;  // RB Condition check for 2 emi

  // Short in 1 & 2
  const shortIn1 = (!approxFC || !total) ? null : (total < emi1 ? emi1 - total : 0);
  const shortIn2 = (!approxFC || !total) ? null
    : (total > emi1 && total < emi2 ? emi2 - total : null);

  // ECS Count & ECS POS
  const ecsCount = dac >= emi1 ? null : ((ecs + special) >= emi1 ? 1 : null);
  const ecsPOS   = dac >= emi1 ? null : ((ecs + special) >= emi1 ? pos : null);

  // ── EMI COUNT ────────────────────────────────────
  let emiCount = 0;
  if (lastMonthPaid) {
    emiCount = 1;
  } else {
    let pmt = total;
    let settlementValid = false;
    if (settlement !== null) {
      if (dac >= settlement) { settlementValid = true; pmt = settlement; }
      else pmt = 0;
    }
    let raw = 0;
    if (pmt >= emi4) raw = 4;
    else if (pmt >= emi3) raw = 3;
    else if (pmt >= emi2) raw = 2;
    else if (pmt >= emi1) raw = 1;

    if (raw === 0) {
      if (fcCleared <= 0) raw = 1;
      else if (settlement !== null && settlement < emi1 && settlementValid) raw = 1;
    } else {
      if (pos < raw * e) raw = 1; // POS less than implied EMIs → cap at 1
    }
    emiCount = Math.min(raw, bkt + 1); // Bucket cap
  }

  // ── TEAM PAID ────────────────────────────────────
  // Total >= 1 EMI  OR  Foreclosure Cleared  OR  Last Month Paid
  const teamPaid    = (total >= emi1 || fcCleared <= 0 || lastMonthPaid) ? 1 : null;
  const teamUnpaid  = teamPaid ? null : 1;
  const teamPaidPOS = teamPaid ? pos : null;
  const teamRBPOS   = rbCondition <= 0 ? pos : null;

  // ── MAIN PAID ────────────────────────────────────
  // Total >= 1 EMI  OR  POS Cleared  OR  Foreclosure Cleared  OR  Last Month Paid
  const mainPaid      = (total >= emi1 || posCleared <= 0 || fcCleared <= 0 || lastMonthPaid) ? 1 : null;
  const unpaid        = mainPaid ? 0 : 1;
  const mainUnpaidPOS = unpaid ? pos : null;
  const mainPaidPOS   = mainPaid ? pos : null;
  const rollbackPOS   = (rbCondition <= 0 || posCleared <= 0) ? pos : null;

  return {
    // Thresholds
    emi1, emi2, emi3, emi4,
    // Payment totals
    total, remaining, totalPerEmi,
    // Shortfalls
    shortIn1, shortIn2,
    // ECS
    ecsCount, ecsPOS,
    // Status checks
    rbCondition, posCleared, fcCleared,
    // EMI Count
    emiCount,
    // Team
    teamPaid, teamUnpaid, teamPaidPOS, teamRBPOS,
    // Main
    mainPaid, unpaid, mainUnpaidPOS, mainPaidPOS, rollbackPOS,
  };
}
```

---

## FILE PARSER (lib/fileParser.js)

```javascript
import * as XLSX from 'xlsx';

// Always use header names, never column indices
export function parseMainFile(fileBuffer) {
  const wb = XLSX.read(fileBuffer, { type: 'array' });
  const rows = XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]], { defval: null });

  return rows.map(row => ({
    agreementid:            String(row['agreementid'] || row['AGREEMENTID'] || '').trim(),
    bom_bkt:                parseInt(row['bom_bkt']) || 1,
    emi_amt:                parseFloat(row['emi_amt']) || 0,
    principal_outstanding:  parseFloat(row['principal_outstanding']) || 0,
    bcc_pending:            parseFloat(row['bcc_pending']) || 0,
    penal_pending:          parseFloat(row['penal_pending']) || 0,
    'Approx Forclosure':    parseFloat(row['Approx Forclosure'] || row['approx_forclosure']) || 0,
    State:                  String(row['State'] || row['state'] || '').trim().toUpperCase(),
    City:                   String(row['City'] || row['city'] || '').trim().toUpperCase(),
    'Executive Name':       String(row['Executive Name'] || row['executive_name'] || '').trim(),
    DAC:                    parseFloat(row['DAC'] || row['dac']) || 0,
    ECS:                    parseFloat(row['ECS'] || row['ecs']) || 0,
    Special:                parseFloat(row['Special'] || row['special']) || 0,
    'New Total':            parseFloat(row['New Total']) || 0,
    'Settlement Approved Amount': parseFloat(row['Settlement Approved Amount']) || null,
    'Last Month Paid Flag': Boolean(row['Last Month Paid Flag']),
    _dacSource:             'FILE',
    _ecsSource:             'FILE',
    _specialSource:         'FILE',
  })).filter(r => r.agreementid);
}

export function parsePaidFile(fileBuffer) {
  const wb = XLSX.read(fileBuffer, { type: 'array' });
  const rows = XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]], { defval: null });

  return rows.map(row => {
    const sfdc   = parseFloat(row['SFDC'] || row['sfdc']) || 0;
    const online = parseFloat(row['Online'] || row['online']) || 0;
    return {
      agreementid: String(row['AGREEMENTID'] || row['agreementid'] || '').trim(),
      DAC:         sfdc + online,
      ECS:         parseFloat(row['ECS'] || row['ecs']) || 0,
      Special:     parseFloat(row['Special Pres'] || row['Special'] || row['special']) || 0,
    };
  }).filter(r => r.agreementid);
}

// Merge paid file into existing records
// Priority: Paid File overrides ALL (even manual) when ID matches
// Manual entry persists ONLY when ID is absent from paid file
export function mergePaidIntoRecords(existingRecords, paidRows) {
  const paidMap = {};
  paidRows.forEach(r => { paidMap[r.agreementid] = r; });

  return existingRecords.map(rec => {
    const match = paidMap[String(rec.agreementid)];
    if (match) {
      return { ...rec, DAC: match.DAC, ECS: match.ECS, Special: match.Special,
               _dacSource: 'PAID_FILE', _ecsSource: 'PAID_FILE', _specialSource: 'PAID_FILE' };
    }
    return rec; // Keep manual entry as-is
  });
}
```

---

## PIVOT BUILDERS (lib/pivots.js)

```javascript
import { calculateRow } from './calculations';

export function buildCityPivot(records, stateTargets = {}) {
  const map = {};
  records.forEach(r => {
    const c = calculateRow(r);
    const city = r.City || r.city || 'UNKNOWN';
    const state = r.State || r.state || 'UNKNOWN';
    if (!map[city]) map[city] = { city, state, collection:0, count:0, totalPOS:0, paid:0, paidPOS:0, rollbackPOS:0 };
    map[city].collection  += r.DAC || 0;
    map[city].count       += 1;
    map[city].totalPOS    += r.principal_outstanding || 0;
    if (c.mainPaid === 1) map[city].paid += 1;
    map[city].paidPOS     += c.mainPaidPOS || 0;
    map[city].rollbackPOS += c.rollbackPOS || 0;
  });
  return Object.values(map).map(city => {
    const xPct = stateTargets[city.state] || 0;
    return {
      ...city,
      pct:         city.totalPOS ? city.paidPOS / city.totalPOS : 0,
      rollbackPct: city.totalPOS ? city.rollbackPOS / city.totalPOS : 0,
      target:      (city.totalPOS * xPct / 100) - city.paidPOS,
    };
  }).sort((a, b) => b.collection - a.collection);
}

export function buildTeamPivot(records) {
  const map = {};
  records.forEach(r => {
    const c = calculateRow(r);
    const key = `${r.bom_bkt}__${r['Executive Name'] || r.executive_name}`;
    if (!map[key]) map[key] = { bkt: r.bom_bkt, exec: r['Executive Name'] || r.executive_name || 'UNKNOWN',
                                collection:0, count:0, totalPOS:0, paid:0, paidPOS:0 };
    map[key].collection += r.DAC || 0;
    map[key].count      += 1;
    map[key].totalPOS   += r.principal_outstanding || 0;
    if (c.teamPaid === 1) map[key].paid += 1;
    map[key].paidPOS    += c.teamPaidPOS || 0;
  });
  return Object.values(map)
    .map(e => ({ ...e, pct: e.totalPOS ? e.paidPOS / e.totalPOS : 0 }))
    .sort((a, b) => a.bkt - b.bkt || a.exec.localeCompare(b.exec));
}

export function buildCrossTab(records, bucketFilter) {
  const filtered = records.filter(r => r.bom_bkt === Number(bucketFilter));
  const execs = [...new Set(filtered.map(r => r['Executive Name'] || r.executive_name))].sort();
  const cities = [...new Set(filtered.map(r => r.City || r.city))].sort();
  const matrix = {};
  filtered.forEach(r => {
    const c    = calculateRow(r);
    const city = r.City || r.city;
    const exec = r['Executive Name'] || r.executive_name;
    if (!matrix[city]) matrix[city] = {};
    if (!matrix[city][exec]) matrix[city][exec] = { paidPOS:0, totalPOS:0 };
    matrix[city][exec].paidPOS  += c.teamPaidPOS || 0;
    matrix[city][exec].totalPOS += r.principal_outstanding || 0;
  });
  return { execs, cities, matrix };
}
```

---

## FORMATTERS (lib/formatters.js)

```javascript
export const fmtCur = (n) => {
  if (n == null || n === '' || n === 0) return '—';
  return '₹' + Number(n).toLocaleString('en-IN', { maximumFractionDigits: 0 });
};

export const fmtPct = (n) => {
  if (n == null || isNaN(n)) return '0.00%';
  return (n * 100).toFixed(2) + '%';
};

export const fmtNum = (n) => {
  if (n == null || n === '') return '—';
  return Number(n).toLocaleString('en-IN', { maximumFractionDigits: 0 });
};

export const fmtDate = (d) => {
  if (!d) return '—';
  return new Date(d).toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' });
};

// Color helpers
export const pctColor = (pct) => {
  if (pct > 0.5)  return '#10B981'; // green
  if (pct > 0.3)  return '#F59E0B'; // amber
  return '#EF4444';                  // red
};

export const targetColor = (target) => target <= 0 ? '#10B981' : '#F59E0B';
```

---

## AUTH CONTEXT (contexts/AuthContext.jsx)

```jsx
import { createContext, useContext, useState, useEffect } from 'react';
import api from '../lib/api';

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);    // { id, name, email, role, permissions }
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    api.get('/auth/me')
      .then(r => setUser(r.data))
      .catch(() => setUser(null))
      .finally(() => setLoading(false));
  }, []);

  const login = async (email, password) => {
    const r = await api.post('/auth/login', { email, password });
    setUser(r.data.user);
    return r.data.user;
  };

  const logout = async () => {
    await api.post('/auth/logout');
    setUser(null);
  };

  const hasPermission = (view) => {
    if (!user) return false;
    if (user.role === 'ADMIN') return true;
    return user.permissions?.views?.includes(view) ?? false;
  };

  const isExecutive = () => user?.role === 'EXECUTIVE';

  return (
    <AuthContext.Provider value={{ user, loading, login, logout, hasPermission, isExecutive }}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => useContext(AuthContext);
```

---

## PERMISSION GATE COMPONENT

```jsx
// components/ui/PermissionGate.jsx
import { useAuth } from '../../contexts/AuthContext';

export function PermissionGate({ view, fallback = null, children }) {
  const { hasPermission } = useAuth();
  return hasPermission(view) ? children : fallback;
}

// Usage:
// <PermissionGate view="city_pivot">
//   <CityPivotPage />
// </PermissionGate>
```

---

## PAGE SPECIFICATIONS

---

### PAGE 1 — Login (`/login`)

**Layout:** Centered card on full dark background
**Elements:**
- App logo/title: "LOAN COLLECTION TRACKER" in Syne bold, amber
- Subtitle: "EMI · Settlement · Rollback Management"
- Email input
- Password input with show/hide toggle
- Login button (amber background, full width)
- Error message display (red, below form)
- Loading spinner on submit

**Behavior:**
- On success → redirect to `/dashboard`
- On fail → show "Invalid credentials" error
- Auto-focus email on mount

---

### PAGE 2 — Dashboard (`/dashboard`)

**Permission:** All roles (EXECUTIVE sees own data only)

**Section 1 — Stat Cards (4 columns)**
```
Card 1: Total Collection (DAC sum) — amber accent strip
Card 2: Main Paid % (Main Paid POS / Total POS) — green
Card 3: Total POS — blue
Card 4: Rollback POS — purple
Each card: label + big number + sub-label (e.g. "627 / 1402 accounts")
```

**Section 2 — Charts Row (2 columns)**
```
Left (60%):  Bar chart — Collection by City (top 10 cities, horizontal bars)
             X-axis: ₹ amounts, Y-axis: city names
             Bar color: amber gradient

Right (40%): Donut chart — Paid vs Unpaid accounts
             Colors: green (paid) / red (unpaid)
             Center label: total count
```

**Section 3 — Quick Stats Row (4 columns)**
```
EMI Count Distribution: mini bar showing count of 0/1/2/3/4 EMI accounts
Settlement Cases: count of records with settlement amount
Last Month Paid: count of flagged records
Bucket Distribution: count per bucket (1/2/3/4/5)
```

**Section 4 — City Snapshot Table**
```
Compact version of city pivot (top 10 by collection)
Columns: City | State | Collection | % | Count | Target
"View Full Report →" link to /city-pivot
```

---

### PAGE 3 — Data Entry (`/data-entry`)

**Permission:** `data_entry`
**EXECUTIVE:** Only sees own agreements (executive_name filter)

**Sub-section A — Upload Zone Row (2 cards side by side)**

```
Card 1: MAIN DATA FILE
  - Drag & drop zone or click to browse
  - Accept: .xlsx, .xls, .csv only
  - Max size: 10MB
  - On file select:
    1. Parse with parseMainFile()
    2. Show preview modal:
       - Detected columns list (green tick for known, amber for unknown)
       - Row count
       - Sample first 3 rows in a mini table
       - "Confirm Upload" button
    3. On confirm → POST /api/upload/main-data → merge into state
  - Last upload info: filename + timestamp + record count

Card 2: PAID FILE
  - Same drag & drop zone
  - On file select:
    1. Parse with parsePaidFile()
    2. Show merge preview modal:
       - Total rows in paid file
       - Matched (will override): count with green highlight
       - Not matched (will be skipped): count with dim text
       - Manual entries that will be preserved: count with lock icon
       - "Confirm Merge" button
    3. On confirm → mergePaidIntoRecords() → update state
  - Last paid file info: filename + timestamp + matched count
```

**Sub-section B — Filters Bar**
```
Search:        text input — searches agreementid, city, executive
Bucket filter: dropdown (All / 1 / 2 / 3 / 4 / 5)
Paid status:   dropdown (All / Paid / Unpaid)
City filter:   dropdown (dynamic from data)
Executive:     dropdown (dynamic, hidden for EXECUTIVE role)
Reset filters  button
Row count display: "Showing 142 of 2,418 records"
```

**Sub-section C — Data Table**

Columns:
```
1.  Agreement ID     — monospace, dim color
2.  Bkt              — amber badge
3.  Executive        — text
4.  City             — text
5.  EMI              — right-aligned ₹
6.  POS              — right-aligned ₹
7.  Approx FC        — right-aligned ₹, dim
8.  DAC              — EDITABLE input (highlight: amber border if manual, green if paid file, grey if blank)
9.  ECS              — EDITABLE input (same highlights)
10. Special          — EDITABLE input (same highlights)
11. Total            — auto-calculated, color: green if > 0, dim if 0
12. EMI Count        — badge (0=red, 1=amber, 2+=green)
13. Team Paid        — PAID/UNPAID badge
14. Main Paid        — PAID/UNPAID badge
15. LM Paid          — checkbox toggle (Last Month Paid)
16. Settlement Amt   — EDITABLE input (nullable)
17. Source indicator — 🔒 if manual lock, 📁 if paid file, blank otherwise
```

**Row behavior:**
- Clicking a DAC/ECS/Special cell → makes it editable inline
- On blur after edit → auto-save (debounced 500ms) → toast "Saved ✓"
- Changing any payment field → immediately recalculates Total, EMI Count, Team Paid, Main Paid in that row (client-side, no API call until debounce)
- Last Month Paid toggle → immediate recalculation
- Row highlight: green left border if mainPaid, red left border if unpaid

**Footer:** Grand total row showing sum of Collection, Total POS, Paid POS

**Pagination:** 50 rows per page, page controls at bottom

---

### PAGE 4 — City Pivot (`/city-pivot`)

**Permission:** `city_pivot`

**Header row:**
```
Title: "CITYWISE PERFORMANCE"
Subtitle: "Main Paid Logic · State X% Targets"
Export button (right side) → downloads Excel
```

**Table:**
```
Columns:
  #            — serial number
  City         — left-aligned, bold
  State        — dim, smaller
  Collection   — right, amber colored
  Sum of %     — right, color-coded (pctColor helper)
  Rollback %   — right, blue colored
  Total Count  — right
  Total POS    — right ₹
  Total Paid   — right, green
  Total Paid POS — right ₹
  Sum of Target  — right (green if ≤ 0 = achieved, amber if > 0 = pending)

Grand Total row:
  - Sticky at bottom or after last city row
  - Bold, amber background tint
  - Shows sum/aggregate of all columns

Sorting: Click any column header to sort asc/desc
Color-coded % column:
  > 50%  → green text
  30-50% → amber text
  < 30%  → red text

Target column:
  ≤ 0 → green + "✓ Achieved"
  > 0 → amber amount (remaining to target)
```

**Export format (Excel):**
```
Sheet name: "City Performance"
Headers bolded, frozen row 1
Currency format: ₹#,##0
Percentage format: 0.00%
Grand Total row: bold + amber fill
Filename: City_Performance_YYYY-MM-DD.xlsx
```

---

### PAGE 5 — Team Pivot (`/team-pivot`)

**Permission:** `team_pivot`
**EXECUTIVE:** Only sees own bucket rows

**Header row:**
```
Title: "TEAM OVERALL PERFORMANCE"
Subtitle: "Bucket → Executive · Team Paid Logic"
Export button
```

**Table structure — nested grouping:**
```
BUCKET 1  ← group header row (amber background tint, Syne font)
  Aarti      [collection] [count] [paid] [totalPOS] [paidPOS] [%]
  Ankita     ...
  Bucket 1 Total ← subtotal row (slightly highlighted)

BUCKET 2  ← next group header
  Bharti     ...
  Julee      ...
  Bucket 2 Total

...

GRAND TOTAL ← bold, amber tint
```

**Columns:**
```
Bucket / Executive  — left aligned (group header: bucket number only, indented for executives)
Collection          — right, amber
Total Count         — right
Paid Count          — right, green
Total POS           — right ₹
Paid POS            — right ₹
Total %             — right, color-coded
```

**No Target column | No Rollback % column in this pivot**

---

### PAGE 6 — City × Team Matrix (`/matrix`)

**Permission:** `city_team_matrix`

**Header row:**
```
Title: "CITY × EXECUTIVE MATRIX"
Subtitle: "Team Paid % · Filtered by Bucket"
Bucket selector: prominent dropdown (Bucket 1 / 2 / 3 / 4 / 5)
Export button
```

**Table structure — cross-tab:**
```
        Aarti   Ankita   Bharti   Pooja   Vinita   Grand Total
ANAND   44.39%           ...               44.39%   44.39%
INDORE           45.28%                    ...      45.28%
...

Grand Total row (per executive at bottom)
```

**Cell rendering:**
```
Has data  → % value, color-coded (pctColor helper)
No data   → "—" in muted color
Grand Total row → bold
Grand Total col → bold
```

**On bucket change → table re-renders with filtered data**

**Note:** Executives and cities are DYNAMIC — derived from current data, not hardcoded

---

### PAGE 7 — Settings (`/settings`)

**Permission:** Admin only (`settings`)

**Two tabs inside the page:**

#### Tab 1 — State Targets

```
Title: "STATE TARGET CONFIGURATION"
Subtitle: "Target = (City Total POS × X%) − City Main Paid POS"

Table:
  State name | X% value (inline editable) | Last updated | Updated by

Each row:
  - Click % value → becomes editable input
  - On blur → auto-save → toast confirmation
  - X% can be 0 to 100

Add New State row at bottom:
  [State Name input] [X% input] [Add button]

Formula reminder card on the right:
  "City Target = (Total POS × X%) − Main Paid POS
   Example: X=65%, POS=₹9,53,518, Main Paid POS=₹4,32,305
   Target = ₹1,92,244"
```

#### Tab 2 — User Management

```
Title: "USER MANAGEMENT"
+ Create New User button (top right) → opens modal

User Table:
  Name | Email | Role badge | Last Login | Permissions | Actions

Role badges:
  ADMIN    → purple badge
  MANAGER  → blue badge
  EXECUTIVE → amber badge
  VIEWER   → grey badge

Actions per row:
  Edit (pencil icon) → opens Edit User modal
  Delete (trash icon) → confirm then delete (disabled for own account)

Edit User Modal:
  Name (text)
  Email (text)
  Role (select: ADMIN / MANAGER / EXECUTIVE / VIEWER)
  Password reset (optional — blank = no change)
  
  Permissions section (shown only for MANAGER / VIEWER):
  "Access to Views:" with checkboxes:
    ☑ Dashboard
    ☑ Data Entry
    ☑ City Pivot
    ☑ Team Pivot
    ☑ City × Team Matrix
    ☐ Settings
    ☑ Audit Log
    ☑ Export

  Note: ADMIN always has full access (no checkboxes shown)
        EXECUTIVE always has filtered access (no checkboxes needed)

Create User Modal: same fields, password required

Important rules:
  - Cannot edit/delete own account
  - Cannot change own role
  - Cannot remove Admin role from the only admin
```

---

### PAGE 8 — Audit Log (`/audit`)

**Permission:** `audit_log`

**Header:**
```
Title: "MANUAL ENTRY AUDIT LOG"
Search by Agreement ID input
Date range picker
Export button
```

**Table:**
```
Timestamp        — formatted datetime
Agreement ID     — monospace
Field Changed    — (DAC / ECS / Special / Settlement / Last Month Paid)
Old Value        — dim, strikethrough
New Value        — highlighted
Changed By       — user name
Source           — MANUAL / PAID_FILE
```

---

## SIDEBAR NAVIGATION

```
Structure:
  [App Logo + Title]   ← top section
  
  Navigation links (show only if user has permission):
    📊 Dashboard
    📁 Data Entry
    🏙  City Pivot
    👥 Team Pivot
    🔲 City × Team Matrix
    ⚙️  Settings
    📋 Audit Log
  
  [User info + Logout]  ← bottom section
    Avatar initials | Name | Role badge
    Logout button

Behavior:
  - Active page: amber left border + amber text + amber bg tint
  - Inactive: dim text, no bg
  - Collapsed mode (mobile/toggle): show only icons with tooltips
  - EXECUTIVE: executive-specific pages only, others hidden
```

---

## UPLOAD PREVIEW MODAL (components/ui/UploadZone.jsx)

**Main Data File Preview:**
```
Title: "File Preview — [filename]"

Section 1 — Column Detection:
  Show each detected column with:
  ✅ Green tick  — known required column found
  ⚠️ Amber warn  — optional column missing (non-blocking)
  ❌ Red cross   — required column missing (blocks upload)

  Required: agreementid, bom_bkt, emi_amt, principal_outstanding, Approx Forclosure, State, City, Executive Name
  Optional: DAC, ECS, Special, Settlement Approved Amount, Last Month Paid Flag

Section 2 — Stats:
  Total rows detected: 2,418
  Valid rows: 2,418
  Skipped (blank ID): 0

Section 3 — Sample Data (first 3 rows, key columns only)

Footer: [Cancel] [Confirm Upload — 2,418 records]
```

**Paid File Merge Preview:**
```
Title: "Paid File Merge Preview — [filename]"

Stats:
  ✅ Matched & will override:   [count] agreements (from paid file)
  🔒 Manual entries preserved:  [count] agreements (not in paid file)
  ➕ Not in main data:          [count] agreements (warn — paid file has IDs not in main)

Sample match list (first 5): Agreement ID | Old DAC → New DAC

Footer: [Cancel] [Confirm Merge]
```

---

## EXPORT FUNCTIONALITY (lib/exporter.js)

```javascript
import * as XLSX from 'xlsx';

export function exportCityPivot(cityPivotData) {
  const rows = cityPivotData.map((c, i) => ({
    '#': i + 1,
    'City': c.city,
    'State': c.state,
    'Collection': c.collection,
    'Sum of %': (c.pct * 100).toFixed(2) + '%',
    'Rollback %': (c.rollbackPct * 100).toFixed(2) + '%',
    'Total Count': c.count,
    'Total POS': c.totalPOS,
    'Total Paid': c.paid,
    'Total Paid POS': c.paidPOS,
    'Sum of Target': c.target,
  }));
  // Add Grand Total row
  const total = {
    '#': '', 'City': 'GRAND TOTAL', 'State': '',
    'Collection': cityPivotData.reduce((s, c) => s + c.collection, 0),
    // ... other sums
  };
  rows.push(total);

  const ws = XLSX.utils.json_to_sheet(rows);
  const wb = XLSX.utils.book_new();
  XLSX.utils.book_append_sheet(wb, ws, 'City Performance');
  XLSX.writeFile(wb, `City_Performance_${new Date().toISOString().slice(0,10)}.xlsx`);
}

// Similar functions: exportTeamPivot(), exportMatrix(), exportRawData()
```

---

## API INTEGRATION (lib/api.js)

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || '/api',
  withCredentials: true, // for httpOnly cookies
});

// Auto-refresh on 401
api.interceptors.response.use(
  r => r,
  async err => {
    if (err.response?.status === 401 && !err.config._retry) {
      err.config._retry = true;
      try {
        await api.post('/auth/refresh');
        return api(err.config);
      } catch {
        window.location.href = '/login';
      }
    }
    return Promise.reject(err);
  }
);

export default api;
```

---

## GLOBAL STATE (contexts/DataContext.jsx)

```javascript
// Manages:
// - records: LoanRecord[] (merged with manual overrides + paid file)
// - stateTargets: { [stateName]: xPercent }
// - uploadHistory: batch records
// - manualOverrides: { [agreementid]: { DAC, ECS, Special, ... } }

// Key rule: manualOverrides persist in state unless paid file overrides
// All pivot calculations derived from records + manualOverrides in real-time
```

---

## LOADING & EMPTY STATES

**Every data table must show:**
```
Loading  → 5 skeleton rows with shimmer animation (bg shimmer from border to border-light)
Empty    → Centered icon + "No records found" + "Upload a main data file to get started" message
Error    → Red card with error message + "Retry" button
```

**File upload zones:**
```
Default  → Dashed border, upload icon, "Drop file here or click to browse"
Dragging → Amber dashed border, amber icon, "Release to upload"
Loading  → Spinner + "Processing..."
Success  → Green checkmark + filename + record count
Error    → Red border + error message
```

---

## RESPONSIVENESS

```
Desktop (>1280px) : Full sidebar + full table columns visible
Tablet (768-1280) : Collapsed sidebar (icons only), horizontal scroll on tables
Mobile (<768px)   : Bottom nav bar instead of sidebar, minimal columns shown
```

---

## NOTIFICATION PATTERNS (React Hot Toast)

```javascript
// Success
toast.success('Paid file merged — 142 records updated');
toast.success('DAC saved for agreement 16537672');

// Error
toast.error('Upload failed — missing required column: agreementid');
toast.error('File too large — max 10MB allowed');

// Info
toast('Manual entry locked — will persist until paid file has this ID', { icon: '🔒' });

// Loading (for async)
const t = toast.loading('Processing 2,418 records...');
toast.dismiss(t);
toast.success('Upload complete');
```

---

## CONSTANTS (constants/permissions.js)

```javascript
export const VIEWS = {
  DASHBOARD:         'dashboard',
  DATA_ENTRY:        'data_entry',
  CITY_PIVOT:        'city_pivot',
  TEAM_PIVOT:        'team_pivot',
  CITY_TEAM_MATRIX:  'city_team_matrix',
  SETTINGS:          'settings',
  AUDIT_LOG:         'audit_log',
  EXPORT:            'export',
};

export const DEFAULT_PERMISSIONS = {
  ADMIN:     Object.values(VIEWS),
  MANAGER:   [VIEWS.DASHBOARD, VIEWS.DATA_ENTRY, VIEWS.CITY_PIVOT, VIEWS.TEAM_PIVOT, VIEWS.CITY_TEAM_MATRIX, VIEWS.AUDIT_LOG, VIEWS.EXPORT],
  EXECUTIVE: [VIEWS.DASHBOARD, VIEWS.DATA_ENTRY],
  VIEWER:    [VIEWS.DASHBOARD, VIEWS.CITY_PIVOT],
};
```

---

## WHAT TO BUILD — CHECKLIST

### Core Infrastructure
- [ ] Vite + React 18 project setup with Tailwind
- [ ] Google Fonts (Syne + DM Mono) loaded
- [ ] Design system tokens as CSS variables
- [ ] React Router with protected routes + permission gates
- [ ] AuthContext with JWT session management
- [ ] Axios instance with interceptors
- [ ] DataContext for global record state
- [ ] calculateRow() engine in lib/calculations.js
- [ ] parseMainFile() + parsePaidFile() + mergePaidIntoRecords()
- [ ] buildCityPivot() + buildTeamPivot() + buildCrossTab()
- [ ] All formatters (fmtCur, fmtPct, fmtNum, fmtDate, pctColor, targetColor)

### Layout Components
- [ ] Sidebar with permission-filtered nav links
- [ ] Header with breadcrumb + user info
- [ ] Layout wrapper

### UI Components
- [ ] StatCard
- [ ] Badge (Paid/Unpaid/Bucket/Manual/File)
- [ ] DataTable (sortable, paginated, reusable)
- [ ] Modal (reusable)
- [ ] UploadZone with preview modal
- [ ] Spinner + SkeletonRow
- [ ] PermissionGate
- [ ] Charts (CollectionBarChart, PaidDonutChart, BucketDistribution)

### Pages
- [ ] Login
- [ ] Dashboard (stat cards + charts + city snapshot)
- [ ] Data Entry (upload zones + inline editable table)
- [ ] City Pivot (full table + export)
- [ ] Team Pivot (nested bucket → executive table + export)
- [ ] City × Team Matrix (cross-tab with bucket filter + export)
- [ ] Settings (state targets + user management tabs)
- [ ] Audit Log

### Exports
- [ ] exportCityPivot()
- [ ] exportTeamPivot()
- [ ] exportMatrix()
- [ ] exportRawData()
