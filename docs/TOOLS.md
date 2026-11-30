# eqdoc MCP tool reference

84 tools. Server: `https://mcp.eqdoc.com/mcp`. Company figures are as filed and dated. A price is the stored last traded price, refreshed about every five minutes in market hours, each with its time; not a tick stream. Not investment advice.

## Company basics

### `search_company`: Find a company or index

Find a listed company or a stock index by its name, ticker or code.

**Example question:** What is the ticker for Tata Consultancy Services?

**Returns:** `symbol`, `name`, `sector`, `industry`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | yes | string |  |

### `company_snapshot`: Company snapshot

One company at a glance: last close, market cap, P/E, P/B, key ratios, growth over 3, 5 and 10 years, cash flow and EqScore.

**Example question:** Give me a quick snapshot of Mazagon Dock.

**Returns:** `close and its date`, `market cap`, `P/E`, `P/B`, `dividend yield`, `52-week high and low`, `ROE`, `ROCE`, `margins`, `debt to equity`, `sales and profit growth (1, 3, 5, 10 years)`, `operating cash flow`, `capex`, `free cash flow`, `cash`, `net debt`, `receivable and inventory days`, `EqScore`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `peers`: Peer comparison

A company's listed peers in the same business, with their key figures.

**Example question:** Who are HDFC Asset Management's peers?

**Returns:** `peer`, `market cap`, `P/E`, `ROE`, `ROCE`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `sector_overview`: Sector overview

All companies in a sector or industry with their key figures, largest first.

**Example question:** Show me the largest cement companies.

**Returns:** `company`, `market cap`, `P/E`, `ROE`, `growth`

| Input | Required | Type | Notes |
|---|---|---|---|
| `sector` | no | string | a sector name or slug; give this or industry, or both |
| `industry` | no | string | an industry or basic industry as SEBI names it |

### `list_sectors`: List of sectors

The sectors eqdoc classifies companies into, with company counts.

**Example question:** Which sectors does eqdoc cover?

**Returns:** `sector`, `company count`

No inputs.

### `company_profile`: Company profile

Who a company is: sector, industry, indices, listings and what it does.

**Example question:** What does Polycab do, and which indices is it in?

**Returns:** `name`, `sector`, `industry`, `indices`, `listed on`, `description`, `how its accounts are read`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

## Financials

### `financials`: Financial statements

Profit and loss, balance sheet or cash flow, by year or by quarter, as filed.

**Example question:** Show HDFC Bank's quarterly results for the last two years.

**Returns:** `revenue`, `expenses`, `EBITDA (where it applies)`, `profit before tax`, `net profit`, `EPS`, `assets`, `liabilities`, `borrowings`, `cash flows`, `year-on-year and quarter-on-quarter change`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `statement` | yes | string | One of: `pnl`, `balance_sheet`, `cash_flow` |
| `period` | no | string | One of: `annual`, `quarterly` |
| `years` | no | integer |  |
| `basis` | no | string | One of: `c`, `s` |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `dividends`: Dividend history

Every dividend with its date and amount, and the total for each financial year.

**Example question:** How much dividend has ITC paid in the last five years?

**Returns:** `ex-date`, `type`, `amount per share`, `total per financial year`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `years` | no | integer |  |

### `corporate_actions`: Corporate actions

One company's dividends, splits, bonuses, buybacks, rights issues and mergers with their dates; or the ex-dates coming up across the market.

**Example question:** Which companies go ex-dividend in the next two weeks, and has Infosys had a buyback?

**Returns:** `ex-date`, `record date`, `action as filed`, `ratio or amount`, `kind`, `dividend per share`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | one company; omit it with upcoming_days for the whole market |
| `years` | no | integer | with a symbol: how far back, in years |
| `upcoming_days` | no | integer | ex-dates from today through this many days ahead (1 to 60); with no symbol it lists the whole market, and 14 days if you give types alone |
| `types` | no | array | with upcoming_days: dividend, split, bonus, rights, buyback, income, merger, spinoff; omit for all |
| `offset` | no | integer | with upcoming_days: rows to skip; pass the previous answer's next_offset to read the next page (100 a page) |

### `segments`: Business segments

Revenue and profit of each business segment, by year.

**Example question:** How much of Reliance's profit comes from retail?

**Returns:** `segment`, `revenue`, `result`, `margin`, `share of revenue`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `years` | no | integer |  |

### `quarter_changes`: Quarter-on-quarter changes

What changed in the latest quarter against a year ago and the quarter before, and why.

**Example question:** Why did Bajaj Finance's profit change last quarter?

**Returns:** `revenue change`, `profit change`, `margin change`, `reasons from the filing`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `disclosed_kpis`: Company-disclosed KPIs

Figures a company reports in its presentations and calls: order book, AUM, NPAs, capacity and more.

**Example question:** What is Mazagon Dock's order book?

**Returns:** `order book`, `order inflow`, `AUM`, `disbursements`, `gross and net NPA`, `capital adequacy`, `cash`, `net debt`, `capacity`, `period`, `document and page`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `kpis` | no | array | the figures wanted, e.g. ["order book", "GNPA", "cash"]; omit for all |

### `export_workbook`: Excel workbook download

Download a company's full Excel workbook, the same file as the Download button on eqdoc.com.

**Example question:** Give me an Excel file of Asian Paints' financials.

**Returns:** `download link (private, 15 minutes)`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `basis` | no | string | c consolidated, s standalone; default consolidated, else standalone where a company files no consolidated statements One of: `c`, `s` |
| `years` | no | integer |  |

### `valuation_history`: Valuation history

Where a company's P/E and P/B sit against their own past, for one company or up to eight side by side.

**Example question:** Is Titan's P/E high or low against its own history?

**Returns:** `P/E today`, `share of past days cheaper`, `3-year median`, `P/E and P/B by year with range and median`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `symbols` | no | array |  |
| `sector` | no | string | a SEBI sector or industry name (list_sectors) |
| `index` | no | string | an index by name, e.g. Nifty 50 |

### `cost_exposure`: Cost exposure

Who gains or loses if a driver moves: each company's exposed cost line as a share of sales, its margins, and what a 5% or 10% move is worth.

**Example question:** Crude oil prices are cooling: which listed Indian companies benefit, and how much?

**Returns:** `the driver's exposure map`, `line as % of sales and of total cost`, `EBITDA and net margin, five years`, `profit effect of a 5% and 10% move (estimate, upper bound where partial)`, `ranking of gainers and losers`

| Input | Required | Type | Notes |
|---|---|---|---|
| `driver` | no | string | the driver and its move in words, as the reader put it |
| `symbols` | no | array | up to 15 company symbols (search_company finds them) |
| `sector` | no | string | one sector or industry name (list_sectors) |
| `top_n` | no | integer | companies per industry for a driver (default 4) or in the sector (default 8) |
| `lines` | no | array | the P&L lines to measure; omit to take the driver's lines for each industry |
| `move` | no | string | which way the driver's own value moves; omit to read it from the driver's words (the answer says how it was read) One of: `falls`, `rises` |
| `move_pct` | no | number | one move size in percent; default both 5 and 10 |
| `linked_share_pct` | no | number | the part of the line (for an export or import line, of sales) linked to the driver, from the company's disclosure |

