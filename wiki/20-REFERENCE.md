# Chapter 20: Reference

Quick reference guide for CashPilot with command cheat sheets, environment variables, API endpoints, database models, testing commands, deployment checklist, and glossary.

## Make Commands Cheat Sheet

### Core Commands

| Command | Description |
|---------|-------------|
| `make run` | Start dev environment (detached) |
| `make logs` | View application logs (live) |
| `make sh` | Open bash shell in app container |
| `make down` | Stop all services |
| `make reload` | Force manual reload |

### Code Quality

| Command | Description |
|---------|-------------|
| `make fmt` | Format code (black, isort, ruff) |
| `make lint` | Check code quality (no changes) |
| `make audit` | Run security audit (pip-audit) |

### Testing

| Command | Description |
|---------|-------------|
| `make test` | Run all tests |
| `pytest -v` | Verbose test output |
| `pytest -s` | Show print statements |
| `pytest tests/test_file.py` | Run specific file |
| `pytest tests/test_file.py::test_func` | Run specific test |

### Database

| Command | Description |
|---------|-------------|
| `make migrate` | Apply pending migrations |
| `make migration` | Create new migration (autogenerate) |
| `make migrate-down` | Rollback one migration |
| `make migrate-current` | Show current version |
| `make check-db` | List tables and version |
| `make db-reset` | Drop volume, recreate, migrate |

### Data Management

| Command | Description |
|---------|-------------|
| `make seed` | Populate demo data |
| `make seed-reset` | Drop all data and re-seed |
| `make createuser` | Interactive user creation |
| `make list-users` | List all users |

### Build & Rebuild

| Command | Description |
|---------|-------------|
| `make rebuild` | Clean rebuild (no cache) |
| `make rebuild-quick` | Quick rebuild (with cache) |
| `make build-css` | Compile Tailwind CSS |
| `make watch-css` | Watch CSS for changes |

### Git Hooks

| Command | Description |
|---------|-------------|
| `make hook-install` | Install pre-commit hooks |
| `make fix-perms` | Fix file permissions |
| `make fix-line-endings` | Fix CRLF → LF |

### i18n (Internationalization)

| Command | Description |
|---------|-------------|
| `make i18n-extract` | Extract translatable strings |
| `make i18n-compile` | Compile translations |
| `make i18n-update` | Update Spanish translations |

## Environment Variables Reference

### Required Variables

| Variable | Example | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgresql+asyncpg://...` | PostgreSQL connection string |
| `SESSION_SECRET_KEY` | `x8Y2mK9pQ4vN7wL...` | Secret for signed session cookies (32+ chars) |
| `ENVIRONMENT` | `production` | Environment mode (development/production) |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DEBUG` | `false` | Enable debug mode (never in production!) |
| `LOG_LEVEL` | `INFO` | Logging verbosity (DEBUG, INFO, WARNING, ERROR) |
| `HOST` | `0.0.0.0` | Server bind host |
| `PORT` | `8000` | Server port |
| `SENTRY_DSN` | - | Sentry error tracking DSN |
| `RAILWAY_STATIC_URL` | - | Base URL for static files (Railway) |
| `ROOT_PATH` | `/` | Path prefix for reverse proxies |

### Database Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | `cashpilot` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `dev_password_change_in_prod` | PostgreSQL password |
| `POSTGRES_DB` | `cashpilot_dev` | PostgreSQL database name |

### Development Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `UVICORN_RELOAD` | `true` | Enable auto-reload |
| `PYTHONPATH` | `/app/src` | Python module search path |
| `WATCHFILES_FORCE_POLLING` | `true` | Enable file polling for Docker |
| `PYTHONDONTWRITEBYTECODE` | `1` | Don't create `.pyc` files |

## API Endpoints Quick Reference

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/login` | Login page |
| `POST` | `/login` | Authenticate user |
| `POST` | `/logout` | Logout user |

### Dashboard

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Dashboard (session list) |
| `GET` | `/health` | Health check endpoint |

