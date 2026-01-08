# Chapter 6: Database

Complete database schema, models, and relationships.

## Entity-Relationship Diagram

```
┌─────────────┐       ┌──────────────────┐       ┌─────────────┐
│   Business  │◄──────│  UserBusiness    │──────►│    User     │
│             │1     *│  (junction)      │*     1│             │
│ id          │       │ user_id (FK)     │       │ id          │
│ name        │       │ business_id (FK) │       │ email       │
│ address     │       └──────────────────┘       │ role        │
│ phone       │                                  │ hashed_pwd  │
│ is_active   │                                  └──────┬──────┘
└──────┬──────┘                                         │1
       │1                                               │
       │                                                │*
       │*                                         ┌─────┴─────────────┐
┌──────┴──────────────┐                          │   CashSession     │
│   CashSession       │                          │                   │
│                     │                          │ id                │
│ id                  │                          │ business_id (FK)  │
│ business_id (FK)────┘                          │ cashier_id (FK)───┘
│ cashier_id (FK)                                │ session_number    │
│ session_number      │                          │ status            │
│ status (enum)       │                          │ session_date      │
│ session_date        │                          │ initial_cash      │
│ initial_cash        │                          │ final_cash        │
│ final_cash          │                          │ ...               │
│ credit_card_total   │                          └────┬──────┬───────┘
│ ...                 │                               │1     │1
└──────┬──────┬───────┘                               │      │
       │1     │1                                      │*     │*
       │      │                            ┌──────────┴─┐ ┌──┴────────────┐
       │*     │*                           │TransferItem│ │  ExpenseItem  │
┌──────┴──────┴─────────────┐            │            │ │               │
│ CashSessionAuditLog        │            │ id         │ │ id            │
│                            │            │ session_id │ │ session_id    │
│ id                         │            │ amount     │ │ amount        │
│ session_id (FK)────────────┘            │ description│ │ description   │
│ user_id (FK to User)                    └────────────┘ └───────────────┘
│ action (UPDATE/DELETE/etc) │
│ field_changed              │
│ old_value                  │
│ new_value                  │
│ reason                     │
│ timestamp                  │
└────────────────────────────┘

┌──────────────────────────┐
│ DailyReconciliation      │
│                          │
│ id                       │
│ business_id (FK)─────────┘
│ reconciliation_date      │
│ total_revenue            │
│ cash_sales               │
│ card_sales               │
│ ...                      │
└────┬─────────────────────┘
     │1
     │*
┌────┴───────────────────────────────┐
│ DailyReconciliationAuditLog        │
│                                    │
│ id                                 │
│ reconciliation_id (FK)─────────────┘
│ user_id (FK to User)
│ action
│ old_value
│ new_value
│ timestamp
└────────────────────────────────────┘
```

## Models

### User

**File**: `src/cashpilot/models/user.py`

**Purpose**: System users (admins and cashiers)

```python
class UserRole(str, Enum):
    ADMIN = "ADMIN"
    CASHIER = "CASHIER"

class User(Base):
    __tablename__ = "users"
    
    # Identity
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False, index=True)
    
    # Profile
    first_name: Mapped[str] = mapped_column(String(100), nullable=False)
    last_name: Mapped[str] = mapped_column(String(100), nullable=False)
    
    # Auth
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    role: Mapped[UserRole] = mapped_column(Enum(UserRole), nullable=False, default=UserRole.CASHIER)
    
    # Status
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    
    # Timestamps
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc, onupdate=now_utc)
    
    # Relationships
    businesses: Mapped[list["Business"]] = relationship(
        secondary="user_businesses",
        back_populates="users"
    )
    cash_sessions: Mapped[list["CashSession"]] = relationship(back_populates="cashier")
```

**Indexes**:
- `ix_users_email`: Fast login lookups
- `ix_users_role`: Filter by role (admin/cashier)

### Business

**File**: `src/cashpilot/models/business.py`

**Purpose**: Physical business locations (business locations)

```python
class Business(Base):
    __tablename__ = "businesses"
    
    # Identity
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    name: Mapped[str] = mapped_column(String(200), nullable=False, index=True)
    
    # Contact
    address: Mapped[str | None] = mapped_column(String(500))
    phone: Mapped[str | None] = mapped_column(String(50))
    
    # Status
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
    session_count: Mapped[int] = mapped_column(Integer, default=0, nullable=False)
    
    # Timestamps
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc, onupdate=now_utc)
    
    # Relationships
    users: Mapped[list["User"]] = relationship(
        secondary="user_businesses",
        back_populates="businesses"
    )
    cash_sessions: Mapped[list["CashSession"]] = relationship(back_populates="business")
```

