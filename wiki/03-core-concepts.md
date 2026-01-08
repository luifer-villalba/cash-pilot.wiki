# Chapter 3: Core Concepts

Understanding CashPilot's domain model and business context.

## Business Domain: Cash Reconciliation

### What is Cash Reconciliation?

Cash reconciliation is the process of verifying that the physical cash in a register matches the expected amount based on recorded transactions. It's performed daily in retail businesses to:

1. **Detect discrepancies**: Identify shortages or surpluses immediately
2. **Ensure accuracy**: Verify all transactions recorded correctly
3. **Prevent loss**: Catch errors or theft early
4. **Maintain accountability**: Track who handled cash and when
5. **Generate reports**: Provide data for financial analysis

### Traditional Process (Paper-Based)

**Before CashPilot**, pharmacy cashiers in Paraguay would:

1. **Morning Setup** (15 minutes):
   - Count initial cash in register
   - Record on paper form with date and cashier name
   - Note any expenses (electricity, supplies)

2. **During Shift** (ongoing):
   - Manually tally credit card receipts
   - Collect debit card receipts
   - Note bank transfer confirmations
   - Track cash sales (difficult to separate from register)

3. **End of Shift** (30+ minutes):
   - Count final cash in register
   - Calculate expected cash: `initial + cash_sales - expenses`
   - Manually sum all payment types
   - Calculate discrepancies
   - Fill paper form with all totals
   - Manager reviews and signs off

**Problems**:
- Time-consuming (30+ minutes per location daily)
- Calculation errors common
- No historical tracking
- Difficult to identify patterns
- Paper forms can be lost
- No accountability for corrections

### CashPilot Process (Digital)

**With CashPilot**, the same process becomes:

1. **Morning Setup** (2 minutes):
   - Click "New Session"
   - Select business, enter initial cash
   - Add expense line items if needed
   - System records timestamp automatically

2. **During Shift** (real-time):
   - Cashier focuses on serving customers
   - All payment tracking happens at session close

3. **End of Shift** (5 minutes):
   - Enter final cash count
   - Enter credit card total
   - Enter debit card total
   - Add bank transfer line items with descriptions
   - Click "Close Session"
   - **System automatically**:
     - Calculates cash sales
     - Computes expected vs actual
     - Flags discrepancies
     - Stores audit trail
     - Notifies manager if needed

**Benefits**:
- 85% time savings (30 min → 5 min)
- Zero calculation errors
- Complete historical record
- Pattern detection across locations
- Automatic flagging of issues
- Full accountability with audit logs

## Core Entity: Cash Session

A **Cash Session** represents a single shift where a cashier handles cash transactions at a specific business location.

### Session Lifecycle

```
┌─────────┐   Open    ┌────────┐   Close    ┌────────┐   Flag    ┌────────┐
│  Draft  │ ────────> │  Open  │ ────────>  │ Closed │ ────────> │Flagged │
└─────────┘           └────────┘            └────────┘           └────────┘
                           │                     │                     │
                           └─────── Edit ────────┴─────────────────────┘
                                    (with audit trail)
```

**States**:

1. **Open**: Session in progress, cashier can update anytime
2. **Closed**: Session complete, reconciliation calculated
3. **Flagged**: Manager marked for review due to discrepancy
4. **Deleted**: Soft-deleted (not visible in dashboard, excluded from stats)

### Session Data Model

A session tracks:

**Identity**:
- Session number (sequential per business)
- Session date (Paraguay local date)
- Business (pharmacy location)
- Cashier (who opened it)

**Timing**:
- Opened time (when shift started)
- Closed time (when shift ended)

**Cash Flow**:
- Initial cash (starting register amount)
- Final cash (ending register amount)
- Envelope (cash removed for bank deposit)
- Expenses (paid from register: electricity, supplies, etc.)

**Payment Methods**:
- Credit card total
- Debit card total
- Bank transfers (line items with descriptions)

**Calculated Fields**:
- Cash sales = (final_cash - initial_cash) + envelope + expenses
- Total reconciled = cash_sales + credit_card + debit_card + bank_transfers
- Expected cash = initial_cash + cash_sales - expenses
- Discrepancy = final_cash - expected_cash

**Status Indicators**:
- Is flagged (marked for manager review)
- Is deleted (soft delete, preserved for audit)
- Reconciliation status (Perfect, Minor, Needs Review)

### Example Session

**Farmacia San Miguel - Morning Shift**