### Cash Sessions

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/sessions/new` | New session form |
| `POST` | `/sessions` | Create session |
| `GET` | `/sessions/{id}` | Session detail |
| `GET` | `/sessions/{id}/edit` | Edit session form |
| `POST` | `/sessions/{id}/edit` | Update session |
| `POST` | `/sessions/{id}/close` | Close session |
| `POST` | `/sessions/{id}/reopen` | Reopen session |
| `POST` | `/sessions/{id}/flag` | Flag session |

### Businesses (Admin Only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/admin/businesses` | Business list |
| `GET` | `/admin/businesses/new` | New business form |
| `POST` | `/admin/businesses/new` | Create business |
| `GET` | `/admin/businesses/{id}/edit` | Edit business form |
| `POST` | `/admin/businesses/{id}/edit` | Update business |
| `POST` | `/admin/businesses/{id}/delete` | Delete business (soft) |

### Users (Admin Only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/admin/users` | User list |
| `GET` | `/admin/users/new` | New user form |
| `POST` | `/admin/users/new` | Create user |
| `GET` | `/admin/users/{id}/edit` | Edit user form |
| `POST` | `/admin/users/{id}/edit` | Update user |
| `POST` | `/admin/users/{id}/delete` | Delete user (soft) |

### Reports (Admin Only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/reports/daily-revenue` | Daily revenue summary |
| `GET` | `/reports/weekly-trend` | Weekly revenue trend |
| `GET` | `/reports/business-stats` | Business statistics |

## Database Models Quick Reference

### Core Tables

| Model | Table | Description |
|-------|-------|-------------|
| `User` | `users` | System users (Admin/Cashier) |
| `Business` | `businesses` | Pharmacy locations |
| `CashSession` | `cash_sessions` | Cash register sessions |
| `ExpenseItem` | `expense_items` | Session expenses |
| `TransferItem` | `transfer_items` | Cash transfers |
| `AuditLog` | `audit_logs` | Audit trail |

### Key Relationships

```
User (1) ─────── (N) CashSession [created_by]
User (1) ─────── (N) CashSession [cashier]
Business (1) ─── (N) CashSession
CashSession (1) ─ (N) ExpenseItem
CashSession (1) ─ (N) TransferItem
```

### Common Queries

**Fetch User by Email:**
```python
result = await db.execute(
    select(User).where(User.email == email)
)
user = result.scalar_one_or_none()
```

**Fetch Active Businesses:**
```python
result = await db.execute(
    select(Business).where(Business.is_active == True)
)
businesses = result.scalars().all()
```

**Fetch Session with Relations:**
```python
result = await db.execute(
    select(CashSession)
    .options(selectinload(CashSession.business))
    .options(selectinload(CashSession.cashier))
    .where(CashSession.id == session_id)
)
session = result.scalar_one_or_none()
```

## Testing Commands Reference

### Basic Testing

```bash
# Run all tests
make test

# Verbose output
docker compose run --rm app pytest -v

# With coverage
docker compose run --rm app pytest --cov=cashpilot --cov-report=term-missing

# Generate HTML coverage report
docker compose run --rm app pytest --cov=cashpilot --cov-report=html
# View: htmlcov/index.html
```

### Selective Testing

```bash
# Run specific file
docker compose run --rm app pytest tests/test_cash_session.py

# Run specific class
docker compose run --rm app pytest tests/test_rbac.py::TestBusinessManagementAccess

# Run specific test
docker compose run --rm app pytest tests/test_rbac.py::TestBusinessManagementAccess::test_admin_can_access_business_list

# Run tests matching pattern
docker compose run --rm app pytest -k "test_admin"
```

### Debugging Tests

```bash
# Show print statements
docker compose run --rm app pytest -s

# Stop on first failure
docker compose run --rm app pytest -x

# Show local variables on failure
docker compose run --rm app pytest -l

# Verbose + show print + stop on first failure
docker compose run --rm app pytest -vsx
```

### Test Fixtures

