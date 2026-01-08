# Chapter 8: Business Logic

## Overview

CashPilot implements pharmacy-specific business logic for cash register reconciliation. This chapter explains the core calculations, validation rules, and business processes that power the system.

## Core Concepts

### Session Lifecycle

```
OPEN → (cashier works shift) → CLOSED → (optional edits) → ARCHIVED
```

**States**:
- **OPEN**: Cashier is actively working, can add line items
- **CLOSED**: Shift completed, reconciliation calculated
- **ARCHIVED**: Historical data (not deleted, just marked inactive)

### Payment Method Tracking

CashPilot tracks 6 payment types:
1. **Cash**: Physical currency (Guaraníes)
2. **Credit Cards**: Separate from debit (Paraguay banks require this)
3. **Debit Cards**: Independent tracking
4. **Bank Transfers**: Line items with descriptions
5. **Expenses**: Cash outflows (cleaning, supplies, etc.)
6. **Credit Payments Collected**: Customer debt payments in cash

---

## Cash Sales Calculation

### Formula

```python
cash_sales = (final_cash - initial_cash) + envelope + expenses - credit_payments_collected
```

### Breakdown

**Step 1: Calculate cash movement**
```
final_cash - initial_cash = cash_movement
```
Example: `1,500,000₲ - 1,000,000₲ = 500,000₲`

**Step 2: Add envelope amount**
```
cash_movement + envelope = adjusted_cash
```
Example: `500,000₲ + 0₲ = 500,000₲`

**Step 3: Add expenses** (because they were paid from register)
```
adjusted_cash + expenses = cash_with_expenses
```
Example: `500,000₲ + 50,000₲ = 550,000₲`

**Step 4: Subtract credit payments collected**
```
cash_with_expenses - credit_payments_collected = cash_sales
```
Example: `550,000₲ - 0₲ = 550,000₲`

### Why This Formula?

**Envelope Amount**:
- Cashier sometimes removes large bills and stores them in an envelope for security
- This cash was part of sales but isn't in the register at closing
- Must add it back to get true cash sales

**Expenses**:
- Expenses are paid from the register (cash out)
- Without adding them back, cash sales would be understated
- Example: If you sold 500,000₲ in cash but paid 50,000₲ for cleaning, your register only has 450,000₲, but you actually sold 500,000₲

**Credit Payments Collected**:
- Customers sometimes pay off previous credit purchases in cash
- This increases cash in register but isn't a sale (it's debt collection)
- Must subtract to avoid double-counting

### Implementation

```python
# File: src/cashpilot/models/cash_session.py (line 215-219)
@hybrid_property
def cash_sales(self) -> Decimal:
    """Calculate cash sales from cash movements."""
    if self.final_cash is None:
        return Decimal("0.00")
    base = (
        (self.final_cash - self.initial_cash)
        + self.envelope_amount
        + self.expenses
        - self.credit_payments_collected
    )
    return base
```

---

## Total Sales Calculation

### Formula

```python
total_sales = cash_sales + credit_card + debit_card + bank_transfer
```

### Example Calculation

```
Cash sales:       550,000₲
Credit card:      200,000₲
Debit card:       150,000₲
Bank transfer:    100,000₲
                  ---------
Total sales:    1,000,000₲
```

### Implementation

```python
# File: src/cashpilot/models/cash_session.py (line 224-229)
@hybrid_property
def total_sales(self) -> Decimal:
    """Calculate total sales across all payment methods."""
    return (
        self.cash_sales
        + self.credit_card_total
        + self.debit_card_total
        + self.bank_transfer_total
    )
```

---

## Variance Calculation

### What is Variance?

Variance measures the difference between expected and actual cash. It answers: "Does our math add up?"

### Formula

```python
variance = total_sales - cash_sales
```

**Expected behavior**: `variance should be 0`

### Why Variance Occurs

1. **Counting errors**: Cashier miscounted final_cash
2. **Missing receipts**: Forgot to record a payment method
3. **Theft**: Cash missing (negative variance)
4. **Extra cash**: Customer overpaid, cashier error (positive variance)

### Example with Discrepancy

```
Final cash:           1,450,000₲
Initial cash:         1,000,000₲
Cash movement:          450,000₲

Credit card:            200,000₲
Debit card:             150,000₲
Bank transfer:          100,000₲
                       ----------
Total non-cash:         450,000₲

Cash sales:             450,000₲
Total sales:            900,000₲
Variance:               450,000₲  ← Expected 0, got 450k!
```

**Diagnosis**: Cashier forgot to record expenses or envelope

---

## Flagging System

### Dual Threshold Approach

CashPilot uses **TWO** thresholds (OR logic) to flag sessions for manager review:

1. **Absolute Threshold**: 20,000₲
2. **Percentage Threshold**: 2%