**Indexes**:
- `ix_businesses_name`: Search by name
- `ix_businesses_is_active`: Filter active locations

### UserBusiness (Junction Table)

**File**: `src/cashpilot/models/user_business.py`

**Purpose**: Many-to-many relationship between users and businesses

```python
class UserBusiness(Base):
    __tablename__ = "user_businesses"
    
    user_id: Mapped[UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), primary_key=True)
    business_id: Mapped[UUID] = mapped_column(ForeignKey("businesses.id", ondelete="CASCADE"), primary_key=True)
    assigned_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
```

**Purpose**: Controls which businesses a cashier can access

**Constraints**:
- Composite primary key (user_id, business_id)
- Cascading deletes (if user or business deleted, assignment removed)

### CashSession

**File**: `src/cashpilot/models/cash_session.py`

**Purpose**: Daily cash register session

```python
class SessionStatus(str, Enum):
    OPEN = "OPEN"
    CLOSED = "CLOSED"

class CashSession(Base):
    __tablename__ = "cash_sessions"
    
    # Identity
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    business_id: Mapped[UUID] = mapped_column(ForeignKey("businesses.id"), nullable=False, index=True)
    cashier_id: Mapped[UUID] = mapped_column(ForeignKey("users.id"), nullable=False, index=True)
    session_number: Mapped[int] = mapped_column(Integer, nullable=False)
    
    # Status
    status: Mapped[SessionStatus] = mapped_column(Enum(SessionStatus), default=SessionStatus.OPEN)
    is_flagged: Mapped[bool] = mapped_column(Boolean, default=False)
    is_deleted: Mapped[bool] = mapped_column(Boolean, default=False, index=True)
    
    # Timing
    session_date: Mapped[date] = mapped_column(Date, nullable=False, index=True)
    opened_time: Mapped[time | None] = mapped_column(Time)
    closed_time: Mapped[time | None] = mapped_column(Time)
    
    # Cash
    initial_cash: Mapped[Decimal] = mapped_column(Numeric(15, 2), nullable=False)
    final_cash: Mapped[Decimal] = mapped_column(Numeric(15, 2), nullable=True)
    envelope_amount: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    expenses: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    
    # Payment Methods
    credit_card_total: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    debit_card_total: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    bank_transfer_total: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    
    # Timestamps
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc, onupdate=now_utc)
    
    # Relationships
    business: Mapped["Business"] = relationship(back_populates="cash_sessions")
    cashier: Mapped["User"] = relationship(back_populates="cash_sessions")
    transfer_items: Mapped[list["TransferItem"]] = relationship(back_populates="session", cascade="all, delete-orphan")
    expense_items: Mapped[list["ExpenseItem"]] = relationship(back_populates="session", cascade="all, delete-orphan")
    audit_logs: Mapped[list["CashSessionAuditLog"]] = relationship(back_populates="session", cascade="all, delete-orphan")
```

**Key Indexes**:
- `ix_cash_sessions_business_id`: Filter by business
- `ix_cash_sessions_cashier_id`: Filter by cashier
- `ix_cash_sessions_session_date`: Filter by date
- `ix_cash_sessions_is_deleted`: Exclude deleted sessions

**Unique Constraint**: (business_id, session_number) - Each business has sequential session numbers

### TransferItem

**File**: `src/cashpilot/models/transfer_item.py`

**Purpose**: Bank transfer line items

```python
class TransferItem(Base):
    __tablename__ = "transfer_items"
    
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    session_id: Mapped[UUID] = mapped_column(ForeignKey("cash_sessions.id", ondelete="CASCADE"), nullable=False, index=True)
    description: Mapped[str] = mapped_column(String(200), nullable=False)
    amount: Mapped[Decimal] = mapped_column(Numeric(15, 2), nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    
    session: Mapped["CashSession"] = relationship(back_populates="transfer_items")
```

**Example**: "Hospital Regional - Invoice #1234", 500,000₲

### ExpenseItem

**File**: `src/cashpilot/models/expense_item.py`

**Purpose**: Expense line items (cash paid from register)

```python
class ExpenseItem(Base):
    __tablename__ = "expense_items"
    
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    session_id: Mapped[UUID] = mapped_column(ForeignKey("cash_sessions.id", ondelete="CASCADE"), nullable=False, index=True)
    description: Mapped[str] = mapped_column(String(200), nullable=False)
    amount: Mapped[Decimal] = mapped_column(Numeric(15, 2), nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    
    session: Mapped["CashSession"] = relationship(back_populates="expense_items")
```

**Example**: "Electricity bill - ANDE", 50,000₲

### CashSessionAuditLog

**File**: `src/cashpilot/models/cash_session_audit_log.py`

**Purpose**: Track all changes to sessions

