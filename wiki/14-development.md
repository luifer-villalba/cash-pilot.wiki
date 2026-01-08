# Chapter 14: Development

Complete guide to CashPilot's development environment with Docker Compose, Makefile commands, hot reload configuration, database migrations, pre-commit hooks, and PyCharm setup.

## Overview

CashPilot uses a **Docker-first** development workflow:

- **Docker Compose**: Orchestrates FastAPI app + PostgreSQL database
- **Makefile**: Provides convenient commands (`make run`, `make test`, `make lint`)
- **Hot Reload**: Auto-reloads on code changes (watchfiles + Docker Compose watch)
- **Pre-commit Hooks**: Runs linters before each commit
- **Alembic**: Manages database schema migrations
- **WSL2**: Recommended for Windows developers

## Quick Start

```bash
# 1. Clone repository
git clone https://github.com/luifer-villalba/cash-pilot.git
cd cash-pilot

# 2. Create environment file
cp .env.example .env

# 3. Start development environment
make run

# 4. Access application
open http://127.0.0.1:8000
```

**That's it!** Docker Compose handles PostgreSQL setup, database migrations, and app startup.

## Docker Compose Setup

### Services Configuration

```yaml
# File: docker-compose.yml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - ./:/app
    working_dir: /app
    environment:
      - PYTHONPATH=/app/src
      - WATCHFILES_FORCE_POLLING=true
      - PYTHONDONTWRITEBYTECODE=1
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
    env_file:
      - .env
    develop:
      watch:
        - action: sync
          path: .
          target: /app
          ignore:
            - .venv/
            - __pycache__/
            - .git/
            - .mypy_cache/
            - .ruff_cache/
            - node_modules/
            - dist/
            - build/
        - action: rebuild
          path: pyproject.toml
  
  db:
    image: postgres:16-alpine
    container_name: cashpilot_db
    env_file:
      - .env
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-cashpilot}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-dev_password_change_in_prod}
      POSTGRES_DB: ${POSTGRES_DB:-cashpilot_dev}
      PGDATA: /var/lib/postgresql/data/pgdata
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-cashpilot}"]
      interval: 5s
      timeout: 5s
      retries: 5
  
  css-builder:
    image: node:20-alpine
    working_dir: /app
    volumes:
      - ./:/app
    command: sh -c "npm install -g npm@11.7.0 && npm ci && npm run build:css"
    profiles:
      - tools

volumes:
  postgres_data:
```

**Key Features:**
- **Hot Reload**: `WATCHFILES_FORCE_POLLING=true` + Docker Compose `watch` mode
- **Health Checks**: App waits for database to be ready before starting
- **Volume Persistence**: PostgreSQL data persists across container restarts
- **CSS Builder**: Separate service for Tailwind CSS compilation

### Environment Variables

```env
# File: .env (copy from .env.example)
ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=INFO

POSTGRES_USER=cashpilot
POSTGRES_PASSWORD=dev_password_change_in_prod
POSTGRES_DB=cashpilot_dev
DATABASE_URL=postgresql+asyncpg://cashpilot:dev_password_change_in_prod@db:5432/cashpilot_dev

HOST=0.0.0.0
PORT=8000

SESSION_SECRET_KEY=dev-secret-key-change-in-production
UVICORN_RELOAD=true
```

**Required Variables:**
- `DATABASE_URL`: PostgreSQL connection string
- `SESSION_SECRET_KEY`: Secret for signed session cookies

**Optional Variables:**
- `SENTRY_DSN`: Error tracking (production)
- `RAILWAY_STATIC_URL`: Static file serving (Railway deployment)
- `ROOT_PATH`: For reverse proxy setups

## Makefile Commands

CashPilot includes a comprehensive Makefile with **30+ commands** for development.

### Core Commands

#### `make run` / `make dev`
Start development environment (detached mode).

```bash
make run
# Output:
# 🎨 Building CSS...
# 🚀 Starting development environment...
# ✅ Services started (detached mode)
# ➡️  Dashboard: http://127.0.0.1:8000/
# ➡️  Swagger docs: http://127.0.0.1:8000/docs
```

#### `make logs`
View live application logs.

```bash
make logs
# Tails app container logs (Ctrl+C to exit)
```

#### `make sh`
Open bash shell in app container.

```bash
make sh
# Opens interactive shell for manual commands
```

#### `make down`
Stop all services.

```bash
make down
```

### Code Quality Commands

#### `make fmt`
Format code with black, isort, and ruff.

