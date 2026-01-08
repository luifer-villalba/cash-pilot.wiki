# Chapter 10: Audit System

CashPilot implements comprehensive audit trails for all cash session modifications. Every edit, deletion, and restoration is logged with who made the change, what changed, when, and why.

## Why Audit Logs?

### Business Requirements

**Accounting Compliance:**
- Financial records must be retained
- Changes must be traceable
- Audit trail required for tax purposes

**Operational Needs:**
- Track who corrected what
- Identify patterns of errors
- Resolve discrepancies
- Review historical changes

**Legal Protection:**
- Prove data integrity
- Document corrections
- Support investigations
- Meet regulatory requirements

## Audit Log Models

### CashSessionAuditLog

```python
# File: src/cashpilot/models/cash_session_audit_log.py
from sqlalchemy import Column, String, JSON, DateTime, Text, ForeignKey
from sqlalchemy.dialects.postgresql import UUID
from uuid import uuid4

class CashSessionAuditLog(Base):
    """Audit log for CashSession edits and deletions."""
    
    __tablename__ = "cash_session_audit_logs"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    session_id = Column(
        UUID(as_uuid=True), 
        ForeignKey("cash_sessions.id", ondelete="CASCADE"),
        nullable=False
    )
    
    # Who made the change
    changed_by = Column(String(255), nullable=False)  # User display_name
    
    # What action was performed
    action = Column(String(50), nullable=False)  # EDIT_OPEN, EDIT_CLOSED, RESTORE, DELETE
    
    # What changed
    changed_fields = Column(JSON, nullable=False)  # List of field names
    old_values = Column(JSON, nullable=False)      # {field: old_value}
    new_values = Column(JSON, nullable=False)      # {field: new_value}
    
    # Why it changed
    reason = Column(Text, nullable=True)  # Required for closed session edits
    
    # When it changed
    changed_at = Column(DateTime(timezone=True), nullable=False)
```

**Key Fields:**
- `changed_by`: User's display name (not ID) for readability
- `changed_fields`: Array of field names that changed
- `old_values`/`new_values`: JSON dicts of before/after values
- `reason`: Required for compliance when editing closed sessions

### DailyReconciliationAuditLog

Similar structure for daily reconciliation records:

```python
# File: src/cashpilot/models/daily_reconciliation_audit_log.py
class DailyReconciliationAuditLog(Base):
    """Audit log for DailyReconciliation edits."""
    
    __tablename__ = "daily_reconciliation_audit_logs"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid4)
    reconciliation_id = Column(UUID(as_uuid=True), ForeignKey(...))
    changed_by = Column(String(255), nullable=False)
    action = Column(String(50), nullable=False)
    changed_fields = Column(JSON, nullable=False)
    old_values = Column(JSON, nullable=False)
    new_values = Column(JSON, nullable=False)
    reason = Column(Text, nullable=True)
    changed_at = Column(DateTime(timezone=True), nullable=False)
```

## Soft Delete Pattern

### Why Soft Delete?

**Recovery Possible:**
- Accidental deletions can be undone
- No data permanently lost
- Admin can restore if needed

**Audit Trail Preserved:**
- Deleted sessions still visible to admins
- Statistics exclude deleted sessions
- Historical data intact

**Implementation:**

```python
# File: src/cashpilot/models/cash_session.py
class CashSession(Base):
    """Cash session model with soft delete support."""
    
    __tablename__ = "cash_sessions"
    
    # Soft delete fields
    is_deleted = Column(Boolean, default=False, nullable=False)
    deleted_at = Column(DateTime(timezone=True), nullable=True)
    deleted_by = Column(String(255), nullable=True)  # User display_name
    
    # Audit fields (for edits)
    last_modified_at = Column(DateTime(timezone=True), nullable=True)
    last_modified_by = Column(String(255), nullable=True)
```

### Soft Delete vs Hard Delete

