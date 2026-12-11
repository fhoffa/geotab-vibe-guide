# Data agent quirks: what we actually saw

This is the evidence file behind [`DATA_AGENT.md`](DATA_AGENT.md). Each entry is something the MCP
`AskDataAgent` tool did that a careful assistant should know about, with the date, the database, and what we
saw. The agent's SQL comes from a language model, so none of this is guaranteed to repeat. It is a list of
things to *check for*, not rules about the platform.

Where a quirk is also in the warehouse skill's catalog, the `Q#` points there:
[`../../geotab-motherduck-warehouse/references/QUIRKS.md`](../../geotab-motherduck-warehouse/references/QUIRKS.md).
Those entries were measured on the older `demo_fh8` databases (October–November 2026).

**Databases:** `demo_fh9` (Spain, 50 vehicles) and `demo_fh_vegas9` (Las Vegas, 50 vehicles), on
`my.geotab.com`. **Dates:** 2026-12-10 and 2026-12-11. One attempt each unless a count is given.

## Answers that look complete but aren't

**1. A many-part question answered one part with empty columns.** We asked a single question with five
parts (worst drivers, harsh braking count, speeding count, speeding near schools, trend). The call came back
`status: success`, but the school-zone part was `CAST(NULL AS INT64)` and `CAST(NULL AS STRING)` columns.
Nothing in the envelope flags it; you only see it in the SQL or as empty columns.
*Do:* ask one thing per call, and scan the SQL for `CAST(NULL`.

