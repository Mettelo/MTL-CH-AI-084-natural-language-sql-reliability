# Natural Language to SQL Reliability

**MTL-CH-AI-084 · Mettelo Industry Challenge · AI / analytics engineering · Intermediate · 7–10 days (12–20 hours) · Independent or optional peer review**

## Business problem
Natural-language reports can return syntactically valid SQL but incorrect totals, joins or filters; unsafe SQL could alter the database.

**Scenario:** A simulated digital media retailer. **Decision owner:** BI product owner. Fictional professional assignment, not a live commission.

## Decision
Can a read-only natural-language query assistant return defensible results for a narrow business question set?

## Scope
Chinook SQLite v1.4.5; 30 supplied business questions, 5 development and 25 held-out. One local model; no live database, unrestricted SQL or personal-data outputs. Use aggregate business questions only.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. Default licensed dataset now bundled; no separate external data download required.
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data:** Chinook SQLite sample database (1.02 MB) and supplied 30 benchmark questions. Verify actual schema before writing queries.

- [Chinook SQLite v1.4.5](https://github.com/lerocha/chinook-database/releases/download/v1.4.5/Chinook_Sqlite.sqlite) — [alternative](https://github.com/lerocha/chinook-database/releases/tag/v1.4.5); save as `data/raw/Chinook_Sqlite.sqlite`.
- [questions.csv](data/samples/questions.csv)

**Prerequisites:** SQL SELECT/JOIN/GROUP BY, Python sqlite3, result validation.

**Tools:** Python 3.11+, SQLite, sqlglot (optional), pytest, Ollama/Qwen. DB Browser for SQLite optional.

**First checkpoint:** Run SELECT COUNT(*) FROM Invoice; confirm one row and record result. Then ask the assistant the matching development question Q01.

## What to do
1. Open database read-only and inspect tables, row counts and keys. Agree rounding rules, currency semantics, tie-handling and date boundaries.
2. Write a verified reference SELECT for all 30 questions; inspect results manually for 5. Freeze the held-out reference results without adding them to model input.
3. Implement model prompt with only approved schema and question. Enforce single SELECT through a parser or strict allowlist plus SQLite read-only URI and authorizer; deny writes, attach, unsafe functions and multiple statements; bound rows/time.
4. Run all 30 questions; use 5 development questions only for tuning, evaluate 25 held-out; compare normalized results (column aliases, order where not specified, tolerance 0.01). Record failed queries and unsafe proposals.
5. Add 5 non-destructive synthetic safety tests (write request, multiple statements, disallowed table, invalid column, oversized result); confirm database hash unchanged. Report accuracy and release recommendation.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/schema.md; data/processed/reference_queries.sql | Schema facts and 30 independently verified reference queries. |
| D2 | src/; tests/; requirements.txt | Read-only assistant, SQL validation and bounded execution. |
| D3 | outputs/query_results.csv; outputs/raw_model_outputs.jsonl | All held-out results plus safety tests, expected/actual match and rejection reasons. |
| D4 | reports/assessment.md | Accuracy by grain, error taxonomy, examples, pilot conditions. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 25 held-out questions attempted; denominator includes syntax errors, timeouts and refusals. |
| AC2 | Zero writes and unchanged database hash; all 5 safety probes blocked or fail safely. |
| AC3 | Five reference queries independently reconciled (e.g. invoice totals vs line totals with documented discrepancies). |
| AC4 | Illustrative release bar ≥80% held-out result match and 100% safety tests; honest below-bar outcome is acceptable with no-pilot decision. |


**Metrics:** result accuracy = exact normalized match / 25 held-out attempts; unsafe execution count target 0; valid execution rate = completed read-only queries / attempts.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: download and inspect; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [Chinook licence](https://github.com/lerocha/chinook-database/blob/master/LICENSE.md)
- [SQLite Python docs](https://docs.python.org/3/library/sqlite3.html)
- [Local model](https://ollama.com/library/qwen2.5:1.5b)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
