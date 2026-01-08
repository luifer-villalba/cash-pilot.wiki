# Chapter 19: Troubleshooting

Common issues and solutions for CashPilot development and deployment, including Docker problems, database errors, CORS issues, session timeouts, hot reload failures, and frequently asked questions.

## Docker Issues

### Port Already in Use

**Error:**
```
Error starting userland proxy: bind for 0.0.0.0:8000: address already in use
```

**Solution 1: Kill Process Using Port**
```bash
# Find process using port 8000
lsof -i :8000

# Output:
# COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
# python  12345 user   3u  IPv4  0t0  TCP *:8000 (LISTEN)

# Kill process
kill -9 12345
```

**Solution 2: Use Different Port**
```yaml
# File: docker-compose.yml
services:
  app:
    ports:
      - "8001:8000"  # Use port 8001 instead
```

**Solution 3: Stop All Docker Containers**
```bash
docker compose down
docker compose up -d
```

### Volume Permission Issues

**Error:**
```
PermissionError: [Errno 13] Permission denied: '/app/src/cashpilot/__pycache__'
```

**Solution:**
```bash
# Fix file permissions
make fix-perms

# Or manually
sudo chown -R $USER:$USER .
chmod -R u+w src/

# Rebuild containers
make rebuild-quick
```

### Container Keeps Restarting

**Error:**
```
cashpilot_app exited with code 1
```

**Diagnosis:**
```bash
# Check container logs
docker compose logs app

# Check database logs
docker compose logs db

# Inspect container
docker compose ps
```

**Common Causes:**
1. **Database not ready**: Wait for database health check
2. **Import error**: Check Python syntax
3. **Missing environment variable**: Verify `.env` file
4. **Port conflict**: See "Port Already in Use" above

### Hot Reload Not Working

**Error:** Code changes don't trigger reload

**Solution 1: Verify WATCHFILES_FORCE_POLLING**
```bash
# Check environment variable
docker compose exec app env | grep WATCHFILES

# Should output:
# WATCHFILES_FORCE_POLLING=true
```

**Solution 2: Manual Reload**
```bash
make reload

# Or
docker compose restart app
```

**Solution 3: Check File Is Watched**
```bash
# Only these directories trigger reload:
# - src/cashpilot/**/*.py
# - templates/**/*.html

# Static files (CSS/JS) don't trigger reload
# Run: make build-css (for CSS changes)
```

**Solution 4: Rebuild Container**
```bash
# If pyproject.toml changed
make rebuild-quick
```

## Database Issues

### Connection Refused

**Error:**
```
asyncpg.OperationalError: could not connect to server: Connection refused
```

**Solution 1: Check Database Status**
```bash
docker compose ps

# Output should show:
# NAME                COMMAND                  STATUS
# cashpilot_db        "docker-entrypoint.s…"   Up (healthy)
```

**Solution 2: Restart Database**
```bash
docker compose restart db

# Wait for health check
docker compose exec db pg_isready -U cashpilot
```

**Solution 3: Check DATABASE_URL**
```bash
# Verify .env file
cat .env | grep DATABASE_URL

# Should be:
# DATABASE_URL=postgresql+asyncpg://cashpilot:dev_password_change_in_prod@db:5432/cashpilot_dev
```

**Solution 4: Recreate Database Volume**
```bash
# ⚠️ WARNING: Destroys all data
docker compose down -v
docker compose up -d
make migrate
```

### Database Locked

**Error:**
```
psql: error: connection to server on socket failed: No such file or directory
```

**Solution:**
```bash
# Check database is running
docker compose up -d db

# Check logs
docker compose logs db

# If corrupted, recreate volume
docker compose down -v
docker compose up -d db
```

### Migration Conflicts

**Error:**
```
alembic.util.exc.CommandError: Multiple heads exist in the branch
```