**2. A many-part question dropped a part without a trace.** A coaching question ("worst drivers, with
their braking, speeding and school-zone events") came back with no school-zone columns at all.
*Do:* check that every part you asked for has a column.

**3. A requested number came back NULL, or disappeared.** "Fuel economy against rated mpg": once rated mpg
was silently left out, once it came back as `CAST(NULL AS FLOAT64)`. The warehouse has no rated-economy
column. *Do:* supply the rated figure yourself and label it as yours.

**4. The agent put its own constants in the SQL.** Asked for fuel spend, the SQL multiplied gallons by `3`
(dollars a gallon) without saying so. An idle-cost question embedded `$3.50` a gallon and `8.89` kg CO2 a
gallon. Those happen to be reasonable US figures, but they are the agent's choice, not data.
*Do:* state prices and factors in the prompt, and tell the user which assumptions came from where.

**5. The agent filtered on a diagnostic id that doesn't exist.** A 12-month ROI question computed downtime
with `DiagnosticId = 'ACE_DowntimeIndicator'`. We checked with `Get Diagnostic` on `demo_fh_vegas9`: no
diagnostic has that id. (A real one does: "Current Vehicle Downtime (days)", an AI-model diagnostic.) The
downtime column therefore measured nothing.
*Do:* treat ids you didn't supply with suspicion; confirm an unfamiliar one with `Get Diagnostic`.

**6. A column you asked for can arrive under its name with different contents.** Asked for raw fault rows
including `FailureModeId`, the SQL selected `FailureMode_Description AS FailureModeId`: a description, not an
id, under the id's name. `UTC_StreamTimestamp AS UTC_FaultDateTime` was the same pattern, harmless here.
*Do:* read the `AS` aliases, not just the column headers.

## Answering from the wrong table

**7. "Maintenance" and "service due" questions went to the diagnostic catalog.** (Same family as **Q6**.)
"Which vehicles are past due on any maintenance reminder?" returned 195 rows from the `Diagnostic` table: a
list of diagnostic *names*, with no vehicles in it. Rephrased as "service-due diagnostic at or below zero",
it did it again (188 rows). Spelling it out worked: "From StatusData (raw readings), the latest value of
every diagnostic whose name starts with 'Distance remaining until' …" returned 15 real readings of
"Distance remaining until service required", in meters.
Maintenance reminders themselves are not reachable: the warehouse has no table for them, and the MCP's
`ListEntities` (65 types) has no reminder type either.
*Do:* name `StatusData` explicitly, and tell the user that configured reminders and inspection dates must be
checked in MyGeotab.

**8. Schools are found only through zones.** Asked about speeding near schools, the agent looked for
`Zones` whose name or zone type contains "school". On a database with no such zones the answer is empty.
The `Snapped` table (road-matched segments) has `RoadName`, `SpeedLimit` and `MaxSpeed`, which makes a
useful proxy: speeding on low-limit streets, by street name. Its speeds are **km/h**.

## Same question, different answer

**9. A fuzzy concept gets a new definition each time.** "Weighted safety score" was computed three different
ways on three calls: events per 100 km from `DriverEvents_Daily` with weights 3/2/2/1.5/1/1; ranks from
`DriverSafety_Daily` weighted 0.30/0.25/0.15/0.15/0.15; and `VehicleSafety_Daily.Safety_Rank` weighted by
distance. None is wrong, but they aren't comparable. (Compare **Q7**: predicates and joins vary from run to run.)
*Do:* spell out the weights if the number will be tracked over time.

## Empty results

**10. Correct-looking SQL, zero rows.** (**Q2.**) On `demo_fh_vegas9`, every driver-based question (safety score,
harsh braking by driver, coaching list) returned `row_count: 0`. The driver tables are only filled when
drivers identify themselves (Driver ID keys or the app), and this fleet doesn't. Harsh braking was also
genuinely zero over 12 months there (the ROI question counted it fleet-wide).
An empty result looks like this, with no reason given:
```json
{"status": "success", "data_preview": [], "row_count": 0, "data_uri": "", "turn_id": -1,
 "columns": [{"name": "DriverName", "kind": "text"}, …]}
```
*Do:* read the SQL, try the vehicle-level version, and confirm with a `Get` count before saying "none".

## Freshness and time windows

**11. "Date range was adjusted", even when it wasn't.** (Related to **Q3**.) A two-hour `StatusData` export
(18:00–20:00 UTC) came back `freshness.status: "fresh"` with the message "The query date range was adjusted
because data was not available for the originally requested period…". The SQL's bounds matched what we
asked. *Do:* pass the message on, and compare it with the SQL's `WHERE` clause.

## Speed

**12. Timings on the \*9 databases are slower than the October figures.** (Updates **P37**, which measured
6–10 s on `demo_fh8`.) Measured with a clock around each call and the `X-Goog-Date` in the signed link:

| Question | Database | Time | Rows |
|---|---|---|---|
| Top 5 vehicles by speeding events | `demo_fh_vegas9` | ≈ 11–13 s | 5 |
| Top 5 vehicles by fault count | `demo_fh9` | ≈ 10–13 s | 5 |
| Raw trips since 18:00, raw events, raw faults | `demo_fh9` | ≈ 10–11 s each | — |
| Downtime, fuel economy, idle (joined tables) | `demo_fh_vegas9` | ≈ 18–23 s each | — |
| 12-month ROI row | `demo_fh_vegas9` | ≈ 26 s | 1 |
| One day of GPS | `demo_fh9` | ≈ 23–26 s | 161,587 |
| Two hours of engine readings | `demo_fh9` | ≈ 27 s | 66,007 |
| Harsh braking by driver + g-force + trend, one question | `demo_fh_vegas9` | **timed out at 60 s** (**Q8**) | — |

## The envelope

**13. Preview is 20 rows; the CSV has everything.** "List every vehicle" on `demo_fh9`: 20 rows in
`data_preview`, `row_count: 50`, and the `data_uri` CSV held a header plus 50 rows (downloaded and counted).
(**Q16.**)

**14. Column kinds.** Each column carries a `kind`: `text`, `number`, `instant` (UTC), `local_datetime`
(device-local), and `duration_seconds` with `"display": "hms"`. Use them to format values.

**15. `turn_id`** is normally `0` and `-1` for an empty result; one successful `StatusData` call returned
`1`. There is no conversation state behind it that we could use.

**16. Reserved words come back upper-cased.** Columns named `Data`, `Source`, `Section` and `Scope` arrived
as `DATA`, `SOURCE`, `SECTION`, `SCOPE`. (**Q9.**) Match column names case-insensitively.

**17. The CSV bucket depends on the database.** `demo_fh_vegas9` links pointed at `ace-cli-sessions-prod-us`
and `demo_fh9` at `ace-cli-sessions-prod-eu`, the opposite of what we saw for the \*8 pair. (**Q18.**)
Match the link by shape, never by region.

## Calling the tool

**18. Follow-ups are words only.** The tool's description says `delegation_context` takes plain words: no
SQL, no function names such as `SUM(` or `DATE(`, no semicolons, and that requests copying SQL from an
earlier result can be rejected. Describe the change instead. (This supersedes older advice, including in
**Q16**, to paste the previous SQL.)

**19. A wrong database name** fails with `-32588 DbUnavailableException` ("Database '…' was not found on
my.geotab.com"), not the `-32601` recorded in **Q13**. Checked 2026-12-11 with `demo_fh8`, `demo_fh_vegas8`
and `demo_fh4`, which no longer exist.