**Rule**: Flag if **EITHER** threshold is exceeded

### Why Dual Thresholds?

**Problem with percentage-only**:
- 2% of 10,000,000₲ = 200,000₲ (huge discrepancy, but "acceptable")
- 5% of 100,000₲ = 5,000₲ (tiny amount, but "unacceptable")

**Solution**: Use both
- Small amounts: percentage is more meaningful
- Large amounts: absolute value is more meaningful

### Examples

| Total Sales | Variance | Absolute? | Percentage? | Flagged? |
|------------|----------|-----------|-------------|----------|
| 1,000,000₲ | 15,000₲  | ✅ (< 20k) | ✅ (1.5%)    | ❌ NO    |
| 1,000,000₲ | 25,000₲  | ❌ (> 20k) | ✅ (2.5%)    | ✅ YES   |
| 10,000,000₲ | 15,000₲  | ✅ (< 20k) | ✅ (0.15%)   | ❌ NO    |
| 10,000,000₲ | 250,000₲ | ❌ (> 20k) | ❌ (2.5%)    | ✅ YES   |
| 100,000₲   | 3,000₲   | ✅ (< 20k) | ❌ (3%)      | ✅ YES   |

### Implementation

```python
# File: src/cashpilot/api/admin.py (line 33-36)
ABSOLUTE_THRESHOLD = Decimal("20000.00")  # 20,000 guaraníes
VARIANCE_THRESHOLD = Decimal("2.0")       # 2%

# File: src/cashpilot/api/reconciliation.py (line 165-180)
def determine_status(total_variance):
    """Determine if session needs review."""
    if total_variance["difference"] is None:
        return "Match"
    
    abs_diff = abs(Decimal(str(total_variance["difference"])))
    exceeds_absolute = abs_diff > ABSOLUTE_THRESHOLD
    
    if total_variance["variance_percent"] is not None:
        exceeds_percentage = abs(total_variance["variance_percent"]) > VARIANCE_THRESHOLD
    else:
        exceeds_percentage = False
    
    if exceeds_absolute or exceeds_percentage:
        return "Needs Review"
    return "Match"
```

---

## Validation Rules

### 1. Session Overlap Prevention

**Rule**: Cashier cannot have overlapping sessions in same business

```python
# File: src/cashpilot/core/validation.py
async def check_session_overlap(
    db: AsyncSession,
    cashier_id: UUID,
    business_id: UUID,
    opened_time: datetime,
    closed_time: datetime | None,
    session_id: UUID | None = None,
):
    """Check for overlapping sessions."""
    # Query for conflicting sessions
    # Raise ConflictError if overlap found
```

**Why**: Prevents data integrity issues (one cashier, one register at a time)

### 2. Time Window Validation

**Rule**: Session times must be within reasonable range

```python
# Opened time: -3 to +3 hours from now
# Closed time: Must be after opened time
```

**Why**: Prevents accidental future dates or very old sessions

### 3. Currency Validation

**Rules**:
- All amounts must be ≥ 0
- Maximum 2 decimal places
- Must parse correctly as Decimal

```python
# File: src/cashpilot/core/validation.py
def validate_currency(value: Decimal) -> Decimal:
    """Validate currency values."""
    if value < 0:
        raise ValueError("Amount must be non-negative")
    return value.quantize(Decimal("0.01"))
```

### 4. Edit Window (Cashiers Only)

**Rule**: Cashiers can edit closed sessions within 32 hours

```python
# File: src/cashpilot/api/auth_helpers.py (line 46-62)
if current_user.role == UserRole.CASHIER:
    if session.closed_time:
        time_since_close = now_utc() - session.closed_time
        if time_since_close > timedelta(hours=32):
            raise HTTPException(
                status_code=403,
                detail="Edit window expired (32 hours passed)"
            )
```

**Why**: Allows same-day corrections, but prevents tampering with old records

**Admin Exception**: Admins can edit any session anytime

---

## Line Items

### Expenses

Track cash outflows with descriptions.

**Schema**:
```python
{
  "description": "Limpieza de local",
  "amount": 50000
}
```

**Business Logic**:
- Reduces cash in register
- Must add back to cash_sales calculation
- Tracked separately for reporting

### Bank Transfers

Track electronic payments with descriptions.

**Schema**:
```python
{
  "description": "Transferencia de Juan Perez - Factura 1234",
  "amount": 100000
}
```

**Business Logic**:
- Increases total_sales
- Does NOT affect cash_sales
- Important for Paraguay (bank transfers increasingly popular)

---

## Daily Reconciliation

### Purpose

Daily reconciliation compares:
- **Manual entry**: What manager wrote on paper
- **System calculated**: What CashPilot computed

### Process

