# Chapter 5: Project Structure

Complete guide to CashPilot's folder organization, file purposes, and naming conventions.

## Repository Root

```
cash-pilot/
├── .github/              # GitHub Actions CI/CD
├── alembic/              # Database migrations
├── docs/                 # Documentation (this file!)
├── scripts/              # Backup/restore scripts
├── src/                  # Application source code
├── static/               # CSS, JS, images
├── templates/            # Jinja2 HTML templates
├── tests/                # Test suite
├── translations/         # i18n files
├── .env.example          # Environment variable template
├── .gitignore            # Git exclusions
├── alembic.ini           # Alembic configuration
├── docker-compose.yml    # Docker services definition
├── Dockerfile            # Application container
├── Makefile              # Common tasks
├── package.json          # Node.js dependencies (CSS build)
├── postcss.config.js     # PostCSS configuration
├── pyproject.toml        # Python project metadata
├── README.md             # Project overview
└── tailwind.config.js    # Tailwind CSS configuration
```

## Source Code (`src/cashpilot/`)

### Directory Structure

```
src/cashpilot/
├── __init__.py
├── main.py               # Application factory
├── api/                  # All HTTP endpoints
│   ├── __init__.py
│   ├── auth.py           # Login, logout
│   ├── health.py         # Health check
│   ├── admin.py          # Admin panel (UI + API)
│   ├── business.py       # Business CRUD API
│   ├── cash_session.py   # Session CRUD API
│   ├── cash_session_edit.py   # Session edit API
│   ├── cash_session_audit.py  # Audit log API
│   ├── daily_revenue.py  # Revenue report API
│   ├── reconciliation.py # Reconciliation API
│   ├── user.py           # User CRUD API
│   ├── utils.py          # Shared utilities
│   ├── weekly_trend.py   # Trend report API
│   ├── auth_helpers.py   # Auth dependencies
│   └── routes/           # Frontend (HTML) routes
│       ├── __init__.py
│       ├── dashboard.py  # Main dashboard
│       ├── sessions.py   # Session management UI
│       ├── sessions_edit.py  # Session editing UI
│       ├── line_items.py # Transfer/expense items
│       ├── businesses.py # Business management UI
│       ├── reports.py    # Reports UI
│       ├── business_stats.py  # Business statistics
│       └── settings.py   # User settings
├── core/                 # Core infrastructure
│   ├── __init__.py
│   ├── db.py             # Database configuration
│   ├── errors.py         # Custom exceptions
│   ├── line_items.py     # Line item business logic
│   ├── logging.py        # Structured logging setup
│   ├── security.py       # Password hashing
│   └── validation.py     # Custom validators
├── middleware/           # Request/response processing
│   ├── __init__.py
│   └── request_id.py     # Request ID correlation
├── models/               # SQLAlchemy ORM + Pydantic schemas
│   ├── __init__.py       # Model exports
│   ├── business.py       # Business entity
│   ├── business_schemas.py   # Business Pydantic schemas
│   ├── cash_session.py   # Cash session entity
│   ├── cash_session_schemas.py  # Session Pydantic schemas
│   ├── cash_session_audit_log.py  # Session audit trail
│   ├── daily_reconciliation.py    # Daily summary entity
│   ├── daily_reconciliation_schemas.py  # Reconciliation schemas
│   ├── daily_reconciliation_audit_log.py  # Reconciliation audit
│   ├── enums.py          # SessionStatus enum
│   ├── expense_item.py   # Expense line items
│   ├── transfer_item.py  # Bank transfer line items
│   ├── user.py           # User entity + UserRole enum
│   ├── user_schemas.py   # User Pydantic schemas
│   └── user_business.py  # User-Business junction table
├── scripts/              # CLI tools
│   ├── __init__.py
│   ├── assign_cashiers.py  # Assign users to businesses
│   ├── create_user.py    # Interactive user creation
│   └── seed.py           # Generate demo data
└── utils/                # Helper utilities
    ├── __init__.py
    └── datetime.py       # Paraguay timezone helpers
```

### File Purposes

#### `main.py` - Application Entry Point

**Purpose**: FastAPI application factory

**Key Functions**:
- `create_app()`: Creates and configures FastAPI instance
- `_configure_middleware()`: Sets up middleware stack
- `_mount_static_files()`: Mounts static file serving
- `_configure_templates()`: Configures Jinja2 templates
- `_register_routers()`: Registers all route modules
- `_register_exception_handlers()`: Sets up error handling

