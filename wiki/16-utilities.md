# Chapter 16: Utilities

Comprehensive guide to CashPilot's utility functions covering structured logging with request IDs, error handling, Paraguay timezone support, currency formatting, date parsing, and validation helpers.

## Overview

CashPilot provides robust utilities for:

- **Structured Logging**: JSON logs with request ID correlation
- **Error Handling**: Custom exceptions for API consistency
- **Timezone Support**: Paraguay (UTC-3) timezone helpers
- **Currency Formatting**: Guaraní with thousands separators
- **Date Parsing**: Local to UTC conversion
- **Validation Helpers**: Session overlap detection, date validation

## Structured Logging

CashPilot uses **structlog** for production-ready JSON logging with request correlation.

### Configuration

```python
# File: src/cashpilot/core/logging.py
import structlog
import contextvars

# Context var for request ID (thread-safe for async)
request_id_var: contextvars.ContextVar[str] = contextvars.ContextVar(
    "request_id", default="no-request-id"
)

def configure_logging() -> None:
    """Configure structlog with JSON output for production."""
    structlog.configure(
        processors=[
            # Inject request ID into every log
            structlog.contextvars.merge_contextvars,
            # Add timestamp
            structlog.processors.TimeStamper(fmt="iso"),
            # Add log level
            structlog.processors.add_log_level,
            # Format exceptions properly
            structlog.processors.format_exc_info,
            # JSON output
            structlog.processors.JSONRenderer(),
        ],
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=True,
    )
```

**Key Features:**
- **JSON Output**: Structured for log aggregation systems
- **Request ID**: Every log includes correlation ID
- **ISO Timestamps**: Consistent timezone-aware timestamps
- **Exception Formatting**: Stack traces in JSON format

### Getting a Logger

```python
# File: src/cashpilot/api/business.py
from cashpilot.core.logging import get_logger

logger = get_logger(__name__)

@router.post("/admin/businesses/new")
async def create_business(request: Request, db: AsyncSession = Depends(get_db)):
    logger.info("Creating new business", user_id=current_user.id)
    # Log automatically includes request_id from context
```

### Request ID Management

```python
# File: src/cashpilot/core/logging.py
def get_request_id() -> str:
    """Get current request ID from context."""
    return request_id_var.get()

def set_request_id(request_id: str) -> None:
    """Set request ID for current context."""
    request_id_var.set(request_id)
```

**Usage in Middleware:**
```python
# File: src/cashpilot/middleware/request_id.py
@app.middleware("http")
async def request_id_middleware(request: Request, call_next):
    # Generate or extract request ID
    request_id = request.headers.get("X-Request-ID", str(uuid4()))
    
    # Set in context (available to all logs)
    set_request_id(request_id)
    
    # Add to response headers
    response = await call_next(request)
    response.headers["X-Request-ID"] = request_id
    
    return response
```

### Log Output Example

```json
{
  "event": "Creating new business",
  "request_id": "abc123-def456-ghi789",
  "user_id": "user-uuid-here",
  "level": "info",
  "timestamp": "2025-01-07T12:34:56.789Z"
}
```

### Logging Best Practices

```python
# ✅ Good: Structured context
logger.info(
    "Cash session closed",
    session_id=session.id,
    business_id=session.business_id,
    discrepancy=float(discrepancy),
    status="success"
)

# ❌ Bad: String formatting
logger.info(f"Closed session {session.id} with discrepancy {discrepancy}")

# ✅ Good: Exception logging
try:
    result = await risky_operation()
except Exception as e:
    logger.exception("Operation failed", operation="risky_operation")
    # Stack trace automatically included

# ❌ Bad: Exception as string
except Exception as e:
    logger.error(f"Error: {str(e)}")
```

## Error Handling

CashPilot provides custom exceptions for consistent API error responses.

### Core Exception Classes