### `brsr`: BRSR sustainability disclosures

A company's BRSR sustainability disclosures by fiscal year: emissions, energy, water, waste, people, board, complaints, assurance.

**Example question:** What were Infosys's Scope 1 and Scope 2 emissions in FY2026, and on what boundary?

**Returns:** `fiscal year and reporting boundary (standalone or consolidated)`, `Scope 1, 2 and 3 emissions (tCO2e)`, `total energy (GJ) and renewable share`, `water withdrawn and consumed (kL)`, `waste generated and recycled (tonnes)`, `employees and workers by gender, differently abled`, `women on the board and among key managerial personnel`, `turnover rate, median pay gap`, `complaints filed and pending (employees, investors, customers)`, `CSR spend in aspirational districts`, `BRSR Core assurance`, `link to the filing`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `fiscal_year` | no | integer | one fiscal year, the year it ends in (2026 for April 2025 to March 2026) |
| `years` | no | integer | how many of the latest filed years (default 3) |
| `topic` | no | string | only this group of figures One of: `environment`, `workforce`, `governance`, `complaints`, `community` |

### `restatements`: Restatements

Results a company later changed: the earlier figure, the later figure and when each was filed.

**Example question:** Has Reliance restated its results?

**Returns:** `line (revenue, profit, EPS ...)`, `earlier value`, `later value`, `date each was filed`, `consolidated or standalone`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `profit_quality`: Profit quality

Where reported profit came from: operations, other income, exceptional items, associates and tax.

**Example question:** Is Reliance's profit growth from operations or from other income?

**Returns:** `revenue from operations`, `other income`, `exceptional items`, `share of associates`, `profit before tax`, `current and deferred tax`, `effective tax rate`, `net profit`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `implied_growth`: Growth implied by price

The yearly EPS growth that would bring today's P/E to its own 3-year median in five years.

**Example question:** What EPS growth does Titan's P/E imply?

**Returns:** `P/E now`, `3-year median P/E`, `implied yearly EPS growth`, `EPS growth filed over 3 and 5 years`, `method`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `case_for_against`: Year-on-year changes for and against

What improved and what worsened against a year earlier, in the latest quarter and the latest year.

**Example question:** What improved and what worsened at Bajaj Finance against a year ago?

**Returns:** `measure`, `now`, `a year earlier`, `change`, `improved or worsened`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `bank_metrics`: Bank metrics

A bank's, lender's or insurer's own book: NPAs, margins, capital, deposits, advances or premiums.

**Example question:** What are HDFC Bank's gross and net NPA, CASA ratio and NIM?

**Returns:** `gross and net NPA`, `CASA`, `NIM`, `net interest income`, `cost to income`, `provisions`, `advances and deposits`, `capital adequacy`, `AUM`, `premiums and solvency`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `bank_group`: Bank group figures

Asset quality across private, public or all banks, side by side with the group median.

**Example question:** How do PSU banks' net NPAs compare with private banks'?

**Returns:** `bank`, `gross NPA`, `net NPA`, `same quarter a year earlier`, `group median`

| Input | Required | Type | Notes |
|---|---|---|---|
| `groups` | no | array | default private and public |
| `order` | no | string | the ranking's order: best (lowest NPA first, the default) or worst (highest first) One of: `best`, `worst` |
| `metric` | no | string | the ratio ranked on; default gross_npa One of: `gross_npa`, `net_npa` |
| `limit` | no | integer | banks in the ranking; default 10 |

## Filings & management

### `order_wins`: Order wins

Orders and contracts companies told the exchange they won: the client, the value and its share of sales, the order type and when it runs, from April 2024.

**Example question:** Which Ministry of Defence orders were won in the last six months, and by whom?

