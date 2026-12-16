## Technical Design & Implementation Spec

Cross-Asset Financial Intelligence Platform · INCEPTRIX 3.0 · Version 1.0 · 15 December 2026

Companion to the Project Scope & Team Execution Plan. The scope plan says what we build and why. This document says how: architecture, database, API contracts, calculation methods, frontend integration and the task breakdown for the first vertical slice.

## 1. How to use this document

- Source of truth for contracts. The schema (section 4), API shapes (section 5) and calculation definitions (section 6) are the agreed interfaces. Change them through a pull request, not in chat.

- Scope rule still applies. Anything that does not strengthen the event → instruments → impact workflow goes to future scope.

- Items marked VERIFY are facts we have not confirmed (licences, endpoint details, series codes). Confirm them against the official documentation and record the result in the Data Source Register before relying on them.

## 2. Architecture

One Flask application organised into modules, one PostgreSQL database, one Redis instance, one React app. No microservices.

```
External sources (EIA, World Bank, CFTC, GDELT, ...)
↓ scheduled / manual runs
backend/ingestion → fetch → validate → transform → upsert
↓
PostgreSQL (system of record) + Redis (read cache)
↓
backend/api (Flask blueprints, JSON only)
backend/analytics (pure functions over pandas DataFrames)
↓
frontend (React + TypeScript + Tailwind)
```

## Design rules

- 1. The API never calls external sources. Only ingestion talks to external sources. The dashboard keeps working when a source is down.


- 2. Analytics are pure functions. They take DataFrames in and return DataFrames or dicts out, with no database or Flask imports. This makes them unit-testable against hand-calculated numbers.

- 3. Every response carries provenance. Source, frequency and last-updated time travel with the data to the UI.

- 4. Nothing simulated is shown as real. Sample data is allowed during development but must be labelled in the UI (section 7.3).

## Suggested repository layout

```
repo/
backend/
app/__init__.py # Flask app factory
app/config.py # env-based settings
app/api/ # blueprints: market.py, instruments.py,
events.py, derivatives.py
app/analytics/ # returns.py, event_window.py, correlation.py,
observations.py
app/db/ # connection, models or SQL helpers
ingestion/ # one module per source: eia.py, worldbank.py,
cftc.py, gdelt.py
ingestion/common.py # validation, upsert helpers, run logging
migrations/ # numbered .sql files
tests/
frontend/ # the GFIW Terminal project
docs/ # data source register, decisions, architecture
diagrams
.env.example
```

## 3. Environments and configuration

| Item | Decision |
| --- | --- |
| Python | 3.11 or newer, virtual environment per developer |
| Dependencies | requirements.txt pinned to exact versions |
| Database | PostgreSQL 15 or newer, one shared dev schema |
|   | via migrations; each developer can also run it |
|   | locally |


| Item | Decision |   |
| --- | --- | --- |
| Secrets | .env file, never committed. .env.example | lists |
|   | variable names only ( DATABASE_URL , REDIS_URL , |   |
|   | EIA_API_KEY ) |   |
| CORS | Flask allows the frontend dev origin only |   |
| Branching | main is protected. Feature branches named |   |
|   | module/short-description . Merge by pull |   |
|   | request with one review |   |

## 4. Database design

Principles: store raw observations with provenance, keep one row per instrument per date per source, never overwrite history silently, and use NUMERIC for prices.

## 4.1 Core DDL (migration 001)

```
CREATE TABLE data_sources (
source_id SERIAL PRIMARY KEY,
name TEXT NOT NULL UNIQUE,
website TEXT NOT NULL,
method TEXT NOT NULL, -- 'api' | 'csv_download'
frequency TEXT NOT NULL, -- 'daily' | 'weekly' | 'monthly' |
'event'
licence TEXT, -- VERIFY before use
attribution TEXT,
last_verified DATE
);
CREATE TABLE asset_classes (
asset_class_id SERIAL PRIMARY KEY,
code TEXT NOT NULL UNIQUE, --
'EQUITY','INDEX','COMMODITY','FX','BOND'
name TEXT NOT NULL
);
CREATE TABLE exchanges (
exchange_id SERIAL PRIMARY KEY,
code TEXT NOT NULL UNIQUE, -- 'NSE','NYSE','CME','MCX'
name TEXT NOT NULL,
country CHAR(2),
timezone TEXT
);
```