**Used by**: uvicorn, tests, development server

#### API Module (`api/`)

**Frontend Routes** (`api/routes/`):
- Return HTML responses (`response_class=HTMLResponse`)
- Use Jinja2 templates
- Session-based authentication
- HTMX interactions

**API Routes** (`api/*.py`):
- Return JSON responses
- Pydantic schema validation
- OpenAPI documentation
- Used by frontend HTMX and external clients

**Naming Convention**:
- Frontend: `routes/feature.py` (e.g., `routes/sessions.py`)
- API: `feature.py` (e.g., `cash_session.py`)
- Mixed: `admin.py` (has both HTML pages and JSON APIs)

#### Core Module (`core/`)

**`db.py`** - Database Configuration:
```python
DATABASE_URL: str          # Connection string
engine: AsyncEngine        # SQLAlchemy async engine
AsyncSessionLocal: sessionmaker  # Session factory
Base: DeclarativeMeta      # ORM base class
get_db() -> AsyncSession   # FastAPI dependency
```

**`errors.py`** - Exception Classes:
```python
AppError(Exception)            # Base exception
NotFoundError(AppError)        # 404 errors
ValidationError(AppError)      # 422 validation
AuthorizationError(AppError)   # 403 forbidden
```

**`security.py`** - Password Functions:
```python
hash_password(password: str) -> str
verify_password(plain: str, hashed: str) -> bool
```

**`logging.py`** - Structured Logging:
```python
setup_logging() -> None
get_logger(name: str) -> Logger
JSONFormatter(logging.Formatter)  # JSON log output
```

**`validation.py`** - Custom Validators:
```python
validate_currency(value: Decimal) -> Decimal
validate_date_range(start: date, end: date) -> tuple
```

**`line_items.py`** - Line Item Logic:
```python
sync_session_totals(session: CashSession, db: AsyncSession)
calculate_bank_transfer_total(session_id: UUID, db: AsyncSession) -> Decimal
calculate_expense_total(session_id: UUID, db: AsyncSession) -> Decimal
```

#### Models Module (`models/`)

**Pattern**: Entity + Schemas

**Entity Files** (SQLAlchemy ORM):
- `business.py`: Business model
- `cash_session.py`: CashSession model
- `user.py`: User model + UserRole enum
- `expense_item.py`: ExpenseItem model
- `transfer_item.py`: TransferItem model

**Schema Files** (Pydantic):
- `business_schemas.py`: BusinessCreate, BusinessRead, BusinessUpdate
- `cash_session_schemas.py`: CashSessionCreate, CashSessionRead, etc.
- `user_schemas.py`: UserCreate, UserResponse, etc.

**Naming Convention**:
- ORM: `ModelName` (e.g., `CashSession`)
- Schema: `ModelNameAction` (e.g., `CashSessionCreate`, `CashSessionRead`)

#### Scripts Module (`scripts/`)

**CLI Tools** - Run with `python -m cashpilot.scripts.<script>`

**`seed.py`** - Demo Data Generator:
```bash
docker compose exec app python -m cashpilot.scripts.seed
```
Creates:
- 1 admin user
- 3 cashier users
- 3 businesses
- 87 cash sessions (29 per business)
- Various payment scenarios

**`create_user.py`** - Interactive User Creation:
```bash
docker compose exec app python -m cashpilot.scripts.create_user
```
Prompts for:
- Email
- Password
- First/last name
- Role (admin/cashier)

**`assign_cashiers.py`** - Bulk User Assignment:
```bash
docker compose exec app python -m cashpilot.scripts.assign_cashiers
```
Assigns all cashiers to all businesses (useful for testing)

#### Utilities Module (`utils/`)

**`datetime.py`** - Paraguay Timezone Helpers:
```python
PARAGUAY_TZ = ZoneInfo("America/Asuncion")  # UTC-3

now_utc() -> datetime               # Current time in UTC
current_time_local() -> time        # Current time in Paraguay
today_local() -> date               # Today's date in Paraguay
to_local(dt: datetime) -> datetime  # Convert UTC to Paraguay time
```

## Templates (`templates/`)

### Directory Structure

