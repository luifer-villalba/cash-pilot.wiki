# Chapter 18: Advanced Topics

Advanced techniques for CashPilot including cache versioning strategy, query optimization patterns, Windows 7 browser compatibility, async database patterns, and performance tuning.

## Cache Versioning Strategy

CashPilot uses **versioned cache keys** to handle report logic changes without manual cache invalidation.

### The Problem

Traditional caching creates issues when calculation logic changes:

```python
# ❌ Bad: Non-versioned cache
cache_key = "weekly_revenue_trend"
cached_data = redis.get(cache_key)

# Problem: If calculation logic changes, old cached data persists
# Solution: Manual cache flush required (error-prone)
```

### The Solution: Cache Versioning

```python
# ✅ Good: Versioned cache
CACHE_VERSION = "v4"  # Increment when logic changes
cache_key = f"weekly_revenue_trend_{CACHE_VERSION}"
cached_data = redis.get(cache_key)

# When logic changes: increment version
# Old entries expire naturally via TTL
```

### Implementation Example

```python
# File: src/cashpilot/api/daily_revenue.py
from functools import lru_cache
from datetime import date, timedelta

# Cache version - increment when calculation logic changes
DAILY_REVENUE_CACHE_VERSION = "v2"

@router.get("/reports/daily-revenue")
async def get_daily_revenue_report(
    start_date: date,
    end_date: date,
    db: AsyncSession = Depends(get_db)
):
    """Daily revenue summary with cache versioning."""
    
    # Versioned cache key
    cache_key = f"daily_revenue_{start_date}_{end_date}_{DAILY_REVENUE_CACHE_VERSION}"
    
    # Check cache (simplified - use Redis in production)
    cached = await get_from_cache(cache_key)
    if cached:
        return cached
    
    # Calculate report
    report_data = await calculate_daily_revenue(db, start_date, end_date)
    
    # Cache with TTL (24 hours)
    await set_in_cache(cache_key, report_data, ttl=86400)
    
    return report_data
```

### Cache Version Management

```python
# File: src/cashpilot/api/reports.py
# Cache versions - increment when calculation logic changes

# Daily revenue calculations
DAILY_REVENUE_CACHE_VERSION = "v2"  # Last changed: 2025-01-05 (fixed discount logic)

# Weekly trend calculations
WEEKLY_TREND_CACHE_VERSION = "v4"  # Last changed: 2025-01-07 (added payment methods)

# Monthly summary calculations
MONTHLY_SUMMARY_CACHE_VERSION = "v1"  # Initial version

# Business statistics
BUSINESS_STATS_CACHE_VERSION = "v3"  # Last changed: 2025-01-03 (added session count)
```

**Best Practices:**
1. **Document version changes**: Add comment with date and reason
2. **Increment, never decrement**: v1 → v2 → v3 (never v3 → v2)
3. **Set appropriate TTL**: Match to data update frequency
4. **Monitor cache hit rates**: Use metrics to track effectiveness

### Cache Invalidation Strategy

```python
# File: src/cashpilot/api/cash_session.py
from cashpilot.api.reports import DAILY_REVENUE_CACHE_VERSION

@router.post("/sessions/{session_id}/close")
async def close_session(session_id: UUID, db: AsyncSession = Depends(get_db)):
    """Close session and invalidate related caches."""
    session = await get_session(db, session_id)
    
    # Close session
    session.status = "CLOSED"
    session.closed_at = now_utc()
    await db.commit()
    
    # Invalidate affected date range caches
    date_range_start = session.session_date - timedelta(days=7)
    date_range_end = session.session_date + timedelta(days=7)
    
    # Construct cache keys for affected dates
    for day_offset in range(15):  # 7 days before + 7 days after + 1
        current_date = date_range_start + timedelta(days=day_offset)
        cache_key = f"daily_revenue_{current_date}_{current_date}_{DAILY_REVENUE_CACHE_VERSION}"
        await delete_from_cache(cache_key)
```

## Query Optimization

### N+1 Query Prevention