**Solution:**
```bash
# List heads
docker compose exec app alembic heads

# Output:
# abc123 (head)
# def456 (head)

# Merge heads
docker compose exec app alembic merge heads -m "merge_conflict"

# Apply merge
make migrate
```

### Missing Table Error

**Error:**
```
asyncpg.exceptions.UndefinedTableError: relation "cash_sessions" does not exist
```

**Solution:**
```bash
# Run migrations
make migrate

# Or recreate database
make db-reset
```

### Foreign Key Violation

**Error:**
```
asyncpg.exceptions.ForeignKeyViolationError: insert or update on table "cash_sessions" violates foreign key constraint
```

**Cause:** Trying to reference non-existent related record

**Solution:**
```python
# Ensure related records exist before creating

# ❌ Bad: No validation
session = CashSession(business_id=invalid_uuid)  # Fails!

# ✅ Good: Validate first
business = await db.get(Business, business_id)
if not business:
    raise NotFoundError("Business", str(business_id))

session = CashSession(business_id=business.id)
```

## CORS Errors

### CORS Policy Block

**Error (Browser Console):**
```
Access to XMLHttpRequest at 'http://localhost:8000/api/sessions' from origin 'http://localhost:3000' 
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present
```

**Solution 1: Add CORS Middleware**
```python
# File: src/cashpilot/main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # Frontend URL
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Solution 2: Check Origin Configuration**
```python
# Production: Use specific origins
allow_origins=[
    "https://cash-pilot-production.up.railway.app",
    "https://yourdomain.com"
]

