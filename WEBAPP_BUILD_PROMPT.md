# Advanced Build Prompt — Loan Collection & EMI Tracking Web App

## ROLE
You are a senior full-stack developer building a **production-grade Loan Collection & EMI Payment Tracking Web Application**. You have deep expertise in React (frontend), Node.js/Express (backend), PostgreSQL (database), and Excel/CSV file processing. Build this with clean architecture, proper authentication, role-based access control, and all business logic implemented exactly as specified.

---

## TECH STACK

### Frontend
- **React** (with hooks) + **Vite**
- **Tailwind CSS** for styling
- **Recharts** for charts and graphs
- **SheetJS (xlsx)** for Excel parsing on the frontend
- **React Router** for navigation
- **Axios** for API calls
- **React Hot Toast** for notifications

### Backend
- **Node.js + Express**
- **PostgreSQL** (primary database)
- **Prisma ORM**
- **JWT** for authentication (access + refresh tokens)
- **Multer** for file uploads
- **SheetJS** for server-side Excel parsing
- **bcryptjs** for password hashing

### Infrastructure
- All data persisted in PostgreSQL
- File uploads processed in memory (no permanent file storage needed)
- Sessions managed via JWT stored in httpOnly cookies

---

## DATABASE SCHEMA

```prisma
// Users & Roles
model User {
  id          String   @id @default(uuid())
  name        String
  email       String   @unique
  password    String
  role        Role     @default(VIEWER)
  permissions Json     // { views: ["dashboard","city_pivot","team_pivot","matrix","data_entry","settings"] }
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

enum Role {
  ADMIN       // Full access — can manage users, permissions, settings
  MANAGER     // Can view all reports, upload files, manage data entry
  EXECUTIVE   // Can only see their own data (filtered by Executive Name)
  VIEWER      // Read-only access to assigned views
}

// Main loan data
model LoanRecord {
  id                      String   @id @default(uuid())
  agreementid             String   @unique
  bom_bkt                 Int
  emi_amt                 Float
  principal_outstanding   Float
  bcc_pending             Float    @default(0)
  penal_pending           Float    @default(0)
  approx_forclosure       Float
  state                   String
  city                    String
  executive_name          String
  remove                  Boolean  @default(false)
  collection_date         DateTime?
  dac                     Float    @default(0)
  ecs                     Float    @default(0)
  special                 Float    @default(0)
  new_total               Float    @default(0)
  settlement_approved_amt Float?
  last_month_paid_flag    Boolean  @default(false)
  dac_source              DataSource @default(NONE)  // MANUAL | PAID_FILE | NONE
  ecs_source              DataSource @default(NONE)
  special_source          DataSource @default(NONE)
  uploadBatchId           String
  createdAt               DateTime @default(now())
  updatedAt               DateTime @updatedAt
}

enum DataSource {
  NONE
  MANUAL
  PAID_FILE
}

// State target configuration
model StateTarget {
  id        String   @id @default(uuid())
  state     String   @unique
  targetPct Float    // X% — used in Target = (Total POS × X%) - Main Paid POS
  updatedAt DateTime @updatedAt
  updatedBy String
}

// Upload history
model UploadBatch {
  id         String   @id @default(uuid())
  type       String   // MAIN_DATA | PAID_FILE
  fileName   String
  recordCount Int
  uploadedBy String
  createdAt  DateTime @default(now())
}

// Audit log for manual entries
model AuditLog {
  id          String   @id @default(uuid())
  agreementid String
  field       String   // dac | ecs | special | settlement | last_month_paid
  oldValue    String?
  newValue    String
  changedBy   String
  createdAt   DateTime @default(now())
}
```

---

## CRITICAL: DYNAMIC COLUMN MAPPING RULE

**NEVER hardcode column positions.** When parsing any uploaded Excel/CSV file, always:

```javascript
// Step 1: Read headers from row 0
const headers = worksheet[0]; // or XLSX parsed row

// Step 2: Build dynamic map
const colMap = {};
headers.forEach((h, i) => { colMap[h.toString().trim().toLowerCase()] = i; });

// Step 3: Access by header name only
const emi = row[colMap['emi_amt']];
const pos = row[colMap['principal_outstanding']];
```

All column lookups must use header names. Gracefully skip or default missing optional columns.

---

## CALCULATION ENGINE

Implement this as a pure function `calculateRow(row)` — used both on frontend (preview) and backend (storage).