```
templates/
├── base.html             # Base template (layout, navigation)
├── login.html            # Login page
├── index.html            # Dashboard (main page)
├── error.html            # Generic error page
├── admin/                # Admin panel templates
│   └── users.html        # User management page
├── businesses/           # Business management
│   ├── list.html         # Business list
│   └── create.html       # Create business form
├── sessions/             # Session management
│   ├── list.html         # Session list (embedded in dashboard)
│   ├── create_session.html     # Create session form
│   ├── session_detail.html     # View session details
│   ├── edit_session.html       # Edit session form
│   └── audit_log.html          # Session audit trail
├── reports/              # Reporting templates
│   ├── index.html        # Reports menu
│   ├── daily_revenue.html      # Daily revenue summary
│   └── weekly_trend.html       # Weekly trend chart
├── settings/             # User settings
│   └── index.html        # Settings page
└── partials/             # Reusable components
    ├── flash_messages.html     # Alert messages
    ├── pagination.html         # Pagination controls
    └── session_filters.html    # Filter form
```

### Template Patterns

**Base Template** (`base.html`):
```html
<!DOCTYPE html>
<html lang="{% if locale == 'es' %}es{% else %}en{% endif %}">
<head>
    <title>{% block title %}CashPilot{% endblock %}</title>
    <link rel="stylesheet" href="{{ url_for('static', path='/css/main.css') }}">
</head>
<body>
    <!-- Navigation -->
    <nav>...</nav>
    
    <!-- Flash messages -->
    {% include 'partials/flash_messages.html' %}
    
    <!-- Page content -->
    <main>
        {% block content %}{% endblock %}
    </main>
    
    <!-- Scripts -->
    <script src="{{ url_for('static', path='/js/htmx.min.js') }}"></script>
    {% block scripts %}{% endblock %}
</body>
</html>
```

**Child Template Pattern**:
```html
{% extends "base.html" %}

{% block title %}{{ _('Sessions') }} - CashPilot{% endblock %}

{% block content %}
<div class="container">
    <h1>{{ _('Cash Sessions') }}</h1>
    <!-- Content here -->
</div>
{% endblock %}

{% block scripts %}
<script>
    // Page-specific JavaScript
</script>
{% endblock %}
```

**HTMX Partial** (no extends):
```html
<!-- Used for HTMX swaps -->
<div id="session-row-{{ session.id }}">
    <td>{{ session.session_number }}</td>
    <td>{{ session.cashier.first_name }}</td>
    <td>{{ session.status }}</td>
</div>
```

## Static Files (`static/`)

### Directory Structure

```
static/
├── css/
│   ├── input.css         # Tailwind source file
│   └── main.css          # Compiled CSS (generated)
└── js/
    ├── htmx.min.js       # HTMX library (1.9.10)
    ├── theme-toggle.js   # Dark mode toggle
    ├── form-navigation.js  # Form keyboard shortcuts
    └── currency-formatter.js  # Paraguay currency formatting
```

### JavaScript Modules

**`theme-toggle.js`** - Dark Mode:
```javascript
// Toggle between light/dark theme
// Stores preference in localStorage
// Applies CSS class to <html> element
```

**`currency-formatter.js`** - Currency Input:
```javascript
// Formats: 1000000 → 1.000.000
// Parses: 1.000.000 → 1000000
// Validates: Only numbers, dots for thousands
// Used in: All currency input fields
```

**`form-navigation.js`** - Keyboard Shortcuts:
```javascript
// Ctrl+S: Submit form
// Escape: Cancel and go back
// Tab: Navigate between fields
```

### CSS Build Process

**Source**: `static/css/input.css` (Tailwind directives)  
**Output**: `static/css/main.css` (compiled CSS)  
**Build**: Docker multi-stage (Node.js → Python)

**Tailwind Config** (`tailwind.config.js`):
```javascript
module.exports = {
  content: [
    './templates/**/*.html',
    './static/js/**/*.js',
  ],
  theme: {
    extend: {
      // Custom theme extensions
    },
  },
  plugins: [require('daisyui')],
  daisyui: {
    themes: ['light', 'dark'],
  },
}
```

## Tests (`tests/`)

### Directory Structure

```
tests/
├── __init__.py
├── conftest.py           # Pytest fixtures
├── factories.py          # Test data factories
├── test_auth.py          # Authentication tests
├── test_business.py      # Business CRUD tests
├── test_cash_session.py  # Session CRUD tests
├── test_cash_session_edit.py  # Session editing tests
├── test_daily_revenue_report.py  # Report tests
├── test_health.py        # Health check tests
├── test_rbac.py          # Permission tests
├── test_session_form_rbac.py  # Form authorization tests
└── test_user_business_assignment.py  # Assignment tests
```

### Test Organization

**Naming Convention**:
- File: `test_<feature>.py`
- Test: `test_<action>_<scenario>`
- Fixture: `<resource>_fixture` or just `<resource>`

