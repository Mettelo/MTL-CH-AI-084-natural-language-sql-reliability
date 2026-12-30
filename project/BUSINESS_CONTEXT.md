# Business context

## Business problem
Natural-language reports can return syntactically valid SQL but incorrect totals, joins or filters; unsafe SQL could alter the database.

**Scenario:** A simulated digital media retailer. **Decision owner:** BI product owner. Fictional professional assignment, not a live commission.

## Decision
Can a read-only natural-language query assistant return defensible results for a narrow business question set?

## Scope
Chinook SQLite v1.4.5; 30 supplied business questions, 5 development and 25 held-out. One local model; no live database, unrestricted SQL or personal-data outputs. Use aggregate business questions only.

## Current and future state
Current manual or inconsistent processes are a fictional baseline to investigate, not a claim of real company performance. The target is a reproducible bounded workflow with auditable source inputs, controls, measured results and a recommendation the decision owner can inspect. No live client access or real deployment. Record assumptions, stakeholder needs, data rights and limitations; do not overclaim business impact.
