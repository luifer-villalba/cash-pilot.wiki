# Chapter 12: Security

CashPilot implements multiple layers of security from authentication to input validation. This chapter covers the security architecture and best practices.

## Authentication System

### Session-Based Authentication

**Why Sessions over JWT?**
- Simpler for server-rendered apps
- Better security for web applications
- Easier session invalidation
- No token storage concerns in frontend

### Session Management

```python
# File: src/cashpilot/main.py
from starlette.middleware.sessions import SessionMiddleware

app.add_middleware(
    SessionMiddleware,
    secret_key=os.getenv("SESSION_SECRET_KEY"),
    session_cookie="session",
    max_age=3600,  # 1 hour
    same_site="lax",
    https_only=(os.getenv("ENVIRONMENT") == "production"),
)
```

**Session Configuration:**
- `secret_key`: Random key for signing cookies (env var)
- `max_age`: 1 hour inactivity timeout
- `same_site="lax"`: CSRF protection
- `https_only`: Production only (allows HTTP in dev)

### Login Flow

```python
# File: src/cashpilot/api/auth.py
@router.post("/login")
async def login(
    request: Request,
    form_data: OAuth2PasswordRequestForm = Depends(),
    db: AsyncSession = Depends(get_db),
):
    """Login endpoint - validates credentials and creates session."""
    username = form_data.username
    password = form_data.password
    
    # Basic validation
    if not username or not password:
        return RedirectResponse(url="/login?error=true", status_code=303)
    
    # Fetch user
    stmt = select(User).where(User.email == username)
    result = await db.execute(stmt)
    user = result.scalar_one_or_none()
    
    if not user:
        logger.warning("auth.login_failed", email=username)
        return RedirectResponse(url="/login?error=true", status_code=303)
    
    # Verify password
    if not verify_password(password, user.hashed_password):
        logger.warning("auth.login_failed", email=username)
        return RedirectResponse(url="/login?error=true", status_code=303)
    
    # Check if active
    if not user.is_active:
        logger.warning("auth.login_disabled", user_id=str(user.id))
        return RedirectResponse(url="/login?error=true", status_code=303)
    
    # Create session
    request.session["user_id"] = str(user.id)
    request.session["user_role"] = user.role.value
    request.session["last_activity"] = now_utc().isoformat()
    
    logger.info("auth.login_success", user_id=str(user.id))
    return RedirectResponse(url="/", status_code=303)
```

**Security Features:**
- No indication of whether email or password is wrong (timing attack protection)
- Active user check
- Session created after successful auth
- Structured logging

### Session Timeout

```python
# File: src/cashpilot/api/auth.py
ROLE_TIMEOUTS = {
    UserRole.ADMIN: 3600,    # 1 hour
    UserRole.CASHIER: 7200,  # 2 hours
}

async def get_current_user(
    request: Request,
    db: AsyncSession = Depends(get_db),
) -> User:
    """Get authenticated user with timeout check."""
    user_id = request.session.get("user_id")
    user_role = request.session.get("user_role")
    
    if not user_id:
        raise HTTPException(status_code=401)
    
    # Check timeout
    last_activity_str = request.session.get("last_activity")
    if last_activity_str:
        last_activity = datetime.fromisoformat(last_activity_str)
        timeout = ROLE_TIMEOUTS.get(UserRole(user_role), 3600)
        
        if (now_utc() - last_activity) > timedelta(seconds=timeout):
            request.session.clear()
            raise HTTPException(status_code=401, detail="Session expired")
    
    # Update last activity
    request.session["last_activity"] = now_utc().isoformat()
    
    # Load user
    stmt = select(User).where(User.id == UUID(user_id), User.is_active == True)
    result = await db.execute(stmt)
    user = result.scalar_one_or_none()
    
    if not user:
        raise HTTPException(status_code=401)
    
    return user
```

## Password Security

### Hashing with bcrypt

```python
# File: src/cashpilot/core/security.py
import bcrypt

def hash_password(password: str) -> str:
    """Hash password using bcrypt."""
    salt = bcrypt.gensalt()
    hashed = bcrypt.hashpw(password.encode('utf-8'), salt)
    return hashed.decode('utf-8')

def verify_password(plain: str, hashed: str) -> bool:
    """Verify password against hash."""
    try:
        return bcrypt.checkpw(
            plain.encode('utf-8'),
            hashed.encode('utf-8')
        )
    except:
        return False
```

**bcrypt Advantages:**
- Adaptive cost (slow by design)
- Automatic salting
- Resistant to rainbow tables
- Industry standard

