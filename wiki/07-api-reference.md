# Chapter 7: API Reference

## Overview

CashPilot provides a comprehensive FastAPI-based REST API with server-rendered HTML endpoints for the web interface and JSON endpoints for programmatic access. The API supports both synchronous browser interactions and async programmatic operations.

### API Structure

```
/                           # Dashboard (frontend)
/auth/*                     # Authentication endpoints
/sessions/*                 # Session management (frontend)
/businesses/*               # Business management (frontend)
/admin/*                    # Admin panel (frontend + API)
/reports/*                  # Reports (frontend)
/cash-sessions/*            # Cash session API (JSON)
/users/*                    # User management API (JSON)
/api/*                      # Additional API endpoints (JSON)
```

### Authentication

**Method**: Session-based (cookies)  
**Session Duration**: 24 hours  
**Auto-logout**: After 1 hour of inactivity  
**CSRF Protection**: Enabled for all POST/PUT/DELETE requests

## Core API Groups

### 1. Authentication & Sessions

#### POST /auth/login
Login with email and password.

**Request** (Form Data):
```
username: string (email)
password: string
```

**Response**: Redirect to `/` (dashboard) or `/login?error=true`

**Example**:
```html
<form method="POST" action="/auth/login">
  <input name="username" value="admin@example.com" />
  <input name="password" type="password" />
  <button type="submit">Login</button>
</form>
```

#### POST /auth/logout
Logout and clear session.

**Response**: Redirect to `/login`

#### GET /
Dashboard (requires authentication).

**Query Parameters**:
- `page`: int (default: 1)
- `from_date`: ISO date string (optional)
- `to_date`: ISO date string (optional)
- `cashier_name`: string (optional)
- `business_id`: UUID (optional)
- `status`: "OPEN" | "CLOSED" (optional)
- `include_deleted`: boolean (admin only, default: false)

**Response**: HTML dashboard with paginated session list

---

### 2. Cash Sessions (Frontend)

#### GET /sessions/create
Form to create new cash session.

**Response**: HTML form with business dropdown, initial cash input

#### POST /sessions
Create new cash session.

**Request** (Form Data):
```
business_id: UUID
initial_cash: string (formatted currency)
session_date: ISO date string (optional)
opened_time: ISO time string (optional)
```

**Response**: Redirect to session detail page

#### GET /sessions/{session_id}
View session details.

**Response**: HTML session detail page with payment methods, line items

#### GET /sessions/{session_id}/close
Form to close session.

**Response**: HTML form with final cash, credit/debit card inputs

#### POST /sessions/{session_id}/close
Close session and calculate reconciliation.

**Request** (Form Data):
```
final_cash: string (formatted currency)
envelope: string (formatted currency, optional)
expenses: string (formatted currency, optional)
credit_card: string (formatted currency, optional)
debit_card: string (formatted currency, optional)
bank_transfer: string (formatted currency, optional)
credit_payments_collected: string (formatted currency, optional)
```

**Response**: Redirect to dashboard with success message

**Business Logic**:
- `cash_sales = (final_cash - initial_cash) + envelope + expenses - credit_payments_collected`
- `total_sales = cash_sales + credit_card + debit_card + bank_transfer`
- `variance = total_sales - cash_sales`
- Flag if `|variance| > 20000` OR `|variance| > 2% of cash_sales`

#### GET /sessions/{session_id}/edit
Form to edit closed session (32-hour window for cashiers, unlimited for admins).

**Response**: HTML form with current session data

#### POST /sessions/{session_id}/edit
Update closed session with audit trail.

**Request** (Form Data):
```
reason: string (required for closed sessions)
initial_cash: string (formatted currency)
final_cash: string (formatted currency)
envelope: string (formatted currency, optional)
expenses: string (formatted currency, optional)
credit_card: string (formatted currency, optional)
debit_card: string (formatted currency, optional)
bank_transfer: string (formatted currency, optional)
credit_payments_collected: string (formatted currency, optional)
```

**Response**: Redirect to session detail with audit log

**RBAC**:
- **Cashier**: Can edit own sessions within 32 hours of closing
- **Admin**: Can edit any session anytime

---

### 3. Line Items (Expenses & Bank Transfers)

#### POST /line-items/expense
Add expense line item to session.

**Request** (Form Data):
```
session_id: UUID
description: string
amount: string (formatted currency)
```

**Response**: Redirect to session detail

#### POST /line-items/bank-transfer
Add bank transfer line item to session.

