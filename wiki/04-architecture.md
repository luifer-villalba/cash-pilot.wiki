# Chapter 4: Architecture

CashPilot's system design, patterns, and architectural decisions.

## High-Level Architecture

### Technology Stack

```
┌─────────────────────────────────────────────────┐
│              Client (Browser)                    │
│  Chrome, Firefox, Edge, IE11 (Windows 7 compat) │
└────────────────┬────────────────────────────────┘
                 │ HTTP/HTTPS
                 ▼
┌─────────────────────────────────────────────────┐
│         FastAPI Application (Python)             │
│  ┌──────────────────────────────────────────┐  │
│  │  Middleware Layer                         │  │
│  │  - Request ID correlation                 │  │
│  │  - Session management                     │  │
│  │  - CORS headers                           │  │
│  └──────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────┐  │
│  │  Router Layer                             │  │
│  │  - Auth (/login, /logout)                 │  │
│  │  - Frontend (/, /sessions, /businesses)   │  │
│  │  - API (/api/sessions, /api/users)        │  │
│  │  - Admin (/admin/users, /admin/...)       │  │
│  └──────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────┐  │
│  │  Business Logic Layer                     │  │
│  │  - Cash reconciliation calculations       │  │
│  │  - RBAC enforcement                       │  │
│  │  - Audit trail generation                 │  │
│  │  - Validation rules                       │  │
│  └──────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────┐  │
│  │  Data Access Layer (SQLAlchemy)           │  │
│  │  - Async ORM                              │  │
│  │  - Connection pooling                     │  │
│  │  - Query optimization                     │  │
│  └──────────────────────────────────────────┘  │
└────────────────┬────────────────────────────────┘
                 │ asyncpg (async driver)
                 ▼
┌─────────────────────────────────────────────────┐
│         PostgreSQL Database                      │
│  - ACID transactions                             │
│  - Foreign key constraints                       │
│  - JSON column support                           │
│  - Full-text search ready                        │
└─────────────────────────────────────────────────┘
```

### Request Flow

**Typical request journey**:

```
Browser Request
    │
    ├─> Middleware: Add Request ID
    │
    ├─> Middleware: Load Session (if authenticated)
    │
    ├─> Router: Match path + method
    │
    ├─> Dependency: Check authentication (get_current_user)
    │       └─> Raises 401 if not authenticated
    │
    ├─> Dependency: Check authorization (require_admin, require_own_session)
    │       └─> Raises 403 if not authorized
    │
    ├─> Dependency: Get database session (get_db)
    │
    ├─> Route Handler: Execute business logic
    │       ├─> Validate input (Pydantic)
    │       ├─> Query database (SQLAlchemy)
    │       ├─> Apply business rules
    │       ├─> Generate audit logs
    │       └─> Commit transaction
    │
    ├─> Response: Render template (Jinja2) OR Return JSON
    │
    └─> Middleware: Log request details (structured)
```

## Application Factory Pattern

### Why Factory Pattern?

**Benefits**:
- Clean separation of concerns
- Easier testing (mock dependencies)
- Multiple app instances possible (testing, production)
- Dependency injection friendly
- Explicit initialization order

### Implementation

**File**: `src/cashpilot/main.py`

```python
def create_app() -> FastAPI:
    """Application factory for CashPilot."""
    
    # 1. Create FastAPI instance
    app = FastAPI(
        title="CashPilot API",
        description="Pharmacy cash register reconciliation system",
        version="1.0.0",
        docs_url="/docs",
        redoc_url="/redoc",
    )
    
    # 2. Configure middleware
    _configure_middleware(app)
    
    # 3. Mount static files
    _mount_static_files(app)
    
    # 4. Configure Jinja2 templates
    _configure_templates()
    
    # 5. Register all routers
    _register_routers(app)
    
    # 6. Add exception handlers
    _register_exception_handlers(app)
    
    return app
```

**Usage**:

```python
# Production (Railway, uvicorn)
# Command: uvicorn cashpilot.main:create_app --factory

# Testing
app = create_app()
client = TestClient(app)

# Development (hot reload)
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "cashpilot.main:create_app",
        factory=True,
        reload=True
    )
```

### Initialization Steps

**1. Middleware Configuration**

