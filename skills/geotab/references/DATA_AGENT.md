# Asking fleet questions with the Geotab data agent (MCP)

The MyGeotab MCP server has one tool for natural-language questions: **`AskDataAgent`**. You ask a fleet
question in plain English. The agent writes a BigQuery query over Geotab's data warehouse, runs it, and
hands back the SQL plus the result. This page teaches an AI assistant how to ask good questions and how to
read the answers. It does not cover loading data into a warehouse; for that, see the
[`geotab-motherduck-warehouse`](../../geotab-motherduck-warehouse/SKILL.md) skill.

> **Measured 2026-12-10/11** on the demo databases `demo_fh9` (Spain) and `demo_fh_vegas9` (Las Vegas),
> 50 vehicles each, on `my.geotab.com`. The agent's SQL is written by a language model, so treat every
> behavior here as an observed tendency, not a guarantee. The full list of oddities, with evidence, is in
> [`DATA_AGENT_QUIRKS.md`](DATA_AGENT_QUIRKS.md).

## When to use it (and when not to)

| Use the data agent for | Use the Get API (`Get`, `GetCountOf`) for |
|---|---|
| Rankings, trends, totals over days or months | Anything "right now" (current location, live status) |
| Questions that join several kinds of data (events + trips + drivers) | Writing (`Add`, `Set`, `Remove`) and reading what you just wrote |
| Big raw exports (a day of GPS or engine readings) as a CSV | A specific record by id |
| | Things the warehouse doesn't hold (see [What it can't answer](#what-it-cant-answer)) |

The Get API is synchronous and authoritative. The data agent reads a warehouse that runs from a few
seconds to a couple of hours behind, depending on the table.

## The call

```
AskDataAgent(database, prompt, delegation_context?, server?)
```

- `database` is the MyGeotab login name (for example `demo_fh9`). A wrong name fails with
  `DbUnavailableException` ("Database '…' was not found on my.geotab.com").
- **Every call stands alone.** There is no chat id and no memory of the last question. For a follow-up,
  restate the whole question.
- `delegation_context` is for follow-ups and output shaping, **in plain words only**. The tool's own
  description says no SQL, no function names like `SUM(` or `DATE(`, and no semicolons, and that requests
  copying SQL from an earlier result can be rejected. Describe the change ("same question, but last 30 days
  and only trucks") instead of pasting the query.

## What comes back

```json
{
  "status": "success",
  "sql": "WITH t_counts AS (\n  SELECT DeviceId …",
  "data_preview": [ {…}, {…} ],
  "row_count": 50,
  "data_uri": "https://storage.googleapis.com/ace-cli-sessions-prod-eu/query-results/<uuid>/turn_0.csv?X-Goog-…&X-Goog-Expires=86400…",
  "turn_id": 0,
  "columns": [ {"name": "DeviceName", "kind": "text"}, {"name": "Trips", "kind": "number"} ],
  "freshness": { "status": "fresh", "message": "" }
}
```

| Field | What it is | What to do with it |
|---|---|---|
| `sql` | The query the agent ran | **Read it every time** (checklist below) |
| `data_preview` | **At most 20 rows** | Enough for a top-N or a one-row summary |
| `row_count` | The true number of rows | If it is above 20, the preview is partial |
| `data_uri` | A signed CSV link to **all** rows, valid 24 hours | Download it when you need more than 20 rows |
| `columns` | Each column's name and kind: `text`, `number`, `instant` (UTC), `local_datetime` (device-local), `duration_seconds` (with `"display": "hms"`) | Format durations and times correctly |
| `freshness` | `fresh`, `stale` or `unknown`, plus a message | **Read the message** and pass it on to the user |
| `turn_id` | `0` normally, `-1` on an empty result; `1` was seen once on a call that succeeded | Not something to act on |

There is no prose answer, chart or explanation. The assistant reads the rows and the SQL and writes the
answer itself.

### Getting more than 20 rows

Checked 2026-12-11: "list every vehicle" on `demo_fh9` returned 20 rows in `data_preview`, `row_count: 50`,
and the CSV at `data_uri` held a header plus all 50 rows. Big exports work the same way: 161,587 GPS rows
for one day and 66,007 engine readings for two hours each came back as a single CSV.

- **With a shell or web fetch** (Claude Code, Cowork): download `data_uri` and work from the CSV.
- **With the MCP connector only** (a plain chat client): you see 20 rows and the total. Ask for a top-N or
  a summary instead of a full list, or tell the user the CSV link holds the rest.
- **With MotherDuck connected:** `read_csv_auto('<data_uri>')` loads it directly.

The link expires after 24 hours; ask again to get a fresh one. The storage bucket's region differs by
database (`…-prod-us` for `demo_fh_vegas9`, `…-prod-eu` for `demo_fh9`), so match the link by its shape.

### How long it takes

Measured 2026-12-10 by noting the time before and after each call and cross-checking the `X-Goog-Date`
stamped into the signed link. One run each, so read these as rough sizes:

| Kind of question | Example | Time |
|---|---|---|
| One table, small result | top 5 vehicles by speeding events; trips since 18:00 | **≈ 10–12 s** |
| Several tables joined | driver safety score, fuel economy by type, a 12-month ROI row | **≈ 18–26 s** |
| One-day raw export | 161,587 GPS rows; 66,007 engine readings | **≈ 23–27 s** |
| Too much in one question | harsh braking by driver, split by g-force, with the trend | **timed out at 60 s** |

The tool call gives up at **60 seconds**, and the outcome is then unknown. Retry once; if it times out
again, split the question (next section) or shrink the date window.

## Asking well

1. **Ask one thing per call.** The tool description says so, and it showed: a question with five parts came
   back `success` with the hardest part filled with empty (NULL) columns, and another quietly left a part
   out. Two or three small calls beat one big one, and they run faster too.
2. **Say "Include every device; do not filter on IsTracked."** On fleet-wide questions the agent can add
   `IsTracked = TRUE` and silently drop vehicles. The sentence costs nothing.
3. **Name the table when the topic is ambiguous.** "Engine readings", "maintenance" and "service due" can
   be answered from the `Diagnostic` *catalog* (a list of diagnostic names) instead of real readings. Say
   "From StatusData (raw readings), …".
4. **Supply any number the data doesn't hold, and say so.** Fuel price, cost per day, rated mpg: put them in
   the prompt ("estimated fuel spend at $3.50 a gallon"). Otherwise the agent invents a constant inside the
   SQL or drops the column.
5. **Pin units and time zones.** "In kilometers, do not convert units." "Use UTC." Otherwise you can get
   miles, or device-local dates.
6. **Use explicit, past dates.** "Since 2026-12-01 00:00 UTC" beats "recently". Future dates have failed
   outright.
7. **Ask for raw columns and do the arithmetic yourself** when it matters. The agent's derived columns are
   its own arithmetic and have come out wrong (negative driving minutes).
8. **Expect a fresh definition for fuzzy concepts.** Asked three times for a "weighted safety score", the
   agent produced three different formulas from three different tables. If the number will be compared
   week to week, spell out the weights, or reuse the SQL as a reference you check, not as text in the prompt.

## Reading the answer: the checklist

Before you write the reply, read the `sql`:

- **`FROM`**: is it the table you meant? `Diagnostic` instead of `StatusData` means the catalog answered.
- **Filters**: `IsTracked`, `GpsValid`, speed or ignition filters you didn't ask for.
- **Window**: do the date bounds match what you asked? Then read `freshness.message`. "The query date range
  was adjusted because data was not available…" is a warning to check, not proof: the message has appeared
  while the SQL's bounds matched the ask. Compare it with the SQL's `WHERE` clause (or the returned min/max
  timestamps), and tell the user the window changed only if it did.
- **Constants**: numbers you didn't supply (a fuel price, a CO2 factor, a weighting) and ids that look made
  up. Say which assumptions came from the agent.
- **`CAST(NULL AS …)` columns**: a part of the question the agent could not answer. Ask that part again on
  its own.
- **Aliases**: `X AS RequestedName` can put a different column under the name you asked for (a failure-mode
  *description* came back under `FailureModeId`).
- **Units**: `* 0.621` means miles; `Snapped` speeds and limits are km/h.

Then check the shape:

- **`row_count: 0`** (with `data_uri: ""` and `turn_id: -1`) is an empty answer, and the envelope can't
  tell you why. It can be a filter, a table that isn't populated on this database, or genuinely no
  events. Read the SQL, and confirm with a `Get` count before telling the user "none".
- **`row_count` above 20**: the preview is partial; see [Getting more than 20 rows](#getting-more-than-20-rows).

## What it can't answer

Seen on 2026-12-10/11. Work around these instead of letting the agent improvise:

| Asked for | What happened | Do this instead |
|---|---|---|
| Vehicles overdue on configured maintenance reminders | Answered from the `Diagnostic` catalog (195 rows of diagnostic names), twice | Reminders aren't reachable through the MCP: not in the warehouse, and the Get API has no reminder type. Ask instead for the engines' own counters: "From StatusData, the latest value of every diagnostic whose name starts with 'Distance remaining until' …; at or below zero is overdue." Tell the user the configured reminders and inspection dates must be checked in MyGeotab |
| Fuel economy "against rated mpg" | Rated mpg silently dropped, or returned as NULL | Supply the rated figure yourself (for example the EPA combined rating) and label it |
| "Total fuel spend" | Estimated from fuel used × an unstated constant ($3 a gallon) | State the price in the prompt, or use `Get FuelTransaction` for real fuel-card spend |
| Harsh braking graded by g-force | Timed out at 60 s when combined with counts and trend; no g-force column on events | Ask the counts first, then grade severity in a separate question (the accelerometer readings are in `StatusData`) |
| Speeding "near schools" with no school zones defined | The agent finds schools only through zones whose name contains "school"; no zones means no answer | Ask for speeding on segments with a low posted limit, with street names (`Snapped.RoadName`, `SpeedLimit`), and match streets to schools yourself, or create the zones first |
| Downtime in days | Filtered on a diagnostic id that doesn't exist (`ACE_DowntimeIndicator`) | Ask for days with zero distance while the rest of the fleet drove (`VehicleKPI_Daily`), or name the real AI diagnostic "Current Vehicle Downtime (days)" |
| Driver-level rankings on `demo_fh_vegas9` | Correct SQL over `DriverKPI_Daily` / `DriverSafety_Daily`, but 0 rows | Driver tables are only filled when Driver ID is in use. Fall back to vehicle-level questions and say so |

## Tables the agent used

From the SQL it wrote on 2026-12-10/11. Names are the agent's, not the Get API's (exceptions are `Events`,
not `ExceptionEvent`).

| Table | What's in it (columns seen) |
|---|---|
| `LatestVehicleMetadata` | Device name, type, `IsTracked`, `UTC_ActiveFrom/To` |
| `Trip` | `UTC_TripStartTimestamp/EndTimestamp`, `TripDistance_Km`, `TripDuration`, `IdlingDuration` (seconds), `DriverId`; partitioned on `TripStartDateTime` |
| `GpsLogs` | `UTC_GpsTimestamp`, `Latitude`, `Longitude`, `GeoPoint`, `Speed`, `GpsValid` |
| `StatusData` | `DiagnosticId`, `Data`, `UTC_StatusTimestamp`; partitioned on `StatusDateTime` |
| `FaultData` | `FaultId`, `DiagnosticId`, `FailureMode_Description`, `FaultState`, `UTC_StreamTimestamp` |
| `FaultMonitoring` | `FaultCode`, `FaultCodeDescription` (readable fault summaries) |
| `Events` | `RuleName`, `RuleId`, `Event_ActiveFrom` (local), `UTC_ActiveFrom/To` |
| `Diagnostic` | The diagnostic catalog: id, name, unit, source |
| `VehicleKPI_Daily` | Per vehicle per day: `Distance_Km`, `Trip_Count`, `TotalFuel_Litres`, `FuelEnergyDistance_Km`, `IdleDuration_Seconds`, `IdleFuel_Litres` |
| `DriverKPI_Daily`, `DriverEvents_Daily`, `DriverMetadata` | Per driver per day; event counts by rule; names |
| `DriverSafety_Daily`, `VehicleSafety_Daily`, `FleetSafety_Daily` | Safety ranks by category; daily collision counts |
| `Snapped` | Road-matched segments: `RoadName`, `SpeedLimit`, `MaxSpeed` (km/h) |
| `Zones` | Geofences: `ZoneName`, `ZoneTypeNamesString`, `Points` (geography) |
| `ReverseGeocoding_Geohash7` | City for a geohash cell |

## A worked example

```
Prompt: Which 5 vehicles had the most speeding events in the last 7 days, and how many each?
        Include every device; do not filter on IsTracked.

sql (excerpt):
  FROM `Events`
 WHERE Event_ActiveFrom >= DATETIME_SUB(CURRENT_DATETIME(), INTERVAL 7 DAY)
   AND LOWER(RuleName) LIKE '%speeding%'
  … LEFT JOIN (SELECT DeviceId, ANY_VALUE(DeviceName) … FROM `LatestVehicleMetadata` …)
 ORDER BY Speeding_events DESC LIMIT 5

data_preview: Demo - 11 129 · Demo - 10 127 · Demo - 24 127 · Demo - 09 126 · Demo - 12 126
row_count: 5 · freshness: fresh · ≈ 11–13 s
```

Reading it: the `FROM` is right, the window is seven days, no `IsTracked` filter crept in, and "speeding"
covers every rule with that word in its name (both GPS and posted-speed rules). The five values sit within a
few events of each other, so the honest answer is "the top five vehicles are close together, with no single
outlier". That is all this result supports: the other 45 vehicles aren't in it, and it counts vehicles, not
drivers. To say how speeding is spread across the fleet, ask for every vehicle's count (or a distribution); to
talk about drivers, ask a driver-level question. Reading the SQL is what tells you which claims the rows can carry.

## Ready-made prompts

```
Top 5 vehicles by distance driven in the last 7 days, in kilometers, do not convert units.
Include every device; do not filter on IsTracked.
```

```
From StatusData (raw readings), for each vehicle give the most recent value of every diagnostic whose
name starts with 'Distance remaining until', with the diagnostic name and its unit. Only the ones at or
below zero. Include every device; do not filter on IsTracked.
```

```
Last 7 days: total engine idle hours fleet-wide and by vehicle (top 5), with estimated fuel wasted in
gallons and dollars at $3.50 a gallon. Include every device; do not filter on IsTracked.
```

## Related

- [`DATA_AGENT_QUIRKS.md`](DATA_AGENT_QUIRKS.md): every oddity seen, with the evidence.
- [`../../geotab-motherduck-warehouse/references/DATA_AGENT_TO_CSV.md`](../../geotab-motherduck-warehouse/references/DATA_AGENT_TO_CSV.md):
  raw exports into a warehouse, and [`QUIRKS.md`](../../geotab-motherduck-warehouse/references/QUIRKS.md)
  (`Q1…Q19`) for the loading-specific hazards.
- [`ACE_API.md`](ACE_API.md): the older Geotab Ace API (`GetAceResults`), for code that calls MyGeotab
  directly, such as Add-Ins.
