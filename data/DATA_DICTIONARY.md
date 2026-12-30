# Data dictionary — initial contract

**Grain and source:** Chinook SQLite sample database (1.02 MB) and supplied 30 benchmark questions. Verify actual schema before writing queries.

**Expected fields:** Invoice, InvoiceLine, Customer, Track, Album, Artist, Genre, MediaType, Playlist, PlaylistTrack; verify actual table and column names via sqlite_master and PRAGMA table_info. Questions: question_id, split, business_question, result_grain, validation_rule.

## Field-level reference

Invoice.InvoiceId: PK; CustomerId: customer FK; InvoiceDate: date; Total: billed total; BillingCountry: country. InvoiceLine.InvoiceId/TrackId: joins; UnitPrice, Quantity: line revenue. Track.AlbumId/GenreId/MediaTypeId: dimension joins; Milliseconds: duration. questions.question_id/split: Q01–05 dev, Q06–30 held out; validation_rule is evaluator guidance.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
