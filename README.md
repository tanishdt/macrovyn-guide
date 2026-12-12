# MacroVyn: public user guide

[Open MacroVyn](https://macrovyn.tanish.digital/) · [India dashboard](https://macrovyn.tanish.digital/india) · [Mutual Funds Radar](https://macrovyn.tanish.digital/india/mutual-funds) · [Charts](https://charts.macrovyn.tanish.digital/)

MacroVyn brings together global and Indian economic releases, market views, and historical research in one place. Use this guide to find the right dashboard, understand what its figures measure, and check the original release before citing a number.

This repository is documentation only. It contains this README and screenshots from the public sites. It does not contain application source code, feeds, private repositories, or deployment configuration.

## Economic data and global markets

| Page | Use it to |
| --- | --- |
| [Global markets](https://macrovyn.tanish.digital/) | Find the main dashboards and identify the series you want to research. |
| [Global equities](https://macrovyn.tanish.digital/global-equities) | Compare broad market benchmarks; check the trading session and timestamp. |
| [U.S. economic data](https://macrovyn.tanish.digital/us-economic-data) | Explore U.S. macro series, then verify CPI, employment, and other releases with their publishers. |
| [Indian economic data](https://macrovyn.tanish.digital/indian-economic-data) | Explore India’s macro indicators and check observation periods against RBI and MoSPI releases. |
| [Global sovereign bonds](https://macrovyn.tanish.digital/global-bonds) | Compare yields by tenor. Match the maturity and observation date before comparing markets. |
| [Indian government bonds](https://macrovyn.tanish.digital/indian-bonds) | Explore Indian government yields; distinguish a benchmark bond yield from a price-derived proxy. |
| [FX and gold reserves](https://macrovyn.tanish.digital/reserves) | Look up reserve components and reporting dates. A change in reserves is not proof of currency intervention. |
| [Global trade balance](https://macrovyn.tanish.digital/trade-balance) | Explore exports, imports, and trade balances. Match the time period and whether the data covers goods only or goods plus services. |
| [Global demographics](https://macrovyn.tanish.digital/demographics) | Explore population and related indicators. Keep census counts, estimates, and projections separate. |
| [Crypto](https://macrovyn.tanish.digital/crypto) · [MacroVyn Charts](https://charts.macrovyn.tanish.digital/) | Open the instrument and timeframe you want to explore. Confirm the symbol, venue, currency, and last observation. |

![MacroVyn’s data methodology section explaining the difference between headline CPI and core CPI, month-on-month and year-on-year, and population projections and counts](screenshots/economic-data-methodology.jpg)

*Live page excerpt captured on 12 December 2026: [Macroeconomic Data Sources](https://macrovyn.tanish.digital/data-sources). This excerpt shows how to read the series, not a current numerical release.*

## India MacroVyn

| Page | Use it to |
| --- | --- |
| [India Economic Dashboard](https://macrovyn.tanish.digital/india) | Jump between market benchmarks, rupee rates, sector indices, bonds, metals, REITs, gilt ETFs, and InvITs. |
| [India equities](https://macrovyn.tanish.digital/india/equities) | Explore broad and sector-level market views. |
| [Nifty IT fundamentals](https://macrovyn.tanish.digital/india/indices/nifty-it/fundamentals) | Look up sector constituents and reported company measures. Cross-check dates, constituent lists, units, and share counts. |
| [India capital inflows overview](https://macrovyn.tanish.digital/india/capital-inflow) | Pick an institutional or retail series instead of treating all flows as interchangeable. |
| [Institutional flows](https://macrovyn.tanish.digital/india/capital-inflow/institutions) | Explore FII/FPI and DII activity. Exchange cash-market activity is a different series from wider depository flows. |
| [Retail and SIP flows](https://macrovyn.tanish.digital/india/capital-inflow/retail) | Explore retail and SIP indicators. SIP contributions are gross collections, not net mutual-fund subscriptions. |
| [India MacroVyn companion site](https://india.macrovyn.tanish.digital/) | Open the separate India-focused site, including [Indian bonds](https://india.macrovyn.tanish.digital/p/indian-bonds.html) and [economic data](https://india.macrovyn.tanish.digital/p/indian-economic-data.html). |

![India dashboard showing the navigation and populated Nifty sector and financial index tables](screenshots/india-markets-dashboard.jpg)

*Live [India Economic Dashboard](https://macrovyn.tanish.digital/india), captured on 12 December 2026. This view shows sector and financial index tables. Quotes are snapshots and can change; the Forex and reserves panels are not shown.*

## Mutual Funds Analyser

Open [Mutual Funds Radar](https://macrovyn.tanish.digital/india/mutual-funds). Choose a month, then use the search or **Master Stock Screener** to find a company. For example, open [ICICI Bank](https://macrovyn.tanish.digital/india/mutual-funds/icici-bank-ltd) for a stock-level view. The [stock-page index](https://macrovyn.tanish.digital/sitemap-stocks.xml) links to the full public catalogue of company pages. The [mutual-fund data endpoint](https://macrovyn.tanish.digital/api/mutual-funds) and [data methodology](https://macrovyn.tanish.digital/data-sources) describe the available records.

These are period-specific estimates based on changes in reported holdings. A positive change does not by itself establish a purchase or fresh capital inflow. Check stock splits, mergers, identifier changes, pricing, and the comparison period before interpreting large movements. Do not compare these stock-level estimates directly with [AMFI industry subscription and redemption totals](https://www.amfiindia.com/).

![Mutual Funds Radar showing stock search, monthly filters, navigation, and populated portfolio activity cards](screenshots/mutual-funds-radar.jpg)

*Live dashboard captured on 12 December 2026 with October 2026 selected. The figures are the dashboard’s holdings-change estimates, not verified gross trades or official AMFI flows. Corporate actions can affect month-to-month comparisons.*

## Indian IPOs: IPrOspecta

Open the [IPO research reports library](https://ipo.tanish.digital/reports/). Search by company or sector, filter by Mainboard or SME, and sort by date or company name. Each report brings together the offer terms, financials, risks, and valuation. Check the prospectus and any later exchange notices before relying on a figure.

![IPrOspecta IPO reports library showing search, board and sector filters, sorting, and report cards](screenshots/ipo-reports-library.jpg)

## Sources, dates, and interpretation

| Data | Where to verify |
| --- | --- |
| U.S. prices, employment and macroeconomic releases | [Bureau of Labor Statistics](https://www.bls.gov/bls/newsrels.htm), [BEA](https://www.bea.gov/news/current-releases), and [FRED series notes](https://fred.stlouisfed.org/). |
| U.S. sovereign yields | [U.S. Treasury interest-rate data](https://home.treasury.gov/resource-center/data-chart-center/interest-rates). |
| India policy rates and reserve components | [Reserve Bank of India](https://www.rbi.org.in/) and its [Weekly Statistical Supplement](https://www.rbi.org.in/Scripts/BS_ViewWSS.aspx). |
| India CPI and official statistics | [MoSPI](https://www.mospi.gov.in/). |
| Institutional cash-market activity | [NSE FII/DII trading activity](https://www.nseindia.com/reports/fii-dii). |
| International trade | [UN Comtrade](https://comtradeplus.un.org/) and the relevant national release for the series. |
| IPO offer documents | [SEBI public-issue filings](https://www.sebi.gov.in/filings/public-issues.html), issuer documents, and exchange notices. |

Record the metric definition, geography, observation period, units, and source. A page-update timestamp is not necessarily the observation date. Archived tables and data endpoints may have different vintages, and some figures need reconciliation against original publications. Screenshots are dated examples of the public interface, not an endorsement of other readings on those pages.

[Data sources and methodology](https://macrovyn.tanish.digital/data-sources) · [Public sitemap](https://macrovyn.tanish.digital/sitemap) · [XML sitemap](https://macrovyn.tanish.digital/sitemap.xml) · [About](https://macrovyn.tanish.digital/about-us) · [Community](https://macrovyn.tanish.digital/community) · [Disclaimer](https://macrovyn.tanish.digital/disclaimer) · [Privacy](https://macrovyn.tanish.digital/privacy-policy) · [Terms](https://macrovyn.tanish.digital/terms)

Educational information only, not investment advice.
