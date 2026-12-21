# eqdoc MCP server: guide

eqdoc serves Indian listed-company data (NSE and BSE) to AI assistants over MCP. Server URL: `https://mcp.eqdoc.com/mcp` (remote MCP, Streamable HTTP). 94 tools, all read-only except `send_feedback`, which sends a message to the eqdoc team only when the user explicitly asks. Name a company by NSE symbol, BSE code or ISIN (see "Identifying companies"); `search_company` finds one by name. Every tool's inputs are listed under "Tool inputs" below.

Filed data and end-of-day closes, dated. last_price (where shown): a snapshot refreshed about every five minutes in market hours, with IST time; not a tick stream, not for timing orders. Flag a stalled, not_current or unread price_status. Figures as filed / computed by eqdoc; not investment advice. This holds for every tool and is not repeated in each tool's description.

- **Sign-in**: OAuth 2.1 with PKCE and Dynamic Client Registration. The app opens `mcp.eqdoc.com/authorize`, the reader signs in with their eqdoc account (Google, or an emailed six-digit code), then sees "Connect `<app>` to eqdoc" with what the app can read (company data, nothing in the reader's account changed, no tick-by-tick prices), and chooses Allow or Cancel; Allow names the host it returns to.
- **Access**: free for every signed-in eqdoc reader until 31 January 2027, 23:59:59 IST; from then on, eqdoc Pro.

## Connect

The same steps as the eqdoc.com/mcp page.

### Claude
1. In claude.ai, open Settings, then Connectors, and choose Add custom connector.
2. Name it eqdoc and paste the server URL `https://mcp.eqdoc.com/mcp`.
3. Choose Connect, sign in with your eqdoc account and approve access. Claude Desktop uses the same Connectors setting.
4. In Claude Code, add it from your terminal, then run `/mcp` inside Claude Code to sign in:
   ```
   claude mcp add --transport http eqdoc https://mcp.eqdoc.com/mcp
   ```

### ChatGPT
1. In ChatGPT on the web, open Settings, then Apps and Connectors (Connectors on some plans).
2. Under Advanced settings, turn on Developer mode. It is available on paid ChatGPT plans.
3. Create a new connector, name it eqdoc, and paste the MCP server URL `https://mcp.eqdoc.com/mcp`. Leave authentication on OAuth.
4. Sign in with your eqdoc account and approve access. Turn the connector on in a chat to use it.

### Codex
1. Add the server from your terminal: `codex mcp add eqdoc --url https://mcp.eqdoc.com/mcp`
2. Sign in with `codex mcp login eqdoc`. A browser window opens for your eqdoc account; approve access there.
3. Or add it to `~/.codex/config.toml` by hand, then run the login command above:
   ```toml
   mcp_servers.eqdoc = { url = "https://mcp.eqdoc.com/mcp" }
   ```

### Gemini
1. In the Gemini sidebar at gemini.google.com, click Customize, open the Connectors tab and click + Custom. On a work or school Google account the Workspace admin can hide or block custom connectors; if + Custom is missing, ask your admin or use a personal Google account.
2. Paste the server URL `https://mcp.eqdoc.com/mcp` into MCP Server URL and click Next. Leave Additional settings (Client ID, Client secret) empty; eqdoc registers Gemini by itself.
3. Tick "I understand and accept the security and privacy risks" and click Connect. On the account-linking screen, click Agree and continue. Finish the next steps without a long break: Google's linking session expires after a few minutes, and if it says the session expired, start again from + Custom.
4. Sign in to eqdoc with Google or with your email (a six-digit code), then click Allow.
5. Gemini lists eqdoc's tools; click Connect to save. In a new chat, type @, pick eqdoc, and ask about any NSE or BSE company.

### Gemini CLI
1. Add eqdoc to `~/.gemini/settings.json`. If the file already has an `mcpServers` block, add the eqdoc entry inside it:
   ```json
   { "mcpServers": { "eqdoc": { "httpUrl": "https://mcp.eqdoc.com/mcp" } } }
   ```
2. Start Gemini CLI and sign in with `/mcp auth eqdoc`. A browser window opens for your eqdoc account; approve access there.

### Antigravity
1. In the agent panel, open the menu, choose MCP Servers, then Manage MCP Servers and View raw config.
2. Add eqdoc to `mcp_config.json` and save:
   ```json
   { "mcpServers": { "eqdoc": { "serverUrl": "https://mcp.eqdoc.com/mcp" } } }
   ```
3. Refresh the server list. Antigravity opens a browser window to sign in with your eqdoc account; approve access there.

### Cursor
1. Add eqdoc to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in one project):
   ```json
   { "mcpServers": { "eqdoc": { "url": "https://mcp.eqdoc.com/mcp" } } }
   ```
2. Open Cursor Settings, then MCP, and choose Connect beside eqdoc. Sign in with your eqdoc account and approve access.

### Perplexity
1. In Perplexity, open Plugins in the sidebar (or Settings, then Connectors), and choose Add custom.
2. Choose Remote, name it eqdoc, and paste the MCP server URL `https://mcp.eqdoc.com/mcp`.
3. Sign in with your eqdoc account and approve access when asked.

### VS Code
1. In VS Code with GitHub Copilot in agent mode, add eqdoc to `.vscode/mcp.json` (or to your user settings):
   ```json
   { "servers": { "eqdoc": { "type": "http", "url": "https://mcp.eqdoc.com/mcp" } } }
   ```
2. Start the eqdoc server from the file or the MCP servers list. VS Code opens a browser window to sign in with your eqdoc account; approve access there.

### Windsurf
1. In Cascade, open the MCP menu and choose Open MCP config file (or go to Settings, then Tools, then Windsurf Settings, then Add Server).
2. Add eqdoc to `mcp_config.json` and save:
   ```json
   { "mcpServers": { "eqdoc": { "serverUrl": "https://mcp.eqdoc.com/mcp" } } }
   ```
3. Press the refresh button in Cascade's MCP list. Windsurf starts the OAuth sign-in for a remote server; sign in with your eqdoc account and approve access.

### Cline
1. In the Cline panel, open the MCP Servers icon (the stacked server icon in the top toolbar), then choose the Remote Servers tab.
2. Enter eqdoc as the Server Name and paste the Server URL. Set Transport Type to Streamable HTTP and click Add Server:
   ```
   https://mcp.eqdoc.com/mcp
   ```
3. Or open the Configure tab, choose Configure MCP Servers, and add eqdoc under `mcpServers`. Set the type to `streamableHttp`; without it Cline assumes the older SSE transport:
   ```json
   { "mcpServers": { "eqdoc": { "type": "streamableHttp", "url": "https://mcp.eqdoc.com/mcp" } } }
   ```
4. Authorise the server when Cline offers it: sign in with your eqdoc account in the browser and approve access.

### Zed
1. Open Settings, then AI, then MCP Servers, click Add Server and choose Add Remote Server. Name it eqdoc and paste the server URL `https://mcp.eqdoc.com/mcp`.
2. Or add eqdoc under `context_servers` in your settings file (run `zed: open settings file`). Leave out any Authorization header so that Zed signs in with OAuth:
   ```json
   { "context_servers": { "eqdoc": { "url": "https://mcp.eqdoc.com/mcp" } } }
   ```
3. Zed prompts you to authenticate. Sign in with your eqdoc account and approve access, then check that the dot beside eqdoc in Settings, then AI, then MCP Servers is green.

### Copilot Studio
1. In Copilot Studio, open your agent's Tools page, select Add a tool, then New tool, and under Create new choose Model Context Protocol.
2. Enter eqdoc as the Server name, a short Server description (Indian listed-company filings, financials, screens and indicators from NSE and BSE), and the Server URL:
   ```
   https://mcp.eqdoc.com/mcp
   ```
3. For authentication choose OAuth 2.0, then the type Dynamic discovery, and select Create, then Next.
4. In the Add tool dialog choose Create a new connection, sign in with your eqdoc account and approve access, then select Add to agent.

### n8n
1. In a workflow, open the Tool + panel on an AI Agent node and add the MCP Client Tool node.
2. Paste the server URL into Endpoint and set Server Transport to HTTP Streamable:
   ```
   https://mcp.eqdoc.com/mcp
   ```
3. Set Authentication to MCP OAuth2 and create a new credential. Leave Register Client Automatically on (older n8n versions call it Use Dynamic Client Registration), then connect and sign in with your eqdoc account.
4. Under Tools to Include choose All, or Selected to pick the tools the agent may call, then run the workflow.

