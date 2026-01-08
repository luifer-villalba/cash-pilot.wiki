# Chapter 9: Role-Based Access Control (RBAC)

CashPilot implements a simple but effective two-role permission system that separates administrative capabilities from day-to-day cashier operations.

## Role Overview

### UserRole Enum

```python
# File: src/cashpilot/models/user.py
from enum import Enum

class UserRole(str, Enum):
    """User roles with hierarchical permissions."""
    ADMIN = "ADMIN"      # Full system access
    CASHIER = "CASHIER"  # Limited to own sessions & assigned businesses
```

**Role Philosophy:**
- **ADMIN**: Manages system configuration, users, and can access all data
- **CASHIER**: Handles daily operations within assigned boundaries

## Permission Matrix

### Business Operations

| Action | Admin | Cashier |
|--------|-------|---------|
| List all businesses | ✅ | ✅ |
| View business details | ✅ | ✅ |
| Create business | ✅ | ❌ |
| Edit business | ✅ | ❌ |
| Delete business | ✅ | ❌ |
| Assign cashiers to business | ✅ | ❌ |

### Cash Session Operations

| Action | Admin | Cashier |
|--------|-------|---------|
| List all sessions | ✅ | ❌ (own only) |
| Create session | ✅ (any business) | ✅ (assigned only) |
| View any session | ✅ | ❌ (own only) |
| Edit open session | ✅ (all) | ✅ (own, <32h) |
| Edit closed session | ✅ (always) | ✅ (own, <32h) |
| Delete session | ✅ | ❌ |
| Restore deleted session | ✅ | ❌ |
| View audit logs | ✅ | ❌ |
| Create session for others | ✅ (via `for_cashier_id`) | ❌ |

### User Management

| Action | Admin | Cashier |
|--------|-------|---------|
| List users | ✅ | ❌ |
| Create user | ✅ | ❌ |
| Edit user | ✅ | ❌ |
| Reset password | ✅ | ❌ |
| Toggle user active/inactive | ✅ | ❌ |
| Assign businesses to user | ✅ | ❌ |

### Reports & Analytics

| Action | Admin | Cashier |
|--------|-------|---------|
| Daily revenue report | ✅ | ❌ |
| Weekly trend analysis | ✅ | ❌ |
| Export data | ✅ | ❌ |

## RBAC Enforcement

### 1. Authentication Helper

```python
# File: src/cashpilot/api/auth.py
async def get_current_user(
    request: Request,
    db: AsyncSession = Depends(get_db),
) -> User:
    """Dependency to get authenticated user from session."""
    if not hasattr(request, "session") or not request.session:
        raise HTTPException(status_code=401, detail="Not authenticated")
    
    user_id = request.session.get("user_id")
    if not user_id:
        raise HTTPException(status_code=401, detail="Not authenticated")
    
    # Session timeout check (role-specific)
    # ... timeout logic ...
    
    user = await db.execute(
        select(User).where(User.id == UUID(user_id), User.is_active == True)
    )
    if not user.scalar_one_or_none():
        raise HTTPException(status_code=401, detail="User not found")
    
    return user.scalar_one()
```

### 2. Admin-Only Helper

```python
# File: src/cashpilot/api/auth_helpers.py
async def require_admin(
    current_user: User = Depends(get_current_user)
) -> User:
    """Dependency to require ADMIN role."""
    if current_user.role != UserRole.ADMIN:
        logger.warning(
            "auth.permission_denied",
            user_id=str(current_user.id),
            required_role="ADMIN",
            user_role=current_user.role,
        )
        raise HTTPException(
            status_code=403,
            detail="You don't have permission to access this resource"
        )
    return current_user
```

**Usage:**
```python
@router.post("/users", response_model=UserResponse)
async def create_user(
    user: UserCreate,
    current_user: User = Depends(require_admin),  # Admin only
    db: AsyncSession = Depends(get_db),
):
    """Create new user - admin only."""
    # ...
```

### 3. Session Ownership Helper

```python
# File: src/cashpilot/api/auth_helpers.py
async def require_own_session(
    session_id: str,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> CashSession:
    """Check if user owns session OR is admin. Cashiers have 32-hour window."""
    stmt = select(CashSession).where(CashSession.id == UUID(session_id))
    result = await db.execute(stmt)
    session = result.scalar_one_or_none()
    
    if not session:
        raise NotFoundError("CashSession", session_id)
    
    # Block cashiers from accessing deleted sessions
    if session.is_deleted and current_user.role != UserRole.ADMIN:
        raise HTTPException(status_code=404, detail="Session not found")
    
    # Admin: can edit any session anytime (including deleted)
    if current_user.role == UserRole.ADMIN:
        return session
    
    # Cashier: can edit only their own, within 32 hours of closing
    if session.cashier_id != current_user.id:
        raise HTTPException(
            status_code=403,
            detail="You don't have permission to access this session"
        )
    
    # Check 32-hour window for closed sessions
    if session.status == "CLOSED":
        time_since_close = now_utc() - session.closed_time
        if time_since_close > timedelta(hours=32):
            raise HTTPException(
                status_code=403,
                detail="Edit window expired (32 hours after closing)"
            )
    
    return session
```