| Aspect | Soft Delete | Hard Delete |
|--------|-------------|-------------|
| Recovery | ✅ Possible | ❌ Impossible |
| Audit trail | ✅ Preserved | ❌ Lost |
| Statistics | ✅ Excluded properly | ⚠️ Would break counts |
| Database size | ⚠️ Grows over time | ✅ Stays smaller |
| Query complexity | ⚠️ Must filter `is_deleted` | ✅ Simpler queries |

**CashPilot Decision:** Soft delete. Business data is too valuable to permanently delete.

## Logging Edits

### Core Audit Function

```python
# File: src/cashpilot/core/audit.py
from decimal import Decimal
from typing import Any

async def log_session_edit(
    db: AsyncSession,
    session: CashSession,
    changed_by: str,
    action: str,
    old_values: dict[str, Any],
    new_values: dict[str, Any],
    reason: str | None = None,
) -> CashSessionAuditLog:
    """Log a CashSession edit to audit trail.
    
    Args:
        db: Database session
        session: The CashSession being modified
        changed_by: User display_name
        action: "EDIT_OPEN", "EDIT_CLOSED", "RESTORE", "DELETE"
        old_values: Dict of {field_name: old_value}
        new_values: Dict of {field_name: new_value}
        reason: Optional reason for edit
    
    Returns:
        Created CashSessionAuditLog record
    """
    # Only include fields that actually changed
    changed_fields = [
        k for k in old_values.keys() 
        if old_values[k] != new_values.get(k)
    ]
    
    # Convert Decimal to string for JSON serialization
    def serialize_value(v: Any) -> Any:
        if isinstance(v, Decimal):
            return str(v)
        return v
    
    audit_log = CashSessionAuditLog(
        session_id=session.id,
        changed_by=changed_by,
        action=action,
        changed_fields=changed_fields,
        old_values={k: serialize_value(old_values[k]) for k in changed_fields},
        new_values={k: serialize_value(new_values.get(k)) for k in changed_fields},
        reason=reason,
        changed_at=now_utc(),
    )
    
    db.add(audit_log)
    return audit_log
```

### Edit Closed Session with Audit

```python
# File: src/cashpilot/api/routes/sessions_edit.py
@router.post("/{session_id}/edit-closed")
async def edit_closed_session_post(
    request: Request,
    session_id: str,
    current_user: User = Depends(get_current_user),
    session: CashSession = Depends(require_own_session),
    reason: str | None = Form(None),
    final_cash: str | None = Form(None),
    # ... other form fields
    db: AsyncSession = Depends(get_db),
):
    """Handle edit closed session form submission."""
    
    # Validate: reason is required when editing closed sessions
    if not reason or not reason.strip():
        return templates.TemplateResponse(
            request,
            "sessions/edit_closed_session.html",
            {
                "error": _("Reason for edit is required for audit compliance"),
                # ...
            },
            status_code=400,
        )
    
    # Capture old values BEFORE changes
    old_values = {
        "final_cash": str(session.final_cash) if session.final_cash else None,
        "envelope_amount": str(session.envelope_amount) if session.envelope_amount else None,
        # ... all editable fields
    }
    
    # Apply changes
    changed_fields, old_vals, new_vals = await update_closed_session_fields(
        session, final_cash, envelope_amount, ...
    )
    
    # Update audit metadata on session
    session.last_modified_at = now_utc()
    session.last_modified_by = current_user.display_name
    db.add(session)
    await db.commit()
    
    # Log to audit trail
    if changed_fields:
        audit_log = CashSessionAuditLog(
            session_id=session.id,
            action="EDIT_CLOSED",
            changed_fields=changed_fields,
            old_values=old_vals,
            new_values=new_vals,
            changed_by=current_user.display_name,
            reason=reason,
        )
        db.add(audit_log)
        await db.commit()
    
    return RedirectResponse(url=f"/sessions/{session_id}", status_code=302)
```

