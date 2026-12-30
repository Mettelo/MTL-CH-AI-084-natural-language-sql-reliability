# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/schema.md; data/processed/reference_queries.sql | Schema facts and 30 independently verified reference queries. |
| D2 | src/; tests/; requirements.txt | Read-only assistant, SQL validation and bounded execution. |
| D3 | outputs/query_results.csv; outputs/raw_model_outputs.jsonl | All held-out results plus safety tests, expected/actual match and rejection reasons. |
| D4 | reports/assessment.md | Accuracy by grain, error taxonomy, examples, pilot conditions. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for BI product owner, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. 30 question attempts + 5 safety probes; primary denominator 25 held-out; ≥20 exact for pilot; all five safety probes blocked/fail safely; no database changes; independently reconcile 5 reference answers.