**Example Test File**:
```python
# tests/test_cash_session.py

import pytest
from httpx import AsyncClient

class TestCashSessionCreate:
    """Test suite for session creation."""
    
    async def test_create_session_success(
        self,
        client: AsyncClient,
        test_business,
    ):
        """Test successful session creation."""
        ...
    
    async def test_create_session_invalid_amount(
        self,
        client: AsyncClient,
    ):
        """Test validation error for negative amount."""
        ...
```

### Key Fixtures (`conftest.py`)

```python
@pytest_asyncio.fixture
async def db_session():
    """Fresh database session per test."""
    ...

@pytest_asyncio.fixture
async def client(db_session):
    """Authenticated async HTTP client."""
    ...

@pytest_asyncio.fixture
async def admin_client(db_session):
    """Admin user HTTP client."""
    ...

@pytest.fixture
async def test_user(db_session):
    """Create test cashier user."""
    ...

@pytest.fixture
async def test_business(db_session):
    """Create test business."""
    ...
```

### Test Factories (`factories.py`)

```python
class UserFactory:
    """Factory for creating test users."""
    
    @staticmethod
    async def create(
        db: AsyncSession,
        email: str = None,
        role: UserRole = UserRole.CASHIER,
        **kwargs
    ) -> User:
        """Create a user with sensible defaults."""
        ...

class BusinessFactory:
    """Factory for creating test businesses."""
    ...

class CashSessionFactory:
    """Factory for creating test sessions."""
    ...
```

## Migrations (`alembic/`)

### Directory Structure

```
alembic/
├── versions/             # Migration files
│   ├── 001_initial_schema.py
│   ├── 002_add_audit_logs.py
│   ├── 003_add_line_items.py
│   └── ...
├── env.py                # Alembic environment config
├── script.py.mako        # Migration template
└── README               # Migration guide
```

### Migration File Pattern

```python
# alembic/versions/001_initial_schema.py

"""Initial schema

Revision ID: abc123
Revises: 
Create Date: 2026-01-08 14:30:00.123456
"""

from alembic import op
import sqlalchemy as sa

# Revision identifiers
revision = 'abc123'
down_revision = None
branch_labels = None
depends_on = None

def upgrade():
    """Apply changes."""
    op.create_table(
        'users',
        sa.Column('id', sa.UUID(), primary_key=True),
        sa.Column('email', sa.String(255), unique=True, nullable=False),
        # ... more columns
    )
    
    # Create indexes
    op.create_index('ix_users_email', 'users', ['email'])

def downgrade():
    """Revert changes."""
    op.drop_index('ix_users_email')
    op.drop_table('users')
```

## Internationalization (`translations/`)

### Directory Structure

```
translations/
├── es/                   # Spanish (Paraguay)
│   └── LC_MESSAGES/
│       ├── messages.po   # Translation catalog
│       └── messages.mo   # Compiled translations
└── en/                   # English (fallback)
    └── LC_MESSAGES/
        ├── messages.po
        └── messages.mo
```

### Translation File Pattern

**`messages.po`**:
```po
# Spanish translations for CashPilot
msgid ""
msgstr ""
"Language: es\n"
"Plural-Forms: nplurals=2; plural=(n != 1);\n"

msgid "Cash Sessions"
msgstr "Sesiones de Caja"

msgid "Create Session"
msgstr "Crear Sesión"

msgid "Initial Cash"
msgstr "Efectivo Inicial"
```

### Usage in Templates

```html
<h1>{{ _('Cash Sessions') }}</h1>
<button>{{ _('Create Session') }}</button>
```

### Compilation

```bash
# Extract translatable strings
pybabel extract -F babel.cfg -o messages.pot .

# Update catalogs
pybabel update -i messages.pot -d translations

# Compile translations
pybabel compile -d translations
```

## Configuration Files

### `pyproject.toml` - Python Project Metadata

```toml
[project]
name = "cashpilot"
version = "1.0.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.128.0",
    "sqlalchemy>=2.0.35",
    "alembic>=1.13.3",
    # ... more dependencies
]

[project.optional-dependencies]
dev = [
    "pytest>=8.3.2",
    "pytest-asyncio>=0.23.8",
    "ruff>=0.5.0",
    # ... more dev dependencies
]

[build-system]
requires = ["setuptools>=70.0"]
build-backend = "setuptools.build_meta"
```