## Soft Delete Implementation

### Delete Session

```python
# File: src/cashpilot/api/cash_session.py
@router.delete("/{session_id}", status_code=204)
async def soft_delete_session(
    session_id: str,
    current_user: User = Depends(require_admin),  # Admin only
    db: AsyncSession = Depends(get_db),
):
    """Soft delete a cash session (admin only)."""
    stmt = select(CashSession).where(CashSession.id == UUID(session_id))
    result = await db.execute(stmt)
    session = result.scalar_one_or_none()
    
    if not session:
        raise NotFoundError("CashSession", session_id)
    
    if session.is_deleted:
        raise InvalidStateError("Session is already deleted")
    
    # Mark as deleted
    session.is_deleted = True
    session.deleted_at = now_utc()
    session.deleted_by = current_user.display_name or f"User-{current_user.id}"
    
    db.add(session)
    await db.commit()
    
    logger.info(
        "session.deleted",
        session_id=str(session.id),
        deleted_by=str(current_user.id),
    )
```

**Key Points:**
- `is_deleted` flag instead of actual deletion
- `deleted_at` timestamp preserved
- `deleted_by` display_name for audit
- Admin-only operation
- Idempotent (check if already deleted)

### Restore Session

```python
# File: src/cashpilot/api/cash_session.py
@router.patch("/{session_id}/restore", response_model=CashSessionRead)
async def restore_session(
    session_id: str,
    current_user: User = Depends(require_admin),  # Admin only
    db: AsyncSession = Depends(get_db),
):
    """Restore a soft-deleted cash session. Admin only."""
    stmt = select(CashSession).where(CashSession.id == UUID(session_id))
    result = await db.execute(stmt)
    session = result.scalar_one_or_none()
    
    if not session:
        raise NotFoundError("CashSession", session_id)
    
    if not session.is_deleted:
        raise InvalidStateError("Session is not deleted")
    
    # Capture old values for audit
    old_values = {"is_deleted": True}
    
    # Restore (keep deleted_at/deleted_by for history)
    session.is_deleted = False
    session.last_modified_at = now_utc()
    session.last_modified_by = current_user.display_name
    
    new_values = {"is_deleted": False}
    
    # Log restore to audit trail
    await log_session_edit(
        db,
        session,
        current_user.display_name,
        "RESTORE",
        old_values,
        new_values,
        reason=f"Session restored by {current_user.display_name}",
    )
    
    db.add(session)
    await db.commit()
    await db.refresh(session)
    
    logger.info(
        "session.restored",
        session_id=str(session.id),
        restored_by=str(current_user.id),
    )
    
    return session
```

**Important:**
- `deleted_at` and `deleted_by` are NOT cleared—preserved for history
- Audit log created for restoration
- Admin-only operation

## Querying with Soft Deletes

### List Sessions (Exclude Deleted)

```python
# File: src/cashpilot/api/cash_session.py
@router.get("", response_model=list[CashSessionRead])
async def list_shifts(
    skip: int = 0,
    limit: int = 50,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    """List cash sessions - deleted sessions excluded."""
    stmt = select(CashSession)
    
    # Exclude deleted sessions for normal users
    if current_user.role != UserRole.ADMIN:
        stmt = stmt.where(CashSession.is_deleted == False)
    # Admin can see deleted if they explicitly request it
    
    stmt = stmt.offset(skip).limit(limit).order_by(CashSession.opened_time.desc())
    result = await db.execute(stmt)
    return result.scalars().all()
```

### Admin Toggle (Show/Hide Deleted)

```python
# File: src/cashpilot/api/routes/dashboard.py
@router.get("/")
async def dashboard(
    request: Request,
    include_deleted: bool = False,  # Query param
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    """Dashboard with optional deleted sessions (admin only)."""
    stmt = select(CashSession)
    
    if current_user.role == UserRole.ADMIN and include_deleted:
        # Show all sessions including deleted
        pass
    else:
        # Hide deleted sessions
        stmt = stmt.where(CashSession.is_deleted == False)
    
    # ...render dashboard
```

