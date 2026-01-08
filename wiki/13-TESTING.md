# Chapter 13: Testing

Comprehensive guide to testing CashPilot with pytest-asyncio, covering async fixtures, factory patterns, database isolation, RBAC testing, and achieving 95%+ test coverage.

## Overview

CashPilot uses **pytest-asyncio** for testing async FastAPI endpoints with PostgreSQL. The test suite includes **167+ tests** covering:

- **CRUD operations**: All business logic endpoints
- **RBAC**: 40+ permission tests for Admin/Cashier roles
- **Authentication**: Session-based auth flows
- **Business logic**: Cash reconciliation calculations
- **Database**: Transaction isolation and async session handling
- **Timezone support**: Paraguay (UTC-3) timezone handling
- **Health checks**: Database connectivity and uptime

## Test Configuration

### pytest Setup

```python
# File: pytest.ini
[pytest]
asyncio_mode = auto
python_files = tests/test_*.py
python_classes = Test*
python_functions = test_*
testpaths = tests
```

**Key Configuration:**
- `asyncio_mode = auto`: Automatically runs async tests without `@pytest.mark.asyncio` (but we still use it for clarity)
- All test files start with `test_`
- Test classes start with `Test`
- Test functions start with `test_`

### Test Database

```python
# File: tests/conftest.py
TEST_DATABASE_URL = "postgresql+asyncpg://cashpilot:dev_password_change_in_prod@db:5432/cashpilot_test"

@pytest_asyncio.fixture(scope="function", autouse=True)
async def setup_test_database():
    """Create test database using raw asyncpg connection."""
    try:
        conn = await asyncpg.connect(
            host="db",
            port=5432,
            user="cashpilot",
            password="dev_password_change_in_prod",
            database="postgres",
        )
        
        try:
            await conn.execute('CREATE DATABASE cashpilot_test')
        except asyncpg.DuplicateDatabaseError:
            pass  # Database already exists
        
        await conn.close()
    except Exception as e:
        print(f"Warning: Could not create test database: {e}")
    
    yield
```

**Database Isolation:**
- Each test gets a **fresh database session**
- Tables are created/dropped per test with `scope="function"`
- Transactions are rolled back after each test
- No test data persists between tests

## Core Fixtures

### `db_session` - Fresh Database Session

```python
# File: tests/conftest.py
@pytest_asyncio.fixture(scope="function")
async def db_session():
    """Create fresh DB session for each test."""
    engine = create_async_engine(TEST_DATABASE_URL, echo=False)
    async_session_maker = async_sessionmaker(
        engine, class_=AsyncSession, expire_on_commit=False
    )
    
    # Create tables
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    # Provide session
    async with async_session_maker() as session:
        yield session
        await session.rollback()
    
    # Cleanup
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    
    await engine.dispose()
```

**Usage:**
```python
async def test_create_business(db_session: AsyncSession):
    business = await BusinessFactory.create(db_session, name="Test Pharmacy")
    await db_session.commit()
    
    assert business.id is not None
    assert business.name == "Test Pharmacy"
```

### `client` - Authenticated Test Client (Cashier)

```python
# File: tests/conftest.py
@pytest_asyncio.fixture
async def client(db_session):
    """Create async test client with overridden DB dependency."""
    from cashpilot.api.auth import get_current_user
    
    app = create_app()
    
    # Create a test user (CASHIER by default)
    test_user = await UserFactory.create(
        db_session,
        email="testclient@example.com",
        first_name="Test",
        last_name="Client",
        hashed_password=hash_password("testpass123"),
    )
    
    # Override dependencies
    async def override_get_db():
        yield db_session
    
    async def override_get_current_user():
        return test_user
    
    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_current_user] = override_get_current_user
    
    # Create client
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test"
    ) as ac:
        ac.test_user = test_user  # Attach for test access
        ac.db_session = db_session
        yield ac
```

**Usage:**
```python
async def test_dashboard_access(client: AsyncClient):
    response = await client.get("/")
    assert response.status_code == 200
```

### `admin_client` - Authenticated Admin Client