```python
# File: src/cashpilot/core/errors.py
from dataclasses import dataclass
from typing import Any

@dataclass
class ErrorDetail:
    """Standardized error response format."""
    code: str
    message: str
    details: dict[str, Any] | None = None

class CashPilotException(Exception):
    """Base exception for CashPilot errors."""
    
    def __init__(
        self,
        message: str,
        code: str,
        status_code: int,
        details: dict[str, Any] | None = None
    ):
        self.message = message
        self.code = code
        self.status_code = status_code
        self.details = details or {}
        super().__init__(message)
    
    def to_response(self) -> ErrorDetail:
        """Convert exception to error response."""
        return ErrorDetail(
            code=self.code,
            message=self.message,
            details=self.details
        )
```

### ValidationError

```python
# File: src/cashpilot/core/errors.py
class ValidationError(CashPilotException):
    """Raised when request validation fails."""
    
    def __init__(self, message: str, details: dict[str, Any] | None = None):
        super().__init__(
            message=message,
            code="VALIDATION_ERROR",
            status_code=422,
            details=details
        )
```

**Usage Example:**
```python
# File: src/cashpilot/api/cash_session.py
@router.post("/sessions")
async def create_session(request: Request, db: AsyncSession = Depends(get_db)):
    if not cashier_name:
        raise ValidationError(
            "Cashier name is required",
            details={"field": "cashier_name", "constraint": "not_empty"}
        )
```

**Error Response:**
```json
{
  "code": "VALIDATION_ERROR",
  "message": "Cashier name is required",
  "details": {
    "field": "cashier_name",
    "constraint": "not_empty"
  }
}
```

### NotFoundError

```python
# File: src/cashpilot/core/errors.py
class NotFoundError(CashPilotException):
    """Raised when requested resource doesn't exist."""
    
    def __init__(
        self,
        resource: str,
        resource_id: str,
        message: str | None = None
    ):
        msg = message or f"{resource} with id '{resource_id}' not found"
        super().__init__(
            message=msg,
            code="NOT_FOUND",
            status_code=404,
            details={
                "resource": resource,
                "resource_id": resource_id
            }
        )
```

**Usage Example:**
```python
# File: src/cashpilot/api/business.py
@router.get("/admin/businesses/{business_id}")
async def get_business(business_id: UUID, db: AsyncSession = Depends(get_db)):
    business = await fetch_business(db, business_id)
    if not business:
        raise NotFoundError("Business", str(business_id))
    
    return business
```

### ConflictError

```python
# File: src/cashpilot/core/errors.py
class ConflictError(CashPilotException):
    """Raised when resource already exists or state conflict."""
    
    def __init__(self, message: str, details: dict[str, Any] | None = None):
        super().__init__(
            message=message,
            code="CONFLICT",
            status_code=409,
            details=details
        )
```

**Usage Example:**
```python
# File: src/cashpilot/api/cash_session.py
if overlapping_session:
    raise ConflictError(
        "Session overlaps with existing session",
        details={
            "existing_session_id": str(overlapping_session.id),
            "time_range": f"{opened_time} - {closed_time}"
        }
    )
```

### InvalidStateError

```python
# File: src/cashpilot/core/errors.py
class InvalidStateError(CashPilotException):
    """Raised when operation is invalid for current state."""
    
    def __init__(self, message: str, details: dict[str, Any] | None = None):
        super().__init__(
            message=message,
            code="INVALID_STATE",
            status_code=400,
            details=details
        )
```

**Usage Example:**
```python
# File: src/cashpilot/api/cash_session.py
if session.status == "CLOSED":
    raise InvalidStateError(
        "Cannot edit closed session",
        details={"session_id": str(session.id), "status": session.status}
    )
```

### Global Exception Handler

```python
# File: src/cashpilot/main.py
@app.exception_handler(CashPilotException)
async def handle_cashpilot_exception(request: Request, exc: CashPilotException):
    """Handle custom CashPilot exceptions."""
    error_response = exc.to_response()
    
    logger.error(
        "CashPilot exception",
        code=exc.code,
        status_code=exc.status_code,
        details=exc.details
    )
    
    return JSONResponse(
        status_code=exc.status_code,
        content=error_response.__dict__
    )
```

## Timezone Support