**Request** (Form Data):
```
session_id: UUID
description: string
amount: string (formatted currency)
```

**Response**: Redirect to session detail

#### DELETE /line-items/{item_id}
Delete line item.

**Response**: Redirect to session detail

---

### 4. Businesses (Frontend)

#### GET /businesses
List all businesses with assigned cashiers.

**Response**: HTML table with business name, address, phone, cashier count

#### GET /businesses/new
Form to create new business (admin only).

**Response**: HTML form

#### POST /businesses
Create new business (admin only).

**Request** (Form Data):
```
name: string
address: string (optional)
phone: string (optional)
```

**Response**: Redirect to business list

#### GET /businesses/{business_id}/edit
Form to edit business (admin only).

**Response**: HTML form with current business data

#### POST /businesses/{business_id}/edit
Update business (admin only).

**Request** (Form Data):
```
name: string
address: string (optional)
phone: string (optional)
is_active: boolean
```

**Response**: Redirect to business list

#### POST /businesses/{business_id}/delete
Soft delete business (admin only).

**Response**: Redirect to business list

#### POST /businesses/{business_id}/restore
Restore soft-deleted business (admin only).

**Response**: Redirect to business list

---

### 5. Admin Panel

#### GET /admin/users-page
User management page (admin only).

**Response**: HTML page with user table and management options

#### GET /admin/users
List all users with assigned businesses (admin only).

**Response** (JSON):
```json
{
  "users": [
    {
      "id": "uuid",
      "username": "Maria Gomez",
      "email": "maria@example.com",
      "role": "CASHIER",
      "is_active": true,
      "created_at": "2025-01-01T00:00:00",
      "businesses": [
        {
          "id": "uuid",
          "name": "Farmacia Central",
          "is_active": true
        }
      ]
    }
  ]
}
```

#### GET /admin/businesses
List all active businesses (admin only).

**Response** (JSON):
```json
{
  "businesses": [
    {
      "id": "uuid",
      "name": "Farmacia Central"
    }
  ]
}
```

#### POST /admin/users/{user_id}/businesses
Assign businesses to user (admin only).

**Request** (JSON):
```json
{
  "business_ids": ["uuid1", "uuid2"]
}
```

**Response** (JSON):
```json
{
  "user_id": "uuid",
  "assigned_businesses": 2,
  "message": "Businesses assigned successfully"
}
```

#### POST /admin/users/{user_id}/password
Reset user password (admin only).

**Request** (JSON):
```json
{
  "new_password": "newpassword123",  // optional
  "generate": false                    // if true, generates password
}
```

**Response** (JSON):
```json
{
  "user_id": "uuid",
  "username": "Maria Gomez",
  "new_password": "GeneratedPass123",  // only if generate=true
  "message": "Password reset successfully"
}
```

#### POST /admin/users/{user_id}/toggle-active
Toggle user active status (admin only).

**Request** (JSON):
```json
{
  "is_active": false
}
```

**Response** (JSON):
```json
{
  "user_id": "uuid",
  "is_active": false,
  "message": "User deactivated successfully"
}
```

---

### 6. Reports

#### GET /reports
Reports dashboard (admin only).

**Response**: HTML page with available reports

#### GET /reports/daily-revenue
Daily revenue summary report (admin only).

**Query Parameters**:
- `business_id`: UUID (optional, defaults to all businesses)
- `start_date`: ISO date string (required)
- `end_date`: ISO date string (required)

**Response**: HTML report with:
- Total sales by payment method
- Net earnings (total_sales - expenses)
- Discrepancy counts (flagged vs not flagged)
- Date range summary

#### GET /reports/weekly-trend
Weekly revenue trend report (admin only).

**Query Parameters**:
- `business_id`: UUID (optional, defaults to all businesses)
- `start_date`: ISO date string (required)
- `end_date`: ISO date string (required)

**Response**: HTML report with:
- Daily revenue comparison across 7-day spans
- Week-over-week growth patterns
- Peak/low day identification
- Trend charts

#### GET /reports/business-stats
Multi-business statistics dashboard (admin only).

**Query Parameters**:
- `date`: ISO date string (required)

**Response**: HTML report with:
- Session counts per business
- Revenue breakdown by business
- Payment method distribution
- Discrepancy summary

---

### 7. Cash Sessions (JSON API)

#### GET /cash-sessions
List cash sessions with filtering.

**Query Parameters**:
- `business_id`: UUID (optional)
- `status_filter`: "OPEN" | "CLOSED" (optional)
- `skip`: int (default: 0)
- `limit`: int (default: 50, max: 1000)