```
CREATE TABLE instruments (
instrument_id SERIAL PRIMARY KEY,
symbol TEXT NOT NULL UNIQUE, -- internal id, e.g.
'BRENT','WTI','USDINR'
name TEXT NOT NULL,
asset_class_id INT NOT NULL REFERENCES asset_classes,
exchange_id INT REFERENCES exchanges,
currency CHAR(3), -- quote currency
unit TEXT, -- 'USD/bbl', 'INR per USD', 'index
points'
country CHAR(2),
sector TEXT,
active BOOLEAN NOT NULL DEFAULT TRUE
);
CREATE TABLE market_prices (
instrument_id INT NOT NULL REFERENCES instruments,
obs_date DATE NOT NULL,
open NUMERIC(18,6),
high NUMERIC(18,6),
low NUMERIC(18,6),
close NUMERIC(18,6) NOT NULL,
volume NUMERIC(20,2),
source_id INT NOT NULL REFERENCES data_sources,
ingested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
PRIMARY KEY (instrument_id, obs_date, source_id)
);
CREATE INDEX ix_prices_date ON market_prices (obs_date);
CREATE TABLE bond_yields (
instrument_id INT NOT NULL REFERENCES instruments,
obs_date DATE NOT NULL,
yield_pct NUMERIC(8,4) NOT NULL,
source_id INT NOT NULL REFERENCES data_sources,
PRIMARY KEY (instrument_id, obs_date, source_id)
);
CREATE TABLE news_events (
event_id SERIAL PRIMARY KEY,
title TEXT NOT NULL,
summary TEXT,
category TEXT NOT NULL, --
'supply_disruption','conflict','policy','macro'
event_date DATE NOT NULL, -- first date the market could react
countries TEXT[],
```


```
commodities TEXT[],
source_url TEXT,
source_id INT REFERENCES data_sources,
curated BOOLEAN NOT NULL DEFAULT FALSE, -- reviewed by a team
member
created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE event_instruments (
event_id INT NOT NULL REFERENCES news_events ON DELETE CASCADE,
instrument_id INT NOT NULL REFERENCES instruments,
relationship TEXT NOT NULL, -- 'direct','related','potential'
rationale TEXT NOT NULL, -- one sentence, shown in the UI
PRIMARY KEY (event_id, instrument_id)
);
CREATE TABLE ingestion_runs (
run_id SERIAL PRIMARY KEY,
source_id INT NOT NULL REFERENCES data_sources,
started_at TIMESTAMPTZ NOT NULL DEFAULT now(),
finished_at TIMESTAMPTZ,
status TEXT NOT NULL, -- 'ok','partial','failed'
rows_read INT,
rows_written INT,
rows_rejected INT,
message TEXT
);
```

## 4.2 Derivatives and watchlists (migration 002, after the first slice)

- we cannot verify stay NULL . We do not fill them with guesses. futures_contracts : contract_id , instrument_id , exchange_id , contract_code , expiry_date , lot_size , tick_size , multiplier , source_id , verified_on . Fields

- settlement_price , source_id . Weekly CFTC rows are tagged with the source's frequency so the UI can label them correctly. derivatives_metrics : contract_id , obs_date , open_interest , volume ,

- watchlists and watchlist_items : user-created lists. Authentication is not in the MVP, so a single default list is acceptable.

## 4.3 Design notes

- Primary key includes source_id . Two sources can report the same instrument on the same day. We keep both and the API picks one by a defined precedence.


- Upserts, not deletes. Re-running ingestion must be safe: INSERT ... ON CONFLICT (instrument_id, obs_date, source_id) DO UPDATE .

- Units live on instruments . Brent in USD/bbl and USD/INR in rupees per dollar are never mixed in one table column without that metadata.

- event_date means the first date the market could react. For an event that happens after a market closes, use the next trading day. The event record documents this choice.

## 5. API contracts

All endpoints return JSON with a common envelope. Errors use standard HTTP status