CashPilot handles Paraguay's timezone (UTC-3, no DST) with timezone-aware datetimes.

### Core Functions

```python
# File: src/cashpilot/utils/datetime.py
from datetime import datetime, date, time, timezone
from zoneinfo import ZoneInfo

APP_TIMEZONE = "America/Asuncion"  # Paraguay (UTC-3)

def now_utc() -> datetime:
    """Get current UTC datetime (timezone-aware).
    
    PRIMARY function for getting current time - always use for database operations.
    """
    return datetime.now(timezone.utc)

def now_business(tz: str | None = None) -> datetime:
    """Get current datetime in business timezone (for display only).
    
    Args:
        tz: IANA timezone string. If None, uses APP_TIMEZONE.
    
    Returns:
        Timezone-aware datetime in business timezone.
    """
    business_tz = ZoneInfo(tz if tz else APP_TIMEZONE)
    return datetime.now(business_tz)

def today_business(tz: str | None = None) -> date:
    """Get today's date in business timezone."""
    return now_business(tz).date()

def utc_to_business(dt: datetime, tz: str | None = None) -> datetime:
    """Convert UTC datetime to business timezone.
    
    Args:
        dt: Timezone-aware datetime in UTC
        tz: IANA timezone string. If None, uses APP_TIMEZONE.
    
    Returns:
        Timezone-aware datetime in business timezone
    """
    if dt.tzinfo is None:
        raise ValueError("Input datetime must be timezone-aware")
    
    business_tz = ZoneInfo(tz if tz else APP_TIMEZONE)
    return dt.astimezone(business_tz)

def business_to_utc(dt: datetime) -> datetime:
    """Convert business timezone datetime to UTC.
    
    Args:
        dt: Timezone-aware datetime in any timezone
    
    Returns:
        Timezone-aware datetime in UTC
    """
    if dt.tzinfo is None:
        raise ValueError("Input datetime must be timezone-aware")
    
    return dt.astimezone(timezone.utc)
```

### Usage Examples

#### Storing Datetimes (Always UTC)

```python
# File: src/cashpilot/api/cash_session.py
from cashpilot.utils.datetime import now_utc

@router.post("/sessions")
async def create_session(db: AsyncSession = Depends(get_db)):
    session = CashSession(
        created_at=now_utc(),  # ✅ Store in UTC
        updated_at=now_utc(),
        # ...
    )
    db.add(session)
    await db.commit()
```

#### Displaying Datetimes (Convert to Local)

```python
# File: templates/sessions/session_detail.html
from cashpilot.utils.datetime import utc_to_business

# In Jinja2 template filter
@templates.env.filters["format_datetime_business"]
def format_datetime_business(dt: datetime | None) -> str:
    if dt is None:
        return ""
    
    # Convert UTC → Paraguay time
    business_dt = utc_to_business(dt)
    return business_dt.strftime("%Y-%m-%d %H:%M:%S")
```

#### Parsing User Input

```python
# File: src/cashpilot/api/cash_session.py
from datetime import datetime, time
from cashpilot.utils.datetime import business_to_utc, APP_TIMEZONE

@router.post("/sessions")
async def create_session(
    session_date: str,  # "2025-01-07"
    opened_time: str,   # "09:00"
    db: AsyncSession = Depends(get_db)
):
    # Parse date and time (assume business timezone)
    date_obj = datetime.strptime(session_date, "%Y-%m-%d").date()
    time_obj = datetime.strptime(opened_time, "%H:%M").time()
    
    # Combine into timezone-aware datetime (business TZ)
    from zoneinfo import ZoneInfo
    local_dt = datetime.combine(
        date_obj, 
        time_obj, 
        tzinfo=ZoneInfo(APP_TIMEZONE)
    )
    
    # Convert to UTC for storage
    utc_dt = business_to_utc(local_dt)
    
    session = CashSession(
        session_date=date_obj,
        opened_time=time_obj,
        opened_at=utc_dt,  # Store in UTC
        # ...
    )
```

### Timezone Best Practices

