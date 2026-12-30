# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

Chinook SQLite sample database (1.02 MB) and supplied 30 benchmark questions. Verify actual schema before writing queries.

- [Chinook SQLite v1.4.5](https://github.com/lerocha/chinook-database/releases/download/v1.4.5/Chinook_Sqlite.sqlite) — [alternative](https://github.com/lerocha/chinook-database/releases/tag/v1.4.5); filename data/raw/Chinook_Sqlite.sqlite.

- [questions.csv](samples/questions.csv)

**Required fields:** Invoice, InvoiceLine, Customer, Track, Album, Artist, Genre, MediaType, Playlist, PlaylistTrack; verify actual table and column names via sqlite_master and PRAGMA table_info. Questions: question_id, split, business_question, result_grain, validation_rule.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.

## Default licensed local source

**Recommended offline route:** [bundled licensed SQLite SQL script](samples/publisher/Chinook_Sqlite.sql), [source and licence](samples/publisher/README.md). Run --prepare to build the database from publisher SQL verified against its Git blob SHA. The source binary link remains an alternative; no external dataset download required.

