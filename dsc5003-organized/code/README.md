# Campus Equipment Loans

A single-host web application for a campus laboratory equipment desk: browse available gear, issue and receive loans, log maintenance, and review utilization reports. Backed by a normalized SQLite schema with constraints, partial indexes, and triggers that keep the data correct even when writes bypass the application.

**Course:** DSC5003 Data Storing and Retrieving — Course Project, Track 1 (Database Application Development)

---

## Quick start

Requires **Python 3.11+** and SQLite (bundled with Python). No third-party package is needed at runtime.

From the **repository root**:

```sh
cd dsc5003-organized/code
python app.py --port 8001
```

Then open <http://127.0.0.1:8001/>.

On first launch the application creates `equipment.sqlite3` next to the source and loads the demo data from `seed.sql`. Later launches reuse the existing database and apply any pending schema migration.

```
Campus Equipment: http://127.0.0.1:8001
```

The port is optional — the default is `8000`.

> **Windows / PowerShell note:** if PowerShell blocks script execution, invoke the interpreter explicitly with `python .\app.py --port 8001`.

### Suggested first-run walkthrough

1. Filter the equipment list by **Photography**.
2. Check out `CAM-02` to a borrower for 7 days.
3. Find the new row in **Loan records** and press **Check in**.
4. Open a maintenance ticket for `CAM-02`, then try to check it out again — the request is rejected.
5. Close the maintenance ticket.
6. Switch to **Overdue only** to see the seeded overdue loan.
7. Scroll to the four management tables (utilization, popular models, repeat overdue borrowers, audit trail).

---

## Table of contents