| Fixture | Type | Description |
|---------|------|-------------|
| `db_session` | `AsyncSession` | Fresh database session |
| `client` | `AsyncClient` | Authenticated cashier client |
| `admin_client` | `AsyncClient` | Authenticated admin client |
| `unauthenticated_client` | `AsyncClient` | No auth client |
| `test_user` | `User` | Test user (cashier) |

## Deployment Checklist

### Pre-Deploy

- [ ] All tests passing: `make test`
- [ ] Linting clean: `make lint`
- [ ] Security audit passed: `make audit`
- [ ] Database backup created: `./scripts/backup_production.sh`
- [ ] Migrations reviewed: `alembic history`
- [ ] Environment variables verified in Railway dashboard
- [ ] PR approved and merged to `main`

### Post-Deploy

- [ ] Health check returns 200: `curl https://cash-pilot-production.up.railway.app/health`
- [ ] Application loads: Visit production URL
- [ ] Login works: Test with admin credentials
- [ ] Critical features tested:
  - [ ] Dashboard loads
  - [ ] Create cash session
  - [ ] Close cash session
  - [ ] View businesses
  - [ ] Generate reports
- [ ] No errors in Railway logs: Check last 10 minutes
- [ ] Database migrations applied: Check `alembic_version` table

### Rollback Plan

If deployment fails:

1. **Restore database** (if migrations failed):
   ```bash
   ./scripts/restore_production.sh backups/cashpilot_YYYYMMDD_HHMMSS.sql.gz
   ```

2. **Rollback deployment**:
   - Railway Dashboard → Deployments → Select previous successful deploy → "Redeploy"

3. **Verify health check**:
   ```bash
   curl https://cash-pilot-production.up.railway.app/health
   ```

## Railway CLI Reference

### Setup

```bash
# Install
npm i -g @railway/cli

# Login
railway login

# Link project
railway link
```

### Common Commands

```bash
# View logs
railway logs

# Follow logs (like tail -f)
railway logs --follow

# List environment variables
railway variables

# Deploy manually
railway up

# Open dashboard
railway open

# Check service status
railway status
```

## Docker Commands Reference

### Service Management

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# Restart service
docker compose restart app

# View running services
docker compose ps

# Stop and remove volumes (⚠️ destroys data)
docker compose down -v
```

### Logs

```bash
# View logs
docker compose logs app

# Follow logs
docker compose logs -f app

# Last 100 lines
docker compose logs --tail=100 app
```

### Shell Access

```bash
# App container
docker compose exec app bash

# Database container
docker compose exec db psql -U cashpilot -d cashpilot_dev
```

### Build

```bash
# Rebuild containers
docker compose build

# Rebuild without cache
docker compose build --no-cache