**Returns:** `filing date`, `client`, `value in ₹ crore (or its band or foreign currency)`, `new, amendment, extension, cancellation or L1`, `execution period`, `domestic or international`, `promoter interest`, `link, page and quote`, `per quarter: orders and sum of disclosed values`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `since` | no | string | YYYY-MM-DD |
| `until` | no | string | YYYY-MM-DD |
| `client` | no | string | words in the awarding party's name, e.g. Ministry of Defence, NHAI, railway |
| `min_value_cr` | no | number | across companies: the smallest value in ₹ crore (default 500; 0 with a client) |
| `order_type` | no | string | One of: `new`, `amendment`, `extension`, `cancellation`, `l1`, `other` |
| `min_pct_of_sales` | no | number | across companies: only orders worth at least this percent of the company's latest full-year sales (10 = a tenth of a year's sales); judged over the whole window, not the largest rows by size; min_value_cr then defaults to 0 |
| `wins_only` | no | boolean | across companies: only new awards; drops L1 bids, amendments, extensions, cancellations, MoUs and project values (every row says counts_as_win, and why not) |
| `related_party` | no | string | across companies: only orders the filing itself answers as a related-party transaction (yes), not one (no) or does not say (unstated) One of: `yes`, `no`, `unstated` |
| `offset` | no | integer | across companies: rows to skip; pass the previous answer's next_offset to read the next 50 |
| `sort` | no | string | across companies: value (default, the largest rupee value first) or pct_of_sales (the largest share of the company's sales first) One of: `value`, `pct_of_sales` |
| `sector` | no | string | across companies: only this sector or industry (words in SEBI sector, SEBI macro sector, macro sector or industry, e.g. Power, Capital Goods, Construction) |

### `event_timeline`: Events and price moves timeline

One call for why a share moved: the days with an event or a big move, with its orders, results and filings beside its, the Nifty's and the sector's move.

**Example question:** Line up BEL's orders and results against its price over the last three months.

**Returns:** `date and close`, `day % change`, `Nifty 50 change`, `sector median change`, `orders (client, value, type, link)`, `events filed after 15:30 IST counted on the next trading day`, `rating actions`, `management changes`, `other material filings by category`, `big move with no filing flag`, `window return against the Nifty 50, beta, correlation and counts per event type`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `from` | no | string | first day (default 90 days before until) |
| `until` | no | string | last day (default the latest settled session) |
| `days` | no | integer | look-back in days when from is not given (default 90) |
| `big_move_pct` | no | number | flag a move of at least this many percent that has no event (default 3) |

### `filings`: Company filings

A company's exchange filings and announcements, newest first, with links; or read one listed filing.

**Example question:** What has Infosys announced in the last three months?

**Returns:** `date`, `category`, `title`, `link`, `with read: the text of that one filing, its link and date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `days` | no | integer |  |
| `kind` | no | string | a category to keep, e.g. results, board meeting, credit rating, dividend |
| `page` | no | integer |  |
| `include_routine` | no | boolean | true keeps routine filings (trading-window closures, newspaper notices, compliance certificates) |
| `read` | no | string | read ONE listed filing's PDF: pass a link from this company's list when the filing is listed but not found by search_filings (filed minutes ago, a scan, an older document) |

### `search_filings`: Search filings

Search inside annual reports, results, call transcripts and filings.

**Example question:** What did L&T say about its order pipeline in its last call?

**Returns:** `passage`, `document`, `page`, `date`, `link`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | yes | string |  |
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `limit` | no | integer |  |
| `from_date` | no | string | only filings dated on or after this day, YYYY-MM-DD: for 'last N months' or 'latest quarter' questions |
| `to_date` | no | string | only filings dated on or before this day, YYYY-MM-DD |
| `sort` | no | string | relevance (default), or newest: the best-matching passages in the window, most recent filing first One of: `relevance`, `newest` |

### `management_commentary`: Management commentary

What management said on earnings calls, the promises they made, and which were kept.

**Example question:** Has Tata Motors' management kept its promises on debt reduction?

**Returns:** `call summaries`, `promises`, `verdict on each promise`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `kind` | no | string | call_summaries (default), promises or said_and_done One of: `call_summaries`, `promises`, `said_and_done` |

### `results_calendar`: Results calendar

Upcoming results dates, for the market or one company.

**Example question:** Which companies announce results this week?

**Returns:** `company`, `date`, `purpose`

| Input | Required | Type | Notes |
|---|---|---|---|
| `days` | no | integer |  |
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `page` | no | integer |  |
| `page_size` | no | integer |  |
| `min_mcap_cr` | no | number | market-wide: only companies with a market cap at or above this, in ₹ crore |

### `credit_ratings`: Credit ratings

A company's credit ratings: agency, rating, outlook and date.

**Example question:** What is Bajaj Finance's latest credit rating?

**Returns:** `agency`, `rating`, `outlook`, `action`, `date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `documents`: Annual reports and documents

Annual reports, investor presentations, call transcripts and rating reports, with links; or read one listed filing.

**Example question:** Get me Titan's last three annual reports.

**Returns:** `title`, `kind`, `fiscal year`, `date`, `link`, `with read: the text of that one filing, its link and date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `kind` | no | string | One of: `annual_report`, `presentation`, `transcript`, `rating`, `all` |
| `years` | no | integer |  |
| `read` | no | string | read ONE listed filing's PDF: pass a link from this company's list when the filing is listed but not found by search_filings (filed minutes ago, a scan, an older document) |

### `market_events`: Market-wide filing events

Classified filing events across the whole market: rating changes, auditor exits, buybacks, splits and more.

**Example question:** Which companies had a rating downgrade this week?

**Returns:** `company`, `date`, `event type`, `headline`, `severity`, `filing link`, `count in the window`

| Input | Required | Type | Notes |
|---|---|---|---|
| `types` | no | array | event types to include; omit for all |
| `symbols` | no | array | a watchlist of NSE tickers; omit for the whole market |
| `index` | no | string | an index by name ('NIFTY 50'): only its members; not with symbols |
| `adverse_only` | no | boolean |  |
| `days` | no | integer |  |
| `sector` | no | string | a sector in your words ('pharma', 'banks'): only its companies' events |
| `industry` | no | string | an industry; the same filter as sector |
| `query` | no | string | words every headline must contain, e.g. 'warning letter' or 'USFDA' |
| `cap_band` | no | string | One of: `large`, `mid`, `small` |
| `min_severity` | no | string | One of: `low`, `medium`, `high`, `critical` |
| `limit` | no | integer | page size, at most 100 |
| `offset` | no | integer | rows to skip: pass the previous answer's next_offset to read the next page |

### `list_calls`: Earnings calls held

Which companies held an earnings call between two dates.

**Example question:** Who held earnings calls this week?

**Returns:** `company`, `call date`, `call label`, `headline`, `source link`

| Input | Required | Type | Notes |
|---|---|---|---|
| `from` | no | string | first call date, YYYY-MM-DD |
| `to` | no | string | last call date, YYYY-MM-DD |
| `sector` | no | string |  |
| `limit` | no | integer |  |

### `auditor_notes`: Auditor notes

A company's auditor, the audit opinion, any resignation or qualification, and each revised quarter.

**Example question:** Who audits Infosys, and has the auditor ever qualified its opinion?

**Returns:** `auditor`, `audit opinion`, `auditor resignation or qualification`, `revised quarters`, `interest and debt service cover`, `revenue from operations, other income, PBT, tax, net profit, EPS`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `track_record`: Management promises track record

Management promises graded as kept, slipped, missed or pending, with the words that settled each.

**Example question:** Which of Tata Motors' promises were missed?

**Returns:** `promise`, `date`, `verdict`, `evidence quote`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `status` | no | string | One of: `kept`, `slipped`, `missed`, `pending` |
| `limit` | no | integer |  |

### `results_declared`: Declared results

Who filed quarterly results in a window and how the quarter went, ranked by year-on-year growth.

**Example question:** Which banks reported results last week, and how did profit change?

**Returns:** `company`, `net profit`, `profit change on a year earlier`, `revenue change`, `filing date`, `companies not ranked and why`

| Input | Required | Type | Notes |
|---|---|---|---|
| `window` | no | string | the filing window: today, yesterday, this_week (Monday to today), last_week, past_week (the last seven days), this_month, last_month, season (the latest results season, or the quarter named), days (the last N days: pass days) or between (pass from and to) One of: `today`, `yesterday`, `this_week`, `last_week`, `past_week`, `this_month`, `last_month`, `season`, `days`, `between` |
| `days` | no | integer |  |
| `from` | no | string | YYYY-MM-DD |
| `to` | no | string | YYYY-MM-DD |
| `quarter` | no | string | a quarter end, YYYY-MM-DD (a March, June, September or December month end); with window season, every company that filed that quarter |
| `group` | no | string | a sector, industry, bank group or index, e.g. banks, IT services, Nifty 50 |
| `order` | no | string | One of: `best`, `worst` |
| `measure` | no | string | One of: `profit`, `revenue` |
| `limit` | no | integer |  |

### `results_lists`: Results lists

The results season's turnarounds and best results, with the year-ago figures.

**Example question:** Which companies turned profitable this quarter?

**Returns:** `company`, `quarter`, `net profit`, `year-ago net profit`, `revenue and change`, `market cap`, `filing date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `list` | yes | string | One of: `turnarounds`, `best` |
| `limit` | no | integer |  |

### `filing_events`: Company filing events

What happened at a company lately from its filings: classified events, announcements and the latest of each kind.

**Example question:** Any management changes or fund raises at Zee recently?

**Returns:** `event type`, `severity`, `direction`, `headline`, `evidence`, `announcement and PDF`, `latest filing of each category`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `days` | no | integer |  |

### `people_changes`: People and auditor changes

CEO, MD, CFO, company secretary, auditor, chairman and director appointments and exits from exchange filings, for one company or across the market.

**Example question:** Which companies had a CFO or auditor resign in the last 90 days?

**Returns:** `person or audit firm`, `role and printed designation`, `appointment, reappointment, resignation, cessation, retirement, removal or term completion`, `filing date and effective date`, `reason in the filing's own words`, `verbatim quote, page and PDF link`, `counts by role and by change type`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | NSE ticker or BSE code for one company; omit for a market-wide scan |
| `role` | no |  | role filter: ceo, managing_director (md), cfo, company_secretary (cs), auditor, chairman, executive_director (ed), non_executive_director (ned), independent_director (id), director, key_managerial_person (kmp), c_suite, board, or comma/'or'-separated list like 'CFO or auditor' |
| `change_type` | no |  | change type filter: appointment (appointed/joined), reappointment, resignation (resigned), cessation, retirement (retired), removal (removed), completion_of_term (term_ended), death, exit/exits/left/departure, or comma/'or'-separated list |
| `days` | no | integer | lookback window in days when since is not set (default 365 for one company, 90 market-wide) |
| `since` | no | string | earliest filing date YYYY-MM-DD |
| `until` | no | string | latest filing date YYYY-MM-DD |
| `limit` | no | integer | maximum changes to return (default 25, max 100) |

### `catalyst_calendar`: Catalysts and corporate calendar

Dated corporate events ahead for one company or the market: results board meetings, dividend, split, bonus, rights and buyback dates, and general meetings.

**Example question:** What dated catalysts and corporate actions are coming up for Reliance in the next 60 days?

**Returns:** `date`, `event kind (results meeting, dividend, split, bonus, rights, buyback, record date, general meeting)`, `detail from the filing or action`, `dividend amount per share`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | NSE ticker or BSE code for one company; omit for market-wide upcoming events. |
| `horizon_days` | no | integer | Forward lookahead window in calendar days (1 to 180, default 60). |

### `filings_by_topic`: Filings by topic

Exchange filings on a subject across every listed company: how many, by how many companies, and the list with links.

**Example question:** How many companies reported a cyber fraud on BSE in the last three months?

**Returns:** `number of filings`, `number of companies`, `company`, `symbol`, `filing date`, `title`, `category`, `official link`, `per company: its filings`

| Input | Required | Type | Notes |
|---|---|---|---|
| `topic` | yes | string | comma-separated phrases, e.g. 'cyber fraud, cyber security incident, ransomware' |
| `days` | no | integer |  |
| `from` | no | string | first filing date, YYYY-MM-DD; overrides days |
| `to` | no | string | last filing date, YYYY-MM-DD; default today |
| `exchange` | no | string | One of: `bse`, `nse`, `both` |
| `category` | no | string | a filing category to keep, e.g. Corp. Action, Credit Rating |
| `full_text` | no | boolean |  |
| `include_all` | no | boolean | also count SAST/insider-trading disclosures and periodic reports (daily buy-back reports); off by default, they are listed in not_counted |
| `page` | no | integer |  |

## Ownership & deals

### `shareholding`: Shareholding pattern

Who owns the company: promoter, foreign, domestic institution and public holdings by quarter, with pledges.

**Example question:** How has the promoter holding in Adani Ports changed this year?

**Returns:** `promoter %`, `FII %`, `DII %`, `public %`, `pledged %`, `link to each filing`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `quarters` | no | integer |  |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `holders`: Shareholder search

Find a named shareholder and every company they hold.

**Example question:** Which companies does LIC hold more than 5% of?

**Returns:** `holder`, `company`, `holding %`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | no | string | the holder's name, at least 3 characters; give this or holder_id |
| `holder_id` | no | string | the holder_id a search returned, to list that holder's holdings; give this or query |

### `deals`: Bulk and block deals

Bulk and block deals reported to the exchanges (insider dealings are in insider_trades).

**Example question:** Were there any block deals in Zomato this month?

**Returns:** `date`, `kind`, `buyer or seller`, `quantity`, `price`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `days` | no | integer |  |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `institutional_flows`: FII and DII flows

Daily net buying and selling by foreign and domestic institutions.

**Example question:** Have foreign investors been buying or selling this month?

**Returns:** `date`, `FII net`, `DII net`, `with detail: week sums, derivatives, open interest, confirmed FPI figure, sectors, readings`

| Input | Required | Type | Notes |
|---|---|---|---|
| `days` | no | integer |  |
| `detail` | no | boolean |  |

### `insider_trades`: Insider trades

Promoter, director and insider buying, selling and pledging as filed under SEBI's rules.

**Example question:** Did Dixon's promoters sell shares this year?

**Returns:** `date`, `person`, `role`, `buy, sell, pledge or release`, `shares`, `value in ₹ crore`, `totals by action`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `months` | no | integer | Lookback window in months (1 to 12). |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `fpi_sector`: FPI sector flows

Which sectors foreign portfolio investors bought and sold, by fortnight or summed over a window.

**Example question:** Which sectors did FPIs sell most in the last month?

**Returns:** `sector`, `net equity flow in ₹ crore`, `assets held`, `fortnights summed`

| Input | Required | Type | Notes |
|---|---|---|---|
| `period_end` | no | string | end date of the last fortnight in the window; omit for the latest |
| `fortnights` | no | integer |  |
| `limit` | no | integer |  |

## Market & macro

### `price_history`: Price history

Daily closing prices of a company or an index (Nifty 50, Sensex, sector indices) between two dates or for the last N days (end of day only).

**Example question:** What were Reliance's closing prices in October 2026?

**Returns:** `date`, `close`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS), BSE code (e.g. 500325), or an index code or name (NIF50, "NIFTY 50", Sensex) |
| `from` | no | string | YYYY-MM-DD |
| `to` | no | string | YYYY-MM-DD |
| `days` | no | integer | the last N calendar days up to `to` (default 90); ignored when from is given |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `rates_macro`: Interest rates and macro data