### Statistics (Always Exclude Deleted)

```python
# File: src/cashpilot/api/reports.py
@router.get("/daily-revenue")
async def daily_revenue(
    business_id: UUID,
    date: date,
    db: AsyncSession = Depends(get_db),
):
    """Daily revenue report - deleted sessions excluded."""
    stmt = select(CashSession).where(
        CashSession.business_id == business_id,
        func.date(CashSession.opened_time) == date,
        CashSession.is_deleted == False,  # ALWAYS exclude from stats
        CashSession.status == "CLOSED",
    )
    
    result = await db.execute(stmt)
    sessions = result.scalars().all()
    
    # Calculate totals...
```

**Critical:** Statistics MUST exclude deleted sessions to maintain accuracy.

## Viewing Audit Logs

### Admin Audit Log Page

```python
# File: src/cashpilot/api/routes/admin.py
@router.get("/sessions/{session_id}/audit-logs")
async def view_audit_logs(
    request: Request,
    session_id: str,
    current_user: User = Depends(require_admin),  # Admin only
    db: AsyncSession = Depends(get_db),
):
    """View audit logs for a session (admin only)."""
    stmt = (
        select(CashSessionAuditLog)
        .where(CashSessionAuditLog.session_id == UUID(session_id))
        .order_by(CashSessionAuditLog.changed_at.desc())
    )
    
    result = await db.execute(stmt)
    audit_logs = result.scalars().all()
    
    return templates.TemplateResponse(
        request,
        "admin/audit_logs.html",
        {
            "audit_logs": audit_logs,
            "session_id": session_id,
            "current_user": current_user,
        },
    )
```

### Audit Log Template

```jinja
{# File: templates/admin/audit_logs.html #}
<div class="overflow-x-auto">
    <table class="table table-sm">
        <thead>
            <tr>
                <th>{{ _('Date/Time') }}</th>
                <th>{{ _('Action') }}</th>
                <th>{{ _('Changed By') }}</th>
                <th>{{ _('Fields Changed') }}</th>
                <th>{{ _('Reason') }}</th>
                <th>{{ _('Details') }}</th>
            </tr>
        </thead>
        <tbody>
            {% for log in audit_logs %}
            <tr>
                <td>{{ log.changed_at|format_datetime }}</td>
                <td>
                    <span class="badge badge-{{ 
                        'success' if log.action == 'RESTORE' 
                        else 'error' if log.action == 'DELETE'
                        else 'warning' 
                    }}">
                        {{ log.action }}
                    </span>
                </td>
                <td>{{ log.changed_by }}</td>
                <td>
                    <ul class="list-disc list-inside">
                        {% for field in log.changed_fields %}
                        <li class="text-xs">{{ field }}</li>
                        {% endfor %}
                    </ul>
                </td>
                <td class="text-sm">{{ log.reason or _('N/A') }}</td>
                <td>
                    <button 
                        class="btn btn-xs btn-ghost"
                        onclick="showAuditDetails('{{ log.id }}')"
                    >
                        {{ _('View Changes') }}
                    </button>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</div>
```

## Testing Audit System

### Test Audit Log Creation