```python
class CashSessionAuditLog(Base):
    __tablename__ = "cash_session_audit_logs"
    
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    session_id: Mapped[UUID] = mapped_column(ForeignKey("cash_sessions.id", ondelete="CASCADE"), nullable=False, index=True)
    user_id: Mapped[UUID] = mapped_column(ForeignKey("users.id"), nullable=False)
    
    action: Mapped[str] = mapped_column(String(50), nullable=False)  # UPDATE, DELETE, CLOSE, FLAG
    field_changed: Mapped[str | None] = mapped_column(String(100))
    old_value: Mapped[str | None] = mapped_column(Text)
    new_value: Mapped[str | None] = mapped_column(Text)
    reason: Mapped[str] = mapped_column(Text, nullable=False)
    
    timestamp: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc, index=True)
    
    session: Mapped["CashSession"] = relationship(back_populates="audit_logs")
    user: Mapped["User"] = relationship()
```

**Actions**: UPDATE, DELETE, CLOSE, FLAG, UNFLAG, RESTORE

### DailyReconciliation

**File**: `src/cashpilot/models/daily_reconciliation.py`

**Purpose**: Aggregated daily summary per business

```python
class DailyReconciliation(Base):
    __tablename__ = "daily_reconciliations"
    
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    business_id: Mapped[UUID] = mapped_column(ForeignKey("businesses.id"), nullable=False, index=True)
    reconciliation_date: Mapped[date] = mapped_column(Date, nullable=False, index=True)
    
    # Revenue
    total_revenue: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    cash_sales: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    credit_card_sales: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    debit_card_sales: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    bank_transfer_sales: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    
    # Discrepancy
    total_discrepancy: Mapped[Decimal] = mapped_column(Numeric(15, 2), default=Decimal("0.00"))
    sessions_count: Mapped[int] = mapped_column(Integer, default=0)
    
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    updated_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc, onupdate=now_utc)
    
    business: Mapped["Business"] = relationship()
    audit_logs: Mapped[list["DailyReconciliationAuditLog"]] = relationship(cascade="all, delete-orphan")
```

**Unique Constraint**: (business_id, reconciliation_date) - One summary per business per day

### DailyReconciliationAuditLog

**File**: `src/cashpilot/models/daily_reconciliation_audit_log.py`

**Purpose**: Track changes to daily reconciliation

```python
class DailyReconciliationAuditLog(Base):
    __tablename__ = "daily_reconciliation_audit_logs"
    
    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    reconciliation_id: Mapped[UUID] = mapped_column(ForeignKey("daily_reconciliations.id", ondelete="CASCADE"), nullable=False, index=True)
    user_id: Mapped[UUID] = mapped_column(ForeignKey("users.id"), nullable=False)
    
    action: Mapped[str] = mapped_column(String(50), nullable=False)
    old_value: Mapped[str | None] = mapped_column(Text)
    new_value: Mapped[str | None] = mapped_column(Text)
    timestamp: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=now_utc)
    
    reconciliation: Mapped["DailyReconciliation"] = relationship(back_populates="audit_logs")
    user: Mapped["User"] = relationship()
```

## Pydantic Schemas

### Validation Strategy

**Pattern**: Create / Read / Update separation

**File**: `src/cashpilot/models/<entity>_schemas.py`

### User Schemas

```python
class UserCreate(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=128)
    first_name: str = Field(min_length=1, max_length=100)
    last_name: str = Field(min_length=1, max_length=100)
    role: UserRole = UserRole.CASHIER

class UserResponse(BaseModel):
    id: UUID
    email: str
    first_name: str
    last_name: str
    role: UserRole
    is_active: bool
    created_at: datetime
    
    model_config = ConfigDict(from_attributes=True)

class UserWithBusinessesResponse(UserResponse):
    businesses: list["BusinessRead"]
```

### CashSession Schemas

```python
class CashSessionCreate(BaseModel):
    business_id: UUID
    session_date: date
    initial_cash: Decimal = Field(ge=0)
    opened_time: time | None = None
    expenses: Decimal = Field(ge=0, default=Decimal("0.00"))

class CashSessionRead(BaseModel):
    id: UUID
    business_id: UUID
    cashier_id: UUID
    session_number: int
    status: SessionStatus
    is_flagged: bool
    session_date: date
    opened_time: time | None
    closed_time: time | None
    initial_cash: Decimal
    final_cash: Decimal | None
    envelope_amount: Decimal
    expenses: Decimal
    credit_card_total: Decimal
    debit_card_total: Decimal
    bank_transfer_total: Decimal
    created_at: datetime
    updated_at: datetime
    
    # Nested
    business: "BusinessRead"
    cashier: "UserResponse"
    
    model_config = ConfigDict(from_attributes=True)

class CashSessionUpdate(BaseModel):
    final_cash: Decimal | None = Field(ge=0, default=None)
    credit_card_total: Decimal | None = Field(ge=0, default=None)
    # ... other optional fields
```