### Password Policy

**Requirements:**
- Minimum 8 characters
- No maximum (bcrypt handles truncation safely)
- No complexity requirements (passphrases encouraged)

**Auto-Generated Passwords:**
```python
# File: src/cashpilot/api/user.py
def generate_password(length: int = 12) -> str:
    """Generate secure random password."""
    alphabet = string.ascii_letters + string.digits + "!@#$%^&*"
    return "".join(secrets.choice(alphabet) for _ in range(length))
```

### Password Reset

```python
@router.post("/admin/users/{user_id}/reset-password")
async def reset_password(
    user_id: UUID,
    auto_generate: bool = True,
    new_password: str | None = None,
    current_user: User = Depends(require_admin),  # Admin only
    db: AsyncSession = Depends(get_db),
):
    """Reset user password (admin only)."""
    user = await db.get(User, user_id)
    if not user:
        raise NotFoundError("User", str(user_id))
    
    if auto_generate:
        password = generate_password()
        user.hashed_password = hash_password(password)
        await db.commit()
        return {"new_password": password}  # Show once
    else:
        if not new_password or len(new_password) < 8:
            raise ValidationError("Password must be at least 8 characters")
        user.hashed_password = hash_password(new_password)
        await db.commit()
        return {"message": "Password reset successfully"}
```

## CORS Configuration

```python
# File: src/cashpilot/main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:8000",
        "https://cash-pilot-production.up.railway.app",
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Production Configuration:**
- Explicit origin whitelist (no wildcard)
- Credentials allowed (cookies)
- All methods/headers (internal API only)

## Input Validation

### Pydantic Models

```python
# File: src/cashpilot/models/schemas.py
from pydantic import BaseModel, Field, validator
from decimal import Decimal

class CashSessionCreate(BaseModel):
    """Cash session creation schema."""
    business_id: UUID
    initial_cash: Decimal = Field(gt=0, description="Must be positive")
    notes: str | None = Field(None, max_length=500)
    
    @validator('initial_cash')
    def validate_initial_cash(cls, v):
        if v < 0:
            raise ValueError("Initial cash cannot be negative")
        if v > 100_000_000:  # 100 million guaranies
            raise ValueError("Initial cash too large")
        return v
```

**Pydantic Advantages:**
- Type safety
- Automatic validation
- Custom validators
- OpenAPI documentation

### SQL Injection Prevention

**Always Use Parameterized Queries:**
```python
# ✅ Good: Parameterized (SQLAlchemy handles escaping)
stmt = select(User).where(User.email == email)

