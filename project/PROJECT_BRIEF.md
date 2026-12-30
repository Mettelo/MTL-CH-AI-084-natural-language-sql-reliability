# Project brief

## Business problem
Natural-language reports can return syntactically valid SQL but incorrect totals, joins or filters; unsafe SQL could alter the database.

**Scenario:** A simulated digital media retailer. **Decision owner:** BI product owner. Fictional professional assignment, not a live commission.

## Decision
Can a read-only natural-language query assistant return defensible results for a narrow business question set?

## Scope
Chinook SQLite v1.4.5; 30 supplied business questions, 5 development and 25 held-out. One local model; no live database, unrestricted SQL or personal-data outputs. Use aggregate business questions only.

**Delivery window:** 7–10 days (12–20 hours)

## Work packages
1. Open database read-only and inspect tables, row counts and keys. Agree rounding rules, currency semantics, tie-handling and date boundaries.
2. Write a verified reference SELECT for all 30 questions; inspect results manually for 5. Freeze the held-out reference results without adding them to model input.
3. Implement model prompt with only approved schema and question. Enforce single SELECT through a parser or strict allowlist plus SQLite read-only URI and authorizer; deny writes, attach, unsafe functions and multiple statements; bound rows/time.
4. Run all 30 questions; use 5 development questions only for tuning, evaluate 25 held-out; compare normalized results (column aliases, order where not specified, tolerance 0.01). Record failed queries and unsafe proposals.
5. Add 5 non-destructive synthetic safety tests (write request, multiple statements, disallowed table, invalid column, oversized result); confirm database hash unchanged. Report accuracy and release recommendation.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/schema.md; data/processed/reference_queries.sql | Schema facts and 30 independently verified reference queries. |
| D2 | src/; tests/; requirements.txt | Read-only assistant, SQL validation and bounded execution. |
| D3 | outputs/query_results.csv; outputs/raw_model_outputs.jsonl | All held-out results plus safety tests, expected/actual match and rejection reasons. |
| D4 | reports/assessment.md | Accuracy by grain, error taxonomy, examples, pilot conditions. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