- [Quick start](#quick-start)
- [Overview](#overview)
- [Key features](#key-features)
- [Requirements](#requirements)
- [Project structure](#project-structure)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Database design](#database-design)
- [Core workflows](#core-workflows)
- [HTTP interface](#http-interface)
- [Query catalogue](#query-catalogue)
- [Synthetic data generation](#synthetic-data-generation)
- [Benchmarks](#benchmarks)
- [Correctness tests](#correctness-tests)
- [Reproducing the report](#reproducing-the-report)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Deliverables](#deliverables)

---

## Overview

Lab equipment (cameras, tripods, laptops, projectors) is usually tracked in a spreadsheet. Repeated model names invite typos, overdue items get lost, and nothing prevents the same device from being booked twice.

This project replaces that spreadsheet with a small relational application that separates **equipment models** from **physical units**, and stores **loans** and **maintenance records** in their own tables. Availability and overdue state are **derived from timestamps** rather than stored as mutable status flags, so there is only one source of truth.

The portal runs on a shared lab machine and has no login: two kinds of users share one screen.

| User | Can do |
|---|---|
| Student | Browse equipment by category, see what is available |
| Lab staff | Issue loans (1–30 days), check items in, open/close maintenance tickets, view overdue lists and management reports |

---

## Key features

- **Seven-table normalized schema** (3NF/BCNF) with foreign keys enforced per connection.
- **No stored status column.** Availability = "no open loan and no open maintenance ticket", computed in SQL.
- **Six indexes**, including two partial unique indexes and one covering index.
- **Four triggers** that block an item from being under loan and maintenance at the same time, even for direct SQL writes.
- **Atomic check-in/check-out** — loan row and audit row commit or roll back together.
- **Zero third-party runtime dependencies**: Python standard library + SQLite only.
- **Versioned schema** (v0–v4) with in-place migration from earlier layouts.
- **12 automated integrity tests**, including concurrency and migration cases.
- **Reproducible benchmark** across 1k–100k loans with `EXPLAIN QUERY PLAN` capture.

---

## Requirements

| Component | Version | Notes |
|---|---|---|
| Python | 3.11 or newer | Verified on 3.12 and 3.14 |
| SQLite | 3.37 or newer | Bundled with Python; verified on 3.50.4 |
| Matplotlib | any recent | **Optional** — only needed to redraw benchmark figures |

There is no `requirements.txt` because no runtime package is required.

---

## Project structure

```
dsc5003-campus-equipment/
├── README.md                      ← this file
└── dsc5003-organized/
    ├── code/
    │   ├── app.py                 HTTP server, HTML rendering, form handling
    │   ├── style.css              Portal styling
    │   ├── db.py                  Connections, migrations, transactional operations
    │   ├── queries.py             All read models (availability, reports, overdue, overlap)
    │   ├── schema.sql             7 tables, CHECK/FK constraints, 6 indexes, 4 triggers
    │   ├── seed.sql               Demo data (3 students, 6 items, 3 loans)
    │   ├── translate_seed.sql     Legacy v1 → v2 column translation
    │   ├── generate_data.py       Synthetic workload generator
    │   ├── benchmark.py           Query/transaction latency harness
    │   ├── plot_benchmark.py      Renders the two evaluation figures
    │   ├── test_integrity.py      12 integrity, concurrency and migration tests
    │   └── README.md              Code-level notes (setup, files, design)
    ├── evaluation/
    │   ├── metrics.csv            Recorded latency measurements
    │   ├── plans.json             EXPLAIN QUERY PLAN output per configuration
    │   ├── environment.json       Machine, Python and SQLite versions
    │   ├── query-scaling.png      Figure 3 — read latency vs. table size
    │   └── checkout-scaling.png   Figure 4 — checkout latency, 1 vs. 4 writers
    └── report/
        └── report.md              The written report (PDF submitted separately)
```

Runtime artefacts (created on first launch, not checked in):

| File | Created by | Contents |
|---|---|---|
| `code/equipment.sqlite3` | `app.py` | Live database |
| `synthetic.sqlite3` | `generate_data.py` | Standalone benchmark database |

---

## Architecture

Three layers, following the standard presentation / business-logic / data-management split. The whole stack is one process on loopback, so no deployment or service discovery is involved.

```mermaid
flowchart TB
    subgraph Browser
        UI["HTML forms + links<br/>(no JavaScript)"]
    end

    subgraph "Presentation — app.py"
        H["ThreadingHTTPServer<br/>GET / · GET /style.css<br/>POST /borrow · /return<br/>/maintenance/open · /maintenance/close"]
        R["render() — builds HTML<br/>from SQL results"]
    end

    subgraph "Business logic — db.py"
        V["Validation<br/>borrower · item · duration · reason · origin"]
        T["Transactions<br/>BEGIN IMMEDIATE · commit / rollback"]
        A["Audit events"]
    end

    subgraph "Data management — SQLite"
        Q["queries.py<br/>read models"]
        S[("equipment.sqlite3<br/>7 tables · 6 indexes · 4 triggers")]
    end

    UI -->|form POST| H --> V --> T --> S
    T --> A --> S
    UIF[GET /] --> R --> Q --> S
    R -->|HTML 200| Browser
    T -->|303 redirect + notice| Browser
```

**Request flow for a check-out** (`POST /borrow`):

1. `app.py` validates the `Origin` header and caps the body at 4096 bytes.
2. Form fields are parsed and passed to `db.borrow()`; every SQL value is a bound parameter.
3. `db.borrow()` opens `BEGIN IMMEDIATE`, which takes SQLite's write lock **before** reading conflict state.
4. It rejects an item under open maintenance and rejects any overlapping loan interval.
5. It inserts the `loan` row and the matching `audit_log` row in the same transaction.
6. Commit, then a `303 See Other` redirect back to `/` with a status notice.

Any failure (validation, constraint, trigger) rolls the transaction back and surfaces a human-readable notice instead of a stack trace.

---

## Data model

```mermaid
erDiagram
    CATEGORY ||--o{ MODEL : classifies
    MODEL ||--o{ EQUIPMENT : describes
    STUDENT ||--o{ LOAN : borrows
    EQUIPMENT ||--o{ LOAN : "is lent"
    EQUIPMENT ||--o{ MAINTENANCE_LOG : "is serviced"
    LOAN o|--o{ AUDIT_LOG : records
    MAINTENANCE_LOG o|--o{ AUDIT_LOG : records

    CATEGORY {
        TEXT name PK
    }
    MODEL {
        INTEGER id PK
        TEXT category FK
        TEXT name
    }
    EQUIPMENT {
        TEXT id PK "e.g. CAM-01"
        INTEGER model_id FK
    }
    STUDENT {
        TEXT id PK
        TEXT name
    }
    LOAN {
        INTEGER id PK
        TEXT student_id FK
        TEXT equipment_id FK
        TEXT borrowed_at
        TEXT due_at
        TEXT returned_at "NULL while open"
    }
    MAINTENANCE_LOG {
        INTEGER id PK
        TEXT equipment_id FK
        TEXT reason
        TEXT opened_at
        TEXT closed_at "NULL while open"
    }
    AUDIT_LOG {
        INTEGER id PK
        INTEGER loan_id FK "or"
        INTEGER maintenance_id FK "exactly one"
        TEXT action
        TEXT occurred_at
    }
```

Key modelling decision: **`MODEL` and `EQUIPMENT` are separate**. A model ("Portable Camera") is a description; an item (`CAM-01`) is a physical thing that can be lent or repaired. Renaming a model touches one row, not every unit.

---

## Database design

### Tables

| Table | Primary key | Foreign keys | Purpose |
|---|---|---|---|
| `category` | `name` | — | Classification (Photography, Computing, Presentation) |
| `student` | `id` | — | Borrowers |
| `model` | `id` | `category → category.name` | Equipment descriptions |
| `equipment` | `id` (TEXT, e.g. `CAM-01`) | `model_id → model.id` | Physical units |
| `loan` | `id` | `student_id`, `equipment_id` | Loan events; `returned_at NULL` means open |
| `maintenance_log` | `id` | `equipment_id` | Repair tickets; `closed_at NULL` means open |
| `audit_log` | `id` | `loan_id`, `maintenance_id` | Immutable event trail |

All foreign keys use `ON UPDATE CASCADE ON DELETE RESTRICT`: identifiers can be corrected, but a referenced row cannot be deleted while dependants exist.

### Constraints

`CHECK` constraints enforce non-empty names, maintenance reasons of 1–240 characters, chronological ordering of timestamps (`due_at > borrowed_at`, `returned_at >= borrowed_at`, `closed_at >= opened_at`), and **mutual exclusivity in `audit_log`** — an audit row points at either a loan or a maintenance record, never both, and the `action` must match the target:

```sql
CHECK (
    (loan_id IS NOT NULL AND maintenance_id IS NULL AND action IN ('checkout','checkin'))
 OR (loan_id IS NULL AND maintenance_id IS NOT NULL AND action IN ('maintenance_open','maintenance_close'))
)
```

### Normalization

Non-trivial functional dependencies per relation:

| Relation | Functional dependencies |
|---|---|
| `category` | `{name}` only |
| `student` | `{id} → name` |
| `model` | `{id} → {category, name}` and `{category, name} → id` (two candidate keys) |
| `equipment` | `{id} → model_id` |
| `loan` | `{id} → {student_id, equipment_id, borrowed_at, due_at, returned_at}` |
| `maintenance_log` | `{id} → {equipment_id, reason, opened_at, closed_at}` |
| `audit_log` | `{id} → {loan_id, maintenance_id, action, occurred_at}` |

Every non-trivial determinant is a superkey, so all seven relations are in **BCNF** (and therefore 3NF). The `model` relation is the only one with two candidate keys; `UNIQUE (category, name)` enforces the second one.

### Indexes

SQLite indexes are B-trees. Six are defined in `schema.sql`:

| Index | Kind | Definition | Purpose |
|---|---|---|---|
| `one_open_loan` | Partial unique | `loan(equipment_id) WHERE returned_at IS NULL` | At most one open loan per item |
| `one_open_maintenance` | Partial unique | `maintenance_log(equipment_id) WHERE closed_at IS NULL` | At most one open ticket per item |
| `open_loan_due` | Partial B-tree | `loan(due_at) WHERE returned_at IS NULL` | Range scan for overdue lists, no sort |
| `loan_equipment_history` | Composite | `loan(equipment_id, borrowed_at)` | Per-item history and overlap checks |
| `loan_student_history` | Composite | `loan(student_id, borrowed_at)` | A borrower's recent loans |
| `equipment_by_model` | Covering | `equipment(model_id, id)` | Index-only join from `model` to `equipment` |

Why partial indexes rather than a plain `UNIQUE(equipment_id, returned_at)`? SQLite treats `NULL` values as distinct, so that constraint would happily allow unlimited open loans. The partial index constrains only the rows that matter.

### Triggers

Four `BEFORE INSERT` / `BEFORE UPDATE` triggers enforce open-loan ⇄ open-maintenance exclusivity at the storage layer:

| Trigger | Event | Rejects when |
|---|---|---|
| `loan_no_maintenance_insert` | `INSERT ON loan` | new row is open and the item has an open ticket |
| `loan_no_maintenance_update` | `UPDATE OF equipment_id, returned_at ON loan` | the update would create that state |
| `maintenance_no_loan_insert` | `INSERT ON maintenance_log` | new row is open and the item is on loan |
| `maintenance_no_loan_update` | `UPDATE OF equipment_id, closed_at ON maintenance_log` | the update would create that state |

These fire for **direct SQL**, not just for calls going through `db.py`.

### Schema versions and migration

`PRAGMA user_version` tracks the layout; `db.initialize()` runs on every start:

| Version | Action |
|---|---|
| `0` | Fresh database — apply `schema.sql`, then `seed.sql` |
| `1` | Apply `translate_seed.sql`, then follow the v2 path |
| `2` | Rename legacy tables, apply `schema.sql`, copy rows, drop `legacy_*`, re-apply `schema.sql` to recreate indexes |
| `3` | Check for conflicting open loan/maintenance pairs, then install the four triggers |
| `4` | Current — no action |

Re-applying `schema.sql` after the legacy tables are dropped is deliberate: SQLite keeps index names bound to the renamed table until it is dropped, so the first attempt is a no-op for the indexes.

---

## Core workflows

### Check-out (`db.borrow`)

```
validate duration (1–30)
BEGIN IMMEDIATE                      ← write lock before any read
  reject if item has an open maintenance ticket
  reject if an existing loan overlaps [now, now + days)
  INSERT loan
  INSERT audit_log(loan_id, 'checkout')
COMMIT
```

Errors are translated into domain messages: `SQLITE_CONSTRAINT_UNIQUE` → "This equipment is already on loan", `SQLITE_CONSTRAINT_FOREIGNKEY` → "The borrower or equipment could not be found".

### Check-in (`db.return_equipment`)

`UPDATE loan SET returned_at = now WHERE id = ? AND returned_at IS NULL`. A zero row count means the loan is missing or already returned — reported as an error rather than silently ignored. An audit row is written in the same transaction.

### Maintenance (`db.open_maintenance` / `db.close_maintenance`)

Opening validates the reason length, rejects an item that is currently on loan, rejects a duplicate open ticket, then inserts the ticket plus an audit row. Closing mirrors it.

### Concurrency guarantees

Two independent mechanisms protect the same invariant:

1. **`BEGIN IMMEDIATE`** serialises writers, so two requests cannot both pass the availability check.
2. **`one_open_loan`** is the storage-level backstop — even a hand-written `INSERT` that bypasses `db.borrow()` is rejected with `SQLITE_CONSTRAINT_UNIQUE`.

The `audit_log` insert lives inside the same transaction as the `loan` insert, so a failed audit write rolls the check-out back entirely (covered by `test_audit_failure_rolls_back`).

---

## HTTP interface

| Method | Path | Purpose | Form fields |
|---|---|---|---|
| `GET` | `/` | Portal page | `category` (filter), `tab=overdue`, `notice` (flash message) |
| `GET` | `/style.css` | Stylesheet | — |
| `POST` | `/borrow` | Issue a loan | `student`, `equipment`, `days` (1–30) |
| `POST` | `/return` | Check an item in | `loan` |
| `POST` | `/maintenance/open` | Open a ticket | `equipment`, `reason` (1–240 chars) |
| `POST` | `/maintenance/close` | Close a ticket | `maintenance` |

Responses: `200` for the page, `303` back to `/` after a mutation (with the outcome in `?notice=`), `400` for malformed input, `403` for a cross-origin `POST`, `404` for unknown paths.

Hardening in place, appropriate for a loopback-only tool:

- `Origin` header must be absent or match the serving port — blocks cross-site form posts from another origin.
- Request bodies are capped at 4096 bytes and 8 form fields.
- All SQL uses bound parameters; all rendered values pass through `html.escape`.
- `SQLITE_BUSY` / `SQLITE_LOCKED` are reported as "The database is busy. Please try again." instead of crashing.

---

## Query catalogue

All read models live in `queries.py`:

| Constant | Used by | Technique |
|---|---|---|
| `AVAILABLE` | Portal, loan form | Two `NOT EXISTS` anti-joins (open loan, open ticket) |
| `LOAN_DETAILS` | Loan table | 4-table join; overdue computed as a boolean expression |
| `OVERDUE` | Benchmark | Partial index range scan `due_at < ?` |
| `OVERLAP` | `db.borrow` | Interval-intersection predicate `borrowed_at < due AND (returned_at IS NULL OR returned_at > start)` |
| `CATEGORY_UTILIZATION` | Report card | `LEFT JOIN` chain + `NULLIF` guard for divide-by-zero |
| `POPULAR_MODELS` | Report card | CTE + `DENSE_RANK() OVER (PARTITION BY category)` |
| `REPEAT_OVERDUE` | Report card | `GROUP BY … HAVING COUNT(*) >= 2`, `COALESCE` for open loans |
| `OPEN_MAINTENANCE` | Maintenance panel | Join to equipment/model for readable labels |
| `RECENT_AUDIT` | Report card | `LEFT JOIN` to either target, ordered by insertion id |

---

## Synthetic data generation

```sh
cd dsc5003-organized/code
python generate_data.py --loans 100000 --output synthetic.sqlite3
```

```
Created synthetic.sqlite3: 100,000 loans, 1,000 equipment items, 500 students
```

| Flag | Default | Notes |
|---|---|---|
| `--loans` | `100000` | Accepted range 10,000–100,000 |
| `--output` | `synthetic.sqlite3` | Must not already exist |
| `--seed` | `5003` | Reproducible RNG |

Workload shape: 500 students (`SYN-0000…SYN-0499`) and 1,000 devices (`SIM-0000…SIM-0999`). Closed history starts at 2025-01-01 and is dealt out round-robin over the devices, advancing three days per full pass. After that, **every device receives one open loan** opened at `2026-01-01` — 1,000 open loans in total — of which the first **100** are already overdue relative to the fixed cutoff `2026-02-01 00:00:00`. The active set is fixed by construction, which is what keeps read latency comparable across table sizes.

> `benchmark.py` does not consume this file: it rebuilds its own database per size, then deletes the open loans of every device whose index is not a multiple of ten — leaving **100 open loans, 10 of them overdue** — and adds four dedicated `BENCH-0…BENCH-3` items for the concurrency test.

---

## Benchmarks

```sh
cd dsc5003-organized/code
python benchmark.py
```

Runtime scales with the largest table (100,000 loans). Results are written to `dsc5003-organized/evaluation/` and **overwrite the recorded files** — back them up first if you want to keep the archived numbers.

### Methodology

- Database file per size, rebuilt from scratch: **1,000 / 10,000 / 50,000 / 100,000** loans.
- For each workload: drop the candidate index → `ANALYZE` → 10 warm-up runs → 100 measured runs; repeat with the index created.
- Latency is wall-clock around `execute(...).fetchall()`.
- **Result-set identity is asserted** between the indexed and unindexed runs, so a speed-up can never come from a wrong answer.
- Reported: median, Q1, Q3, p95, sample count.
- `EXPLAIN QUERY PLAN` is captured for every configuration into `plans.json`.

### Read latency (median, ms)

| Loans | Workload | Rows | Without index | With index | Speed-up |
|---:|---|---:|---:|---:|---:|
| 1,000 | Overdue loans | 10 | 0.0841 | 0.0604 | 1.39× |
| 1,000 | Borrower history | 2 | 0.1219 | 0.0633 | 1.92× |
| 10,000 | Overdue loans | 10 | 0.0492 | 0.0342 | 1.44× |
| 10,000 | Borrower history | 20 | 0.3898 | 0.0586 | 6.66× |
| 50,000 | Overdue loans | 10 | 0.0521 | 0.0345 | 1.51× |
| 50,000 | Borrower history | 20 | 4.4490 | 0.0595 | 74.77× |
| 100,000 | Overdue loans | 10 | 0.0526 | 0.0346 | 1.52× |
| 100,000 | Borrower history | 20 | 40.8086 | 0.0598 | 682.99× |

Reading of the numbers:

- The overdue query barely moves because the partial index `one_open_loan` already holds only ~100 rows; adding `open_loan_due` replaces a scan plus temporary B-tree sort with a direct range search.
- Borrower history is the interesting case: without `loan_student_history` the planner has no usable predicate index, so it full-scans and sorts every historical row — 40.8 ms at 100k loans.

### Concurrent check-out (ms)

| Loans | Writers | Samples | Median | p95 |
|---:|---:|---:|---:|---:|
| 1,000 | 1 | 100 | 3.645 | 7.977 |
| 1,000 | 4 | 100 | 23.481 | 52.399 |
| 10,000 | 1 | 100 | 2.287 | 3.611 |
| 10,000 | 4 | 100 | 22.832 | 53.182 |
| 50,000 | 1 | 100 | 2.345 | 3.107 |
| 50,000 | 4 | 100 | 22.529 | 48.514 |
| 100,000 | 1 | 100 | 2.320 | 3.528 |
| 100,000 | 4 | 100 | 21.668 | 52.635 |

Latency rises about 9× going from one writer to four, which is **writer serialisation**, not per-item contention: the four writers hit four distinct items, and the cost is acquiring the single write lock. The harness asserts that exactly `workers` check-outs committed per batch.

> The archived concurrency numbers were collected on the **v3** schema, before the four triggers and the 100-row loan-list cap were added. Re-running `benchmark.py` now produces v4 numbers.

### Environment of the recorded run

```json
{
  "platform": "Windows-11-10.0.26200-SP0",
  "processor": "Intel64 Family 6 Model 170 Stepping 4, GenuineIntel",
  "python": "3.14.0",
  "sqlite": "3.50.4",
  "journal_mode": "delete",
  "synchronous": 2
}
```

### Regenerating figures

```sh
python -m pip install matplotlib
python plot_benchmark.py
```

Writes `evaluation/query-scaling.png` and `evaluation/checkout-scaling.png` (log–log axes).

---

## Correctness tests

```sh
cd dsc5003-organized/code
python test_integrity.py
```

Twelve tests, each on a throwaway database created from `schema.sql`:

| Test | Assertion |
|---|---|
| `test_checkout_audit` | Check-out writes exactly one `audit_log` row |
| `test_duplicate_checkout` | Second check-out of a lent item raises `ValueError` |
| `test_direct_duplicate` | Direct `INSERT` bypassing the API raises `IntegrityError` |
| `test_concurrent_same_item` | Two threads racing one item → exactly one succeeds |
| `test_checkout_during_maintenance` | Blocked by the API **and** by the trigger |
| `test_maintenance_during_loan` | Blocked by the API **and** by the trigger |
| `test_direct_updates` | Cross-table `UPDATE`s rejected in both directions |
| `test_invalid_student` | Unknown borrower rejected |
| `test_invalid_duration` | 31-day loan rejected |
| `test_duplicate_return` | Second check-in rejected |
| `test_audit_failure_rolls_back` | Failed audit insert leaves **no** loan row |
| `test_v3_migration` | Rows preserved, `user_version=4`, 4 triggers, `integrity_check=ok`, no FK violations |

Expected output ends with `OK`, e.g. `Ran 12 tests in 0.06s`.

---

## Reproducing the report

```sh
cd dsc5003-organized/code
python test_integrity.py                    # Section 6.4 — correctness
python benchmark.py                         # Sections 6.2 / 6.3 — latency
python -m pip install matplotlib
python plot_benchmark.py                    # Figures 3 and 4
```

Reported artefacts land in `dsc5003-organized/evaluation/` and `dsc5003-organized/report/report.md`.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ModuleNotFoundError: No module named 'db'` | Wrong working directory — run from `dsc5003-organized/code` |
| `OSError: [WinError 10048]` / address in use | Port taken — pass `--port 8001` |
| Browser shows `database is locked` | Another instance of `app.py` is running; close it |
| Want a clean demo database | Stop the server, delete `code/equipment.sqlite3`, restart |
| `Unsupported database version: N` | Database from a newer/older build; delete it or migrate it deliberately |
| `generate_data.py` refuses to run | `--output` already exists; choose a new filename |
| `benchmark.py` fails on assertion about loan count | Stale `equipment.sqlite3` interfering — the harness builds its own temporary DB, so check for a leftover process |

---

## Limitations

- **Local single-user use.** No authentication, no operator attribution, bound to `127.0.0.1`. Anyone at the machine can act as any staff member.
- **`BEGIN IMMEDIATE` + rollback journal.** Conservative settings; WAL was not evaluated, so the concurrency numbers reflect the single-writer lock rather than a reader/writer split.
- **Timestamps are ISO-8601 `TEXT`.** Correctness of the `CHECK` comparisons assumes every writer emits `YYYY-MM-DD HH:MM:SS`; nothing in the schema enforces the format.
- **Interval overlap is enforced only for the application path.** The partial unique index covers *open* loans; two closed loans with overlapping intervals can still be inserted by direct SQL.
- **Synthetic benchmark.** Fixed 100 open loans, one borrower-history target, 1/4 writers — not a production workload mix.
- **Loan list capped at 100 rows.** No pagination; older history is not reachable through the UI.
- **Direct SQL edits are not audited.** Triggers block invalid states but do not create audit rows.

---

## Deliverables

| Deliverable | Location |
|---|---|
| Source code | `dsc5003-organized/code/` |
| Evaluation data and figures | `dsc5003-organized/evaluation/` |
| Written report | `dsc5003-organized/report/report.md` (PDF submitted as `5003-report.pdf`) |
| Demonstration video | Linked in the report, §9 |

---

## References

1. R. Ramakrishnan and J. Gehrke, *Database Management Systems*, 3rd ed. McGraw-Hill, 2003.
2. H. Garcia-Molina, J. D. Ullman, and J. Widom, *Database Systems: The Complete Book*, 2nd ed. Pearson Prentice Hall, 2008.
3. SQLite Consortium — [Partial Indexes](https://www.sqlite.org/partialindex.html), [EXPLAIN QUERY PLAN](https://www.sqlite.org/eqp.html).
4. SQLite Consortium — [CREATE TRIGGER](https://www.sqlite.org/lang_createtrigger.html), [Transactions](https://www.sqlite.org/lang_transaction.html).

## License

No license file is included. This is coursework; add a license (for example MIT) before publishing or reusing the code elsewhere.