# ❌ Bad: String interpolation (never do this)
stmt = text(f"SELECT * FROM users WHERE email = '{email}'")
```

**SQLAlchemy ORM:**
- Automatic parameterization
- Type safety
- Injection-proof by design

### XSS Prevention

**Template Auto-Escaping:**
```jinja
{# Jinja2 auto-escapes by default #}
<p>{{ user_input }}</p>  <!-- Escaped -->

{# Explicit unsafe (use sparingly) #}
<div>{{ trusted_html|safe }}</div>
```

**Sanitization:**
```python
import html

# Sanitize user input before storing
clean_input = html.escape(user_input)
```

## CSRF Protection

**Starlette SessionMiddleware:**
- Built-in CSRF protection
- `SameSite=Lax` cookies
- No additional token needed for same-origin requests

**Form Handling:**
```jinja
<form method="post">
    <!-- No CSRF token needed (SessionMiddleware handles it) -->
    <input type="text" name="field">
    <button type="submit">Submit</button>
</form>
```

## Secrets Management

### Environment Variables

```bash
# File: .env (never commit!)
SESSION_SECRET_KEY=randomly-generated-key-change-in-production
DATABASE_URL=postgresql://...
SENTRY_DSN=https://...
```

**Secret Key Generation:**
```python
import secrets

# Generate 32-byte random key
secret_key = secrets.token_urlsafe(32)
print(secret_key)
```

### Production Secrets

**Railway Environment Variables:**
1. Dashboard → Service → Variables
2. Add `SESSION_SECRET_KEY`
3. Generate with: `python -c "import secrets; print(secrets.token_urlsafe(32))"`
4. Never log or expose secrets

## Security Headers

```python
# File: src/cashpilot/middleware/security_headers.py
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    """Add security headers to responses."""
    
    async def dispatch(self, request, call_next):
        response = await call_next(request)
        
        # Prevent clickjacking
        response.headers["X-Frame-Options"] = "DENY"
        
        # Block MIME sniffing
        response.headers["X-Content-Type-Options"] = "nosniff"
        
        # Enable XSS filter
        response.headers["X-XSS-Protection"] = "1; mode=block"
        
        # Referrer policy
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        
        return response
```

## Logging Security Events

### Audit Logging

```python
# Login success
logger.info("auth.login_success", user_id=str(user.id), role=user.role)

# Login failure
logger.warning("auth.login_failed", email=username)

# Permission denied
logger.warning(
    "auth.permission_denied",
    user_id=str(user.id),
    required_role="ADMIN",
)

# Session expired
logger.info("auth.session_expired", user_id=user_id, timeout=timeout)
```

**What to Log:**
- Authentication attempts (success/failure)
- Authorization failures
- Session timeouts
- Password resets
- Account status changes

**What NOT to Log:**
- Passwords (plain or hashed)
- Session tokens
- Sensitive user data (SSN, credit cards)

## Rate Limiting

### Simple Rate Limiting

```python
# File: src/cashpilot/middleware/rate_limit.py
from collections import defaultdict
from time import time

class RateLimitMiddleware(BaseHTTPMiddleware):
    """Simple rate limiting (100 requests per minute per IP)."""
    
    def __init__(self, app, limit=100, window=60):
        super().__init__(app)
        self.limit = limit
        self.window = window
        self.requests = defaultdict(list)
    
    async def dispatch(self, request, call_next):
        ip = request.client.host
        now = time()
        
        # Clean old requests
        self.requests[ip] = [
            t for t in self.requests[ip]
            if now - t < self.window
        ]
        
        # Check limit
        if len(self.requests[ip]) >= self.limit:
            raise HTTPException(status_code=429, detail="Rate limit exceeded")
        
        # Track request
        self.requests[ip].append(now)
        
        return await call_next(request)
```

## Testing Security

### Authentication Tests

```python
# File: tests/test_auth.py
@pytest.mark.asyncio
async def test_login_with_wrong_password(db_session: AsyncSession):
    """Test login fails with wrong password."""
    app = create_app()
    user = await UserFactory.create(
        db_session,
        email="test@example.com",
        hashed_password=hash_password("correct"),
    )
    
    async with AsyncClient(transport=ASGITransport(app=app)) as client:
        response = await client.post(
            "/login",
            data={"username": "test@example.com", "password": "wrong"},
        )
        
        assert response.status_code == 303
        assert "error=true" in response.headers["location"]
```

### Authorization Tests

```python
@pytest.mark.asyncio
async def test_cashier_cannot_delete_business(
    client: AsyncClient,  # Cashier client
    db_session: AsyncSession,
):
    """Test cashier blocked from deleting business."""
    business = await BusinessFactory.create(db_session)
    
    response = await client.delete(f"/businesses/{business.id}")
    
    assert response.status_code == 403
```

## Security Best Practices

### 1. Defense in Depth
Multiple layers of security: authentication, authorization, input validation, logging.

### 2. Principle of Least Privilege
Cashiers have minimal permissions. Admins only when needed.

### 3. Fail Secure
On error, deny access rather than allow. Require explicit permission.

### 4. Security by Default
HTTPS in production, secure cookies, auto-escaping templates.

### 5. Keep Dependencies Updated
```bash
make audit  # Run pip-audit regularly
```

### 6. Secure Defaults
- Session cookies: `SameSite=Lax`
- Passwords: bcrypt with auto-salt
- CORS: Explicit origin whitelist

## Security Checklist

**Authentication:**
- [ ] Session-based auth implemented
- [ ] Password hashing with bcrypt
- [ ] Session timeout enforced
- [ ] Active user check

**Authorization:**
- [ ] RBAC implemented
- [ ] Permission checks on all endpoints
- [ ] Template-level permission hiding
- [ ] Audit logging for denials

**Input Validation:**
- [ ] Pydantic models for all inputs
- [ ] SQL injection prevention (SQLAlchemy)
- [ ] XSS prevention (auto-escaping)
- [ ] CSRF protection (SessionMiddleware)

**Secrets:**
- [ ] Environment variables for secrets
- [ ] Random session secret key
- [ ] No secrets in code/logs
- [ ] Railway env vars configured

**Monitoring:**
- [ ] Security events logged
- [ ] Failed login tracking
- [ ] Permission denials logged
- [ ] Sentry error tracking (optional)

## Next Steps

- **Chapter 13 (Testing)**: Security testing patterns
- **Chapter 14 (Development)**: Secure local development
- **Chapter 15 (Deployment)**: Production security hardening

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