codes with { "error": { "code": "...", "message": "..." } } .

## 5.1 Envelope

```
{
"data": { },
"meta": {
"sources": [{ "name": "U.S. EIA", "frequency": "daily", "last_updated":
"2026-12-14" }],
"generated_at": "2026-12-15T09:30:00Z"
}
}
```

last_updated is the latest observation date or ingestion time of the underlying data, not the time of the HTTP request. This is what the status bar and panel footers display.

## 5.2 Endpoints

| Endpoint | Purpose | Notes |
| --- | --- | --- |
| GET /api/health | Liveness and | Used by the status |
|   | database check | bar feed indicator |
| GET /api/instruments? | Instrument list | Filter by asset class, |
| asset_class=COMMODITY |   | country, active |
| GET | Historical series | Dates as YYYY-MM- |
| /api/instruments/{symbol}/history? |   | DD ; defaults to last |
| from=&to= |   | year |


| Endpoint | Purpose | Notes |
| --- | --- | --- |
| GET /api/market/overview | Latest value and | One row per |
|   | change per tracked | instrument, with |
|   | instrument | as_of date |
| GET /api/events? | Event feed | Paginated with |
| category=&from=&to=&q= |   | limit and offset |
| GET /api/events/{id} | Event detail with | Includes rationale |
|   | mapped instruments | per mapping |
| GET /api/events/{id}/impact? | Event-window | Section 6.3 defines |
| pre=5&post=10 | analysis | the calculation |
| GET /api/derivatives/{contract_id} | Contract reference, | After the first slice |
|   | OI, volume |   |

## 5.3 History response

```
{
"data": {
"symbol": "BRENT", "name": "Brent crude (spot)", "unit": "USD/bbl",
"bars": [
{ "date": "2019-09-13", "close": 60.22 },
{ "date": "2019-09-16", "close": 69.02 }
]
},
"meta": { "sources": [ ... ], "generated_at": "..." }
}
```

The numbers above only illustrate the shape. Real values come from the database. Daily spot series usually carry a single close rather than a full OHLC bar; the chart component must accept both.


## 5.4 Event impact response

```
{
"data": {
"event": { "id": 1, "title": "...", "event_date": "2019-09-16" },
"window": { "pre": 5, "post": 10, "base_date": "2019-09-13" },
"instruments": [
{
"symbol": "BRENT", "relationship": "direct", "rationale": "...",
"series": [ { "offset": -5, "date": "...", "indexed": 99.1 }, ... ],
"summary": { "return_pct": 0.0, "max_move_pct": 0.0, "vol_pre": 0.0,
"vol_post": 0.0 },
"data_quality": { "missing_days": 0 }
}
],
"observations": [ "..." ]
},
"meta": { ... }
}
```

The series array is already rebased to 100 at the base date, so the frontend only plots it.

## 5.5 Caching

- Cache keys: history:{symbol}:{from}:{to} , overview , impact:{event_id}: {pre}:{post} .

- TTL: match the source frequency. Daily series: a few hours. Event impact: until the next ingestion run for any mapped instrument.

- Invalidate the relevant keys at the end of each successful ingestion run.

- The API must still work with Redis switched off. Cache is an optimisation, not a dependency.

## 6. Analytics specification

All definitions are written so that two team members can calculate the same number by hand.

## 6.1 Returns

- Simple return: r_t = P_t / P_(t-1) − 1

- Log return: l_t = ln(P_t / P_(t-1)) . Used for volatility and correlation because log returns add over time.

- Percentage change over a period: (P_end / P_start − 1) × 100 .


- For yields, report the change in basis points, not percentage change.

## 6.2 Volatility and correlation

- Annualised volatility: standard deviation of daily log returns × √252. For commodities and FX that trade on different calendars, state the number of observations used.

- Correlation: Pearson correlation of daily log returns on dates present in both series (inner join on date). Use a fixed lookback, 60 trading days by default. Do not correlate price levels.

- Minimum sample: if fewer than 20 overlapping observations exist, return null and display "insufficient data".

## 6.3 Event-window analysis

Inputs: event_date , pre (default 5), post (default 10), list of mapped instruments.

