# Awesome Godel Terminal [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, dated list of resources for [Godel Terminal](https://godelterminal.com/), the keyboard-driven financial terminal: every documented command, Bloomberg equivalents, pricing history and the working promo code.

**Unofficial.** Maintained by the team behind [godelpromo.com](https://www.godelpromo.com), an independent promo and guide site. Not affiliated with DL Software Inc. (Godel Terminal) or Bloomberg L.P. Links marked *(referral)* may earn us a commission; they never change your price. Facts were last checked on 2026-12-08.

## Contents

- [Official resources](#official-resources)
- [Pricing](#pricing)
- [Promo code](#promo-code)
- [Commands](#commands)
  - [Company & Security Analysis](#company-security-analysis)
  - [Market Data & Surveillance](#market-data-surveillance)
  - [Portfolio & Risk](#portfolio-risk)
  - [Charting & Technicals](#charting-technicals)
  - [Fundamentals & Filings](#fundamentals-filings)
  - [Utilities & System](#utilities-system)
- [Coming from Bloomberg](#coming-from-bloomberg)
- [Guides](#guides)
- [Community](#community)
- [Contributing](#contributing)

## Official resources

- [godelterminal.com](https://godelterminal.com/) - Product site.
- [Documentation](https://godelterminal.com/docs.html) - Godel's own command and feature docs.
- [Pricing](https://godelterminal.com/pricing/) - Current plans, the FINRA surcharge and the free trial.
- [Referral program](https://godelterminal.com/referral) - Terms for referral codes and affiliates.
- [@GodelTerminal on X](https://x.com/GodelTerminal) - Release announcements.
- Type `CHANGE` in the app for the full product changelog.

## Pricing

From [godelterminal.com/pricing](https://godelterminal.com/pricing/), checked 2026-12-08.

| Plan | Price | Notes |
|---|---|---|
| Monthly | $118/month | Cancels at the end of the billing month |
| Annual | $996/year | About $83/month, roughly 30% below twelve monthly payments |
| FINRA surcharge | +$30/month | Only for users with an active FINRA registration |
| Free trial | 14 days | Every plan starts with one |

**Price history.** Older reviews quote lower prices because they were once true:

| When | Monthly | Source |
|---|---|---|
| October 2024 | $40 | archived vendor documentation |
| late 2024 | $60 | archived vendor documentation and app builds |
| March 2025 | $80 | vendor in-app changelog v3.8.0 (archived) |
| August 2026 | $118 (annual $996) | godelterminal.com/pricing |

**Student rate.** Godel Terminal announced a student discount on X ([announcement](https://x.com/GodelTerminal/status/1860073008397975569)). It is not on the pricing page, so confirm it in-app.

## Promo code

[`TAKE30`](https://app.godelterminal.com/?via=take30) *(referral)* takes 30% off your first billing period: $82.60 instead of $118 for the first month, or **$697.20 instead of $996 for the first year** on annual. It is verified at a real annual checkout (2026-12-08), where the code showed as "30% off for a year". It renews at the standard price and does not combine with other codes.

- Every referral code (`TAKE30`, GET30, SHKRELI, NEWUSER and the rest) unlocks the same 30% tier. No circulating code gives more.
- Pages advertising 40%, 75% or "up to 80% off" describe discounts that do not exist. [Which codes work, fact-checked](https://www.godelpromo.com/promo-codes/).
- [TAKE30 explained in 30 seconds](https://www.youtube.com/watch?v=TjTQIn9DfLw) - Short video showing both prices and the real annual checkout.

## Commands

48 documented commands, grouped the way Godel's docs group them. Each links to its official doc page. Type a ticker first, then the command: `AAPL DES`.

### Company & Security Analysis

| Command | Name | What it does |
|---|---|---|
| [`DES`](https://godelterminal.com/docs/commands/des) | Description | Business overview, real-time price chart, market cap, EPS estimates and analyst ratings for any stock. |
| [`FA`](https://godelterminal.com/docs/commands/fa) | Financials | Income statement, balance sheet and cash-flow statement standardized across every company, quarterly and annual. |
| [`ERN`](https://godelterminal.com/docs/commands/ern) | Earnings Estimates | Analyst consensus earnings estimates alongside the company’s estimate-versus-actual track record. |
| [`EM`](https://godelterminal.com/docs/commands/em) | Earnings Matrix | A company’s fundamental metric history alongside forward analyst estimates, with the valuation multiples they imply. |
| [`SI`](https://godelterminal.com/docs/commands/si) | Short Interest | Short interest for a security over time: short positions, stock price and trading volume together. |
| [`GR`](https://godelterminal.com/docs/commands/gr) | Ratio Analysis | Graphs the relationship between two securities over time: ratios, spreads or correlations. |
| [`ANR`](https://godelterminal.com/docs/commands/anr) | Analyst Ratings | Analyst ratings, consensus price targets and recommendations on any publicly traded company. |
| [`EVT`](https://godelterminal.com/docs/commands/evt) | Company Events | Will provide a consolidated real-time feed of company events: filings, trades and news in one timeline. Not yet available. |
| [`DVD`](https://godelterminal.com/docs/commands/dvd) | Dividend Yield | Dividend history and yield metrics for a security: trailing yield, forward yield, ex-dividend and payment dates. |

### Market Data & Surveillance

| Command | Name | What it does |
|---|---|---|
| [`QM`](https://godelterminal.com/docs/commands/qm) | Quote Monitor | A customizable live watchlist: any tickers, any columns, real-time streaming, multiple tabs and layouts. |
| [`FOCUS`](https://godelterminal.com/docs/commands/focus) | Focus | Live prices for a single security in a stripped-down, distraction-free view. |
| [`TAS`](https://godelterminal.com/docs/commands/tas) | Time and Sales | Streams every individual trade for a security as it happens: price, size, venue and condition code. |
| [`HCP`](https://godelterminal.com/docs/commands/hcp) | Historical Change % | A daily table of historical price changes for a security: one row per trading day with absolute change, percent change and full OHLCV. |
| [`WEI`](https://godelterminal.com/docs/commands/wei) | World Equity Index | Real-time prices for the world’s major equity indices across the Americas, EMEA and Asia/Pacific in one ranked view. |
| [`WEIF`](https://godelterminal.com/docs/commands/weif) | World Equity Index Futures | Real-time futures prices on the world’s major equity indices. |
| [`IMAP`](https://godelterminal.com/docs/commands/imap) | Intraday Market Map | Intraday movement of a major index — the S&P 500 or the Dow Jones Industrial Average — broken down by sector and colored by performance. |
| [`HMAP`](https://godelterminal.com/docs/commands/hmap) | Market Heatmap | The intraday movement of an index, or any of your watchlists, as a market-cap-weighted heatmap. In beta. |
| [`GLCO`](https://godelterminal.com/docs/commands/glco) | Global Commodity Futures | Monitors global commodity futures across Energy, Metals, Meat, Grain and Softs categories. |
| [`FX`](https://godelterminal.com/docs/commands/fx) | Forex Pairs | A cross-currency matrix of the major global currencies with real-time rates. |
| [`MOST`](https://godelterminal.com/docs/commands/most) | Most Active | The most active securities of the current session: ranked by volume, change, or gainers and losers. |
| [`HDS`](https://godelterminal.com/docs/commands/hds) | Holders | Institutional ownership for any company: owner name, market value, share amount, change and change percentage. |
| [`N`](https://godelterminal.com/docs/commands/n) | News | Real-time and historical news, filterable by source, ticker, language and keyword. |
| [`TOP`](https://godelterminal.com/docs/commands/top) | Top News | A live feed of the top Reuters news headlines, ranked directly by Reuters. |
| [`TREND`](https://godelterminal.com/docs/commands/trend) | Trending on Godel | The most-searched tickers in Godel, ranked by search count across all users, with timeframe filters from 1 hour to 1 month. |
| [`HALT`](https://godelterminal.com/docs/commands/halt) | Market Halts | Today’s U.S. market trading halts from the official Nasdaq trader feed, including reason codes and resumption times. |
| [`ALLQ`](https://godelterminal.com/docs/commands/allq) | All Quotes | Every related listing of a security across venues and exchanges: live bid, ask, last and volume in an expandable tree. In beta. |
| [`SECF`](https://godelterminal.com/docs/commands/secf) | Securities Finder | Searches across every instrument and person indexed in Godel: tickers, funds, people, venues and more. |
| [`WJI`](https://godelterminal.com/docs/commands/wji) | Wojak Index | The live Wojak Index: a real-time sentiment gauge built from Pink/Green wojak emoji usage in Godel’s #general chat. |

### Portfolio & Risk

| Command | Name | What it does |
|---|---|---|
| [`EQS`](https://godelterminal.com/docs/commands/eqs) | Equity Screener | Screens the global equity universe on valuation, fundamentals, size and classification criteria. |
| [`OMON`](https://godelterminal.com/docs/commands/omon) | Option Chain | The real-time options chain of a security: every strike and expiration with live bid, ask, last, volume, IV and full Greeks. |
| [`OVME`](https://godelterminal.com/docs/commands/ovme) | Black-Scholes | A Black-Scholes options pricing calculator with full Greeks and implied-volatility calculation. |
| [`CALC`](https://godelterminal.com/docs/commands/calc) | Calculator | An inline financial calculator with standard and finance modes. |
| [`BROK`](https://godelterminal.com/docs/commands/brok) | Brokerage | Connects one or more brokerage accounts to Godel through SnapTrade, unlocking AUM views and portfolio features. |
| [`AUM`](https://godelterminal.com/docs/commands/aum) | Brokerage AUM | Connected-brokerage asset totals: either the aggregate across all Godel users or your own linked accounts. |

### Charting & Technicals

| Command | Name | What it does |
|---|---|---|
| [`G`](https://godelterminal.com/docs/commands/g) | Chart | Historical and real-time charting: OHLCV candles, volume, drawing tools, and indicators powered by TradingView. |
| [`HMS`](https://godelterminal.com/docs/commands/hms) | Historical Multiple Security | Compares multiple securities historically on a single chart: normalize, overlay, or display side-by-side. |
| [`HP`](https://godelterminal.com/docs/commands/hp) | Historical Prices | A security’s historical prices as a daily or intraday table: OHLCV exportable to Excel or JSON. |

### Fundamentals & Filings

| Command | Name | What it does |
|---|---|---|
| [`CF`](https://godelterminal.com/docs/commands/cf) | Filings | SEC EDGAR filings from a company’s inception through today: 10-Ks, 10-Qs, 8-Ks, proxies and more, rendered inside the workspace. |
| [`IPO`](https://godelterminal.com/docs/commands/ipo) | Initial Public Offerings | Upcoming and recent IPOs with expected pricing, exchange, underwriters and post-listing performance. |
| [`TRAN`](https://godelterminal.com/docs/commands/tran) | Earnings Hub | Searches earnings calls: full-text search across firms, quarters and years, with direct-link citations. |

### Utilities & System

| Command | Name | What it does |
|---|---|---|
| [`HELP`](https://godelterminal.com/docs/commands/help) | Help | Command syntax, keyboard shortcuts, and the full command list, inside the app. |
| [`CHAT`](https://godelterminal.com/docs/commands/chat) | Chat | The in-app chat: public rooms, ticker-specific rooms, private DMs, and user-created group chats in one window. |
| [`ACM`](https://godelterminal.com/docs/commands/acm) | Account Management | Manages your account: edit your profile, change your subscription, update billing, and view invoice history. |
| [`PDF`](https://godelterminal.com/docs/commands/pdf) | Settings | Your personal user settings and preferences: appearance, default layouts, data feed settings and keyboard behavior. |
| [`AL`](https://godelterminal.com/docs/commands/al) | Alerts | Creates desktop alerts on any security’s price, volume, or intraday change. |
| [`NOTE`](https://godelterminal.com/docs/commands/note) | Notes | A rich-text notes editor, persisted across sessions and linkable to securities. |
| [`ENT`](https://godelterminal.com/docs/commands/ent) | Entitlements | Manages add-on exchange feeds and premium features layered on top of your base Godel subscription. |
| [`CHANGE`](https://godelterminal.com/docs/commands/change) | Changelog | The product changelog: a versioned timeline of every feature, fix and improvement shipped. |

**Aliases.** These work when typed but have no doc page of their own: `OPT` → `OMON`, `CALL` → `OMON`, `PUT` → `OMON`, `GIP` → `G`, `GP` → `G`, `CN` → `N`, `NH` → `N`, `TR` → `TAS`, `SEARCH` → `SECF`, `TK` → `SECF`.

**Announced, not yet documented:** `SPLC` Supply Chain ([announcement](https://x.com/GodelTerminal/status/2093009167011233890)).

## Coming from Bloomberg

Godel reuses many Bloomberg mnemonics. The [Terminal Command Translator](https://godelcommands.com/) lets you search them; the full map is below.

| Bloomberg | Task | Godel |
|---|---|---|
| `DES` | Company description | [`DES`](https://godelterminal.com/docs/commands/des) |
| `FA` | Financial statements | [`FA`](https://godelterminal.com/docs/commands/fa) |
| `EE` | Earnings estimates | [`ERN`](https://godelterminal.com/docs/commands/ern) |
| `ERN` | Earnings history | [`ERN`](https://godelterminal.com/docs/commands/ern) |
| `ANR` | Analyst recommendations | [`ANR`](https://godelterminal.com/docs/commands/anr) |
| `EVTS` | Corporate events calendar | [`EVT`](https://godelterminal.com/docs/commands/evt) |
| `DVD` | Dividend history | [`DVD`](https://godelterminal.com/docs/commands/dvd) |
| `SI` | Short interest | [`SI`](https://godelterminal.com/docs/commands/si) |
| `HDS` | Institutional holders | [`HDS`](https://godelterminal.com/docs/commands/hds) |
| `HS` | Historical spread or ratio between two securities | [`GR`](https://godelterminal.com/docs/commands/gr) |
| `QR` | Trade-by-trade quote recap | [`TAS`](https://godelterminal.com/docs/commands/tas) |
| `ALLQ` | All quotes for a security | [`ALLQ`](https://godelterminal.com/docs/commands/allq) |
| `LAUNCHPAD` | Custom watchlist monitors | [`QM`](https://godelterminal.com/docs/commands/qm) |
| `HCP` | Historical price change table | [`HCP`](https://godelterminal.com/docs/commands/hcp) |
| `WEI` | World equity indices | [`WEI`](https://godelterminal.com/docs/commands/wei) |
| `WEIF` | World equity index futures | [`WEIF`](https://godelterminal.com/docs/commands/weif) |
| `IMAP` | Intraday market map | [`IMAP`](https://godelterminal.com/docs/commands/imap) |
| `GLCO` | Global commodity prices | [`GLCO`](https://godelterminal.com/docs/commands/glco) |
| `FXC` | Currency cross-rate matrix | [`FX`](https://godelterminal.com/docs/commands/fx) |
| `MOST` | Most active securities | [`MOST`](https://godelterminal.com/docs/commands/most) |
| `N` | News search | [`N`](https://godelterminal.com/docs/commands/n) |
| `CN` | Company news | [`N`](https://godelterminal.com/docs/commands/n) |
| `TOP` | Top news headlines | [`TOP`](https://godelterminal.com/docs/commands/top) |
| `SECF` | Security finder | [`SECF`](https://godelterminal.com/docs/commands/secf) |
| `EQS` | Equity screening | [`EQS`](https://godelterminal.com/docs/commands/eqs) |
| `OMON` | Option chain monitor | [`OMON`](https://godelterminal.com/docs/commands/omon) |
| `OVME` | Option valuation | [`OVME`](https://godelterminal.com/docs/commands/ovme) |
| `GP` | Price chart | [`G`](https://godelterminal.com/docs/commands/g) |
| `GIP` | Intraday price chart | [`G`](https://godelterminal.com/docs/commands/g) |
| `COMP` | Compare several securities on one chart | [`HMS`](https://godelterminal.com/docs/commands/hms) |
| `HP` | Historical price table | [`HP`](https://godelterminal.com/docs/commands/hp) |
| `CF` | Company filings | [`CF`](https://godelterminal.com/docs/commands/cf) |
| `IPO` | IPO calendar | [`IPO`](https://godelterminal.com/docs/commands/ipo) |
| `ALRT` | Price alerts | [`AL`](https://godelterminal.com/docs/commands/al) |
| `IB` | Chat with other users | [`CHAT`](https://godelterminal.com/docs/commands/chat) |
| `HELP` | Help and command list | [`HELP`](https://godelterminal.com/docs/commands/help) |
| `PORT` | Portfolio analytics | Not yet |
| `MEMB` | Index membership | Not yet |
| `ECO` | Economic calendar | Not yet |
| `WB` | World government bonds | Not yet |
| `YAS` | Bond yield and spread analysis | Not yet |
| `MSG` | Bloomberg email | Not yet |

## Guides

- [Godel Terminal review](https://www.godelpromo.com/godel-terminal-review/) - What it does well and what it lacks.
- [Monthly vs annual](https://www.godelpromo.com/godel-terminal-monthly-vs-annual/) - Break-even arithmetic, with and without a code.
- [Cheapest way to get Godel Terminal](https://www.godelpromo.com/cheapest-way-to-get-godel-terminal/) - Every discount route compared.
- [Godel Terminal vs Bloomberg cost](https://www.godelpromo.com/bloomberg-terminal-cost/) - What a legacy seat costs by comparison.
- [How to cancel](https://www.godelpromo.com/how-to-cancel-godel-terminal/) - What the terms do and don't say.

## Community

- [r/GodelTerminal](https://www.reddit.com/r/GodelTerminal/) - Release threads and user questions.
- Type `CHAT` in the app for public and ticker-specific rooms.

## Contributing

Pull requests are welcome. Every claim needs a source we can check, ideally a page on godelterminal.com. Prices and codes are re-checked monthly and dated.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
