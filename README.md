# MASKX – Smart Data Masking System for PII Protection

> **Protect sensitive data at query time — without changing the original data.**

MASKX is a database-aware data protection system designed to discover sensitive information in banking databases and enforce role-based, policy-driven masking when users execute queries.

It connects to existing databases, identifies potentially sensitive columns, classifies them, evaluates user permissions and masking policies, and controls the data returned by queries. The original banking records remain unchanged.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Proposed Solution](#3-proposed-solution)
4. [Project Evolution and Phase History](#4-project-evolution-and-phase-history)
5. [Features and Capabilities](#5-features-and-capabilities)
6. [System Architecture](#6-system-architecture)
7. [Technology Stack](#7-technology-stack)
8. [Database Architecture](#8-database-architecture)
9. [PII Detection and Classification](#9-pii-detection-and-classification)
10. [Authentication and Role-Based Access](#10-authentication-and-role-based-access)
11. [Dynamic Data Masking](#11-dynamic-data-masking)
12. [Policy Management Engine](#12-policy-management-engine)
13. [SQL Validation and Query Execution](#13-sql-validation-and-query-execution)
14. [Audit Logging](#14-audit-logging)
15. [Risk Scoring and Adaptive Enforcement](#15-risk-scoring-and-adaptive-enforcement)
16. [Frontend and Dashboard](#16-frontend-and-dashboard)
17. [Project Directory Structure](#17-project-directory-structure)
18. [Environment Configuration](#18-environment-configuration)
19. [Installation and Setup](#19-installation-and-setup)
20. [Running the Application](#20-running-the-application)
21. [API Documentation](#21-api-documentation)
22. [Testing and Validation](#22-testing-and-validation)
23. [Security Architecture](#23-security-architecture)
24. [Data Protection and Safety Rules](#24-data-protection-and-safety-rules)
25. [Current Project Status](#25-current-project-status)
26. [Known Limitations and Pending Work](#26-known-limitations-and-pending-work)
27. [Future Enhancements](#27-future-enhancements)
28. [Troubleshooting](#28-troubleshooting)
29. [Contributing](#29-contributing)
30. [Project Information](#30-project-information)

---

## 1. Project Overview

MASKX – Smart Data Masking System for PII Protection is a database-agnostic data protection project focused on securing sensitive information stored in banking databases.

Traditional database access controls often provide access at the database, table, or application level. However, users with legitimate access to a table may not need to see every sensitive field in its original form.

For example:

- An Analyst may need to view customer records but not complete account numbers.
- A Support user may need to verify a customer's identity without seeing the complete personal information.
- An Administrator may manage access policies and review security activity.

MASKX introduces a controlled query execution layer between the application user and the target database.

### Core principle

**Read the original data, evaluate access, transform the returned result, and preserve the original database records.**

The system is designed to support:

- Automated sensitive-column discovery.
- PII classification and metadata tagging.
- Role-based access control.
- Policy-driven dynamic masking.
- SQL validation and controlled execution.
- Query auditing.
- Risk-based security decisions.
- Administrative monitoring.

---

## 2. Problem Statement

Banking databases contain highly sensitive information, including:

- Customer names.
- Email addresses.
- Phone numbers.
- Residential addresses.
- Account numbers.
- Financial information.
- Identity-related information.

Providing unrestricted access to these fields increases the possibility of accidental exposure, insider misuse, and unauthorized data access.

Traditional approaches may rely on static masking, duplicated databases, or application-specific filtering. These approaches can be difficult to maintain across multiple database systems.

### Main challenges

1. Sensitive fields are not always identified or documented.
2. Different users require different levels of access.
3. Static masking does not always support context-specific permissions.
4. Multiple database systems require consistent protection.
5. Query activity must be recorded without exposing sensitive values in logs.
6. Repeated or unusual access patterns need additional security controls.

MASKX addresses these challenges through a centralized query-time data protection architecture.

---

## 3. Proposed Solution

MASKX provides an application-level security layer that evaluates database queries before returning their results.

### High-level workflow

1. A user authenticates with the application.
2. The system identifies the user's role and permissions.
3. The user submits a database query.
4. The SQL validation layer parses and validates the query.
5. The system identifies referenced tables and columns.
6. Sensitive-column metadata and masking policies are evaluated.
7. Risk evaluation determines whether additional restrictions are required.
8. The query is either allowed, restricted, masked, or denied.
9. Permitted results are transformed before being returned to the frontend.
10. Security-relevant activity is recorded in the audit system.

The original target database is not updated by the masking process.

---

## 4. Project Evolution and Phase History

MASKX was developed incrementally. Each phase introduced a specific part of the security architecture.

### Phase 0 – Dataset Inspection

**Objective:** Understand the supplied banking dataset before implementation.

Work completed:

- Inspected the supplied dataset and database files.
- Identified the available database structures and tables.
- Reviewed candidate sensitive columns.
- Classified candidate fields into sensitivity categories.
- Prepared the initial dataset inspection report.
- Identified the original dataset as read-only input.
- Planned separate locations for target databases and application metadata.

The initial inspection identified approximately 55 candidate sensitive columns mapped to classifications such as `PII_HIGH` and `FINANCIAL_CONFIDENTIAL`.

**Report:** `PHASE_0_DATASET_REPORT.md`

### Phase 1 – Project Structure and Foundation

**Objective:** Establish the frontend, backend, configuration, and development environment.

Work completed:

- Created the React and TypeScript frontend structure.
- Created the FastAPI backend structure.
- Added application configuration and logging foundations.
- Added request identification and safe access logging middleware.
- Added the initial health endpoint.
- Added placeholder pages and frontend layout.
- Prepared environment configuration using `.env.example`.
- Added scripts for development and test execution.

At this stage, the scanner, masking engine, authentication, risk engine, and database integration were not yet implemented.

### Phase 2 – Database Integration and Metadata Foundation

**Objective:** Establish controlled connections to the target databases and create a separate metadata database.

Work completed:

- Integrated SQLite target database configuration.
- Integrated PostgreSQL target database configuration.
- Implemented database connection handling.
- Created a dedicated PostgreSQL read-only role named `maskx_reader`.
- Applied least-privilege database permissions.
- Restricted the role from superuser privileges.
- Configured read-only transaction behavior and connection safeguards.
- Added metadata database initialization.
- Added metadata tables for application credentials, users, database connections, and schema versioning.
- Seeded the application user records.
- Added interactive password setup using bcrypt hashing.

The PostgreSQL role was configured with database connection permissions, schema usage, and SELECT permissions for the required tables.

The metadata database is separate from the banking databases.

**Metadata database:** `data/maskx_meta.db`

### Phase 3 – Automated Sensitive-Column Scanner

**Objective:** Discover and classify potentially sensitive columns.

Work completed:

- Implemented the scanner service.
- Added schema metadata inspection.
- Added sensitive-column discovery.
- Added column classification and tagging.
- Added scan execution tracking.
- Added scan metadata storage.
- Added API endpoints for scan operations and sensitive-column retrieval.
- Updated metadata schema to version 2.
- Added `scan_runs` and `column_tags` metadata structures.
- Added scanner tests and regression tests.

The scanner provides metadata about sensitive columns without modifying the original target data.

### Phase 4A – Policy Architecture

**Objective:** Establish a structured, versioned policy system for data masking.

Work completed:

- Designed the masking-policy data model.
- Added `masking_policies`.
- Added `masking_policy_versions`.
- Added policy version history.
- Added database indexes and triggers.
- Introduced append-only protection for policy version history.
- Added policy validation and fail-closed behavior.
- Established severity-before-priority evaluation semantics.
- Implemented the policy architecture as an additive metadata schema migration.

The Phase 4A implementation introduced schema version 3 in the code migration history.

The live metadata database was separately reported as remaining at schema version 2 at that stage; migration was not automatically applied to it.

### Phase 4B – Dynamic Masking and Controlled Query Execution

**Objective:** Integrate masking policies into the query execution pipeline.

The approved Phase 4B implementation was delivered incrementally.

Work completed across Phase 4B.1–4B.6:

- Implemented the core masking functionality.
- Integrated masking policies into query evaluation.
- Added SQLGlot-based SQL parsing and lineage analysis.
- Added controlled query execution.
- Added exact-plan execution safeguards.
- Added read-only database execution controls.
- Added positional result masking.
- Added query resource limits.
- Added sanitized error handling.
- Added audit logging integration.
- Added administrative audit APIs.
- Added audit dashboard functionality.
- Added filtering, searching, pagination, and audit-detail viewing.
- Added regression and security tests.

#### Controlled query execution

The execution pipeline was designed to validate a query and execute the validated query plan rather than accepting an independently modified query after validation.

#### Positional masking

Masking is applied to the returned result using the validated result-column mapping. This helps prevent incorrect masking when result columns are reordered or have different names.

#### Audit dashboard

The administrative audit interface supports:

- Audit record listing.
- Filtering.
- Searching.
- Pagination.
- Detailed record inspection.

The audit interface is read-only. It does not expose raw SQL parameters or sensitive values.

### Phase 4C – Risk Scoring and Adaptive Enforcement

**Objective:** Introduce risk-aware query restrictions.

#### Phase 4C.1 – Risk Event Foundation

Work completed:

- Added the `risk_events` metadata structure.
- Added event validation.
- Added append-only and duplicate-prevention protections.
- Added post-audit risk-event generation.
- Added event types:
  - `QUERY_SUCCESS`
  - `QUERY_DENIED`
  - `SENSITIVE_DATA_ACCESS`
  - `BULK_DATA_REQUEST`
- Added safeguards to avoid storing sensitive values in risk events.

The risk-event implementation introduced schema version 5 in the code migration history.

The live database was reported as remaining at schema version 4 at that stage.

#### Phase 4C.2 – Risk Scoring

Implemented risk evaluation using a rolling 24-hour UTC window.

Recorded scoring rules included:

| Risk signal               | Score contribution |
| ------------------------- | -----------------: |
| Bulk data request         |                +30 |
| Sensitive data access     |                +25 |
| Repeated query denials    |                +20 |
| Suspicious access pattern |                +15 |
| Unusual access time       |                +10 |

Repeated-denial detection included a threshold of three distinct denied executions within 60 minutes.

Risk levels:

| Risk score | Risk level |
| ---------- | ---------- |
| 0–29       | LOW        |
| 30–59      | MEDIUM     |
| 60–100     | HIGH       |

The risk engine evaluates accumulated security events rather than relying only on a single query.

#### Phase 4C.3 – Adaptive Enforcement

The system connects risk levels to query enforcement decisions.

| Risk level | Enforcement                                    |
| ---------- | ---------------------------------------------- |
| LOW        | Normal RBAC and masking-policy enforcement     |
| MEDIUM     | FULL_MASK applied to all returned columns      |
| HIGH       | Query blocked before target database execution |

Security decisions are designed to fail closed. Administrative role membership does not provide an automatic bypass of high-risk enforcement.

#### Phase 4C.4–4C.6 – Risk Monitoring and Detection Extensions

Subsequent work extended the risk monitoring and detection architecture.

The recorded implementation history includes:

- Risk-monitoring enhancements.
- Shadow detection components.
- Monitoring panels.
- Additional security regression coverage.
- Explicit handling of detector results.
- Schema version 7 code baseline.

The Phase 4C.6.1.2 and Phase 4C.6.1.3 implementation reports recorded no metadata migration or live database change for those increments.

The exact active behavior of each detector should be checked against the retained source code before describing it as an enforcement rule. Shadow detection and monitoring must not be confused with an automatically enforced production block.

---

## 5. Features and Capabilities

The project implementation history includes the following capabilities.

### 5.1 Automated PII Discovery

- Inspects database schema metadata.
- Identifies candidate sensitive columns.
- Stores column classification metadata.
- Tracks scan executions.
- Supports reviewing detected sensitive columns.

### 5.2 Dynamic Data Masking

- Applies masking at query execution time.
- Uses policy and role information.
- Transforms returned results.
- Preserves the original stored records.

### 5.3 Role-Based Access Control

- Associates application users with roles.
- Uses role information during policy evaluation.
- Supports different data access levels.
- Enforces restrictions independently of frontend visibility.

### 5.4 Policy Management

- Stores masking policies.
- Maintains policy versions.
- Uses severity and priority evaluation rules.
- Supports fail-closed policy decisions.
- Preserves policy history.

### 5.5 SQL Validation

- Uses SQLGlot for SQL parsing and lineage analysis.
- Validates queries before execution.
- Uses controlled execution plans.
- Applies read-only database restrictions.
- Enforces resource limits.

### 5.6 Audit Logging

- Records query outcomes and security-relevant activity.
- Records denied queries.
- Supports audit search and filtering.
- Provides administrative audit inspection.
- Avoids exposing raw sensitive values and SQL parameters in the audit interface.

### 5.7 Risk Scoring

- Evaluates recent security events.
- Uses a 24-hour UTC scoring window.
- Detects repeated denials and other risk signals.
- Classifies activity into LOW, MEDIUM, and HIGH risk levels.

### 5.8 Adaptive Enforcement

- Applies normal role and policy rules for LOW risk.
- Applies FULL_MASK for MEDIUM risk.
- Blocks HIGH-risk queries before database execution.

### 5.9 Monitoring

- Includes risk-monitoring and shadow-detection development.
- Includes monitoring panels introduced in later Phase 4C increments.
- Keeps monitoring and enforced security decisions conceptually separate.

---

## 6. System Architecture

MASKX uses a layered architecture.

```text
                 ┌─────────────────────────┐
                 │       User / Admin      │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │   React + TypeScript    │
                 │      Frontend           │
                 └────────────┬────────────┘
                              │ HTTP / REST
                              ▼
                 ┌─────────────────────────┐
                 │       FastAPI           │
                 │      Backend API        │
                 └────────────┬────────────┘
                              │
              ┌───────────────┼────────────────┐
              │               │                │
              ▼               ▼                ▼
       ┌────────────┐  ┌─────────────┐  ┌─────────────┐
       │ Auth / RBAC│  │ SQL Parser  │  │ Risk Engine │
       └────────────┘  └──────┬──────┘  └─────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Policy Engine   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Masking Engine  │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Query Execution │
                    │  Read-only      │
                    └────────┬────────┘
                             │
                   ┌─────────┴─────────┐
                   ▼                   ▼
          ┌────────────────┐  ┌────────────────┐
          │ SQLite Banking │  │ PostgreSQL     │
          │ Database       │  │ Banking DB     │
          └────────────────┘  └────────────────┘

                             │
                             ▼
                    ┌─────────────────┐
                    │ Audit / Metadata│
                    │ SQLite Database │
                    └─────────────────┘
```

The diagram represents the intended application architecture and the implementation areas developed across the recorded phases. It is not a claim that every component is currently deployed or active in a production environment.

---

## 7. Technology Stack

| Layer              | Technology        |
| ------------------ | ----------------- |
| Frontend           | React 19          |
| Language           | TypeScript        |
| Build tool         | Vite              |
| Styling            | Tailwind CSS 3.4  |
| Routing            | React Router      |
| Charts             | Recharts          |
| Icons              | Lucide React      |
| Backend            | Python            |
| API framework      | FastAPI           |
| ORM                | SQLAlchemy 2      |
| Validation         | Pydantic 2        |
| Configuration      | pydantic-settings |
| SQL parsing        | SQLGlot           |
| Authentication     | PyJWT             |
| Password hashing   | bcrypt            |
| Target database 1  | SQLite            |
| Target database 2  | PostgreSQL        |
| Metadata database  | SQLite            |
| Testing – backend  | pytest            |
| Testing – frontend | Vitest            |

---

## 8. Database Architecture

MASKX separates the banking data from its internal application metadata.

### 8.1 SQLite Banking Database

- Existing supplied banking database.
- Used as a target data source.
- Intended to be accessed through controlled read-only connections.
- Original supplied dataset is preserved.

### 8.2 PostgreSQL Banking Database

- Existing PostgreSQL banking database.
- Used as another target database source.
- Configured for a dedicated least-privilege reader role.
- The application is not intended to use a PostgreSQL superuser for normal target-data access.

### 8.3 MASKX Metadata Database

Location:

`data/maskx_meta.db`

The metadata database stores MASKX application information, including:

- Application users and credentials.
- Database connection descriptors.
- Schema version information.
- Sensitive-column tags.
- Scan execution records.
- Masking policies.
- Policy version history.
- Audit records.
- Risk events.

The metadata schema evolved during development. The current restored code baseline reports schema version 7. The live metadata database version must be checked independently before running migrations.

### 8.4 Database separation

| Database              | Responsibility                                                |
| --------------------- | ------------------------------------------------------------- |
| SQLite banking DB     | Target banking data                                           |
| PostgreSQL banking DB | Target banking data                                           |
| `maskx_meta.db`       | MASKX users, configuration, policies, audit and risk metadata |

The metadata database must not point to the same file as the SQLite banking database.

---

## 9. PII Detection and Classification

PII means Personally Identifiable Information: data that can identify or help identify an individual.

Examples include:

- Full name.
- Email address.
- Phone number.
- Address.
- Identity-related information.

Financially confidential data may include:

- Bank account numbers.
- Transaction-related information.
- Other confidential banking fields.

### Classification examples

| Classification           | Meaning                               |
| ------------------------ | ------------------------------------- |
| `PII_HIGH`               | Highly sensitive personal information |
| `FINANCIAL_CONFIDENTIAL` | Confidential financial information    |

The scanner inspects schema information and records classifications in metadata.

The initial dataset review identified approximately 55 candidate sensitive columns. This was an initial candidate mapping, not a claim that every possible PII value is automatically detected in every database.

---

## 10. Authentication and Role-Based Access

MASKX uses application-level authentication and role-based authorization.

### Authentication

The recorded implementation includes:

- Password-based login.
- JWT-based authentication.
- bcrypt password hashing.
- Application user records in the metadata database.
- Role information associated with users.

### Role-based access

The role is used when evaluating access to sensitive columns and masking policies.

A role does not automatically grant access to every field in a database.

The restored project baseline uses password-only authentication. MFA work was subsequently archived and rolled back; MFA is not part of the current active baseline.

---

## 11. Dynamic Data Masking

Dynamic masking transforms query results before they are returned to the user.

It does not overwrite the original database value.

### Masking approaches in the project design

| Masking method | Description                            | Example            |
| -------------- | -------------------------------------- | ------------------ |
| FULL_MASK      | Hides the complete value               | `********`         |
| PARTIAL_MASK   | Shows only selected characters         | `XXXXXX1234`       |
| EMAIL masking  | Hides part of an email address         | `v***@example.com` |
| HASH           | Produces a one-way hash representation | `a94a8fe5...`      |

The exact masking behavior depends on the configured policy and field type.

### Example

Original database value:

`987654321012`

Masked result:

`XXXXXXXX9012`

The original database value remains unchanged.

### Important implementation principle

Masking is applied to the returned query result, not by updating the banking database.

---

## 12. Policy Management Engine

The policy engine determines how sensitive fields should be handled.

The policy architecture includes:

- Masking policy records.
- Policy version history.
- Policy validation.
- Severity and priority evaluation.
- Fail-closed behavior.
- Append-only policy version history protections.

### Policy evaluation

The policy engine evaluates applicable policies before the query result is returned.

Where multiple policies apply, the implementation establishes severity-before-priority evaluation semantics.

This provides a consistent decision process rather than relying on frontend-only restrictions.

---

## 13. SQL Validation and Query Execution

MASKX uses SQLGlot for SQL parsing and lineage analysis.

The query execution architecture is designed to ensure that queries are validated before execution.

### Main responsibilities

- Parse SQL statements.
- Identify referenced tables and columns.
- Analyze column lineage.
- Evaluate sensitive-column metadata.
- Apply policy decisions.
- Execute through a controlled read-only path.
- Transform results before returning them.
- Enforce query resource limits.
- Return sanitized errors.

### Security considerations

- Validation and execution must refer to the same validated query plan.
- Target database connections should use read-only permissions.
- Query execution should not expose raw database credentials.
- Sensitive query parameters should not be exposed in audit output.
- High-risk enforcement must occur before target database execution.

---

## 14. Audit Logging

Audit logging provides a record of security-relevant activity.

The recorded audit implementation includes:

- Successful query activity.
- Denied query activity.
- Actor information.
- Database connection context.
- Execution outcome.
- Execution duration.
- Row-count information where applicable.
- Policy and enforcement context.

### Example historical audit records

During testing, the metadata database contained examples of:

- A successful query execution with one returned row and an execution duration of approximately 83 ms.
- A denied query recorded with the reason `SQL_POLICY_DENIED`.
- An enforcement context containing `risk_floor = MASK` and reason `SERVER_FLOOR`.

These are historical test records, not a statement about the current live database contents.

### Audit dashboard

The recorded administrative audit dashboard work includes:

- Audit listing.
- Filtering.
- Searching.
- Pagination.
- Detailed record viewing.

The interface is intended to be read-only and does not expose raw SQL parameters or PII values.

---

## 15. Risk Scoring and Adaptive Enforcement

Risk scoring evaluates recent activity to determine whether additional restrictions are necessary.

### Risk evaluation window

The recorded implementation uses a rolling 24-hour UTC window.

### Risk signals

| Signal                    | Score |
| ------------------------- | ----: |
| Bulk data request         |   +30 |
| Sensitive data access     |   +25 |
| Repeated query denials    |   +20 |
| Suspicious access pattern |   +15 |
| Unusual access time       |   +10 |

Repeated query denial detection uses a threshold of three distinct denied executions within 60 minutes.

### Risk levels

| Score  | Classification |
| ------ | -------------- |
| 0–29   | LOW            |
| 30–59  | MEDIUM         |
| 60–100 | HIGH           |

### Adaptive enforcement rules

**LOW**

- Normal role-based access.
- Normal masking-policy evaluation.

**MEDIUM**

- FULL_MASK applied to all returned columns.

**HIGH**

- Query blocked before execution against the target database.

The enforcement architecture is designed to fail closed. An administrator role does not automatically bypass a high-risk decision.

### Shadow detection and monitoring

Later Phase 4C increments introduced shadow detector and monitoring-panel work.

A shadow detector can observe and report a condition without necessarily enforcing a block. Therefore, monitoring results must be distinguished from active enforcement decisions.

---

## 16. Frontend and Dashboard

The frontend uses React 19, TypeScript, Vite, Tailwind CSS, React Router, Recharts, and Lucide React.

The project frontend development history includes:

- Application layout.
- Navigation and page structure.
- Authentication-related UI.
- Dashboard and monitoring work.
- Sensitive-column and scanner-related interface work.
- Policy-related interface work.
- Audit dashboard.
- Risk-monitoring panels.

The frontend communicates with the backend through HTTP API requests.

The frontend is not the security boundary. Authorization, masking, query validation, and risk enforcement must be performed by the backend.

---

## 17. Project Directory Structure

The initial project structure was organized as follows. The actual repository may contain additional implementation files and tests added during later phases.

```text
MASKX/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── config/
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   │   ├── scanner/
│   │   │   ├── masking/
│   │   │   ├── risk/
│   │   │   └── database/
│   │   ├── utils/
│   │   └── main.py
│   │
│   ├── tests/
│   └── requirements.txt
│
├── data/
│   └── maskx_meta.db
│
├── Dataset/
│
├── docs/
│   ├── ARCHITECTURE.md
│   └── PHASE_2C_REPORT.md
│
├── scripts/
│   ├── run_backend.ps1
│   ├── run_frontend.ps1
│   └── run_tests.ps1
│
├── PHASE_0_DATASET_REPORT.md
├── .env.example
├── .gitignore
└── README.md
```

---

## 18. Environment Configuration

Backend configuration is loaded from environment variables.

Create the environment file:

```powershell
Copy-Item .env.example .env
```

Generate secure random values where required:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Configure the generated values in `.env`.

### Important configuration rules

- `.env` must remain git-ignored.
- Never commit database passwords, JWT secrets, or HMAC secrets.
- Never place secrets in frontend `VITE_*` variables.
- `PG_USER` should use a dedicated read-only role such as `maskx_reader`.
- Do not use `saffron` or `postgres` as the application's normal PostgreSQL target-data user.
- `META_DB_PATH` must differ from `SQLITE_TARGET_PATH`.

Do not replace an existing working `.env` with the example file without first preserving and reviewing the existing configuration.

---

## 19. Installation and Setup

### Prerequisites

- Python 3.11 or later.
- Node.js 20 or later.
- npm.
- Docker Desktop for the PostgreSQL banking database, if required.

The original development environment reported Python 3.14, Node.js 25, and npm 11.

### Clone the repository

```powershell
git clone https://github.com/vetriselvan-bin/Mask3.git
cd Mask3
```

Use the actual repository URL configured for your GitHub account if it differs.

### Backend installation

```powershell
cd backend

python -m venv .venv

.\.venv\Scripts\python -m pip install -r requirements.txt
```

### Frontend installation

```powershell
cd frontend

npm install
```

### Environment setup

Return to the project root and configure `.env` using the instructions in Section 18.

---

## 20. Running the Application

Run the backend from the project root:

```powershell
cd D:\MASKX

backend\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --app-dir backend --host 127.0.0.1 --port 8000
```

Run the frontend in a separate terminal:

```powershell
cd D:\MASKX\frontend

npm run dev
```

### Local development URLs

| Service           | URL                                                                  |
| ----------------- | -------------------------------------------------------------------- |
| Frontend          | [http://localhost:5173](http://localhost:5173)                       |
| Backend           | [http://127.0.0.1:8000](http://127.0.0.1:8000)                       |
| API documentation | [http://127.0.0.1:8000/api/docs](http://127.0.0.1:8000/api/docs)     |
| Health endpoint   | [http://127.0.0.1:8000/api/health](http://127.0.0.1:8000/api/health) |

Vite development configuration proxies `/api` requests to the backend. The original configuration supports overriding the backend URL through `MASKX_BACKEND_URL`.

---

## 21. API Documentation

FastAPI provides interactive API documentation.

After starting the backend, open:

`http://127.0.0.1:8000/api/docs`

The documented API surface evolved across development phases.

Implementation areas include:

- Health endpoint.
- Authentication-related APIs.
- Database and metadata operations.
- Scanner and sensitive-column APIs.
- Policy-related APIs.
- Query execution and masking.
- Audit APIs.
- Risk-related operations.

Use the running application's OpenAPI documentation as the authoritative list of currently registered endpoints. This README intentionally does not invent endpoint paths that have not been verified against the restored source.

### Health endpoint

The original Phase 1 health endpoint was:

`GET /api/health`

Its example response was:

```json
{
  "status": "ok",
  "service": "MASKX",
  "version": "0.1.0",
  "environment": "development",
  "timestamp": "2026-12-13T08:34:58Z",
  "databases": {
    "metadata_sqlite": {
      "configured": true,
      "connectivity": "not_tested"
    },
    "target_sqlite": {
      "configured": true,
      "connectivity": "not_tested"
    },
    "target_postgresql": {
      "configured": false,
      "connectivity": "not_tested"
    }
  }
}
```

This is the original Phase 1 example. It reports configuration status and does not establish that a database connection is healthy.

---

## 22. Testing and Validation

Testing was performed incrementally as each phase was implemented.

### Historical phase test reports

The following are recorded test results from development reports. They are historical snapshots from different stages and should not be added together.

| Development stage     | Backend tests passed |         Frontend tests passed | Skipped |
| --------------------- | -------------------: | ----------------------------: | ------: |
| Phase 3 report        |                  771 | Not reported in that snapshot |       4 |
| Phase 4B.6 report     |                3,826 |                           185 |       4 |
| Phase 4C.1 report     |                4,016 | Not reported in that snapshot |       4 |
| Phase 4C.2 report     |                4,218 | Not reported in that snapshot |       4 |
| Phase 4C.3 report     |                4,294 |                           214 |       4 |
| Phase 4C.6.1.2 report |                5,225 |                           273 |       5 |
| Phase 4C.6.1.3 report |                5,264 |                           283 |       5 |

These counts describe different points in development. They are not a current full-suite test result for the restored repository.

### Post-rollback targeted tests

After the December 18, 2026 code rollback, the reported targeted tests were:

| Test area              |                          Result |
| ---------------------- | ------------------------------: |
| Backend targeted tests |                      325 passed |
| Frontend Login tests   |                       25 passed |
| Backend warning        | 1 Starlette deprecation warning |

The backend targeted test run covered:

- `test_auth_api.py`
- `test_meta_db.py`
- `test_policy_schema.py`

A full current test suite has not been independently established by these targeted results.

### Run backend tests

```powershell
cd D:\MASKX

backend\.venv\Scripts\python.exe -m pytest backend/tests
```

### Run frontend build

```powershell
cd D:\MASKX\frontend

npm run build
```

### Run frontend tests

If the configured test script is available:

```powershell
npm test
```

Always report the actual test output from the current checkout rather than copying historical test counts as current results.

---

## 23. Security Architecture

MASKX uses multiple layers of security.

### Application security

- Password-based authentication.
- JWT-based authentication.
- bcrypt password hashing.
- Role-based authorization.

### Database security

- Separate metadata and target databases.
- Dedicated PostgreSQL reader role.
- Read-only target database access.
- Least-privilege database permissions.

### Query security

- SQL parsing and validation.
- Column lineage analysis.
- Policy evaluation.
- Controlled query execution.
- Query resource limits.
- Sanitized errors.

### Data protection

- Query-time masking.
- No intentional modification of original banking records.
- Separation of raw target data and application metadata.
- Avoidance of sensitive values in audit output.

### Risk security

- Risk-event tracking.
- Rolling-window scoring.
- Adaptive enforcement.
- Fail-closed behavior.

Security decisions must be enforced by the backend and database permissions, not only by hiding frontend elements.

---

## 24. Data Protection and Safety Rules

The following rules are fundamental to the project.

1. The original supplied dataset in `Dataset/` is read-only.
2. The original banking database must not be modified by masking operations.
3. The SQLite banking database copy is also treated as read-only input.
4. MASKX metadata is stored separately in `data/maskx_meta.db`.
5. Target database access uses least-privilege permissions.
6. Secrets must not be committed to GitHub.
7. Sensitive query values must not be written into ordinary application logs.
8. Audit records must not expose raw SQL parameters or PII.
9. Query validation must happen before target database execution.
10. High-risk requests must be blocked before reaching the target database.
11. Metadata migrations must be handled explicitly.
12. A successful health response must not be interpreted as proof of database connectivity.

---

## 25. Current Project Status

**Repository baseline after the December 18, 2026 rollback**

The project was restored to the pre-MFA code baseline.

| Item                        | Reported status                            |
| --------------------------- | ------------------------------------------ |
| Project branch              | `main`                                     |
| Restored commit             | `c8bc0a2e74b95d55ae4b806f47a77d1f81f7cfb4` |
| Commit message              | `.`                                        |
| Code schema version         | 7                                          |
| Authentication baseline     | Password-only                              |
| MFA                         | Archived and rolled back                   |
| Working tree after rollback | Clean                                      |
| Backend targeted tests      | 325 passed                                 |
| Frontend Login tests        | 25 passed                                  |
| `.env`                      | Preserved, not changed                     |
| Metadata DB                 | Preserved, not changed                     |
| Original Dataset directory  | Preserved                                  |
| Virtual environment         | Preserved                                  |
| Frontend dependencies       | Preserved                                  |
| GitHub push during rollback | Not performed                              |

### Rollback details

The MFA implementation was not retained in the active source tree.

The rollback report recorded:

- 33 modified tracked files restored to the approved baseline.
- 43 identified untracked MFA-related files removed from the active working tree.
- MFA work archived separately.
- No `git reset --hard` was used.
- No database migration or restoration was performed.
- No `.env` changes were made.
- No GitHub push was performed.

The archive was retained at:

`D:\MASKX_MFA_ARCHIVE_20261218_225041`

It contains the MFA working-tree patch and the archived untracked files.

### Important database status

The code reports schema version 7. The live metadata database was deliberately left untouched during rollback.

Therefore:

- Do not assume the live metadata database is schema version 7.
- Check the database schema version before performing any migration.
- Do not automatically downgrade or recreate the metadata database.
- Do not assume the restored backend can work with a newer live database schema without verification.

### GitHub status

The rollback report recorded that the local repository did not have a Git remote configured at that point.

No push was performed during rollback. The GitHub repository and local restored repository should be compared before publishing subsequent changes.

---

## 26. Known Limitations and Pending Work

The following points must be checked against the current restored code and runtime before claiming they are complete.

- The live metadata database schema version has not been independently verified after rollback.
- Live login has not been independently retested after rollback.
- The complete backend and frontend test suites need a fresh run against the restored checkout.
- Live PostgreSQL integration was reported as pending during earlier development.
- Unknown-column probing was identified as an unimplemented risk-detection area in an earlier Phase 4C.2 report.
- Shadow detector results must be distinguished from active enforcement.
- Current registered API endpoints should be verified using the running OpenAPI documentation.
- Current frontend pages and backend modules should be checked against the repository before publishing an exact file-by-file inventory.
- MFA is not active in the restored baseline.

These are verification items, not claims that the entire project is incomplete.

---

## 27. Future Enhancements

Potential future development areas include:

- Further PII detection improvements.
- More advanced sensitive-data classification.
- Additional SQL dialect support.
- Expanded database integrations.
- More granular policy configuration.
- Enhanced risk detection.
- Improved administrative monitoring.
- More detailed security reporting.
- Additional automated regression tests.
- Deployment hardening and operational monitoring.

Future enhancements should be implemented only after reviewing the current baseline and its tests.

---

## 28. Troubleshooting

| Problem                     | Suggested action                                                                  |
| --------------------------- | --------------------------------------------------------------------------------- |
| Frontend shows API offline  | Start the FastAPI backend and check the health endpoint.                          |
| Backend cannot start        | Verify the virtual environment and installed requirements.                        |
| PostgreSQL role error       | Check that `PG_USER` uses the dedicated reader role.                              |
| Metadata path error         | Ensure `META_DB_PATH` differs from `SQLITE_TARGET_PATH`.                          |
| Frontend refuses connection | Start Vite and open `http://localhost:5173`.                                      |
| Port 8000 is busy           | Check the process using port 8000 before selecting another port.                  |
| Port 5173 is busy           | Stop the existing Vite process or configure another port.                         |
| Styles are missing          | Run `npm install` and rebuild the frontend.                                       |
| PowerShell blocks scripts   | Use `Set-ExecutionPolicy -Scope Process Bypass` for the current terminal session. |
| Database schema mismatch    | Inspect the live metadata schema before considering any migration.                |
| Login fails                 | Check backend logs, authentication configuration, and metadata DB compatibility.  |

---

## 29. Contributing

Contributions should preserve the project's core security principles.

Before making changes:

1. Review the current repository state.
2. Understand the relevant phase and existing implementation.
3. Add or update regression tests.
4. Avoid modifying the original banking dataset.
5. Avoid committing secrets or local database files.
6. Validate backend and frontend changes.
7. Review the Git diff before committing.
8. Document database migrations and compatibility requirements.
9. Never run a live database migration without explicit approval.

### Suggested Git workflow

```powershell
git status
git diff
git diff --staged

git add .
git commit -m "Describe the change"

git push origin main
```

Review the staged changes before committing. Do not use `git add .` blindly if local databases, secrets, datasets, or generated files may be present.

---

## 30. Project Information

**Project:** MASKX – Smart Data Masking System for PII Protection

**Category:** Cybersecurity / Data Privacy / Database Security

**Primary objective:** Protect sensitive banking information through automated discovery, role-based access, dynamic masking, query auditing, and risk-aware enforcement.

**Core philosophy:**

> The best way to protect sensitive data is not always to change where it is stored, but to control what each user is allowed to see.

MASKX aims to make sensitive data protection consistent across database systems while preserving the original records.

---

**Repository:** [https://github.com/vetriselvan-bin/Mask3](https://github.com/vetriselvan-bin/MASKKX)

**Documentation note:** This README records the implementation history and the reported restored code baseline. Historical phase test results are identified as historical, and live database state is not assumed from the code schema version.