- 1. Base date: the last trading day strictly before event_date for that instrument. Each instrument has its own calendar, so each gets its own base date.

- 2. Window: the pre trading days up to and including the base date, and the post trading days from event_date onward. Offsets are in trading days: 0 is the first reaction day.

- 3. Rebase: indexed_t = 100 × P_t / P_base .

## 4. Summary per instrument:

- return_pct : from base date to the last day of the window.

- max_move_pct : largest absolute deviation from 100 inside the post window.

- vol_pre and vol_post : annualised volatility of log returns in each half. Treat these as indicative, since the windows are short.

- 5. Missing data: if a day is missing inside the window, do not interpolate. Count it in data_quality.missing_days and show it in the UI.

- 6. Comparison events (later): repeat the same calculation for events of the same category and show the results side by side. Report how many events were compared.

## 6.4 Observation text

Observations are generated from templates, filled only with calculated values. No free- form text is generated from the numbers.

- Template example: "{symbol} {rose|fell} {abs(return_pct):.1f}% from {base_date} to {end_date}."

- Pair template: "Over the same window {symbol_a} {rose|fell} while {symbol_b} {rose|fell}."


- Wording rules: use "coincided with", "over the same window" and "may indicate". Never use "caused", "because of" or "proves".

- Every observation is shown beside its chart and the sample size, so a reviewer can verify it.

- Do not present an observation if missing_days exceeds 20% of the window.

## 6.5 Known limits (state these on the screen)

- Event windows contain other news. Movement during the window is not isolated to one event.

- Short windows give noisy volatility estimates.

- Spot series, futures series and equity prices differ in trading hours and calendars. Day alignment is approximate.

- Correlation measures co-movement only.

## 7. Frontend integration

The GFIW Terminal shell, panel components and chart are already built. This section covers what changes when real data arrives.

## 7.1 Component reuse

| Screen | Built from existing components New work |   |
| --- | --- | --- |
| Market Overview | Panel , DataTable , | Replace mock data with API calls |
|   | Watchlist , TickerTape , |   |
|   | PriceChart , SplitPane |   |
| News & Events | NewsFeed , Tabs , ChipGroup , | Event list with category filters; |
|   | FilterBar , SearchBox | event detail in the right panel |
| Event Impact | Panel , Metric , MetricStrip , | EventImpactChart , observation |
| Analysis | DataTable | list, assumptions panel |
| Commodities & | PriceChart , DataTable , | OI line series; contract reference |
| Derivatives | Tabs | table |
| Company | Panel , Metric , NewsFeed | Filings list from SEC EDGAR |
| Intelligence |   |   |


## 7.2 New pieces to build

- 1. api/client.ts : a small typed fetch wrapper with base URL from VITE_API_URL , JSON error handling and abort support.

- 2. useApi hook: returns { data, meta, loading, error } . Keep it simple; add a data- fetching library only if the team finds a real need.

- 3. TypeScript types mirroring section 5 ( Envelope<T> , HistoryResponse , ImpactResponse ). When the API shape changes, these change in the same pull request.

- 4. EventImpactChart : a Lightweight Charts line chart with one series per instrument, all indexed to 100, and a marker or vertical line at the base date. Colour by asset class, not by gain or loss, because several series share one chart.

- 5. SourceBadge : a small component showing source · frequency · last updated at the bottom of every data panel.

- 6. Loading, empty and error states for every panel. A panel that cannot load shows why, instead of a blank area.

## 7.3 Removing simulated data

The current build uses hardcoded quotes and a random tick simulator ( useLiveQuotes ). That is fine for layout work but conflicts with the MVP rule against presenting simulated values as real.

- Until the backend serves real data, show a visible Sample data badge in the top bar and status bar.

- When a panel switches to real data, remove the badge from that panel.

- Delete useLiveQuotes and the flash animation from the MVP path. Daily and weekly sources do not tick, so a flashing price would misrepresent them. Keep the status bar's feed indicator but drive it from /api/health and the data's last_updated .

- Rename any "live" wording to "as of {date}" for daily data.

## 7.4 Formatting rules