### Input fields used:
`emi_amt`, `principal_outstanding`, `bom_bkt`, `DAC`, `ECS`, `Special`, `New Total`, `Approx Forclosure`, `Settlement Approved Amount`, `Last Month Paid Flag`

### Calculated outputs:

```javascript
function calculateRow(row) {
  const e = row.emi_amt;
  const pos = row.principal_outstanding;
  const dac = row.DAC || 0;
  const ecs = row.ECS || 0;
  const special = row.Special || 0;
  const approxFC = row['Approx Forclosure'] || 0;
  const bkt = row.bom_bkt || 1;
  const settlement = row['Settlement Approved Amount'] || null;
  const lastMonthPaid = row['Last Month Paid Flag'] || false;

  const emi1 = e, emi2 = e * 2, emi3 = e * 3, emi4 = e * 4;
  const total = dac + ecs + special;
  const newTotal = row['New Total'] || 0;
  const remaining = total - newTotal;
  const totalPerEmi = e > 0 ? total / e : 0;
  const posCleared = pos - total;
  const forclosureCleared = approxFC - total;
  const rbCondition = emi2 - total; // RB Condition check for 2 emi

  // Short in 1 & 2
  const shortIn1 = (!approxFC || !total) ? null : (total < emi1 ? emi1 - total : 0);
  const shortIn2 = (!approxFC || !total) ? null : (total > emi1 && total < emi2 ? emi2 - total : null);

  // ECS Count & ECS POS
  const ecsCount = dac >= emi1 ? null : ((ecs + special) >= emi1 ? 1 : null);
  const ecsPOS = dac >= emi1 ? null : ((ecs + special) >= emi1 ? pos : null);

  // ── EMI COUNT ──────────────────────────────────────────────
  let emiCount = 0;

  if (lastMonthPaid) {
    emiCount = 1; // Bypass all logic
  } else {
    let paymentForCount = total;
    let settlementValid = false;

    if (settlement !== null && settlement !== undefined) {
      if (dac >= settlement) {
        settlementValid = true;
        paymentForCount = settlement; // Use approved amount, not payment
      } else {
        paymentForCount = 0; // Invalid settlement → 0
      }
    }

    // Raw count
    let rawCount = 0;
    if (paymentForCount >= emi4) rawCount = 4;
    else if (paymentForCount >= emi3) rawCount = 3;
    else if (paymentForCount >= emi2) rawCount = 2;
    else if (paymentForCount >= emi1) rawCount = 1;

    // Override rules
    if (rawCount === 0) {
      if (forclosureCleared <= 0) rawCount = 1; // Loan closed
      else if (settlement !== null && settlement < emi1 && settlementValid) rawCount = 1;
    } else {
      if (pos < rawCount * e) rawCount = 1; // POS less than implied EMIs → cap at 1
    }

    // Bucket cap: Max = bom_bkt + 1
    const cap = bkt + 1;
    emiCount = Math.min(rawCount, cap);
  }

  // ── TEAM PAID ──────────────────────────────────────────────
  // Condition: Total >= 1 EMI OR Foreclosure Cleared OR Last Month Paid
  const teamPaid = (total >= emi1 || forclosureCleared <= 0 || lastMonthPaid) ? 1 : null;
  const teamUnpaid = teamPaid ? null : 1;
  const teamPaidPOS = teamPaid ? pos : null;
  const teamRBPOS = rbCondition <= 0 ? pos : null;

  // ── MAIN PAID ──────────────────────────────────────────────
  // Condition: Total >= 1 EMI OR POS Cleared OR Foreclosure Cleared OR Last Month Paid
  const mainPaid = (total >= emi1 || posCleared <= 0 || forclosureCleared <= 0 || lastMonthPaid) ? 1 : null;
  const unpaid = mainPaid ? 0 : 1;
  const mainUnpaidPOS = unpaid ? pos : null;
  const mainPaidPOS = mainPaid ? pos : null;
  const rollbackPOS = (rbCondition <= 0 || posCleared <= 0) ? pos : null;

  return {
    emi1, emi2, emi3, emi4,
    total, remaining, totalPerEmi,
    shortIn1, shortIn2,
    ecsCount, ecsPOS,
    rbCondition, posCleared, forclosureCleared,
    emiCount,
    teamPaid, teamUnpaid, teamPaidPOS, teamRBPOS,
    mainPaid, unpaid, mainUnpaidPOS, mainPaidPOS, rollbackPOS
  };
}
```