```python
def _configure_middleware(app: FastAPI):
    # Request ID correlation
    app.add_middleware(RequestIDMiddleware)
    
    # Session management
    app.add_middleware(
        SessionMiddleware,
        secret_key=settings.SESSION_SECRET_KEY,
        session_cookie="cashpilot_session",
        max_age=3600 * 24 * 7,  # 7 days
        https_only=True,  # Production only
    )
    
    # CORS (if needed for API)
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],
        allow_methods=["*"],
        allow_headers=["*"],
    )
```

**2. Static Files Mounting**

```python
def _mount_static_files(app: FastAPI):
    app.mount(
        "/static",
        StaticFiles(directory="/app/static"),
        name="static"
    )
```

**3. Template Configuration**

```python
def _configure_templates():
    global templates
    templates = Jinja2Templates(directory="/app/templates")
    
    # Add custom filters (currency, dates)
    templates.env.filters["currency"] = format_currency
    templates.env.filters["datetime"] = format_datetime
```

**4. Router Registration**

```python
def _register_routers(app: FastAPI):
    # Order matters! More specific routes first
    
    # Health check (no auth)
    app.include_router(health_router)
    
    # Auth routes (login/logout)
    app.include_router(auth_router)
    
    # Frontend routes (require auth)
    app.include_router(dashboard_router)
    app.include_router(sessions_router)
    app.include_router(businesses_router)
    app.include_router(admin_router)
    
    # API routes (JSON responses)
    app.include_router(session_api_router)
    app.include_router(user_api_router)
```

## Async Architecture

### Why Async?

**Benefits**:
- Handle 100+ concurrent requests efficiently
- Non-blocking I/O (database, external APIs)
- Better resource utilization
- Modern Python best practices
- FastAPI native support

**When NOT to use async**:
- CPU-bound tasks (use background tasks instead)
- Blocking libraries (use `run_in_executor`)

### Async Patterns

**1. Async Database Sessions**

```python
# Correct: async session
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise

# Route usage
@router.get("/sessions")
async def list_sessions(
    db: AsyncSession = Depends(get_db)  # Async dependency
):
    result = await db.execute(select(CashSession))
    sessions = result.scalars().all()
    return sessions
```

**2. Async Route Handlers**

```python
# All route handlers should be async
@router.post("/sessions")
async def create_session(
    data: CashSessionCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    # await all database operations
    session = CashSession(**data.dict())
    db.add(session)
    await db.flush()  # Get ID before commit
    await db.commit()
    return session
```

**3. Async Queries with SQLAlchemy**

```python
# Simple query
result = await db.execute(select(User).where(User.email == email))
user = result.scalar_one_or_none()

# With relationships (eager loading)
result = await db.execute(
    select(CashSession)
    .options(
        selectinload(CashSession.business),
        selectinload(CashSession.cashier)
    )
    .where(CashSession.id == session_id)
)
session = result.scalar_one()

# Aggregations
result = await db.execute(
    select(func.count(CashSession.id))
    .where(CashSession.business_id == business_id)
)
count = result.scalar()
```

**4. Transaction Management**

```python
async def create_session_with_audit(
    data: dict,
    user_id: UUID,
    db: AsyncSession
):
    # All or nothing - automatic rollback on exception
    session = CashSession(**data)
    db.add(session)
    await db.flush()  # Get session.id
    
    # Create audit log entry
    audit = CashSessionAuditLog(
        session_id=session.id,
        user_id=user_id,
        action="CREATE"
    )
    db.add(audit)
    
    # Commit both or rollback both
    await db.commit()
    return session
```

### Avoiding N+1 Queries

**Problem**: Loading relationships in loops

```python
# BAD: N+1 queries (1 + N)
sessions = await db.execute(select(CashSession))
for session in sessions.scalars():
    # Each access triggers separate query!
    business_name = session.business.name
    cashier_name = session.cashier.first_name
```

**Solution**: Eager loading with `selectinload`

```python
# GOOD: 3 queries total (sessions, businesses, cashiers)
result = await db.execute(
    select(CashSession)
    .options(
        selectinload(CashSession.business),
        selectinload(CashSession.cashier)
    )
)
sessions = result.scalars().all()

for session in sessions:
    # No additional queries!
    business_name = session.business.name
    cashier_name = session.cashier.first_name
```

## Dependency Injection

### FastAPI Dependencies

**Core concept**: Declare what you need, FastAPI provides it

**Built-in Dependencies**:

```python
# Database session
db: AsyncSession = Depends(get_db)

# Current user (requires authentication)
current_user: User = Depends(get_current_user)

# Query parameters
page: int = Query(1, ge=1)
limit: int = Query(10, ge=1, le=100)

# Path parameters
session_id: UUID = Path(...)

# Request body
data: CashSessionCreate = Body(...)
```

**Custom Dependencies**:

```python
# Authentication
async def get_current_user(
    request: Request,
    db: AsyncSession = Depends(get_db)
) -> User:
    """Get authenticated user or raise 401."""
    user_id = request.session.get("user_id")
    if not user_id:
        raise HTTPException(status_code=401)
    
    result = await db.execute(
        select(User).where(User.id == user_id)
    )
    user = result.scalar_one_or_none()
    if not user:
        raise HTTPException(status_code=401)
    
    return user

# Authorization
def require_admin(
    current_user: User = Depends(get_current_user)
) -> User:
    """Ensure current user is admin."""
    if current_user.role != UserRole.ADMIN:
        raise HTTPException(status_code=403)
    return current_user

# Resource ownership
async def require_own_session(
    session_id: str,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> CashSession:
    """Ensure user owns this session (or is admin)."""
    result = await db.execute(
        select(CashSession).where(CashSession.id == session_id)
    )
    session = result.scalar_one_or_none()
    
    if not session:
        raise HTTPException(status_code=404)
    
    # Admins can access any session
    if current_user.role == UserRole.ADMIN:
        return session
    
    # Cashiers can only access their own
    if session.cashier_id != current_user.id:
        raise HTTPException(status_code=403)
    
    return session
```

**Dependency Chains**:

```python
# Dependencies can depend on other dependencies
@router.patch("/sessions/{session_id}")
async def update_session(
    data: CashSessionUpdate,
    session: CashSession = Depends(require_own_session),  # ← requires get_current_user, get_db
    db: AsyncSession = Depends(get_db)
):
    # session already loaded and authorized!
    for key, value in data.dict(exclude_unset=True).items():
        setattr(session, key, value)
    await db.commit()
    return session
```

## Router Organization

### File Structure

```
src/cashpilot/api/
├── auth.py                    # Login, logout
├── health.py                  # Health check
├── routes/
│   ├── dashboard.py           # Main dashboard (/)
│   ├── sessions.py            # Session UI (/sessions)
│   ├── sessions_edit.py       # Session edit UI
│   ├── line_items.py          # Transfer/expense items
│   ├── businesses.py          # Business UI (/businesses)
│   ├── reports.py             # Reports UI
│   └── settings.py            # User settings
├── admin.py                   # Admin panel (/admin)
├── business.py                # Business API
├── cash_session.py            # Session API
├── cash_session_edit.py       # Session edit API
├── cash_session_audit.py      # Audit log API
├── reconciliation.py          # Reconciliation API
├── user.py                    # User API
├── daily_revenue.py           # Revenue report API
├── weekly_trend.py            # Trend report API
└── utils.py                   # Shared utilities
```

### Router Patterns

**1. Frontend Routes (HTML)**

```python
# File: src/cashpilot/api/routes/sessions.py
router = APIRouter(prefix="/sessions", tags=["sessions-frontend"])

@router.get("", response_class=HTMLResponse)
async def list_sessions(
    request: Request,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    # Fetch data
    sessions = await fetch_sessions(db, current_user)
    
    # Render template
    return templates.TemplateResponse(
        request,
        "sessions/list.html",
        {"sessions": sessions, "current_user": current_user}
    )
```

**2. API Routes (JSON)**

```python
# File: src/cashpilot/api/cash_session.py
router = APIRouter(prefix="/api/sessions", tags=["sessions-api"])

@router.get("")
async def list_sessions_api(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> list[CashSessionRead]:
    # Fetch data
    sessions = await fetch_sessions(db, current_user)
    
    # Return JSON (Pydantic auto-serialization)
    return [CashSessionRead.from_orm(s) for s in sessions]
```

**3. Mixed Routes (UI + API)**

```python
# File: src/cashpilot/api/admin.py
router = APIRouter(prefix="/admin", tags=["admin"])

# HTML route
@router.get("/users-page", response_class=HTMLResponse)
async def users_page(...):
    return templates.TemplateResponse(...)

# API route (called by frontend via HTMX/fetch)
@router.get("/users")
async def list_users_api(...) -> list[UserResponse]:
    return users
```

## Error Handling

### Custom Exception Classes