RBI policy rates, how markets moved after rate changes, equities against fixed deposits, the official INR reference rates, and India's CPI and WPI inflation.

**Example question:** How did the Nifty move after the last repo rate cut, and what was the latest CPI inflation?

**Returns:** `repo rate`, `rate history`, `index move`, `fixed deposit return`, `USD/INR and other reference rates with their date`, `CPI and WPI with month, release date and base year`

| Input | Required | Type | Notes |
|---|---|---|---|
| `kind` | yes | string | One of: `policy_rates`, `rate_reaction`, `equity_vs_fd`, `fx_rates`, `inflation` |
| `series` | no | array | policy_rates: which series, from repo, reverse_repo, sdf, msf, bank_rate, crr, slr, wadtdr_fresh, wadtdr_outstanding, td_1_3y_low, td_1_3y_high, gsec_10y, cpi_yoy (default the seven policy rates); rate_reaction: crr, else the repo |
| `since` | no | string |  |
| `instrument` | no | string | an index (e.g. NIFTY 50) or a symbol, for rate_reaction and equity_vs_fd |
| `from` | no | string |  |
| `to` | no | string |  |
| `currency` | no |  | fx_rates: USD (default), EUR, GBP, JPY, AED, IDR or RUB; a list for several |
| `date` | no | string | fx_rates: the rate on this day |
| `limit` | no | integer | fx_rates: sessions per currency, newest first; default 30 |
| `measure` | no | string | inflation: cpi (consumer prices, MoSPI; default) or wpi (wholesale, Office of the Economic Adviser) One of: `cpi`, `wpi` |
| `inflation_series` | no | string | inflation: general (headline, default), food, fuel, groups (every major group for one month) or a group's name |
| `sector` | no | string | inflation, CPI only; default combined One of: `combined`, `rural`, `urban` |
| `month` | no | string | inflation: one month, YYYY-MM |
| `months` | no | integer | inflation: months back, default 13 |