**Response** (JSON):
```json
[
  {
    "id": "uuid",
    "business_id": "uuid",
    "cashier_id": "uuid",
    "status": "CLOSED",
    "opened_time": "2026-01-08T08:00:00Z",
    "closed_time": "2026-01-08T18:00:00Z",
    "initial_cash": 1000000,
    "final_cash": 1500000,
    "envelope": 0,
    "expenses": 50000,
    "credit_card": 200000,
    "debit_card": 150000,
    "bank_transfer": 100000,
    "credit_payments_collected": 0,
    "cash_sales": 450000,
    "total_sales": 900000,
    "variance": 0,
    "is_flagged": false,
    "flag_reason": null
  }
]
```

**RBAC**:
- **Admin**: Sees all sessions
- **Cashier**: Sees only own sessions

#### POST /cash-sessions
Create new cash session (open shift).

**Request** (JSON):
```json
{
  "business_id": "uuid",
  "initial_cash": 1000000,
  "opened_time": "2026-01-08T08:00:00Z"  // optional, defaults to now
}
```

**Response** (JSON):
```json
{
  "id": "uuid",
  "business_id": "uuid",
  "cashier_id": "uuid",
  "status": "OPEN",
  "opened_time": "2026-01-08T08:00:00Z",
  "initial_cash": 1000000
}
```

**Validation**:
- Prevents overlapping sessions for same cashier+business
- `opened_time` must be within -3 to +3 hours from now

#### GET /cash-sessions/{session_id}
Get session details.

**Response** (JSON): Same as list endpoint, single object

#### PUT /cash-sessions/{session_id}/close
Close session and calculate reconciliation.

**Request** (JSON):
```json
{
  "final_cash": 1500000,
  "envelope": 0,
  "expenses": 50000,
  "credit_card": 200000,
  "debit_card": 150000,
  "bank_transfer": 100000,
  "credit_payments_collected": 0,
  "closed_time": "2026-01-08T18:00:00Z"  // optional
}
```

**Response** (JSON): Updated session with calculated fields

**Business Logic**:
- Calculates `cash_sales`, `total_sales`, `variance`
- Flags if variance exceeds thresholds (20,000₲ or 2%)
- Creates audit log entry

#### PUT /cash-sessions/{session_id}/edit
Edit closed session (requires admin or owner within 32 hours).

**Request** (JSON):
```json
{
  "reason": "Forgot to add bank transfer",
  "final_cash": 1500000,
  "bank_transfer": 150000
  // ... any fields to update
}
```

**Response** (JSON): Updated session

**RBAC**:
- **Cashier**: Can edit own sessions within 32 hours
- **Admin**: Can edit any session anytime
- Reason required for audit trail

#### POST /cash-sessions/{session_id}/flag
Flag session for manager review (cashier only).

**Request** (JSON):
```json
{
  "flag_reason": "Large discrepancy needs review"
}
```

**Response** (JSON): Updated session with `is_flagged=true`

#### DELETE /cash-sessions/{session_id}
Soft delete session (admin only).

**Response**: 204 No Content

#### POST /cash-sessions/{session_id}/restore
Restore soft-deleted session (admin only).

**Response** (JSON): Restored session

---

### 8. Users (JSON API)

#### POST /users
Create new user (admin only).

**Request** (JSON):
```json
{
  "email": "cashier@example.com",
  "first_name": "Maria",
  "last_name": "Gomez",
  "password": "password123",
  "role": "CASHIER",  // optional, defaults to CASHIER
  "is_active": true    // optional, defaults to true
}
```

**Response** (JSON):
```json
{
  "user_id": "uuid",
  "email": "cashier@example.com",
  "display_name": "Maria Gomez",
  "role": "CASHIER",
  "assigned_businesses": 0,
  "message": "User created successfully"
}
```

#### GET /users
List all users (admin only).

**Response** (JSON): Array of user objects with assigned businesses

---

### 9. Businesses (JSON API)

#### GET /businesses
List all businesses.

**Response** (JSON):
```json
[
  {
    "id": "uuid",
    "name": "Farmacia Central",
    "address": "Av. España 123",
    "phone": "+595 21 123456",
    "is_active": true,
    "created_at": "2025-01-01T00:00:00Z"
  }
]
```

#### POST /businesses
Create new business (admin only).

**Request** (JSON):
```json
{
  "name": "Farmacia Nueva",
  "address": "Av. Brasil 456",
  "phone": "+595 21 654321"
}
```