```bash
make fmt
# Runs: black src && isort src && ruff format src && ruff check --fix --unsafe-fixes src
```

#### `make lint`
Check code quality without modifying files.

```bash
make lint
# Runs: ruff check src && black --check src && isort --check-only src
```

#### `make audit`
Run security audit (fails on any vulnerabilities).

```bash
make audit
# Runs: pip-audit --desc
```

### Testing Commands

#### `make test`
Run all tests with pytest.

```bash
make test
# Runs: pytest -q
```

**Other Testing Options:**
```bash
# Verbose output
docker compose run --rm app pytest -v

# Specific file
docker compose run --rm app pytest tests/test_cash_session.py

# With coverage
docker compose run --rm app pytest --cov=cashpilot --cov-report=term-missing
```

### Database Commands

#### `make migrate`
Apply all pending migrations.

```bash
make migrate
# Runs: alembic upgrade head
```

#### `make migration`
Create new migration (autogenerate).

```bash
make migration
# Prompts: Migration name: add_user_table
# Creates: alembic/versions/xxx_add_user_table.py
```

#### `make migrate-down`
Rollback one migration.

```bash
make migrate-down
# Runs: alembic downgrade -1
```

#### `make migrate-current`
Show current migration version.

```bash
make migrate-current
# Output: Current revision: abc123def456
```

#### `make check-db`
List database tables and migration version.

```bash
make check-db
# Output:
# 📋 Listing tables...
#   public | businesses
#   public | cash_sessions
#   public | users
#   public | alembic_version
```

#### `make db-reset`
Drop database volume, recreate, and apply migrations.

```bash
make db-reset
# ⚠️ WARNING: Destroys all data!
# Use for clean slate during development
```

### Data Seeding Commands

#### `make seed`
Populate database with demo data.

```bash
make seed
# Creates:
# - 5 businesses
# - 10 users (Admin + Cashiers)
# - 50+ cash sessions with realistic data
```

#### `make seed-reset`
Drop all data and re-seed.

```bash
make seed-reset
# Prompts: Are you sure? (yes/no): yes
# Truncates tables and re-seeds
```

### User Management Commands

#### `make createuser`
Interactive user creation CLI.

```bash
make createuser
# Prompts:
# Email: admin@example.com
# First Name: Admin
# Last Name: User
# Password: ********
# Role (1=Admin, 2=Cashier): 1
```

#### `make list-users`
List all users in database.

```bash
make list-users
# Output:
#  id | email | is_active | created_at
# ----+-------+-----------+------------
#  ... | admin@... | true | 2025-01-01 ...
```

### CSS Build Commands

#### `make build-css`
Compile Tailwind CSS once.

```bash
make build-css
# Runs: npx postcss ./static/css/input.css -o ./static/css/main.css
# Output: static/css/main.css
```

#### `make watch-css`
Watch CSS for changes (development).

```bash
make watch-css
# Starts CSS watcher - rebuilds on input.css changes
```

### Rebuild Commands

#### `make rebuild`
Clean rebuild (no cache).

```bash
make rebuild
# Runs: docker compose build --no-cache
# Use when Dockerfile changes
```

#### `make rebuild-quick`
Quick rebuild (with cache).

```bash
make rebuild-quick
# Runs: docker compose build
```

### Internationalization (i18n) Commands

#### `make i18n-extract`
Extract translatable strings.

```bash
make i18n-extract
# Creates: translations/messages.pot
```

#### `make i18n-compile`
Compile translations.

```bash
make i18n-compile
# Compiles: translations/es_PY/LC_MESSAGES/messages.po → messages.mo
```

#### `make i18n-update`
Update Spanish translations from extracted strings.

```bash
make i18n-update
# Updates: translations/es_PY/LC_MESSAGES/messages.po
```

## Hot Reload Configuration

CashPilot uses **two hot reload mechanisms**:

### 1. Watchfiles (File Polling)

```python
# File: docker-compose.yml
environment:
  - WATCHFILES_FORCE_POLLING=true
```

**How it works:**
- `uvicorn` uses `watchfiles` library to detect file changes
- `WATCHFILES_FORCE_POLLING=true` ensures compatibility with Docker volumes
- Reloads server automatically on Python file changes

**Watched Directories:**
- `src/cashpilot/**/*.py` (all Python files)
- `templates/**/*.html` (Jinja2 templates)

### 2. Docker Compose Watch

```yaml
# File: docker-compose.yml
develop:
  watch:
    - action: sync
      path: .
      target: /app
      ignore:
        - .venv/
        - __pycache__/
        - .git/
    - action: rebuild
      path: pyproject.toml
```