---

## PAID FILE MERGE LOGIC

```javascript
function mergePaidFile(existingRecords, paidFileRows) {
  // paidFileRows: [{ agreementid, SFDC, Online, ECS, Special_Pres }]
  const paidMap = {};
  paidFileRows.forEach(r => {
    paidMap[String(r.agreementid)] = {
      DAC: (parseFloat(r.SFDC) || 0) + (parseFloat(r.Online) || 0),
      ECS: parseFloat(r.ECS) || 0,
      Special: parseFloat(r.Special_Pres) || 0,
    };
  });

  return existingRecords.map(record => {
    const agid = String(record.agreementid);
    if (paidMap[agid]) {
      // Paid file has this ID → auto override (even manual entries)
      return {
        ...record,
        DAC: paidMap[agid].DAC,
        ECS: paidMap[agid].ECS,
        Special: paidMap[agid].Special,
        dac_source: 'PAID_FILE',
        ecs_source: 'PAID_FILE',
        special_source: 'PAID_FILE',
      };
    }
    // Not in paid file → keep existing (manual or blank) as-is
    return record;
  });
}
```

---

## PIVOT CALCULATION FUNCTIONS

### City Pivot
```javascript
function buildCityPivot(records, stateTargets) {
  const map = {};
  records.forEach(r => {
    const calc = calculateRow(r);
    if (!map[r.city]) map[r.city] = { city: r.city, state: r.state, collection: 0, count: 0, totalPOS: 0, paid: 0, paidPOS: 0, rollbackPOS: 0 };
    map[r.city].collection += r.DAC || 0;
    map[r.city].count += 1;
    map[r.city].totalPOS += r.principal_outstanding || 0;
    if (calc.mainPaid === 1) map[r.city].paid += 1;
    map[r.city].paidPOS += calc.mainPaidPOS || 0;
    map[r.city].rollbackPOS += calc.rollbackPOS || 0;
  });

  return Object.values(map).map(c => {
    const xPct = stateTargets[c.state] || 0;
    const target = (c.totalPOS * xPct / 100) - c.paidPOS;
    return {
      ...c,
      pct: c.totalPOS ? c.paidPOS / c.totalPOS : 0,
      rollbackPct: c.totalPOS ? c.rollbackPOS / c.totalPOS : 0,
      target,
    };
  }).sort((a, b) => b.collection - a.collection);
}
```

### Team Overall Pivot
```javascript
function buildTeamPivot(records) {
  const map = {};
  records.forEach(r => {
    const calc = calculateRow(r);
    const key = `${r.bom_bkt}__${r.executive_name}`;
    if (!map[key]) map[key] = { bkt: r.bom_bkt, exec: r.executive_name, collection: 0, count: 0, totalPOS: 0, paid: 0, paidPOS: 0 };
    map[key].collection += r.DAC || 0;
    map[key].count += 1;
    map[key].totalPOS += r.principal_outstanding || 0;
    if (calc.teamPaid === 1) map[key].paid += 1;
    map[key].paidPOS += calc.teamPaidPOS || 0;
  });

  return Object.values(map).map(e => ({
    ...e,
    pct: e.totalPOS ? e.paidPOS / e.totalPOS : 0,
  })).sort((a, b) => a.bkt - b.bkt || a.exec.localeCompare(b.exec));
}
```

### City × Team Cross-Tab
```javascript
function buildCrossTab(records, bucketFilter) {
  const filtered = records.filter(r => r.bom_bkt === bucketFilter);
  const execs = [...new Set(filtered.map(r => r.executive_name))].sort();
  const cities = [...new Set(filtered.map(r => r.city))].sort();
  const matrix = {};

  filtered.forEach(r => {
    const calc = calculateRow(r);
    if (!matrix[r.city]) matrix[r.city] = {};
    if (!matrix[r.city][r.executive_name]) matrix[r.city][r.executive_name] = { paidPOS: 0, totalPOS: 0 };
    matrix[r.city][r.executive_name].paidPOS += calc.teamPaidPOS || 0;
    matrix[r.city][r.executive_name].totalPOS += r.principal_outstanding || 0;
  });

  return { execs, cities, matrix };
}
```

---

## ROLE-BASED ACCESS CONTROL (RBAC)

### Roles & Default Permissions