```
Session #45 - 2026-01-08
Cashier: María González
Business: Farmacia San Miguel

Opened: 08:00 AM
Closed: 02:00 PM (6 hour shift)

Initial Cash:     1,000,000₲
Final Cash:       1,450,000₲
Envelope:           200,000₲  (deposited to bank)
Expenses:            50,000₲  (paid electricity bill)

Cash Sales = (1,450,000 - 1,000,000) + 200,000 + 50,000 = 700,000₲

Payment Breakdown:
- Cash:            700,000₲  (calculated)
- Credit Card:     500,000₲  (from card machine report)
- Debit Card:      150,000₲  (from card machine report)
- Bank Transfer:   100,000₲  (customer transferred for large order)
                 ───────────
Total Revenue:   1,450,000₲

Reconciliation:
Expected Cash: 1,000,000 + 700,000 - 50,000 = 1,650,000₲
Actual Cash: 1,450,000 + 200,000 = 1,650,000₲
Difference: 0₲

Status: ✅ Perfect (no discrepancy)
```

## Payment Methods

### 1. Cash

**How it's calculated**:
```
cash_sales = (final_cash - initial_cash) + envelope + expenses
```

**Why this formula?**:
- `final_cash - initial_cash`: Net cash change in register
- `+ envelope`: Cash removed (already deposited to bank)
- `+ expenses`: Cash paid out for bills

**Example**:
- Started with: 1,000,000₲
- Ended with: 1,450,000₲
- Envelope: 200,000₲ (deposited)
- Expenses: 50,000₲ (paid bill)
- **Cash Sales**: (1,450,000 - 1,000,000) + 200,000 + 50,000 = **700,000₲**

### 2. Credit Cards

**What**: Visa, Mastercard, American Express purchases  
**Tracked**: Total amount from card machine daily report  
**Not tracked**: Individual transactions (done by card processor)

### 3. Debit Cards

**What**: Direct bank account debits  
**Tracked**: Separately from credit cards (different processing)  
**Not tracked**: Individual transactions

### 4. Bank Transfers

**What**: Customer pays by transferring directly to business bank account  
**Use case**: Large orders, regular customers, B2B sales  
**Tracked**: Line items with descriptions (customer name, invoice number)

**Example**:
```
Transfer Items:
- Hospital Regional - Invoice #1234: 500,000₲
- Dr. Martínez monthly order: 300,000₲
Total Bank Transfers: 800,000₲
```

### 5. Envelope (Cash Deposit)