1. Manager closes day, writes down totals on paper
2. Admin enters manual totals into CashPilot
3. System calculates totals from all sessions
4. System shows variance and flags discrepancies

### Variance Formula (Reconciliation)

```python
def calc_variance(manual: Decimal, calculated: Decimal) -> dict:
    """Calculate difference and variance percentage."""
    if manual is None:
        return {"difference": None, "variance_percent": None}
    
    diff = manual - calculated
    
    if calculated == 0:
        if manual == 0:
            return {"difference": 0, "variance_percent": None}
        else:
            return {"difference": diff, "variance_percent": None}
    
    variance_pct = (diff / calculated) * 100
    return {
        "difference": float(diff),
        "variance_percent": float(variance_pct)
    }
```

### Status Determination

Uses same dual threshold approach:
- **Match**: Both thresholds satisfied
- **Needs Review**: Either threshold exceeded

---

## Payment Method Mix

### Calculation

```python
payment_mix = {
    "cash_percent": (cash_sales / total_sales) * 100,
    "credit_card_percent": (credit_card / total_sales) * 100,
    "debit_card_percent": (debit_card / total_sales) * 100,
    "bank_transfer_percent": (bank_transfer / total_sales) * 100
}
```

### Paraguay Context

**Typical distribution**:
- Cash: 40-60%
- Credit Cards: 15-25%
- Debit Cards: 10-20%
- Bank Transfers: 5-15%

**Trend**: Bank transfers increasing, cash decreasing

---

## Business Statistics

### Metrics Calculated

1. **Total Revenue**: Sum of all sessions' total_sales
2. **Session Counts**: Open vs closed sessions
3. **Payment Method Distribution**: Percentage by type
4. **Average Session Value**: Total revenue / session count
5. **Delta Comparison**: Current vs previous period

### Delta Calculation

```python
if previous_value == 0:
    delta = 0 if current_value == 0 else 100
elif abs(delta_pct) < 3:
    direction = "neutral"  # Too small to matter
else:
    direction = "up" if delta_pct > 0 else "down"
```

**3% Threshold**: Changes < 3% are considered "neutral"

---

## Edge Cases

### 1. All Zero Values

```python
initial_cash = 0
final_cash = 0
all_payment_methods = 0

Result:
- cash_sales = 0
- total_sales = 0
- variance = 0
- Status: Match
```

### 2. Negative Variance

```python
cash_sales = 1,000,000
credit_card = 500,000
total_sales = 1,500,000

Final cash = 900,000  # Missing 100k
initial_cash = 1,000,000

Recalculated cash_sales = -100,000  ← PROBLEM
variance = 1,500,000 - (-100,000) = 1,600,000
```

**Diagnosis**: Theft, uncounted envelope, or forgot expenses

### 3. Division by Zero

```python
# When calculated value is 0 but manual entry is not
calculated = 0
manual = 100

variance_percent = undefined (division by zero)

# System handles this:
return {"difference": 100, "variance_percent": None}
```

---

## Audit Trail

### What Gets Logged

Every edit to a closed session creates an audit log:

```python
{
  "session_id": "uuid",
  "user_id": "uuid",
  "user_name": "Admin User",
  "action": "EDIT",
  "reason": "Forgot to add bank transfer",
  "changes": {
    "bank_transfer": {"old": 100000, "new": 150000}
  },
  "created_at": "2025-01-07T20:00:00Z"
}
```

### Why Important

1. **Compliance**: Pharmacy regulations require audit trails
2. **Fraud prevention**: Detect unauthorized changes
3. **Training**: Review common mistakes
4. **Dispute resolution**: Prove what changed and when

---

## Best Practices

### For Cashiers

1. **Count carefully**: Final cash drives entire calculation
2. **Record expenses immediately**: Don't forget end-of-day
3. **Use envelope feature**: For large bills
4. **Flag discrepancies**: If variance seems wrong, flag it
5. **Edit within 32 hours**: Can't edit after

### For Managers

1. **Review flagged sessions**: Check within 1-2 days
2. **Look for patterns**: Same cashier always has discrepancies?
3. **Compare to manual totals**: Use daily reconciliation
4. **Document reasons**: Required for audit trail
5. **Train cashiers**: Common mistakes are preventable

### For Admins

1. **Monitor thresholds**: Adjust if needed (20k, 2%)
2. **Review audit logs**: Monthly compliance check
3. **Backup data**: Regular exports
4. **Check deleted sessions**: Admin-only, soft delete
5. **Assign cashiers correctly**: One business = one cashier

---

## Next Steps

- **Chapter 9**: RBAC - Learn who can do what
- **Chapter 10**: Audit System - Deep dive into change tracking
- **Chapter 13**: Testing - See how business logic is tested

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