| Role | Description | Default Views |
|------|-------------|---------------|
| `ADMIN` | Full system access | ALL |
| `MANAGER` | Operations manager | ALL except Settings |
| `EXECUTIVE` | Field agent — sees only own data | Dashboard (own data), Data Entry (own records) |
| `VIEWER` | Read-only observer | Dashboard, City Pivot |

### Available Views (Admin can toggle per user)
```
- dashboard          → Summary stats & city snapshot
- data_entry         → Upload files, manual entry per agreement
- city_pivot         → Citywise performance table
- team_pivot         → Team overall pivot (Bucket → Executive)
- city_team_matrix   → City × Team cross-tab with bucket filter
- settings           → State X% targets, user management
- audit_log          → Manual entry audit trail
- export             → Download reports as Excel
```

### EXECUTIVE data filter rule
```
When role = EXECUTIVE:
  All queries automatically add WHERE executive_name = currentUser.name
  Executive can ONLY see/edit records assigned to them
  Cannot see other executives' data in any pivot
```

### Middleware
```javascript
// Permission check middleware
function requirePermission(view) {
  return (req, res, next) => {
    const user = req.user;
    if (user.role === 'ADMIN') return next(); // Admin bypasses all
    if (!user.permissions.views.includes(view)) {
      return res.status(403).json({ error: 'Access denied' });
    }
    next();
  };
}

// Executive filter middleware
function applyExecutiveFilter(req, res, next) {
  if (req.user.role === 'EXECUTIVE') {
    req.executiveFilter = req.user.name; // Force filter on all queries
  }
  next();
}
```

---

## API ROUTES

### Auth
```
POST   /api/auth/login          → { email, password } → JWT tokens
POST   /api/auth/logout         → Clear tokens
GET    /api/auth/me             → Current user info
POST   /api/auth/refresh        → Refresh access token
```

### Data Upload
```
POST   /api/upload/main-data    → Upload main Excel/CSV → parse, store, return preview
POST   /api/upload/paid-file    → Upload paid file → merge with existing data
GET    /api/upload/history      → List of all upload batches
```

### Records
```
GET    /api/records             → All records (with calculated columns) [paginated, filtered]
PATCH  /api/records/:id         → Update DAC/ECS/Special/Settlement/LastMonthPaid manually
POST   /api/records/:id/flag    → Set Last Month Paid flag
GET    /api/records/export      → Download full data as Excel
```

### Pivots
```
GET    /api/pivots/city         → City performance pivot
GET    /api/pivots/team         → Team overall pivot
GET    /api/pivots/matrix?bucket=1 → City × Team cross-tab for given bucket
```

### Settings (Admin only)
```
GET    /api/settings/targets           → Get all state X% targets
PUT    /api/settings/targets/:state    → Update state target %
GET    /api/settings/users             → List all users
POST   /api/settings/users             → Create user
PATCH  /api/settings/users/:id         → Update user role/permissions
DELETE /api/settings/users/:id         → Remove user
```

### Audit
```
GET    /api/audit?agreementid=xxx      → Audit log for specific agreement
GET    /api/audit                      → Full audit log (admin only)
```

---

## FRONTEND PAGES & COMPONENTS

### 1. Login Page
- Clean login form with email + password
- JWT stored in httpOnly cookie
- Redirect to dashboard on success

### 2. Dashboard (`/dashboard`)
- **Permission:** All roles
- **EXECUTIVE filter:** Stats scoped to their own records
- Summary stat cards: Total Collection (DAC), Main Paid %, Total POS, Rollback POS
- Bar chart: Collection by City (top 10)
- Donut chart: Paid vs Unpaid accounts
- Quick stats: EMI count distribution, Settlement count, Last Month Paid count

### 3. Data Entry (`/data-entry`)
- **Permission:** `data_entry`
- **EXECUTIVE:** Only sees own agreements
- Two upload zones:
  - **Main Data File** — drag & drop Excel/CSV — shows column detection preview before saving
  - **Paid File** — drag & drop — shows merge preview (how many matched, how many new)
- Data table with inline editing:
  - Columns: Agreement ID, Bucket, EMI, POS, DAC (editable), ECS (editable), Special (editable), Total (auto), EMI Count (auto), Team Paid, Main Paid
  - DAC/ECS/Special cells: yellow highlight if manually entered; green if from paid file; grey if blank
  - Last Month Paid toggle per row
  - Settlement Approved Amount input per row
  - Visual indicator: 🔒 if manually locked, 📁 if from paid file
- Search & filter: by agreementid, city, executive, bucket, paid status