### `chart_patterns`: Chart patterns

Chart patterns and indicator signals found on a company in the last five sessions, and shapes drawn on its chart (triangles, flags) with points.

**Example question:** Which chart patterns formed on Reliance this week?

**Returns:** `pattern`, `side`, `date formed`, `confidence 0 to 3`, `past hit rate and average move after 5 and 21 sessions`, `drawn chart patterns: state (forming, confirmed or failed), points and lines`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `pattern_record`: Chart pattern track record

What followed a chart pattern in the past: market-wide, for one company, or every member of an index or sector ranked on its own record.

**Example question:** How often did a bullish engulfing pattern go on to rise within five sessions?

**Returns:** `times it formed`, `share that moved its way`, `median move after 1, 5, 10 and 21 sessions`, `move against the Nifty 50`, `sample size`, `first and last seen`, `each dated formation for one company`, `each index member ranked on its own record`

| Input | Required | Type | Notes |
|---|---|---|---|
| `pattern` | no | string | the pattern's name in words, e.g. 'bullish engulfing'; omit it, with a symbol, to rank that company's patterns |
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `index` | no | string | with a pattern and no symbol: rank this index's members on their own record of the pattern ('NIFTY 50', 'Bank Nifty') |
| `sector` | no | string | with a pattern and no symbol: rank this sector's or industry's members ('banks', 'pharma') |
| `family` | no | string | with a symbol and no pattern: rank only that family of the company's patterns, all of them (candlestick shapes, chart patterns such as triangles and head and shoulders, or indicator signals) One of: `candlestick`, `chartpattern`, `indicator` |
| `horizon` | no | number | for a ranking (one company's patterns, or a group's members): sessions after the signal at which it is judged (default 21 for a company's patterns, 5 for a group's members) One of: `1`, `5`, `10`, `21` |

### `technicals`: Technical indicators

A company's or index's technical indicators at its last close: RSI, moving averages, MACD, Bollinger Bands, support and resistance and more.

**Example question:** What is TCS's RSI and is it above its 200-day average?