**How it works:**
- `action: sync` syncs file changes to container without rebuilding
- `action: rebuild` rebuilds image when `pyproject.toml` changes (new dependencies)
- Ignores cache directories to improve performance

**Enable with:**
```bash
make dev-watch
```

### Manual Reload Trigger

```bash
# Force manual reload
make reload
# Runs: touch /app/src/cashpilot/main.py
```

## Database Migrations

CashPilot uses **Alembic** for schema migrations.

### Creating Migrations

#### Autogenerate (Recommended)

```bash
make migration
# Prompts: Migration name: add_session_flags
# Creates: alembic/versions/abc123_add_session_flags.py
```

**Alembic detects:**
- New models
- Column additions/removals
- Index changes
- Foreign key modifications

#### Manual Migration

```bash
docker compose exec app alembic revision -m "custom_migration"
# Creates empty migration file for manual edits
```

### Migration File Example

```python
# File: alembic/versions/abc123_add_session_flags.py
"""add_session_flags

Revision ID: abc123def456
Revises: prev_revision
Create Date: 2026-01-08 10:00:00.000000
"""

from alembic import op
import sqlalchemy as sa

revision = 'abc123def456'
down_revision = 'prev_revision'
branch_labels = None
depends_on = None


def upgrade() -> None:
    """Add session flag columns."""
    op.add_column('cash_sessions', sa.Column('is_flagged', sa.Boolean(), nullable=True))
    op.add_column('cash_sessions', sa.Column('flag_reason', sa.Text(), nullable=True))


def downgrade() -> None:
    """Remove session flag columns."""
    op.drop_column('cash_sessions', 'flag_reason')
    op.drop_column('cash_sessions', 'is_flagged')
```

### Applying Migrations

```bash
# Apply all pending
make migrate

# Apply specific number
docker compose exec app alembic upgrade +2  # Apply next 2

# Apply to specific revision
docker compose exec app alembic upgrade abc123def456
```

### Rolling Back Migrations

```bash
# Rollback one migration
make migrate-down

# Rollback to specific revision
docker compose exec app alembic downgrade prev_revision

# Rollback all (dangerous!)
docker compose exec app alembic downgrade base
```

### Migration Best Practices

1. **Always backup before migrations** (see Chapter 15: Deployment)
2. **Test migrations locally first**
3. **Use reversible migrations** (implement `downgrade()`)
4. **Review autogenerated migrations** (they can be wrong)
5. **Never edit applied migrations** (create new ones instead)

## Pre-commit Hooks

CashPilot uses **pre-commit** to ensure code quality before commits.

### Setup

```bash
# Install pre-commit (one-time)
make hook-install

# Output:
# 🔧 Fixing line endings in git hooks...
# ✔ Pre-commit hook installed.
```

**What it does:**
- Configures git to run `.githooks/pre-commit` before each commit
- Fixes Windows line endings (CRLF → LF)
- Makes hooks executable

### Hook Configuration

```bash
# File: .githooks/pre-commit
#!/usr/bin/env bash
echo "🔎 Running linters..."
docker compose run --rm app bash -lc "ruff check src && black --check src && isort --check-only src" || exit 1

echo "✅ All checks passed!"
```

**Checks:**
1. **Ruff**: Fast Python linter (replaces flake8, pylint)
2. **Black**: Code formatter (consistent style)
3. **Isort**: Import sorter (PEP 8 compliance)

### Running Manually

```bash
# Run linters without committing
make lint

# Auto-fix issues
make fmt
```

### Bypassing Hooks (Emergency Only)

```bash
# Skip pre-commit checks
git commit --no-verify -m "Emergency fix"

# ⚠️ Use sparingly - CI will still fail if linting fails
```

## PyCharm Configuration

### Docker Compose Interpreter

1. **Open Project**: File → Open → `/path/to/cash-pilot`
2. **Add Interpreter**: File → Settings → Project → Python Interpreter
3. **Select Docker Compose**:
   - Configuration file: `docker-compose.yml`
   - Service: `app`
   - Python: `/usr/local/bin/python`
4. **Mark Source Root**: Right-click `src` → Mark Directory as → Sources Root

### Enable Debugging

```yaml
# File: docker-compose.yml (add for debugging)
services:
  app:
    command: python -m debugpy --listen 0.0.0.0:5678 -m uvicorn cashpilot.main:create_app --host 0.0.0.0 --port 8000 --reload
    ports:
      - "8000:8000"
      - "5678:5678"  # Debug port
```