### 4. City Pivot (`/city-pivot`)
- **Permission:** `city_pivot`
- Full city performance table with all columns:
  `City | State | Collection | Sum of % | Rollback % | Total Count | Total POS | Total Paid | Total Paid POS | Sum of Target`
- Color-coded % (green > 50%, orange 30-50%, red < 30%)
- Target column: green if negative (target achieved), amber if positive
- Grand Total row at bottom
- Export to Excel button

### 5. Team Pivot (`/team-pivot`)
- **Permission:** `team_pivot`
- **EXECUTIVE:** Scoped to own data only
- Nested table: Bucket header rows → Executive rows underneath
- Columns: `Bucket/Executive | Collection | Total Count | Paid Count | Total POS | Paid POS | Total %`
- Bucket subtotal rows
- Grand Total row

### 6. City × Team Matrix (`/matrix`)
- **Permission:** `city_team_matrix`
- Bucket selector dropdown at top
- Cross-tab table: Cities as rows, Executives as columns
- % values color-coded
- Blank cells (no data) shown as `—`
- Grand Total row (per executive) and Grand Total column (per city)

### 7. Settings (`/settings`)
- **Permission:** `settings` (ADMIN only)

  **Tab 1 — State Targets:**
  - Table of all states with their X% values
  - Inline editable — click to edit, auto-save on blur
  - Add new state row

  **Tab 2 — User Management:**
  - User list table: Name, Email, Role, Permissions, Last Login, Actions
  - Create New User button → modal form (name, email, password, role)
  - Edit User → modal to change role and toggle individual view permissions
  - Permission toggles (checkboxes): one per view
  - Cannot demote/delete own account

### 8. Audit Log (`/audit`)
- **Permission:** `audit_log`
- Table: Agreement ID | Field | Old Value | New Value | Changed By | Timestamp
- Filter by agreement ID or user

---

## FILE UPLOAD PROCESSING

### Main Data File Upload Flow
```javascript
async function processMainDataUpload(fileBuffer) {
  const workbook = XLSX.read(fileBuffer);
  const sheet = workbook.Sheets[workbook.SheetNames[0]];
  const rows = XLSX.utils.sheet_to_json(sheet, { defval: null });

  // Dynamic column detection — use header names, not positions
  // rows already come as objects keyed by header name via sheet_to_json

  const records = rows.map(row => ({
    agreementid:           String(row['agreementid'] || row['AGREEMENTID'] || '').trim(),
    bom_bkt:               parseInt(row['bom_bkt']) || 1,
    emi_amt:               parseFloat(row['emi_amt']) || 0,
    principal_outstanding: parseFloat(row['principal_outstanding']) || 0,
    bcc_pending:           parseFloat(row['bcc_pending']) || 0,
    penal_pending:         parseFloat(row['penal_pending']) || 0,
    approx_forclosure:     parseFloat(row['Approx Forclosure'] || row['approx_forclosure']) || 0,
    state:                 String(row['State'] || row['state'] || '').trim().toUpperCase(),
    city:                  String(row['City'] || row['city'] || '').trim().toUpperCase(),
    executive_name:        String(row['Executive Name'] || row['executive_name'] || '').trim(),
    // DAC/ECS/Special: only set from file if columns exist; else default 0
    dac:                   parseFloat(row['DAC'] || row['dac']) || 0,
    ecs:                   parseFloat(row['ECS'] || row['ecs']) || 0,
    special:               parseFloat(row['Special'] || row['special']) || 0,
  })).filter(r => r.agreementid); // Skip blank rows

  return records;
}
```

### Paid File Upload Flow
```javascript
async function processPaidFileUpload(fileBuffer, existingRecords) {
  const rows = XLSX.utils.sheet_to_json(XLSX.read(fileBuffer).Sheets[...]);

  // Build paid map — case-insensitive header match
  const paidMap = {};
  rows.forEach(row => {
    const id = String(row['AGREEMENTID'] || row['agreementid'] || '').trim();
    if (!id) return;
    const sfdc    = parseFloat(row['SFDC'] || row['sfdc']) || 0;
    const online  = parseFloat(row['Online'] || row['online']) || 0;
    const ecs     = parseFloat(row['ECS'] || row['ecs']) || 0;
    const special = parseFloat(row['Special Pres'] || row['special_pres'] || row['Special']) || 0;
    paidMap[id] = { DAC: sfdc + online, ECS: ecs, Special: special };
  });

  // Merge: paid file overrides; manual entries persist when not in paid file
  return existingRecords.map(record => {
    if (paidMap[record.agreementid]) {
      return {
        ...record,
        dac: paidMap[record.agreementid].DAC,
        ecs: paidMap[record.agreementid].ECS,
        special: paidMap[record.agreementid].Special,
        dac_source: 'PAID_FILE',
        ecs_source: 'PAID_FILE',
        special_source: 'PAID_FILE',
      };
    }
    // Not in paid file → preserve existing (manual or blank)
    return record;
  });
}
```