```python
# File: tests/test_audit.py
@pytest.mark.asyncio
async def test_edit_closed_session_creates_audit_log(
    admin_client: AsyncClient,
    db_session: AsyncSession,
):
    """Test editing closed session creates audit log entry."""
    business = await BusinessFactory.create(db_session)
    session = await CashSessionFactory.create(
        db_session,
        business_id=business.id,
        status="CLOSED",
        final_cash=Decimal("1000000.00"),
    )
    
    response = await admin_client.post(
        f"/sessions/{session.id}/edit-closed",
        data={
            "final_cash": "1100000.00",  # Changed
            "reason": "Counted wrong, correcting",
        },
    )
    
    assert response.status_code == 302
    
    # Check audit log was created
    stmt = select(CashSessionAuditLog).where(
        CashSessionAuditLog.session_id == session.id,
        CashSessionAuditLog.action == "EDIT_CLOSED",
    )
    result = await db_session.execute(stmt)
    audit_log = result.scalar_one_or_none()
    
    assert audit_log is not None
    assert "final_cash" in audit_log.changed_fields
    assert audit_log.old_values["final_cash"] == "1000000.00"
    assert audit_log.new_values["final_cash"] == "1100000.00"
    assert audit_log.reason == "Counted wrong, correcting"
```

### Test Soft Delete

```python
@pytest.mark.asyncio
async def test_soft_delete_sets_deleted_at(
    admin_client: AsyncClient,
    db_session: AsyncSession,
):
    """Test DELETE sets deleted_at timestamp."""
    business = await BusinessFactory.create(db_session)
    session = await CashSessionFactory.create(db_session, business_id=business.id)
    
    response = await admin_client.delete(f"/sessions/{session.id}")
    
    assert response.status_code == 204
    
    await db_session.refresh(session)
    assert session.is_deleted is True
    assert session.deleted_at is not None
    assert session.deleted_by is not None
```

### Test Restore

```python
@pytest.mark.asyncio
async def test_restore_session_creates_audit_log(
    admin_client: AsyncClient,
    db_session: AsyncSession,
):
    """Test restore creates audit log entry."""
    session = await CashSessionFactory.create(
        db_session,
        is_deleted=True,
        deleted_at=now_utc(),
    )
    
    response = await admin_client.patch(f"/sessions/{session.id}/restore")
    
    assert response.status_code == 200
    
    # Check audit log
    stmt = select(CashSessionAuditLog).where(
        CashSessionAuditLog.session_id == session.id,
        CashSessionAuditLog.action == "RESTORE",
    )
    result = await db_session.execute(stmt)
    audit_log = result.scalar_one()
    
    assert audit_log.old_values["is_deleted"] is True
    assert audit_log.new_values["is_deleted"] is False
```

## Best Practices

### 1. Always Require Reason for Compliance
```python
if not reason or not reason.strip():
    raise ValidationError("Reason required for audit compliance")
```

### 2. Capture Old Values First
```python
old_values = capture_session_values(session)  # BEFORE changes
# Apply changes
new_values = capture_session_values(session)  # AFTER changes
```

### 3. Serialize Decimals
```python
def serialize_value(v):
    if isinstance(v, Decimal):
        return str(v)  # JSON-safe
    return v
```

### 4. Update Audit Metadata on Model
```python
session.last_modified_at = now_utc()
session.last_modified_by = current_user.display_name
```

### 5. Log Before Commit
```python
db.add(session)  # Changes to session
await db.commit()

audit_log = CashSessionAuditLog(...)  # Log after commit
db.add(audit_log)
await db.commit()
```

### 6. Exclude Deleted from Statistics
```python
# ALWAYS in reports/statistics
stmt = stmt.where(CashSession.is_deleted == False)
```

## Security Considerations

### 1. Audit Logs are Immutable
Never delete or edit audit log entries. They're the source of truth.

### 2. Admin-Only Access to Audit Logs
Only admins should view audit trail. Cashiers don't need this visibility.

### 3. Soft Delete is Admin-Only
Only admins can delete or restore sessions.

### 4. Preserve Deleted Metadata
Never clear `deleted_at` or `deleted_by` on restore—keep for history.

## Next Steps

- **Chapter 11 (Frontend)**: See how audit info displays in UI
- **Chapter 12 (Security)**: Understand authentication and session management
- **Chapter 13 (Testing)**: Learn audit system testing patterns

---

**Last Updated**: 2026-01-08  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
