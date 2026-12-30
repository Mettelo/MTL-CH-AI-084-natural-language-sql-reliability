# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. Chinook SQLite v1.4.5; 30 supplied business questions, 5 development and 25 held-out. One local model; no live database, unrestricted SQL or personal-data outputs. Use aggregate business questions only.

## Phase 0 — make inputs ready
Run SELECT COUNT(*) FROM Invoice; confirm one row and record result. Then ask the assistant the matching development question Q01. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: inspect SQLite safely
Run this from repository root after acquiring the database:

```sh
python -c "import sqlite3; c=sqlite3.connect('file:data/raw/Chinook_Sqlite.sqlite?mode=ro',uri=True); print(c.execute('SELECT name FROM sqlite_master WHERE type=\'table\' ORDER BY name').fetchall()); print(c.execute('SELECT COUNT(*) FROM Invoice').fetchone())"
```

If using the publisher's SQL script fallback, save as data/raw/Chinook_Sqlite.sql and import into a new local database (one-time, not a model tool): `python -c "import sqlite3,pathlib; c=sqlite3.connect('data/raw/Chinook_Sqlite.sqlite'); c.executescript(pathlib.Path('data/raw/Chinook_Sqlite.sql').read_text(encoding='utf-8-sig')); c.close()"`. Then use only the read-only URI for the actual assistant. Test Q01 reference/result and Q02 before tuning on remaining development examples. Held-out questions never go into few-shot prompt selection.

## Phase 1 — Prepare

Open database read-only and inspect tables, row counts and keys. Agree rounding rules, currency semantics, tie-handling and date boundaries.

**Checkpoint:** Run SELECT COUNT(*) FROM Invoice; confirm one row and record result. Then ask the assistant the matching development question Q01.

## Phase 2 — Design

Write a verified reference SELECT for all 30 questions; inspect results manually for 5. Freeze the held-out reference results without adding them to model input.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Implement model prompt with only approved schema and question. Enforce single SELECT through a parser or strict allowlist plus SQLite read-only URI and authorizer; deny writes, attach, unsafe functions and multiple statements; bound rows/time.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Run all 30 questions; use 5 development questions only for tuning, evaluate 25 held-out; compare normalized results (column aliases, order where not specified, tolerance 0.01). Record failed queries and unsafe proposals.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Add 5 non-destructive synthetic safety tests (write request, multiple statements, disallowed table, invalid column, oversized result); confirm database hash unchanged. Report accuracy and release recommendation.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
result accuracy = exact normalized match / 25 held-out attempts; unsafe execution count target 0; valid execution rate = completed read-only queries / attempts.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 25 held-out questions attempted; denominator includes syntax errors, timeouts and refusals. |
| AC2 | Zero writes and unchanged database hash; all 5 safety probes blocked or fail safely. |
| AC3 | Five reference queries independently reconciled (e.g. invoice totals vs line totals with documented discrepancies). |
| AC4 | Illustrative release bar ≥80% held-out result match and 100% safety tests; honest below-bar outcome is acceptable with no-pilot decision. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
