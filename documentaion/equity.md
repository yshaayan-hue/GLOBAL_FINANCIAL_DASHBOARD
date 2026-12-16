# Stock Tracking and Analysis Module: Specification 

Functional and technical documentation · Draft · 16 December 2026 

## 1. Purpose and scope 

This module gives a user one view of a listed stock: its daily prices, volume, valuation, company news and performance against its parent index. 

#### **Assumptions to confirm** 

- The market is India (NSE primary, BSE secondary), with prices in INR. 

- Data is end-of-day. Live and intraday prices are out of scope. 

- The product is for research and information. It does not place trades or give recommendations. 

**Users** are individual investors, analysts and portfolio reviewers who need to look up a stock, review its history and compare it with the market. 

## 2. Feature summary 

|ID|Feature|Priority|Availability|
|---|---|---|---|
|F1|Daily OHLC and adjusted close|Must|All listed stocks|
|F2|Daily percentage change|Must|All, from the second trading day|
|F3|Historical price chart|Must|All|
|F4|Trading volume|Must|All|
|F5|Market capitalisation|Should|Where share count is available|
|F6|P/E and other fundamentals|Should|Where filings or vendor data exist|
|F7|Announcements and news|Should|Where published|
|F8|Comparison with parent index|Must|Where an index is mapped|



1 / 8 

## 3. Data sources 

|Data|Preferred source|Refresh|
|---|---|---|
|OHLC and volume|Exchange end-of-day files or a<br>licensed vendor|Each trading day|
|Corporate actions|NSE and BSE corporate action filings|Daily|
|Shares outstanding|Shareholding pattern and capital<br>change filings|Quarterly and on each<br>change|
|Financial results|Exchange result filings or a vendor|As filed|
|Announcements|NSE and BSE announcement feeds|Several times a day|
|News|Licensed news API|Several times a day|
|Index levels and<br>constituents|Index provider (NSE Indices, BSE<br>indices)|Daily, and on<br>rebalancing|



Confirm licence terms before launch. Exchange and index data generally carry restrictions on storage, display and redistribution. Unofficial scraped APIs are suitable only for prototypes. 

## 4. Feature specifications 

### F1. Daily OHLC and adjusted close 

For each trading day, show open, high, low, close and adjusted close. 

- Store raw prices exactly as published and never overwrite them with adjusted values. Adjusted close restates past prices so that corporate actions do not look like gains or losses. 

- Each event has a factor applied to all closes before its ex-date. Factors for several events multiply together. 

|Event|Adjustment factor for earlier prices|
|---|---|
|Split, 1 share into N|1 / N|
|Bonus, A new shares for every B held|B / (A + B)|



2 / 8 

|Event|Adjustment factor for earlier prices|
|---|---|
|Cash dividend D, previous close P|(P − D) / P|
|Rights, A new for B held at price S|TERP / P, where TERP = (B × P + A × S) / (A + B)|



Apply the rights factor only when S is below P. Demergers and other restructurings need a manual review, with the source and reason recorded. 

**Validation:** low ≤ open and close ≤ high; all prices are positive; one record per security, exchange and date. Failed records are quarantined, not displayed. 

### F2. Daily percentage change 

**Formula:** (adjusted close today ÷ adjusted close on previous trading day − 1) × 100 

- “Previous trading day” skips weekends and exchange holidays. 

- Using adjusted close stops a split or bonus from showing as a large fall. Because it also adjusts for dividends, this is a total-return style figure on ex-dividend dates and may differ from the exchange’s quoted change. 

- Show two decimals with a sign. Do not rely on colour alone to show direction. 

- Show “N/A” for the first listed day or when the previous value is missing. 

**Example:** a move from ₹500 to ₹510 is +2.00%. 

### F3. Historical price chart 

- Line chart of adjusted close by default, with an optional candlestick view of OHLC. Ranges: 1M, 3M, 6M, 1Y, 3Y, 5Y and maximum. 

- Hover or tap shows date, OHLC, adjusted close, change and volume. 

- Markers show splits, bonuses, dividends and major announcements. 

- Candlesticks use one consistent basis: all four prices are multiplied by the day’s cumulative adjustment factor. 

- Optional 50-day and 200-day simple moving averages, shown only where enough history exists. 

Missing data appears as a gap. It is never filled with invented values. 

### F4. Trading volume 

Show daily shares traded as bars below the price chart, on the same date axis. 

3 / 8 

- Show the 20-day average volume and relative volume (today ÷ average of the previous 20 trading days). 

- State the exchange. If NSE and BSE volumes are combined, label the figure as combined. 

- For long-range charts, adjust historical volume for splits and bonuses, and keep the raw figure. 

Show traded value and delivery percentage where the source provides them. 

### F5. Market capitalisation 

**Formula:** unadjusted close × shares outstanding on that date 

- Display in ₹ crore, with the as-of date of the share count. 

- Never multiply adjusted historical prices by today’s share count. 

- Show free-float market capitalisation separately if available. 

- Any large, mid or small cap label must name the classification source and date. 

### F6. P/E and other fundamentals 

