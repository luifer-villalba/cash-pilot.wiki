# Chapter 2: Quick Start

Get CashPilot running locally in 5 minutes.

## Prerequisites

### Required
- **Docker Desktop**: Version 20.10+ ([Download](https://www.docker.com/products/docker-desktop))
- **Git**: For cloning repository
- **8 GB RAM**: Minimum recommended
- **2 GB Disk Space**: For containers and database

### Optional
- **Make**: For convenient commands (included in macOS/Linux, Windows users can use WSL2)
- **PostgreSQL Client**: For direct database access (pgAdmin, DBeaver, psql)

## Installation Steps

### 1. Clone Repository

```bash
git clone https://github.com/luifer-villalba/cash-pilot.git
cd cash-pilot
```

### 2. Environment Configuration

Create `.env` file from example:

```bash
cp .env.example .env
```

**Minimal Configuration** (defaults work for local development):
```bash
# Database (Docker handles these automatically)
POSTGRES_USER=cashpilot
POSTGRES_PASSWORD=dev_password_change_in_prod
POSTGRES_DB=cashpilot_dev
DATABASE_URL=postgresql+asyncpg://cashpilot:dev_password_change_in_prod@db:5432/cashpilot_dev

# Session Security (generate with: openssl rand -hex 32)
SESSION_SECRET_KEY=your-secret-key-here-change-in-production

# Optional: Sentry error tracking (leave empty for local dev)
SENTRY_DSN=
```

### 3. Build and Start

Using Make (recommended):
```bash
make build        # Build Docker images
make up           # Start services (db + app)
make migrate      # Run database migrations
make seed         # Create demo data
```

Without Make:
```bash
docker compose build
docker compose up -d
docker compose exec app alembic upgrade head
docker compose exec app python -m cashpilot.scripts.seed
```

### 4. Access Application

**Dashboard**: http://localhost:8000  
**API Docs**: http://localhost:8000/docs  
**Health Check**: http://localhost:8000/health

### 5. Login with Demo Data

Seed script creates 3 businesses and 87 sample sessions:

**Admin Account**:
- Email: `admin@example.com`
- Password: `password123`
- Access: All businesses, user management, full admin panel

**Cashier Accounts**:
- Email: `cashier1@business1.com` / Password: `password123` (assigned to Business 1)
- Email: `cashier2@business2.com` / Password: `password123` (assigned to Business 2)
- Email: `cashier3@business3.com` / Password: `password123` (assigned to Business 3)

## Verify Installation

### Check Services

```bash
make status        # Check running containers
make logs          # View application logs
```

Expected output:
```
NAME                IMAGE               STATUS
cashpilot-app-1     cashpilot-app       Up 2 minutes
cashpilot-db-1      postgres:16-alpine  Up 2 minutes
```

### Test API Health

```bash
curl http://localhost:8000/health
```

Expected response:
```json
{
  "status": "healthy",
  "timestamp": "2025-01-07T12:00:00Z",
  "database": "connected",
  "version": "1.0.0"
}
```

### Check Database Tables

```bash
make check-db
```

Expected tables:
- users
- businesses
- user_businesses (junction table)
- cash_sessions
- cash_session_audit_logs
- daily_reconciliations
- daily_reconciliation_audit_logs
- expense_items
- transfer_items
- alembic_version

### Run Tests

```bash
make test
```

Expected: **167+ passing tests** in ~30 seconds

## Common Commands

### Development Workflow

```bash
# Start/Stop Services
make up            # Start all services
make down          # Stop all services
make restart       # Restart services

# View Logs
make logs          # View all logs (follow mode)
make logs-app      # View only app logs
make logs-db       # View only database logs

# Database Operations
make migrate       # Apply pending migrations
make migration     # Create new migration (will prompt for name)
make check-db      # List tables and current migration version
make db-reset      # Reset database (drops all data)

# Testing
make test          # Run all tests
make test-cov      # Run tests with coverage report

# Code Quality
make lint          # Run ruff linter
make format        # Format with black and isort
make check         # Run all quality checks

# User Management
make create-user   # Interactive user creation
make list-users    # List all users

# Data Management
make seed          # Create demo data (3 businesses, 87 sessions)
make seed-reset    # Drop all data and re-seed

# Development
make shell         # Open bash shell in app container
make psql          # Open PostgreSQL shell
make watch         # Enable hot reload with Compose Watch
```

### Docker Compose Watch (Hot Reload)

Enable automatic reload on code changes:

```bash
make dev-watch     # Start with hot reload enabled
```

Changes to `.py` files automatically restart the app. No manual restarts needed.

## Explore the Application

### Dashboard (Main Page)

Navigate to http://localhost:8000 after logging in:

- View all cash sessions (paginated, 10 per page)
- Filter by date range, cashier, business, status
- Quick stats: Total sessions, closed count, pending count
- Create new session button (top-right)

### Create a Cash Session

1. Click **"New Session"** button
2. Select business location
3. Enter initial cash amount (e.g., 1000000)
4. Optional: Add expenses (electricity, supplies, etc.)
5. Click **"Open Session"**

### Record Payments

1. Open an active session from dashboard
2. Add payments:
   - **Final Cash**: Amount in register at end of shift
   - **Credit Card**: Total credit card sales
   - **Debit Card**: Total debit card sales
   - **Bank Transfers**: Add line items with descriptions
   - **Envelope**: Cash removed for deposit
3. Click **"Close Session"**

### Review Reconciliation

After closing:
- **Expected Cash**: Calculated from sales
- **Actual Cash**: What cashier counted
- **Difference**: Shortage (red) or Surplus (green)
- **Status**: "Perfect" (0 diff), "Needs Review" (>20K diff), or "Minor" (<20K diff)

### Admin Features

Login as `admin@example.com`:

1. **User Management** (`/admin/users-page`):
   - View all users
   - Toggle active/inactive status
   - Reset passwords (manual or auto-generate)
   - Assign cashiers to businesses

2. **Business Management** (`/businesses`):
   - Create new locations
   - Edit existing businesses
   - View assigned users
   - Archive locations

3. **Audit Logs** (visible in session details):
   - See all changes to sessions
   - Track who, what, when, why
   - Review edit history

## Troubleshooting

### Port Already in Use

If port 8000 is busy:

1. Stop conflicting service: `lsof -ti:8000 | xargs kill -9`
2. Or change port in `docker-compose.yml`:
   ```yaml
   ports:
     - "8001:8000"  # Change 8000 to 8001
   ```

### Database Connection Failed

```bash
# Check if database is running
docker compose ps

# Restart database
docker compose restart db

# Wait 10 seconds for startup
sleep 10

# Check logs
docker compose logs db
```

### Migrations Not Applied

```bash
# Check current migration version
make migrate-current

# Apply all pending migrations
make migrate

# If migrations fail, reset database
make db-reset
```

### Tests Failing

```bash
# Ensure test database exists
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "CREATE DATABASE cashpilot_test;"

# Run tests with verbose output
docker compose run --rm app bash -lc "pytest -v"

# Run specific test file
docker compose run --rm app bash -lc "pytest tests/test_auth.py -v"
```

### Hot Reload Not Working

Ensure `WATCHFILES_FORCE_POLLING=true` is set in Dockerfile:

```dockerfile
ENV WATCHFILES_FORCE_POLLING=true
```

Then rebuild:
```bash
make rebuild
```

### CSS Not Compiling

```bash
# Rebuild with no cache to regenerate CSS
docker compose build --no-cache app

# Verify static files
docker compose exec app ls -la /app/static/css/
```

## Development Tips

### Fast Iteration Cycle

1. Start with `make dev-watch` for hot reload
2. Make code changes in `src/cashpilot/`
3. App restarts automatically (~2-3 seconds)
4. Refresh browser to see changes

### Database Schema Changes

1. Modify model in `src/cashpilot/models/`
2. Create migration: `make migration`
3. Review generated migration in `alembic/versions/`
4. Apply migration: `make migrate`
5. Verify with: `make check-db`

### Adding New Routes

1. Create router in `src/cashpilot/api/routes/`
2. Register in `src/cashpilot/main.py` `_register_routers()`
3. Add templates in `templates/`
4. Add tests in `tests/`

### Testing Workflow

```bash
# Run single test
docker compose run --rm app bash -lc "pytest tests/test_auth.py::test_login_success -v"

# Run with print statements visible
docker compose run --rm app bash -lc "pytest tests/test_auth.py -s"

# Run with coverage
docker compose run --rm app bash -lc "pytest --cov=cashpilot --cov-report=html"
```

## Production Deployment

See **Chapter 15: Deployment** for full Railway deployment guide.

Quick production checklist:
- [ ] Change `SESSION_SECRET_KEY` to secure random value
- [ ] Set `DATABASE_URL` to production PostgreSQL
- [ ] Configure `SENTRY_DSN` for error tracking (optional)
- [ ] Run migrations: `alembic upgrade head`
- [ ] Create admin user: `python -m cashpilot.scripts.create_user`
- [ ] Test health endpoint: `/health`

## Next Steps

- **Understand Core Concepts**: Read Chapter 3 (Core Concepts)
- **Learn Architecture**: See Chapter 4 (Architecture)
- **Explore API**: Check Chapter 7 (API Reference)
- **Write Tests**: Review Chapter 13 (Testing)
- **Deploy to Production**: Follow Chapter 15 (Deployment)

## Getting Help

- **Documentation**: Check relevant chapter in `/docs`
- **Error Logs**: `make logs` to view detailed errors
- **Database Issues**: `make check-db` to verify schema
- **Test Failures**: `docker compose run --rm app bash -lc "pytest -v"` for verbose output
- **GitHub Issues**: Report problems in repository (private)

---

**Last Updated**: 2025-01-07  
**Estimated Setup Time**: 5 minutes  
**Difficulty**: Beginner-friendly