```python
# File: src/cashpilot/core/errors.py

class AppError(Exception):
    """Base exception for application errors."""
    def __init__(self, message: str, status_code: int = 500):
        self.message = message
        self.status_code = status_code
        super().__init__(self.message)

class NotFoundError(AppError):
    """Resource not found (404)."""
    def __init__(self, message: str = "Resource not found"):
        super().__init__(message, status_code=404)

class ValidationError(AppError):
    """Validation failed (422)."""
    def __init__(self, message: str):
        super().__init__(message, status_code=422)

class AuthorizationError(AppError):
    """Not authorized (403)."""
    def __init__(self, message: str = "Not authorized"):
        super().__init__(message, status_code=403)
```

### Global Exception Handler

```python
# File: src/cashpilot/main.py

def _register_exception_handlers(app: FastAPI):
    @app.exception_handler(AppError)
    async def app_error_handler(request: Request, exc: AppError):
        logger.error(
            f"Application error: {exc.message}",
            extra={"status_code": exc.status_code}
        )
        
        # Return JSON for API routes
        if request.url.path.startswith("/api/"):
            return JSONResponse(
                status_code=exc.status_code,
                content={"detail": exc.message}
            )
        
        # Return HTML for frontend routes
        return templates.TemplateResponse(
            request,
            "error.html",
            {"error": exc.message},
            status_code=exc.status_code
        )
```

### Usage in Routes

```python
@router.get("/sessions/{session_id}")
async def get_session(
    session_id: str,
    db: AsyncSession = Depends(get_db)
):
    result = await db.execute(
        select(CashSession).where(CashSession.id == session_id)
    )
    session = result.scalar_one_or_none()
    
    if not session:
        raise NotFoundError(f"Session {session_id} not found")
    
    if session.is_deleted:
        raise NotFoundError("Session has been deleted")
    
    return session
```

## Logging Architecture

### Structured Logging

**Configuration**:

```python
# File: src/cashpilot/core/logging.py

import logging
import json
from datetime import datetime

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "request_id": getattr(record, "request_id", None),
        }
        
        # Add exception info if present
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        
        return json.dumps(log_data)

def setup_logging():
    handler = logging.StreamHandler()
    handler.setFormatter(JSONFormatter())
    
    root_logger = logging.getLogger()
    root_logger.addHandler(handler)
    root_logger.setLevel(logging.INFO)
```

### Request ID Correlation

**Middleware**:

```python
# File: src/cashpilot/middleware/request_id.py

import uuid
from starlette.middleware.base import BaseHTTPMiddleware

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        # Generate unique request ID
        request_id = str(uuid.uuid4())
        request.state.request_id = request_id
        
        # Add to response headers (for debugging)
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        
        return response
```

**Logger Usage**:

```python
logger = get_logger(__name__)

@router.post("/sessions")
async def create_session(request: Request, ...):
    logger.info(
        "Creating cash session",
        extra={"request_id": request.state.request_id}
    )
```

**Log Output**:

```json
{
  "timestamp": "2026-01-08T14:30:00.123Z",
  "level": "INFO",
  "logger": "cashpilot.api.cash_session",
  "message": "Creating cash session",
  "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

## Security Architecture

### Session-Based Authentication

**Why sessions over JWT?**:
- Server-rendered app (not SPA)
- Simpler logout (delete session)
- Better for web browsers
- CSRF protection easier
- Immediate revocation

**Implementation**:

```python
# Login
@router.post("/login")
async def login(
    request: Request,
    email: str = Form(...),
    password: str = Form(...),
    db: AsyncSession = Depends(get_db)
):
    # Verify credentials
    user = await verify_user(email, password, db)
    
    # Store user ID in session
    request.session["user_id"] = str(user.id)
    request.session["role"] = user.role.value
    
    return RedirectResponse("/", status_code=303)

# Logout
@router.post("/logout")
async def logout(request: Request):
    # Clear session
    request.session.clear()
    return RedirectResponse("/login", status_code=303)
```

### Password Security

```python
# File: src/cashpilot/core/security.py

from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    """Hash a password using bcrypt."""
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    """Verify a password against its hash."""
    return pwd_context.verify(plain, hashed)
```

### RBAC Enforcement

**Dependency-based**:

```python
# Admin-only route
@router.get("/admin/users")
async def list_users(
    admin: User = Depends(require_admin)  # 403 if not admin
):
    ...

# Own-resource route
@router.patch("/sessions/{session_id}")
async def update_session(
    session: CashSession = Depends(require_own_session)  # 403 if not owner/admin
):
    ...