|Metric|Calculation|
|---|---|
|Trailing P/E|Price ÷ diluted EPS for the last four reported<br>quarters|
|P/B|Price ÷ book value per share|
|Dividend yield|Dividends per share over 12 months ÷ price × 100|
|Return on equity|Net profit attributable to owners ÷ average equity<br>× 100|
|Debt to equity|Total debt ÷ total equity|
|Revenue and profit growth|Latest period compared with the same period a<br>year earlier|



- Prefer consolidated figures and label any standalone figure. 

- Show the reporting period and filing date next to each value. 

- If EPS is zero or negative, show P/E as “Not meaningful”. 

- Put EPS and share price on the same split and bonus basis. 

4 / 8 

   - Some ratios, such as debt to equity, are not comparable for banks and lenders. Hide or flag them. 

   - For historical ratios, use only results that had been published by that date, to avoid look-ahead bias. 

- F7. Company announcements and news 

   - Keep official exchange announcements separate from media news. 

   - Each item shows headline, publisher, publication time in IST, category and a link to the original. 

   - Categories: results, dividends and capital actions, board meetings, management changes, mergers and acquisitions, regulatory matters and other. 

   - Sort newest first, with filters by category and date. 

   - Remove duplicates, while keeping revised or corrected filings and marking them as such. 

   - Match news to the company by identifier and known aliases, and let users report a wrong match. 

   - Any generated summary must be labelled and linked to the source. Do not republish full articles. 

### F8. Comparison with the parent index 

The parent index is a configured benchmark for each stock, for example Nifty 50 for a large constituent or a sector index. A stock can belong to several indices, so set one default and let the user change it. 

- Rebase both series to 100 on the first common date in the selected range. 

- **Rebased value:** value on date ÷ value on start date × 100 

- **Excess return:** stock period return − index period return, in percentage points 

- Compare adjusted close (which includes dividends) with the Total Return Index. If only the price index is available, use split and bonus adjusted prices without dividend adjustment. 

- Optional beta and correlation use daily returns over one year, with a stated minimum number of observations. 

- Beta = covariance of stock and index returns ÷ variance of index returns. 

- If the stock listed after the range began, start both series at the listing date and say so. 

5 / 8 

**Example:** if the stock returns 18% and the index 12%, excess return is +6 percentage points. 

## 5. Screen layout 

1. **Header:** company name, symbol, ISIN, exchange, latest close, daily change and as-of date. 

2. **Chart:** price with volume below, range selector and index comparison toggle. 

3. **Key figures:** market capitalisation, P/E and other fundamentals. 

4. **Price history:** sortable table with CSV export where the licence permits. 

5. **Announcements and news:** tabbed list. 

The layout must work on mobile and desktop, with keyboard access and a table alternative to charts. 

## 6. Data model 

|Entity|Key fields|
|---|---|
|security|security_id, isin, symbol, exchange, name, sector,<br>listing_date, benchmark_id|
|daily_price|security_id, trade_date, open, high, low, close,<br>volume, adj_factor, adj_close, source|
|corporate_action|security_id, ex_date, type, ratio or amount,<br>source_url|
|fundamental|security_id, period_end, filed_at, basis, metric,<br>value|
|share_count|security_id, effective_date, shares_outstanding,<br>free_float|
|announcement|security_id, published_at, category, headline, url,<br>source|
|index_daily|index_id, trade_date, price_level, total_return_level|



Use a stable internal security_id, because symbols can change and an ISIN can change after some corporate actions. 

6 / 8 

## 7. Processing and error handling 

1. After the exchange publishes end-of-day data, import raw prices and index levels. 

2. Validate records and quarantine failures. 

3. Apply new corporate actions and recalculate affected history. 

4. Recalculate changes, averages, market capitalisation and ratios. 

5. Publish the new data together and record the update time. 

Imports must be safe to run again without creating duplicates. If a source fails, retry, alert an operator and continue showing the last good data with its date. Missing values show as “N/A”, never as zero. 

## 8. Non-functional requirements 

These are proposed targets to agree with stakeholders. 

|Area|Target|
|---|---|
|Page load|Under 3 seconds for a one-year view|
|Freshness|Updated within 1 hour of source publication|
|Availability|99.5% each month|
|Auditability|Source and import time stored for every record|
|Security|Encrypted transport; provider keys kept server-<br>side|



The product should carry a notice that information is not investment advice. Check whether any feature falls under SEBI rules for research or advisory services. 

## 9. Acceptance tests 

|Test|Expected result|
|---|---|
|1-into-5 split, price moves from₹1,000 to₹200|Daily change is 0.00%|
|1:1 bonus|Earlier prices are multiplied by 0.5|
|Previous day was a holiday|Change uses the last trading day|



7 / 8 

|Test|Expected result|
|---|---|
|Negative EPS|P/E shows “Not meaningful”|
|Share count unavailable|Market capitalisation shows “N/A”|
|Index comparison start|Both series equal 100|
|Same file imported twice|No duplicate records|
|High is below close|Record is quarantined|



## 10. Open decisions 

- Which data and news vendors will be used, and at what cost? 

- Is BSE-only coverage needed at launch? 

- How many years of history are required? 

- How is the default parent index chosen for each stock? 

- Are live prices, watchlists or alerts planned for a later phase? 

8 / 8 

