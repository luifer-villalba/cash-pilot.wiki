# Chapter 15: Deployment

Complete guide to deploying CashPilot on Railway.app with auto-deploy from GitHub, PostgreSQL provisioning, environment variables, health checks, and production monitoring.

## Overview

CashPilot is deployed on **Railway.app** with:

- **Auto-deploy**: Push to `main` branch → automatic deployment
- **PostgreSQL**: Managed database with automatic backups (Pro plan)
- **Health Checks**: `/health` endpoint for monitoring
- **Structured Logs**: JSON logs with request ID correlation
- **Zero-downtime Deploys**: Rolling deployments

**Production URL**: `https://cash-pilot-production.up.railway.app`

## Railway Setup

### Prerequisites

1. **GitHub Account**: For repository access
2. **Railway Account**: Sign up at [railway.app](https://railway.app)
3. **Railway CLI** (optional): `npm i -g @railway/cli`

### Initial Setup

#### 1. Create New Project

1. Log in to Railway dashboard
2. Click **"New Project"**
3. Select **"Deploy from GitHub repo"**
4. Choose **`luifer-villalba/cash-pilot`**
5. Railway detects `Dockerfile` and builds automatically

#### 2. Add PostgreSQL Database

1. In project dashboard, click **"New"** → **"Database"** → **"Add PostgreSQL"**
2. Railway provisions PostgreSQL 17 instance
3. Database connection variables added automatically:
   - `PGHOST`
   - `PGPORT`
   - `PGUSER`
   - `PGPASSWORD`
   - `PGDATABASE`
   - `DATABASE_URL` (full connection string)

#### 3. Configure Environment Variables

Navigate to **Service Settings** → **Variables**:

```env
# Required
DATABASE_URL=${{Postgres.DATABASE_URL}}
SESSION_SECRET_KEY=<generate-secure-random-key>
ENVIRONMENT=production

# Optional
SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx
RAILWAY_STATIC_URL=https://cash-pilot-production.up.railway.app
ROOT_PATH=/
```

**Generate `SESSION_SECRET_KEY`:**
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
# Output: x8Y2mK9pQ4vN7wL3jR6tF5aZ1bC4dE8f
```

### Railway Configuration File

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "DOCKERFILE",
    "dockerfilePath": "Dockerfile"
  },
  "deploy": {
    "startCommand": "alembic upgrade head && uvicorn cashpilot.main:create_app --factory --host 0.0.0.0 --port $PORT",
    "healthcheckPath": "/health",
    "healthcheckTimeout": 100,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

**Key Settings:**
- **`healthcheckPath`**: Railway pings `/health` to verify deployment
- **`healthcheckTimeout`**: Max 100s for startup (includes migrations)
- **`restartPolicyType`**: Auto-restart on failure
- **`startCommand`**: Runs migrations before starting server

## Environment Variables

### Required Variables

| Variable | Example | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `postgresql://...` | PostgreSQL connection string (Railway auto-injects) |
| `SESSION_SECRET_KEY` | `x8Y2mK9p...` | Secret for signed session cookies (32+ chars) |
| `ENVIRONMENT` | `production` | Enables production mode (HTTPS cookies, etc.) |

### Optional Variables

| Variable | Example | Description |
|----------|---------|-------------|
| `SENTRY_DSN` | `https://xxx@...` | Sentry error tracking DSN |
| `RAILWAY_STATIC_URL` | `https://...` | Base URL for static files |
| `ROOT_PATH` | `/` | Path prefix for reverse proxies |
| `DEBUG` | `false` | Enable debug mode (never in production!) |
| `LOG_LEVEL` | `INFO` | Logging verbosity (DEBUG, INFO, WARNING, ERROR) |

### Railway-Specific Variables

Railway automatically injects:

| Variable | Description |
|----------|-------------|
| `PORT` | Dynamic port (Railway assigns) |
| `RAILWAY_ENVIRONMENT` | Deployment environment |
| `RAILWAY_PROJECT_NAME` | Project name |
| `RAILWAY_SERVICE_NAME` | Service name |
| `Postgres.*` | Database connection details |

## Auto-Deploy Configuration

### GitHub Integration

Railway watches the `main` branch and deploys automatically:

```bash
# Local development
git checkout main
git pull origin main

# Make changes
git checkout -b feature/new-feature
# ... make changes ...
make test
git commit -m "feat: add new feature"

# Push to main (triggers deploy)
git push origin feature/new-feature
# Create PR → Merge to main
# → Railway auto-deploys
```

**Deploy Triggers:**
- Push to `main` branch
- Manual trigger from Railway dashboard
- Railway CLI: `railway up`

### Build Process

1. **Clone Repository**: Railway pulls latest `main` commit
2. **Build Docker Image**: Using `Dockerfile`
3. **Run Migrations**: `alembic upgrade head`
4. **Start Server**: `uvicorn cashpilot.main:create_app --factory`
5. **Health Check**: Railway pings `/health` until 200 OK
6. **Switch Traffic**: Rolling deployment (zero downtime)

**Build Logs:**
```
#0 building with "default" instance using docker driver
#1 [internal] load build definition from Dockerfile
#2 [internal] load .dockerignore
#3 [internal] load metadata for docker.io/library/python:3.12-slim
#4 [stage-0 1/8] FROM docker.io/library/python:3.12-slim
#5 [stage-0 2/8] WORKDIR /app
#6 [stage-0 3/8] RUN apt-get update && apt-get install -y ...
...
#12 exporting to image
#13 => => writing image sha256:abc123...
```

## Health Check Endpoint

CashPilot includes a `/health` endpoint for Railway monitoring.

### Endpoint Details

```python
# File: src/cashpilot/api/health.py
@router.get("/health")
async def health_check(db: AsyncSession = Depends(get_db)) -> JSONResponse:
    """
    Health check endpoint.
    
    Returns 200 OK if PostgreSQL connection is active, otherwise 503 Service Unavailable.
    """
    uptime = get_uptime_seconds()
    db_check = await check_database(db)
    
    overall_status = "ok" if db_check["status"] == "ok" else "degraded"
    
    response = {
        "status": overall_status,
        "uptime_seconds": uptime,
        "checks": {
            "database": db_check,
        },
    }
    
    status_code = (
        status.HTTP_200_OK 
        if db_check["status"] == "ok" 
        else status.HTTP_503_SERVICE_UNAVAILABLE
    )
    
    return JSONResponse(content=response, status_code=status_code)
```

### Response Format

**Healthy (200 OK):**
```json
{
  "status": "ok",
  "uptime_seconds": 3600,
  "checks": {
    "database": {
      "status": "ok",
      "response_time_ms": 5
    }
  }
}
```

**Unhealthy (503 Service Unavailable):**
```json
{
  "status": "degraded",
  "uptime_seconds": 3600,
  "checks": {
    "database": {
      "status": "down",
      "response_time_ms": 1000,
      "error": "OperationalError"
    }
  }
}
```

### Health Check Flow

```
Railway Deploy:
1. Start new instance
2. Run migrations
3. Start uvicorn server
4. Ping /health every 5s
5. Wait for 200 OK (max 100s)
6. Switch traffic to new instance
7. Terminate old instance
```

## Logs and Monitoring

### Structured JSON Logs

CashPilot uses **structlog** for production-ready logs:

```json
{
  "event": "GET /sessions",
  "request_id": "abc123-def456",
  "user_id": "user-uuid",
  "status_code": 200,
  "response_time_ms": 45,
  "timestamp": "2026-01-08T12:00:00.000Z",
  "level": "info"
}
```

**Log Fields:**
- **`request_id`**: Correlation ID for tracing requests
- **`user_id`**: Authenticated user (if logged in)
- **`status_code`**: HTTP status code
- **`response_time_ms`**: Request duration
- **`timestamp`**: ISO 8601 format (UTC)
- **`level`**: Log level (debug, info, warning, error, critical)

### Viewing Logs (Railway Dashboard)

1. Navigate to **Railway Dashboard** → **Your Service**
2. Click **"Logs"** tab
3. Use search/filter to find specific logs

**Example Queries:**
- `level:error` - Show only errors
- `request_id:abc123` - Trace specific request
- `GET /sessions` - Show session endpoint logs

### Viewing Logs (Railway CLI)

```bash
# Install CLI
npm i -g @railway/cli

# Login
railway login

# Link project
railway link

# Stream logs
railway logs

# Filter by service
railway logs --service=cash-pilot-production

# Follow logs (like tail -f)
railway logs --follow
```

### Request Tracing

Every request includes a `X-Request-ID` header for correlation:

```bash
# Make request with custom ID
curl -H "X-Request-ID: test-123" https://cash-pilot-production.up.railway.app/health

# Search logs for this request
railway logs | grep "test-123"
```

**Output:**
```json
{"event": "health_check", "request_id": "test-123", "status": "ok", ...}
```

## Database Backups

Railway **Pro plan** includes automatic backups. Hobby plan requires manual backups.

### Backup Scripts

CashPilot includes backup/restore scripts in `scripts/`:

```bash
# Backup production database
./scripts/backup_production.sh

# Restore to local
./scripts/restore_to_local.sh backups/cashpilot_20250107_120000.sql.gz

# Restore to production (emergency)
./scripts/restore_production.sh backups/cashpilot_20250107_120000.sql.gz
```

**See Chapter 17: Scripts** for detailed backup guide.

### Backup Schedule

| When | Frequency | Command |
|------|-----------|---------|
| **Weekly** | Every Sunday 10am | `./scripts/backup_production.sh` |
| **Pre-Migration** | Before `alembic upgrade` | `./scripts/backup_production.sh` |
| **Pre-Deploy** | Before merging to main | `./scripts/backup_production.sh` |

## Production Checklist

### Pre-Deploy Checklist

- [ ] All tests passing: `make test`
- [ ] Linting clean: `make lint`
- [ ] Security audit passed: `make audit`
- [ ] Database backup created: `./scripts/backup_production.sh`
- [ ] Migrations reviewed: `alembic history`
- [ ] Environment variables verified in Railway dashboard
- [ ] PR approved and merged to `main`

### Post-Deploy Verification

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

```bash
# 1. Restore database from backup (if migrations failed)
./scripts/restore_production.sh backups/cashpilot_20250107_120000.sql.gz

# 2. Rollback to previous Railway deployment
# Navigate to Railway → Deployments → Select previous successful deploy → "Redeploy"

# 3. Verify health check
curl https://cash-pilot-production.up.railway.app/health
```

## Custom Domain Configuration

Railway allows custom domains:

1. Navigate to **Service Settings** → **Domains**
2. Click **"Add Domain"**
3. Enter your domain: `cashpilot.yourdomain.com`
4. Add CNAME record in DNS provider:
   ```
   cashpilot.yourdomain.com CNAME your-service.up.railway.app
   ```
5. Wait for DNS propagation (5-30 minutes)
6. Railway provisions SSL certificate automatically

## Monitoring and Alerts

### Railway Metrics

Railway dashboard shows:

- **CPU Usage**: % CPU used by app container
- **Memory Usage**: MB of RAM used
- **Response Times**: Average response time (ms)
- **Request Rate**: Requests per second
- **Error Rate**: % of 5xx responses

### External Monitoring (Optional)

#### UptimeRobot

Free uptime monitoring:

1. Sign up at [uptimerobot.com](https://uptimerobot.com)
2. Add monitor: HTTP(S) → `https://cash-pilot-production.up.railway.app/health`
3. Set check interval: 5 minutes
4. Configure alerts: Email + SMS

#### Sentry Error Tracking

Real-time error tracking:

1. Sign up at [sentry.io](https://sentry.io)
2. Create new project: Python
3. Copy DSN: `https://xxx@xxx.ingest.sentry.io/xxx`
4. Add to Railway environment variables: `SENTRY_DSN=...`
5. Deploy → Errors appear in Sentry dashboard

**Sentry Features:**
- Real-time error alerts
- Stack traces with source code
- User context (email, ID)
- Request context (headers, body)
- Performance monitoring

## Troubleshooting Deployments

### Build Fails

**Problem:** `ERROR: failed to solve: process "/bin/sh -c pip install poetry && poetry install --only main --no-root" did not complete successfully`

**Solution:**
```dockerfile
# Check Dockerfile syntax
docker build -t cashpilot .

# Verify pyproject.toml is valid
poetry check

# Test locally
make rebuild
```

### Health Check Timeout

**Problem:** Railway deployment fails with "Health check timeout"

**Solutions:**

1. **Increase timeout in `railway.json`**:
   ```json
   {
     "deploy": {
       "healthcheckTimeout": 200
     }
   }
   ```

2. **Check migration time**:
   ```bash
   # Migrations taking too long?
   railway logs | grep "alembic upgrade"
   ```

3. **Verify database connectivity**:
   ```bash
   # Check DATABASE_URL is set
   railway variables
   ```

### Application Crashes on Startup

**Problem:** "Application failed to start" in Railway logs

**Solution:**
```bash
# Check logs for errors
railway logs | grep "ERROR"

# Common issues:
# 1. Missing environment variables
railway variables

# 2. Database migration failed
railway logs | grep "alembic"

# 3. Port binding issue (Railway sets $PORT automatically)
# Ensure: uvicorn ... --port $PORT
```

### 502 Bad Gateway

**Problem:** Application deployed but returns 502

**Solutions:**

1. **Check health endpoint**:
   ```bash
   curl https://cash-pilot-production.up.railway.app/health
   # Should return 200 OK
   ```

2. **Verify server is binding to 0.0.0.0** (not 127.0.0.1):
   ```python
   # File: railway.json
   "startCommand": "uvicorn cashpilot.main:create_app --factory --host 0.0.0.0 --port $PORT"
   ```

3. **Check Railway service status**:
   - Railway Dashboard → Service → Status should be "Active"

### Database Connection Issues

**Problem:** `asyncpg.OperationalError: could not connect to server`

**Solutions:**

1. **Verify DATABASE_URL is set**:
   ```bash
   railway variables | grep DATABASE_URL
   ```

2. **Check PostgreSQL service is running**:
   - Railway Dashboard → PostgreSQL → Status should be "Active"

3. **Test connection locally**:
   ```bash
   # Get DATABASE_URL from Railway
   railway variables --json | jq -r '.DATABASE_URL'
   
   # Test connection
   psql "postgresql://user:pass@host:port/db"
   ```

## Performance Optimization

### Production Settings

```python
# File: src/cashpilot/main.py
if os.getenv("ENVIRONMENT") == "production":
    # Disable debug mode
    DEBUG = False
    
    # Use production gunicorn settings
    # - Multiple workers for concurrency
    # - Async worker class for high performance
    # - Proper worker timeout for long requests
```

### Database Connection Pooling

```python
# File: src/cashpilot/core/db.py
engine = create_async_engine(
    DATABASE_URL,
    echo=False,  # Disable SQL logging in production
    pool_size=20,  # Max connections to database
    max_overflow=10,  # Additional connections if pool exhausted
    pool_pre_ping=True,  # Verify connections before use
)
```

### Static File Serving

Railway serves static files automatically from `static/` directory.

**Configuration:**
```python
# File: src/cashpilot/main.py
app.mount("/static", StaticFiles(directory="static"), name="static")
```

**Best Practices:**
- Use Railway's CDN for static files (automatic)
- Compress images before deployment
- Minify CSS/JS for production

## Next Steps

- **Chapter 14: Development** - Docker setup, Makefile commands, hot reload
- **Chapter 16: Utilities** - Structured logging, error handling, timezone helpers
- **Chapter 17: Scripts** - Backup/restore scripts, seed data, user creation

---

**Last Updated**: 2026-01-08  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
