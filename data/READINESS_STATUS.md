# Data-readiness review — 30 December 2026

**Status:** Default data/fixture readiness checks passed on a clean local copy.

```text
OK data/raw/Chinook_Sqlite.sqlite records: 412
OK data/samples/questions.csv records: 30
Input checks: 2 of 2 passed; format/fields/count only.
```

Additional test: rebuilt SQLite from the original publisher SQL, opened in read-only mode and counted 412 invoices.

The default source is bundled or Mettelo-authored. No separate external dataset download is required. Follow the [download guide](DOWNLOAD_GUIDE.md) and rerun the input check on your machine.

This verifies source format, expected fields and counts only, not the participant's implementation, model performance, production fitness or all software installs. Record your own hashes and scope in the source manifest.