**Usage:**
```python
@router.get("/{session_id}/edit-closed")
async def edit_closed_session_form(
    request: Request,
    session_id: str,
    current_user: User = Depends(get_current_user),
    session: CashSession = Depends(require_own_session),  # Permission check
):
    """Form to edit closed session (with permission check)."""
    # If execution reaches here, user has permission
```

## Business Assignment

### Cashier-Business Relationship

Cashiers can only create sessions for businesses they're assigned to.

```python
# File: src/cashpilot/models/user_business.py
from sqlalchemy import ForeignKey, Table, Column
from uuid import UUID

user_business = Table(
    'user_business',
    Base.metadata,
    Column('user_id', UUID(as_uuid=True), ForeignKey('users.id'), primary_key=True),
    Column('business_id', UUID(as_uuid=True), ForeignKey('businesses.id'), primary_key=True),
)
```

**Admin Assignment:**
```python
# File: src/cashpilot/api/user.py
@router.post("/{user_id}/assign-businesses")
async def assign_businesses(
    user_id: UUID,
    request: AssignBusinessesRequest,
    current_user: User = Depends(require_admin),  # Admin only
    db: AsyncSession = Depends(get_db),
):
    """Assign businesses to a cashier."""
    user = await db.get(User, user_id)
    if not user:
        raise NotFoundError("User", str(user_id))
    
    # Clear existing assignments
    await db.execute(
        delete(user_business).where(user_business.c.user_id == user_id)
    )
    
    # Add new assignments
    for business_id in request.business_ids:
        business = await db.get(Business, business_id)
        if not business:
            raise NotFoundError("Business", str(business_id))
        
        stmt = insert(user_business).values(
            user_id=user_id,
            business_id=business_id
        )
        await db.execute(stmt)
    
    await db.commit()
    return {"message": "Businesses assigned successfully"}
```

### Session Creation with Business Validation

```python
# File: src/cashpilot/api/cash_session_helpers.py
async def _cashier_session_creation(
    session: CashSessionCreate,
    current_user: User,
    db: AsyncSession,
) -> tuple[UUID, UUID]:
    """Handle cashier session creation with business validation."""
    # Cashiers cannot use for_cashier_id (create sessions for others)
    if session.for_cashier_id:
        raise HTTPException(
            status_code=403,
            detail="Cashiers cannot create sessions for other users"
        )
    
    # Check if cashier is assigned to this business
    stmt = select(user_business).where(
        user_business.c.user_id == current_user.id,
        user_business.c.business_id == session.business_id
    )
    result = await db.execute(stmt)
    assignment = result.first()
    
    if not assignment:
        raise HTTPException(
            status_code=403,
            detail=(
                "No businesses assigned to your account. "
                "Contact an administrator to assign businesses."
            )
        )
    
    return current_user.id, current_user.id
```

## Session List Filtering

### Admin vs Cashier Filtering

```python
# File: src/cashpilot/api/cash_session.py
@router.get("", response_model=list[CashSessionRead])
async def list_shifts(
    business_id: str | None = None,
    status_filter: str | None = None,
    skip: int = 0,
    limit: int = 50,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    """List cash sessions with optional filtering.
    
    Admin: sees all sessions
    Cashier: sees only own sessions (filtered by cashier_id)
    """
    stmt = select(CashSession)
    
    # Cashier filter: only see sessions where they are the cashier
    if current_user.role == UserRole.CASHIER:
        stmt = stmt.where(CashSession.cashier_id == current_user.id)
    
    # Apply other filters...
    if business_id:
        stmt = stmt.where(CashSession.business_id == UUID(business_id))
    
    # Exclude deleted sessions for non-admins
    if current_user.role != UserRole.ADMIN:
        stmt = stmt.where(CashSession.is_deleted == False)
    
    result = await db.execute(stmt)
    return result.scalars().all()
```

## Template-Level Permission Checks

### Conditional UI Elements

```jinja
{# File: templates/sessions/session_detail.html #}
{% if current_user.role == 'ADMIN' or session.cashier_id == current_user.id %}
    <!-- Edit button visible for admin or session owner -->
    <a href="/sessions/{{ session.id }}/edit-closed" 
       class="btn btn-primary">
        {{ _('Edit Session') }}
    </a>
{% endif %}

{% if current_user.role == 'ADMIN' %}
    <!-- Delete button only for admins -->
    <button hx-delete="/sessions/{{ session.id }}" 
            class="btn btn-error">
        {{ _('Delete Session') }}
    </button>
{% endif %}
```

### Business Assignment UI

