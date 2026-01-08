# Chapter 17: Scripts

Complete guide to CashPilot's utility scripts for seeding demo data, creating users, assigning cashiers, and performing database backups/restores.

## Overview

CashPilot includes **5 essential scripts** in the `scripts/` directory:

| Script | Purpose | Safety |
|--------|---------|--------|
| `seed.py` | Populate demo data (businesses, users, sessions) | ✅ Safe (dev only) |
| `createuser.py` | CLI for creating users | ✅ Safe |
| `assign_cashiers.py` | Bulk assign cashiers to businesses | ✅ Safe |
| `backup_production.sh` | Backup Railway database | ✅ Safe (read-only) |
| `restore_to_local.sh` | Test restore locally | ✅ Safe (isolated) |
| `restore_production.sh` | Emergency restore to production | ⚠️ DANGEROUS |
| `restore_to_railway.sh` | Restore to any Railway DB | ⚠️ Use with caution |

## seed.py - Demo Data Generation

### Purpose

Populates database with realistic demo data for development and testing:

- **3 pharmacy businesses** with addresses and phone numbers
- **6 cashier users** with realistic names
- **30 days of cash sessions** with varied reconciliation outcomes
- **Non-overlapping shifts** (7am-3pm, 3pm-11pm)

### Running the Script

```bash
# Docker environment
make seed

# Or directly
docker compose exec app python -m cashpilot.scripts.seed
```

**Output:**
```
🌱 Starting CashPilot seed script...

ℹ️  Businesses already exist, skipping...
✅ Created 6 cashier users
✅ Created 180 cash sessions with reconciliation data

🎉 Seed complete!
   📊 Businesses: 3
   📊 Cash sessions: 180
   
   📈 Reconciliation outcomes:
      ✓ Perfect matches: 95
      ⚠ Shortages: 38
      📦 Surpluses: 24
      📂 Open sessions: 23
```

### Data Generated

#### Businesses

```python
# File: src/cashpilot/scripts/seed.py
businesses = [
    Business(
        name="Farmacia Central",
        address="Av. Mariscal López 1234, Asunción",
        phone="+595 21 123-4567",
        is_active=True,
    ),
    Business(
        name="Farmacia San Lorenzo",
        address="Ruta 2 Km 15, San Lorenzo",
        phone="+595 21 234-5678",
        is_active=True,
    ),
    Business(
        name="Farmacia Villa Morra",
        address="Av. San Martín 890, Villa Morra",
        phone="+595 21 345-6789",
        is_active=True,
    ),
]
```

#### Cashier Users

```python
# File: src/cashpilot/scripts/seed.py
CASHIER_POOL = [
    ("María", "González"),
    ("Juan", "Pérez"),
    ("Carmen", "Rodríguez"),
    ("Luis", "Martínez"),
    ("Ana", "Silva"),
    ("Carlos", "Benítez"),
]

# Each becomes: email = "maria.gonzalez@business.local"
# Password: "demo_hash_change_in_prod" (for demo only!)
```

#### Cash Sessions

```python
# File: src/cashpilot/scripts/seed.py
SHIFT_PATTERNS = [
    {"start_time": time(7, 0), "end_time": time(15, 0), "name": "Morning Shift"},
    {"start_time": time(15, 0), "end_time": time(23, 0), "name": "Evening Shift"},
]

# Per business: 2 shifts/day × 30 days = 60 sessions
# Total: 3 businesses × 60 = 180 sessions
# 70% closed, 30% open
```

**Realistic Data Features:**
- **Initial cash**: 200,000 - 600,000 PYG
- **Cash sales**: 300,000 - 1,500,000 PYG
- **Envelope deposits**: 50,000 - 300,000 PYG
- **Card payments**: Credit (200k-800k), Debit (100k-500k)
- **Bank transfers**: 50,000 - 300,000 PYG
- **Expenses**: 0 - 50,000 PYG (random)

### Idempotency

`seed.py` is **idempotent** - safe to run multiple times:

```python
# File: src/cashpilot/scripts/seed.py
async def seed_businesses(db: AsyncSession) -> list[Business]:
    """Create businesses (idempotent)."""
    result = await db.execute(select(Business).limit(1))
    if result.scalar_one_or_none():
        print("ℹ️  Businesses already exist, skipping...")
        result = await db.execute(select(Business))
        return list(result.scalars().all())
    
    # Create businesses...
```

### Resetting Data

```bash
# Delete all data and re-seed
make seed-reset

# Prompts: Are you sure? (yes/no): yes
```

**Warning:** This **truncates tables** (deletes all data).

## createuser.py - Interactive User Creation

### Purpose

CLI tool for creating users with role selection (Admin or Cashier).

### Running the Script

```bash
# Docker environment
make createuser

# Or directly
docker compose exec app python -m cashpilot.scripts.createuser
```

**Interactive Prompts:**
```
👤 CashPilot User Creation
==========================

Email: admin@example.com
First Name: Admin
Last Name: User
Password: ********
Confirm Password: ********

Role:
1. Admin
2. Cashier
Enter choice (1 or 2): 1

✅ User created successfully!
   Email: admin@example.com
   Role: Admin
```

### Script Implementation

```python
# File: src/cashpilot/scripts/createuser.py
import asyncio
import getpass
from uuid import uuid4

from sqlalchemy.ext.asyncio import AsyncSession

from cashpilot.core.db import AsyncSessionLocal
from cashpilot.core.security import hash_password
from cashpilot.models.user import User, UserRole


async def create_user_interactive():
    """Interactive user creation."""
    print("👤 CashPilot User Creation")
    print("==========================\n")
    
    # Get user input
    email = input("Email: ").strip()
    first_name = input("First Name: ").strip()
    last_name = input("Last Name: ").strip()
    
    # Password with confirmation
    while True:
        password = getpass.getpass("Password: ")
        confirm = getpass.getpass("Confirm Password: ")
        
        if password == confirm:
            break
        print("❌ Passwords don't match. Try again.\n")
    
    # Role selection
    print("\nRole:")
    print("1. Admin")
    print("2. Cashier")
    role_choice = input("Enter choice (1 or 2): ").strip()
    
    role = UserRole.ADMIN if role_choice == "1" else UserRole.CASHIER
    
    # Create user
    async with AsyncSessionLocal() as db:
        user = User(
            id=uuid4(),
            email=email,
            first_name=first_name,
            last_name=last_name,
            role=role,
            hashed_password=hash_password(password),
            is_active=True,
        )
        db.add(user)
        await db.commit()
    
    print(f"\n✅ User created successfully!")
    print(f"   Email: {email}")
    print(f"   Role: {role.value}")


if __name__ == "__main__":
    asyncio.run(create_user_interactive())
```

### Programmatic Usage

```python
# File: tests/test_user_creation.py
from cashpilot.scripts.createuser import create_user

async def test_create_admin():
    user = await create_user(
        email="admin@test.com",
        first_name="Test",
        last_name="Admin",
        password="securepass123",
        role=UserRole.ADMIN
    )
    
    assert user.role == UserRole.ADMIN
    assert user.is_active is True
```

## assign_cashiers.py - Bulk Business Assignment

### Purpose

Assign cashiers to businesses in bulk (for initial setup).

### Running the Script

```bash
# Docker environment
docker compose exec app python -m cashpilot.scripts.assign_cashiers
```

**Interactive Prompts:**
```
🔗 CashPilot Cashier Assignment
================================

Available Businesses:
1. Farmacia Central (abc-123)
2. Farmacia San Lorenzo (def-456)
3. Farmacia Villa Morra (ghi-789)

Available Cashiers:
1. María González (maria@business.local)
2. Juan Pérez (juan@business.local)
3. Carmen Rodríguez (carmen@business.local)

Assign cashiers to business:
Business # (1-3): 1
Cashier IDs (comma-separated): 1,2

✅ Assigned 2 cashiers to Farmacia Central
```

### Script Implementation