**Returns:** `RSI 14`, `simple and exponential averages`, `MACD`, `Supertrend`, `Bollinger Bands`, `ADX`, `ATR`, `support and resistance`, `Fibonacci levels`, `52-week and all-time high and low`, `candlestick shapes completed in the last 5 sessions, each dated`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker, BSE code, or an index code or name (RELIANCE, NIF50, NIFBAN, SNSXSENSEX, Nifty 50, Bank Nifty) |
| `timeframe` | no | string | bar size the indicators run on (default daily). Weekly and monthly bars are built from the daily ones (first open, highest high, lowest low, last close, summed volume, dated the last session) and every indicator is computed on them, so a 50-day average becomes a 50-bar one; a figure needing more bars than held is null with its reason. The answer carries timeframe, bars and partial_bar (true while  |
| `fib_from` | no | string | Fibonacci anchor date YYYY-MM-DD, given with fib_to: the swing runs from the session nearest this date to the one nearest fib_to. A date outside the price record gives a null Fibonacci block with its reason |
| `fib_to` | no | string | Fibonacci anchor date YYYY-MM-DD, given with fib_from |
| `fib_window` | no | string | Fibonacci range when no dates are given: 52w (default), 120s (the latest 120 bars) or ytd (year to date) One of: `52w`, `120s`, `ytd` |
| `fib_basis` | no | string | Fibonacci extremes from each bar's high and low (default) or from closes; the anchors used are echoed in fibonacci.anchors One of: `session_high_low`, `close` |

### `delivery`: Delivery percentage

A company's delivery percentage by day and its exchange price band.

**Example question:** What was the delivery percentage in Infosys last week?

**Returns:** `date`, `delivery %`, `delivered and traded quantity`, `price band`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `days` | no | integer |  |

### `price_change`: Price change over a period

How a stock or index moved over any window: start and end closes, change, highs and lows, drawdown and volatility.

**Example question:** How did the Nifty move over the last three months, and how does it compare with the Sensex?

**Returns:** `start and end close with dates`, `change in points and percent`, `highest and lowest close`, `maximum drawdown`, `volatility`, `sessions up and down`, `best and worst session`

| Input | Required | Type | Notes |
|---|---|---|---|
| `instrument` | yes | string | an index in words (Nifty 50, Bank Nifty, Sensex, India VIX) or a company: symbol or name |
| `period` | no | string | the window as a person says it: '1 week', '5 sessions', '3 months', '1 year', 'ytd', 'FY2025'; or give from (and to) instead |
| `from` | no | string | YYYY-MM-DD |
| `to` | no | string | YYYY-MM-DD |
| `compare_to` | no | string | a second instrument over the same dates: an index or a company |
| `drawdowns_at_least_pct` | no | number | list every fall of at least this percent from a peak |
| `drawdowns_from` | no | string | with drawdowns_at_least_pct: only falls whose low came on or after this date |

### `ipo_analysis`: IPO analysis

A note on one IPO from its offer document: financials, issue, objects, promoters and risks.

**Example question:** Analyse the Lenskart IPO from its offer document.

**Returns:** `restated revenue, EBITDA, profit`, `fresh issue and offer for sale`, `objects of the issue`, `promoter holding before and after`, `valuation at the price band`, `listed peers`, `subscription`, `risks with pages`

| Input | Required | Type | Notes |
|---|---|---|---|
| `issue` | yes | string | the company whose IPO is asked about, as named, e.g. Lenskart |

### `recent_listings`: Recent listings

Companies that listed recently, with their first-session close and return since listing.

**Example question:** Which companies listed in the last 60 days?

**Returns:** `symbol`, `name`, `listing date`, `first-session close`, `latest close`, `return since listing`, `market cap`

| Input | Required | Type | Notes |
|---|---|---|---|
| `days` | no | integer |  |
| `limit` | no | integer |  |

### `what_moved`: What coincided with a share's move

What else was true on the day a share moved: its move, anything filed that day, how its sector moved and what institutions did.

**Example question:** Why did Tata Steel fall yesterday: was it news or the sector?

**Returns:** `move %`, `close and previous close`, `filings that day`, `classified events`, `sector median move`, `FII and DII net flows`, `a note that this is what coincided, not a cause`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `date` | no | string | YYYY-MM-DD; omit for the latest session |

### `market_movers`: Market movers

The biggest gainers or losers in the whole market at the last close.

**Example question:** Which stocks gained the most at yesterday's close?

**Returns:** `symbol`, `name`, `close`, `previous close`, `change %`, `market cap`, `sector`

| Input | Required | Type | Notes |
|---|---|---|---|
| `kind` | no | string | One of: `gainers`, `losers` |
| `n` | no | integer |  |

### `market_breadth`: Market breadth

How many companies rose, fell or closed at a 52-week high or low at the last close, and how many sit above their moving averages.

**Example question:** How broad was yesterday's market: how many stocks advanced and declined?

**Returns:** `advances`, `declines`, `unchanged`, `advance/decline ratio`, `52-week highs and lows`, `above 50 and 200-day average`, `optionally the companies behind each count`

| Input | Required | Type | Notes |
|---|---|---|---|
| `list` | no | string | One of: `advances`, `declines`, `unchanged`, `above_50dma`, `above_200dma`, `at_52w_high`, `at_52w_low` |
| `limit` | no | integer |  |
| `exchange` | no | string | One of: `NSE`, `BSE` |

### `sector_moves`: Sector moves

How each sector moved at the last close, or over a week, a month or three months.

**Example question:** Which sectors did best over the last month?

**Returns:** `sector`, `change %`, `companies covered`, `as-of date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `period` | no | string | One of: `today`, `1w`, `1m`, `3m` |
| `tier` | no | string | sector (default) or industry: the level each row is a group at One of: `sector`, `industry` |
| `weight` | no | string | how the return is weighted: mcap (market-cap weighted, default), or equal (each company counts once; count is the same) One of: `mcap`, `equal`, `count` |

### `global_cues`: Global market cues

The latest reading of the global cues, taken three times a weekday: GIFT Nifty, US and Asian indices, Brent, gold, silver, the rupee, each dated.

**Example question:** What are the global cues right now: US markets, Brent and GIFT Nifty?

**Returns:** `cue`, `value`, `previous close and change`, `as-of date and time`, `time of the reading`

No inputs.

### `indices`: Stock indices

NSE and BSE index levels at the last close, and India VIX.

**Example question:** Where did the Nifty, Sensex and Bank Nifty close?

**Returns:** `index`, `close`, `change in points and %`, `as-of date`, `India VIX`

No inputs.

### `index_detail`: Index detail

One index in detail: level, returns over several periods, 52-week range, all-time high and valuation.

**Example question:** How has the Nifty Bank done this year, and how far is it from its high?

**Returns:** `close`, `change`, `returns (5 days to 1 year, year to date)`, `52-week high and low`, `all-time high and drawdown`, `P/E, P/B, dividend yield`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | an index: NIFTY, SENSEX, NIFTY BANK, INDIA VIX, or a code or name from indices |

### `index_members`: Index members

The companies in an index, the indices a company is in, and whether one company is a member.

**Example question:** Is Reliance in the Nifty 50, and which indices is it in?

**Returns:** `member`, `sector`, `market cap`, `industry shares`, `date the list was read`, `indices of a company`

| Input | Required | Type | Notes |
|---|---|---|---|
| `index` | no | string | an NSE or BSE index by name, e.g. NIFTY 50, Bank Nifty, SENSEX, NIFTY SMALLCAP 250, BSE Capital Goods |
| `symbol` | no | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |
| `limit` | no | integer | members to list, largest first; the default is 60. A number at or above the index's member count lists them all |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

## Screening

### `screen`: Screen companies

Filter every listed company with simple conditions, like a stock screener.

**Example question:** Which companies have ROE above 20%, debt to equity below 0.5 and EqScore above 70?

**Returns:** `any screener field (market cap, P/E, ROE, ROCE, growth, holdings, EqScore, receivable days ...)`, `the period of each value`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | yes | string |  |
| `limit` | no | integer | how many to return, the top N of the shortlist (default 15) |
| `top_n` | no | integer | the same as limit |
| `offset` | no | integer | rows to skip: the next_offset of the previous page, to read past the first page |
| `sort` | no | string | optional: one field and asc\|desc, e.g. 'roe desc'; without it the shortlist order applies |
| `group_by` | no | string | top per_group of each sector or industry in one call One of: `sector`, `industry` |
| `per_group` | no | integer | with group_by: how many from each group (default 3) |
| `universe` | no | string | psu: government-owned listed companies in every sector One of: `all`, `psu` |
| `as_of` | no | string | a past date (YYYY-MM-DD, from 2016-01-01 to yesterday): screen as the market stood then, with no look-ahead; no shortlist order then, only the fields held for a past date |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `rule_backtest`: Test a trading rule on history

Test your own rule on daily prices: trades, win rate, return against holding and the Nifty 50, drawdown, by year. Past only; costs not modelled.

**Example question:** How would buying Nifty 50 stocks when RSI(14) is below 30 and the close is above the 200-day average, and leaving after 20 sessions, have done over five years?

**Returns:** `number of trades`, `win rate`, `mean and median trade return`, `total return and CAGR for the rule, for holding the same stocks and for the Nifty 50`, `maximum drawdown`, `share of sessions in a position`, `year-by-year table`, `each symbol's result`, `the trades`, `the date a short history starts`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbols` | no | array | NSE tickers or BSE codes; delisted names work. Give exactly one of symbols, index, sector |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty'): its largest members by market cap |
| `sector` | no | string | a sector or industry by name ('banks', 'pharma'): its largest members by market cap |
| `top` | no | integer | for index or sector: how many of the largest members (default all of them, at most 50) |
| `entry` | yes | object |  |
| `exit` | yes | object |  |
| `years` | no | number | look-back in years (default 5, at most 10) when from is not given |
| `from` | no | string | YYYY-MM-DD, the first day of the window |
| `to` | no | string | YYYY-MM-DD, the last day (default the last settled close) |

### `compare`: Compare companies

Two to six companies side by side: valuation, ratios, growth over 3, 5 and 10 years, cash flow and EqScore.

**Example question:** Compare TCS, Infosys and HCL Tech.