```python
# File: tests/conftest.py
@pytest_asyncio.fixture
async def admin_client(db_session):
    """Create async test client with admin user."""
    from cashpilot.api.auth import get_current_user
    from cashpilot.models.user import UserRole
    
    app = create_app()
    
    # Create admin user
    admin_user = await UserFactory.create(
        db_session,
        email="admin@example.com",
        first_name="Admin",
        last_name="User",
        role=UserRole.ADMIN,
        hashed_password=hash_password("adminpass123"),
    )
    
    # Override dependencies
    async def override_get_db():
        yield db_session
    
    async def override_get_current_user():
        return admin_user
    
    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_current_user] = override_get_current_user
    
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test"
    ) as ac:
        ac.test_user = admin_user
        ac.db_session = db_session
        yield ac
```

**Usage:**
```python
async def test_admin_delete_business(admin_client: AsyncClient, db_session):
    business = await BusinessFactory.create(db_session)
    
    response = await admin_client.post(f"/admin/businesses/{business.id}/delete")
    assert response.status_code == 302  # Redirect after delete
```

### `unauthenticated_client` - No Auth Client

```python
# File: tests/conftest.py
@pytest.fixture
async def unauthenticated_client(db_session: AsyncSession) -> AsyncClient:
    """AsyncClient without authentication overrides (for testing auth failures)."""
    app = create_app()
    
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test"
    ) as ac:
        ac.db_session = db_session
        yield ac
```

**Usage:**
```python
async def test_dashboard_requires_auth(unauthenticated_client: AsyncClient):
    response = await unauthenticated_client.get("/")
    assert response.status_code == 302  # Redirect to login
    assert "/login" in response.headers["Location"]
```

## Factory Pattern for Test Data

CashPilot uses **factory classes** to generate consistent test data with sensible defaults.

### UserFactory

```python
# File: tests/factories.py
class UserFactory:
    """Factory for creating User instances with sensible defaults."""
    
    @staticmethod
    async def create(
        db: AsyncSession,
        email: str | None = None,
        first_name: str = "Test",
        last_name: str = "User",
        role: UserRole = UserRole.CASHIER,
        hashed_password: str | None = None,
        is_active: bool = True,
    ) -> User:
        """Create and persist a User."""
        if email is None:
            email = f"user_{uuid4().hex[:8]}@example.com"
        
        if hashed_password is None:
            hashed_password = hash_password("defaultpass123")
        
        user = User(
            email=email,
            first_name=first_name,
            last_name=last_name,
            role=role,
            hashed_password=hashed_password,
            is_active=is_active,
        )
        db.add(user)
        await db.flush()
        await db.refresh(user)
        return user
```

### BusinessFactory

```python
# File: tests/factories.py
class BusinessFactory:
    """Factory for creating Business instances."""
    
    @staticmethod
    async def create(
        db: AsyncSession,
        name: str | None = None,
        address: str = "Test Address 123",
        phone: str = "+595972000000",
        is_active: bool = True,
    ) -> Business:
        """Create and persist a Business."""
        if name is None:
            name = f"Business_{uuid4().hex[:8]}"
        
        business = Business(
            name=name,
            address=address,
            phone=phone,
            is_active=is_active,
        )
        db.add(business)
        await db.flush()
        await db.refresh(business)
        return business
```

### CashSessionFactory

```python
# File: tests/factories.py
class CashSessionFactory:
    """Factory for creating CashSession instances."""
    
    @staticmethod
    async def create(
        db: AsyncSession,
        business_id: UUID | None = None,
        cashier_id: UUID | None = None,
        session_date: date | None = None,
        opened_time: time | None = None,
        status: str = "OPEN",
        initial_cash: Decimal = Decimal("1000000.00"),
        created_by: UUID | None = None,
        **kwargs
    ) -> CashSession:
        """Create and persist a CashSession."""
        if business_id is None:
            business = await BusinessFactory.create(db)
            business_id = business.id
        
        if cashier_id is None:
            cashier = await UserFactory.create(db, role=UserRole.CASHIER)
            cashier_id = cashier.id
        
        if session_date is None:
            session_date = date.today()
        
        if opened_time is None:
            opened_time = time(9, 0, 0)
        
        if created_by is None:
            creator = await UserFactory.create(db)
            created_by = creator.id
        
        session = CashSession(
            business_id=business_id,
            cashier_id=cashier_id,
            session_date=session_date,
            opened_time=opened_time,
            status=status,
            initial_cash=initial_cash,
            created_by=created_by,
            **kwargs
        )
        db.add(session)
        await db.flush()
        await db.refresh(session)
        return session
```

