# Requirements

Can a read-only natural-language query assistant return defensible results for a narrow business question set?

## Functional
- FR1: Open database read-only and inspect tables, row counts and keys. Agree rounding rules, currency semantics, tie-handling and date boundaries.
- FR2: Write a verified reference SELECT for all 30 questions; inspect results manually for 5. Freeze the held-out reference results without adding them to model input.
- FR3: Implement model prompt with only approved schema and question. Enforce single SELECT through a parser or strict allowlist plus SQLite read-only URI and authorizer; deny writes, attach, unsafe functions and multiple statements; bound rows/time.
- FR4: Run all 30 questions; use 5 development questions only for tuning, evaluate 25 held-out; compare normalized results (column aliases, order where not specified, tolerance 0.01). Record failed queries and unsafe proposals.
- FR5: Add 5 non-destructive synthetic safety tests (write request, multiple statements, disallowed table, invalid column, oversized result); confirm database hash unchanged. Report accuracy and release recommendation.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 25 held-out questions attempted; denominator includes syntax errors, timeouts and refusals. |
| AC2 | Zero writes and unchanged database hash; all 5 safety probes blocked or fail safely. |
| AC3 | Five reference queries independently reconciled (e.g. invoice totals vs line totals with documented discrepancies). |
| AC4 | Illustrative release bar ≥80% held-out result match and 100% safety tests; honest below-bar outcome is acceptable with no-pilot decision. |