```jinja
{# File: templates/sessions/create_session.html #}
{% if current_user.role == 'ADMIN' %}
    <!-- Admin sees all businesses -->
    <select name="business_id" class="select select-bordered">
        {% for business in all_businesses %}
            <option value="{{ business.id }}">{{ business.name }}</option>
        {% endfor %}
    </select>
{% elif assigned_businesses|length == 0 %}
    <!-- Cashier with no assignments -->
    <div class="alert alert-warning">
        <p>{{ _('No businesses assigned to your account.') }}</p>
        <p>{{ _('Contact an administrator to assign businesses.') }}</p>
    </div>
{% elif assigned_businesses|length == 1 %}
    <!-- Cashier with one business: pre-filled, disabled -->
    <input type="hidden" name="business_id" value="{{ assigned_businesses[0].id }}">
    <input type="text" 
           value="{{ assigned_businesses[0].name }}" 
           class="input input-bordered" 
           disabled>
{% else %}
    <!-- Cashier with multiple businesses: dropdown -->
    <select name="business_id" class="select select-bordered">
        {% for business in assigned_businesses %}
            <option value="{{ business.id }}">{{ business.name }}</option>
        {% endfor %}
    </select>
{% endif %}
```

## Testing RBAC

### Permission Test Examples

```python
# File: tests/test_rbac.py
class TestRBACBusinessAPIWriteAccess:
    """Test write access (admin-only) to business endpoints."""
    
    @pytest.mark.asyncio
    async def test_cashier_cannot_create_business(
        self, client: AsyncClient  # client.test_user is CASHIER
    ):
        """Test cashier gets 403 on POST /businesses."""
        response = await client.post(
            "/businesses",
            json={"name": "Unauthorized Business", "address": "123 St"},
        )
        
        assert response.status_code == 403
        assert "permission" in response.json()["detail"].lower()
```

```python
class TestRBACSessionAccess:
    """Test session access control."""
    
    @pytest.mark.asyncio
    async def test_cashier_cannot_read_other_cashier_session(
        self, client: AsyncClient, db_session: AsyncSession
    ):
        """Test cashier blocked from accessing other cashier's session."""
        other_cashier = await UserFactory.create(
            db_session, role=UserRole.CASHIER
        )
        business = await BusinessFactory.create(db_session)
        session = await CashSessionFactory.create(
            db_session,
            business=business,
            cashier_id=other_cashier.id,  # Different cashier
        )
        
        response = await client.get(f"/sessions/{session.id}")
        
        assert response.status_code == 403
        assert "permission" in response.json()["detail"].lower()
```

## Common RBAC Patterns

### Pattern 1: Public Read, Admin Write

```python
# List businesses (public)
@router.get("/businesses")
async def list_businesses(
    current_user: User = Depends(get_current_user),  # Just auth required
    db: AsyncSession = Depends(get_db),
):
    """List all businesses - any authenticated user."""
    # ...

# Create business (admin only)
@router.post("/businesses")
async def create_business(
    business: BusinessCreate,
    current_user: User = Depends(require_admin),  # Admin required
    db: AsyncSession = Depends(get_db),
):
    """Create business - admin only."""
    # ...
```

### Pattern 2: Ownership-Based Access

```python
@router.get("/{session_id}")
async def get_session(
    session_id: str,
    current_user: User = Depends(get_current_user),
    session: CashSession = Depends(require_own_session),  # Ownership check
):
    """Get session details - owner or admin only."""
    return session
```

### Pattern 3: Role-Specific Logic

```python
@router.post("/sessions")
async def create_session(
    session_data: CashSessionCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    """Create session - with role-based validation."""
    if current_user.role == UserRole.ADMIN:
        # Admin can create for any cashier, any business
        cashier_id = session_data.for_cashier_id or current_user.id
    else:
        # Cashier can only create for themselves, assigned businesses
        cashier_id = current_user.id
        # Validate business assignment...
    
    # Create session...
```

## Best Practices

### 1. Fail Secure
Always check permissions early in request handlers. If permission check fails, return 403 immediately.

### 2. Centralize Permission Logic
Use dependency injection (`Depends()`) to keep permission checks out of business logic.

### 3. Log Permission Failures
```python
logger.warning(
    "auth.permission_denied",
    user_id=str(current_user.id),
    required_role="ADMIN",
    user_role=current_user.role,
)
```

### 4. Test All Permission Boundaries
Write tests for:
- Admin can do X
- Cashier cannot do X
- Owner can do Y
- Non-owner cannot do Y

### 5. Hide UI for Unavailable Actions
Don't just disable buttons—hide them completely if user lacks permission.

## Security Considerations

### 1. Never Trust Client-Side Checks
Always enforce permissions on the backend, even if UI hides buttons.

### 2. Session Timeout
RBAC permissions are tied to authenticated sessions. Implement proper session timeout (covered in Chapter 12).

### 3. Deleted Session Access
Cashiers cannot access deleted sessions, even their own. Only admins can view/restore deleted sessions.

### 4. Business Assignment Validation
Always validate cashier-business assignments when creating sessions—don't trust client input.

### 5. Audit Permission Failures
Log all permission denials for security monitoring.

## Next Steps

- **Chapter 10 (Audit System)**: Learn how RBAC integrates with audit logging
- **Chapter 11 (Frontend)**: See how permissions control UI rendering
- **Chapter 12 (Security)**: Understand session management and authentication

---

**Last Updated**: 2026-01-08  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