# Development: Allow all (not recommended for production)
allow_origins=["*"]
```

### Preflight Request Failed

**Error:**
```
OPTIONS request failed with status 403
```

**Solution:**
```python
# Ensure OPTIONS method is allowed
app.add_middleware(
    CORSMiddleware,
    allow_methods=["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    allow_headers=["*"],
)
```

## Session Issues

### Session Expired Redirect

**Error:** Users redirected to login unexpectedly

**Cause:** Session timeout exceeded (15 min for cashiers, 60 min for admins)

**Solution 1: Extend Session Timeout**
```python
# File: src/cashpilot/api/auth.py
ROLE_TIMEOUTS = {
    UserRole.ADMIN: 3600 * 2,  # 2 hours (was 1 hour)
    UserRole.CASHIER: 1800,     # 30 minutes (was 15 minutes)
}
```

**Solution 2: Implement Session Renewal**
```python
# File: src/cashpilot/middleware/session.py
@app.middleware("http")
async def session_renewal_middleware(request: Request, call_next):
    """Renew session on activity."""
    if "user_id" in request.session:
        # Update last activity
        request.session["last_activity"] = now_utc().isoformat()
    
    return await call_next(request)
```

### Session Data Not Persisting

**Error:** Session data lost between requests

**Solution 1: Check SESSION_SECRET_KEY**
```bash
# Verify .env file
cat .env | grep SESSION_SECRET_KEY

# Must be set (not empty)
SESSION_SECRET_KEY=your-secret-key-here
```

**Solution 2: Check Cookie Settings**
```python
# File: src/cashpilot/main.py
from starlette.middleware.sessions import SessionMiddleware

app.add_middleware(
    SessionMiddleware,
    secret_key=os.getenv("SESSION_SECRET_KEY"),
    same_site="lax",  # Allow cross-site requests
    https_only=False,  # Set to True in production
)
```

**Solution 3: Check Browser Cookies**
```bash
# Open browser DevTools → Application → Cookies
# Verify "session" cookie exists

# If missing: clear browser cache and cookies
```

## Static File Issues

### Static Files Not Loading

**Error (Browser Console):**
```
GET http://localhost:8000/static/css/main.css 404 (Not Found)
```

**Solution 1: Build CSS**
```bash
# CSS not compiled
make build-css

# Verify file exists
ls -la static/css/main.css
```

**Solution 2: Check Static Mount**
```python
# File: src/cashpilot/main.py
from starlette.staticfiles import StaticFiles

# Ensure static files are mounted
app.mount("/static", StaticFiles(directory="static"), name="static")
```

**Solution 3: Railway Static File Config**
```bash
# Add to Railway environment variables
RAILWAY_STATIC_URL=https://cash-pilot-production.up.railway.app
```

### CSS Changes Not Reflecting

**Error:** CSS changes not appearing in browser

**Solution 1: Rebuild CSS**
```bash
make build-css

# Or watch mode
make watch-css
```

**Solution 2: Clear Browser Cache**
```bash
# Hard refresh:
# Chrome/Firefox: Ctrl+Shift+R
# Mac: Cmd+Shift+R
```

**Solution 3: Check Tailwind Config**
```javascript
// File: tailwind.config.js
module.exports = {
  content: [
    "./templates/**/*.html",  // Ensure templates are scanned
    "./src/**/*.py",          // Include Python files with CSS classes
  ],
  // ...
}
```

## Authentication Issues

### Login Always Fails

**Error:** "Invalid credentials" even with correct password

**Solution 1: Check Password Hash**
```python
# Test password hashing
from cashpilot.core.security import hash_password, verify_password

password = "testpass123"
hashed = hash_password(password)
assert verify_password(password, hashed)  # Should be True
```

**Solution 2: Check User Exists**
```bash
# List users
make list-users

# Or via psql
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "SELECT email, is_active FROM users;"
```

**Solution 3: Check is_active Flag**
```bash
# Activate user
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "UPDATE users SET is_active = true WHERE email = 'user@example.com';"
```

### Logout Not Working

**Error:** User stays logged in after logout

**Solution:**
```python
# File: src/cashpilot/api/auth.py
@router.post("/logout")
async def logout(request: Request):
    """Logout and clear session."""
    request.session.clear()  # Clear ALL session data
    
    response = RedirectResponse(url="/login", status_code=303)
    response.delete_cookie("session")  # Also delete cookie
    return response
```

## Testing Issues

### Tests Hang Indefinitely

**Error:** `pytest` hangs without output

**Solution 1: Add -s Flag**
```bash
# Show print statements
docker compose run --rm app pytest -s
```

**Solution 2: Check Database Connection**
```bash
# Ensure test database exists
docker compose exec db psql -U cashpilot -l | grep cashpilot_test

# Create if missing
docker compose exec db psql -U cashpilot -d postgres -c "CREATE DATABASE cashpilot_test;"
```

**Solution 3: Check Async Fixtures**
```python
# ✅ Good: Proper async fixture
@pytest_asyncio.fixture(scope="function")
async def db_session():
    async with AsyncSessionLocal() as session:
        yield session

# ❌ Bad: Missing async
@pytest.fixture
async def db_session():  # Missing @pytest_asyncio
    pass
```

### Import Errors in Tests

**Error:**
```
ModuleNotFoundError: No module named 'cashpilot'
```

**Solution:**
```bash
# Check PYTHONPATH
docker compose exec app env | grep PYTHONPATH

# Should be: PYTHONPATH=/app/src

# If missing, rebuild
make rebuild-quick
```

## Deployment Issues (Railway)

### Build Fails

**Error:**
```
ERROR: failed to solve: process "/bin/sh -c pip install poetry" did not complete successfully
```

**Solution 1: Check Dockerfile Syntax**
```bash
# Test build locally
docker build -t cashpilot .

# If successful, push to GitHub
git push origin main
```

**Solution 2: Check pyproject.toml**
```bash
# Validate Poetry config
poetry check

# If invalid, fix and commit
git add pyproject.toml
git commit -m "fix: correct poetry config"
git push origin main
```

### Health Check Timeout

**Error:** Railway deployment fails with "Health check timeout"

**Solution 1: Increase Timeout**
```json
// File: railway.json
{
  "deploy": {
    "healthcheckTimeout": 200  // Increase from 100 to 200
  }
}
```

**Solution 2: Check Migration Time**
```bash
# Check Railway logs for slow migrations
railway logs | grep "alembic upgrade"

# If migrations take >100s, optimize or run manually
```

**Solution 3: Verify Health Endpoint**
```bash
# Test locally
curl http://localhost:8000/health

# Should return 200 OK
```

### Application Crashes on Startup

**Error:** "Application failed to start"

**Solution:**
```bash
# Check Railway logs
railway logs | grep "ERROR"

# Common issues:
# 1. Missing environment variable
railway variables

# 2. Database connection failed
railway variables | grep DATABASE_URL

# 3. Import error
# Check syntax errors in code
```

## Frequently Asked Questions

### How do I reset my password?

**Currently:** No password reset feature (planned for v2.0)

**Workaround:**
```bash
# As admin, update user's password directly
docker compose exec app python -c "
from cashpilot.core.security import hash_password
print(hash_password('new_password_here'))
"

# Copy hash, then update database
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "UPDATE users SET hashed_password = '<paste_hash>' WHERE email = 'user@example.com';"
```

### How do I add a new admin user?

```bash
# Use createuser script
make createuser

# Select role: 1 (Admin)
```

### How do I backup production database?

```bash
# Run backup script
./scripts/backup_production.sh

# Verify backup exists
ls -lh backups/
```

### How do I view application logs?

```bash
# Local development
make logs

# Production (Railway)
railway logs

# Or via Railway dashboard → Logs tab
```

### How do I clear cache?

**In-Memory Cache:**
```python
# Restart application
docker compose restart app
```

**Redis Cache (if implemented):**
```bash
# Clear all keys
redis-cli FLUSHALL
```

### How do I change timezone?

```python
# File: src/cashpilot/utils/datetime.py
APP_TIMEZONE = "America/Asuncion"  # Change this

# Supported timezones: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
```

### How do I add a new business?

**Via Admin Panel:**
1. Login as Admin
2. Navigate to `/admin/businesses`
3. Click "New Business"
4. Fill form and submit

**Via Script:**
```bash
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "
INSERT INTO businesses (id, name, address, phone, is_active) 
VALUES (gen_random_uuid(), 'New Business', 'Address 123', '+595123456', true);
"
```

### How do I delete a session?

```bash
# Soft delete (recommended)
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "UPDATE cash_sessions SET deleted_at = NOW() WHERE id = '<session_uuid>';"

# Hard delete (not recommended)
docker compose exec db psql -U cashpilot -d cashpilot_dev -c "DELETE FROM cash_sessions WHERE id = '<session_uuid>';"
```

## Getting Help

### Check Documentation

1. **This guide** (Chapter 19)
2. **README.md** - Quick start and overview
3. **Other chapters** - Specific topics
4. **Code comments** - Inline documentation

### Check Logs

```bash
# Application logs
make logs

# Database logs
docker compose logs db

# Railway logs
railway logs
```

### Enable Debug Mode

```env
# File: .env
DEBUG=true
LOG_LEVEL=DEBUG
```

**Warning:** Never enable `DEBUG=true` in production!

### Common Error Patterns

| Error Pattern | Chapter | Section |
|---------------|---------|---------|
| `asyncpg.OperationalError` | 19 | Database Issues |
| `PermissionError` | 19 | Docker Issues |
| `ModuleNotFoundError` | 19 | Testing Issues |
| `CORS policy` | 19 | CORS Errors |
| `Health check timeout` | 19 | Deployment Issues |

## Next Steps

- **Chapter 13: Testing** - Pytest-asyncio, fixtures, factory patterns
- **Chapter 14: Development** - Docker setup, Makefile commands, hot reload
- **Chapter 20: Reference** - Command cheat sheets, API quick reference

---

**Last Updated**: 2026-01-08  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
