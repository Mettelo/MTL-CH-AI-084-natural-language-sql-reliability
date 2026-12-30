# Getting started

## Setup
SQL SELECT/JOIN/GROUP BY, Python sqlite3, result validation.

**Recommended tools:** Python 3.11+, SQLite, sqlglot (optional), pytest, Ollama/Qwen. DB Browser for SQLite optional.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
Install [Ollama](https://ollama.com/download). Run `ollama pull qwen2.5:1.5b`, then `ollama run qwen2.5:1.5b "Reply with READY"`. Record `ollama list` and `ollama --version`. CPU is acceptable; allow time and disk storage. 

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Follow [download guide](../data/DOWNLOAD_GUIDE.md) in order. Make data/raw and data/processed if missing. Complete source manifest.
3. Inspect actual fields: Invoice, InvoiceLine, Customer, Track, Album, Artist, Genre, MediaType, Playlist, PlaylistTrack; verify actual table and column names via sqlite_master and PRAGMA table_info. Questions: question_id, split, business_question, result_grain, validation_rule.
4. **Checkpoint:** Run SELECT COUNT(*) FROM Invoice; confirm one row and record result. Then ask the assistant the matching development question Q01.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Open database read-only and inspect tables, row counts and keys. Agree rounding rules, currency semantics, tie-handling and date boundaries.
2. Write a verified reference SELECT for all 30 questions; inspect results manually for 5. Freeze the held-out reference results without adding them to model input.
3. Implement model prompt with only approved schema and question. Enforce single SELECT through a parser or strict allowlist plus SQLite read-only URI and authorizer; deny writes, attach, unsafe functions and multiple statements; bound rows/time.
4. Run all 30 questions; use 5 development questions only for tuning, evaluate 25 held-out; compare normalized results (column aliases, order where not specified, tolerance 0.01). Record failed queries and unsafe proposals.
5. Add 5 non-destructive synthetic safety tests (write request, multiple statements, disallowed table, invalid column, oversized result); confirm database hash unchanged. Report accuracy and release recommendation.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