---

## UI/UX REQUIREMENTS

### Design Aesthetic
- **Dark theme** — deep navy/charcoal background (#0B0F1A base)
- **Accent color** — Amber (#F59E0B) for highlights, active states, key numbers
- **Typography** — Syne (headings, labels) + DM Mono (data, numbers)
- **Tables** — Compact, dense, alternating row backgrounds, sticky header
- **Status colors** — Green (paid/success), Red (unpaid/danger), Amber (warning/target), Blue (info)
- **Cards** — Subtle border, colored top accent strip per metric

### Key UX Behaviors
- All pivots have **Export to Excel** button
- Tables support **column sorting** (click header)
- **Search/filter bar** on all data tables
- **Pagination** on large tables (50 rows per page default)
- **Loading skeletons** while data fetches
- **Toast notifications** for all actions (upload success, save, errors)
- **Confirmation modal** before overwriting uploaded data
- **Auto-save** on manual entry blur (500ms debounce)
- **Unsaved changes indicator** if user navigates away

### Responsive Layout
- Sidebar navigation (collapsible on mobile)
- Tables: horizontal scroll on small screens
- Dashboard cards: 2-column on tablet, 4-column on desktop

---

## SECURITY REQUIREMENTS

- JWT access token (15 min expiry) + refresh token (7 day expiry) in httpOnly cookies
- All API routes require authentication
- Permission check middleware on every route
- EXECUTIVE role: all DB queries automatically scoped to `WHERE executive_name = user.name`
- Admin cannot be deleted (protect superadmin)
- Rate limiting on `/api/auth/login` (max 5 attempts per 15 min)
- File upload: max 10MB, only `.xlsx`, `.xls`, `.csv` accepted
- All manual entry changes logged to `AuditLog` table with userId + timestamp
- Input sanitization on all user inputs

---

## EXPORT FUNCTIONALITY

All pivots and data tables must export to Excel with:
- Proper column headers
- Number formatting (₹ for currency, % for percentages)
- Color coding preserved (green for paid, red for unpaid)
- Grand Total row at the bottom
- File named as: `{report_type}_{YYYY-MM-DD}.xlsx`

---

## ERROR HANDLING

- File upload: detect wrong format, missing required columns, duplicate agreement IDs
- Calculation: handle null/NaN values gracefully (treat as 0)
- API errors: return `{ error: string, code: string }` with appropriate HTTP status
- Frontend: show user-friendly error messages, never raw stack traces

---

## DEPLOYMENT NOTES

- Use `.env` for all secrets (DB_URL, JWT_SECRET, etc.)
- Database migrations via Prisma (`prisma migrate deploy`)
- Seed script for initial admin user creation
- Docker Compose file for local development (app + postgres)
- Health check endpoint: `GET /api/health`

---

## STARTING SEED DATA

Create one default admin user on first boot:
```
Email:    admin@company.com
Password: Admin@123 (force change on first login)
Role:     ADMIN
```

---

## SUMMARY OF WHAT TO BUILD

1. ✅ Full authentication system with JWT + role-based access
2. ✅ Admin panel: manage users, assign per-view permissions per user
3. ✅ Main data file upload → dynamic column detection → store in DB
4. ✅ Paid file upload → auto-merge by agreementid → manual entries persist
5. ✅ Inline manual entry (DAC/ECS/Special/Settlement/LastMonthPaid) with audit trail
6. ✅ Full calculation engine (EMI Count, Team Paid, Main Paid, all derived columns)
7. ✅ City Pivot with state X% targets (admin-configurable)
8. ✅ Team Overall Pivot (Bucket → Executive)
9. ✅ City × Team Cross-Tab Matrix (filtered by bucket)
10. ✅ Dashboard with charts and summary stats
11. ✅ Export all reports to Excel
12. ✅ EXECUTIVE role sees only own data across all views
13. ✅ Dark-themed, professional, production-grade UI