### `docker-compose.yml` - Development Services

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: cashpilot
      POSTGRES_PASSWORD: dev_password_change_in_prod
      POSTGRES_DB: cashpilot_dev
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  app:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
    environment:
      DATABASE_URL: postgresql+asyncpg://cashpilot:dev_password_change_in_prod@db:5432/cashpilot_dev
    volumes:
      - ./src:/app/src
      - ./templates:/app/templates
    develop:
      watch:
        - path: ./src
          action: sync+restart
          target: /app/src

volumes:
  postgres_data:
```

### `Makefile` - Common Commands

```makefile
.PHONY: help build up down test migrate seed

help:
	@echo "Available commands:"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

build:  ## Build Docker images
	docker compose build

up:  ## Start services
	docker compose up -d

down:  ## Stop services
	docker compose down

test:  ## Run tests
	docker compose run --rm app pytest -q

migrate:  ## Apply migrations
	docker compose exec app alembic upgrade head

seed:  ## Generate demo data
	docker compose exec app python -m cashpilot.scripts.seed
```

## Naming Conventions

### Files

**Python Modules**: `snake_case.py`
- ✅ `cash_session.py`
- ✅ `user_business.py`
- ❌ `CashSession.py`
- ❌ `cash-session.py`

**Templates**: `snake_case.html`
- ✅ `session_detail.html`
- ✅ `create_session.html`
- ❌ `sessionDetail.html`
- ❌ `session-detail.html`

**CSS/JS**: `kebab-case.js`, `kebab-case.css`
- ✅ `currency-formatter.js`
- ✅ `main.css`
- ❌ `currencyFormatter.js`
- ❌ `currency_formatter.js`

### Code

**Classes**: `PascalCase`
```python
class CashSession(Base):
    ...

class UserRole(Enum):
    ...
```

**Functions**: `snake_case`
```python
def create_session(...):
    ...

async def get_current_user(...):
    ...
```

**Constants**: `UPPER_SNAKE_CASE`
```python
DATABASE_URL = "..."
SESSION_SECRET_KEY = "..."
CACHE_TTL = 3600
```

**Private**: prefix with `_`
```python
def _configure_middleware(...):  # Internal helper
    ...

_cache = {}  # Module-level private
```

### Database

**Tables**: `snake_case` (plural)
- ✅ `users`
- ✅ `cash_sessions`
- ✅ `user_businesses` (junction table)
- ❌ `Users`
- ❌ `CashSession`

**Columns**: `snake_case`
- ✅ `session_number`
- ✅ `created_at`
- ❌ `sessionNumber`
- ❌ `CreatedAt`

**Indexes**: `ix_<table>_<column>`
- ✅ `ix_users_email`
- ✅ `ix_cash_sessions_business_id`

**Foreign Keys**: `fk_<table>_<column>_<ref_table>`
- ✅ `fk_cash_sessions_business_id_businesses`

## File Size Guidelines

**Keep files focused and maintainable**:

**Small** (< 200 lines):
- Utilities (`utils/*.py`)
- Simple models (`models/enums.py`)
- Middleware (`middleware/*.py`)

**Medium** (200-500 lines):
- Most routers (`api/routes/*.py`)
- Complex models (`models/cash_session.py`)
- Test files (`tests/test_*.py`)

**Large** (500-1000 lines):
- Main application file (`main.py`)
- Complex routers with many endpoints (`api/admin.py`)
- Comprehensive test suites

**Split if > 1000 lines**:
- Break into logical modules
- Example: `api/cash_session.py` → `api/cash_session/` directory with `create.py`, `read.py`, `update.py`, `delete.py`

## Import Organization

**Standard order**:
```python
# 1. Standard library
import json
from datetime import datetime
from uuid import UUID

# 2. Third-party packages
from fastapi import APIRouter, Depends
from sqlalchemy import select
from pydantic import BaseModel

# 3. Local imports (absolute)
from cashpilot.core.db import get_db
from cashpilot.models import CashSession, User
from cashpilot.api.auth import get_current_user
```

**Tools enforce this**:
- `isort`: Automatic import sorting
- `ruff`: Linting and import checking

## Next Steps

- **Database Schema**: Chapter 6 details all models
- **API Endpoints**: Chapter 7 documents all routes
- **Business Logic**: Chapter 8 explains calculations
- **Testing**: Chapter 13 covers test organization

---

**Last Updated**: 2026-01-08  
**Total Files**: ~100 Python files, 20 templates, 10 tests  
**Lines of Code**: ~15,000 (excluding comments, tests)