# Pull latest base images
docker compose pull
```

## Glossary

### Business Terms

| Term | Definition |
|------|------------|
| **Business** | A pharmacy location (e.g., "Farmacia Central") |
| **Cash Session** | A cashier's shift with cash reconciliation |
| **Cashier** | User role that operates cash registers |
| **Admin** | User role with full system access |
| **Reconciliation** | Comparing expected vs actual cash |
| **Discrepancy** | Difference between expected and actual cash |
| **Shortage** | Cash discrepancy where actual < expected |
| **Surplus** | Cash discrepancy where actual > expected |
| **Envelope** | Cash deposits removed from register |

### Technical Terms

| Term | Definition |
|------|------------|
| **Async** | Asynchronous programming pattern |
| **SQLAlchemy** | Python ORM (Object-Relational Mapper) |
| **Alembic** | Database migration tool |
| **FastAPI** | Modern Python web framework |
| **Pytest** | Python testing framework |
| **Docker Compose** | Multi-container Docker orchestration |
| **Railway** | Platform-as-a-Service (PaaS) hosting |
| **RBAC** | Role-Based Access Control |
| **Soft Delete** | Mark as deleted without removing from DB |
| **UUID** | Universally Unique Identifier |
| **ORM** | Object-Relational Mapping |
| **Migration** | Database schema change |
| **Fixture** | Test setup/teardown helper |
| **Factory** | Test data generator pattern |
| **Middleware** | Request/response processing layer |

### Paraguay-Specific Terms

| Term | Definition |
|------|------------|
| **Guaraní (PYG)** | Paraguay currency |
| **UTC-3** | Paraguay timezone offset |
| **Asunción** | Capital city of Paraguay |
| **PY** | Paraguay country code |

### Database Terms

| Term | Definition |
|------|------------|
| **TIMESTAMPTZ** | PostgreSQL timezone-aware timestamp |
| **Foreign Key** | Column referencing another table |
| **Index** | Database optimization structure |
| **Transaction** | Atomic group of database operations |
| **Session** | Database connection context |
| **Commit** | Persist changes to database |
| **Rollback** | Undo uncommitted changes |
| **N+1 Query** | Performance anti-pattern (N additional queries) |

### Testing Terms

| Term | Definition |
|------|------------|
| **Unit Test** | Test individual function/class |
| **Integration Test** | Test multiple components together |
| **Fixture** | Test setup/teardown helper |
| **Mock** | Fake object for testing |
| **Coverage** | Percentage of code tested |
| **Assertion** | Test verification statement |
| **Idempotent** | Safe to run multiple times |

## Keyboard Shortcuts

### Docker Compose

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Stop logs (exit tail) |
| `Ctrl+D` | Exit shell (exit bash/psql) |

### PyCharm

| Shortcut | Action |
|----------|--------|
| `Ctrl+/` | Toggle line comment |
| `Ctrl+Shift+F` | Find in files |
| `Ctrl+B` | Go to definition |
| `Alt+Enter` | Quick fix |

### Browser DevTools

| Shortcut | Action |
|----------|--------|
| `F12` | Open DevTools |
| `Ctrl+Shift+R` | Hard refresh (clear cache) |
| `Ctrl+Shift+C` | Inspect element |

## File Locations Reference

### Source Code

| Path | Description |
|------|-------------|
| `src/cashpilot/` | Application source code |
| `src/cashpilot/models/` | Database models |
| `src/cashpilot/api/` | API endpoints |
| `src/cashpilot/core/` | Core utilities |
| `src/cashpilot/scripts/` | Utility scripts |

### Configuration

| Path | Description |
|------|-------------|
| `.env` | Environment variables (gitignored) |
| `docker-compose.yml` | Docker services config |
| `Dockerfile` | Docker image definition |
| `pyproject.toml` | Python dependencies |
| `railway.json` | Railway deployment config |

### Testing

| Path | Description |
|------|-------------|
| `tests/` | All test files |
| `tests/conftest.py` | Test configuration |
| `tests/factories.py` | Test data factories |

### Static Files

| Path | Description |
|------|-------------|
| `static/css/` | CSS files |
| `static/js/` | JavaScript files |
| `static/images/` | Image assets |

### Documentation

| Path | Description |
|------|-------------|
| `docs/` | All documentation |
| `README.md` | Project overview |
| `CONTRIBUTING.md` | Contribution guide |
| `SECURITY.md` | Security policy |

## Quick Links

### Documentation

- [README.md](../README.md) - Project overview
- [Chapter 1: Overview](01-OVERVIEW.md) - Introduction
- [Chapter 2: Quick Start](02-QUICK-START.md) - Get started in 5 minutes
- [Chapter 13: Testing](13-TESTING.md) - Testing guide
- [Chapter 14: Development](14-DEVELOPMENT.md) - Dev environment
- [Chapter 15: Deployment](15-DEPLOYMENT.md) - Railway deployment

### External Resources

- [FastAPI Docs](https://fastapi.tiangolo.com)
- [SQLAlchemy Docs](https://docs.sqlalchemy.org)
- [Pytest Docs](https://docs.pytest.org)
- [Railway Docs](https://docs.railway.app)
- [Docker Docs](https://docs.docker.com)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