**What**: Cash removed from register during shift to deposit at bank  
**Why**: Security (don't keep too much cash in register)  
**Affects**: Cash sales calculation (added back)

**Example**:
- Register has 2,000,000₲ at noon
- Cashier removes 1,500,000₲ for bank deposit
- Envelope amount: 1,500,000₲
- Register now has: 500,000₲

### 6. Expenses

**What**: Cash paid from register for business expenses  
**Common uses**: Electricity, water, office supplies, small repairs  
**Tracked**: Line items with descriptions

**Example**:
```
Expense Items:
- Electricity bill - ANDE: 50,000₲
- Office supplies - pens, paper: 15,000₲
Total Expenses: 65,000₲
```

## Reconciliation Logic

### Expected vs Actual Cash

**Expected Cash** (what should be in register):
```
expected = initial_cash + cash_sales - expenses
```

**Actual Cash** (what's physically there):
```
actual = final_cash + envelope
```

**Discrepancy**:
```
difference = actual - expected
```

**Results**:
- **Positive** (surplus): More cash than expected (e.g., +5,000₲)
- **Negative** (shortage): Less cash than expected (e.g., -15,000₲)
- **Zero** (perfect): Exact match

### Discrepancy Classification

CashPilot uses **dual threshold** approach to flag issues:

**Thresholds**:
1. **Absolute**: 20,000₲ (twenty thousand guaraníes)
2. **Percentage**: 2% of total reconciled

**Status Logic** (OR condition - either threshold triggers):
```python
if discrepancy == 0:
    status = "Perfect"
elif abs(discrepancy) >= 20000 OR abs(discrepancy) >= (total * 0.02):
    status = "Needs Review"  # Flag for manager
else:
    status = "Minor"  # Acceptable variance
```

**Examples**:

| Total Revenue | Discrepancy | Absolute Check | Percentage Check | Status |
|--------------|-------------|----------------|------------------|--------|
| 1,000,000₲ | 0₲ | 0 < 20K | 0% < 2% | Perfect ✅ |
| 1,000,000₲ | -5,000₲ | 5K < 20K | 0.5% < 2% | Minor ⚠️ |
| 1,000,000₲ | -25,000₲ | 25K > 20K | 2.5% > 2% | Needs Review 🚨 |
| 2,000,000₲ | -15,000₲ | 15K < 20K | 0.75% < 2% | Minor ⚠️ |
| 500,000₲ | -15,000₲ | 15K < 20K | 3% > 2% | Needs Review 🚨 |

**Why dual threshold?**:
- Small businesses: 20,000₲ is significant (1-2 USD)
- Large transactions: 2% catches proportional errors
- Paraguay context: 20,000₲ based on local practice

## User Roles

### Admin

**Permissions**:
- ✅ Create/edit/delete users
- ✅ Assign cashiers to businesses
- ✅ Create/edit/delete businesses
- ✅ View all sessions (any business, any cashier)
- ✅ Edit any session
- ✅ View audit logs
- ✅ Reset passwords
- ✅ Toggle user active status
- ✅ Access admin panel
- ✅ View deleted sessions

**Use Case**: Business owner, pharmacy manager

### Cashier

**Permissions**:
- ✅ View own sessions only
- ✅ Create sessions (for assigned businesses)
- ✅ Edit own open sessions
- ✅ Close own sessions
- ❌ View other cashiers' sessions
- ❌ Edit closed sessions (requires admin)
- ❌ Delete sessions
- ❌ Manage users
- ❌ Manage businesses
- ❌ View audit logs
- ❌ View deleted sessions

**Use Case**: Pharmacy cashier, shift worker

### Business Assignment

**Model**: `UserBusiness` (junction table)

**Rules**:
- Admins: No assignments needed (access all businesses)
- Cashiers: Must be assigned to at least one business
- Assignment controls:
  - Which businesses cashier can create sessions for
  - Which businesses cashier sees in dropdown
  - Which sessions cashier can view

**Example**:
```
Cashier: María González
Assigned to:
- Farmacia San Miguel (ID: 123)
- Farmacia Centro (ID: 456)

Can create sessions for: San Miguel, Centro only
Can view sessions from: San Miguel, Centro only
Cannot view: Other pharmacy sessions
```

## Business Locations

### Multi-Location Support

CashPilot designed for **5-6 pharmacy locations** in Paraguay.

**Business Entity Tracks**:
- Name (e.g., "Farmacia San Miguel")
- Address (physical location)
- Phone number
- Active status (for archive/restore)
- Session count (total sessions created)

**Use Cases**:
1. **Chain Pharmacies**: Multiple locations under same ownership
2. **Franchise**: Different franchisees, centralized management
3. **Family Business**: Multiple stores, family members as admins

### Business Lifecycle

```
┌────────┐   Create   ┌────────┐   Archive   ┌──────────┐   Restore   ┌────────┐
│  New   │ ────────> │ Active  │ ──────────> │ Archived │ ──────────> │ Active │
└────────┘           └────────┘             └──────────┘             └────────┘
```

**Active**: Business appears in dropdowns, can create sessions  
**Archived**: Hidden from dropdowns, sessions preserved, can restore  
**Deleted**: Soft delete (is_active=false), data preserved

## Audit System

### Why Audit Trails?

**Regulatory**: Track all changes for compliance  
**Accountability**: Know who made what changes  
**Debugging**: Understand how discrepancies occurred  
**Trust**: Managers can verify cashier corrections

### What's Audited

**Cash Sessions**:
- Every field change (initial_cash, final_cash, etc.)
- Open → Closed transitions
- Flag/unflag actions
- Soft deletes and restores

**Daily Reconciliations**:
- Individual day updates in bulk operations
- Revenue corrections
- Status changes

### Audit Log Entry

**Structure**:
```python
{
    "session_id": "uuid",
    "user_id": "uuid",
    "action": "UPDATE",
    "field_changed": "final_cash",
    "old_value": "1450000",
    "new_value": "1480000",
    "reason": "Counted wrong, found extra 30,000₲ in small bills",
    "timestamp": "2026-01-08T14:30:00Z"
}
```

**Required Fields**:
- Who (user_id)
- What (action, field, values)
- When (timestamp)
- Why (reason - required for all edits)

## Paraguay-Specific Context

### Currency: Guaraní (₲)

**Facts**:
- ISO code: PYG
- Symbol: ₲
- No decimal places (whole numbers only)
- Thousands separator: dot (1.000.000₲)
- No cents/centavos

**Format Examples**:
- Small: 5.000₲ (five thousand)
- Medium: 500.000₲ (five hundred thousand)
- Large: 5.000.000₲ (five million)

**Conversion** (approximate, 2025):
- 1 USD ≈ 7,300₲
- 1 EUR ≈ 8,000₲
- 20,000₲ threshold ≈ 2.70 USD

### Business Practices

**Cash Dominant**: 
- ~60% of retail transactions still cash in Paraguay
- Credit/debit cards growing but not universal
- Bank transfers for large B2B sales

**Daily Settlement**:
- Managers expect daily reconciliation reports
- Cash deposited to bank daily or every 2 days
- Manual paper forms still common (CashPilot replaces this)

**Small Business Operations**:
- Family-owned pharmacies typical
- Multiple locations common for successful businesses
- Manual processes traditional, digital adoption growing

### Timezone

**Paraguay Time**:
- UTC-3 (no daylight saving since 2021)
- Same timezone year-round
- 1 hour ahead of Argentina (UTC-3 vs UTC-3)
- 3 hours ahead of US EST (UTC-5)

**CashPilot Handling**:
- All timestamps stored as UTC in database
- Displayed as Paraguay local time (UTC-3)
- Date filters use local date boundaries
- Session dates use local calendar day

## Key Workflows

### Workflow 1: Normal Daily Session

```
1. Cashier arrives at 8 AM
   → Logs into CashPilot
   → Clicks "New Session"

2. Opens session
   → Selects "Farmacia San Miguel"
   → Counts initial cash: 1,000,000₲
   → Adds expense: Electricity 50,000₲
   → Clicks "Open Session"

3. Works shift (8 AM - 2 PM)
   → Serves customers
   → Processes cash/card/transfers
   → No need to track individually

4. Closes session at 2 PM
   → Counts final cash: 1,450,000₲
   → Checks card machine: Credit 500,000₲, Debit 150,000₲
   → Confirms bank transfer: Hospital 100,000₲
   → Made bank deposit during shift: 200,000₲
   → Clicks "Close Session"

5. System calculates
   → Cash sales: 700,000₲
   → Total revenue: 1,450,000₲
   → Expected cash: 1,650,000₲
   → Actual cash: 1,650,000₲
   → Status: ✅ Perfect

6. Manager reviews
   → Dashboard shows green "Perfect" status
   → No action needed
   → Session complete
```

### Workflow 2: Session with Discrepancy

```
1-4. Same as normal workflow

5. System calculates
   → Cash sales: 700,000₲
   → Total revenue: 1,450,000₲
   → Expected cash: 1,650,000₲
   → Actual cash: 1,625,000₲  (25,000₲ short!)
   → Status: 🚨 Needs Review

6. Manager investigates
   → Clicks on session
   → Reviews audit log
   → Discusses with cashier

7. Manager finds issue
   → Cashier forgot to record 25,000₲ expense
   → Clicks "Edit Session"
   → Adds expense item: "Forgot to record - water bill 25,000₲"
   → Reason: "Cashier paid water bill, didn't record initially"

8. System recalculates
   → Expected cash: 1,625,000₲
   → Actual cash: 1,625,000₲
   → Status: ✅ Perfect (corrected)

9. Audit trail preserved
   → Shows original discrepancy
   → Shows correction
   → Shows reason
   → Complete history maintained
```

### Workflow 3: Multi-Location Management

```
1. Admin dashboard (Monday morning)
   → Views all 5 locations
   → Filters "Sessions from yesterday"
   → Sees 5 sessions (1 per location)

2. Reviews statuses
   → San Miguel: ✅ Perfect
   → Centro: ✅ Perfect
   → Villa Morra: ⚠️ Minor (-5,000₲)
   → Fernando: 🚨 Needs Review (-30,000₲)
   → Luque: ✅ Perfect

3. Investigates Fernando location
   → Clicks session details
   → Reviews payment breakdown
   → Calls cashier for explanation

4. Cashier explains
   → Customer returned item for 30,000₲ refund
   → Refund processed but not recorded

5. Admin corrects
   → Adds expense item: "Refund - Customer return 30,000₲"
   → Session now reconciled
   → Instructs cashier to record refunds immediately

6. Weekly review
   → Generates report for all locations
   → Identifies patterns (Fernando has most discrepancies)
   → Plans additional training for that location
```

## Data Integrity Principles

### Soft Deletes

**Never hard delete business data**:
- Sessions marked `is_deleted=true`
- Businesses marked `is_active=false`
- Data preserved for audit/compliance
- Can restore if needed

### Audit Everything

**Record all changes**:
- Who made the change
- What changed (field, old/new values)
- When it happened (UTC timestamp)
- Why it was changed (required reason)

### Timezone Consistency

**Always UTC in database**:
- Store all timestamps as UTC
- Convert to local on display
- Filter boundaries use local dates
- Prevents DST issues

### Validation at Multiple Layers

**Defense in depth**:
- Frontend: HTML5 validation, JavaScript checks
- API: Pydantic schema validation
- Business logic: Custom validators
- Database: Constraints, foreign keys

## Next Steps

- **See Architecture**: Chapter 4 explains system design
- **Explore Database**: Chapter 6 details all models
- **Review Business Logic**: Chapter 8 covers calculations
- **Understand RBAC**: Chapter 9 explains permissions

---

**Last Updated**: 2026-01-08  
**Domain**: Retail cash reconciliation, Paraguay pharmacy operations  
**Complexity**: Medium (clear business rules, multiple payment methods)