## Database Migrations

### Alembic Setup

**Config**: `alembic.ini`

```ini
[alembic]
script_location = alembic
sqlalchemy.url = postgresql+psycopg2://localhost/cashpilot_dev

[loggers]
keys = root,sqlalchemy,alembic
...
```

**Environment**: `alembic/env.py`

```python
from cashpilot.core.db import Base
from cashpilot.models import *  # Import all models

target_metadata = Base.metadata

def run_migrations_online():
    connectable = engine_from_config(
        config.get_section(config.config_ini_section),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
            render_as_batch=True,  # SQLite compat
        )
        with context.begin_transaction():
            context.run_migrations()
```

### Common Migration Commands

```bash
# Create new migration
alembic revision --autogenerate -m "Add expense_items table"

# Apply migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# Show current version
alembic current

# Show migration history
alembic history
```

### Migration Best Practices

1. **Always review auto-generated migrations**
2. **Add data migrations separately** (update existing rows)
3. **Use `batch` mode** for ALTER TABLE in SQLite
4. **Test rollback** before deploying
5. **Never edit applied migrations** (create new one)

## Database Constraints

### Foreign Key Cascades

**CASCADE DELETE**: When parent deleted, children deleted
- `transfer_items.session_id → cash_sessions.id`
- `expense_items.session_id → cash_sessions.id`
- `audit_logs.session_id → cash_sessions.id`

**NO CASCADE**: Prevent deletion if children exist
- `cash_sessions.business_id → businesses.id` (can't delete business with sessions)

### Check Constraints

```python
# Enforce positive amounts
CheckConstraint("initial_cash >= 0", name="check_initial_cash_positive")
CheckConstraint("final_cash >= 0", name="check_final_cash_positive")

# Ensure closed sessions have final_cash
CheckConstraint(
    "(status = 'OPEN') OR (status = 'CLOSED' AND final_cash IS NOT NULL)",
    name="check_closed_has_final_cash"
)
```

### Unique Constraints

```python
# One session number per business
UniqueConstraint("business_id", "session_number", name="uq_business_session_number")

# One daily reconciliation per business per day
UniqueConstraint("business_id", "reconciliation_date", name="uq_business_date")

# One user-business assignment
UniqueConstraint("user_id", "business_id", name="uq_user_business")
```

## Query Patterns

### Common Queries

**Get sessions for business**:
```python
result = await db.execute(
    select(CashSession)
    .options(
        selectinload(CashSession.cashier),
        selectinload(CashSession.transfer_items),
        selectinload(CashSession.expense_items)
    )
    .where(
        CashSession.business_id == business_id,
        CashSession.is_deleted == False
    )
    .order_by(CashSession.session_date.desc())
)
sessions = result.scalars().all()
```

**Get user with businesses**:
```python
result = await db.execute(
    select(User)
    .options(selectinload(User.businesses))
    .where(User.id == user_id)
)
user = result.scalar_one()
```

**Aggregate daily revenue**:
```python
result = await db.execute(
    select(
        func.date(CashSession.session_date).label("date"),
        func.sum(
            CashSession.initial_cash + 
            (CashSession.final_cash - CashSession.initial_cash) +
            CashSession.envelope_amount + 
            CashSession.expenses
        ).label("total_revenue")
    )
    .where(
        CashSession.business_id == business_id,
        CashSession.status == SessionStatus.CLOSED
    )
    .group_by("date")
    .order_by("date")
)
```

## Timezone Handling

**Rule**: Store UTC, display local

**Storage**:
```python
created_at: Mapped[datetime] = mapped_column(
    DateTime(timezone=True),  # Stores with timezone info
    default=now_utc           # Always UTC
)
```

**Display**:
```python
from cashpilot.utils.datetime import to_local

local_time = to_local(session.created_at)  # Convert to Paraguay time (UTC-3)
```

**Date Filters** (use local dates):
```python
from cashpilot.utils.datetime import today_local

today = today_local()  # 2026-01-08 in Paraguay
sessions = await db.execute(
    select(CashSession).where(CashSession.session_date == today)
)
```

## Next Steps

- **API Reference**: Chapter 7 documents all endpoints
- **Business Logic**: Chapter 8 explains calculation formulas
- **Testing Database**: Chapter 13 covers test fixtures

---

**Last Updated**: 2026-01-08  
**Total Tables**: 10  
**Total Models**: 10 ORM + 20 Pydantic schemas