```

## Caching Strategy

### Report Caching (Versioned)

**Problem**: Reports recalculate on every request (expensive)  
**Solution**: Cache with version keys

```python
# File: src/cashpilot/api/weekly_trend.py

CACHE_VERSION = "v4"  # Increment when calculation logic changes
CACHE_TTL = 3600  # 1 hour

@router.get("/reports/weekly-trend")
async def weekly_trend_report(
    business_id: str,
    cache: Redis = Depends(get_redis)
):
    # Version key prevents stale data after logic changes
    cache_key = f"weekly_trend:{CACHE_VERSION}:{business_id}"
    
    # Try cache first
    cached = await cache.get(cache_key)
    if cached:
        return json.loads(cached)
    
    # Calculate fresh data
    data = await calculate_weekly_trend(business_id)
    
    # Store in cache
    await cache.setex(cache_key, CACHE_TTL, json.dumps(data))
    
    return data
```

**Key Benefits**:
- Old cache entries expire naturally (TTL)
- No manual cache invalidation needed
- Version bump = fresh calculations
- Simple to maintain

## Testing Architecture

### Test Database Isolation

```python
# File: tests/conftest.py

@pytest_asyncio.fixture(scope="function")
async def db_session():
    """Fresh DB session per test."""
    engine = create_async_engine(TEST_DATABASE_URL)
    
    # Create all tables
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    # Provide session
    async_session = async_sessionmaker(engine)
    async with async_session() as session:
        yield session
    
    # Drop all tables
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    
    await engine.dispose()
```

### Dependency Overrides

```python
@pytest_asyncio.fixture
async def client(db_session, test_user):
    """Test client with auth override."""
    app = create_app()
    
    # Override dependencies
    async def override_get_db():
        yield db_session
    
    async def override_get_current_user():
        return test_user
    
    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_current_user] = override_get_current_user
    
    # Create async client
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test"
    ) as ac:
        yield ac
```

## Performance Considerations

### Database Connection Pooling

```python
# File: src/cashpilot/core/db.py

engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,        # Max connections
    max_overflow=10,     # Extra connections when pool full
    pool_pre_ping=True,  # Check connection before use
    echo=False           # Disable SQL logging in production
)
```

### Query Optimization

**1. Selective loading**:
```python
# Load only needed columns
result = await db.execute(
    select(CashSession.id, CashSession.session_number, CashSession.status)
    .where(CashSession.business_id == business_id)
)
```

**2. Pagination**:
```python
# Limit results
result = await db.execute(
    select(CashSession)
    .order_by(CashSession.session_date.desc())
    .limit(10)
    .offset((page - 1) * 10)
)
```

**3. Index usage**:
```python
# Ensure indexes on frequently queried columns
# In migration:
op.create_index('ix_cash_sessions_business_id', 'cash_sessions', ['business_id'])
op.create_index('ix_cash_sessions_cashier_id', 'cash_sessions', ['cashier_id'])
op.create_index('ix_cash_sessions_session_date', 'cash_sessions', ['session_date'])
```

## Deployment Architecture

### Docker Multi-Stage Build

```dockerfile
# Stage 1: Build CSS
FROM node:20-alpine AS css-builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tailwind.config.js postcss.config.js ./
COPY static/css/ ./static/css/
COPY templates/ ./templates/
RUN npm run build:css

# Stage 2: Python app
FROM python:3.12-slim
WORKDIR /app
COPY --from=css-builder /app/static/css/main.css /app/static/css/
COPY . .
RUN pip install -e .
CMD ["uvicorn", "cashpilot.main:create_app", "--factory", "--host", "0.0.0.0"]
```

### Railway Production Setup

**Environment**:
- PostgreSQL database (managed)
- Auto-deploy from GitHub
- Automatic HTTPS
- Environment variables via dashboard

**Startup Command**:
```bash
sh -c "alembic upgrade head && uvicorn cashpilot.main:create_app --factory --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips '*'"
```

## Next Steps

- **Explore Project Structure**: Chapter 5 details folder organization
- **Understand Database**: Chapter 6 covers all models
- **Review API**: Chapter 7 documents all endpoints
- **See Business Logic**: Chapter 8 explains calculations

---

**Last Updated**: 2026-01-08  
**Architecture Style**: Layered monolith with async patterns  
**Scalability**: Handles 100+ concurrent users (tested)