```python
# File: src/cashpilot/api/cash_session.py
from sqlalchemy.orm import selectinload

# ❌ Bad: N+1 queries
async def get_sessions_bad(db: AsyncSession) -> list[CashSession]:
    result = await db.execute(select(CashSession))
    sessions = result.scalars().all()
    
    # For each session, queries business separately (N+1!)
    for session in sessions:
        print(session.business.name)  # Triggers separate query
    
    return sessions

# ✅ Good: Eager loading
async def get_sessions_optimized(db: AsyncSession) -> list[CashSession]:
    result = await db.execute(
        select(CashSession)
        .options(selectinload(CashSession.business))  # Load in single query
        .options(selectinload(CashSession.cashier))
    )
    sessions = result.scalars().all()
    
    # No additional queries
    for session in sessions:
        print(session.business.name)  # Uses preloaded data
    
    return sessions
```

### Index Usage

```python
# File: src/cashpilot/models/cash_session.py
from sqlalchemy import Index

class CashSession(Base):
    __tablename__ = "cash_sessions"
    
    # Define indexes for common queries
    __table_args__ = (
        Index("idx_session_date", "session_date"),  # For date range queries
        Index("idx_business_date", "business_id", "session_date"),  # Composite
        Index("idx_status", "status"),  # For filtering by status
    )
```

**Index Guidelines:**
- Index foreign keys used in JOINs
- Index columns used in WHERE clauses
- Index columns used in ORDER BY
- Composite indexes for multi-column queries

### Query Result Caching

```python
# File: src/cashpilot/api/reports.py
from functools import lru_cache

@lru_cache(maxsize=128)
def get_cached_business_stats(business_id: str, date_str: str) -> dict:
    """Cache business statistics (in-memory)."""
    # Expensive calculation
    return calculate_stats(business_id, date_str)

# Clear cache when data changes
get_cached_business_stats.cache_clear()
```

### Pagination for Large Datasets

```python
# File: src/cashpilot/api/cash_session.py
from sqlalchemy import func

@router.get("/sessions")
async def list_sessions(
    page: int = 1,
    per_page: int = 50,
    db: AsyncSession = Depends(get_db)
):
    """List sessions with pagination."""
    # Count total (for pagination metadata)
    count_result = await db.execute(
        select(func.count(CashSession.id))
    )
    total = count_result.scalar()
    
    # Fetch page
    result = await db.execute(
        select(CashSession)
        .order_by(CashSession.session_date.desc())
        .limit(per_page)
        .offset((page - 1) * per_page)
    )
    sessions = result.scalars().all()
    
    return {
        "items": sessions,
        "page": page,
        "per_page": per_page,
        "total": total,
        "pages": (total + per_page - 1) // per_page
    }
```

## Windows 7 Compatibility

CashPilot supports **Windows 7 with Internet Explorer 11** for legacy pharmacy computers.

### CSS Variable Fallbacks

```css
/* File: static/css/input.css */
.button {
  /* Fallback for IE11 (no CSS variables) */
  background-color: #3b82f6;
  
  /* Modern browsers */
  background-color: var(--color-primary, #3b82f6);
}

.text-primary {
  color: #1e40af;  /* Fallback */
  color: var(--color-primary-dark, #1e40af);
}
```

### ES5 JavaScript (No Arrow Functions)

```javascript
/* File: static/js/calculator.js */

// ❌ Bad: ES6 arrow functions (not supported in IE11)
const formatCurrency = (value) => {
    return value.toLocaleString('es-PY');
};

// ✅ Good: ES5 function syntax
function formatCurrency(value) {
    return value.toLocaleString('es-PY');
}
```

### No Template Literals

```javascript
// ❌ Bad: Template literals (ES6)
const message = `Total: ${amount} PYG`;

// ✅ Good: String concatenation (ES5)
var message = 'Total: ' + amount + ' PYG';
```

### Polyfills for Modern APIs

```html
<!-- File: templates/base.html -->
<head>
  <!-- Polyfill for IE11 -->
  <script src="https://cdn.jsdelivr.net/npm/promise-polyfill@8/dist/polyfill.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/whatwg-fetch@3.6.2/dist/fetch.umd.js"></script>
</head>
```

### Testing on Windows 7

```bash
# Use VirtualBox or VMware
# 1. Install Windows 7
# 2. Install Internet Explorer 11
# 3. Test application: http://localhost:8000

# Or use BrowserStack for remote testing
```

**See:** `docs/w7-compatibility.md` for complete guide.

## Async Database Patterns