- Prices use the instrument's own unit and sensible decimals (FX pairs 4 decimals, USD/INR 3, commodities 2).

- Dates in YYYY-MM-DD in tables; show the timezone only where a timestamp includes time.

- Missing values display as an em dash, never as zero.


## 8. Data ingestion specification

## 8.1 Common pipeline ( ingestion/common.py )

- 1. Open an ingestion_runs row with status running .

- 2. Fetch with a timeout and retry with backoff on network errors and rate-limit responses.

- 3. Validate each record: required fields present, date parses, price is numeric and greater than zero, no duplicate key in the batch.

- 4. Transform into the internal schema: instrument_id | obs_date | open | high | low | close | volume | source_id .

- 5. Upsert in one transaction per batch.

- 6. Close the run with counts of rows read, written and rejected. Log rejected rows with a reason.

- 7. Invalidate related cache keys.

Rules: ingestion is idempotent, never silently drops rows, and never writes partial garbage when a batch fails.

## 8.2 First sources

| Source | Used for | Method | Notes |
| --- | --- | --- | --- |
| U.S. EIA Open Data | Brent and WTI | REST API, free | VERIFY current API |
|   | spot prices | API key | version, route and the |
|   |   |   | series codes for Brent |
|   |   |   | and WTI spot before |
|   |   |   | coding |
| U.S. Federal Reserve H.10 | USD/INR daily | Official data | VERIFY series code, |
| or an equivalent official | rate | download | units and reuse terms. If |
| series |   |   | unclear, document the |
|   |   |   | gap and use another |
|   |   |   | source |
| World Bank API | Inflation and | REST API | Annual or monthly |
|   | GDP by country |   | depending on indicator. |
|   |   |   | Not daily |
| CFTC Commitments of | Weekly futures | Public data | Weekly. Label as weekly |
| Traders | positioning | files | everywhere |


| Source | Used for | Method | Notes |
| --- | --- | --- | --- |
| GDELT | Event discovery | Public | Treat as a candidate |
|   |   | datasets | generator. A person |
|   |   |   | reviews events before |
|   |   |   | they appear as curated |

Add NIFTY 50 and S&P 500 once a source with clear reuse rights is confirmed. Do not use Yahoo Finance or yfinance in the MVP, as the scope plan states.

## 8.3 Data Source Register entry (one per source)

Source name, official URL, dataset name, access method, fields used, historical coverage, update frequency, authentication, licence, attribution text, redistribution limits, date last verified, verified by. A source is not integrated until its entry is complete.

## 9. Event model and mapping

## 9.1 Event lifecycle

- 1. Candidate: created manually by a team member or suggested from GDELT or UCDP.

- 2. Curated: a team member confirms the date, category and description and sets curated = TRUE .

- 3. Mapped: instruments are linked with a relationship type and one-sentence rationale.

- 4. Analysed: the impact endpoint can run.

Only curated events appear in the demo.

## 9.2 Rule-based mapping table

Mappings come from a small, reviewed rules table, not a model.

| Event category | Commodity | Instruments suggested | Relationship |
| --- | --- | --- | --- |
|   | tag |   |   |
| supply_disruption crude_oil |   | BRENT, WTI | direct |
| supply_disruption crude_oil |   | USDINR | potential |
| supply_disruption crude_oil |   | Indian oil marketing companies, | potential |
|   |   | airlines |   |
| conflict | crude_oil | BRENT, WTI, gold | related |


| Event category | Commodity | Instruments suggested | Relationship |
| --- | --- | --- | --- |
|   | tag |   |   |
| conflict | gold | GOLD | related |

The rules only suggest mappings. A reviewer accepts them and edits the rationale, so the explanation is a human-written sentence.

## 9.3 Demonstration event

Choose the event before building the impact screen. Requirements: a precise date, a clear commodity link, and complete data for every mapped instrument across the window.

Candidates to evaluate:

- The September 2019 attack on Saudi oil facilities, which was followed by a sharp Brent move on the first trading day afterwards.

- The February 2022 start of the Russia–Ukraine war.

Take dates and magnitudes from our own database, not from memory or this document. Pick the one with the best data coverage.

## 10. First vertical slice: task breakdown