**Usage Example:**
```python
async def test_session_with_factories(db_session: AsyncSession):
    # Create related entities automatically
    session = await CashSessionFactory.create(
        db_session,
        status="OPEN",
        initial_cash=Decimal("500000.00")
    )
    
    await db_session.commit()
    
    assert session.id is not None
    assert session.status == "OPEN"
    assert session.business_id is not None  # Auto-created
    assert session.cashier_id is not None   # Auto-created
```

## Testing Async Endpoints

### Basic GET Request

```python
# File: tests/test_cash_session.py
@pytest.mark.asyncio
async def test_list_sessions_with_filtering(
    admin_client: AsyncClient, 
    db_session: AsyncSession
):
    """Test listing sessions with filters."""
    business = await BusinessFactory.create(db_session)
    await CashSessionFactory.create(
        db_session,
        business_id=business.id,
        cashier_name="María",
        created_by=admin_client.test_user.id,
    )
    
    response = await admin_client.get("/")
    assert response.status_code in [200, 302]
```

### POST Request with Form Data

```python
# File: tests/test_cash_session.py
@pytest.mark.asyncio
async def test_open_session_success(
    admin_client: AsyncClient, 
    db_session: AsyncSession, 
    business_id: str
):
    """Test opening a new session."""
    response = await admin_client.post(
        "/sessions",
        data={
            "business_id": business_id,
            "cashier_name": "Juan",
            "initial_cash": "500000.00",
        },
        follow_redirects=False,
    )
    
    assert response.status_code == 302
```

### Testing Validation Errors

```python
# File: tests/test_business.py
@pytest.mark.asyncio
async def test_create_business_missing_required_fields(admin_client: AsyncClient):
    """Test creating business without required fields fails."""
    response = await admin_client.post(
        "/admin/businesses/new",
        data={"name": ""},  # Empty name
        follow_redirects=False,
    )
    
    # Should fail validation
    assert response.status_code in [400, 422]
```

## Testing RBAC Permissions

CashPilot includes **40+ permission tests** to verify role-based access control.

### Testing Admin-Only Access

```python
# File: tests/test_rbac.py
class TestBusinessManagementAccess:
    """Test business management RBAC."""
    
    @pytest.mark.asyncio
    async def test_admin_can_access_business_list(
        self, admin_client: AsyncClient
    ):
        """Admin can view business list."""
        response = await admin_client.get("/admin/businesses")
        assert response.status_code == 200
    
    @pytest.mark.asyncio
    async def test_cashier_cannot_access_business_list(
        self, client: AsyncClient
    ):
        """Cashier cannot view business list."""
        response = await client.get("/admin/businesses", follow_redirects=False)
        assert response.status_code == 403
```

### Testing Cashier-Only Access

```python
# File: tests/test_session_form_rbac.py
class TestCashierSessionAccess:
    """Test cashier session RBAC."""
    
    @pytest.mark.asyncio
    async def test_cashier_can_open_session_in_assigned_business(
        self, client: AsyncClient, db_session: AsyncSession
    ):
        """Cashier can open session in assigned business."""
        business = await BusinessFactory.create(db_session)
        
        # Assign cashier to business
        client.test_user.businesses.append(business)
        await db_session.commit()
        
        response = await client.post(
            "/sessions",
            data={
                "business_id": str(business.id),
                "cashier_name": "Test Cashier",
                "initial_cash": "1000000.00",
            },
            follow_redirects=False,
        )
        
        assert response.status_code == 302  # Success
    
    @pytest.mark.asyncio
    async def test_cashier_cannot_open_session_in_unassigned_business(
        self, client: AsyncClient, db_session: AsyncSession
    ):
        """Cashier cannot open session in unassigned business."""
        business = await BusinessFactory.create(db_session)
        # Do NOT assign cashier to business
        
        response = await client.post(
            "/sessions",
            data={
                "business_id": str(business.id),
                "cashier_name": "Test Cashier",
                "initial_cash": "1000000.00",
            },
            follow_redirects=False,
        )
        
        assert response.status_code == 403
```

### Testing Mixed Permissions

```python
# File: tests/test_rbac.py
@pytest.mark.asyncio
async def test_both_roles_can_view_dashboard(
    client: AsyncClient, admin_client: AsyncClient
):
    """Both Admin and Cashier can view dashboard."""
    cashier_response = await client.get("/")
    admin_response = await admin_client.get("/")
    
    assert cashier_response.status_code == 200
    assert admin_response.status_code == 200
```