### Proper Session Handling

```python
# File: src/cashpilot/api/business.py
from sqlalchemy.ext.asyncio import AsyncSession

# ✅ Good: Use FastAPI dependency injection
@router.get("/businesses/{business_id}")
async def get_business(
    business_id: UUID,
    db: AsyncSession = Depends(get_db)
):
    """Fetch business (session managed by dependency)."""
    result = await db.execute(
        select(Business).where(Business.id == business_id)
    )
    return result.scalar_one_or_none()

# ❌ Bad: Manual session management (error-prone)
@router.get("/businesses/{business_id}")
async def get_business_bad(business_id: UUID):
    """Manual session - can leak connections!"""
    async with AsyncSessionLocal() as db:
        result = await db.execute(
            select(Business).where(Business.id == business_id)
        )
        return result.scalar_one_or_none()
```

### Transaction Management

```python
# File: src/cashpilot/api/cash_session.py

# ✅ Good: Explicit transaction
@router.post("/sessions")
async def create_session(
    data: SessionCreateSchema,
    db: AsyncSession = Depends(get_db)
):
    """Create session with explicit transaction."""
    try:
        session = CashSession(**data.dict())
        db.add(session)
        
        # Audit log
        audit = AuditLog(
            action="CREATE_SESSION",
            session_id=session.id,
            user_id=current_user.id
        )
        db.add(audit)
        
        # Commit both together
        await db.commit()
        return session
    except Exception as e:
        await db.rollback()
        raise

# ❌ Bad: Implicit commits
@router.post("/sessions")
async def create_session_bad(data: SessionCreateSchema, db: AsyncSession):
    session = CashSession(**data.dict())
    db.add(session)
    await db.flush()  # ❌ No explicit commit (relies on dependency cleanup)
    return session
```

### Connection Pooling

```python
# File: src/cashpilot/core/db.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine(
    DATABASE_URL,
    echo=False,  # Disable SQL logging in production
    pool_size=20,  # Max connections in pool
    max_overflow=10,  # Additional connections if pool exhausted
    pool_pre_ping=True,  # Verify connections before use
    pool_recycle=3600,  # Recycle connections after 1 hour
)
```

**Pool Size Guidelines:**
- **Development**: pool_size=5, max_overflow=5
- **Production**: pool_size=20, max_overflow=10
- **High Traffic**: pool_size=50, max_overflow=20

### Avoiding Connection Leaks

```python
# ✅ Good: Always use context manager
async def process_batch(session_ids: list[UUID]):
    async with AsyncSessionLocal() as db:
        for session_id in session_ids:
            await process_session(db, session_id)
        await db.commit()

# ❌ Bad: Missing context manager
async def process_batch_bad(session_ids: list[UUID]):
    db = AsyncSessionLocal()  # Connection never closed!
    for session_id in session_ids:
        await process_session(db, session_id)
    await db.commit()
```

## Performance Tuning

### Database Query Profiling

```python
# File: src/cashpilot/core/db.py
import time
from sqlalchemy import event
from sqlalchemy.ext.asyncio import AsyncEngine

@event.listens_for(Engine, "before_cursor_execute")
def receive_before_cursor_execute(conn, cursor, statement, params, context, executemany):
    """Log slow queries."""
    context._query_start_time = time.time()

@event.listens_for(Engine, "after_cursor_execute")
def receive_after_cursor_execute(conn, cursor, statement, params, context, executemany):
    """Log slow queries."""
    total = time.time() - context._query_start_time
    if total > 0.1:  # Log queries > 100ms
        logger.warning(
            "Slow query detected",
            query=statement,
            duration_ms=total * 1000
        )
```

### Response Time Monitoring

```python
# File: src/cashpilot/middleware/timing.py
import time
from starlette.middleware.base import BaseHTTPMiddleware

class TimingMiddleware(BaseHTTPMiddleware):
    """Log request response times."""
    
    async def dispatch(self, request: Request, call_next):
        start = time.time()
        response = await call_next(request)
        duration = time.time() - start
        
        response.headers["X-Response-Time"] = f"{duration:.3f}s"
        
        if duration > 1.0:  # Log slow requests
            logger.warning(
                "Slow request",
                path=request.url.path,
                method=request.method,
                duration_seconds=duration
            )
        
        return response
```