Goal: Brent crude from source to chart to event impact. Members follow the roles in the scope plan.

| # | Task | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Repository, folders, .env.example , | Integration | Everyone can clone and |
|   | branch rules |   | run the empty apps |
| 2 Migration 001 applied; seed |   | Database | Schema matches section |
|   | asset_classes , data_sources , |   | 4 and a seed script runs |
|   | instruments (BRENT, WTI, USDINR) |   | twice without errors |
| 3 | Data Source Register entries for EIA | Data | Licence and series codes |
|   | and the USD/INR source | engineering | verified and recorded |
| 4 | EIA ingestion for Brent | Data | Historical rows in |
|   |   | engineering | market_prices ; run |
|   |   |   | logged; re-run adds no |
|   |   |   | duplicates |


| # | Task | Owner | Done when |
| --- | --- | --- | --- |
| 5 | GET | Backend | Returns data matching |
|   | /api/instruments/BRENT/history |   | the database, with |
|   | with envelope and error handling |   | meta.sources |
| 6 | api/client.ts , types, useApi | Frontend | Brent history loads into |
|   |   |   | PriceChart |
| 7 | Seed the demonstration event and | Integration | Event appears in |
|   | mappings |   | news_events with |
|   |   |   | curated = TRUE |
| 8 | event_window.py with unit tests | Integration | Hand-calculated test |
|   |   |   | passes (section 11) |
| 9 | GET /api/events/{id}/impact | Backend | Response matches |
|   |   |   | section 5.4 |
| 10 | EventImpactChart , observation list, | Frontend | Screen shows the Brent |
|   | SourceBadge |   | window, source and last- |
|   |   |   | updated date |
| 11 | Add USDINR and WTI end to end | All | Three series on the |
|   |   |   | impact screen |

Exit check: someone outside the team can open the event, see the Brent movement, and read the source and timestamp.

## 11. Testing

## 11.1 Calculation tests

Use a tiny fixture with prices chosen so every result is easy to calculate by hand.

- Prices 100, 102, 99 with base 100: rebased values are 100, 102, 99; return from base to end is −1.0%.

- Log returns of a flat series are all 0 and volatility is 0.

- Correlation of a series with itself is 1; with a series that has fewer than 20 overlaps it returns null .

- A window crossing a weekend uses the next trading day and does not invent a Saturday value.

- A missing day increases missing_days and the value is not interpolated.


## 11.2 Data tests

- Re-running ingestion yields the same row count.

- Row counts and the latest date are compared with the source's own published figures for a sample of dates.

- Prices are positive; dates are unique per instrument and source.

## 11.3 API and UI tests

- Each endpoint: success, unknown id (404), invalid date (400), empty range.

- Frontend: each panel shows loading, empty and error states; backend stopped means a clear error, not a blank screen.

- Manual check of every number shown on the impact screen against a spreadsheet calculation.

## 12. Risks and responses

| Risk | Response |
| --- | --- |
| A source changes its API or limits | Keep raw downloads, log failures, keep the last |
| requests | good data visible with its timestamp |
| Licence of a source is unclear | Do not integrate it; record the decision |
| Calendars differ between instruments | Align by instrument-specific base dates; show |
|   | missing days |
| Team members build conflicting data | One migration folder, schema changes by pull |
| models | request only |
| Scope creep | Apply the five-question rule from the scope |
|   | plan |
| Demonstration depends on live internet | Keep a database snapshot and a recorded |
|   | walkthrough as a fallback, clearly labelled as |
|   | stored data |

## 13. Definition of done (per module)

- Code merged through a reviewed pull request.

- Tests for the module pass.

- Source and timestamp visible wherever data appears.


- Assumptions and limits written in the project notebook.

- The module owner can explain its calculations without notes.

## 14. Decisions to confirm in the first meeting

- 1. The demonstration event (section 9.3).

- 2. The USD/INR source and the NIFTY 50 and S&P 500 source.

- 3. Default event window (5 trading days before, 10 after).

- 4. Whether the MVP includes user accounts. Proposed answer: no, one default watchlist.

- 5. Hosting for the demo: local, a cloud VM or a free tier, and who sets it up.