```python
# ✅ Good: Always timezone-aware
from cashpilot.utils.datetime import now_utc

created_at = now_utc()  # Timezone-aware UTC

# ❌ Bad: Naive datetime (no timezone)
from datetime import datetime

created_at = datetime.now()  # Naive! Causes timezone bugs

# ✅ Good: Explicit timezone conversion
from cashpilot.utils.datetime import utc_to_business

display_time = utc_to_business(utc_time)

# ❌ Bad: Implicit conversion (can lose timezone info)
display_time = utc_time.replace(tzinfo=None)  # Loses timezone!
```

## Currency Formatting

Paraguay uses Guaraní (PYG) with **dots as thousands separators** (not commas).

### Formatting Functions

```python
# File: src/cashpilot/api/utils.py
from decimal import Decimal

def format_currency_py(value: Decimal | None) -> str:
    """Format currency for Paraguay display.
    
    Example:
        1234567.50 → "1.234.568"  (rounded, dots for thousands)
    
    Args:
        value: Decimal amount
    
    Returns:
        Formatted string with dots as thousands separator
    """
    if value is None:
        return "0"
    
    # Round to nearest integer (no decimals for Guaraní)
    rounded = int(round(value))
    
    # Format with dots
    return f"{rounded:,}".replace(",", ".")
```

**Usage in Templates:**
```html
<!-- File: templates/sessions/session_detail.html -->
<td>{{ session.initial_cash | format_currency }}</td>
<!-- Output: 1.500.000 -->
```

### Parsing Currency Input

```python
# File: src/cashpilot/api/utils.py
from decimal import Decimal

def parse_currency(value: str | None) -> Decimal | None:
    """Parse Paraguay currency format.
    
    Handles:
        "1.500.000" → Decimal("1500000")  (thousands separator)
        "750000.00" → Decimal("750000.00") (decimal point)
        "1,500,000" → Decimal("1500000")   (alternate separator)
    
    Args:
        value: String from user input
    
    Returns:
        Decimal amount or None if invalid
    """
    if value is None or not value.strip():
        return None
    
    value = value.strip()
    
    # Handle decimal point: split on last dot
    if "." in value:
        parts = value.rsplit(".", 1)
        integer_part = parts[0].replace(".", "").replace(",", "")
        decimal_part = parts[1].replace(",", "")
        
        # If decimal part is 2 digits, it's a decimal; if 3+ it's thousands sep
        if len(decimal_part) <= 2:
            value = f"{integer_part}.{decimal_part}"
        else:
            # Last dot was thousands separator, remove all dots
            value = value.replace(".", "").replace(",", "")
    else:
        # No dots, just remove commas
        value = value.replace(",", "")
    
    try:
        return Decimal(value)
    except:
        return None
```

**Usage in Endpoint:**
```python
# File: src/cashpilot/api/cash_session.py
from cashpilot.api.utils import parse_currency

@router.post("/sessions")
async def create_session(
    initial_cash: str,  # "1.500.000" from form
    db: AsyncSession = Depends(get_db)
):
    initial_cash_decimal = parse_currency(initial_cash)
    if initial_cash_decimal is None:
        raise ValidationError("Invalid initial cash amount")
    
    session = CashSession(
        initial_cash=initial_cash_decimal,
        # ...
    )
```

## Date Parsing

### Parse Date with Timezone

```python
# File: src/cashpilot/api/utils.py
from datetime import datetime, date
from cashpilot.utils.datetime import business_to_utc, APP_TIMEZONE
from zoneinfo import ZoneInfo

def parse_date_business(date_str: str, time_str: str = "00:00") -> datetime:
    """Parse date string in business timezone and convert to UTC.
    
    Args:
        date_str: Date string in format "YYYY-MM-DD"
        time_str: Time string in format "HH:MM" (default "00:00")
    
    Returns:
        Timezone-aware datetime in UTC
    
    Example:
        parse_date_business("2025-01-07", "09:00")
        # → Returns UTC datetime for 9am Paraguay time
    """
    # Parse date and time
    date_obj = datetime.strptime(date_str, "%Y-%m-%d").date()
    time_obj = datetime.strptime(time_str, "%H:%M").time()
    
    # Combine with business timezone
    local_dt = datetime.combine(
        date_obj, 
        time_obj, 
        tzinfo=ZoneInfo(APP_TIMEZONE)
    )
    
    # Convert to UTC
    return business_to_utc(local_dt)
```