## Mocking Async Functions

### Mocking Database Queries

```python
# File: tests/test_reports.py
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_report_with_mocked_query(admin_client: AsyncClient):
    """Test report with mocked database query."""
    mock_data = [
        {"date": "2025-01-01", "revenue": Decimal("1000000")},
        {"date": "2025-01-02", "revenue": Decimal("1500000")},
    ]
    
    with patch('cashpilot.api.reports.fetch_revenue_data', new=AsyncMock(return_value=mock_data)):
        response = await admin_client.get("/reports/daily")
        assert response.status_code == 200
        data = response.json()
        assert len(data) == 2
```

### Mocking External Dependencies

```python
# File: tests/test_health.py
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_health_check_with_db_down(client: AsyncClient):
    """Test health check when database is down."""
    with patch('cashpilot.api.health.check_database', new=AsyncMock(side_effect=Exception("DB down"))):
        response = await client.get("/health")
        assert response.status_code == 503
        data = response.json()
        assert data["status"] == "degraded"
```

## Test Coverage

### Running Tests with Coverage

```bash
# Run all tests
make test

# Run with coverage report
docker compose run --rm app bash -lc "pytest --cov=cashpilot --cov-report=term-missing"

# Generate HTML coverage report
docker compose run --rm app bash -lc "pytest --cov=cashpilot --cov-report=html"
```

### Coverage Goals

**Target:** 95%+ coverage across all modules

**Current Coverage (167+ tests):**
- **Models**: 98% (Business, CashSession, User, etc.)
- **API Routes**: 96% (CRUD endpoints, RBAC)
- **Business Logic**: 97% (Cash calculations, validation)
- **Auth**: 99% (Session-based authentication)
- **Utils**: 95% (Timezone helpers, formatting)

### Coverage Report Example

```
Name                                Stmts   Miss  Cover   Missing
-----------------------------------------------------------------
src/cashpilot/models/business.py      45      1    98%   127
src/cashpilot/models/cash_session.py  89      2    98%   234-235
src/cashpilot/api/auth.py             67      1    99%   89
src/cashpilot/core/security.py        34      0   100%
src/cashpilot/utils/datetime.py       48      2    96%   67, 89
-----------------------------------------------------------------
TOTAL                               1834     42    98%
```

## Best Practices

### 1. **Use Factories for Complex Data**

```python
# ✅ Good: Use factories
async def test_session_with_related_data(db_session):
    session = await CashSessionFactory.create(
        db_session,
        status="CLOSED",
        final_cash=Decimal("1500000.00")
    )
    # Business and Cashier auto-created

# ❌ Bad: Manual creation
async def test_session_manual(db_session):
    business = Business(name="Test", address="123", phone="+595...")
    db_session.add(business)
    await db_session.flush()
    
    user = User(email="test@test.com", first_name="Test", ...)
    db_session.add(user)
    await db_session.flush()
    
    session = CashSession(business_id=business.id, cashier_id=user.id, ...)
    # Too verbose!
```

### 2. **Always Commit After Factory Creation**

```python
# ✅ Good: Explicit commit
async def test_with_commit(db_session):
    business = await BusinessFactory.create(db_session)
    await db_session.commit()  # Ensure data is persisted
    
    result = await fetch_business(db_session, business.id)
    assert result is not None

# ❌ Bad: Missing commit
async def test_without_commit(db_session):
    business = await BusinessFactory.create(db_session)
    # Data not committed - may cause issues
    result = await fetch_business(db_session, business.id)
```

### 3. **Use `follow_redirects=False` for POST Tests**

```python
# ✅ Good: Check redirect status
response = await admin_client.post("/sessions", data={...}, follow_redirects=False)
assert response.status_code == 302
assert "/sessions/" in response.headers["Location"]

# ❌ Bad: Auto-follow redirects
response = await admin_client.post("/sessions", data={...})
# Can't check redirect behavior
```

### 4. **Test Both Success and Failure Cases**

```python
# ✅ Good: Test both paths
class TestSessionCreation:
    @pytest.mark.asyncio
    async def test_create_session_success(self, admin_client, db_session):
        # Test success case
        pass
    
    @pytest.mark.asyncio
    async def test_create_session_missing_field(self, admin_client):
        # Test validation failure
        pass
    
    @pytest.mark.asyncio
    async def test_create_session_duplicate(self, admin_client, db_session):
        # Test conflict error
        pass
```