### Static File Caching

```python
# File: src/cashpilot/main.py
from starlette.staticfiles import StaticFiles

app.mount(
    "/static",
    StaticFiles(directory="static", html=True),
    name="static"
)

# Add cache headers in production
if ENVIRONMENT == "production":
    @app.middleware("http")
    async def add_cache_headers(request: Request, call_next):
        response = await call_next(request)
        
        if request.url.path.startswith("/static/"):
            # Cache static files for 1 year
            response.headers["Cache-Control"] = "public, max-age=31536000, immutable"
        
        return response
```

### Database Connection Monitoring

```python
# File: src/cashpilot/api/health.py
from sqlalchemy import text

async def check_database_health(db: AsyncSession) -> dict:
    """Check database health including connection count."""
    try:
        # Check active connections
        result = await db.execute(text(
            "SELECT count(*) FROM pg_stat_activity WHERE datname = current_database()"
        ))
        active_connections = result.scalar()
        
        # Check connection limit
        result = await db.execute(text("SHOW max_connections"))
        max_connections = int(result.scalar())
        
        connection_usage = (active_connections / max_connections) * 100
        
        return {
            "status": "ok" if connection_usage < 80 else "warning",
            "active_connections": active_connections,
            "max_connections": max_connections,
            "usage_percent": round(connection_usage, 2)
        }
    except Exception as e:
        return {
            "status": "error",
            "error": str(e)
        }
```

### Memory Profiling

```python
# File: src/cashpilot/api/reports.py
import tracemalloc

@router.get("/reports/memory-intensive")
async def memory_intensive_report(db: AsyncSession = Depends(get_db)):
    """Track memory usage of expensive operations."""
    # Start memory tracking
    tracemalloc.start()
    
    # Expensive operation
    data = await calculate_complex_report(db)
    
    # Check memory usage
    current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    
    logger.info(
        "Memory usage",
        current_mb=current / 1024 / 1024,
        peak_mb=peak / 1024 / 1024
    )
    
    return data
```

### Production Optimization Checklist

- [ ] **Database**: Indexes on frequently queried columns
- [ ] **Queries**: N+1 prevention with eager loading
- [ ] **Caching**: Versioned cache keys for reports
- [ ] **Connections**: Proper pool size for traffic
- [ ] **Monitoring**: Slow query logging enabled
- [ ] **Static Files**: Cache headers configured
- [ ] **Compression**: Gzip enabled for responses
- [ ] **Logging**: JSON structured logs with request IDs

## Advanced Async Patterns

### Concurrent Operations

```python
# File: src/cashpilot/api/reports.py
import asyncio

async def generate_multi_business_report(
    business_ids: list[UUID],
    db: AsyncSession
) -> dict:
    """Generate reports for multiple businesses concurrently."""
    # Run queries concurrently
    tasks = [
        fetch_business_report(db, business_id)
        for business_id in business_ids
    ]
    
    # Wait for all to complete
    reports = await asyncio.gather(*tasks)
    
    return {
        "reports": reports,
        "total_businesses": len(business_ids)
    }
```

### Async Context Managers

```python
# File: src/cashpilot/utils/lock.py
from contextlib import asynccontextmanager
import asyncio

@asynccontextmanager
async def async_lock(resource_id: str):
    """Distributed lock for concurrent operations."""
    lock_key = f"lock:{resource_id}"
    
    # Acquire lock
    acquired = await redis.setnx(lock_key, "locked", ex=30)
    if not acquired:
        raise ConflictError("Resource is locked")
    
    try:
        yield
    finally:
        # Release lock
        await redis.delete(lock_key)

# Usage
@router.post("/sessions/{session_id}/close")
async def close_session(session_id: UUID, db: AsyncSession):
    async with async_lock(str(session_id)):
        # Guaranteed exclusive access
        session = await get_session(db, session_id)
        session.status = "CLOSED"
        await db.commit()
```

## Next Steps

- **Chapter 13: Testing** - Pytest-asyncio, fixtures, factory patterns
- **Chapter 16: Utilities** - Structured logging, error handling, timezone helpers
- **Chapter 19: Troubleshooting** - Common errors and fixes
- **Chapter 20: Reference** - Command cheat sheets, API quick reference

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
