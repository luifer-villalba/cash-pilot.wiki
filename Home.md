# Chapter 1: Overview

## What is CashPilot?

CashPilot is a **pharmacy cash register reconciliation system** designed for multi-location operations in Paraguay. It replaces manual paper-based daily reconciliation processes with automated session tracking, multi-payment method support, and comprehensive audit trails.

### The Problem

Traditional cash reconciliation involves:
- Manual tracking of initial and final cash amounts
- Paper-based recording of credit card, debit card, and bank transfers
- Manual calculation of discrepancies
- Time-consuming daily reconciliation (30+ minutes per location)
- No audit trail for changes or corrections
- Difficult to track patterns across multiple locations
- Risk of calculation errors

### The Solution

CashPilot provides:
- **Digital session tracking**: Cashiers open shifts with initial cash, track payments throughout the day, and close with automatic reconciliation
- **Multi-payment support**: Cash, credit cards, debit cards, and bank transfers tracked separately
- **Automatic calculations**: System calculates expected vs actual cash, flagging discrepancies instantly
- **Role-based access**: Admins manage users and locations; cashiers handle daily operations
- **Complete audit trail**: Every edit tracked with who, what, when, and why
- **Multi-location support**: Manage 5-6 pharmacy locations from single system
- **Real-time insights**: Dashboard shows session status, discrepancies, and trends

## Who Is It For?

### Primary Users

**Business Owners/Managers**
- Monitor cash reconciliation across multiple locations
- Review discrepancies and trends
- Manage users and assign them to specific locations
- Access comprehensive reports

**Cashiers**
- Open and close daily cash sessions
- Record all payment types throughout shift
- View their own session history
- Submit sessions for manager review

### Use Cases

1. **Daily Operations**: Cashier opens session at 8 AM with 1,000,000₲ initial cash, tracks sales all day, closes at 6 PM with automatic reconciliation
2. **Multi-Location Management**: Admin assigns 3 cashiers to Location A, 2 to Location B, monitors all sessions from dashboard
3. **Discrepancy Resolution**: System flags 15,000₲ shortage, manager reviews audit log to identify when it occurred
4. **Historical Analysis**: Generate weekly reports showing revenue trends and payment method distribution

## Core Features

### Session Management
- Create new cash sessions with initial cash amount
- Track multiple payment methods simultaneously
- Add expense and transfer line items with descriptions
- Close sessions with automatic reconciliation
- Flag sessions for manager review
- Edit closed sessions with full audit trail

### Multi-Payment Tracking
- **Cash**: Calculated as (final_cash - initial_cash) + envelope + expenses
- **Credit Cards**: Tracked separately from debit cards
- **Debit Cards**: Independent tracking
- **Bank Transfers**: Line item support with descriptions
- **Expenses**: Line item support with descriptions

### User Management
- Two roles: Admin and Cashier
- Admins can manage all users and businesses
- Cashiers can only access assigned businesses
- Password reset functionality (manual or auto-generate)
- Active/inactive user toggling

### Business Management
- Multi-location support (5-6 pharmacies)
- Assign cashiers to specific locations
- Track session counts per business
- Soft delete with restore capability

### Audit & Compliance
- Complete change history for all sessions
- Track who made changes, when, and why
- Reason required for all edits
- Audit log accessible to admins
- Soft deletes preserve data integrity

### Reporting & Analytics
- Daily revenue summaries by business
- Weekly trend analysis
- Payment method distribution
- Session statistics (open/closed counts)
- Discrepancy tracking and flagging

### Internationalization
- Spanish (Paraguay) primary language
- English fallback support
- Paraguay-specific currency formatting (dots for thousands)
- Local timezone handling (UTC-3)

## Technical Highlights

### Modern Stack
- **Backend**: FastAPI 0.128.0+ with async/await patterns
- **Database**: PostgreSQL 16+ with SQLAlchemy 2.0.35 async ORM
- **Frontend**: Server-rendered Jinja2 templates with HTMX 1.9.10 for interactivity
- **Styling**: Tailwind CSS 4.1.18 + DaisyUI 5.5.14 components
- **DevOps**: Docker containerization, Railway deployment, GitHub auto-deploy

### Production-Ready
- 167+ comprehensive tests with pytest
- Structured logging with request ID correlation
- Proper error handling and validation
- Session-based authentication
- Mobile-responsive design
- Legacy browser support (Windows 7, IE11)

### Developer-Friendly
- Application factory pattern
- Async database operations throughout
- Type hints everywhere
- Comprehensive Alembic migrations
- Makefile for common tasks
- Clear project structure

## Project Goals

### Short-Term (Q1 2026)
- ✅ Production deployment for family pharmacy business
- ✅ 5-6 locations operational
- ✅ Complete CRUD operations for all entities
- ✅ Mobile-responsive UI
- ✅ Comprehensive testing coverage
- Portfolio-ready codebase for job applications

### Long-Term (Q2-Q4 2026)
- Demonstrate senior-level backend capabilities
- Secure remote Python/FastAPI position (USD 6K+/month)
- Maintain production system for family business
- Continuous improvements based on real-world usage

## Paraguay-Specific Features

### Currency Format
- Guaraní (₲) is the local currency
- No decimal places (whole numbers only)
- Thousands separator: dot (e.g., 1.000.000₲)
- No cents/centavos

### Business Context
- Multiple pharmacy locations common in Paraguay
- Cash still dominant payment method
- Manual reconciliation traditional approach
- Bank transfers increasingly popular
- Daily settlement required by management

### Timezone
- Paraguay uses UTC-3 (no daylight saving)
- All timestamps stored in UTC, displayed in local time
- Date ranges use Paraguay local dates for filtering

## Technology Decisions

All architectural decisions documented in `/docs/architecture-decisions.md`. Key choices:

1. **FastAPI over Flask/Django**: Modern async support, automatic API docs, Pydantic validation
2. **Server-rendered over SPA**: Simpler deployment, better SEO, less complexity
3. **Session auth over JWT**: Simpler for server-rendered apps, better security for web
4. **PostgreSQL**: Robust, excellent async support, JSON column support
5. **HTMX over React**: Progressive enhancement, less JavaScript, faster development
6. **Tailwind + DaisyUI**: Rapid development, consistent design, utility-first
7. **Docker**: Consistent environments, easy deployment, reproducible builds

## Live Instance

**Production URL**: https://cash-pilot-production.up.railway.app

**Demo Credentials** (from seed data):
- Admin: `admin@example.com` / `password123`
- Cashier: `cashier1@business1.com` / `password123`

**Status**: ✅ Operational, used by family pharmacy business in Paraguay

## License & Contribution

- Private repository for family business use
- Not currently open for external contributions
- Portfolio showcase for job applications
- All code written by Luis Fernando Villalba

## Next Steps

- **New Developer?** Read Chapter 2 (Quick Start) to get running locally
- **Want Architecture Details?** Skip to Chapter 4 (Architecture)
- **Looking for API Docs?** Jump to Chapter 7 (API Reference)
- **Need Setup Help?** See Chapter 14 (Development)
- **Testing Guide?** Check Chapter 13 (Testing)
- **Deployment Help?** See Chapter 15 (Deployment)
- **Troubleshooting?** Browse Chapter 19 (Troubleshooting)
- **Quick Reference?** See Chapter 20 (Reference)

---

**Last Updated**: 2026-01-07  
**Version**: 1.0.0  
**Author**: Luis Fernando Villalba