**Returns:** `everything in the company snapshot, for each company`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbols` | yes | array |  |

### `analyze`: Analyze data across companies

Any calculation across companies: returns, rankings, medians, multi-condition screens and charts.

**Example question:** Which Nifty 500 companies rose more than 30% in a year and have receivables below 10% of sales?

**Returns:** `any figure eqdoc holds: prices, valuation, results, balance sheet, holdings, EqScore`, `over any window`

| Input | Required | Type | Notes |
|---|---|---|---|
| `version` | yes |  | the spec version: 2 |
| `universe` | no |  | exactly one of {symbols:[..]} {indices:[..]} {group:{field,equals\|in}} {index_members:'NIFTY 500'} {all:true} |
| `columns` | no |  | An object keyed by column name; each value an object {dataset, metric, stat, window?, entity?} or {derive, ...} or {dim}. Not a string. |
| `filter` | no |  | {and:[...]} / {or:[...]} of {col, op: gt\|gte\|lt\|lte\|eq\|ne, value\|ref} or {col, between:[lo,hi]} or {dim, in:[..]} |
| `rank` | no |  | {by: column, dir: 'asc'\|'desc'} |
| `limit` | no | integer | rows to list, up to 200; with format csv leave it out to get every row that passes |
| `aggregate` | no |  | {fn, of: column, by?: dimension}, with output 'aggregate' |
| `output` | no | string | One of: `rows`, `aggregate`, `series` |
| `series` | no |  | {lines:[{dataset,metric,entity,label}], window, bucket, transform}, with output 'series' |
| `format` | no | string | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview One of: `json`, `csv` |

### `technicals_screen`: Technicals screen

Which members of an index, sector or the market meet one technical condition, such as trading below the 50-day average.

**Example question:** Which Nifty 50 stocks are trading below their 200-day moving average?

**Returns:** `company`, `value of the condition`, `session`, `counts`, `companies left out and why`

| Input | Required | Type | Notes |
|---|---|---|---|
| `condition` | yes | string | One of: `above_sma`, `below_sma`, `golden_cross`, `death_cross`, `rsi_above`, `rsi_below`, `near_52w_high`, `near_52w_low`, `volume_spike`, `above_supertrend`, `below_supertrend`, `supertrend_flip_up` ... |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name ('pharma', 'banks', 'cement') |
| `sma_days` | no | number | for above_sma / below_sma: the average's length in sessions (20, 50, 100 or 200) One of: `20`, `50`, `100`, `200` |
| `sessions` | no | integer | for golden_cross / death_cross: how many recent sessions the cross must fall in (default 20); for supertrend_flip_up / supertrend_flip_down (default 1, the latest session) |
| `threshold` | no | number | RSI level; percent from the 52-week high or low; or times the 20-session average volume |

### `signal_screen`: Trading signal screen

Which companies showed a named chart signal, market-wide, on a date or in the last sessions: a Supertrend flip up, a MACD crossover, a 52-week high breakout.

**Example question:** How many stocks gave a Supertrend flip up on the latest session? List them.

**Returns:** `count`, `session`, `how many companies the nightly scan covered`, `company`, `formed date`, `close`, `side`, `confidence`

| Input | Required | Type | Notes |
|---|---|---|---|
| `signal` | no | string | the scanned signal's name in words or alias, e.g. 'Supertrend flip up', 'MACD bullish cross', '52-week high breakout', 'bullish engulfing'; omit when family is given |
| `family` | no | string | 'chartpattern': every chart pattern, daily and weekly, in ONE call (instead of signal); each row names its pattern. With state: 'which chart patterns failed this week'; with side and index: 'a confirmed bullish chart pattern in the Nifty 50' One of: `chartpattern` |
| `date` | no | string | one session, YYYY-MM-DD: the signals formed on that date (omit for the latest session or the last N sessions) |
| `sessions` | no | integer | the last N scanned sessions (default 1, the latest; at most 20); not with date |
| `side` | no | string | only the bullish, bearish or neutral side of the signal asked One of: `bull`, `bear`, `neutral` |
| `state` | no | string | chart patterns only: still forming, confirmed (broke out) or failed One of: `forming`, `confirmed`, `failed` |
| `liquid` | no | string | liquid names only (default) or every name the scan read One of: `liquid`, `all` |
| `candles` | no | string | for a candle word that holds several shapes ('doji'): the curated twenty (default) or all 61; a shape asked by exact name is always read One of: `curated`, `all` |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name ('pharma', 'banks', 'cement') |
| `min_market_cap_cr` | no | number | only companies with at least this market cap, ₹ crore |
| `limit` | no | integer | rows to list |

### `indicator_screen`: Indicator screen

Which companies meet one or more technical conditions across the market: RSI, ADX, MACD, averages, Supertrend, crosses in N sessions, and / or.

**Example question:** Which stocks have RSI below 30 and are still above their 200-day average?

**Returns:** `count`, `session`, `universe size and how many have values`, `company`, `values behind the match`, `date of a cross`

| Input | Required | Type | Notes |
|---|---|---|---|
| `conditions` | yes | array |  |
| `combine` | no | string | One of: `and`, `or` |
| `date` | no | string | judge on this scan day, YYYY-MM-DD (omit for the latest) |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name ('pharma', 'banks', 'cement') |
| `min_market_cap_cr` | no | number | only companies with at least this market cap, ₹ crore |
| `liquid` | no | string | liquid names only (default) or every name written One of: `liquid`, `all` |
| `limit` | no | integer | rows to list |

### `signal_backtest`: Signal backtest

How a chart signal or pattern fared in the past, market-wide or for one company with each dated signal: win rate, returns, excess over the Nifty.

**Example question:** Backtest a Supertrend flip up over the last 5 years at a 10-session horizon.

**Returns:** `number of signals`, `win rate`, `mean and median return`, `excess over the Nifty`, `worst and best`, `year-by-year table`, `target-hit rate`, `dated signals for one company`

| Input | Required | Type | Notes |
|---|---|---|---|
| `signal` | yes | string | the signal or chart pattern in words or alias: 'Supertrend flip up', 'bullish engulfing', 'head and shoulders', 'golden cross' |
| `symbol` | no | string | ONE company (NSE ticker or BSE code): restricts the backtest to its own past signals and lists each with its date and what followed |
| `side` | no | string | only this side of a signal that has both ('engulfing') One of: `bull`, `bear`, `neutral` |
| `horizon` | no | number | sessions after the signal at which the outcome is judged One of: `1`, `5`, `10`, `21` |
| `from` | no | string | first signal date, YYYY-MM-DD (default 5 years before the end) |
| `to` | no | string | last signal date, YYYY-MM-DD (default today) |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name |
| `min_market_cap_cr` | no | number | only companies with at least this market cap today, ₹ crore |
| `max_market_cap_cr` | no | number | only companies with at most this market cap today, ₹ crore (small caps: a ceiling, or index 'Nifty Smallcap 250') |
| `liquid` | no | string | liquid names only (default; for one symbol every day is read) or every name the scan read One of: `liquid`, `all` |

### `price_screen`: Price screen

Ranked lists across the market: new 52-week highs and lows, top gainers and losers over a chosen period.

**Example question:** Which large-cap stocks gained the most this year?

**Returns:** `company`, `close`, `move and its dates`, `market cap`, `band`

| Input | Required | Type | Notes |
|---|---|---|---|
| `screen` | yes | string | One of: `52w_high`, `52w_low`, `gainers`, `losers` |
| `period` | no | string | for gainers and losers: 1d (default), 1w, 1m, 3m, 6m, ytd or 1y One of: `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `ytd` |
| `band` | no | string | One of: `large`, `mid`, `small`, `all` |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `min_market_cap_cr` | no | number | for gainers and losers: the smallest market cap, in ₹ crore, a company may have to be ranked. Default 500 for a whole-market screen (the list the home page and market_movers show). 0 ranks every listed company, micro-caps included |
| `within_pct` | no | number | for 52w_high or 52w_low: how close, in percent, counts as near (omit for a new high or low) |
| `segment` | no | string | fno: only shares in the futures and options segment One of: `fno` |
| `limit` | no | integer |  |