### 5. **Use Descriptive Test Names**

```python
# ✅ Good: Clear intent
async def test_admin_can_delete_closed_session():
    pass

async def test_cashier_cannot_edit_other_cashier_session():
    pass

# ❌ Bad: Vague names
async def test_delete():
    pass

async def test_permission():
    pass
```

## Common Test Patterns

### Testing Session Overlap Detection

```python
# File: tests/test_session_conflicts.py
@pytest.mark.asyncio
async def test_conflict_same_time(
    client: AsyncClient, 
    db_session: AsyncSession, 
    business_id: str
):
    """Test that overlapping sessions at same time conflict."""
    business = await BusinessFactory.create(db_session)
    
    # Create first session at 9:00
    session1 = await CashSessionFactory.create(
        db_session,
        business_id=business.id,
        session_date=date.today(),
        opened_time=time(9, 0),
        status="OPEN",
    )
    
    # Try to create another at same time (9:00)
    response = await client.post(
        "/sessions",
        data={
            "business_id": str(business.id),
            "cashier_name": "Second Cashier",
            "initial_cash": "500000.00",
            "opened_time": "09:00",
        },
        follow_redirects=False,
    )
    
    # Should fail or succeed with overlap warning
    assert response.status_code in [302, 400, 409]
```

### Testing Health Checks

```python
# File: tests/test_health.py
@pytest.mark.asyncio
async def test_health_check_response_is_fast(
    client_for_health_checks: AsyncClient
) -> None:
    """Test that health check completes quickly (<500ms)."""
    import time
    
    start = time.time()
    response = await client_for_health_checks.get("/health")
    elapsed_ms = (time.time() - start) * 1000
    
    assert response.status_code == 200
    assert elapsed_ms < 500
```

### Testing Timezone Support

```python
# File: tests/test_timezone_support.py
def test_utc_to_business_conversion(self):
    """Verify UTC to business timezone conversion."""
    utc_dt = datetime(2025, 1, 15, 12, 0, 0, tzinfo=timezone.utc)  # Noon UTC
    
    business_dt = utc_to_business(utc_dt)
    
    # Paraguay is UTC-3, so noon UTC = 9am Paraguay
    assert business_dt.hour == 9
    assert business_dt.tzinfo is not None
```

## Running Tests

### Local Development

```bash
# Run all tests
make test

# Run specific test file
docker compose run --rm app pytest tests/test_cash_session.py

# Run specific test class
docker compose run --rm app pytest tests/test_rbac.py::TestBusinessManagementAccess

# Run specific test
docker compose run --rm app pytest tests/test_rbac.py::TestBusinessManagementAccess::test_admin_can_access_business_list

# Run with verbose output
docker compose run --rm app pytest -v

# Run with print statements
docker compose run --rm app pytest -s
```

### Continuous Integration

```yaml
# File: .github/workflows/ci.yml
- name: Run tests
  run: docker compose run --rm app bash -lc "pytest -q"
```

## Troubleshooting

### Test Database Connection Issues

**Problem:** `asyncpg.OperationalError: could not connect to server`

**Solution:**
```bash
# Ensure database is running
docker compose up -d db

# Wait for database to be ready
docker compose exec db pg_isready -U cashpilot

# Check database logs
docker compose logs db
```

### Fixture Scope Issues

**Problem:** Test data persists between tests

**Solution:** Always use `scope="function"` for database fixtures:
```python
@pytest_asyncio.fixture(scope="function")  # ✅ Correct
async def db_session():
    pass

@pytest_asyncio.fixture(scope="session")  # ❌ Wrong - data persists
async def db_session():
    pass
```

### Async Test Not Running

**Problem:** Test hangs indefinitely

**Solution:** Add `@pytest.mark.asyncio` decorator:
```python
@pytest.mark.asyncio  # ✅ Required
async def test_async_endpoint():
    pass
```

## Next Steps

- **Chapter 14: Development** - Docker setup, hot reload, pre-commit hooks
- **Chapter 16: Utilities** - Structured logging, error handling, timezone helpers
- **Chapter 18: Advanced** - Cache versioning, query optimization, performance tuning

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
