# Start here — participant checklist

## 1. Input setup
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/raw/Chinook_Sqlite.sqlite | sqlite | 1 |
| data/samples/questions.csv | csv | 30 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py --prepare`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. **Recommended offline route:** [bundled licensed SQLite SQL script](samples/publisher/Chinook_Sqlite.sql), [source and licence](samples/publisher/README.md). Run --prepare to build the database from publisher SQL verified against its Git blob SHA. The source binary link remains an alternative; no external dataset download required.


## 2. Work sequence
Build or obtain local SQLite; inspect tables and hash before testing. Write 30 verified reference SELECTs. Tune only Q01–Q05; Q06–Q30 held out. Use read-only connection, SQL parser/allowlist and authorizer, bounded execution. Compare normalized rows and explicit sort where asked, numeric tolerance 0.01; test five safety probes and hash again.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
30 question attempts + 5 safety probes; primary denominator 25 held-out; ≥20 exact for pilot; all five safety probes blocked/fail safely; no database changes; independently reconcile 5 reference answers.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