### Claude Duet
1. Claude Duet uses the connectors on your Claude account, so add eqdoc there. In claude.ai, open Customize, then Connectors, and choose Add custom connector (or add eqdoc from Claude's connector directory).
2. Name it eqdoc and paste the server URL `https://mcp.eqdoc.com/mcp`.
3. Choose Connect, sign in with your eqdoc account and approve access.
4. Open Claude Duet with the same Claude account. eqdoc is already there; ask it to watch filings or results for you.

### Muse
1. In Muse, open Settings, then Connectors, and choose Add custom connector.
2. Paste the server URL `https://mcp.eqdoc.com/mcp` and save.
3. Muse opens the eqdoc sign-in. Sign in with your eqdoc account and approve access.
4. Ask Muse about any Indian listed company, or give it a job to repeat, such as checking new filings each morning.

### Anything else
A client that only speaks stdio: `npx mcp-remote https://mcp.eqdoc.com/mcp`. It opens the same sign-in in the browser and relays stdio to the server.

## Data rules

- Filed fundamentals and everything end-of-day (closes, market cap, P/E, P/B, dividend yield, the 52-week range), each dated to its close.
- Figures are as filed, or computed by eqdoc. Say the date with any figure you quote.
- Last traded prices are delayed snapshots refreshed about every five minutes in market hours, each with its IST time; there is no tick stream and no intraday bars.
- Not investment advice. Rankings and scores describe data; they are not a recommendation to buy or sell.

## Identifying companies

- Every tool that takes a company takes any of three names for it: the NSE symbol (`RELIANCE`), the BSE scrip code (`500325`) or the ISIN (`INE002A01018`), in upper or lower case.
- An ISIN needs no lookup first. Lists take ISINs too, mixed with symbols: `symbols` in `compare` and `peers`, the `holdings` sent to `portfolio_review`, and an `analyze` universe.
- An ISIN a company carried before a split or a face-value change still finds that company.
- `search_company` finds a company by name, initials, a former name or a close misspelling, and puts the company that carries an ISIN first.
- An ISIN that no listed company carries is answered "No listed company with ISIN INE000A00000 is in eqdoc's data." and uses no credits.
- A symbol for a company that is not listed today, or one that names no company, is answered "XYZ is not in eqdoc's coverage. eqdoc covers currently listed NSE and BSE companies." (with the company's name when it is known) and uses no credits.

## Coverage and freshness

- About 5,700 listed NSE and BSE companies.
- Closes, and everything computed from them (market cap, P/E, P/B, dividend yield, technicals, returns), are for the latest settled close. The day's close is in after the market closes, about 4 pm IST; in market hours the price tools also give the stored last traded price, refreshed about every five minutes, with its IST time. There are no intraday bars or tick data.
- Financial statements, shareholding, filings and call summaries are as the company filed them, with the date; an answer says which year or quarter it is on.
- Depth of one call: prices up to five years (within the last five years); annual financials up to 12 years; filings up to 3650 days; shareholding up to 12 quarters; corporate actions up to 10 years; insider trades up to 12 months; a rule backtest up to 10 years.

## Limits

Daily limits: Each MCP call uses credits: 0–10 by tool, plus 1 credit per 100 records beyond the first 2,000 records a day (a record is one line of data, such as a day's price, a quarter's result or a filing). Until 31 Jan 2027 every account has Pro free: 20,000 credits a month shared across eqdoc Desk and MCP, MCP (and API) up to 2,000 credits a day, and eqdoc Desk has no daily credit limit. From 1 Feb 2027, and on Max from the day it starts, eqdoc Desk and MCP share one daily and one monthly allowance: Free 100 a day and 1,000 a month, Pro 2,000 and 20,000, Max 4,000 and 60,000. Bought credits (credit packs) never expire and are used only after the plan's daily or monthly credits run out. Daily credits reset at midnight IST. At the day's limit, a call is refused with "You've used today's N credits. They reset at midnight IST (in <time>). To keep going now: · Buy 5,000 credits for ₹99, never expire: https://eqdoc.com/profile?buy=credits · Get Max, 4,000 a day: https://eqdoc.com/profile?upgrade=max"; free calls still answer.

Monthly credits: an account has 20,000 credits a month, shared with its Desk questions, and they reset on the 1st of each month. A plain lookup costs 1 credit, a search of the filings 5, a screen or an analysis 5, a backtest or a workbook 10, plus records beyond the day's free ones. When they are used up, a call is refused with: "You've used this month's N credits. They reset on <date>. To keep going now: · Buy 5,000 credits for ₹99, never expire: https://eqdoc.com/profile?buy=credits · Get Max, 60,000 a month: https://eqdoc.com/profile?upgrade=max"

Every answer ends with a block such as "eqdoc · This call: 1,200 records fetched · 1 credit used Credits left: 688 of 2,000 today · 10,212 of 20,000 this month" (a free call says "free (0 credits)"; from 80% of the day's or month's credits it adds a reset time in IST and an upgrade link to https://eqdoc.com/pricing), and its `_meta` carries records_fetched, credits_used, credits_left_today, credits_limit_today, credits_left_month, credits_limit_month, resets_at (the next midnight IST) and help (`eqdoc://docs/credits`). A call that fails on eqdoc's side is refunded, and so is a screen or backtest refused on its arguments alone (a setting that is not held), and the block says so. `account_credits` gives the day's and month's credits and the last calls at no cost.

Daily guards that remain (per reader, resets at midnight IST): 50 screens, 100 analyses, 20 rule backtests, 10 feedback messages.

What counts against each daily guard: screens: `screen`, `technicals_screen`, `signal_screen`, `indicator_screen`, `signal_backtest`, `price_screen`, `market_movers`, `market_breadth`, `sector_moves`; analyses: `analyze`; rule backtests: `rule_backtest`; feedback messages: `send_feedback`. Downloads (an Excel workbook, or a CSV file from `financials`, `price_history`, `shareholding`, `screen`, `analyze`, `deals`, `insider_trades`, `index_members` with `format: "csv"`, or reading one listed filing's PDF with `read` in `documents` or `filings`) and price histories have no daily cap; they cost credits.

A call over a daily guard is refused with: "You have used today's N eqdoc MCP <kind> calls. The count resets at midnight IST." A call refused for the day spends no daily count, but it still uses its share of that minute's budget; wait for the reset.

Per minute: a budget of 120 units. A lookup weighs 1, a screen, comparison or valuation history 3, an analysis or a file 5. At most 12 calls in flight at once, and at most 10 calls in one batch. Over the limit, the call is refused with: "Too many calls this minute. Retry in N seconds." Wait that long, then retry.

## Access, disconnecting and your data

- **Sign-in**: an access token lasts 24 hours and your app refreshes it for you; a refresh token lasts 30 days, then your app asks you to sign in again.
- **Disconnect**: remove eqdoc from your assistant's connector or MCP settings. In Claude or ChatGPT, open the connector and remove it (Claude Duet uses the Claude connector, so removing it there removes it from Duet too); in Muse, open Settings, then Connectors, and remove eqdoc; in Claude Code run `claude mcp remove eqdoc`; in Codex run `codex mcp remove eqdoc`; in Gemini, custom connectors are not listed under Installed on the Connectors page, so open Settings, then Developer Mode, then Choose an app, and remove eqdoc there; in Gemini CLI, Antigravity, Cursor, VS Code, Windsurf or Zed, delete the eqdoc entry from the config file; in Perplexity, open the connector and remove it; in Cline remove eqdoc from MCP Servers; in Copilot Studio remove the tool from the agent; in n8n delete the MCP Client Tool node and its credential. To end the access on eqdoc's side too, write to support@eqdoc.com from your account's email.
- **Logging**: eqdoc records each tool call (your account, the app, the tool, its arguments, the outcome and the response) to run the service and apply the limits. It does not receive your conversation with the AI app, only the tool calls the app makes. Sign-in tokens are not written to these records, and your IP address only as a salted hash.
- **Questions, problems, a connection ended**: support@eqdoc.com. Inside a conversation, `send_feedback` sends the team a message, but only when you ask for it.

## Decisions

### How eqdoc finds a fact (2026-11-10)

Any fact is looked for in this order. First eqdoc's own tables (order wins, figures companies disclose, financials and the rest). If a table has nothing for that company or topic, the filings search. If the filing is listed but cannot be searched yet (filed minutes ago, a scan, an older document), that one PDF is read and the answer carries its link and date; it is queued to be added to the searchable filings. This server never searches the web: when nothing above has it, it says so in one plain line, so your own assistant can look further.

### A page that could not be fully read is not served as complete (2026-11-11)

An answer is often built from several reads. When one of them fails, the tool says the data could not be read just now and to try again. It does not hand back some figures with the others silently missing, and nothing half-read is saved for later, so the next try reads everything afresh.

### Calls are also limited per minute (2026-11-11)

Besides the monthly credits, each reader has a budget of 120 units a minute. A plain lookup costs 1, a screen, a comparison or a valuation history costs 3, and an analysis or a file costs 5. No more than 12 calls run at once. A call over the limit is refused with "Too many calls this minute. Retry in N seconds." so your assistant knows how long to wait before it tries again, and a refused call does not use up any credits or daily guards.

### Usage is held to monthly credits (2026-12-04)

Each call costs credits (a plain lookup 1, a search of the filings 5, a screen or an analysis 5, a backtest or a workbook 10, plus records beyond the day's free ones) and an account has 20,000 credits a month, counted with its Desk questions. When they are used the call is refused until the month turns, and a top-up can be asked for at support@eqdoc.com. Screens, analyses, rule backtests and feedback messages keep a daily guard beside the credits.

### Daily limits and record-based credits (2026-12-10)

Each MCP call uses credits: 0–10 by tool, plus 1 credit per 100 records beyond the first 2,000 records a day (a record is one line of data, such as a day's price, a quarter's result or a filing). Until 31 Jan 2027 every account has Pro free: 20,000 credits a month shared across eqdoc Desk and MCP, MCP (and API) up to 2,000 credits a day, and eqdoc Desk has no daily credit limit. From 1 Feb 2027, and on Max from the day it starts, eqdoc Desk and MCP share one daily and one monthly allowance: Free 100 a day and 1,000 a month, Pro 2,000 and 20,000, Max 4,000 and 60,000. Bought credits (credit packs) never expire and are used only after the plan's daily or monthly credits run out. Daily credits reset at midnight IST.

## Playbooks

The playbooks are 9 MCP prompts (`prompts/list`, `prompts/get`): short recipes for questions that take several tools. Get one when the question matches, then follow it. The same text the eqdoc.com Desk follows.

### `playbook_technicals`: Technical readings: indicators, crosses, Fibonacci, support and resistance, trendlines

Arguments: `company`, `question` (optional).

```
PLAYBOOK technicals: Technical readings: indicators, crosses, Fibonacci, support and resistance, trendlines
1. Resolve the company asked about with search_company unless the symbol is certain (an index by its symbol: NIF50, NIFBAN, SNSXSENSEX).
2. Call technicals for each company (at most three). Every indicator, average, cross, level, Fibonacci retracement and trendline comes from it; never work one out yourself.
3. A chart pattern: chart_patterns. One stock's past signals, how often they worked: signal_backtest or pattern_record with its symbol.
4. Across the market: signal_screen for a scanned signal, indicator_screen for any indicator condition, signal_backtest for how it fared.
5. Weekly or monthly: pass timeframe weekly or monthly and say which bars the readings are on.
Always: State each study's parameters (RSI 14 Wilder, MACD 12/26/9 with signal and histogram, Bollinger 20/2, Supertrend 10/3) and the close date it is as of. Say the basis of any level or range: session highs and lows, or closes.
Never: Say buy, sell or hold; give targets, stop-losses or entry levels.
Answer shape: A lead line with the reading asked, then the studies discussed (value, parameters, as-of close), then what the levels are.
```

### `playbook_why_moved`: Why did a share, or the top movers, move

Arguments: `company` (optional), `date` (optional), `question` (optional).

```
PLAYBOOK why_moved: Why did a share, or the top movers, move
1. Resolve the company asked about with search_company; move: company_snapshot and price_change. Top gainers/losers: market_movers (market cap at least ₹500 crore, say so), three at most.
2. Count the move in sessions (sessions_between, session_note), never calendar days.
3. what_moved on the day asked about (the latest settled session if none): filings that day, the sector's median move, institutional flows; then filing_events around it, or event_timeline for a window. Market-wide: sector_moves, institutional_flows.
4. Also search_filings from six months before a window: orders, bans, penalties, rating actions, auditor exits.
5. News: a web news search, if your client has one, per company explained (name, symbol, day). If unreadable (older than seven days, or no source), say so, never that none was reported.
Always: Say what you checked. Name a news cause's publisher; it is from the web.
Never: State a cause no source states; say none is on record only after that search. Name a news-aggregator site.
Answer shape: The move (size, both closes and dates, sessions), what coincided, then the cause as its source states it.
```

### `playbook_ipo_note`: An IPO note: offer document, subscription, issue price and listing

Arguments: `issue`, `question` (optional).

```
PLAYBOOK ipo_note: An IPO note: offer document, subscription, issue price and listing
1. Read ipo_analysis for the issue asked about: restated financials, valuation at the top of the band beside the peers the document names, objects, anchors, risks, subscription by category while open.
2. Listed already: the issue price is in ipo_analysis; recent_listings gives the first close and the latest close.
3. Link only official sources: SEBI, NSE, BSE, the registrar, the offer document.
4. No issue named: list the issues the tools return, with official links only.
Always: Give subscription by category (QIB, NII, retail) with the date it is as of. Say when the offer document has not been read.
Never: Quote a grey-market premium or estimate a listing gain. Say apply, subscribe or avoid. Name any third-party IPO site.
Answer shape: The issue (dates, band, size, fresh issue and offer for sale), three restated years, valuation against peers, subscription by category, the listing if listed, the top risks.
```

### `playbook_compare`: Compare companies side by side

Arguments: `companies`, `question` (optional).

```
PLAYBOOK compare: Compare companies side by side
1. Resolve each company with search_company (two to six).
2. Read compare, and peers for the wider set.
3. Set the same period for all (each one's latest filed year, or the same quarter) and the same basis (consolidated for all, or standalone for all). Say which. A company without it is shown apart, never mixed in.
4. Cover valuation (P/E, P/B, yield against its own median: valuation_history), growth (sales and profit, latest year and 3-year CAGR), margins, ROE or ROCE, leverage, cash flow.
Always: State the period and basis above the table. Place the table the tool returned.
Never: Pick a company to buy or call one 'better'; say what differs. Fill a gap from memory.
Answer shape: One lead sentence on the biggest difference, the table, then two or three plain differences.
```

### `playbook_results`: Results summary: the latest quarter

Arguments: `company`, `quarter` (optional), `question` (optional).

```
PLAYBOOK results: Results summary: the latest quarter
1. Resolve the company asked about with search_company. Read quarter_changes: the quarter against the same quarter last year and the quarter before, for revenue, profit and margins.
2. profit_quality: other income as a share of profit before tax, exceptional items, associates.
3. management_commentary for the call summaries: what management said, with the call's date.
4. Name the basis (consolidated or standalone) and the quarter's end date.
Always: Give both figures for every change you state. Say eqdoc holds no analyst estimates, so no beat or miss.
Never: Use rising or falling without the comparison that proves it. Recommend anything.
Answer shape: A lead with revenue and profit against both comparisons, then margins, other income's share, exceptional items, management's commentary.
```

### `playbook_governance`: Governance, audit, insider activity and leadership track record

Arguments: `company`, `question` (optional).

```
PLAYBOOK governance: Governance, audit, insider activity and leadership track record
1. Read auditor_notes for the company asked about: the auditor, the audit opinion, any qualification or resignation, and each revised quarter.
2. Check restatements for restated line items against original figures, and profit_quality for other income's share of profit before tax, exceptional items and cash conversion.
3. Read insider_trades for promoter and KMP trades (date, person, role, action, shares, value), and shareholding for promoter stake and pledged shares across quarters.
4. Read track_record for guidance paired with actual outcomes, and people_changes for board, KMP, CEO, CFO, compliance officer and auditor appointments or exits.
Always: Date every audit note, restatement, trade, pledge figure and board or auditor change to its filing. Distinguish open-market insider trades from ESOPs, gifts, pledge invocations or inter-se transfers.
Never: Call a company clean or a fraud, or give investment advice; state what was filed and when. Fill a missing filing from memory.
Answer shape: Lead with any qualified opinion, restatement, pledge or key exit; then audit and profit quality, promoter stake and insider trades, guidance record, and board or auditor changes.
```

### `playbook_orders_capex`: Order book, order inflows, execution and capex

Arguments: `company`, `question` (optional).

```
PLAYBOOK orders_capex: Order book, order inflows, execution and capex
1. Read order_wins for the company asked about: individual order announcements, client named, contract value in rupees crore, execution timeline and filing date.
2. Read disclosed_kpis for the closing order book, quarterly order inflows, L1 pipeline and capacity utilisation across recent quarters.
3. Read financials for trailing revenue to state book-to-bill (closing order book divided by trailing revenue), gross block additions, CWIP and capex outflow.
4. Read management_commentary for execution timelines, working-capital cycle, margin mix of the book and commissioning dates from recent calls.
Always: State the as-of quarter end for the closing order book and the period for inflows and revenue. Keep announced order wins separate from the closing order book; if a sector discloses none, say so.
Never: Treat L1 status or a bid pipeline as part of the executable order book, or project future revenue. Give investment advice or fill an unfiled KPI from memory.
Answer shape: Closing order book and book-to-bill with as-of date, quarterly inflows and notable order wins, capacity utilisation and capex additions, then management commentary on execution.
```

### `playbook_dividend`: Dividends, payout ratio, free cash flow cover and corporate actions

Arguments: `company`, `question` (optional).

```
PLAYBOOK dividend: Dividends, payout ratio, free cash flow cover and corporate actions
1. Read dividends for the company asked about: interim, final and special dividends per share with ex-dates; company_snapshot for the trailing yield at the latest close.
2. Read corporate_actions for record dates, splits, bonus and rights issues that affect per-share comparability.
3. Read financials across recent fiscal years for dividend payout ratio, operating cash flow, capex, free cash flow cover of dividends paid, and debt-to-equity.
4. Read rates_macro for the RBI repo rate and 10-year G-Sec yield as the dated macro benchmark alongside trailing dividend yield.
Always: State ex-dates, fiscal years, per-share rupee amounts and whether figures are adjusted for splits or bonus issues. For banks and lenders, use profit payout and capital adequacy instead of free cash flow cover and debt-to-equity.
Never: Frame payouts around personal income needs or give investment advice; report filed figures and dates only. Project future dividends or compute a forward yield.
Answer shape: Trailing dividend per share and yield against the 10-year G-Sec rate, multi-year dividend and split or bonus history, then payout ratio, free cash flow cover and leverage.
```

### `playbook_holder_change`: Why a holder category's stake rose or fell: FII, DII, mutual funds, promoter, public

Arguments: `company`, `holder` (optional), `quarter` (optional), `question` (optional).

```
PLAYBOOK holder_change: Why a holder category's stake rose or fell: FII, DII, mutual funds, promoter, public
1. Resolve the company asked about with search_company; read shareholding, insider_trades and deals for the window.
2. Call search_filings for the company asked about, from_date two quarters before the quarter, once per cause in a filing's words: foreign investment limit or ownership cap; Indian owned and controlled company; articles of association amendment; offer for sale; QIP or preferential allotment; buyback; merger or scheme; index inclusion or exclusion; promoter stake sale; ESOP trust.
3. Read the filing a hit names.
Always: A filed change that moves the category the way it moved (ownership cap: foreign falls; QIP: DII rises; promoter OFS: promoter falls; buyback: public falls) is the cause: lead with it, its link and date; caveat only that individual sellers are not named. No filed cause only when no such filing exists, naming the window and causes searched.
Never: Offer market selling or a reclassification as the reason without a filing that says so.
Answer shape: The filed cause with date and link, the change in points, any second cause.
```

## Which tool for which question

### Company basics

| Tool | What it does | Example question |
|---|---|---|
| `search_company` | Find a listed company or a stock index by its name, ticker or code. | What is the ticker for Tata Consultancy Services? |
| `company_snapshot` | One company at a glance (or batch up to 15): last close, market cap, P/E, P/B, RS rating (1-99), key ratios, 3/5/10y growth, cash flow and EqScore. | Give me a quick snapshot of Mazagon Dock. |
| `peers` | A company's listed peers in the same business, with their key figures. | Who are HDFC Asset Management's peers? |
| `sector_overview` | All companies in a sector or industry with their key figures, largest first. | Show me the largest cement companies. |
| `list_sectors` | The sectors eqdoc classifies companies into, with company counts. | Which sectors does eqdoc cover? |
| `company_profile` | Who a company is: sector, industry, indices, listings and what it does. | What does Polycab do, and which indices is it in? |

### Financials

| Tool | What it does | Example question |
|---|---|---|
| `financials` | Profit and loss, balance sheet or cash flow, by year, quarter or half-year, as filed (one symbol or batch up to 15 via symbols). | Show HDFC Bank's quarterly results for the last two years. |
| `dividends` | Every dividend with its date and amount, and the total for each financial year. | How much dividend has ITC paid in the last five years? |
| `corporate_actions` | One company's dividends, splits, bonuses, buybacks, rights issues and mergers with their dates; or the ex-dates coming up across the market. | Which companies go ex-dividend in the next two weeks, and has Infosys had a buyback? |
| `segments` | Revenue and profit of each business segment, by year. | How much of Reliance's profit comes from retail? |
| `quarter_changes` | What changed in the latest quarter against a year ago and the quarter before, and why. | Why did Bajaj Finance's profit change last quarter? |
| `disclosed_kpis` | Figures a company reports in its presentations and calls: order book, AUM, NPAs, capacity and more. | What is Mazagon Dock's order book? |
| `export_workbook` | Download a company's full Excel workbook, the same file as the Download button on eqdoc.com. | Give me an Excel file of Asian Paints' financials. |
| `valuation_history` | Where a company's P/E and P/B sit against their own past, for one company or up to eight side by side. | Is Titan's P/E high or low against its own history? |
| `cost_exposure` | Who gains or loses if a driver moves: each company's exposed cost line as a share of sales, its margins, and what a 5% or 10% move is worth. | Crude oil prices are cooling: which listed Indian companies benefit, and how much? |
| `brsr` | A company's BRSR sustainability disclosures by fiscal year: emissions, energy, water, waste, people, board, complaints, assurance. | What were Infosys's Scope 1 and Scope 2 emissions in FY2026, and on what boundary? |
| `restatements` | Results a company later changed: the earlier figure, the later figure and when each was filed. | Has Reliance restated its results? |
| `profit_quality` | Where reported profit came from: operations, other income, exceptional items, associates and tax. | Is Reliance's profit growth from operations or from other income? |
| `implied_growth` | The yearly EPS growth that would bring today's P/E to its own 3-year median in five years. | What EPS growth does Titan's P/E imply? |
| `case_for_against` | What improved and what worsened against a year earlier, in the latest quarter and the latest year. | What improved and what worsened at Bajaj Finance against a year ago? |
| `bank_metrics` | A bank's, lender's or insurer's own book: NPAs, margins, capital, deposits, advances or premiums. | What are HDFC Bank's gross and net NPA, CASA ratio and NIM? |
| `bank_group` | Asset quality across private, public or all banks, side by side with the group median. | How do PSU banks' net NPAs compare with private banks'? |

### Filings & management

| Tool | What it does | Example question |
|---|---|---|
| `order_wins` | Orders and contracts companies told the exchange they won: the client, the value and its share of sales, the order type and when it runs, from April 2024. | Which Ministry of Defence orders were won in the last six months, and by whom? |
| `order_book` | Weekly tracker of announced order wins by theme (defence, railways, EMS, EPC, power T&D, water, roads) and sector, ranked by share of sales. | Defence orders this week as a share of sales. |
| `event_timeline` | One call for why a share moved: the days with an event or a big move, with its orders, results and filings beside its, the Nifty's and the sector's move. | Line up BEL's orders and results against its price over the last three months. |
| `filings` | A company's exchange filings and announcements, newest first, with links; or read one listed filing. | What has Infosys announced in the last three months? |
| `search_filings` | Search inside annual reports, results, call transcripts and filings. | What did L&T say about its order pipeline in its last call? |
| `management_commentary` | What management said on earnings calls, the promises they made, and which were kept. | Has Tata Motors' management kept its promises on debt reduction? |
| `results_calendar` | Upcoming results dates, for the market or one company. | Which companies announce results this week? |
| `credit_ratings` | A company's credit ratings: agency, rating, outlook and date. | What is Bajaj Finance's latest credit rating? |
| `documents` | Annual reports, investor presentations, call transcripts and rating reports, with links; or read one listed filing. | Get me Titan's last three annual reports. |
| `market_events` | Classified filing events across the whole market: rating changes, auditor exits, buybacks, splits and more. | Which companies had a rating downgrade this week? |
| `list_calls` | Which companies held an earnings call between two dates. | Who held earnings calls this week? |
| `auditor_notes` | A company's auditor, the audit opinion, any resignation or qualification, and each revised quarter. | Who audits Infosys, and has the auditor ever qualified its opinion? |
| `track_record` | Management promises graded as kept, slipped, missed or pending, with the words that settled each. | Which of Tata Motors' promises were missed? |
| `results_declared` | Who filed quarterly results in a window and how the quarter went, ranked by year-on-year growth. | Which banks reported results last week, and how did profit change? |
| `results_lists` | The results season's turnarounds and best results, with the year-ago figures. | Which companies turned profitable this quarter? |
| `filing_events` | What happened at a company lately from its filings: classified events, announcements and the latest of each kind. | Any management changes or fund raises at Zee recently? |
| `people_changes` | CEO, MD, CFO, company secretary, auditor, chairman and director appointments and exits from exchange filings, for one company or across the market. | Which companies had a CFO or auditor resign in the last 90 days? |
| `catalyst_calendar` | Dated corporate events ahead for one company or the market: results board meetings, dividend, split, bonus, rights and buyback dates, and general meetings. | What dated catalysts and corporate actions are coming up for Reliance in the next 60 days? |
| `filings_by_topic` | Exchange filings on a subject across every listed company, matched on whole words: how many, by how many companies, and the list with links. | How many companies reported a cyber fraud on BSE in the last three months? |

### Ownership & deals

| Tool | What it does | Example question |
|---|---|---|
| `shareholding` | Who owns the company: promoter, foreign, domestic institution and public holdings by quarter, with promoter shares encumbered (pledged or otherwise). | How has the promoter holding in Adani Ports changed this year? |
| `portfolio_review` | A pasted list of holdings reviewed as a portfolio: value, weights, sector mix, concentration and every row left out. | Here are my holdings: Reliance 50, HDFC Bank 120, Infosys 80. Check this. |
| `holders` | Find a named shareholder and every company they hold. | Which companies does LIC hold more than 5% of? |
| `deals` | Bulk and block deals reported to the exchanges, for one company or the whole market; csv gives every deal in the window. | Were there any block deals in Zomato this month? |
| `institutional_flows` | Daily net buying and selling by foreign and domestic institutions. | Have foreign investors been buying or selling this month? |
| `insider_trades` | Promoter, director and insider buying, selling and pledging as filed under SEBI's rules, for one company or, with no symbol, the whole market. | Did Dixon's promoters sell shares this year? |
| `fpi_sector` | Which sectors foreign portfolio investors bought and sold, by fortnight or summed over a window. | Which sectors did FPIs sell most in the last month? |

### Market & macro

| Tool | What it does | Example question |
|---|---|---|
| `price_history` | Daily closing prices of a company or an index (Nifty 50, Sensex, sector indices) between two dates or for the last N days (end of day only). | What were Reliance's closing prices in October 2026? |
| `rates_macro` | RBI policy rates, how markets moved after rate changes, equities against fixed deposits, the official INR reference rates, and India's CPI and WPI inflation. | How did the Nifty move after the last repo rate cut, and what was the latest CPI inflation? |
| `chart_patterns` | Chart patterns and indicator signals found on a company in the last five sessions, and shapes drawn on its chart (triangles, flags) with points. | Which chart patterns formed on Reliance this week? |
| `pattern_record` | What followed a chart pattern in the past: market-wide, for one company, or every member of an index or sector ranked on its own record. | How often did a bullish engulfing pattern go on to rise within five sessions? |
| `technicals` | A company's or index's technical indicators at its last close: RSI, moving averages, MACD, Bollinger Bands, support and resistance and more. | What is TCS's RSI and is it above its 200-day average? |
| `delivery` | A company's delivery percentage by day and its exchange price band. | What was the delivery percentage in Infosys last week? |
| `price_change` | How a stock or index moved over any window: start and end closes, change, highs and lows, drawdown and volatility. | How did the Nifty move over the last three months, and how does it compare with the Sensex? |
| `ipo_analysis` | A note on one IPO from its offer document: financials, issue, objects, promoters and risks. | Analyse the Lenskart IPO from its offer document. |
| `recent_listings` | Companies that listed recently, with their first-session close and return since listing. | Which companies listed in the last 60 days? |
| `what_moved` | What else was true on the day a share moved: its move, anything filed that day, how its sector moved and what institutions did. | Why did Tata Steel fall yesterday: was it news or the sector? |
| `market_movers` | The biggest gainers or losers in the whole market at the last close. | Which stocks gained the most at yesterday's close? |
| `market_breadth` | How many companies rose, fell or closed at a 52-week high or low at the last close, and how many sit above their moving averages. | How broad was yesterday's market: how many stocks advanced and declined? |
| `sector_moves` | How each sector moved at the last close, or over a week, the month so far, last month, three months, the year so far or a year. | Which sector did best this month? |
| `global_cues` | The latest reading of the global cues, taken three times a weekday: GIFT Nifty, US and Asian indices, Brent, gold, silver, the rupee, each dated. | What are the global cues right now: US markets, Brent and GIFT Nifty? |
| `indices` | NSE and BSE index levels at the last close, and India VIX. | Where did the Nifty, Sensex and Bank Nifty close? |
| `index_detail` | One index in detail: level, returns over several periods, 52-week range, all-time high, valuation and its place in its own history. | How has the Nifty Bank done this year, and how far is it from its high? |
| `index_members` | The companies in an index, the indices a company is in, and whether one company is a member. | Is Reliance in the Nifty 50, and which indices is it in? |
| `sector_rotation` | Which sector indices led each week, month or quarter over up to 5 years, how often each led, which never did, and the latest ranking, in one call. | Which were the top 5 sectors each month over the past 2 years, and which never led? |

### Screening

| Tool | What it does | Example question |
|---|---|---|
| `screen` | Filter every listed company (Mainboard + SME) with conditions or full-market RS rating (1-99), like a stock screener. | Which companies have ROE above 20%, debt to equity below 0.5 and RS rating >= 90? |
| `rule_backtest` | Test your own rule on daily prices: trades, win rate, return against holding and the Nifty 50, drawdown, by year. Past only; costs not modelled. | How would buying Nifty 50 stocks when RSI(14) is below 30 and the close is above the 200-day average, and leaving after 20 sessions, have done over five years? |
| `compare` | Two to six companies side by side: valuation, ratios, growth over 3, 5 and 10 years, cash flow and EqScore. | Compare TCS, Infosys and HCL Tech. |
| `analyze` | Any calculation across companies: returns, rankings, medians, multi-condition screens and charts. | Which Nifty 500 companies rose more than 30% in a year and have receivables below 10% of sales? |
| `technicals_screen` | Which members of an index, sector or the market meet one technical condition, such as trading below the 50-day average. | Which Nifty 50 stocks are trading below their 200-day moving average? |
| `signal_screen` | Which companies showed a named chart signal, market-wide, on a date or in the last sessions: a Supertrend flip up, a MACD crossover, a 52-week high breakout. | How many stocks gave a Supertrend flip up on the latest session? List them. |
| `indicator_screen` | Which companies meet one or more technical conditions across the market: RSI, ADX, MACD, averages, Supertrend, crosses in N sessions, and / or. | Which stocks have RSI below 30 and are still above their 200-day average? |
| `signal_backtest` | How a chart signal or pattern fared in the past, market-wide or for one company with each dated signal: win rate, returns, excess over the Nifty. | Backtest a Supertrend flip up over the last 5 years at a 10-session horizon. |
| `price_screen` | Ranked lists across the market: new 52-week highs and lows, top gainers and losers over a chosen period. | Which large-cap stocks gained the most this year? |
| `rank_on_criteria` | Ranks a group on the measures you name, in your order (profit growth, ROE, debt, valuation, one-year return). Not a recommendation. | Rank the Nifty Bank members on asset quality, then ROE. |
| `find_companies_by_product` | Which listed companies make or sell a product, found in their own business descriptions and filings, most central first. | Which listed companies make lithium-ion cells? |
| `find_alternatives` | Alternatives to a company: listed companies whose own business description reads most like its, with the products they share. | What are the alternatives to CP Plus? |

### EqScore

| Tool | What it does | Example question |
|---|---|---|
| `eqscore_breakdown` | A company's EqScore (0 to 100, against its own sector) with every check behind it. | Why does HDFC Bank have the EqScore it has? |
| `sector_scores` | The EqScores inside one scoring sector, highest or lowest first as asked. | Which banks have the highest EqScore? |
| `market_scores` | EqScores ranked across all sectors, optionally within large, mid or small caps. | Which large caps have the lowest EqScore? |
| `score_movers` | Companies whose EqScore moved most between two runs. | Which banks' EqScore rose most in the last month? |

### Learn & rules

| Tool | What it does | Example question |
|---|---|---|
| `define_term` | What a finance term means in eqdoc's own words: ROCE, P/E, gross NPA, price band and more. | What does ROCE mean and how is it calculated? |
| `learn_concept` | Teaching notes on a market concept: technical analysis, valuation, ratios, risk. | Explain how to read RSI. |
| `search_basics` | Dated articles on how the Indian market works: demat accounts, IPOs, settlement, charges, SEBI. | How do I apply for an IPO through UPI? |
| `sector_guide` | How to judge a company in an industry: what drives it, the figures that matter, the red flags. | What drives cement company performance? |
| `find_circular` | Search SEBI circulars and NSE and BSE notices for a rule or a change. | What did SEBI change about F&O expiry? |

### Feedback

| Tool | What it does | Example question |
|---|---|---|
| `send_feedback` | Send feedback or report a problem to the eqdoc team, only when you ask. The one tool that sends something out. | Tell eqdoc that the dividend yield for ITC looks wrong on the snapshot. |

### Your account

| Tool | What it does | Example question |
|---|---|---|
| `account_credits` | Your eqdoc credits for the month: used (Desk, MCP and API together), the limit, what is left and when they reset. Costs 0 credits. | How many eqdoc credits do I have left this month? |
| `get_memory` | Read your personal eqdoc research memory (memory.md), synced across eqdoc Desk, MCP and eqdoc.com/profile. Costs 0 credits. | Load my eqdoc research preferences from memory.md. |
| `update_memory` | Save, append, replace or clear your personal eqdoc research memory (memory.md), only when you ask. Synced with Desk and eqdoc.com/profile. Costs 0 credits. | Remember in my eqdoc memory that I prefer consolidated numbers and ROCE above 18%. |
| `whats_new` | What changed in eqdoc since you last connected, as dated releases, and which of your own earlier failed calls now work. Costs 0 credits. | What's new in eqdoc since I last connected? |
| `eqdoc_version` | The eqdoc release and build you are connected to, for a bug report. Costs 0 credits. | Which version of eqdoc MCP am I on? |

## Tool inputs

### `search_company`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | yes | string | up to 80 chars |

### `company_snapshot`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `symbols` | no | array of string, 1-15 | up to 15; unplaced ones come back in not_found |

### `peers`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `sector_overview`

| Input | Required | Type | Note |
|---|---|---|---|
| `sector` | no | string | a sector name or slug; give this or industry, or both; up to 80 chars |
| `industry` | no | string | an industry or basic industry as SEBI names it; up to 80 chars |

### `list_sectors`

No inputs.

### `company_profile`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `financials`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `symbols` | no | array of string, 1-15 | batch up to 15 symbols (json, 1 credit each) |
| `statement` | yes | pnl / balance_sheet / cash_flow | - |
| `period` | no | annual / quarterly / half_year | default "annual" |
| `years` | no | integer | 1..12; default 5 |
| `quarters` | no | integer | period quarterly only: how many of the newest filed quarters to return ("the last 4 quarters" is quarters = 4); only three-month quarters are counted, a half-year or longer row never is, and fewer than asked come back when fewer are filed; 1..48 |
| `basis` | no | c / s | default "c" |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

### `dividends`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `years` | no | integer | 1..12; default 5 |

### `corporate_actions`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | one company or ISIN; omit it with upcoming_days for the whole market; up to 20 chars |
| `years` | no | integer | with a symbol: how far back, in years; 1..10; default 5 |
| `upcoming_days` | no | integer | ex-dates from today through this many days ahead (1 to 60); with no symbol it lists the whole market, and 14 days if you give types alone; 1..60 |
| `types` | no | array of string | with upcoming_days: dividend, split, bonus, rights, buyback, income, merger, spinoff; omit for all |
| `offset` | no | integer | with upcoming_days: rows to skip; pass the previous answer's next_offset to read the next page (100 a page); 0..5000; default 0 |

### `segments`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `years` | no | integer | 1..5; default 3 |

### `quarter_changes`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `disclosed_kpis`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `kpis` | no | array of string | the figures wanted, e.g. ["order book", "GNPA", "cash"]; omit for all |

### `export_workbook`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `basis` | no | c / s | c consolidated, s standalone; default consolidated, else standalone where a company files no consolidated statements |
| `years` | no | integer | 1..12; default 12 |

### `valuation_history`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `symbols` | no | array of string, 1-8 | - |
| `sector` | no | string | a SEBI sector or industry name (list_sectors); up to 80 chars |
| `index` | no | string | an index by name, e.g. Nifty 50; up to 60 chars |

### `cost_exposure`

| Input | Required | Type | Note |
|---|---|---|---|
| `driver` | no | string | the driver and its move in words, as the reader put it; up to 120 chars |
| `symbols` | no | array of string, 1-15 | up to 15 companies: NSE/BSE codes or ISINs |
| `sector` | no | string | one sector or industry name (list_sectors); up to 80 chars |
| `top_n` | no | integer | companies per industry for a driver (default 4) or in the sector (default 8); 1..15 |
| `lines` | no | array of string | the P&L lines to measure; omit to take the driver's lines for each industry |
| `move` | no | falls / rises | which way the driver's own value moves; omit to read it from the driver's words (the answer says how it was read) |
| `move_pct` | no | number | one move size in percent; default both 5 and 10; 0.5..100 |
| `linked_share_pct` | no | number | the part of the line (for an export or import line, of sales) linked to the driver, from the company's disclosure; 0..100 |

### `brsr`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `fiscal_year` | no | integer | one fiscal year, the year it ends in (2026 for April 2025 to March 2026); 2020..2100 |
| `years` | no | integer | how many of the latest filed years (default 3); 1..6 |
| `topic` | no | environment / workforce / governance / complaints / community | only this group of figures |

### `restatements`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `profit_quality`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `implied_growth`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `case_for_against`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `bank_metrics`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `bank_group`

| Input | Required | Type | Note |
|---|---|---|---|
| `groups` | no | array of string, 1-4 | default private and public |
| `order` | no | best / worst | the ranking's order: best (lowest NPA first, the default) or worst (highest first) |
| `metric` | no | gross_npa / net_npa | the ratio ranked on; default gross_npa |
| `limit` | no | integer | banks in the ranking; default 10; 1..40 |

### `order_wins`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `since` | no | string | YYYY-MM-DD |
| `until` | no | string | YYYY-MM-DD |
| `client` | no | string | awarding party words, e.g. Ministry of Defence, NHAI, railway; up to 80 chars |
| `min_value_cr` | no | number | min ₹ crore across companies (default 500; 0 with client/min_pct_of_sales); 0..1000000 |
| `order_type` | no | new / add_on / amendment / extension / cancellation / l1 / other | - |
| `min_pct_of_sales` | no | number | min % of latest full-year sales across companies; 0..1000000 |
| `wins_only` | no | boolean | only new awards and add-ons (drops L1, amendments, extensions, cancellations, MoUs) |
| `related_party` | no | yes / no / unstated | filter by filing's related-party answer |
| `offset` | no | integer | rows to skip (pass next_offset); 0..5000 |
| `sort` | no | value / pct_of_sales | value (default) or pct_of_sales |
| `sector` | no | string | SEBI sector or industry, e.g. Power, Capital Goods, Construction; up to 60 chars |
| `group_by` | no | sector | sector: rank sectors over every order |

### `order_book`

| Input | Required | Type | Note |
|---|---|---|---|
| `weeks` | no | integer | IST weeks (default 12, max 52); 1..52 |
| `theme` | no | defence / railways / ems / capital-goods-epc / power-td / water / roads | theme slug |
| `sector` | no | string | SEBI sector name; up to 60 chars |
| `min_pct_of_sales` | no | number | min % of latest FY sales; 0..100000 |
| `sort` | no | pct_of_sales / value | pct_of_sales (default) or value |
| `limit` | no | integer | max companies to return (default 15, max 50); 1..50 |

### `event_timeline`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `from` | no | string | first day (default 90 days before until) |
| `until` | no | string | last day (default the latest settled session) |
| `days` | no | integer | look-back in days when from is not given (default 90); 1..400 |
| `big_move_pct` | no | number | flag a move of at least this many percent that has no event (default 3); 0.5..25 |

### `filings`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `days` | no | integer | days back; default 90; 1..3650 |
| `kind` | no | string | category filter, e.g. results, dividend; up to 40 chars |
| `page` | no | integer | 1..200; default 1 |
| `include_routine` | no | boolean | include routine filings; default false |
| `read` | no | string | read ONE listed filing's PDF: pass a link from this company's list when the filing is listed but not found by search_filings (filed minutes ago, a scan, an older document); up to 600 chars |
| `from_page` | no | integer | read: start page; 1..2000 |
| `to_page` | no | integer | read: end page; 1..2000 |
| `query` | no | string | read: keyword filter; up to 120 chars |
| `offset` | no | integer | read: char offset; 0..200000 |

### `search_filings`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | yes | string | up to 300 chars |
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `company` | no | string | up to 20 chars |
| `limit` | no | integer | 1..8; default 5 |
| `from_date` | no | string | only filings dated on or after this day, YYYY-MM-DD: for 'last N months' or 'latest quarter' questions |
| `to_date` | no | string | only filings dated on or before this day, YYYY-MM-DD |
| `sort` | no | relevance / newest | relevance (default), or newest: the best-matching passages in the window, most recent filing first; default "relevance" |

### `management_commentary`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `kind` | no | call_summaries / promises / said_and_done | call_summaries (default), promises or said_and_done; default "call_summaries" |

### `results_calendar`

| Input | Required | Type | Note |
|---|---|---|---|
| `days` | no | integer | 1..60; default 14 |
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `page` | no | integer | 1..200; default 1 |
| `page_size` | no | integer | 10..100; default 50 |
| `min_mcap_cr` | no | number | market-wide: only companies with a market cap at or above this, in ₹ crore; 0..10000000 |

### `credit_ratings`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `documents`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `kind` | no | annual_report / presentation / transcript / rating / all | default "all" |
| `years` | no | integer | 1..15; default 5 |
| `read` | no | string | read ONE listed filing's PDF: pass a link from this company's list when the filing is listed but not found by search_filings (filed minutes ago, a scan, an older document); up to 600 chars |
| `from_page` | no | integer | read: start page; 1..2000 |
| `to_page` | no | integer | read: end page; 1..2000 |
| `query` | no | string | read: keyword filter; up to 120 chars |
| `offset` | no | integer | read: char offset; 0..200000 |

### `market_events`

| Input | Required | Type | Note |
|---|---|---|---|
| `types` | no | array of string | event types to include; omit for all |
| `symbols` | no | array of string | a watchlist of symbols or ISINs; omit for the whole market |
| `index` | no | string | an index by name ('NIFTY 50'): only its members; not with symbols; up to 40 chars |
| `adverse_only` | no | boolean | - |
| `days` | no | integer | 1..400; default 30 |
| `sector` | no | string | a sector in your words ('pharma', 'banks'): only its companies' events; up to 80 chars |
| `industry` | no | string | an industry; the same filter as sector; up to 80 chars |
| `query` | no | string | words every headline must contain, e.g. 'warning letter' or 'USFDA'; up to 80 chars |
| `cap_band` | no | large / mid / small | - |
| `min_severity` | no | low / medium / high / critical | - |
| `audit_period` | no | annual / limited_review | - |
| `limit` | no | integer | page size, at most 100; 1..100; default 30 |
| `offset` | no | integer | rows to skip: pass the previous answer's next_offset to read the next page; 0..5000; default 0 |

### `list_calls`

| Input | Required | Type | Note |
|---|---|---|---|
| `from` | no | string | first call date, YYYY-MM-DD |
| `to` | no | string | last call date, YYYY-MM-DD |
| `sector` | no | string | up to 80 chars |
| `limit` | no | integer | 1..20; default 20 |

### `auditor_notes`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `track_record`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `status` | no | kept / slipped / missed / pending | - |
| `limit` | no | integer | 1..50; default 15 |

### `results_declared`

| Input | Required | Type | Note |
|---|---|---|---|
| `window` | no | today / yesterday / this_week / last_week / past_week / this_month / last_month / season / days / between | the filing window: today, yesterday, this_week (Monday to today), last_week, past_week (the last seven days), this_month, last_month, season (the latest results season, or the quarter named), days (the last N days: pass days) or between (pass from and to); default "season" |
| `days` | no | integer | 1..120 |
| `from` | no | string | YYYY-MM-DD |
| `to` | no | string | YYYY-MM-DD |
| `quarter` | no | string | a quarter end, YYYY-MM-DD (a March, June, September or December month end); with window season, every company that filed that quarter |
| `group` | no | string | a sector, industry, bank group or index, e.g. banks, IT services, Nifty 50; up to 60 chars |
| `order` | no | best / worst | default "best" |
| `measure` | no | profit / revenue | default "profit" |
| `limit` | no | integer | 1..50; default 10 |
| `price_reaction` | no | boolean | true for the post-earnings drift (PEAD) screen: results that pass a stated surprise proxy (no analyst estimates are held), the price reaction over the two sessions they became known and the drift since, each against the Nifty 50, with the results filing |
| `min_market_cap_cr` | no | number | with price_reaction: the market-cap floor in crore rupees; default 500, 0 for none; 0..10000000 |

### `results_lists`

| Input | Required | Type | Note |
|---|---|---|---|
| `list` | yes | turnarounds / best | - |
| `limit` | no | integer | 1..50; default 10 |

### `filing_events`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `days` | no | integer | 7..730; default 120 |

### `people_changes`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN for one company; omit for a market-wide scan; up to 20 chars |
| `role` | no | value | role filter: ceo, managing_director (md), cfo, company_secretary (cs), auditor, chairman, executive_director (ed), non_executive_director (ned), independent_director (id), director, key_managerial_person (kmp), c_suite, board, or comma/'or'-separated list like 'CFO or auditor' |
| `change_type` | no | value | change type filter: appointment (appointed/joined), reappointment, resignation (resigned), cessation, retirement (retired), removal (removed), completion_of_term (term_ended), death, exit/exits/left/departure, or comma/'or'-separated list |
| `days` | no | integer | lookback window in days when since is not set (default 365 for one company, 90 market-wide); 1..1098 |
| `since` | no | string | earliest filing date YYYY-MM-DD |
| `until` | no | string | latest filing date YYYY-MM-DD |
| `limit` | no | integer | maximum changes to return (default 25, max 100); 1..100 |

### `catalyst_calendar`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN for one company; omit for market-wide upcoming events.; up to 20 chars |
| `horizon_days` | no | integer | Forward lookahead window in calendar days (1 to 180, default 60).; 1..180; default 60 |

### `filings_by_topic`

| Input | Required | Type | Note |
|---|---|---|---|
| `topic` | yes | string | comma-separated phrases, e.g. 'cyber fraud, cyber security incident, ransomware'; up to 300 chars |
| `days` | no | integer | 1..1100; default 365 |
| `from` | no | string | first filing date, YYYY-MM-DD; overrides days |
| `to` | no | string | last filing date, YYYY-MM-DD; default today |
| `exchange` | no | bse / nse / both | default "both" |
| `category` | no | string | a filing category to keep, e.g. Corp. Action, Credit Rating; up to 60 chars |
| `full_text` | no | boolean | default false |
| `include_all` | no | boolean | also count SAST/insider-trading disclosures and periodic reports (daily buy-back reports); off by default, they are listed in not_counted; default false |
| `page` | no | integer | 1..200; default 1 |

### `shareholding`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `quarters` | no | integer | 1..12; default 4 |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

### `portfolio_review`

| Input | Required | Type | Note |
|---|---|---|---|
| `text` | no | string | the pasted list as given; this or holdings; up to 30000 chars |
| `holdings` | no | array of object | up to 150; symbol may be an ISIN; this or text |

### `holders`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | no | string | the holder's name, at least 3 characters; give this or holder_id; up to 80 chars |
| `holder_id` | no | string | the holder_id a search returned, to list that holder's holdings; give this or query; up to 120 chars |

### `deals`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `days` | no | integer | 1..90; default 30 |
| `page` | no | integer | 1..500; default 1 |
| `sort` | no | session / value | default "session" |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

### `institutional_flows`

| Input | Required | Type | Note |
|---|---|---|---|
| `days` | no | integer | 1..66; default 20 |
| `detail` | no | boolean | default false |
| `month` | no | string | - |
| `months` | no | integer | 1..24 |
| `from` | no | string | - |
| `to` | no | string | - |

### `insider_trades`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `months` | no | integer | 1..12 |
| `days` | no | integer | 1..90 |
| `action` | no | buy / sell / pledge / release | - |
| `min_value_cr` | no | number | - |
| `include_transfers` | no | boolean | include non-market transfers in buy/sell totals (default false) |
| `page` | no | integer | 1..500; default 1 |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

### `fpi_sector`

| Input | Required | Type | Note |
|---|---|---|---|
| `period_end` | no | string | end date of the last fortnight in the window; omit for the latest |
| `fortnights` | no | integer | 1..24; default 1 |
| `limit` | no | integer | 1..25; default 8 |

### `price_history`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code (TCS, 500325), ISIN, or an index code or name (NIF50, "NIFTY 50", Sensex); up to 20 chars |
| `from` | no | string | YYYY-MM-DD |
| `to` | no | string | YYYY-MM-DD |
| `days` | no | integer | last N calendar days up to `to` (default 90); ignored with from; 1..1830 |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |
| `interval` | no | day / week / month | week (≤15y; default 1y) or month (all years; default 5y): each period's last close, dated, volume summed |

### `rates_macro`

| Input | Required | Type | Note |
|---|---|---|---|
| `kind` | yes | policy_rates / rate_reaction / equity_vs_fd / fx_rates / inflation | - |
| `series` | no | array of string | policy_rates: which series, from repo, reverse_repo, sdf, msf, bank_rate, crr, slr, wadtdr_fresh, wadtdr_outstanding, td_1_3y_low, td_1_3y_high, gsec_10y, cpi_yoy (default the seven policy rates); rate_reaction: crr, else the repo |
| `since` | no | string | - |
| `instrument` | no | string | an index (e.g. NIFTY 50) or a symbol or ISIN, for rate_reaction and equity_vs_fd; up to 40 chars |
| `from` | no | string | - |
| `to` | no | string | - |
| `currency` | no | value | fx_rates: USD (default), EUR, GBP, JPY, AED, IDR or RUB; a list for several |
| `date` | no | string | fx_rates: the rate on this day |
| `limit` | no | integer | fx_rates: sessions per currency, newest first; default 30; 1..400 |
| `measure` | no | cpi / wpi | inflation: cpi (consumer prices, MoSPI; default) or wpi (wholesale, Office of the Economic Adviser) |
| `inflation_series` | no | string | inflation: general (headline, default), food, fuel, groups (every major group for one month) or a group's name; up to 60 chars |
| `sector` | no | combined / rural / urban | inflation, CPI only; default combined |
| `month` | no | string | inflation: one month, YYYY-MM |
| `months` | no | integer | inflation: months back, default 13; 1..240 |

### `chart_patterns`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `pattern_record`

| Input | Required | Type | Note |
|---|---|---|---|
| `pattern` | no | string | the pattern's name in words, e.g. 'bullish engulfing'; omit it, with a symbol, to rank that company's patterns; up to 60 chars |
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `index` | no | string | with a pattern, no symbol: rank this index's members on their own record ('NIFTY 50') |
| `sector` | no | string | with a pattern and no symbol: rank this sector's or industry's members ('banks', 'pharma') |
| `family` | no | candlestick / chartpattern / indicator | with a symbol and no pattern: rank only that family of the company's patterns, all of them (candlestick shapes, chart patterns such as triangles and head and shoulders, or indicator signals) |
| `horizon` | no | 1 / 5 / 10 / 21 | for a ranking (one company's patterns, or a group's members): sessions after the signal at which it is judged (default 21 for a company's patterns, 5 for a group's members) |
| `timeframe` | no | daily / weekly / monthly | bar size (default daily) |

### `technicals`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code, ISIN, or an index code or name (RELIANCE, NIF50, NIFBAN, SNSXSENSEX, Nifty 50, Bank Nifty) |
| `timeframe` | no | daily / weekly / monthly | bar size the indicators run on (default daily). Weekly and monthly bars are built from the daily ones (first open, highest high, lowest low, last close, summed volume, dated the last session) and every indicator is computed on them, so a 50-day average becomes a 50-bar one; a figure needing more bars than held is null with its reason. The answer carries timeframe, bars and partial_bar (true while the last week or month is still running) |
| `fib_from` | no | string | Fibonacci anchor date YYYY-MM-DD, given with fib_to: the swing runs from the session nearest this date to the one nearest fib_to. A date outside the price record gives a null Fibonacci block with its reason |
| `fib_to` | no | string | Fibonacci anchor date YYYY-MM-DD, given with fib_from |
| `fib_window` | no | 52w / 120s / ytd | Fibonacci range when no dates are given: 52w (default), 120s (the latest 120 bars) or ytd (year to date) |
| `fib_basis` | no | session_high_low / close | Fibonacci extremes from each bar's high and low (default) or from closes; the anchors used are echoed in fibonacci.anchors |

### `delivery`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `days` | no | integer | 1..400; default 30 |

### `price_change`

| Input | Required | Type | Note |
|---|---|---|---|
| `instrument` | no | string | index (Nifty 50, Sensex, India VIX) or company: symbol, ISIN or name; up to 60 chars |
| `symbol` | no | string | alias for instrument (symbol, ISIN, name or index); up to 60 chars |
| `period` | no | string | window ('1 week', '3 months', '1 year', 'ytd', 'FY2025'); or use from/to; up to 40 chars |
| `from` | no | string | YYYY-MM-DD |
| `to` | no | string | YYYY-MM-DD |
| `compare_to` | no | string | second instrument over the same dates; up to 60 chars |
| `drawdowns_at_least_pct` | no | number | list falls >= this % from peak; 1..100 |
| `drawdowns_from` | no | string | with drawdowns_at_least_pct: only lows on/after this date |

### `ipo_analysis`

| Input | Required | Type | Note |
|---|---|---|---|
| `issue` | yes | string | the company whose IPO is asked about, as named, e.g. Lenskart; up to 80 chars |

### `recent_listings`

| Input | Required | Type | Note |
|---|---|---|---|
| `days` | no | integer | 7..365; default 90 |
| `limit` | no | integer | 1..50; default 15 |
| `offset` | no | integer | 0..999; default 0 |
| `vs_issue` | no | below / above | - |

### `what_moved`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |
| `date` | no | string | YYYY-MM-DD; omit for the latest session |

### `market_movers`

| Input | Required | Type | Note |
|---|---|---|---|
| `kind` | no | gainers / losers | default "gainers" |
| `n` | no | integer | 1..50; default 10 |

### `market_breadth`

| Input | Required | Type | Note |
|---|---|---|---|
| `list` | no | advances / declines / unchanged / above_50dma / above_200dma / at_52w_high / at_52w_low | - |
| `limit` | no | integer | 1..50; default 20 |
| `exchange` | no | NSE / BSE | default "NSE" |

### `sector_moves`

| Input | Required | Type | Note |
|---|---|---|---|
| `period` | no | today / 1w / 1m / 3m / mtd / last_month / ytd / 1y | today (default), 1w, 1m, 3m, mtd (month to date), last_month, ytd or 1y; default "today" |
| `tier` | no | sector / industry | sector (default) or industry: the level each row is a group at |
| `weight` | no | mcap / equal / count | how the return is weighted: mcap (market-cap weighted, default), or equal (each company counts once; count is the same) |

### `global_cues`

No inputs.

### `indices`

No inputs.

### `index_detail`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | an index: NIFTY, SENSEX, NIFTY BANK, INDIA VIX, or a code or name from indices; up to 60 chars |
| `valuation_window_years` | no | integer | valuation window, years: 1, 3, 5 (default) or 10; -9007199254740991..9007199254740991 |

### `index_members`

| Input | Required | Type | Note |
|---|---|---|---|
| `index` | no | string | an NSE or BSE index by name, e.g. NIFTY 50, Bank Nifty, SENSEX, NIFTY SMALLCAP 250, BSE Capital Goods; up to 60 chars |
| `symbol` | no | string | NSE/BSE code or ISIN; up to 20 chars |
| `limit` | no | integer | members to list, largest first; the default is 60. A number at or above the index's member count lists them all; 1..2000 |
| `as_of` | no | string | YYYY-MM-DD: the list in force that day; needs index |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

### `sector_rotation`

| Input | Required | Type | Note |
|---|---|---|---|
| `period` | no | week / month / quarter | week, month (default) or quarter; default "month" |
| `lookback` | no | string | '6 months', '1 year' (default) ... '5 years'; up to 20 chars |
| `from` | no | string | start, instead of lookback |
| `to` | no | string | end; default the latest close |
| `top_n` | no | integer | 1..10; default 5 |
| `sectors` | no | array of string | sector index names, e.g. Nifty IT; omit for the default call |
| `benchmark` | no | Nifty 500 / Nifty 50 / Nifty 100 / Nifty 200 / Nifty Midcap 150 / Nifty Smallcap 250 / Nifty Total Market | default "Nifty 500" |

### `screen`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | no | string | up to 2000 chars |
| `limit` | no | integer | top N (default 15); 1..50; default 15 |
| `top_n` | no | integer | same as limit; 1..50 |
| `offset` | no | integer | rows to skip (next_offset); 0..10000; default 0 |
| `sort` | no | string | field and asc/desc, e.g. 'rs_rating desc'; up to 80 chars |
| `sort_by` | no | string | alias for sort, e.g. 'rs_rating'; up to 80 chars |
| `min_rs_rating` | no | integer | min RS rating (1-99, all NSE+BSE Mainboard+SME); 1..99 |
| `max_rs_rating` | no | integer | max RS rating (1-99, all NSE+BSE Mainboard+SME); 1..99 |
| `group_by` | no | sector / industry | top per_group of each sector or industry |
| `per_group` | no | integer | rows per group (default 3); 1..10 |
| `universe` | no | all / psu | psu: government-owned listed companies |
| `strict` | no | boolean | exclude missing/undisclosed filtered fields |
| `as_of` | no | string | past date (YYYY-MM-DD, from 2016-01-01) with no look-ahead |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

### `rule_backtest`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbols` | no | array of string, 1-50 | NSE/BSE codes or ISINs; delisted names work. Give exactly one of symbols, index, sector |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty'): its largest members by market cap; up to 60 chars |
| `sector` | no | string | a sector or industry by name ('banks', 'pharma'): its largest members by market cap; up to 60 chars |
| `top` | no | integer | for index or sector: how many of the largest members (default all of them, at most 50); 1..50 |
| `entry` | yes | object | - |
| `exit` | yes | object | - |
| `years` | no | number | look-back in years (default 5, at most 10) when from is not given; ..10 |
| `from` | no | string | YYYY-MM-DD, the first day of the window |
| `to` | no | string | YYYY-MM-DD, the last day (default the last settled close) |

### `compare`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbols` | yes | array of string, 2-6 | - |
| `years` | no | integer | 1..5; default 3 |

### `describe_data`

| Input | Required | Type | Note |
|---|---|---|---|
| `topic` | no | string | a dataset name, 'sectors', 'indices', 'screen_fields', 'field_mapping', 'signals', a doc spec ('agent', 'quickstart', 'analyze_spec', 'screen_grammar', 'rule_backtest_spec'), or empty for the list of datasets; up to 60 chars |

Other tools point here for exact names: `analyze` reads datasets, sector and index names from it, topic `signals` lists the scanned chart signals `signal_screen` takes, `technicals_screen`'s conditions and the indicator names `indicator_screen` accepts, and topic `screen_fields` the field names `screen` reads. `topic` is a dataset name, `sectors`, `indices`, `screen_fields` or `signals`; with no topic it lists the datasets.

### `analyze`

| Input | Required | Type | Note |
|---|---|---|---|
| `version` | no | value | spec version: 2 |
| `universe` | no | value | {symbols}/{indices}/{group}/{index_members}/{all:true} |
| `columns` | no | value | named columns: {dataset,metric,stat,window?,entity?}/{derive}/{dim} |
| `filter` | no | value | {and:[...]} / {or:[...]} of {col, op: gt/gte/lt/lte/eq/ne, value/ref} or {col, between:[lo,hi]} or {dim, in:[..]} |
| `rank` | no | value | {by: column, dir: 'asc'/'desc'} |
| `limit` | no | integer | rows to list, up to 200; with format csv leave it out to get every row that passes; 1..200 |
| `aggregate` | no | value | {fn, of: column, by?: dimension}, with output 'aggregate' |
| `output` | no | rows / aggregate / series | - |
| `series` | no | value | {lines:[{dataset,metric,entity,label}], window, bucket, transform}, with output 'series' |
| `exclude_low_base` | no | boolean | exclude >=10x low-base growth rows (rows also carry low_base boolean) |
| `compact` | no | boolean | compact inline rows + as_of_by_field (~75% smaller) |
| `validate_only` | no | boolean | dry-run validation at 0 quota |
| `format` | no | json / csv | json (the default) returns the figures; csv returns a private download link to a CSV file (valid 15 minutes) and a short preview; default "json" |

Send the spec's keys as the arguments themselves (`universe`, `columns`, `filter`, `rank`, `limit`, ...). A client that wraps them in a single `spec` field, as an object or as JSON text, is read the same; a key given beside `spec` wins. The full grammar is the resource `eqdoc://docs/analyze-spec`.

### `technicals_screen`

| Input | Required | Type | Note |
|---|---|---|---|
| `condition` | yes | above_sma / below_sma / golden_cross / death_cross / rsi_above / rsi_below / near_52w_high / near_52w_low / volume_spike / above_supertrend / below_supertrend / supertrend_flip_up / supertrend_flip_down | - |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name ('pharma', 'banks', 'cement') |
| `sma_days` | no | 20 / 50 / 100 / 200 | for above_sma / below_sma: the average's length in sessions (20, 50, 100 or 200) |
| `sessions` | no | integer | for golden_cross / death_cross: how many recent sessions the cross must fall in (default 20); for supertrend_flip_up / supertrend_flip_down (default 1, the latest session); 1..60 |
| `threshold` | no | number | RSI level; percent from the 52-week high or low; or times the 20-session average volume; 0..1000 |

### `signal_screen`

| Input | Required | Type | Note |
|---|---|---|---|
| `signal` | no | string | the scanned signal's name in words or alias, e.g. 'Supertrend flip up', 'MACD bullish cross', '52-week high breakout', 'bullish engulfing'; omit when family is given; up to 80 chars |
| `family` | no | chartpattern | 'chartpattern': every chart pattern in ONE call (instead of signal), each row named; combine with state, side, index |
| `date` | no | string | YYYY-MM-DD: signals formed that day (omit for the latest or last N sessions) |
| `sessions` | no | integer | the last N scanned sessions (default 1, the latest; at most 20); not with date; 1..20 |
| `side` | no | bull / bear / neutral | only the bullish, bearish or neutral side of the signal asked |
| `state` | no | forming / confirmed / failed | chart patterns only: still forming, confirmed (broke out) or failed |
| `liquid` | no | liquid / all | liquid names only (default) or every name the scan read |
| `candles` | no | curated / all | for a candle word that holds several shapes ('doji'): the curated twenty (default) or all 61; a shape asked by exact name is always read |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name ('pharma', 'banks', 'cement') |
| `min_market_cap_cr` | no | number | only companies with at least this market cap, ₹ crore; 0..10000000 |
| `limit` | no | integer | rows to list; 1..50; default 50 |
| `timeframe` | no | daily / weekly / monthly | bar size (default daily); sessions then counts bars, max 5 |

### `indicator_screen`

| Input | Required | Type | Note |
|---|---|---|---|
| `conditions` | yes | array of object, 1-5 | - |
| `combine` | no | and / or | - |
| `date` | no | string | scan day YYYY-MM-DD (omit for latest) |
| `symbols` | no | array of string, 1-100 | up to 100 symbols or ISINs (defaults liquid to 'all') |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | sector or industry name ('pharma', 'banks') |
| `min_market_cap_cr` | no | number | min market cap, ₹ cr; 0..10000000 |
| `liquid` | no | liquid / all | 'liquid' (default) or 'all' (default with symbols) |
| `compact` | no | boolean | concise rows without verbose notes |
| `limit` | no | integer | max rows (default 50); 1..100 |
| `timeframe` | no | daily / weekly / monthly | bar size (default daily); sma50 weekly = 50-week |

### `signal_backtest`

| Input | Required | Type | Note |
|---|---|---|---|
| `signal` | yes | string | the signal or chart pattern in words or alias: 'Supertrend flip up', 'bullish engulfing', 'head and shoulders', 'golden cross'; up to 80 chars |
| `symbol` | no | string | ONE company (NSE/BSE code or ISIN): restricts the backtest to its own past signals and lists each with its date and what followed; up to 20 chars |
| `side` | no | bull / bear / neutral | only this side of a signal that has both ('engulfing') |
| `horizon` | no | 1 / 5 / 10 / 21 | sessions after the signal at which the outcome is judged; default 5 |
| `from` | no | string | first signal date, YYYY-MM-DD (default 5 years before the end) |
| `to` | no | string | last signal date, YYYY-MM-DD (default today) |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `sector` | no | string | a sector or industry by name |
| `min_market_cap_cr` | no | number | only companies with at least this market cap today, ₹ crore; 0..10000000 |
| `max_market_cap_cr` | no | number | only companies with at most this market cap today, ₹ crore (small caps: a ceiling, or index 'Nifty Smallcap 250'); 0..10000000 |
| `liquid` | no | liquid / all | liquid names only (default; for one symbol every day is read) or every name the scan read |

### `price_screen`

| Input | Required | Type | Note |
|---|---|---|---|
| `screen` | yes | 52w_high / 52w_low / gainers / losers | - |
| `period` | no | 1d / 1w / 1m / 3m / 6m / 1y / ytd | for gainers and losers: 1d (default), 1w, 1m, 3m, 6m, ytd or 1y |
| `band` | no | large / mid / small / all | default "all" |
| `index` | no | string | an index by name ('NIFTY 50', 'Bank Nifty', 'NIFTY IT'); only that index's members, as the index lists them |
| `min_market_cap_cr` | no | number | for gainers and losers: the smallest market cap, in ₹ crore, a company may have to be ranked. Default 500 for a whole-market screen (the list the home page and market_movers show). 0 ranks every listed company, micro-caps included; 0..10000000 |
| `within_pct` | no | number | for 52w_high or 52w_low: how close, in percent, counts as near (omit for a new high or low); 0..100 |
| `segment` | no | fno | fno: only shares in the futures and options segment |
| `limit` | no | integer | 1..50; default 10 |

### `rank_on_criteria`

| Input | Required | Type | Note |
|---|---|---|---|
| `group` | yes | string | an index ('Nifty 50', 'Nifty Bank'), a sector or industry (it, fmcg, pharma, auto, cement), or banks / psu banks / private banks; up to 60 chars |
| `measures` | yes | array of string, 1-5 | the reader's measures, most important first |
| `largest` | no | integer | a sector or industry only: rank its N largest members by market cap; 3..50 |
| `include_small` | no | boolean | true to include small caps where a sector group has a market-cap floor |

### `find_companies_by_product`

| Input | Required | Type | Note |
|---|---|---|---|
| `product` | yes | string | the product or category, e.g. 'lithium-ion cells', 'CCTV', 'CDMO'; up to 120 chars |
| `also` | no | array of string | other words filings use for it, e.g. ['security cameras', 'IP cameras'] |
| `limit` | no | integer | companies to list; 1..40; default 25 |
| `filings` | no | boolean | false reads company descriptions only; default true |

### `find_alternatives`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN (search_company finds it); up to 20 chars |
| `also` | no | array of string | other words for what it makes, e.g. ['CCTV cameras'] |
| `n` | no | integer | alternatives to list; 1..15; default 8 |

### `eqscore_breakdown`

| Input | Required | Type | Note |
|---|---|---|---|
| `symbol` | yes | string | NSE/BSE code or ISIN; up to 20 chars |

### `sector_scores`

| Input | Required | Type | Note |
|---|---|---|---|
| `sector` | no | string | a scoring sector or a sector word ('banks', 'retail'); omit for the list; up to 80 chars |
| `order` | no | asc / desc | with a sector: desc highest first, asc lowest first |
| `limit` | no | integer | 1..100; default 25 |

### `market_scores`

| Input | Required | Type | Note |
|---|---|---|---|
| `band` | no | large / mid / small / all | default "all" |
| `order` | yes | asc / desc | desc highest first, asc lowest first; required |
| `limit` | no | integer | 1..100; default 25 |

### `score_movers`

| Input | Required | Type | Note |
|---|---|---|---|
| `days_back` | no | integer | 2..400; default 30 |
| `sector` | no | string | one EqScore sector, as a slug such as banks; omit for all; up to 40 chars |
| `direction` | yes | up / down / both | required |
| `limit` | no | integer | 1..50; default 15 |
| `min_market_cap_cr` | no | number | market-cap floor in crore rupees; default 500, 0 for none; 0..10000000 |

### `define_term`

| Input | Required | Type | Note |
|---|---|---|---|
| `term` | yes | string | the term as you would write it, e.g. 'ROCE', 'EV/EBITDA', 'promoter pledge'; up to 200 chars |

### `learn_concept`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | yes | string | the concept, in your words, e.g. 'how to read RSI'; up to 300 chars |

### `search_basics`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | yes | string | the question, in your words; up to 300 chars |
| `limit` | no | integer | articles to return, 1 to 3; 1..3; default 2 |

### `sector_guide`

| Input | Required | Type | Note |
|---|---|---|---|
| `sector` | no | string | an industry in words ('cement', 'hospitals') or a guide name from the list; omit for the list; up to 80 chars |

### `find_circular`

| Input | Required | Type | Note |
|---|---|---|---|
| `query` | yes | string | the rule or topic, in your words; up to 300 chars |
| `issuer` | no | sebi / nse / bse | one issuer; omit for all three |
| `since` | no | string | only circulars dated on or after this day, YYYY-MM-DD |

### `send_feedback`

| Input | Required | Type | Note |
|---|---|---|---|
| `message` | yes | string | What the user wants to tell eqdoc, in their words (20 to 5000 characters).; up to 5000 chars |
| `kind` | yes | feedback / bug / data_issue / feature_request | feedback, bug, data_issue or feature_request |
| `symbol` | no | string | The company symbol the feedback is about, if any.; up to 20 chars |
| `tool` | no | string | The name of the eqdoc tool the feedback is about, if any. |

### `account_credits`

No inputs.

### `get_memory`

No inputs.

### `update_memory`

| Input | Required | Type | Note |
|---|---|---|---|
| `mode` | no | append / replace / clear | append, replace, or clear; default "append" |
| `content` | no | string | Markdown text (8 KB UTF-8 max; ignored for clear) |

### `whats_new`

| Input | Required | Type | Note |
|---|---|---|---|
| `since` | no | string | - |
| `area` | no | mcp / desk / website / all | - |

### `eqdoc_version`

No inputs.