```python
# File: src/cashpilot/scripts/assign_cashiers.py
import asyncio
from uuid import UUID

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from cashpilot.core.db import AsyncSessionLocal
from cashpilot.models import Business, User
from cashpilot.models.user import UserRole


async def assign_cashiers_to_business(
    db: AsyncSession, 
    business_id: UUID, 
    cashier_ids: list[UUID]
):
    """Assign cashiers to a business."""
    # Fetch business
    result = await db.execute(
        select(Business).where(Business.id == business_id)
    )
    business = result.scalar_one()
    
    # Fetch cashiers
    result = await db.execute(
        select(User).where(
            User.id.in_(cashier_ids),
            User.role == UserRole.CASHIER
        )
    )
    cashiers = result.scalars().all()
    
    # Assign
    business.users.extend(cashiers)
    await db.commit()
    
    print(f"✅ Assigned {len(cashiers)} cashiers to {business.name}")


async def interactive_assignment():
    """Interactive cashier assignment."""
    async with AsyncSessionLocal() as db:
        # List businesses
        result = await db.execute(select(Business))
        businesses = result.scalars().all()
        
        print("🔗 CashPilot Cashier Assignment")
        print("================================\n")
        print("Available Businesses:")
        for i, b in enumerate(businesses, 1):
            print(f"{i}. {b.name} ({b.id})")
        
        # List cashiers
        result = await db.execute(
            select(User).where(User.role == UserRole.CASHIER)
        )
        cashiers = result.scalars().all()
        
        print("\nAvailable Cashiers:")
        for i, c in enumerate(cashiers, 1):
            print(f"{i}. {c.first_name} {c.last_name} ({c.email})")
        
        # Get input
        business_idx = int(input("\nBusiness # (1-N): ")) - 1
        cashier_input = input("Cashier IDs (comma-separated): ")
        
        cashier_indices = [int(x.strip()) - 1 for x in cashier_input.split(",")]
        
        business = businesses[business_idx]
        selected_cashiers = [cashiers[i] for i in cashier_indices]
        
        # Assign
        await assign_cashiers_to_business(
            db, 
            business.id, 
            [c.id for c in selected_cashiers]
        )


if __name__ == "__main__":
    asyncio.run(interactive_assignment())
```

## Backup Scripts

CashPilot includes **4 backup/restore scripts** for Railway deployments.

### backup_production.sh - Create Backup

```bash
# Run backup
./scripts/backup_production.sh
```

**Prerequisites:**
1. PostgreSQL 17 client installed
2. `.env.backup` file with `DATABASE_PUBLIC_URL`

**Output:**
```
🗄️  CashPilot Production Backup Script
======================================
📦 Creating backup: backups/cashpilot_20250107_120000.sql.gz
✅ Backup created successfully: 12K
📁 Location: backups/cashpilot_20250107_120000.sql.gz
🧹 Cleaning up old backups (keeping last 30 days)...
✅ Backup complete!
```

**Storage:**
- **Location**: `backups/` directory (gitignored)
- **Retention**: 30 days (automatic cleanup)
- **Format**: Compressed SQL dump (`.sql.gz`)

### restore_to_local.sh - Test Restore

```bash
# Restore backup to local Docker database
./scripts/restore_to_local.sh backups/cashpilot_20250107_120000.sql.gz
```

**Purpose:** Test backup validity before using in production.

**Requirements:**
- Docker Compose running (`make run`)
- Local database service active

**Output:**
```
🧪 CashPilot Local Restore Script
==================================

⚠️  This script is for Docker-based development only

📦 Backup file: backups/cashpilot_20250107_120000.sql.gz
🎯 Target: Local Docker database (cashpilot_dev)

🛑 Stopping app container to release database connections...
🧹 Dropping and recreating local database...
🔄 Restoring from backup...
🔎 Verifying local restore...

✅ Local restore complete!
🧪 Test your application: make run
```

### restore_to_railway.sh - Generic Railway Restore

```bash
# Restore to any Railway database
./scripts/restore_to_railway.sh \
  "postgresql://postgres:PASSWORD@HOST:PORT/railway" \
  backups/cashpilot_20250107_120000.sql.gz
```

**Purpose:** Restore to preview, staging, or test Railway databases.

**Use Cases:**
- Copy production data to staging
- Restore preview deployment
- Test migrations on copy of prod data