### `rank_on_criteria`: Rank a group on criteria

Ranks a group on five stated measures: profit growth, ROE, debt, valuation against its own history, one-year return. A ranking, not a recommendation.

**Example question:** Rank the Nifty Bank members on growth, ROE, asset quality, valuation and return.

**Returns:** `rank`, `score`, `each measure's value and percentile`, `companies excluded and why`, `notes`

| Input | Required | Type | Notes |
|---|---|---|---|
| `group` | yes | string | an index ('Nifty 50', 'Nifty Bank'), a sector or industry (it, fmcg, pharma, auto, cement), or banks / psu banks / private banks |
| `largest` | no | integer | a sector or industry only: rank its N largest members by market cap |
| `include_small` | no | boolean | true to include small caps where a sector group has a market-cap floor |

## EqScore

### `eqscore_breakdown`: EqScore breakdown

A company's EqScore (0 to 100, against its own sector) with every check behind it.

**Example question:** Why does HDFC Bank have the EqScore it has?

**Returns:** `score`, `band`, `each check with its value, weight and verdict`, `rank in its sector`

| Input | Required | Type | Notes |
|---|---|---|---|
| `symbol` | yes | string | NSE ticker (e.g. TCS) or BSE code (e.g. 500325), as eqdoc lists it |

### `sector_scores`: Sector EqScore ranking

The EqScore ranking inside one scoring sector, best first.

**Example question:** Which banks have the highest EqScore?

**Returns:** `symbol`, `score`, `rank`, `drivers`, `run date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `sector` | no | string | a scoring sector or a sector word ('banks', 'retail'); omit for the list |
| `limit` | no | integer |  |

### `market_scores`: Market-wide EqScore ranking

EqScores ranked across all sectors, optionally within large, mid or small caps.

**Example question:** Which large caps have the lowest EqScore?

**Returns:** `symbol`, `score`, `sector`, `rank within sector`, `market cap`, `run date`

| Input | Required | Type | Notes |
|---|---|---|---|
| `band` | no | string | One of: `large`, `mid`, `small`, `all` |
| `order` | no | string | desc: highest first One of: `asc`, `desc` |
| `limit` | no | integer |  |

### `score_movers`: EqScore movers

Companies whose EqScore moved most between two runs.

**Example question:** Which banks' EqScore rose most in the last month?

**Returns:** `company`, `score then`, `score now`, `change`, `rank change`, `run dates`

| Input | Required | Type | Notes |
|---|---|---|---|
| `days_back` | no | integer |  |
| `sector` | no | string | one EqScore sector, as a slug such as banks; omit for all |
| `direction` | no | string | One of: `up`, `down`, `both` |
| `limit` | no | integer |  |
| `min_market_cap_cr` | no | number | market-cap floor in crore rupees; default 500, 0 for none |

## Learn & rules

### `define_term`: Define a finance term

What a finance term means in eqdoc's own words: ROCE, P/E, gross NPA, price band and more.

**Example question:** What does ROCE mean and how is it calculated?

**Returns:** `definition`, `formula in words`, `unit`, `period`, `related terms`

| Input | Required | Type | Notes |
|---|---|---|---|
| `term` | yes | string | the term as you would write it, e.g. 'ROCE', 'EV/EBITDA', 'promoter pledge' |

### `learn_concept`: Explain a market concept

Teaching notes on a market concept: technical analysis, valuation, ratios, risk.

**Example question:** Explain how to read RSI.

**Returns:** `matching teaching notes`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | yes | string | the concept, in your words, e.g. 'how to read RSI' |

### `search_basics`: Market basics for beginners

Dated articles on how the Indian market works: demat accounts, IPOs, settlement, charges, SEBI.

**Example question:** How do I apply for an IPO through UPI?

**Returns:** `article`, `official source and link`, `source date`, `day read`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | yes | string | the question, in your words |
| `limit` | no | integer | articles to return, 1 to 3 |

### `sector_guide`: Sector evaluation guide

How to judge a company in an industry: what drives it, the figures that matter, the red flags.

**Example question:** What drives cement company performance?

**Returns:** `drivers`, `key figures`, `red flags`, `checks eqdoc scores on`

| Input | Required | Type | Notes |
|---|---|---|---|
| `sector` | no | string | an industry in words ('cement', 'hospitals') or a guide name from the list; omit for the list |

### `find_circular`: Search regulatory circulars

Search SEBI circulars and NSE and BSE notices for a rule or a change.

**Example question:** What did SEBI change about F&O expiry?

**Returns:** `issuer`, `number`, `date`, `subject`, `department`, `link`, `passages`

| Input | Required | Type | Notes |
|---|---|---|---|
| `query` | yes | string | the rule or topic, in your words |
| `issuer` | no | string | one issuer; omit for all three One of: `sebi`, `nse`, `bse` |
| `since` | no | string | only circulars dated on or after this day, YYYY-MM-DD |

## Feedback

### `send_feedback`: Send feedback to eqdoc

Send feedback or report a problem to the eqdoc team, only when you ask. The one tool that sends something out.

**Example question:** Tell eqdoc that the dividend yield for ITC looks wrong on the snapshot.

**Returns:** `your message`, `kind (feedback, bug, data issue, feature request)`, `the company symbol and tool it is about, if you name them`, `your eqdoc account email, so the team can reply`

| Input | Required | Type | Notes |
|---|---|---|---|
| `message` | yes | string | What the user wants to tell eqdoc, in their words (20 to 5000 characters). |
| `kind` | yes | string | feedback, bug, data_issue or feature_request One of: `feedback`, `bug`, `data_issue`, `feature_request` |
| `symbol` | no | string | The company symbol the feedback is about, if any. |
| `tool` | no | string | The name of the eqdoc tool the feedback is about, if any. |

## The assistant's own tool

### `describe_data`: What data eqdoc holds

Lists eqdoc's datasets, sector and index names, screen fields and chart signals, and the short specs other tools read. Your assistant calls this itself when it needs an exact name; you rarely ask for it.

**Example question:** What datasets does eqdoc have?

| Input | Required | Type | Notes |
|---|---|---|---|
| `topic` | no | string | A dataset name, `sectors`, `indices`, `screen_fields`, `signals`, a doc spec, or empty for the list of datasets. |
