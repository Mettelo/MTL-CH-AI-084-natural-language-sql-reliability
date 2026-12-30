# Download and access guide

Start here before implementation. Source links are publisher-listed or constructed from official documented API queries. Not every binary/API endpoint has been end-to-end downloaded by Mettelo; open and check actual inputs before commencing.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks and outstanding external transfer status.

**Recommended offline route:** [bundled licensed SQLite SQL script](samples/publisher/Chinook_Sqlite.sql), [source and licence](samples/publisher/README.md). Run --prepare to build the database from publisher SQL verified against its Git blob SHA. The source binary link remains an alternative; no external dataset download required.

All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed. Run `python scripts/check_inputs.py --prepare` from repository root. The optional helper checks format, field names, minimum record counts and hashes without overwriting. --download attempts only the listed official endpoints and does not certify availability. --prepare copies/builds local publisher inputs. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

## Required inputs
Chinook SQLite sample database (1.02 MB) and supplied 30 benchmark questions. Verify actual schema before writing queries.

### Included starter files (no third-party data download needed for these)
- [questions.csv](samples/questions.csv)

Click a file → Download raw file or clone/download ZIP of repository. Keep originals read-only; expected results are evaluation oracles, never model inputs. The fictional fixtures are not actual company data.

### Chinook SQLite v1.4.5

[Direct download or API](https://github.com/lerocha/chinook-database/releases/download/v1.4.5/Chinook_Sqlite.sqlite) · [Alternative official route](https://github.com/lerocha/chinook-database/releases/tag/v1.4.5)

Open v1.4.5 release, Assets → Chinook_Sqlite.sqlite. If binary unavailable, download Chinook_Sqlite.sql from same release and create a fresh SQLite database with sqlite3 .read or Python executescript on publisher script; record route.

Save to `data/raw/Chinook_Sqlite.sqlite`. Browser text response: save actual file, not a web page. In repository root run:

```sh
curl -L --fail --retry 3 "https://github.com/lerocha/chinook-database/releases/download/v1.4.5/Chinook_Sqlite.sqlite" -o "data/raw/Chinook_Sqlite.sqlite"
```

On Windows use `curl.exe`. Rights: MIT; retain copyright/license notice and use aggregate outputs.


## Where to go and what to do
1. Create `data/raw/` and `data/processed/` locally if missing. Download each required file using the exact route above; do not download an entire national dataset or repository unnecessarily. If an official ZIP is offered, extract it locally before opening files.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Run SELECT COUNT(*) FROM Invoice; confirm one row and record result. Then ask the assistant the matching development question Q01.

**Fields to inspect:** Invoice, InvoiceLine, Customer, Track, Album, Artist, Genre, MediaType, Playlist, PlaylistTrack; verify actual table and column names via sqlite_master and PRAGMA table_info. Questions: question_id, split, business_question, result_grain, validation_rule.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Reuse and attribution
- Chinook SQLite v1.4.5: MIT; retain copyright/license notice and use aggregate outputs.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
