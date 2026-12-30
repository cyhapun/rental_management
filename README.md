# Rental Management

> [!IMPORTANT]
> **Legacy project.** Active development continues in [Room Ledger](https://github.com/cyhapun/room-ledger). Access to the successor repository requires an invitation.
>
> This repository preserves the original application and its development history.

## Overview

Rental Management was a Vietnamese-language dashboard for the day-to-day work of running a rental property. The owner could look up a room, check the current contract, enter a meter reading and prepare a bill for the tenant.

## Project history

| Date | Milestone |
| --- | --- |
| March 2026 | The first version introduced the FastAPI application and its Vercel deployment. |
| May 2026 | Updates covered contract listings, printed invoices and tests for security helpers. |
| December 2026 | Development moved to Room Ledger. This codebase became the reference for the original workflows and MongoDB data model. |

### Successor

Room Ledger carries these workflows forward in Next.js and TypeScript with PostgreSQL. It separates monthly billing from move-out settlements, preserves invoice corrections and adds two-factor authentication and encrypted backups. The migration tools in Room Ledger read a backup of the original MongoDB collections.

## Features

- Track rooms, tenants, occupancy and rental contracts.
- Record electricity readings and include the monthly water fee in bills.
- Review payments and outstanding balances on the dashboard.
- Print invoices or download a PDF.
- Manage accounts and access through the administrator interface.

## Technology stack

| Layer | Implementation |
| --- | --- |
| Application | Python, FastAPI and Uvicorn |
| Storage | MongoDB with Motor |
| Interface | Jinja2 templates, JavaScript and CSS |
| Invoice output | HTML print templates and ReportLab PDFs |
| Security | PBKDF2 password hashes, Fernet field encryption and CSRF checks |

[main.py](main.py) registers the routes and middleware. [routers/](routers/) contains the application workflows, [schemas/](schemas/) defines inputs, and [core/](core/) provides database, security and formatting helpers. The original interface lives in [templates/](templates/) and [static/](static/).

## Local development

Use Python 3.10 or later, a local MongoDB instance and synthetic data.

From a fresh checkout, create a virtual environment and install the [dependencies](requirements.txt).

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Start MongoDB on the loopback interface. Set the following variables in the same shell. Generate the key once for a fresh database. Save it privately and reuse it whenever you reopen that database.

```bash
export MONGO_URI=mongodb://127.0.0.1:27017
export MONGO_DB=rental_history_test
export DATA_ENCRYPTION_KEY="$(python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')"
export COOKIE_SECURE=0
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [the local sign-in page](http://127.0.0.1:8000/login). On startup, the application creates indexes and bootstraps an administrator if the accounts collection is empty. Change the initial password immediately. Use the HTTP cookie setting above only for local development.

### Reference and maintenance

- Run `python -m pytest tests` to exercise the [security helpers](tests/test_security.py).
- [Utility settings](core/constants.py) define the default water fee and electricity rate. Override them with `WATER_FEE` and `PRICE_PER_KWH`.
- The [maintenance scripts](scripts/) can inspect bills, generate bills from readings and normalize historical fields. Generation and normalization write to MongoDB. Run them only against a disposable copy.
- Keep environment files, credentials, encryption keys and database exports out of version control.