**Response** (JSON): Created business object

#### GET /businesses/{business_id}
Get business details.

**Response** (JSON): Business object

#### PUT /businesses/{business_id}
Update business (admin only).

**Request** (JSON):
```json
{
  "name": "Farmacia Central (Actualizado)",
  "address": "Av. España 123",
  "is_active": true
}
```

**Response** (JSON): Updated business object

---

### 10. Audit Logs

#### GET /cash-sessions/{session_id}/audit-logs
Get audit trail for session edits (admin only).

**Response** (JSON):
```json
[
  {
    "id": "uuid",
    "session_id": "uuid",
    "user_id": "uuid",
    "user_name": "Admin User",
    "action": "EDIT",
    "reason": "Forgot to add bank transfer",
    "changes": {
      "bank_transfer": {
        "old": 100000,
        "new": 150000
      }
    },
    "created_at": "2026-01-08T20:00:00Z"
  }
]
```

---

## Error Handling

All endpoints return standard HTTP status codes:

- `200 OK`: Successful GET/PUT
- `201 Created`: Successful POST (resource creation)
- `204 No Content`: Successful DELETE
- `400 Bad Request`: Validation error
- `401 Unauthorized`: Not authenticated
- `403 Forbidden`: Not authorized (wrong role)
- `404 Not Found`: Resource doesn't exist
- `409 Conflict`: Business logic conflict (e.g., overlapping session)
- `500 Internal Server Error`: Unexpected server error

**Error Response Format** (JSON):
```json
{
  "detail": "Error message here"
}
```

---

## Request/Response Examples

### Example 1: Create and Close Session (Full Flow)

**Step 1: Login**
```bash
curl -X POST http://localhost:8000/auth/login \
  -F "username=cashier1@business1.com" \
  -F "password=password123" \
  -c cookies.txt
```

**Step 2: Create Session**
```bash
curl -X POST http://localhost:8000/sessions \
  -b cookies.txt \
  -F "business_id=123e4567-e89b-12d3-a456-426614174000" \
  -F "initial_cash=1.000.000"
```

**Step 3: Add Expense**
```bash
curl -X POST http://localhost:8000/line-items/expense \
  -b cookies.txt \
  -F "session_id=session-uuid" \
  -F "description=Limpieza" \
  -F "amount=50.000"
```

**Step 4: Close Session**
```bash
curl -X POST http://localhost:8000/sessions/{session_id}/close \
  -b cookies.txt \
  -F "final_cash=1.450.000" \
  -F "envelope=0" \
  -F "expenses=50.000" \
  -F "credit_card=200.000" \
  -F "debit_card=150.000" \
  -F "bank_transfer=100.000" \
  -F "credit_payments_collected=0"
```

### Example 2: Admin User Management

**Step 1: List All Users**
```bash
curl -X GET http://localhost:8000/admin/users \
  -b cookies.txt \
  -H "Content-Type: application/json"
```

**Step 2: Assign Businesses to User**
```bash
curl -X POST http://localhost:8000/admin/users/{user_id}/businesses \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "business_ids": [
      "123e4567-e89b-12d3-a456-426614174000",
      "123e4567-e89b-12d3-a456-426614174001"
    ]
  }'
```

**Step 3: Reset Password**
```bash
curl -X POST http://localhost:8000/admin/users/{user_id}/password \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{
    "generate": true
  }'
```

---

## Rate Limiting

CashPilot does not currently implement rate limiting. For production deployment, consider:
- Reverse proxy rate limiting (Nginx, Traefik)
- Railway's built-in DDoS protection
- Application-level rate limiting with `slowapi`

---

## CORS

CORS is configured to allow:
- Origins: `http://localhost:3000`, `http://localhost:8000`
- Methods: GET, POST, PUT, DELETE, OPTIONS
- Headers: Authorization, Content-Type
- Credentials: Allowed

Update `main.py` to modify CORS settings:
```python
# File: src/cashpilot/main.py
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
    allow_credentials=True,
)
```

---

## API Documentation

**Interactive Docs**: http://localhost:8000/docs (Swagger UI)  
**ReDoc**: http://localhost:8000/redoc  
**OpenAPI Spec**: http://localhost:8000/openapi.json

---

## Next Steps

- **Chapter 8**: Business Logic - Learn how calculations work
- **Chapter 9**: RBAC - Understand role-based access control
- **Chapter 12**: Security - Review authentication and session management

---

**Last Updated**: 2026-01-08  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