**Debug Configuration:**
- Type: Python Remote Debug
- Host: `localhost`
- Port: `5678`

### Run Configurations

#### Run Tests (PyCharm)
- **Target**: Custom
- **Script**: `pytest`
- **Working directory**: `/app`
- **Python interpreter**: Docker Compose (app)

#### Run Server (PyCharm)
- **Target**: Module
- **Module name**: `cashpilot.main`
- **Python interpreter**: Docker Compose (app)

## WSL2 Setup (Windows)

### Install WSL2

```powershell
# Windows PowerShell (Admin)
wsl --install
wsl --set-default-version 2
```

### Install Ubuntu

```powershell
wsl --install -d Ubuntu-24.04
```

### Configure Docker Desktop

1. **Open Docker Desktop** → Settings → Resources → WSL Integration
2. **Enable** "Ubuntu-24.04"
3. **Restart** Docker Desktop

### Clone Project in WSL

```bash
# Inside WSL terminal
cd ~
git clone https://github.com/luifer-villalba/cash-pilot.git
cd cash-pilot
```

### Development in WSL

```bash
# All commands work the same
make run
make test
make lint
```

**Benefits:**
- Native Linux performance
- Fast file I/O (no cross-filesystem overhead)
- Better Docker volume performance

## Development Workflow

### Daily Workflow

```bash
# 1. Start day
git pull origin main
make run

# 2. Create feature branch
git checkout -b feature/session-flags

# 3. Make changes
# Edit: src/cashpilot/models/cash_session.py
# Hot reload happens automatically!

# 4. Test changes
make test

# 5. Format code
make fmt

# 6. Commit (pre-commit runs automatically)
git add .
git commit -m "feat: add session flagging"

# 7. Push
git push origin feature/session-flags
```

### Common Tasks

#### Add New Dependency

```bash
# 1. Add to pyproject.toml
[tool.poetry.dependencies]
requests = "^2.31.0"

# 2. Rebuild container
make rebuild-quick

# 3. Verify installation
make sh
>>> import requests
```

#### Create New Model

```bash
# 1. Add model: src/cashpilot/models/report.py
# 2. Create migration
make migration
# Name: add_report_model

# 3. Apply migration
make migrate

# 4. Verify
make check-db
```

#### Debug Database Issue

```bash
# Check database status
make check-db

# Open psql shell
docker compose exec db psql -U cashpilot -d cashpilot_dev

# List tables
\dt

# Query data
SELECT * FROM cash_sessions ORDER BY created_at DESC LIMIT 5;

# Exit
\q
```

## Troubleshooting

### Port Already in Use

**Problem:** `Error starting userland proxy: bind for 0.0.0.0:8000: address already in use`

**Solution:**
```bash
# Find process using port 8000
lsof -i :8000

# Kill process
kill -9 <PID>

# Or use different port
# Edit docker-compose.yml: "8001:8000"
```

### Database Connection Refused

**Problem:** `asyncpg.OperationalError: could not connect to server`

**Solution:**
```bash
# Check database is running
docker compose ps

# Restart database
docker compose restart db

# Check database logs
docker compose logs db

# Ensure health check passes
docker compose exec db pg_isready -U cashpilot
```

### Hot Reload Not Working

**Problem:** Code changes don't trigger reload

**Solution:**
```bash
# 1. Verify WATCHFILES_FORCE_POLLING is set
docker compose exec app env | grep WATCHFILES

# 2. Try manual reload
make reload

# 3. Restart app service
docker compose restart app

# 4. Check file is being watched
# Only src/**/*.py and templates/**/*.html trigger reload
```

### Permission Issues (WSL)

**Problem:** `Permission denied` when running `make` commands

**Solution:**
```bash
# Fix file permissions
make fix-perms

# Fix line endings
make fix-line-endings

# Make hooks executable
chmod +x .githooks/pre-commit
```

### Migration Conflicts

**Problem:** `alembic.util.exc.CommandError: Multiple heads exist`

**Solution:**
```bash
# List heads
docker compose exec app alembic heads

# Merge heads
docker compose exec app alembic merge heads -m "merge_conflict"

# Apply merge
make migrate
```

## Next Steps

- **Chapter 13: Testing** - Pytest-asyncio, fixtures, factory patterns
- **Chapter 15: Deployment** - Railway setup, environment variables, backups
- **Chapter 16: Utilities** - Structured logging, error handling, timezone helpers

---

**Last Updated**: 2026-01-08  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