## Validation Helpers

### Session Overlap Detection

```python
# File: src/cashpilot/core/validation.py
from datetime import date, time
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, and_, or_

async def check_session_overlap(
    db: AsyncSession,
    business_id: UUID,
    session_date: date,
    opened_time: time,
    closed_time: time | None,
    exclude_session_id: UUID | None = None
) -> bool:
    """Check if session overlaps with existing sessions.
    
    Args:
        db: Database session
        business_id: Business ID
        session_date: Session date
        opened_time: Opening time
        closed_time: Closing time (None if still open)
        exclude_session_id: Session ID to exclude (for edits)
    
    Returns:
        True if overlap detected, False otherwise
    """
    query = select(CashSession).where(
        and_(
            CashSession.business_id == business_id,
            CashSession.session_date == session_date,
            CashSession.deleted_at.is_(None)  # Ignore soft-deleted
        )
    )
    
    if exclude_session_id:
        query = query.where(CashSession.id != exclude_session_id)
    
    result = await db.execute(query)
    existing_sessions = result.scalars().all()
    
    for session in existing_sessions:
        # Check time overlap logic
        if closed_time is None:
            # New session is open-ended - always overlaps
            return True
        
        if session.closed_time is None:
            # Existing session is open-ended - check if new starts during
            if opened_time >= session.opened_time:
                return True
        else:
            # Both have defined times - check range overlap
            if (opened_time < session.closed_time and 
                closed_time > session.opened_time):
                return True
    
    return False
```

**Usage:**
```python
# File: src/cashpilot/api/cash_session.py
overlap = await check_session_overlap(
    db,
    business_id=business.id,
    session_date=date.today(),
    opened_time=time(9, 0),
    closed_time=time(17, 0)
)

if overlap and not allow_overlap:
    raise ConflictError("Session overlaps with existing session")
```

### Date Range Validation

```python
# File: src/cashpilot/core/validation.py
from datetime import date

def validate_date_range(start_date: date, end_date: date) -> None:
    """Validate date range is logical.
    
    Args:
        start_date: Start date
        end_date: End date
    
    Raises:
        ValidationError: If end_date < start_date
    """
    if end_date < start_date:
        raise ValidationError(
            "End date must be after start date",
            details={
                "start_date": str(start_date),
                "end_date": str(end_date)
            }
        )
```

## HTML Sanitization

### Safe HTML Rendering

```python
# File: src/cashpilot/api/utils.py
import bleach

ALLOWED_TAGS = ['p', 'br', 'strong', 'em', 'ul', 'ol', 'li']
ALLOWED_ATTRIBUTES = {}

def sanitize_html(html: str) -> str:
    """Sanitize HTML to prevent XSS attacks.
    
    Args:
        html: Raw HTML string
    
    Returns:
        Sanitized HTML with only allowed tags
    """
    return bleach.clean(
        html,
        tags=ALLOWED_TAGS,
        attributes=ALLOWED_ATTRIBUTES,
        strip=True
    )
```

**Usage:**
```python
# File: src/cashpilot/api/cash_session.py
@router.post("/sessions")
async def create_session(notes: str, db: AsyncSession = Depends(get_db)):
    safe_notes = sanitize_html(notes)  # Remove malicious HTML
    
    session = CashSession(notes=safe_notes, ...)
```

## Next Steps

- **Chapter 13: Testing** - Pytest-asyncio, fixtures, factory patterns
- **Chapter 14: Development** - Docker setup, Makefile commands, hot reload
- **Chapter 17: Scripts** - Seed data, user creation, backup/restore
- **Chapter 18: Advanced** - Cache versioning, query optimization, performance

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