**Safety:** Requires manual database URL input (prevents accidental production overwrite).

### restore_production.sh - Emergency Restore

```bash
# ⚠️ DANGEROUS - Only use in emergencies
./scripts/restore_production.sh backups/cashpilot_20250107_120000.sql.gz
```

**Purpose:** Emergency restore to production after data loss or bad migration.

**Requirements:**
- `.env.backup` with `DATABASE_PUBLIC_URL`
- Production backup file

**Confirmation:**
```
⚠️  CashPilot Production Restore Script
========================================

🚨 WARNING: This will REPLACE your production database!

📦 Backup file: backups/cashpilot_20250107_120000.sql.gz
🎯 Target: PRODUCTION DATABASE

Type 'YES' to confirm restore to production: 
```

**Safety Checklist:**
- [ ] Test restore locally first (`restore_to_local.sh`)
- [ ] Verify restored data looks correct
- [ ] Confirm backup file is correct
- [ ] Notify team/users of downtime

## Backup Best Practices

### Backup Schedule

| Trigger | Frequency | Command |
|---------|-----------|---------|
| **Weekly** | Every Sunday | `./scripts/backup_production.sh` |
| **Pre-Migration** | Before `alembic upgrade` | `./scripts/backup_production.sh` |
| **Pre-Deploy** | Before merging to main | `./scripts/backup_production.sh` |

### Pre-Migration Workflow

```bash
# 1. Backup FIRST
./scripts/backup_production.sh

# 2. Verify backup succeeded
ls -lh backups/cashpilot_YYYYMMDD_HHMMSS.sql.gz

# 3. Test restore locally
./scripts/restore_to_local.sh backups/cashpilot_YYYYMMDD_HHMMSS.sql.gz
make run  # Verify data

# 4. Run migration
alembic upgrade head

# 5. If migration fails
./scripts/restore_production.sh backups/cashpilot_YYYYMMDD_HHMMSS.sql.gz
```

### Google Drive Sync (Optional)

```bash
# Install rclone
brew install rclone  # macOS
sudo apt install rclone  # Linux

# Configure Google Drive
rclone config

# Sync backups
rclone sync backups/ gdrive:CashPilot_Backups
```

## Running Scripts via Docker

All scripts can run inside Docker containers:

```bash
# Seed data
docker compose exec app python -m cashpilot.scripts.seed

# Create user
docker compose exec app python -m cashpilot.scripts.createuser

# Assign cashiers
docker compose exec app python -m cashpilot.scripts.assign_cashiers

# Or use Makefile shortcuts
make seed
make createuser
```

## Script Safety

### Safe for Production

✅ **seed.py** - Only use in development (never production!)  
✅ **createuser.py** - Safe anytime  
✅ **assign_cashiers.py** - Safe anytime  
✅ **backup_production.sh** - Read-only (safe)  
✅ **restore_to_local.sh** - Isolated environment (safe)

### Use with Caution

⚠️ **restore_to_railway.sh** - Can overwrite any Railway DB  
⚠️ **restore_production.sh** - Can destroy production data

## Troubleshooting

### "PostgreSQL client not found"

```bash
# Install PostgreSQL 17 client
sudo apt update
sudo apt install postgresql-client-17
```

### "Permission denied" on scripts

```bash
# Make scripts executable
chmod +x scripts/*.sh
```

### ".env.backup file not found"

```bash
# Create from example
cp .env.backup.example .env.backup

# Edit with your Railway database URL
nano .env.backup
```

### "Database is being accessed by other users"

```bash
# Stop app container first
docker compose stop app

# Then restore
./scripts/restore_to_local.sh backups/file.sql.gz
```

### "Seed script hangs"

```bash
# Check database is running
docker compose ps

# Restart database
docker compose restart db

# Try again
make seed
```

## Next Steps

- **Chapter 15: Deployment** - Railway setup, environment variables, health checks
- **Chapter 16: Utilities** - Structured logging, error handling, timezone helpers
- **Chapter 18: Advanced** - Cache versioning, query optimization, performance

---

**Last Updated**: 2025-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba
